# RFC: Introduce the ub_nds Transport to Support NPU Direct NVMe-oF Storage for Ascend 910/950 and Future UB-Interconnect UB_SSD

## 1. Introduction

This RFC proposes adding a `ub_nds` transport capability to the Mooncake Transfer Engine for **Ascend 910/950 chips and future UB-interconnect UB_SSD scenarios**: Ascend NPUs use the UBDIO user-space library to initiate DMA directly between NPU HBM and NVMe-oF block devices accessed over the UB interconnect, extending the remote SSD capacity of the KV Cache.

The naming and scope conventions are as follows:

- **Component and transport name**: `ub_nds`;
- **Code module**: `ubdio`, providing transport-framework-independent asynchronous I/O capability;
- **Transport implementation**: `ub_nds_transport`, independent of `nvmeof_transport` and not sharing a compilation branch with the GDS/CUDA path;
- **Coverage**: the Classic Transfer Engine (TE) path and the TENT path. Both share the `ubdio` module but adapt to their respective framework's transport contract; no common transport abstract base class is introduced;
- **Out of scope**: the existing GDS branch (`nvmeof_transport`) and the SPDK NoF path; SSD segment metadata, mounting, and lifecycle management are covered by a separate Master-layer proposal. This RFC describes only the transport design, not a concrete implementation.

This proposal is enabled by the independent compile switch `USE_UB_NDS` and does not depend on `USE_NVMEOF`, CUDA, or SPDK.

## 2. Background and Motivation

### 2.1 UBDIO Capabilities

UBDIO is the NPU direct-storage user-space library for the Ascend platform (this proposal is aimed at 910/950 chips and future UB-interconnect UB_SSD scenarios), analogous to NVIDIA GDS: it offloads data movement between NPU HBM and NVMe devices to hardware DMA, avoiding host memory staging.

The UBDIO block-device interface capabilities are:

- **Process-level lifecycle**: `ubdio_init` / `ubdio_deinit`; the device context is identified from buffer attributes, so a device ID is no longer passed on every I/O call;
- **Memory registration**: `ubdio_buf_register` / `ubdio_buf_deregister`, supporting NPU HBM and Host DDR;
- **File/block-device registration**: `ubdio_file_register` / `ubdio_file_deregister`, constructing a UBDIO file handle from an fd;
- **Asynchronous channel I/O**: `ubdio_aio_channel_create` / `ubdio_aio_submit` / `ubdio_aio_poll` / `ubdio_aio_wait` / `ubdio_aio_drain` / `ubdio_aio_channel_destroy`;
- **Batch request model**: a request consists of a block-device handle, an opcode, multiple `{buf, device_offset, length}` items, and `user_data`; completion events return the result and error code through `user_data`.

UBDIO channels are **thread-exclusive and bound to a single block-device handle**; this constraint directly determines the file-context, worker, and queue model of `ubdio`.

### 2.2 Existing Paths and Problems

- **Classic TE**: the mainline `nvmeof_transport` provides only a cuFile-based GDS branch and depends on `USE_NVMEOF` and CUDA; the repository has no independent Ascend direct-storage transport.
- **TENT**: the mainline already provides dynamic transport selection (`TransportSelector`), storage segments (`SegmentType::File`, GDS/io_uring), and a native UB/URMA transport for memory segments (`SegmentType::Memory`), but lacks a direct-storage backend for NVMe-oF block devices on Ascend NPUs.
- **Coupling of a ub_nds branch**: implementing block-device direct storage as a conditional branch inside `nvmeof_transport` would couple it with the NVMe-oF/GDS protocol and compile flags and would not naturally cover TENT; the batch I/O interface model also cannot express the thread and lifecycle constraints of a channelized asynchronous model.

Therefore, the block-device direct-storage capability should be extracted into an independent `ubdio` module and `ub_nds_transport`, and integrated into Classic TE and TENT separately.

### 2.3 Relationship to Other Paths

| Path | Hardware and layer | Underlying capability | Data path | Enabled by |
|---|---|---|---|---|
| GDS branch | NVIDIA GPU, Classic TE | cuFile / GDS | GPU/CPU ↔ file | `USE_NVMEOF` |
| SPDK NoF | NVIDIA/SPDK, Store layer | SPDK user-space driver | DRAM ↔ NoF SSD | `USE_NOF` |
| TENT UB | Host/device network, TENT memory segment | URMA/UB | Memory ↔ memory | `USE_UB` |
| **This proposal: ub_nds** | **Ascend 910/950 chips and future UB-interconnect UB_SSD, Classic TE and TENT** | **UBDIO** | **NPU HBM / Host DDR ↔ (over UB interconnect) NVMe-oF block device** | **`USE_UB_NDS`** |

`ub_nds` and TENT's `UB` transport serve different scenarios: the former is a storage-segment transport (TENT `SegmentType::File`; block-device paths in this proposal), while the latter is a memory-segment (`SegmentType::Memory`) network transport; they are independent in TransportType, configuration, and selection.

TENT's "file segment" here refers to the `SegmentType::File` / `FileSegmentDesc` storage-segment model, which addresses files or block devices by path and offset and does not require an underlying filesystem; `ub_nds` passes block-device paths (such as `/dev/nvmeXnY`). TENT has only two segment types, Memory and File; the File segment describes a storage medium (regular file or block device) by "path + offset", so `ub_nds`, as a block-device storage transport, reuses `SegmentType::File` / `FileSegmentDesc`.

## 3. Overall Design

### 3.1 Component Breakdown

```mermaid
graph TB
    subgraph Classic["Classic Transfer Engine"]
        MT[MultiTransport] --> T1[UBNDSTransport<br/>ub_nds_transport]
    end
    subgraph TENT["TENT"]
        SEL[TransportSelector] --> T2[UBNDSTransport<br/>tent/transport/ub_nds]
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
    Core --> DEV[(Local NVMe block device / NVMe-oF remote device)]
```

- UBDIO provides transport-framework-independent asynchronous block-device I/O capability and does not define a unified transport abstraction;
- Classic TE and TENT each implement their own `Transport` interface and map request semantics to `ubdio`;
- `nvmeof_transport` keeps the GDS capability, while block-device direct storage is carried by the independent `ub_nds_transport`.

### 3.2 Code Boundaries and Naming

| Item | Classic TE | TENT |
|---|---|---|
| Component name | `ub_nds` | `ub_nds` |
| Transport class | `UBNDSTransport` | `UBNDSTransport` |
| Transport name / protocol name | `ub_nds` | `ub_nds` |
| Code location | `include/transport/ub_nds_transport/`, `src/transport/ub_nds_transport/` | `tent/include/tent/transport/ub_nds/`, `tent/src/transport/ub_nds/` |
| Compile switch | `USE_UB_NDS` | `USE_UB_NDS` |
| Segment model | Independent `ub_nds` protocol storage-segment (block device) description | TENT `SegmentType::File` |

UBDIO serves as the shared code module for both (independent directory/namespace `ubdio`), providing file/buffer handles, channels, and batch-task management, and avoiding UBDIO API details spreading into each transport implementation.

## 4. UBDIO Module Design

### 4.1 API

| Capability | UBDIO API | Responsibility |
|---|---|---|
| Lifecycle | `ubdio_init` / `ubdio_deinit` | Process-level reference-counted management; initialize on first use, deinitialize after all channels are destroyed; manage ACL device context |
| Memory registration | `ubdio_buf_register` / `ubdio_buf_deregister` | Maintain local buffer registration state and reference counts for sharing across engines/transports |
| File registration | `ubdio_file_register` / `ubdio_file_deregister` | Open a local block-device fd and cache/manage UBDIO file handles |
| Async channel | `ubdio_aio_channel_create` / `ubdio_aio_channel_destroy` | Lazily create a channel per worker thread; each channel belongs to the creating thread and serves a single block-device handle |
| Batch submission | `ubdio_aio_submit` | Convert batch descriptors into UBDIO batch requests and handle `-EAGAIN` backpressure |
| Completion reclamation | `ubdio_aio_poll` / `ubdio_aio_wait` / `ubdio_aio_drain` | Reclaim completion events and fill in task status; drain channels before teardown |

### 4.2 Execution Model

**Initialization and device context**

- UBDIO initialization is process-level; `ubdio` uses reference counting for initialization and buffer registration, supporting multiple transport instances in one process;
- If no device is explicitly configured, the current device is obtained through ACL; worker threads bind the same device context before using UBDIO;
- All channels must be drained and destroyed before `ubdio_deinit` and buffer deregistration.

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
- The shutdown order is unified as: stop workers and drain channels → deregister files/buffers → `ubdio_deinit`.

## 5. Classic TE: ub_nds_transport

### 5.1 Integration

- `UBNDSTransport` is an independent transport implementing the Classic TE `Transport` interface (`allocateBatchID`/`freeBatchID`/`submitTransfer`/`submitTransferTask`/`getTransferStatus`/`registerLocalMemory`/`unregisterLocalMemory`, etc.), with `getName()` returning `ub_nds`;
- `MultiTransport::installTransport()` provides a `ub_nds` branch, installed by `TransferEngine` when `USE_UB_NDS` is enabled at compile time; it does not depend on `USE_NVMEOF`/`USE_CUDA`;
- `USE_UB_NDS` compiles `ub_nds_transport` and `ubdio` sources and links AscendCL and the UBDIO user-space library; a test stub is provided for hardware-less environments and is used only for builds and unit tests, never on the production path.

### 5.2 Segment Descriptor and Local Paths

- Segment descriptors are published under the independent protocol name `ub_nds`, isolated from the existing `nvmeof` protocol;
- `TransferMetadata::SegmentDesc` uses different buffer fields per protocol (memory protocols use `buffers`, `nvmeof` uses `nvmeof_buffers`), and `transfer_metadata.cpp` encodes/decodes by `protocol` branch; `NVMeoFBufferDesc` contains `file_path`, `length`, and `local_path_map`. The `ub_nds` protocol uses `ub_nds_buffers` in `SegmentDesc` to carry block-device buffer descriptions (`file_path`, `length`, `local_path_map`); `encodeSegmentDesc`/`decodeSegmentDesc`, dump, protocol comparison, and related tests cover this protocol branch.
- The segment descriptor follows the existing `nvmeof` file-buffer semantics: logical `file_path`, `length`, and `local_path_map`; each client resolves the local block-device path from `local_path_map[local_server_name]`;
- `ub_nds_transport` caches `ubdio` file handles by `(segment_id, buffer_id)`, opening the local path on first use and registering the UBDIO handle.

### 5.3 Submission Flow and Semantics

```mermaid
sequenceDiagram
    participant App as Application
    participant T as UBNDSTransport
    participant U as UBDIO
    participant W as Device Worker

    App->>T: submitTransfer / submitTransferTask
    T->>U: Append batch descriptor items, resolve segment and local path
    T->>U: Acquire/create file handle
    T->>W: Enqueue descriptor by block-device handle
    T-->>App: Status::OK
    W->>U: Submit undispatched items via thread-exclusive channel
    U->>U: ubdio_aio_submit, reclaim completions and retry if needed
    U-->>W: Completion event
    W->>U: ubdio_aio_poll to fill task status
    App->>T: getTransferStatus
    T->>U: Read task status
    T-->>App: WAITING / COMPLETED / FAILED
```

- **Allocation and release**: `allocateBatchID` allocates a batch descriptor; `freeBatchID` releases it after all requests reach terminal state. Per the mainline `Transport` contract, `freeBatchID` may return `BatchBusy` because completion callbacks have not finished; callers retry via the existing MultiTransport deferred-cleanup mechanism;
- **Slice mapping**: `submitTransferTask` splits requests according to the file-buffer range in the segment, computes local file offsets and lengths, and generates UBDIO items; a batch allows only one block-device handle and one opcode;
- **Memory registration**: `registerLocalMemory` initializes UBDIO and registers the buffer on first call, and `unregisterLocalMemory` symmetrically deregisters it; both paths share `ubdio`'s reference counting and multi-instance support;
- **Status query**: `getTransferStatus` aggregates terminal states of the task's slices and computes transferred bytes without accessing channels, so it can be polled periodically;
- **Failure semantics**: on missing segment descriptors, protocol mismatch, invalid local path, file-handle creation failure, or hard submission errors, return an error or mark only the corresponding task failed without affecting resources of other batches.

## 6. TENT: ub_nds transport

### 6.1 Adaptation Principles

TENT's runtime uniformly handles request merging, transport selection, slicing, failover, and metrics; the `ub_nds` backend implements only data-plane movement and does not duplicate TENT control logic or reuse Classic TE's `Slice`/`BatchID` semantics.

### 6.2 Integration Points

| Integration point | Design |
|---|---|
| TransportType | The enum in `tent/common/types.h` includes `UB_NDS` before the `kNumTransportTypes` sentinel, mapped to `"ub_nds"`; existing enum values remain unchanged. The C API constant (`TRANSPORT_*` in `transfer_engine.h`) and Python bindings include the corresponding value |
| Transport implementation | `tent/include/tent/transport/ub_nds/` and `tent/src/transport/ub_nds/`; class `UBNDSTransport` inherits `tent::Transport` |
| Build | Build artifact `tent_xport_ub_nds`, controlled by `USE_UB_NDS`, links `ubdio`, AscendCL, and the UBDIO library, and is added to `tent_transport_all` and the transport link list |
| Loading | `transport_loader` creates the backend under `USE_UB_NDS` according to `transports/ub_nds/enable` (disabled by default) and places it in `transport_list_[UB_NDS]` |
| Selection | The default `SegmentType::File` policy (currently `{GDS, IOURING}`) includes `ub_nds`, e.g. `["ub_nds", "gds", "io_uring"]`; `getSupportedTransports` includes `UB_NDS` |
| Storage segment (File) | Consumes the path in TENT's `SegmentType::File` and `FileSegmentDesc` (`FileBufferDesc.path`/`length`/`offset`; block-device paths in this proposal), without introducing Classic TE protocol fields |

### 6.3 TENT Transport Contract

- **Capability declaration**: declare `dram_to_file` (Host DDR) and `gpu_to_file` (NPU HBM; TENT's `AscendPlatform` currently maps NPU memory to `MTYPE_CUDA`, so `gpu_to_file` is used for the check); TENT's `SegmentType::File` selection uses this to determine whether `ub_nds` is available; capabilities must not be over-declared so failures can fall back to GDS/io_uring or other storage transports.
- **install / uninstall / quiesce**: `install` saves the control plane and configuration and initializes `ubdio`; `quiesce` drains in-flight I/O, stops workers, and destroys channels before memory and segment resources are released; `uninstall` performs final deregistration.
- **allocateSubBatch / freeSubBatch**: on allocation, a SubBatch reserves `max_size` task slots; submission only appends tasks and keeps task addresses stable; `size()` returns the number of appended tasks; all tasks must be terminal before release.
- **submitTransferTasks (all-or-nothing)**: all validation (capacity, segment type, file path, alignment, memory registration state, block-device handle availability) completes before submission; on validation failure, no task is appended and no I/O is generated; on success, tasks are appended and scheduled in request order. This guarantees TENT can safely fail over to another backend without duplicate execution.
- **getTransferStatus**: read-only and repeatable; writes `transferred_bytes` before publishing `TransferStatusEnum::COMPLETED`; terminal states are stable and never regress.
- **addMemoryBuffer / removeMemoryBuffer**: for local buffers accessible to UBDIO (NPU HBM, Host DDR), call `ubdio_buf_register`/`ubdio_buf_deregister` and register `UB_NDS` in the buffer's available transports; declare no capability for other locations.
- **Status publication**: completion status filled in by `ubdio` maps to TENT's `TransferStatusEnum`, converting completion events into task terminal states for TENT polling and failover.

## 7. Measurements

The following measurements were obtained in a **950DT + UB_SSD** environment with the **GLM5.3 w4a4c8** workload; the DDR baseline uses `Ascend_Direct_Transport`, and UB_SSD is this proposal's `ub_nds` block-device path.

### 7.1 End-to-End Performance

At equal capacity, UB_SSD's mean TTFT is 44.42% lower than DDR's with throughput (TPS including cached) up 31.53%; compared with DDR+SSD, TTFT is 61.25% lower with throughput (TPS including cached) up 67.05%.

| Metric | DDR | DDR+SSD | UB_SSD |
|---|---:|---:|---:|
| TTFT mean (s) | 12.60 | 18.07 | 7.00 |
| Hit rate (%) | 98.96 | 98.95 | 98.96 |
| QPS | 1.55 | 1.22 | 2.03 |
| TPS (incl. cached) | 206,838 | 162,857 | 272,054 |
| TPS (excl. cached) | 1,655 | 1,308 | 2,179 |

| Comparison | UB_SSD vs DDR+SSD | UB_SSD vs DDR |
|---|---:|---:|
| TTFT reduction | 61.25% | 44.42% |
| Hit rate difference (pp) | 0.00 | -0.00 |
| TPS (incl. cached) improvement | 67.05% | 31.53% |
| TPS (excl. cached) improvement | 66.54% | 31.67% |
| QPS improvement | 66.13% | 31.50% |

UB_SSD's performance advantage over DDR mainly comes from higher bandwidth utilization; their hit rates are essentially equal.

### 7.2 Mooncake Benchmark Transfer Performance

Requests are constructed according to the GLM5.3 w4a4c8 model workload (equivalent to 83968B/slice). Mooncake benchmark compares the put/get performance of DDR (`Ascend_Direct_Transport`) and UB_SSD (the `ub_nds` block-device path):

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
| UB_SSD | put | 1 | 120 | 0.97 | 94.54 | 0.10 |
| UB_SSD | put | 50 | 6,000 | 2.89 | 102.46 | 4.58 |
| UB_SSD | put | 100 | 12,000 | 6.26 | 139.94 | 6.71 |
| UB_SSD | put | 1,000 | 120,000 | 38.88 | 370.60 | 25.32 |
| UB_SSD | put | 2,737 | 328,440 | 106.78 | 756.41 | 33.96 |
| UB_SSD | get | 1 | 120 | 0.06 | 3.84 | 2.44 |
| UB_SSD | get | 50 | 6,000 | 1.45 | 15.66 | 29.97 |
| UB_SSD | get | 100 | 12,000 | 3.04 | 28.22 | 33.25 |
| UB_SSD | get | 1,000 | 120,000 | 32.60 | 259.41 | 36.18 |
| UB_SSD | get | 2,737 | 328,440 | 89.44 | 668.55 | 38.42 |

At small batch sizes (few keys), the per-submission/completion overhead of UB_SSD is more noticeable; as the batch grows, UB_SSD's steady-state bandwidth and completion time become better, reaching 33.96 GB/s and 38.42 GB/s for put/get at 2,737 keys, respectively. UB_SSD's advantage over DDR mainly comes from higher bandwidth utilization.

## 8. Follow-up Work

Split into two stages in submission order:

1. **Classic TE ub_nds_transport**: implement the `ubdio` module and the independent `ub_nds_transport`, and complete the `ub_nds` protocol segment descriptor, build switch, and tests; submitted as the first PR.
2. **TENT ub_nds transport**: register `TransportType::UB_NDS`, integrate loading and selection, and implement sub-batches, all-or-nothing submission, status publication, memory registration, and `quiesce` per TENT's `Transport` contract, reusing the `ubdio` module. Submitted after the first item is merged.

## 9. References

- Mooncake Project Overall Roadmap: https://github.com/kvcache-ai/Mooncake/issues/1883
- [#3713 Original combined RFC (NPU-direct NVMe-oF storage and Master SSD segment management, closed)](https://github.com/kvcache-ai/Mooncake/issues/3713)
- [#3282 TENT native UB foundation and URMA resource management](https://github.com/kvcache-ai/Mooncake/pull/3282)
- [#3796 TENT native UB endpoint bootstrap and READ/WRITE data path](https://github.com/kvcache-ai/Mooncake/pull/3796)
- TENT overview: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/overview.md
- TENT transport selector: https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/design/tent/transport-selector.md
