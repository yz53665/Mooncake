# RFC: 引入 UBDIO Transport 以支持昇腾 950 通过 UB 互联直通存储

## 1. 引言

本 RFC 提议为 Mooncake Transfer Engine 提供 UBDIO 传输能力，面向昇腾 950 芯片：昇腾 NPU 通过 UBDIO 用户态库，在 NPU HBM 与经 UB 互联直通访问的块设备之间直接发起 DMA，扩展 KV Cache 的远端 SSD 容量。

命名与边界约定如下：

- 组件与传输名称：UBDIO（代码标识 `ubdio`）；
- 代码模块：`ubdio`，提供与传输框架无关的异步 I/O 能力；
- 传输实现：`ubdio_transport`，作为独立 transport 实现；
- 覆盖范围：Classic Transfer Engine（TE）路径与 TENT 路径。两者共享 `ubdio` 模块，但各自适配所在框架的传输契约，不引入统一的公共 transport 抽象基类。

本提案通过独立编译开关 `USE_UBDIO` 启用。

## 2. 背景与动机

### 2.1 UBDIO 能力

UBDIO 是昇腾平台（本提案面向 950 芯片）的 NPU 直通存储用户态库，将 NPU HBM 与经 UB 互联直通的存储设备之间的数据搬运下放到硬件 DMA，避免 host 内存中转。

### 2.2 目标定位

现有 UB 能力缺少直通存储能力，本 RFC 补齐该能力，使 NPU 可通过 UBDIO 在 HBM 与经 UB 互联直通的块设备之间直接完成 DMA。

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

### 3.2 ubdio 在 TE 中目录结构

![UBDIO 在 TE 中的目录结构](ubdio示意图.png)

## 4. UBDIO 模块设计与接入

### 4.1 API

| 能力域 | UBDIO API | 职责 |
|---|---|---|
| 生命周期 | `ubdio_init` / `ubdio_deinit` | 功能依赖初始化/清理；进程级引用计数，首次使用时初始化，所有通道销毁后反初始化 |
| 内存注册 | `ubdio_buf_register` / `ubdio_buf_deregister` | Buff 注册，兼容不同 SSD 读写场景；维护本地缓冲注册状态与引用计数，供多引擎/多 transport 共享 |
| 文件注册 | `ubdio_file_register` / `ubdio_file_deregister` | 文件注册，判断是否 O_DIRECT 模式、是否支持 UBDIO 读写；缓存并管理 UBDIO 文件句柄 |
| 同步读写 | `ubdio_read` / `ubdio_write` | 同步读 / 同步写；transport 主数据路径采用批量异步接口 |
| 批量通道 | `ubdio_async_batch_setup` / `ubdio_async_batch_destroy` | 异步批量 IO 信息创建/清理；为每个 worker 线程懒创建批处理通道，通道只归属创建线程且只服务单块设备句柄 |
| 批量提交 | `ubdio_async_submit` | 提交异步 IO 读写；将批描述符转换为 UBDIO 批量请求，处理 `-EAGAIN` 背压 |
| 队列排空 | `ubdio_async_drain` | 清空当前 IO 队列；退出前清空通道并排空在途请求 |
| 完成等待 | `ubdio_async_wait` | 阻塞等待 IO 读写完成 |
| 完成轮询 | `ubdio_async_poll` | 获取最新读写完成的 IO 信息，回填至任务状态 |
| 队列可用性 | `ubdio_async_available` | 判断当前 IO 队列是否可写入 |

### 4.2 提交流程

```mermaid
sequenceDiagram
    participant App as Application
    participant T as UBDIOTransport
    participant U as UBDIO
    participant W as Device Worker

    App->>T: submitTransfer / submitTransferTask
    T->>U: 追加批描述符 item，解析段与本地路径
    T->>U: ubdio_file_register 获取/创建文件句柄
    T->>W: 按块设备句柄将描述符入队
    T-->>App: Status::OK
    W->>U: ubdio_async_batch_setup 创建/复用线程独占批处理通道
    W->>U: ubdio_async_available 判断队列可写
    W->>U: ubdio_async_submit 提交未下发的 item（必要时回收完成项后重试）
    W->>U: ubdio_async_wait 阻塞等待 IO 读写完成
    U-->>W: 完成事件
    W->>U: ubdio_async_poll 获取最新完成 IO 并回填任务状态
    App->>T: getTransferStatus
    T->>U: 读取任务状态
    T-->>App: WAITING / COMPLETED / FAILED
```

### 4.3 TENT 与 Classic TE 的差异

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

Classic TE 新增独立 `UBDIOTransport`、`MultiTransport` 安装分支和 `ubdio` 协议段（`ubdio_buffers`），既有 transport 接口与行为不变。TENT 在 `kNumTransportTypes` 前新增 `TransportType::UBDIO`（既有枚举值不变），`transport_loader` 默认关闭，启用后 `SegmentType::File` 选路策略纳入 `ubdio`；C API/Python 同步新增 UBDIO 取值。构建新增默认关闭的 `USE_UBDIO` 开关，开启后编译 `ubdio`/`ubdio_transport` 并链接 UBDIO 与 AscendCL。其余为新增模块、协议编解码与测试，启用前不影响原有路径。

### 5.2 是否破坏现有结构

不破坏现有结构：未启用 `USE_UBDIO` 时不注册新 transport、不改变默认选路；启用后仅新增枚举值、独立 transport 与独立协议分支，不改变现有 `Transport` 接口、段和缓冲语义。需同步协议编解码、C API/Python 绑定与选路测试。

## 6. 后续工作

按提交顺序拆分为两个阶段：

1. Classic TE 的 UBDIO transport：完成 `ubdio` 模块与独立的 `ubdio_transport`，补齐 `ubdio` 协议段描述、构建开关与测试；作为首个 PR 提交。
2. TENT 的 UBDIO transport：注册 `TransportType::UBDIO`、加载与选路接入，按 TENT 的 `Transport` 契约实现子批次、all-or-nothing 提交、状态发布、内存注册与 `quiesce`，复用 `ubdio` 模块。待第 1 项合入后提交。

## 7. 参考文献

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3282 TENT native UB foundation and URMA resource management](https://github.com/kvcache-ai/Mooncake/pull/3282)
- [#3796 TENT native UB endpoint bootstrap and READ/WRITE data path](https://github.com/kvcache-ai/Mooncake/pull/3796)
