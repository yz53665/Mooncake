# RFC: Introduce the UBDIO Transport to Support NPU Direct Storage over the UB Interconnect for Ascend 950

## 1. Introduction

This RFC proposes adding a UBDIO transport capability to the Mooncake Transfer Engine for Ascend 950 chips: Ascend NPUs use the UBDIO user-space library to initiate DMA directly between NPU HBM and block devices accessed directly over the UB interconnect, extending the remote SSD capacity of the KV Cache.

The naming and scope conventions are as follows:

- Component and transport name: UBDIO (code identifier `ubdio`);
- Code module: `ubdio`, providing transport-framework-independent asynchronous I/O capability;
- Transport implementation: `ubdio_transport`, an independent transport implementation;
- Coverage: the Classic Transfer Engine (TE) path and the TENT path. Both share the `ubdio` module but adapt to their respective framework's transport contract; no common transport abstract base class is introduced.

This proposal is enabled by the independent compile switch `USE_UBDIO`.

## 2. Background and Motivation

### 2.1 UBDIO Capabilities

UBDIO is the NPU direct-storage user-space library for the Ascend platform (this proposal targets 950 chips). It offloads data movement between NPU HBM and storage devices accessed directly over the UB interconnect to hardware DMA, avoiding host memory staging.

### 2.2 Positioning

Current UB capabilities lack direct-storage capability, and this RFC fills that gap so that NPUs can perform DMA directly between HBM and block devices accessed over the UB interconnect through UBDIO.

## 3. Overall Design

### 3.1 Component Breakdown

```mermaid
graph TB
    subgraph Classic["Classic Transfer Engine"]
        MT[MultiTransport] --> T1[UBDIOTransport<br/>ubdio_transport]
    end
    subgraph TENT["TENT"]
        SEL[TransportSelector] --> T2[UBDIOTransport<br/>tent/transport/ubdio]
    end
    subgraph Core["UBDIO User-Space Library"]
        LIFE[Lifecycle and device context]
        FH[File handle cache]
        BATCH[Batch task and completion management]
        CHAN[AIO channel and worker scheduling]
    end
    T1 --> Core
    T2 --> Core
    Core --> HBM[(NPU HBM / Host DDR)]
    Core --> DEV[(Storage device accessed directly over the UB interconnect)]
```

- UBDIO provides transport-framework-independent asynchronous block-device I/O capability and does not define a unified transport abstraction;
- Classic TE and TENT each implement their own `Transport` interface and map request semantics to `ubdio`;
- Both share the `ubdio` module, while their transport implementations remain independent.

### 3.2 UBDIO Directory Structure in TE

![UBDIO directory structure in TE](ubdio示意图.png)

## 4. UBDIO Module Design and Integration

### 4.1 API

| Capability | UBDIO API | Responsibility |
|---|---|---|
| Lifecycle | `ubdio_init` / `ubdio_deinit` | Functional dependency initialization/cleanup; process-level reference counting, initialized on first use and deinitialized after all channels are destroyed |
| Memory registration | `ubdio_buf_register` / `ubdio_buf_deregister` | Buffer registration compatible with different SSD read/write scenarios; maintains local buffer registration state and reference counts for sharing across engines/transports |
| File registration | `ubdio_file_register` / `ubdio_file_deregister` | File registration, checking whether O_DIRECT mode is used and whether UBDIO read/write is supported; caches and manages UBDIO file handles |
| Synchronous read/write | `ubdio_read` / `ubdio_write` | Synchronous read / synchronous write; the transport data path uses the batch asynchronous interfaces |
| Batch channel | `ubdio_async_batch_setup` / `ubdio_async_batch_destroy` | Asynchronous batch I/O information setup/cleanup; lazily creates a batch channel per worker thread; each channel belongs to the creating thread and serves a single block-device handle |
| Batch submission | `ubdio_async_submit` | Submit asynchronous I/O read/write; converts batch descriptors into UBDIO batch requests and handles `-EAGAIN` backpressure |
| Queue drain | `ubdio_async_drain` | Clear the current I/O queue; drain the channel and in-flight requests before teardown |
| Completion wait | `ubdio_async_wait` | Block and wait for I/O read/write completion |
| Completion poll | `ubdio_async_poll` | Obtain the latest completed I/O read/write information and fill in task status |
| Queue availability | `ubdio_async_available` | Determine whether the current I/O queue is writable |

### 4.2 Submission Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant T as UBDIOTransport
    participant U as UBDIO
    participant W as Device Worker

    App->>T: submitTransfer / submitTransferTask
    T->>U: Append batch descriptor items, resolve segment and local path
    T->>U: ubdio_file_register to acquire/create the file handle
    T->>W: Enqueue descriptor by block-device handle
    T-->>App: Status::OK
    W->>U: ubdio_async_batch_setup to create/reuse a thread-exclusive batch channel
    W->>U: ubdio_async_available to check whether the queue is writable
    W->>U: ubdio_async_submit to submit undispatched items (reclaim completions and retry if needed)
    W->>U: ubdio_async_wait to block until I/O read/write completes
    U-->>W: Completion event
    W->>U: ubdio_async_poll to obtain the latest completed I/O and fill in task status
    App->>T: getTransferStatus
    T->>U: Read task status
    T-->>App: WAITING / COMPLETED / FAILED
```

### 4.3 Differences between TENT and Classic TE

TENT's runtime uniformly handles request merging, transport selection, slicing, failover, and metrics; the UBDIO backend implements only data-plane movement and does not duplicate TENT control logic or reuse Classic TE's `Slice`/`BatchID` semantics.

| Difference | Classic TE | TENT |
|---|---|---|
| Transport interface | `UBDIOTransport` implements the Classic TE `Transport` interface (batch, submission, status, memory registration, etc.), with `getName()` returning `ubdio` | `UBDIOTransport` inherits `tent::Transport` and handles only the data plane; TENT's runtime owns the control plane |
| Segment model | Independent `ubdio` protocol segment descriptor using dedicated `ubdio_buffers` fields (`file_path`, `length`, `local_path_map`) | Reuses `SegmentType::File` and `FileSegmentDesc` (path + offset), without introducing Classic TE protocol fields |
| Integration and loading | `MultiTransport::installTransport()` provides the UBDIO branch, installed when `USE_UBDIO` is enabled | Adds `TransportType::UBDIO` before the `kNumTransportTypes` sentinel (existing enum values unchanged, name `ubdio`); `transport_loader` loads it according to `transports/ubdio/enable` (disabled by default) into `transport_list_[UBDIO]`; build target `tent_xport_ubdio` joins `tent_transport_all` |
| Selection and contract | Selected by protocol name `ubdio`, caching file handles by `(segment_id, buffer_id)` | The default `SegmentType::File` policy includes `ubdio`, and `getSupportedTransports` includes `UBDIO`; declares `dram_to_file`/`gpu_to_file` capabilities; `submitTransferTasks` uses all-or-nothing validation; SubBatch reserves task slots; `install`/`quiesce`/`uninstall` manage lifecycle; terminal status is stable and never regresses |
| Sharing | Reuses the `ubdio` module and APIs | Reuses the `ubdio` module and APIs; no shared transport base class |

## 5. Impact on the Existing Mooncake Framework

### 5.1 Before and After

Classic TE adds an independent `UBDIOTransport`, a `MultiTransport` install branch, and the `ubdio` protocol segment (`ubdio_buffers`); existing transport interfaces and behavior are unchanged. TENT adds `TransportType::UBDIO` before `kNumTransportTypes` (existing enum values unchanged), keeps `transport_loader` disabled by default, and includes `ubdio` in the `SegmentType::File` selection policy when enabled; C API/Python gain the corresponding UBDIO value. Build adds the default-off `USE_UBDIO` switch, which compiles `ubdio`/`ubdio_transport` and links UBDIO and AscendCL when enabled. Other changes are new modules, protocol encoding/decoding, and tests; existing paths are unaffected until enabled.

### 5.2 Structural Compatibility

The existing structure is not broken: when `USE_UBDIO` is disabled, no new transport is registered and default selection is unchanged; when enabled, only a new enum value, an independent transport, and an independent protocol branch are added, without changing the semantics of the existing `Transport` interface, segments, or buffers. Protocol encoding/decoding, C API/Python bindings, and selection tests need to be updated together.

## 6. Follow-up Work

Split into two stages in submission order:

1. Classic TE UBDIO transport: implement the `ubdio` module and the independent `ubdio_transport`, and complete the `ubdio` protocol segment descriptor, build switch, and tests; submitted as the first PR.
2. TENT UBDIO transport: register `TransportType::UBDIO`, integrate loading and selection, and implement sub-batches, all-or-nothing submission, status publication, memory registration, and `quiesce` per TENT's `Transport` contract, reusing the `ubdio` module. Submitted after the first item is merged.

## 7. References

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3282 TENT native UB foundation and URMA resource management](https://github.com/kvcache-ai/Mooncake/pull/3282)
- [#3796 TENT native UB endpoint bootstrap and READ/WRITE data path](https://github.com/kvcache-ai/Mooncake/pull/3796)
