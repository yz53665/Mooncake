# RFC: 引入 UBDIO Transport 以支持昇腾 950 的 NPU 直连 NVMe-oF 存储

## 1. 引言

本 RFC 提议为 Mooncake Transfer Engine 提供 UBDIO 传输能力，面向**昇腾 950 芯片**：昇腾 NPU 通过 UBDIO 用户态库，在 NPU HBM 与经 UB 互联访问的 NVMe-oF 块设备之间直接发起 DMA，扩展 KV Cache 的远端 SSD 容量。

命名与边界约定如下：

- **组件与传输名称**：UBDIO（代码标识 `ubdio`）；
- **代码模块**：`ubdio`，提供与传输框架无关的异步 I/O 能力；
- **传输实现**：`ubdio_transport`，从 `nvmeof_transport` 中独立出来，不与 GDS/CUDA 路径共用编译分支；
- **覆盖范围**：Classic Transfer Engine（TE）路径与 TENT 路径。两者共享 `ubdio` 模块，但各自适配所在框架的传输契约，不引入统一的公共 transport 抽象基类；

本提案通过独立编译开关 `USE_UBDIO` 启用，不依赖 `USE_NVMEOF`、CUDA 或 SPDK。

## 2. 背景与动机

### 2.1 UBDIO 能力

UBDIO 是昇腾平台（本提案面向 950 芯片）的 NPU 直连存储用户态库，与 NVIDIA GDS 角色对等：将 NPU HBM 与 NVMe 设备之间的数据搬运下放到硬件 DMA，避免 host 内存中转。

UBDIO 块设备接口能力域如下：

- **进程级生命周期**：`UBDIO_DriverOpen` / `UBDIO_DriverClose`；`UBDIO_DriverOpen` 不再接收 device ID 参数，设备上下文由缓冲属性识别；
- **内存注册**：`UBDIO_BufRegister` / `UBDIO_BufDeregister`，支持 NPU HBM 与 Host DDR；
- **文件/块设备注册**：`UBDIO_FileRegister` / `UBDIO_FileDeregister`，以 fd 构造 UBDIO 文件句柄；
- **同步读写**：`UBDIO_Read` / `UBDIO_Write`，提供单请求同步读写能力，transport 主数据路径以批量异步接口为主；
- **批量通道与提交**：`UBDIO_BatchIOSetup` / `UBDIO_BatchIOSubmit` / `UBDIO_BatchIODestroy`；
- **完成查询与排空**：`UBDIO_BatchIOGetStatus` / `UBDIO_BatchIOPoll` / `UBDIO_BatchIOAvailable` / `UBDIO_BatchIODrain`，分别用于等待/获取完成状态、轮询完成事件、查询可回收完成项以及取消/排空在途请求；
- **批量请求模型**：请求由块设备句柄、opcode、多个 `{buf, device_offset, length}` item 及 `user_data` 组成，完成事件通过 `user_data` 回传结果与错误码。

UBDIO 暴露的通道具有**线程独占、单块设备句柄绑定**语义；这一约束直接决定了 `ubdio` 的文件上下文、worker 与队列模型。

### 2.2 现有路径与问题

- **Classic TE**：主线 `nvmeof_transport` 仅提供基于 cuFile 的 GDS 分支，依赖 `USE_NVMEOF` 与 CUDA；仓库中不存在独立的昇腾直连存储 transport。
- **TENT**：主线已具备动态选路（`TransportSelector`）、存储段（`SegmentType::File`，GDS/io_uring）以及面向内存段（`SegmentType::Memory`）的原生 UB/URMA transport，但缺少面向 NVMe-oF 块设备的 NPU 直连存储后端。
- **UBDIO 分支的耦合问题**：若将块设备直连存储作为 `nvmeof_transport` 的条件分支实现，会与 NVMe-oF/GDS 协议及编译宏耦合，且无法自然覆盖 TENT；批量 I/O 接口模型也无法体现通道化异步模型的线程与生命周期约束。

因此需要将块设备直连存储能力抽取为独立的 `ubdio` 模块与 `ubdio_transport`，并分别在 Classic TE 与 TENT 中接入。

### 2.3 与其他路线的关系

| 路径 | 硬件与层次 | 底层能力 | 数据路径 | 启用方式 |
|---|---|---|---|---|
| GDS 分支 | NVIDIA GPU，Classic TE | cuFile / GDS | GPU/CPU ↔ 文件 | `USE_NVMEOF` |
| SPDK NoF | NVIDIA/SPDK，Store 层 | SPDK 用户态驱动 | DRAM ↔ NoF SSD | `USE_NOF` |
| TENT UB | 主机/设备网络，TENT 内存段 | URMA/UB | 内存 ↔ 内存 | `USE_UB` |
| **本提案 UBDIO** | **昇腾 950 芯片，Classic TE 与 TENT** | **UBDIO** | **NPU HBM / Host DDR ↔（经 UB 互联）NVMe-oF 块设备** | **`USE_UBDIO`** |

UBDIO 与 TENT 的 `UB` transport 面向不同场景：前者是存储段（TENT `SegmentType::File`，本提案为块设备路径）transport，后者是内存段（`SegmentType::Memory`）网络 transport，二者在 TransportType、配置与选路上相互独立。

这里 TENT 的“文件段”指 `SegmentType::File` / `FileSegmentDesc` 这一存储段模型，按路径和偏移寻址文件或块设备，并不要求底层存在文件系统；本提案 UBDIO 传入的是块设备路径（如 `/dev/nvmeXnY`）。TENT 只有 Memory 与 File 两类段类型，File 段按“路径 + 偏移”描述存储介质（普通文件或块设备），因此 UBDIO 作为块设备存储 transport 复用 `SegmentType::File` / `FileSegmentDesc`。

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
    Core --> DEV[(本地 NVMe 块设备 / NVMe-oF 远端设备)]
```

- UBDIO 提供与传输框架无关的块设备异步 I/O 能力，不定义统一的 transport 抽象；
- Classic TE 与 TENT 各自实现自己的 `Transport` 接口，并将请求语义映射到 `ubdio`；
- `nvmeof_transport` 保留 GDS 能力，块设备直连存储能力由独立的 `ubdio_transport` 承载。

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

## 4. UBDIO 模块设计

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
- 所有批量通道必须先调用 `UBDIO_BatchIODrain` 排空，再调用 `UBDIO_BatchIODestroy` 销毁，最后执行 `UBDIO_DriverClose` 和缓冲注销。

**文件与目标**

- 每个本地块设备路径对应一个文件句柄条目，生命周期由 `ubdio` 统一管理并在卸载/析构时注销；
- UBDIO channel 与被访问的块设备文件句柄一一绑定；`ubdio` 按文件句柄划分 worker 组，确保每个 worker 线程始终服务同一块设备句柄。

**任务、提交与完成**

- 每个批次维护一个描述符，记录 item、opcode、目标文件句柄及对应上层任务；
- 同一批次内所有 item 共享同一个 `(块设备句柄, opcode)`；上层多次追加提交时，只提交尚未下发的 item，避免重复提交已下发区间；
- 提交采用滑动窗口：通道有空位时直接下发，遇到 `-EAGAIN` 时先回收完成事件释放槽位再重试；
- 完成事件按请求携带的标识回填到对应描述符的任务状态；查询状态只读取已回填结果，不在查询路径上访问 channel。

**错误与资源生命周期**

- 通道创建失败、提交硬错误时，将受影响区间的任务标记为失败，不阻塞其他描述符；
- 批次释放前要求其所有请求已进入终态，避免完成事件回填到已释放的描述符；
- worker 线程在返回前负责排空并销毁其线程独占通道；
- 关闭顺序统一为：停止 worker 并排空批量通道 → 注销文件/缓冲 → `UBDIO_DriverClose`。

## 5. Classic TE：UBDIO transport

### 5.1 接入方式

- `UBDIOTransport` 作为独立 transport 实现 Classic TE 的 `Transport` 接口（`allocateBatchID`/`freeBatchID`/`submitTransfer`/`submitTransferTask`/`getTransferStatus`/`registerLocalMemory`/`unregisterLocalMemory` 等），`getName()` 返回 `ubdio`；
- `MultiTransport::installTransport()` 提供 UBDIO 分支，由 `TransferEngine` 在编译启用 `USE_UBDIO` 时安装；不依赖 `USE_NVMEOF`/`USE_CUDA`；
- `USE_UBDIO` 编译 `ubdio_transport` 与 `ubdio` 源文件，链接 AscendCL 与 UBDIO 用户态库；为无硬件环境提供测试用 stub，stub 仅用于构建与单元测试，不进入生产路径。

### 5.2 段描述与本地路径

- 以独立协议名 `ubdio` 发布段描述，与既有 `nvmeof` 协议隔离；
- `TransferMetadata::SegmentDesc` 按协议使用不同缓冲字段（内存协议使用 `buffers`，`nvmeof` 协议使用 `nvmeof_buffers`），`transfer_metadata.cpp` 按 `protocol` 分支编解码；`NVMeoFBufferDesc` 包含 `file_path`、`length`、`local_path_map`。`ubdio` 协议在 `SegmentDesc` 中使用 `ubdio_buffers` 承载块设备缓冲描述（`file_path`、`length`、`local_path_map`），`encodeSegmentDesc`/`decodeSegmentDesc`、dump、协议比较与相关测试覆盖该协议分支。
- 段描述沿用现有 `nvmeof` 文件缓冲语义：逻辑 `file_path`、`length`、`local_path_map`；每个 client 根据 `local_path_map[local_server_name]` 解析本地块设备路径；
- `ubdio_transport` 按 `(segment_id, buffer_id)` 缓存 `ubdio` 文件句柄，首次使用时打开本地路径并注册 UBDIO 句柄。

### 5.3 提交流程与语义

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

- **分配与释放**：`allocateBatchID` 分配批次描述符，`freeBatchID` 在所有请求进入终态后释放；按主线 `Transport` 契约，`freeBatchID` 可能因完成回调尚未结束而返回 `BatchBusy`，调用方需按现有 MultiTransport 延迟清理机制重试；
- **切片映射**：`submitTransferTask` 依据段内文件缓冲范围拆分请求，计算本地文件偏移与长度，生成 UBDIO item；同批次只允许单一块设备句柄与单一 opcode；
- **内存注册**：`registerLocalMemory` 首次调用时初始化 UBDIO 并注册缓冲，`unregisterLocalMemory` 对称注销；两条路径通过 `ubdio` 的引用计数与多实例共享；
- **状态查询**：`getTransferStatus` 汇总该 task 对应切片的终态并计算已传输字节数，不访问 channel，可被周期轮询；
- **失败语义**：段描述缺失、协议不匹配、本地路径无效、文件句柄创建失败或提交硬错误时，返回错误或仅将对应任务置为失败，不影响其他批次的资源。

## 6. TENT：UBDIO transport

### 6.1 适配原则

TENT 由运行时统一负责请求合并、选路、分片、失败切换与指标统计；UBDIO 后端只实现数据面搬运，不复制 TENT 的控制逻辑，也不复用 Classic TE 的 `Slice`/`BatchID` 语义。

### 6.2 接入点

| 接入点 | 方案 |
|---|---|
| TransportType | `tent/common/types.h` 的枚举在 `kNumTransportTypes` 哨兵之前包含 `UBDIO`，名称映射为 `"ubdio"`；既有枚举值保持不变。C API 常量（`transfer_engine.h` 的 `TRANSPORT_*`）与 Python 绑定包含对应取值 |
| 传输实现 | `tent/include/tent/transport/ubdio/` 与 `tent/src/transport/ubdio/`，类 `UBDIOTransport` 继承 `tent::Transport` |
| 构建 | `tent_xport_ubdio` 目标由 `USE_UBDIO` 控制，链接 `ubdio`、AscendCL 与 UBDIO 库，并加入 `tent_transport_all` 及 transport 链接列表 |
| 加载 | `transport_loader` 在 `USE_UBDIO` 下根据 `transports/ubdio/enable`（默认关闭）创建并放入 `transport_list_[UBDIO]` |
| 选路 | `SegmentType::File` 默认策略（当前 `{GDS, IOURING}`）加入 `ubdio`，例如 `["ubdio", "gds", "io_uring"]`；`getSupportedTransports` 纳入 `UBDIO` |
| 存储段（File） | 消费 TENT 的 `SegmentType::File` 与 `FileSegmentDesc` 中的路径（`FileBufferDesc.path`/`length`/`offset`，本提案为块设备路径），不引入 Classic TE 的协议字段 |

### 6.3 TENT Transport 契约

- **能力声明**：声明 `dram_to_file`（Host DDR）与 `gpu_to_file`（NPU HBM；当前 TENT 的 `AscendPlatform` 将 NPU 内存映射为 `MTYPE_CUDA`，因此走 `gpu_to_file` 判定）；TENT 的 `SegmentType::File` 选路据此判断 `ubdio` 是否可用；未满足条件时不可过度声明，保证失败时可回退到 GDS/io_uring 等其他存储 transport。
- **install / uninstall / quiesce**：`install` 保存控制面与配置并初始化 `ubdio`；`quiesce` 在内存与段资源释放前排空在途 I/O、停止 worker 并销毁 channel；`uninstall` 完成最终注销。
- **allocateSubBatch / freeSubBatch**：SubBatch 在分配时预留 `max_size` 个任务槽位，提交阶段只追加任务并保持任务地址稳定；`size()` 返回已追加任务数；释放前保证所有任务终态。
- **submitTransferTasks（all-or-nothing）**：提交前完成全部校验（容量、段类型、文件路径、对齐、内存注册状态、目标句柄可用性），校验失败时不追加任务、不产生任何 I/O；校验通过后按请求顺序追加任务并调度。该约束保证 TENT 在失败时可以安全切换其他后端而不产生重复执行。
- **getTransferStatus**：只读、可重复轮询；先写入 `transferred_bytes`，再发布 `TransferStatusEnum::COMPLETED`；终态稳定不回退。
- **addMemoryBuffer / removeMemoryBuffer**：对可被 UBDIO 访问的本地缓冲（NPU HBM、Host DDR）调用 `UBDIO_BufRegister`/`UBDIO_BufDeregister`，并将 `UBDIO` 登记到该缓冲的可用 transport；其他位置不声明能力。
- **状态发布**：由 `ubdio` 回填的完成状态映射为 TENT `TransferStatusEnum`，将完成事件转换为任务终态，供 TENT 的轮询与失败切换使用。

## 7. 实测数据

以下实测数据在 **950DT** 环境下测试，负载为 **GLM5.3 w4a4c8**；DDR 基线使用 `Ascend_Direct_Transport`，UBDIO 为本提案的块设备路径。

### 7.1 整网端到端性能

同容量场景下，UBDIO 的 TTFT 均值相比 DDR 降低 44.42%，吞吐（TPS 含 cached）提升 31.53%；相比 DDR+SSD 降低 61.25%，吞吐（TPS 含 cached）提升 67.05%。

| 指标 | DDR | DDR+SSD | UBDIO |
|---|---:|---:|---:|
| TTFT 均值 (s) | 12.60 | 18.07 | 7.00 |
| 命中率 (%) | 98.96 | 98.95 | 98.96 |
| QPS | 1.55 | 1.22 | 2.03 |
| TPS（含 cached） | 206,838 | 162,857 | 272,054 |
| TPS（不含 cached） | 1,655 | 1,308 | 2,179 |

| 对比项 | UBDIO vs DDR+SSD | UBDIO vs DDR |
|---|---:|---:|
| TTFT 降幅 | 61.25% | 44.42% |
| 命中率差值 (pp) | 0.00 | -0.00 |
| TPS（含 cached）提升 | 67.05% | 31.53% |
| TPS（不含 cached）提升 | 66.54% | 31.67% |
| QPS 提升 | 66.13% | 31.50% |

UBDIO 相比 DDR 的性能优势主要来自更高的带宽利用率；两者命中率基本持平。

### 7.2 Mooncake benchmark 传输性能

按 GLM5.3 w4a4c8 模型负载构造请求（以 83968B/slice 等效），使用 Mooncake benchmark 对比 DDR（`Ascend_Direct_Transport`）与 UBDIO 块设备路径的 put/get 性能：

| 传输 | 模式 | key 数量 | 总 slice 数量 | total submit (ms) | total completion (ms) | 读写带宽 (GB/s) |
|---|---|---:|---:|---:|---:|---:|
| DDR | put | 1 | 120 | 0.00 | 1.00 | 9.38 |
| DDR | put | 50 | 6,000 | 1.00 | 24.20 | 19.39 |
| DDR | put | 100 | 12,000 | 2.40 | 48.60 | 19.31 |
| DDR | put | 1,000 | 120,000 | 27.20 | 575.70 | 16.30 |
| DDR | put | 2,737 | 328,440 | 86.00 | 1,178.00 | 21.80 |
| DDR | get | 1 | 120 | 0.00 | 1.00 | 9.38 |
| DDR | get | 50 | 6,000 | 1.00 | 23.90 | 19.63 |
| DDR | get | 100 | 12,000 | 2.00 | 65.40 | 14.35 |
| DDR | get | 1,000 | 120,000 | 24.00 | 696.40 | 13.48 |
| DDR | get | 2,737 | 328,440 | 71.50 | 1,677.00 | 15.32 |
| UBDIO | put | 1 | 120 | 0.97 | 94.54 | 0.10 |
| UBDIO | put | 50 | 6,000 | 2.89 | 102.46 | 4.58 |
| UBDIO | put | 100 | 12,000 | 6.26 | 139.94 | 6.71 |
| UBDIO | put | 1,000 | 120,000 | 38.88 | 370.60 | 25.32 |
| UBDIO | put | 2,737 | 328,440 | 106.78 | 756.41 | 33.96 |
| UBDIO | get | 1 | 120 | 0.06 | 3.84 | 2.44 |
| UBDIO | get | 50 | 6,000 | 1.45 | 15.66 | 29.97 |
| UBDIO | get | 100 | 12,000 | 3.04 | 28.22 | 33.25 |
| UBDIO | get | 1,000 | 120,000 | 32.60 | 259.41 | 36.18 |
| UBDIO | get | 2,737 | 328,440 | 89.44 | 668.55 | 38.42 |

小批量（key 数量少）时 UBDIO 的单次提交/完成开销更明显；随批量增大，UBDIO 的稳态带宽和完成时间占优，在 2,737 key 时 put/get 带宽分别达到 33.96 GB/s 与 38.42 GB/s。UBDIO 相比 DDR 更优主要来自更高的带宽利用率。

## 8. 后续工作

按提交顺序拆分为两个阶段：

1. **Classic TE 的 UBDIO transport**：完成 `ubdio` 模块与独立的 `ubdio_transport`，补齐 `ubdio` 协议段描述、构建开关与测试；作为首个 PR 提交。
2. **TENT 的 UBDIO transport**：注册 `TransportType::UBDIO`、加载与选路接入，按 TENT 的 `Transport` 契约实现子批次、all-or-nothing 提交、状态发布、内存注册与 `quiesce`，复用 `ubdio` 模块。待第 1 项合入后提交。

## 9. 参考文献

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3713 原合并 RFC（NPU 直连 NVMe-oF 存储与 Master SSD segment 管理，已关闭）](https://github.com/kvcache-ai/Mooncake/issues/3713)
- [#3282 TENT native UB foundation and URMA resource management](https://github.com/kvcache-ai/Mooncake/pull/3282)
- [#3796 TENT native UB endpoint bootstrap and READ/WRITE data path](https://github.com/kvcache-ai/Mooncake/pull/3796)
- TENT overview: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/overview.md
- TENT transport selector: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/transport-selector.md
