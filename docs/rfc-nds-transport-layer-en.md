# RFC: Introduce the UBDIO Transport to Support NPU Direct Storage over the UB Interconnect for Ascend 950

## 1. Introduction

This RFC proposes adding a UBDIO transport capability to the Mooncake Transfer Engine for **Ascend 950 chips**: Ascend NPUs use the UBDIO user-space library to initiate DMA directly between NPU HBM and block devices accessed directly over the UB interconnect, extending the remote SSD capacity of the KV Cache.

The naming and scope conventions are as follows:

- **Component and transport name**: UBDIO (code identifier `ubdio`);
- **Code module**: `ubdio`, providing transport-framework-independent asynchronous I/O capability;
- **Transport implementation**: `ubdio_transport`, an independent transport implementation not sharing a compilation branch with the GDS/CUDA path;
- **Coverage**: the Classic Transfer Engine (TE) path and the TENT path. Both share the `ubdio` module but adapt to their respective framework's transport contract; no common transport abstract base class is introduced;

This proposal is enabled by the independent compile switch `USE_UBDIO` and does not depend on GDS, CUDA, or other storage backends.

## 2. Background and Motivation

### 2.1 UBDIO Capabilities

UBDIO is the NPU direct-storage user-space library for the Ascend platform (this proposal targets 950 chips), analogous to NVIDIA GDS: it offloads data movement between NPU HBM and storage devices accessed directly over the UB interconnect to hardware DMA, avoiding host memory staging.

The UBDIO block-device interface capabilities are:

- **Process-level lifecycle**: `UBDIO_DriverOpen` / `UBDIO_DriverClose`; `UBDIO_DriverOpen` no longer accepts a device ID parameter, and the device context is identified from buffer attributes;
- **Memory registration**: `UBDIO_BufRegister` / `UBDIO_BufDeregister`, supporting NPU HBM and Host DDR;
- **File/block-device registration**: `UBDIO_FileRegister` / `UBDIO_FileDeregister`, constructing a UBDIO file handle from an fd;
- **Synchronous read/write**: `UBDIO_Read` / `UBDIO_Write`, providing single-request synchronous read/write; the transport data path primarily uses the batch asynchronous interfaces;
- **Batch channel and submission**: `UBDIO_BatchIOSetup` / `UBDIO_BatchIOSubmit` / `UBDIO_BatchIODestroy`;
- **Completion query and drain**: `UBDIO_BatchIOGetStatus` / `UBDIO_BatchIOPoll` / `UBDIO_BatchIOAvailable` / `UBDIO_BatchIODrain`, respectively used to wait for/obtain completion status, poll completion events, query reclaimable completions, and cancel/drain in-flight requests;
- **Batch request model**: a request consists of a block-device handle, an opcode, multiple `{buf, device_offset, length}` items, and `user_data`; completion events return the result and error code through `user_data`.

UBDIO channels are **thread-exclusive and bound to a single block-device handle**; this constraint directly determines the file-context, worker, and queue model of `ubdio`.

### 2.2 Existing Paths and Problems

- **Classic TE**: the mainline provides only a cuFile-based GDS branch that depends on CUDA; the repository has no independent Ascend UB-interconnect direct-storage transport.
- **TENT**: the mainline already provides dynamic transport selection (`TransportSelector`), storage segments (`SegmentType::File`, GDS/io_uring), and a native UB/URMA transport for memory segments (`SegmentType::Memory`), but lacks a direct-storage backend for block devices accessed directly over the UB interconnect on Ascend NPUs.
- **Coupling of a UBDIO branch**: implementing block-device direct storage as a conditional branch inside the GDS path would couple it with the GDS/CUDA path and compile flags and would not naturally cover TENT; the batch I/O interface model also cannot express the thread and lifecycle constraints of a channelized asynchronous model.

Therefore, the block-device direct-storage capability should be extracted into an independent `ubdio` module and `ubdio_transport`, and integrated into Classic TE and TENT separately.

### 2.3 Comparison with Similar Approaches

| Path | Hardware and layer | Underlying capability | Data path | Enabled by |
|---|---|---|---|---|
| GDS branch | NVIDIA GPU, Classic TE | cuFile / GDS | GPU/CPU ↔ file | Existing GDS build configuration |
| SPDK SSD storage | Host-side Store layer | SPDK user-space driver | DRAM ↔ SSD | SPDK storage backend |
| TENT UB | Host/device network, TENT memory segment | URMA/UB | Memory ↔ memory | `USE_UB` |
| **This proposal: UBDIO** | **Ascend 950 chips, Classic TE and TENT** | **UBDIO** | **NPU HBM / Host DDR ↔ (over the UB interconnect) direct-storage device** | **`USE_UBDIO`** |

Compared with the SPDK solution, UBDIO accesses storage directly from NPU HBM over the UB interconnect without host-side DRAM staging or the SPDK user-space driver; the two can be compared as SSD storage approaches.

UBDIO and TENT's `UB` transport serve different scenarios: the former is a storage-segment transport (TENT `SegmentType::File`; block-device paths in this proposal), while the latter is a memory-segment (`SegmentType::Memory`) network transport; they are independent in TransportType, configuration, and selection.

TENT's "file segment" here refers to the `SegmentType::File` / `FileSegmentDesc` storage-segment model, which addresses files or block devices by path and offset and does not require an underlying filesystem; UBDIO passes block-device paths (for example, a block-device node). TENT has only two segment types, Memory and File; the File segment describes a storage medium (regular file or block device) by "path + offset", so UBDIO, as a block-device storage transport, reuses `SegmentType::File` / `FileSegmentDesc`.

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
- The GDS capability stays on the existing path; block-device direct storage is carried by the independent `ubdio_transport`, isolated from the GDS path.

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

## 4. UBDIO Module Design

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
- All batch channels must be drained via `UBDIO_BatchIODrain` and destroyed via `UBDIO_BatchIODestroy` before `UBDIO_DriverClose` and buffer deregistration.

**Files and handles**

- Each local block-device path corresponds to one file-handle entry; `ubdio` manages its lifecycle uniformly and deregisters it on unmount or destruction;
- A UBDIO channel binds one-to-one to the block-device file handle being accessed; `ubdio` groups workers by file handle so each worker thread always serves the same block-device handle.

**Tasks, submission, and completion**

- Each batch maintains a descriptor recording the item, opcode, block-device file handle, and corresponding upper-layer task;
- All items in a batch share the same `(block-device handle, opcode)`; when the upper layer appends submissions multiple times, only items not yet dispatched are submitted, avoiding resubmission of already-dispatched ranges;
- Submission uses a sliding window: when the channel has free slots, requests are dispatched directly; on `-EAGAIN`, completion events are reclaimed first to free slots before retrying;
- Completion events fill task state in the corresponding descriptor by the identifier carried in the request; status queries only read the filled-in results and do not access the channel.

**Errors and resource lifecycle**

- On channel creation failure or hard submission errors, tasks in the affected range are marked failed without blocking other descriptors;
- Before a batch is released, all its requests must have reached a terminal state to prevent completion events from writing into a released descriptor;
- Worker threads drain and destroy their thread-exclusive channels before returning;
- The shutdown order is unified as: stop workers and drain batch channels → deregister files/buffers → `UBDIO_DriverClose`.

## 5. Classic TE: UBDIO transport

### 5.1 Integration

- `UBDIOTransport` is an independent transport implementing the Classic TE `Transport` interface (`allocateBatchID`/`freeBatchID`/`submitTransfer`/`submitTransferTask`/`getTransferStatus`/`registerLocalMemory`/`unregisterLocalMemory`, etc.), with `getName()` returning `ubdio`;
- `MultiTransport::installTransport()` provides a UBDIO branch, installed by `TransferEngine` when `USE_UBDIO` is enabled at compile time; it does not depend on GDS or CUDA;
- `USE_UBDIO` compiles `ubdio_transport` and `ubdio` sources and links AscendCL and the UBDIO user-space library; a test stub is provided for hardware-less environments and is used only for builds and unit tests, never on the production path.

### 5.2 Segment Descriptor and Local Paths

- Segment descriptors are published under the independent protocol name `ubdio`, using their own buffer fields;
- `TransferMetadata::SegmentDesc` uses different buffer fields per protocol (memory protocols use `buffers`, and the `ubdio` protocol uses `ubdio_buffers` to carry block-device buffer descriptions); `transfer_metadata.cpp` encodes/decodes by `protocol` branch, and `ubdio_buffers` contains `file_path`, `length`, and `local_path_map`; `encodeSegmentDesc`/`decodeSegmentDesc`, dump, protocol comparison, and related tests cover this protocol branch;
- The segment descriptor follows the file-buffer semantics: logical `file_path`, `length`, and `local_path_map`; each client resolves the local block-device path from `local_path_map[local_server_name]`;
- `ubdio_transport` caches `ubdio` file handles by `(segment_id, buffer_id)`, opening the local path on first use and registering the UBDIO handle.

### 5.3 Submission Flow and Semantics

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

- **Allocation and release**: `allocateBatchID` allocates a batch descriptor; `freeBatchID` releases it after all requests reach terminal state. Per the mainline `Transport` contract, `freeBatchID` may return `BatchBusy` because completion callbacks have not finished; callers retry via the existing MultiTransport deferred-cleanup mechanism;
- **Slice mapping**: `submitTransferTask` splits requests according to the file-buffer range in the segment, computes local file offsets and lengths, and generates UBDIO items; a batch allows only one block-device handle and one opcode;
- **Memory registration**: `registerLocalMemory` initializes UBDIO and registers the buffer on first call, and `unregisterLocalMemory` symmetrically deregisters it; both paths share `ubdio`'s reference counting and multi-instance support;
- **Status query**: `getTransferStatus` aggregates terminal states of the task's slices and computes transferred bytes without accessing channels, so it can be polled periodically;
- **Failure semantics**: on missing segment descriptors, protocol mismatch, invalid local path, file-handle creation failure, or hard submission errors, return an error or mark only the corresponding task failed without affecting resources of other batches.

## 6. TENT: UBDIO transport

### 6.1 Adaptation Principles

TENT's runtime uniformly handles request merging, transport selection, slicing, failover, and metrics; the UBDIO backend implements only data-plane movement and does not duplicate TENT control logic or reuse Classic TE's `Slice`/`BatchID` semantics.

### 6.2 Integration Points

| Integration point | Design |
|---|---|
| TransportType | The enum in `tent/common/types.h` includes `UBDIO` before the `kNumTransportTypes` sentinel, mapped to `"ubdio"`; existing enum values remain unchanged. The C API constant (`TRANSPORT_*` in `transfer_engine.h`) and Python bindings include the corresponding value |
| Transport implementation | `tent/include/tent/transport/ubdio/` and `tent/src/transport/ubdio/`; class `UBDIOTransport` inherits `tent::Transport` |
| Build | Build artifact `tent_xport_ubdio`, controlled by `USE_UBDIO`, links `ubdio`, AscendCL, and the UBDIO library, and is added to `tent_transport_all` and the transport link list |
| Loading | `transport_loader` creates the backend under `USE_UBDIO` according to `transports/ubdio/enable` (disabled by default) and places it in `transport_list_[UBDIO]` |
| Selection | The default `SegmentType::File` policy (currently `{GDS, IOURING}`) includes `ubdio`, e.g. `["ubdio", "gds", "io_uring"]`; `getSupportedTransports` includes `UBDIO` |
| Storage segment (File) | Consumes the path in TENT's `SegmentType::File` and `FileSegmentDesc` (`FileBufferDesc.path`/`length`/`offset`; block-device paths in this proposal), without introducing Classic TE protocol fields |

### 6.3 TENT Transport Contract

- **Capability declaration**: declare `dram_to_file` (Host DDR) and `gpu_to_file` (NPU HBM; TENT's `AscendPlatform` currently maps NPU memory to `MTYPE_CUDA`, so `gpu_to_file` is used for the check); TENT's `SegmentType::File` selection uses this to determine whether `ubdio` is available; capabilities must not be over-declared so failures can fall back to GDS/io_uring or other storage transports.
- **install / uninstall / quiesce**: `install` saves the control plane and configuration and initializes `ubdio`; `quiesce` drains in-flight I/O, stops workers, and destroys channels before memory and segment resources are released; `uninstall` performs final deregistration.
- **allocateSubBatch / freeSubBatch**: on allocation, a SubBatch reserves `max_size` task slots; submission only appends tasks and keeps task addresses stable; `size()` returns the number of appended tasks; all tasks must be terminal before release.
- **submitTransferTasks (all-or-nothing)**: all validation (capacity, segment type, file path, alignment, memory registration state, block-device handle availability) completes before submission; on validation failure, no task is appended and no I/O is generated; on success, tasks are appended and scheduled in request order. This guarantees TENT can safely fail over to another backend without duplicate execution.
- **getTransferStatus**: read-only and repeatable; writes `transferred_bytes` before publishing `TransferStatusEnum::COMPLETED`; terminal states are stable and never regress.
- **addMemoryBuffer / removeMemoryBuffer**: for local buffers accessible to UBDIO (NPU HBM, Host DDR), call `UBDIO_BufRegister`/`UBDIO_BufDeregister` and register `UBDIO` in the buffer's available transports; declare no capability for other locations.
- **Status publication**: completion status filled in by `ubdio` maps to TENT's `TransferStatusEnum`, converting completion events into task terminal states for TENT polling and failover.

## 7. Measurements

The following measurements were obtained in a **950DT** environment with the **GLM5.3 w4a4c8** workload; the DDR baseline uses `Ascend_Direct_Transport`, and UBDIO is this proposal's block-device path.

### 7.1 End-to-End Performance

At equal capacity, UBDIO's mean TTFT is 44.42% lower than DDR's with throughput (TPS including cached) up 31.53%; compared with DDR+SSD, TTFT is 61.25% lower with throughput (TPS including cached) up 67.05%.

| Metric | DDR | DDR+SSD | UBDIO |
|---|---:|---:|---:|
| TTFT mean (s) | 12.60 | 18.07 | 7.00 |
| Hit rate (%) | 98.96 | 98.95 | 98.96 |
| QPS | 1.55 | 1.22 | 2.03 |
| TPS (incl. cached) | 206,838 | 162,857 | 272,054 |
| TPS (excl. cached) | 1,655 | 1,308 | 2,179 |

| Comparison | UBDIO vs DDR+SSD | UBDIO vs DDR |
|---|---:|---:|
| TTFT reduction | 61.25% | 44.42% |
| Hit rate difference (pp) | 0.00 | -0.00 |
| TPS (incl. cached) improvement | 67.05% | 31.53% |
| TPS (excl. cached) improvement | 66.54% | 31.67% |
| QPS improvement | 66.13% | 31.50% |

UBDIO's performance advantage over DDR mainly comes from higher bandwidth utilization; their hit rates are essentially equal.

### 7.2 Mooncake Benchmark Transfer Performance

Requests are constructed according to the GLM5.3 w4a4c8 model workload (equivalent to 83968B/slice). Mooncake benchmark compares the put/get performance of DDR (`Ascend_Direct_Transport`) and the UBDIO block-device path:

| Transport | Mode | Number of keys | Total slices | total submit (ms) | total completion (ms) | Read/write bandwidth (GB/s) |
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

At small batch sizes (few keys), the per-submission/completion overhead of UBDIO is more noticeable; as the batch grows, UBDIO's steady-state bandwidth and completion time become better, reaching 33.96 GB/s and 38.42 GB/s for put/get at 2,737 keys, respectively. UBDIO's advantage over DDR mainly comes from higher bandwidth utilization.

## 8. Follow-up Work

Split into two stages in submission order:

1. **Classic TE UBDIO transport**: implement the `ubdio` module and the independent `ubdio_transport`, and complete the `ubdio` protocol segment descriptor, build switch, and tests; submitted as the first PR.
2. **TENT UBDIO transport**: register `TransportType::UBDIO`, integrate loading and selection, and implement sub-batches, all-or-nothing submission, status publication, memory registration, and `quiesce` per TENT's `Transport` contract, reusing the `ubdio` module. Submitted after the first item is merged.

## 9. References

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3713 Original combined RFC (NPU direct storage and Master SSD segment management, closed)](https://github.com/kvcache-ai/Mooncake/issues/3713)
- [#3282 TENT native UB foundation and URMA resource management](https://github.com/kvcache-ai/Mooncake/pull/3282)
- [#3796 TENT native UB endpoint bootstrap and READ/WRITE data path](https://github.com/kvcache-ai/Mooncake/pull/3796)
- TENT overview: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/overview.md
- TENT transport selector: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/transport-selector.md
