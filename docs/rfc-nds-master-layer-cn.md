# RFC: 扩展 Master 层 SegmentPool NoF 管理以支持 ub_nds 多 client 共享与 UBDIO 后端接入

## 1. 引言

本 RFC 提出面向**昇腾 910/950 芯片以及未来 UB 互联的 UB_SSD 场景**的 Master 层扩展：NPU 经 UBDIO 直接访问远端 NVMe-oF 块设备，多个 client 共享同一物理 SSD segment。当前主线使用统一的 `SegmentPool` 管理 Memory/CXL/NoF 的 segment 生命周期（`RegionKind::NOF`、`NoFRegionDriver`、`RegionCatalog`，见 [#6280](https://github.com/kvcache-ai/Mooncake/pull/6280)）；NoF 心跳默认通过当前 NoF initiator 的 `ProbeSegment` 探测。

本 RFC 提议在现有统一框架上继续扩展：

1. 在 `SegmentPool` 的 NoF region 管理中增加多 client 共享引用计数（`client_refs`）；
2. 在 Client/Store 侧通过现有 `NVMeoFInitiator` 抽象接入 `ubdio` 后端（`UbdioInitiator`），复用已有 `TransferSubmitter::submitNofOperation` 与 `NofWorkerPool`。

传输层 `ub_nds` 数据搬运（`ubdio`、Classic TE/TENT 的 `ub_nds_transport`）由独立的 Transport 层提案负责；本提案只描述 Master 层扩展与 Store 客户端接入，不依赖具体传输实现细节。

本提案与社区 SPDK NoF 路线（[#1940](https://github.com/kvcache-ai/Mooncake/issues/1940)、[#2084](https://github.com/kvcache-ai/Mooncake/pull/2084)）互补不重叠。

## 2. 背景与动机

### 2.1 当前主线的 NoF 生命周期管理

主线中 NoF 相关能力分布如下：

- **Segment 生命周期**：统一由 `SegmentPool` 管理。`SegmentPool::WriteAccess` 提供 `MountNoFSegment(const NoFSegment&, const UUID& client_id)`、`ReMountNoFSegments(...)`、`PrepareUnmount(segment_id, client_id, RegionMedia::NOF)` 与事务化 `Commit`；`SegmentPool::ReadAccess` 提供 `SnapshotNoFRegions()` 与 `GetNoFRegionOwners(name)`。`RegionCatalog` 中的 `MountedRegion` 记录 `segment`、单一 `client_id`、`status`、`kind` 与 `generation`。
- **Master RPC**：`MountNoFSegment(NoFSegment, client_id)`、`ReMountNoFSegment(segments, client_id)`、`UnmountNoFSegment(segment_id, client_id)`、`GetNoFSegmentsByName(name)`；当前卸载以 `segment_id` + `client_id` 定位，而不是 `device_name`。
- **心跳探针**：`MasterService::NoFProbeFn` 的默认实现 `DefaultProbeNofSegment` 通过 `CreateNofRuntime().initiator->ProbeSegment()` 调用当前 NoF initiator，当前默认 initiator 为 `SpdkInitiator`。
- **心跳与故障卸载**：`RunNofHeartbeatTick()` 按 `nof_heartbeat_interval_sec`（默认 10s）、`nof_heartbeat_probe_timeout_ms`（默认 1000ms）、`nof_heartbeat_failures_threshold`（默认 3）运行；每 tick 最多探测一个 OK 状态的 NoF segment（轮询并按 segment 分散首次探测），连续失败超过阈值后调用 `TryUnmountNoFSegmentByHeartbeat`，依次执行 `PrepareUnmount`、`ClearInvalidHandlesLocked`、`txn.Commit()` 并清理 `nof_heartbeat_states_`。主线没有 `ForceUnmountSegment`、`ScopedNoFSegmentAccess` 或 `MountedNoFSegment` 对象。
- **Client/Store NoF 数据路径**：`TransferSubmitter::submit` 在 NoF replica 上调用 `submitNofOperation`，经 `NVMeoFInitiator::OpenSegment(transport_endpoint_)`、`NofWorkerPool`、`SubmitIO/PollCompletion` 完成 I/O；`CreateNofRuntime()` 通过 `MC_NOF_BACKEND`（当前支持 `spdk`、`none`）选择 initiator/allocator 组合。

当前实现仍有一处不满足 `ub_nds` 需求：

1. **1:1 挂载语义 vs. 多 client 共享**：主线 `MountNoFSegment` 以 `segment.id` 去重，并对相同 `te_endpoint`、不同 `segment.id` 的挂载返回 `SEGMENT_ALREADY_EXISTS`（`MasterService::MountNoFSegment` 将其视为幂等 OK）。`MountedRegion` 只记录一个 `client_id`；`UnmountNoFSegment(segment_id, client_id)` 要求匹配该 owner。因此无法表达“多个 client 共享同一物理 SSD、最后一个引用释放时才销毁 segment”。

故障清理链路（`PrepareUnmount` 事务 + `ClearInvalidHandlesLocked` + `Commit`）已在主线实现，本提案直接复用，不引入 Drain 路径。

### 2.2 多 client 共享需求

物理 SSD 常被多个 client 同时挂载。现有“单 owner `client_id` + endpoint 唯一”的语义无法表达共享关系，重复挂载会返回已存在，卸载时也无法区分是否仍有其他 client 引用。本提案在 `SegmentPool`/`RegionCatalog` 的 NoF region 记录上引入 `client_refs` 引用计数管理生命周期：重复挂载仅增引用，卸载时引用归零才真正执行 `PrepareUnmount` + `Commit` 销毁。

### 2.3 与既有路线定位差异

| 维度 | SPDK NoF 路线（#1940/#2084） | 本提案（Master 扩展 + UBDIO backend） |
|---|---|---|
| 适用硬件 | NVIDIA GPU/SPDK 路径 | 昇腾 910/950 芯片及未来 UB 互联 UB_SSD 场景（ub_nds 路径）/ 复用既有 SPDK 路线 |
| Segment 管理 | 主线统一 `SegmentPool`（NoF RegionDriver）+ 心跳 | 在同一 `SegmentPool` 上扩展 `client_refs` |
| 多 client 挂载 | 当前单 owner，同 endpoint 返回已存在 | `client_refs` 引用计数，重复挂载仅增引用 |
| 心跳探针 | 经 `NofRuntime` 当前 initiator 探测（默认 SPDK） | 同一路径，UBDIO 后端接入后由 `UbdioInitiator::ProbeSegment` 探测 |
| 故障处理 | `PrepareUnmount` 事务 + `ClearInvalidHandlesLocked` | 复用同一链路，故障路径绕过 `client_refs` |
| 集群级共存 | GPU 节点编译 `USE_NOF` | 昇腾 910/950 及未来 UB 互联 UB_SSD 场景中的 NPU 节点编译 `USE_NOF` + `USE_UB_NDS`，共享 master 与 segment pool |

## 3. 总体架构

### 3.1 模块结构

```mermaid
graph TB
    subgraph Master["Master 层（本提案扩展）"]
        MS[MasterService] --> SP[SegmentPool<br/>NoF RegionDriver]
        SP --> RC[RegionCatalog]
        MS -. 心跳探测 .-> PROBE[当前 NoF initiator ProbeSegment]
    end
    subgraph Client["Store Client（接入 UBDIO backend）"]
        RCli[RealClient] --> MC[MasterClient]
        MC --> MS
        RCli --> CS[Client]
        CS --> TS[TransferSubmitter<br/>submitNofOperation]
        TS --> NW[NofWorkerPool]
        NW --> NI[NVMeoFInitiator<br/>UbdioInitiator / SpdkInitiator]
        NI --> UBDIO[UBDIO 用户态库]
    end
```

Master 层管理 segment 的生命周期与心跳；Client 侧沿用主线 `NVMeoFInitiator` + `NofWorkerPool` 路径，UBDIO backend 只替换 initiator 实现，Store 层路由与线程池保持不变。

### 3.2 编译期分支

| 宏 | 作用 |
|---|---|
| `USE_NOF` | 启用 Store/Master 的 NoF 框架（`NofRuntime`、`NVMeoFInitiator`、`SegmentPool` 的 NOF region、心跳） |
| `USE_UB_NDS` | 编译 `ubdio` 与 UBDIO 传输/initiator 后端；Store 侧 UBDIO NoF 需 `USE_NOF=ON` + `USE_UB_NDS=ON`，Classic TE/TENT 的 `ub_nds` transport 仅需 `USE_UB_NDS`（见 Transport 提案） |

运行时通过 `MC_NOF_BACKEND` 选择 backend 组合：`spdk`（默认）、`none`、`ubdio`。

## 4. Master 层设计

### 4.1 设计要点

| 要点 | 说明 |
|---|---|
| 寻址模型 | 块设备地址偏移寻址（`base + offset`），复用 `OffsetBufferAllocator` |
| 多 client 共享 | 在 `RegionCatalog` 的 NoF region 记录上增加 `client_refs` 集合；同一 `te_endpoint`/`segment.id` 重复挂载只增加引用 |
| 卸载语义 | `UnmountNoFSegment(segment_id, client_id)` 先按 `client_id` 减少引用；最后一个引用才执行 `PrepareUnmount` + `ClearInvalidHandlesLocked` + `Commit` |
| 心跳 | 沿用主线逻辑：默认 10s 间隔、1000ms 单次探测超时、3 次失败阈值；每 tick 轮询一个 OK segment |
| 故障处理 | 心跳超阈值时绕过 `client_refs` 清理所有引用，复用 `PrepareUnmount` 事务 + `ClearInvalidHandlesLocked`，不走 Drain |
| 心跳探针 | 沿用现有心跳逻辑：`NoFProbeFn` 默认经 `CreateNofRuntime()` 选择当前 initiator，由 `UbdioInitiator::ProbeSegment` 探测 |
| Client 透明 | 故障段 descriptor 经 `ClearInvalidHandlesLocked` 清理，client 无需感知卸载 |

### 4.2 类图

```mermaid
classDiagram
    class SegmentPool {
        +AcquireWriteAccess() WriteAccess
        +AcquireReadAccess() ReadAccess
    }
    class WriteAccess {
        +MountNoFSegment(NoFSegment, client_id) ErrorCode
        +ReMountNoFSegments(segments, client_id) ErrorCode
        +PrepareUnmount(segment_id, client_id, RegionMedia) RegionUnmountTxn
    }
    class ReadAccess {
        +SnapshotNoFRegions() vector~MountedNoFSegmentSnapshot~
        +GetNoFRegionOwners(name) vector~NoFRegionOwner~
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

    Client->>MS: MountNoFSegment(NoFSegment, client_id)
    MS->>SA: MountNoFSegment(segment, client_id)
    SA->>RC: Find(segment.id) / FindByEndpoint(te_endpoint, NOF)

    alt 同 id 已存在且状态 OK
        SA-->>MS: SEGMENT_ALREADY_EXISTS
        MS-->>Client: OK（幂等）
    else 同 endpoint 已存在（本提案扩展）
        SA->>SA: client_refs.insert(client_id)
        SA-->>MS: OK（仅增引用，不创建新 region）
        MS-->>Client: OK
    else 首次挂载
        SA->>SA: NoFRegionDriver::Open()
        SA->>SA: PublishNewRegion / 容量指标
        SA-->>MS: OK
        MS-->>Client: OK
    end

    Note over Client,SA: 卸载流程
    Client->>MS: UnmountNoFSegment(segment_id, client_id)
    MS->>SA: 按 client_id 减少 client_refs
    alt client_refs 仍非空
        SA-->>MS: OK（仅减引用）
        MS-->>Client: OK
    else 最后一个引用
        MS->>SA: PrepareUnmount(segment_id, client_id, RegionMedia::NOF)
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
    A[RunNofHeartbeatTick 探测失败超阈值] --> B[TryUnmountNoFSegmentByHeartbeat]
    B --> B1[本提案扩展：绕过 client_refs 清理全部引用]
    B1 --> C[PrepareUnmount(segment_id, client_id, NOF)]
    C --> D[ClearInvalidHandlesLocked]
    D --> D1[遍历 ObjectMetadata]
    D1 --> D2[删除匹配 segment 的副本]
    D2 --> D3{对象还有其他有效副本?}
    D3 -->|是| D4[保留对象，降级存活]
    D3 -->|否| D5[删除整个 key 数据丢失]
    D4 --> E[txn.Commit]
    D5 --> E
    E --> F[移除 region 并清理 nof_heartbeat_states_]
```

新写入自动分配到健康段（`Allocate()` 跳过非 OK 段）。Client 通过 `GetReplicaList` 切换到健康副本。

## 5. Store 层路由与 Client 接入

### 5.1 复用现有 NoF Submit 路径

主线 NoF 数据路径已是：

```mermaid
flowchart TD
    A[TransferSubmitter::submit] --> B{replica 类型?}
    B -->|memory| M[submitMemoryReadOperation / memcpy / TransferEngine]
    B -->|nof_replica| N[submitNofOperation]
    B -->|disk| D[submitFileReadOperation]
    N --> NI[nof_initiator_->OpenSegment(endpoint)]
    NI --> WP[NofWorkerPool::submitTask]
    WP --> IO[initiator->SubmitIO / PollCompletion]
```

`UbdioInitiator : public NVMeoFInitiator` 作为 UBDIO backend：

- 在 `CreateNofRuntime()` 中按 `MC_NOF_BACKEND` 选择 `UbdioInitiator` + 对应 DMA allocator（与 `SpdkInitiator` 并列），复用现有 `NofRuntime` 返回约定；
- 实现现有接口：`OpenSegment`、`ProbeSegment`、`GetBlockSize`、`SubmitIO`、`PollCompletion`、`RegisterMemory`、`UnregisterMemory`、`GetCapabilities`；
- 内部复用 UBDIO 的文件句柄缓存、通道/worker 与批任务管理；
- `TransferSubmitter::submitNofOperation`、`NofWorkerPool`、QoS/背压、状态查询逻辑全部复用，Store 层沿用现有线程池。

`UbdioInitiator` 的能力声明需与主线对齐：`GetBlockSize` 返回实际 UBDIO 块大小，`GetCapabilities` 的 `supports_sgl`/`dma_alignment` 用于 `submitNofOperation` 的对齐校验；内存注册继续遵循 `RegisterMemory`/`UnregisterMemory` 的引用计数与失败隔离约定。

### 5.2 Segment 元数据注册与挂载

**NoFSegment 结构体**（`mooncake-store/include/types.h`）：

```cpp
struct NoFSegment {
    UUID id{0, 0};
    std::string name{};        // 逻辑段名称
    uintptr_t base{0};         // 段起始偏移
    size_t size{0};            // 段容量（字节）
    std::string te_endpoint{}; // 远端标识：SPDK NVMe-oF transport string / UBDIO endpoint
    std::string device_path{}; // 本地 NVMe 块设备路径
    NoFSegment() = default;
};
YLT_REFL(NoFSegment, id, name, base, size, te_endpoint, device_path);
```

`device_path` 表示本地 NVMe 块设备路径，供 `UbdioInitiator` 打开本地设备；该字段参与 RPC 与持久化线协议，`YLT_REFL`、`master_rpc_contract_isolation_test` 的 payload 校验值、Rust 侧 `NoFSegment` 绑定以及 HA/snapshot 编解码均包含该字段。`te_endpoint` 表示远端标识，与 `device_path` 成对使用。

**注册与本地路径**：部署工具 / `NoFRegisterClient`（`python3 -m mooncake.mooncake_ssd_register`）通过 `MasterClient::MountNoFSegment` 向 master 注册 NoF segment。Client 侧通过 `nof_device_path` 提供本地设备路径映射，由 `UbdioInitiator` 解析为本地块设备路径，并与 `NoFRegisterClient` 的 `te_endpoint` 约定保持一致。

```mermaid
sequenceDiagram
    participant Tool as 部署工具 / NoFRegisterClient
    participant MC as MasterClient
    participant MS as MasterService
    participant SA as SegmentPool::WriteAccess
    participant User as 用户/上层
    participant RC as RealClient
    participant NI as UbdioInitiator (ubdio)

    Note over Tool,SA: 注册流程（Master 侧）
    Tool->>MC: MountNoFSegment(NoFSegment{te_endpoint, device_path?}, client_id)
    MC->>MS: RPC MountNoFSegment
    MS->>SA: MountNoFSegment(segment, client_id)
    SA-->>MS: OK
    MS-->>MC: OK

    Note over User,NI: 客户端侧（UBDIO backend）
    User->>RC: setup(..., nof_device_path=[...])
    RC->>RC: CreateNofRuntime() 依据 MC_NOF_BACKEND=ubdio 创建 UbdioInitiator
    User->>RC: Get/Put 命中 NoF replica
    RC->>NI: submitNofOperation -> OpenSegment(transport_endpoint_)
    NI->>NI: 解析本地 device_path，经 ubdio 打开并注册 UBDIO 文件句柄
    NI-->>RC: NofSegmentHandle
```

### 5.3 配置与可观测性

| 配置项 | 含义 | 默认值 |
|---|---|---|
| `USE_NOF`（编译期） | 启用 Store/Master NoF 框架 | `OFF` |
| `USE_UB_NDS`（编译期） | 启用 `ubdio` 与 UBDIO 后端；Store UBDIO NoF 需同时开启 `USE_NOF` | `OFF` |
| `MC_NOF_BACKEND`（运行期） | NoF backend 选择：`spdk`（默认）、`none`、`ubdio` | `spdk` |
| `nof_device_path`（setup 参数） | 客户端本地设备路径映射列表 | 空 |

心跳参数（探测间隔、单次超时、失败阈值）继续通过 `MasterServiceConfig` 注入，默认值为主线的 10s / 1000ms / 3。segment 引用计数、容量与心跳状态通过 Metrics / `nof_heartbeat_states_` 观测；传输层状态查询不在本提案范围。

## 6. 与社区路线协同

- **主线统一框架**：[#6280](https://github.com/kvcache-ai/Mooncake/pull/6280) 将 Memory/CXL/NoF 统一到 `SegmentPool`；本提案基于 `SegmentPool`/`RegionCatalog` 扩展。
- **既有 NoF 能力**：[#2143](https://github.com/kvcache-ai/Mooncake/pull/2143) 提供 NoF segment 元数据与心跳，[#2172](https://github.com/kvcache-ai/Mooncake/pull/2172) 提供 SPDK NoF worker pool；本提案复用这些能力，扩展多 client 引用计数和 UBDIO backend。
- **SPDK 路线**：[#1940](https://github.com/kvcache-ai/Mooncake/issues/1940) 已关闭（stale/not planned），[#2084](https://github.com/kvcache-ai/Mooncake/pull/2084) 仍处于开放状态；定位差异见 2.3 节。
- **原合并 RFC**：[#3713](https://github.com/kvcache-ai/Mooncake/issues/3713) 已关闭（stale），其“NPU 直连 NVMe-oF transport + Master SSD segment 管理”范围分别由 Transport 层提案与本提案承接。
- **GDS 分支**：保持既有 transport 层实现。

## 7. 后续工作

按 PR 粒度拆分，共 2 项：

1. **Master 层扩展**：在 `SegmentPool`/`RegionCatalog` 中为 NoF region 增加 `client_refs` 引用计数、按 `segment_id + client_id` 的引用式卸载，以及故障路径绕过引用的清理；保持现有心跳逻辑与参数不变。
2. **Client/Store 侧接入**：实现 `UbdioInitiator : public NVMeoFInitiator`（含 `ProbeSegment`）并在 `CreateNofRuntime()` 中按 `MC_NOF_BACKEND` 注册，使现有默认探针路径自动使用 UBDIO initiator；补齐本地设备路径配置（`nof_device_path`，如需 `device_path` 字段同步更新线协议与绑定）；复用 `submitNofOperation`/`NofWorkerPool`；完善测试与部署文档。

## 8. 参考文献

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3713 原合并 RFC（NPU 直连 NVMe-oF transport + Master SSD segment 管理，已关闭）](https://github.com/kvcache-ai/Mooncake/issues/3713)
- [#1940 SSD Pool over NVMe-oF（已关闭）](https://github.com/kvcache-ai/Mooncake/issues/1940)
- [#2084 NVMe-oF SSD cache support（开放中）](https://github.com/kvcache-ai/Mooncake/pull/2084)
- [#2143 feat(store): add NoF segment metadata management](https://github.com/kvcache-ai/Mooncake/pull/2143)
- [#2172 feat(store): add SPDK NoF worker pool](https://github.com/kvcache-ai/Mooncake/pull/2172)
- [#6280 Unify Memory/CXL and NoF onto SegmentPool](https://github.com/kvcache-ai/Mooncake/pull/6280)
