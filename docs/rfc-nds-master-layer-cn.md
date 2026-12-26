# RFC: 扩展 Master 层 SegmentPool 以支持 UB 互联直通存储的多 client 共享与 UBDIO 接入

## 1. 引言

本 RFC 提出面向**昇腾 950 芯片**的 Master 层扩展：NPU 经 UBDIO 通过 UB 互联直通访问存储设备，多个 client 共享同一物理 SSD segment。当前主线使用统一的 `SegmentPool` 管理 Memory/CXL 与存储段的 segment 生命周期（`RegionKind`、`RegionDriver`、`RegionCatalog`，见 [#6280](https://github.com/kvcache-ai/Mooncake/pull/6280)）；本提案新增 UB 互联直通存储 region（`RegionKind::UBDIO`），并沿用存储段心跳探测和事务化卸载机制。

本 RFC 提议在现有统一框架上继续扩展：

1. 在 `SegmentPool` 中新增 UB 互联直通存储 region 管理，并增加多 client 共享引用计数（`client_refs`）；
2. 在 Client/Store 侧接入 UBDIO 后端（`UbdioInitiator`），复用现有提交任务与 worker 池框架。

传输层 `ubdio` 数据搬运（`ubdio`、Classic TE/TENT 的 `ubdio_transport`）由独立的 Transport 层提案负责；本提案只描述 Master 层扩展与 Store 客户端接入，不依赖具体传输实现细节。

本提案聚焦 UB 互联直通存储与 UBDIO 后端，不引入其他存储协议依赖。

## 2. 背景与动机

### 2.1 当前主线的存储段生命周期管理

主线中存储段相关能力分布如下：

- **Segment 生命周期**：统一由 `SegmentPool` 管理。`SegmentPool::WriteAccess` 提供存储段挂载、批量重挂载、卸载准备与事务化 `Commit`；`SegmentPool::ReadAccess` 提供存储段快照与 owner 查询。`RegionCatalog` 中的 `MountedRegion` 记录 `segment`、单一 `client_id`、`status`、`kind` 与 `generation`。
- **Master RPC**：提供存储段挂载、重挂载、卸载和按名称查询 RPC；当前卸载以 `segment_id` + `client_id` 定位，而不是 `device_name`。
- **心跳探针**：`MasterService` 的存储段探针通过当前 initiator 的 `ProbeSegment` 探测。
- **心跳与故障卸载**：存储段心跳按间隔（默认 10s）、单次探测超时（默认 1000ms）和失败阈值（默认 3）运行；每 tick 最多探测一个 OK 状态的存储段（轮询并按 segment 分散首次探测），连续失败超过阈值后执行故障卸载，依次完成 `PrepareUnmount`、`ClearInvalidHandlesLocked`、`txn.Commit()` 并清理心跳状态。
- **Client/Store 存储数据路径**：当前主线缺少面向 UB 互联直通存储的 Client/Store 访问路径；本提案新增 `UbdioInitiator` 与 `UbdioWorkerPool` 接入。

当前实现仍有一处不满足 UBDIO 需求：

1. **1:1 挂载语义 vs. 多 client 共享**：主线按 `segment.id` 去重，并对相同 endpoint、不同 `segment.id` 的挂载返回 `SEGMENT_ALREADY_EXISTS`（`MasterService` 将其视为幂等 OK）。`MountedRegion` 只记录一个 `client_id`；卸载要求匹配该 owner。因此无法表达“多个 client 共享同一物理 SSD、最后一个引用释放时才销毁 segment”。

故障清理链路（`PrepareUnmount` 事务 + `ClearInvalidHandlesLocked` + `Commit`）已在主线实现，本提案直接复用，不引入 Drain 路径。

### 2.2 多 client 共享需求

物理 SSD 常被多个 client 同时挂载。现有“单 owner `client_id` + endpoint 唯一”的语义无法表达共享关系，重复挂载会返回已存在，卸载时也无法区分是否仍有其他 client 引用。本提案在 `SegmentPool`/`RegionCatalog` 的 UBDIO region 记录上引入 `client_refs` 引用计数管理生命周期：重复挂载仅增引用，卸载时引用归零才真正执行 `PrepareUnmount` + `Commit` 销毁。

### 2.3 相似路线对比

| 维度 | SPDK SSD 存储方案 | 既有文件/GDS 路线 | 本提案（UB 互联直通存储 + UBDIO） |
|---|---|---|---|
| 适用硬件 | 主机侧存储节点 | NVIDIA GPU 等 | 昇腾 950 芯片 |
| 存储访问 | DRAM ↔ SSD（SPDK 用户态驱动） | 文件缓冲路径（cuFile/GDS） | 经 UB 互联直通的块设备路径 |
| 数据路径特点 | 经主机侧内存/DMA buffer | GPU/CPU ↔ 文件 | NPU HBM ↔ 存储设备，无需 host 内存中转 |
| Segment 管理 | 复用 `SegmentPool` 的存储 region 与心跳 | 复用 `SegmentPool` 统一管理 | 在同一 `SegmentPool` 上新增 UBDIO region 与 `client_refs` |
| 多 client 挂载 | 当前单 owner | 单 owner | `client_refs` 引用计数，重复挂载仅增引用 |
| 心跳探针 | 经存储 initiator 探测 | 经存储段 initiator 的 `ProbeSegment` 探测 | 由 `UbdioInitiator::ProbeSegment` 探测 |
| 故障处理 | `PrepareUnmount` 事务 + `ClearInvalidHandlesLocked` | 同左 | 复用同一链路，故障路径绕过 `client_refs` |

SPDK 方案通过主机侧用户态驱动与 DRAM 中转访问 SSD；本提案由 NPU HBM 经 UB 互联直接访问存储设备，减少 host 内存中转。两者可作为 SSD 存储方案对比。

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
| 心跳 | 沿用主线逻辑：默认 10s 间隔、1000ms 单次探测超时、3 次失败阈值；每 tick 轮询一个 OK segment |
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

## 5. Store 层路由与 Client 接入

### 5.1 UBDIO 存储提交路径

UBDIO 存储数据路径如下：

```mermaid
flowchart TD
    A[TransferSubmitter::submit] --> B{replica 类型?}
    B -->|memory| M[submitMemoryReadOperation / memcpy / TransferEngine]
    B -->|ubdio_replica| U[submitUbdioOperation]
    B -->|disk| D[submitFileReadOperation]
    U --> NI[ubdio_initiator_->OpenSegment(endpoint)]
    NI --> WP[UbdioWorkerPool::submitTask]
    WP --> IO[initiator->SubmitIO / PollCompletion]
```

`UbdioInitiator` 作为 UB 互联直通存储的 UBDIO 后端：

- 在 `CreateUbdioRuntime()` 中创建 `UbdioInitiator` 与对应 DMA allocator；
- 实现接口：`OpenSegment`、`ProbeSegment`、`GetBlockSize`、`SubmitIO`、`PollCompletion`、`RegisterMemory`、`UnregisterMemory`、`GetCapabilities`；
- 内部复用 UBDIO 的文件句柄缓存、通道/worker 与批任务管理；
- `TransferSubmitter::submitUbdioOperation`、`UbdioWorkerPool`、QoS/背压、状态查询逻辑统一复用，Store 层沿用现有线程池。

`UbdioInitiator` 的能力声明需与主线对齐：`GetBlockSize` 返回实际 UBDIO 块大小，`GetCapabilities` 的 `supports_sgl`/`dma_alignment` 用于 `submitUbdioOperation` 的对齐校验；内存注册继续遵循 `RegisterMemory`/`UnregisterMemory` 的引用计数与失败隔离约定。

### 5.2 Segment 元数据注册与挂载

**UbdioSegment 结构体**（`mooncake-store/include/types.h`）：

```cpp
struct UbdioSegment {
    UUID id{0, 0};
    std::string name{};        // 逻辑段名称
    uintptr_t base{0};         // 段起始偏移
    size_t size{0};            // 段容量（字节）
    std::string te_endpoint{}; // 远端标识：UB 互联直通存储 endpoint
    std::string device_path{}; // 本地块设备路径
    UbdioSegment() = default;
};
YLT_REFL(UbdioSegment, id, name, base, size, te_endpoint, device_path);
```

`device_path` 表示本地块设备路径，供 `UbdioInitiator` 打开该设备；该字段参与 RPC 与持久化线协议，`YLT_REFL`、`master_rpc_contract_isolation_test` 的 payload 校验值、Rust 侧 `UbdioSegment` 绑定以及 HA/snapshot 编解码均包含该字段。`te_endpoint` 表示远端标识，与 `device_path` 成对使用。

**注册与本地路径**：部署工具 / `UbdioRegisterClient`（`python3 -m mooncake.mooncake_ssd_register`）通过 `MasterClient::MountUbdioSegment` 向 master 注册 UB 互联直通存储 segment。Client 侧通过 `ubdio_device_path` 提供本地设备路径映射，由 `UbdioInitiator` 解析为本地块设备路径，并与 `UbdioRegisterClient` 的 `te_endpoint` 约定保持一致。

```mermaid
sequenceDiagram
    participant Tool as 部署工具 / UbdioRegisterClient
    participant MC as MasterClient
    participant MS as MasterService
    participant SA as SegmentPool::WriteAccess
    participant User as 用户/上层
    participant RC as RealClient
    participant NI as UbdioInitiator (ubdio)

    Note over Tool,SA: 注册流程（Master 侧）
    Tool->>MC: MountUbdioSegment(UbdioSegment{te_endpoint, device_path?}, client_id)
    MC->>MS: RPC MountUbdioSegment
    MS->>SA: MountUbdioSegment(segment, client_id)
    SA-->>MS: OK
    MS-->>MC: OK

    Note over User,NI: 客户端侧（UBDIO 后端）
    User->>RC: setup(..., ubdio_device_path=[...])
    RC->>RC: CreateUbdioRuntime() 创建 UbdioInitiator
    User->>RC: Get/Put 命中 UBDIO replica
    RC->>NI: submitUbdioOperation -> OpenSegment(transport_endpoint_)
    NI->>NI: 解析本地 device_path，经 ubdio 打开并注册 UBDIO 文件句柄
    NI-->>RC: UbdioSegmentHandle
```

### 5.3 配置与可观测性

| 配置项 | 含义 | 默认值 |
|---|---|---|
| `USE_UBDIO`（编译期） | 启用 `ubdio` 模块与 UB 互联直通存储后端；Master 的 UBDIO region 与 Client 侧 `UbdioInitiator` 均受此开关控制 | `OFF` |
| `ubdio_device_path`（setup 参数） | 客户端本地设备路径映射列表 | 空 |

心跳参数（探测间隔、单次超时、失败阈值）继续通过 `MasterServiceConfig` 注入，默认值为 10s / 1000ms / 3。segment 引用计数、容量与心跳状态通过 Metrics / `ubdio_heartbeat_states_` 观测；传输层状态查询不在本提案范围。

## 6. 与社区路线协同

- **主线统一框架**：[#6280](https://github.com/kvcache-ai/Mooncake/pull/6280) 将 Memory/CXL 与存储段统一到 `SegmentPool`；本提案基于 `SegmentPool`/`RegionCatalog` 扩展。
- **SPDK SSD 存储方案**：[#1940](https://github.com/kvcache-ai/Mooncake/issues/1940) 已关闭（stale/not planned），[#2084](https://github.com/kvcache-ai/Mooncake/pull/2084) 仍处于开放状态；定位差异见 2.3 节。
- **原合并 RFC**：[#3713](https://github.com/kvcache-ai/Mooncake/issues/3713) 已关闭（stale），其“NPU 直通存储与 Master SSD segment 管理”范围分别由 Transport 层提案与本提案承接。
- **GDS 分支**：保持既有 transport 层实现。

## 7. 后续工作

按 PR 粒度拆分，共 2 项：

1. **Master 层扩展**：在 `SegmentPool`/`RegionCatalog` 中新增 UBDIO region，增加 `client_refs` 引用计数、按 `segment_id + client_id` 的引用式卸载，以及故障路径绕过引用的清理；沿用现有心跳逻辑与参数，并增加 `UbdioProbeFn`。
2. **Client/Store 侧接入**：实现 `UbdioInitiator`（含 `ProbeSegment`）并接入 `TransferSubmitter::submitUbdioOperation`；补齐本地设备路径配置（`ubdio_device_path`，如需 `device_path` 字段同步更新线协议与绑定）；实现 `UbdioWorkerPool`；完善测试与部署文档。

## 8. 参考文献

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3713 原合并 RFC（NPU 直通存储与 Master SSD segment 管理，已关闭）](https://github.com/kvcache-ai/Mooncake/issues/3713)
- [#1940 SPDK SSD 存储方案（已关闭）](https://github.com/kvcache-ai/Mooncake/issues/1940)
- [#2084 SPDK SSD 存储支持（开放中）](https://github.com/kvcache-ai/Mooncake/pull/2084)
- [#6280 统一 Memory/CXL 与存储段到 SegmentPool](https://github.com/kvcache-ai/Mooncake/pull/6280)
