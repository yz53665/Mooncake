# RFC: Introduce the UBDIO Transport to Support NPU Direct Storage over the UB Interconnect for Ascend 950

## 1. Introduction

This RFC proposes adding a UBDIO transport capability to the Mooncake Transfer Engine for **Ascend 950 chips**: Ascend NPUs use the UBDIO user-space library to initiate DMA directly between NPU HBM and block devices accessed directly over the UB interconnect, extending the remote SSD capacity of the KV Cache.

The naming and scope conventions are as follows:

- **Component and transport name**: UBDIO (code identifier `ubdio`);
- **Code module**: `ubdio`, providing transport-framework-independent asynchronous I/O capability;
- **Transport implementation**: `ubdio_transport`, an independent transport implementation;
- **Coverage**: the Classic Transfer Engine (TE) path and the TENT path. Both share the `ubdio` module but adapt to their respective framework's transport contract; no common transport abstract base class is introduced.

This proposal is enabled by the independent compile switch `USE_UBDIO`.

## 2. Background and Motivation

### 2.1 UBDIO Capabilities

UBDIO is the NPU direct-storage user-space library for the Ascend platform (this proposal targets 950 chips). It offloads data movement between NPU HBM and storage devices accessed directly over the UB interconnect to hardware DMA, avoiding host memory staging.

UBDIO channels are **thread-exclusive and bound to a single block-device handle**; this constraint directly determines the file-context, worker, and queue model of `ubdio`.

### 2.2 Positioning

This RFC complements the existing UB capabilities: current UB capabilities lack direct-storage capability, and this RFC fills that gap so that NPUs can perform DMA directly between HBM and block devices accessed over the UB interconnect through UBDIO.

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

### 3.2 Code Boundaries and Naming

| Item | Classic TE | TENT |
|---|---|---|
| Component name | `ubdio` | `ubdio` |
| Transport class | `UBDIOTransport` | `UBDIOTransport` |
| Transport name / protocol name | `ubdio` | `ubdio` |
| Code location | `include/transport/ubdio_transport/`, `src/transport/ubdio_transport/` | `tent/include/tent/transport/ubdio/`, `tent/src/transport/ubdio/` |
| Compile switch | `USE_UBDIO` | `USE_UBDIO` |
| Segment model | Independent `ubdio` protocol storage-segment (block device) description | TENT `SegmentType::File` |

UBDIO serves as the shared code module for both (independent directory/namespace `ubdio`), providing file/buffer handles, channels, and batch-task management, and avoiding UBDIO API details spreading into each transport implementation.

## 4. UBDIO Module Design and Integration

### 4.1 API

| Capability | UBDIO API | Responsibility |
|---|---|---|
| Lifecycle | `UBDIO_DriverOpen` / `UBDIO_DriverClose` | Process-level reference-counted management; initialize on first use, deinitialize after all channels are destroyed; manage ACL device context; `UBDIO_DriverOpen` does not accept a device ID parameter |
| Memory registration | `UBDIO_BufRegister` / `UBDIO_BufDeregister` | Maintain local buffer registration state and reference counts for sharing across engines/transports |
| File registration | `UBDIO_FileRegister` / `UBDIO_FileDeregister` | Open a local block-device fd and cache/manage UBDIO file handles |
| Synchronous read/write | `UBDIO_Read` / `UBDIO_Write` | Single-request synchronous read/write; the transport data path uses the batch asynchronous interfaces |
| Batch channel | `UBDIO_BatchIOSetup` / `UBDIO_BatchIODestroy` | Lazily create a batch channel per worker thread; each channel belongs to the creating thread and serves a single block-device handle |
| Batch submission | `UBDIO_BatchIOSubmit` | Convert batch descriptors into UBDIO batch requests and handle `-EAGAIN` backpressure |
| Completion reclamation | `UBDIO_BatchIOGetStatus` / `UBDIO_BatchIOPoll` / `UBDIO_BatchIOAvailable` / `UBDIO_BatchIODrain` | `GetStatus` waits for/obtains completion status, `Poll` reclaims completion events and fills in task status, `Available` queries reclaimable completions, and `Drain` cancels/drains in-flight requests; drain channels before teardown |

### 4.2 Execution Model

**Initialization and device context**

- UBDIO initialization is process-level; `ubdio` uses reference counting for initialization and buffer registration, supporting multiple transport instances in one process;
- `UBDIO_DriverOpen` does not accept a device ID parameter, and the device context is identified from buffer attributes; if no device is explicitly configured, the current device is obtained through ACL, and worker threads bind the same device context before using UBDIO;
- The shutdown order is unified as: stop workers and drain batch channels → deregister files/buffers → `UBDIO_DriverClose`.

**Files and channels**

- Each local block-device path corresponds to one file-handle entry; `ubdio` manages its lifecycle uniformly and deregisters it on unmount or destruction;
- A UBDIO channel binds one-to-one to the block-device file handle being accessed; `ubdio` groups workers by file handle so each worker thread always serves the same block-device handle.

**Tasks, submission, and completion**

- Each batch maintains a descriptor recording the item, opcode, block-device file handle, and corresponding upper-layer task;
- All items in a batch share the same `(block-device handle, opcode)`; when the upper layer appends submissions multiple times, only items not yet dispatched are submitted;
- Submission uses a sliding window: when the channel has free slots, requests are dispatched directly; on `-EAGAIN`, completion events are reclaimed first to free slots before retrying;
- Completion events fill task state in the corresponding descriptor by the identifier carried in the request; status queries only read the filled-in results and do not access the channel.

**Errors and resource lifecycle**

- On channel creation failure or hard submission errors, tasks in the affected range are marked failed without blocking other descriptors;
- Before a batch is released, all its requests must have reached a terminal state to prevent completion events from writing into a released descriptor;
- Worker threads drain and destroy their thread-exclusive channels before returning.

### 4.3 Submission Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant T as UBDIOTransport
    participant U as UBDIO
    participant W as Device Worker

    App->>T: submitTransfer / submitTransferTask
    T->>U: Append batch descriptor items, resolve segment and local path
    T->>U: Acquire/create file handle
    T->>W: Enqueue descriptor by block-device handle
    T-->>App: Status::OK
    W->>U: Submit undispatched items via thread-exclusive channel
    U->>U: UBDIO_BatchIOSubmit, reclaim completions and retry if needed
    U-->>W: Completion event
    W->>U: UBDIO_BatchIOPoll to fill task status
    App->>T: getTransferStatus
    T->>U: Read task status
    T-->>App: WAITING / COMPLETED / FAILED
```

- **Allocation and release**: `allocateBatchID` allocates a batch descriptor; `freeBatchID` releases it after all requests reach terminal state. Per the mainline `Transport` contract, `freeBatchID` may return `BatchBusy` because completion callbacks have not finished; callers retry via the existing deferred-cleanup mechanism;
- **Slice mapping**: `submitTransferTask` splits requests according to the file-buffer range in the segment, computes local file offsets and lengths, and generates UBDIO items; a batch allows only one block-device handle and one opcode;
- **Memory registration**: `registerLocalMemory` initializes UBDIO and registers the buffer on first call, and `unregisterLocalMemory` symmetrically deregisters it; both paths share `ubdio`'s reference counting and multi-instance support;
- **Status query**: `getTransferStatus` aggregates terminal states of the task's slices and computes transferred bytes without accessing channels, so it can be polled periodically;
- **Failure semantics**: on missing segment descriptors, protocol mismatch, invalid local path, file-handle creation failure, or hard submission errors, return an error or mark only the corresponding task failed without affecting resources of other batches.

### 4.4 Differences between TENT and Classic TE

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

| Area | Before | After |
|---|---|---|
| Build and dependencies | No UBDIO transport; default build includes neither UBDIO nor AscendCL | Adds `USE_UBDIO` (disabled by default); when enabled, compiles `ubdio`/`ubdio_transport` and links UBDIO and AscendCL |
| Classic TE | No `ubdio` transport or `ubdio` protocol segment | Adds an independent `UBDIOTransport`, a `MultiTransport` install branch, and `ubdio` protocol segment descriptors; existing transport interfaces and behavior are unchanged |
| TENT | `TransportType` has no UBDIO | Adds `UBDIO` before `kNumTransportTypes` (existing enum values unchanged); `transport_loader` is disabled by default and loads on configuration; when enabled, the `SegmentType::File` selection policy includes `ubdio` and `getSupportedTransports` returns `UBDIO` |
| Metadata and protocol | Existing protocol-segment encode/compare/dump branches | Adds `ubdio_buffers` and `ubdio` protocol branches for encode/decode, comparison, dump, and tests; existing protocol fields remain unchanged |
| C API / Python | Existing `TRANSPORT_*` constants and bindings | Adds UBDIO constants and bindings; existing values are unchanged |
| Runtime behavior | Current memory and storage-segment data paths | UBDIO is entered only when the compile switch is enabled and a UBDIO segment/transport type is selected; when disabled, current paths do not execute new code, and when enabled failures affect only the corresponding tasks |

### 5.2 Structural Compatibility

The existing structure is not broken. This is an additive extension: when `USE_UBDIO` is disabled, no new transport is registered and default selection and behavior are unchanged; when enabled, it integrates through a new enum value (existing values preserved), an independent transport implementation, and an independent `ubdio` protocol branch, without changing the semantics of the existing `Transport` interface, segments, or buffers. Protocol encoding/decoding, C API/Python bindings, and selection tests need to be updated together.

## 6. Follow-up Work

Split into two stages in submission order:

1. **Classic TE UBDIO transport**: implement the `ubdio` module and the independent `ubdio_transport`, and complete the `ubdio` protocol segment descriptor, build switch, and tests; submitted as the first PR.
2. **TENT UBDIO transport**: register `TransportType::UBDIO`, integrate loading and selection, and implement sub-batches, all-or-nothing submission, status publication, memory registration, and `quiesce` per TENT's `Transport` contract, reusing the `ubdio` module. Submitted after the first item is merged.

## 7. References

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3713 Original combined RFC (NPU direct storage and Master SSD segment management, closed)](https://github.com/kvcache-ai/Mooncake/issues/3713)
- [#3282 TENT native UB foundation and URMA resource management](https://github.com/kvcache-ai/Mooncake/pull/3282)
- [#3796 TENT native UB endpoint bootstrap and READ/WRITE data path](https://github.com/kvcache-ai/Mooncake/pull/3796)
- TENT overview: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/overview.md
- TENT transport selector: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/transport-selector.md
