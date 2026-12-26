# RFC: 引入 UBDIO Transport 以支持昇腾 950 通过 UB 互联直通存储

## 1. 引言

本 RFC 提议为 Mooncake Transfer Engine 提供 UBDIO 传输能力，面向**昇腾 950 芯片**：昇腾 NPU 通过 UBDIO 用户态库，在 NPU HBM 与经 UB 互联直通访问的块设备之间直接发起 DMA，扩展 KV Cache 的远端 SSD 容量。

命名与边界约定如下：

- **组件与传输名称**：UBDIO（代码标识 `ubdio`）；
- **代码模块**：`ubdio`，提供与传输框架无关的异步 I/O 能力；
- **传输实现**：`ubdio_transport`，作为独立 transport 实现；
- **覆盖范围**：Classic Transfer Engine（TE）路径与 TENT 路径。两者共享 `ubdio` 模块，但各自适配所在框架的传输契约，不引入统一的公共 transport 抽象基类。

本提案通过独立编译开关 `USE_UBDIO` 启用。

## 2. 背景与动机

### 2.1 UBDIO 能力

UBDIO 是昇腾平台（本提案面向 950 芯片）的 NPU 直通存储用户态库，将 NPU HBM 与经 UB 互联直通的存储设备之间的数据搬运下放到硬件 DMA，避免 host 内存中转。

UBDIO 暴露的通道具有**线程独占、单块设备句柄绑定**语义；这一约束直接决定了 `ubdio` 的文件上下文、worker 与队列模型。

### 2.2 目标定位

本 RFC 的目标定位是对现有 UB 能力的补充：现有 UB 能力缺少直通存储能力，本 RFC 补齐该能力，使 NPU 可通过 UBDIO 在 HBM 与经 UB 互联直通的块设备之间直接完成 DMA。

## 3. 总体方案

### 3.1 组件划分

```mermaid
graph TB
    subgraph Classic["Classic Transfer Engine"]
        MT[MultiTransport] --> T1[UBDIOTransport<br/>ubdio_transport]
    end
    subgraph TENT["TENT"]
        SEL[TransportSelector] --> T2[UBDIOTransport<br/>tent/transport/ubdio]
    end
    subgraph Core["UBDIO 用户态库"]
        LIFE[生命周期与设备上下文]
        FH[文件句柄缓存]
        BATCH[批任务与完成管理]
        CHAN[AIO Channel 与 Worker 调度]
    end
    T1 --> Core
    T2 --> Core
    Core --> HBM[(NPU HBM / Host DDR)]
    Core --> DEV[(经 UB 互联直通的存储设备)]
```

- UBDIO 提供与传输框架无关的块设备异步 I/O 能力，不定义统一的 transport 抽象；
- Classic TE 与 TENT 各自实现自己的 `Transport` 接口，并将请求语义映射到 `ubdio`；
- 两者共享 `ubdio` 模块，传输实现相互独立。

### 3.2 代码边界与命名

| 项目 | Classic TE | TENT |
|---|---|---|
| 组件名 | `ubdio` | `ubdio` |
| 传输类 | `UBDIOTransport` | `UBDIOTransport` |
| 传输名称 / 协议名 | `ubdio` | `ubdio` |
| 代码位置 | `include/transport/ubdio_transport/`、`src/transport/ubdio_transport/` | `tent/include/tent/transport/ubdio/`、`tent/src/transport/ubdio/` |
| 编译开关 | `USE_UBDIO` | `USE_UBDIO` |
| 段模型 | 独立 `ubdio` 协议的存储段（块设备）描述 | TENT `SegmentType::File` |

UBDIO 作为两者的公共代码模块（独立目录/命名空间 `ubdio`），提供文件/缓冲句柄、通道与批任务管理，避免 UBDIO API 细节扩散到各传输实现。

## 4. UBDIO 模块设计与接入

### 4.1 API

| 能力域 | UBDIO API | 职责 |
|---|---|---|
| 生命周期 | `UBDIO_DriverOpen` / `UBDIO_DriverClose` | 进程级引用计数管理；首次使用时初始化，所有通道销毁后反初始化；管理 ACL 设备上下文；`UBDIO_DriverOpen` 不接收 device ID 参数 |
| 内存注册 | `UBDIO_BufRegister` / `UBDIO_BufDeregister` | 维护本地缓冲注册状态与引用计数，供多引擎/多 transport 共享 |
| 文件注册 | `UBDIO_FileRegister` / `UBDIO_FileDeregister` | 打开本地块设备 fd，缓存并管理 UBDIO 文件句柄 |
| 同步读写 | `UBDIO_Read` / `UBDIO_Write` | 单请求同步读写；transport 主数据路径采用批量异步接口 |
| 批量通道 | `UBDIO_BatchIOSetup` / `UBDIO_BatchIODestroy` | 为每个 worker 线程懒创建批处理通道，保证通道只归属创建线程且只服务单块设备句柄 |
| 批量提交 | `UBDIO_BatchIOSubmit` | 将批描述符转换为 UBDIO 批量请求，处理 `-EAGAIN` 背压 |
| 完成回收 | `UBDIO_BatchIOGetStatus` / `UBDIO_BatchIOPoll` / `UBDIO_BatchIOAvailable` / `UBDIO_BatchIODrain` | `GetStatus` 等待/获取完成状态，`Poll` 回收完成事件并回填至任务状态，`Available` 查询可回收完成项，`Drain` 取消/排空在途请求；退出前排空通道 |

### 4.2 执行模型

**初始化与设备上下文**

- UBDIO 初始化是进程级行为；`ubdio` 对初始化和缓冲注册采用引用计数，支持同一进程内多个传输实例并存；
- `UBDIO_DriverOpen` 不接收 device ID 参数，设备上下文由缓冲属性识别；未显式配置设备时通过 ACL 获取当前设备，worker 线程在使用 UBDIO 前需绑定相同的设备上下文；
- 关闭顺序统一为：停止 worker 并排空批量通道 → 注销文件/缓冲 → `UBDIO_DriverClose`。

**文件与通道**

- 每个本地块设备路径对应一个文件句柄条目，生命周期由 `ubdio` 统一管理并在卸载/析构时注销；
- UBDIO channel 与被访问的块设备文件句柄一一绑定；`ubdio` 按文件句柄划分 worker 组，确保每个 worker 线程始终服务同一块设备句柄。

**任务、提交与完成**

- 每个批次维护一个描述符，记录 item、opcode、目标文件句柄及对应上层任务；
- 同一批次内所有 item 共享同一个 `(块设备句柄, opcode)`；上层多次追加提交时，只提交尚未下发的 item；
- 提交采用滑动窗口：通道有空位时直接下发，遇到 `-EAGAIN` 时先回收完成事件释放槽位再重试；
- 完成事件按请求携带的标识回填到对应描述符的任务状态；查询状态只读取已回填结果，不在查询路径上访问 channel。

**错误与资源生命周期**

- 通道创建失败、提交硬错误时，将受影响区间的任务标记为失败，不阻塞其他描述符；
- 批次释放前要求其所有请求已进入终态，避免完成事件回填到已释放的描述符；
- worker 线程在返回前负责排空并销毁其线程独占通道。

### 4.3 提交流程

```mermaid
sequenceDiagram
    participant App as Application
    participant T as UBDIOTransport
    participant U as UBDIO
    participant W as Device Worker

    App->>T: submitTransfer / submitTransferTask
    T->>U: 追加批描述符 item，解析段与本地路径
    T->>U: 获取/创建文件句柄
    T->>W: 按块设备句柄将描述符入队
    T-->>App: Status::OK
    W->>U: 以线程独占 channel 提交未下发的 item
    U->>U: UBDIO_BatchIOSubmit（必要时回收完成项后重试）
    U-->>W: 完成事件
    W->>U: UBDIO_BatchIOPoll 回填任务状态
    App->>T: getTransferStatus
    T->>U: 读取任务状态
    T-->>App: WAITING / COMPLETED / FAILED
```

- **分配与释放**：`allocateBatchID` 分配批次描述符，`freeBatchID` 在所有请求进入终态后释放；按主线 `Transport` 契约，`freeBatchID` 可能因完成回调尚未结束而返回 `BatchBusy`，调用方需按现有延迟清理机制重试；
- **切片映射**：`submitTransferTask` 依据段内文件缓冲范围拆分请求，计算本地文件偏移与长度，生成 UBDIO item；同批次只允许单一块设备句柄与单一 opcode；
- **内存注册**：`registerLocalMemory` 首次调用时初始化 UBDIO 并注册缓冲，`unregisterLocalMemory` 对称注销；两条路径通过 `ubdio` 的引用计数与多实例共享；
- **状态查询**：`getTransferStatus` 汇总该 task 对应切片的终态并计算已传输字节数，不访问 channel，可被周期轮询；
- **失败语义**：段描述缺失、协议不匹配、本地路径无效、文件句柄创建失败或提交硬错误时，返回错误或仅将对应任务置为失败，不影响其他批次的资源。

### 4.4 TENT 与 Classic TE 的差异

TENT 由运行时统一负责请求合并、选路、分片、失败切换与指标统计；UBDIO 后端只实现数据面搬运，不复制 TENT 的控制逻辑，也不复用 Classic TE 的 `Slice`/`BatchID` 语义。

| 差异点 | Classic TE | TENT |
|---|---|---|
| 传输接口 | `UBDIOTransport` 实现 Classic TE 的 `Transport` 接口（batch、submission、status、memory registration 等），`getName()` 返回 `ubdio` | `UBDIOTransport` 继承 `tent::Transport`，只负责数据面，控制面由 TENT 运行时负责 |
| 段模型 | 独立 `ubdio` 协议段描述，使用独立的 `ubdio_buffers` 字段（`file_path`、`length`、`local_path_map`） | 复用 `SegmentType::File` 与 `FileSegmentDesc`（路径 + 偏移），不引入 Classic TE 协议字段 |
| 接入与加载 | `MultiTransport::installTransport()` 提供 UBDIO 分支，启用 `USE_UBDIO` 时安装 | 在 `kNumTransportTypes` 哨兵之前新增 `TransportType::UBDIO`（既有枚举值不变，名称 `ubdio`）；`transport_loader` 按 `transports/ubdio/enable`（默认关闭）加载并放入 `transport_list_[UBDIO]`；构建目标 `tent_xport_ubdio` 加入 `tent_transport_all` |
| 选路与契约 | 由协议名 `ubdio` 选择，按 `(segment_id, buffer_id)` 缓存文件句柄 | `SegmentType::File` 默认策略加入 `ubdio`，`getSupportedTransports` 纳入 `UBDIO`；声明 `dram_to_file`/`gpu_to_file` 能力；`submitTransferTasks` 采用 all-or-nothing 校验；SubBatch 预留任务槽位；`install`/`quiesce`/`uninstall` 管理生命周期；状态终态稳定不回退 |
| 共享 | 复用 `ubdio` 模块与 API | 复用 `ubdio` 模块与 API；不共享公共 transport 基类 |

## 5. 对现有 Mooncake 框架的影响

### 5.1 前后差异

| 方面 | 引入前 | 引入后 |
|---|---|---|
| 编译与依赖 | 无 UBDIO 传输，默认构建不包含 UBDIO/AscendCL | 新增 `USE_UBDIO` 开关（默认关闭）；开启后编译 `ubdio`/`ubdio_transport` 并链接 UBDIO 与 AscendCL |
| Classic TE | 无 `ubdio` transport 与 `ubdio` 协议段 | 新增独立 `UBDIOTransport`、`MultiTransport` 安装分支与 `ubdio` 协议段描述；既有 transport 接口与行为不变 |
| TENT | `TransportType` 不含 UBDIO | 在 `kNumTransportTypes` 前新增 `UBDIO`（既有枚举值不变）；`transport_loader` 默认关闭，按配置加载；启用后 `SegmentType::File` 选路策略纳入 `ubdio`，`getSupportedTransports` 返回 `UBDIO` |
| 元数据与协议 | 现有协议段的编码/比较/dump 分支 | 新增 `ubdio_buffers` 与 `ubdio` 协议分支的编解码、比较、dump 和测试；既有协议字段保持不变 |
| C API / Python | 既有 `TRANSPORT_*` 常量与绑定 | 新增 UBDIO 常量与绑定，既有取值不变 |
| 运行时行为 | 原有内存与存储段数据路径 | UBDIO 仅在启用开关并由 UBDIO 段/传输类型选择时进入；未启用时原有路径不经过新代码，启用后失败仅影响对应任务 |

### 5.2 是否破坏现有结构

不破坏现有结构。该方案属于增量扩展：未启用 `USE_UBDIO` 时不注册新 transport、不改变默认选路与行为；启用后通过新增枚举值（保留既有值）、独立 transport 实现及独立 `ubdio` 协议分支接入，不修改现有 `Transport` 接口、段和缓冲的语义。需要同步协议编解码、C API/Python 绑定与选路测试。

## 6. 后续工作

按提交顺序拆分为两个阶段：

1. **Classic TE 的 UBDIO transport**：完成 `ubdio` 模块与独立的 `ubdio_transport`，补齐 `ubdio` 协议段描述、构建开关与测试；作为首个 PR 提交。
2. **TENT 的 UBDIO transport**：注册 `TransportType::UBDIO`、加载与选路接入，按 TENT 的 `Transport` 契约实现子批次、all-or-nothing 提交、状态发布、内存注册与 `quiesce`，复用 `ubdio` 模块。待第 1 项合入后提交。

## 7. 参考文献

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3713 原合并 RFC（NPU 直通存储与 Master SSD segment 管理，已关闭）](https://github.com/kvcache-ai/Mooncake/issues/3713)
- [#3282 TENT native UB foundation and URMA resource management](https://github.com/kvcache-ai/Mooncake/pull/3282)
- [#3796 TENT native UB endpoint bootstrap and READ/WRITE data path](https://github.com/kvcache-ai/Mooncake/pull/3796)
- TENT overview: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/overview.md
- TENT transport selector: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/transport-selector.md
