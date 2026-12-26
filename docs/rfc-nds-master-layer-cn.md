# RFC: 扩展 Master 层 SegmentPool 以支持 UB 互联直通存储的多 client 共享与 UBDIO 接入

## 1. 引言

本 RFC 提出面向**昇腾 950 芯片**的 Master 层扩展：NPU 经 UBDIO 通过 UB 互联直通访问存储设备，多个 client 共享同一物理 SSD segment。本提案在统一的 `SegmentPool` 上新增 UB 互联直通存储 region（`RegionKind::UBDIO`），并沿用存储段心跳探测和事务化卸载机制。

本 RFC 提议在统一框架上继续扩展：

1. 在 `SegmentPool` 中新增 UB 互联直通存储 region 管理，并增加多 client 共享引用计数（`client_refs`）；
2. 在 Client/Store 侧接入 UBDIO 后端（`UbdioInitiator`），复用现有提交任务与 worker 池框架。

传输层 `ubdio` 数据搬运（`ubdio`、Classic TE/TENT 的 `ubdio_transport`）由独立的 Transport 层提案负责；本提案只描述 Master 层扩展与 Store 客户端接入，不依赖具体传输实现细节。

本提案聚焦 UB 互联直通存储与 UBDIO 后端，不引入其他存储协议依赖。

## 2. 背景与动机

### 2.1 目标定位

本 RFC 的目标定位是对现有 UB 能力的补充：现有 UB 能力缺少 NPU 经 UBDIO 的直通存储能力，本 RFC 补齐该能力，使多个 client 能够共享经 UB 互联直通的同一物理 SSD segment。

### 2.2 多 client 共享需求

物理 SSD 常被多个 client 同时挂载。Master 需要记录每个 segment 的共享引用：重复挂载仅增加引用，卸载时减少引用，仅在最后一个引用释放时销毁 segment；存储段心跳与故障卸载需在无需 client 感知的情况下清理失效 segment。

## 3. 总体架构

### 3.1 模块结构

```mermaid
graph TB
    subgraph Master["Master 层（本提案扩展）"]
        MS[MasterService] --> SP[SegmentPool<br/>UbdioRegionDriver]
        SP --> RC[RegionCatalog]
        MS -. 心跳探测 .-> PROBE[UbdioInitiator ProbeSegment]
    end
    subgraph Client["Store Client（接入 UBDIO 后端）"]
        RCli[RealClient] --> MC[MasterClient]
        MC --> MS
        RCli --> CS[Client]
        CS --> TS[TransferSubmitter<br/>submitUbdioOperation]
        TS --> NW[UbdioWorkerPool]
        NW --> NI[UbdioInitiator]
        NI --> UBDIO[UBDIO 用户态库]
    end
```

Master 层管理 UB 互联直通存储 segment 的生命周期与心跳；Client 侧通过 UBDIO 存储路径（`UbdioInitiator` + `UbdioWorkerPool`）访问块设备，Store 层路由与线程池保持不变。

### 3.2 编译期分支

| 宏 | 作用 |
|---|---|
| `USE_UBDIO` | 启用 `ubdio` 模块、UB 互联直通存储的 SegmentPool region 与 Master 管理、Transport，以及 Store 侧 `UbdioInitiator` 后端 |

## 4. Master 层设计

### 4.1 设计要点

| 要点 | 说明 |
|---|---|
| 寻址模型 | 块设备地址偏移寻址（`base + offset`），复用 `OffsetBufferAllocator` |
| 多 client 共享 | 在 `RegionCatalog` 的 UBDIO region 记录上增加 `client_refs` 集合；同一 `te_endpoint`/`segment.id` 重复挂载只增加引用 |
| 卸载语义 | `UnmountUbdioSegment(segment_id, client_id)` 先按 `client_id` 减少引用；最后一个引用才执行 `PrepareUnmount` + `ClearInvalidHandlesLocked` + `Commit` |
| 心跳 | 沿用既有逻辑：默认 10s 间隔、1000ms 单次探测超时、3 次失败阈值；每 tick 轮询一个 OK segment |
| 故障处理 | 心跳超阈值时绕过 `client_refs` 清理所有引用，复用 `PrepareUnmount` 事务 + `ClearInvalidHandlesLocked`，不走 Drain |
| 心跳探针 | `UbdioProbeFn` 默认调用 `UbdioInitiator::ProbeSegment` 探测 |
| Client 透明 | 故障段 descriptor 经 `ClearInvalidHandlesLocked` 清理，client 无需感知卸载 |

### 4.2 类图

```mermaid
classDiagram
    class SegmentPool {
        +AcquireWriteAccess() WriteAccess
        +AcquireReadAccess() ReadAccess
    }
    class WriteAccess {
        +MountUbdioSegment(UbdioSegment, client_id) ErrorCode
        +ReMountUbdioSegments(segments, client_id) ErrorCode
        +PrepareUnmount(segment_id, client_id, RegionMedia) RegionUnmountTxn
    }
    class ReadAccess {
        +SnapshotUbdioRegions() vector~MountedUbdioSegmentSnapshot~
        +GetUbdioRegionOwners(name) vector~UbdioRegionOwner~
    }
    class RegionUnmountTxn {
        +Commit(WriteAccess) ErrorCode
    }
    class RegionCatalog {
        +Find(segment_id) MountedRegion*
        +FindByEndpoint(endpoint, RegionMedia) MountedRegion*
        +RegionsByName(name) ...
    }
    class MountedRegion {
        +Segment segment
        +UUID client_id
        +SegmentStatus status
        +RegionKind kind
        +uint64_t generation
        +client_refs
    }
    SegmentPool *-- WriteAccess
    SegmentPool *-- ReadAccess
    SegmentPool *-- RegionCatalog
    RegionCatalog *-- MountedRegion
    WriteAccess ..> RegionUnmountTxn
```

### 4.3 挂载与卸载

```mermaid
sequenceDiagram
    participant Client
    participant MS as MasterService
    participant SA as SegmentPool::WriteAccess
    participant RC as RegionCatalog

    Client->>MS: MountUbdioSegment(UbdioSegment, client_id)
    MS->>SA: MountUbdioSegment(segment, client_id)
    SA->>RC: Find(segment.id) / FindByEndpoint(te_endpoint, UBDIO)

    alt 同 id 已存在且状态 OK
        SA-->>MS: SEGMENT_ALREADY_EXISTS
        MS-->>Client: OK（幂等）
    else 同 endpoint 已存在（本提案扩展）
        SA->>SA: client_refs.insert(client_id)
        SA-->>MS: OK（仅增引用，不创建新 region）
        MS-->>Client: OK
    else 首次挂载
        SA->>SA: UbdioRegionDriver::Open()
        SA->>SA: PublishNewRegion / 容量指标
        SA-->>MS: OK
        MS-->>Client: OK
    end

    Note over Client,SA: 卸载流程
    Client->>MS: UnmountUbdioSegment(segment_id, client_id)
    MS->>SA: 按 client_id 减少 client_refs
    alt client_refs 仍非空
        SA-->>MS: OK（仅减引用）
        MS-->>Client: OK
    else 最后一个引用
        MS->>SA: PrepareUnmount(segment_id, client_id, RegionMedia::UBDIO)
        SA-->>MS: RegionUnmountTxn
        MS->>MS: ClearInvalidHandlesLocked()
        MS->>SA: txn.Commit()
        SA->>RC: 移除 region
        MS-->>Client: OK
    end
```

### 4.4 故障处理

设备不可达时直接强制卸载，不走 Drain 路径（源段不可读，无法迁移数据）：

```mermaid
flowchart TD
    A[RunUbdioHeartbeatTick 探测失败超阈值] --> B[TryUnmountUbdioSegmentByHeartbeat]
    B --> B1[本提案扩展：绕过 client_refs 清理全部引用]
    B1 --> C[PrepareUnmount(segment_id, client_id, RegionMedia::UBDIO)]
    C --> D[ClearInvalidHandlesLocked]
    D --> D1[遍历 ObjectMetadata]
    D1 --> D2[删除匹配 segment 的副本]
    D2 --> D3{对象还有其他有效副本?}
    D3 -->|是| D4[保留对象，降级存活]
    D3 -->|否| D5[删除整个 key 数据丢失]
    D4 --> E[txn.Commit]
    D5 --> E
    E --> F[移除 region 并清理 ubdio_heartbeat_states_]
```

新写入自动分配到健康段（`Allocate()` 跳过非 OK 段）。Client 通过 `GetReplicaList` 切换到健康副本。

## 5. 对现有 Mooncake 框架的影响

### 5.1 前后差异

| 方面 | 引入前 | 引入后 |
|---|---|---|
| Master segment 管理 | 统一由 `SegmentPool` 管理 Memory/CXL 与存储段，`MountedRegion` 按单 owner `client_id` 记录 | 新增 `RegionKind::UBDIO`、`UbdioRegionDriver`、`UbdioSegment`；UBDIO region 增加 `client_refs` 引用计数，重复挂载只增引用，最后一个引用释放才销毁 |
| 挂载与卸载 | 同一片段按 `segment.id` 去重，由单一 `client_id` 拥有 | `MountUbdioSegment` 按 `client_id` 记录引用；`UnmountUbdioSegment` 减少引用，归零后执行 `PrepareUnmount` + `Commit`；心跳故障绕过引用清理全部引用 |
| 心跳与故障处理 | 存储段按固定间隔探测，失败超阈值后卸载 | UBDIO 复用既有心跳参数与 `PrepareUnmount` + `ClearInvalidHandlesLocked` + `Commit` 链路，新增 `UbdioInitiator::ProbeSegment` 与 `UbdioProbeFn` |
| Client/Store 路径 | 现有 memory/disk 提交路径 | 新增 `UbdioInitiator`、`UbdioWorkerPool` 与 `submitUbdioOperation` 分支，既有 memory/disk 路径不变 |
| 编译与配置 | 无 UBDIO 相关开关和参数 | `USE_UBDIO` 默认关闭；启用后新增 `ubdio_device_path` 配置与本地设备路径 |
| 接口与线协议 | 既有 segment RPC 与序列化格式 | 新增 `UbdioSegment`（含 `device_path`）及 UBDIO RPC；需同步 `YLT_REFL`、Rust 绑定、HA/snapshot 与 payload 校验 |

### 5.2 是否破坏现有结构

不破坏现有结构。本提案为增量扩展：既有 Memory/CXL 与存储 region 的生命周期、默认行为和线协议保持不变，`client_refs` 与引用式卸载仅作用于 UBDIO region；`USE_UBDIO` 默认关闭，未启用时现有结构、接口和请求路径不受影响。启用后仅新增 UBDIO region/RPC 与 Store 路由，现有请求不经过新增逻辑。需要同步新增线协议字段的绑定与编码，并覆盖共享引用计数的并发和故障路径测试。

## 6. 后续工作

按 PR 粒度拆分，共 2 项：

1. **Master 层扩展**：在 `SegmentPool`/`RegionCatalog` 中新增 UBDIO region，增加 `client_refs` 引用计数、按 `segment_id + client_id` 的引用式卸载，以及故障路径绕过引用的清理；沿用现有心跳逻辑与参数，并增加 `UbdioProbeFn`。
2. **Client/Store 侧接入**：实现 `UbdioInitiator`（含 `ProbeSegment`）并接入 `TransferSubmitter::submitUbdioOperation`；补齐本地设备路径配置（`ubdio_device_path`，如需 `device_path` 字段同步更新线协议与绑定）；实现 `UbdioWorkerPool`；完善测试与部署文档。

## 7. 参考文献

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3713 原合并 RFC（NPU 直通存储与 Master SSD segment 管理，已关闭）](https://github.com/kvcache-ai/Mooncake/issues/3713)
- [#6280 统一 Memory/CXL 与存储段到 SegmentPool](https://github.com/kvcache-ai/Mooncake/pull/6280)
