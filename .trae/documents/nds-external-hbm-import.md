# NDS 外部 HBM 导出/导入（nvmeof）实现计划

## Context（背景与目标）

两台机器都以 `nvmeof` 协议跑 Mooncake client：

* **机器 A**：以 `-DHAVE_ACL` 编译（有 Ascend NPU/HBM）。

* **机器 B**：**不**使用 `HAVE_ACL` 编译（无 NPU）。

目标：A 在 `nds_buf_register()` 成功后调用 `nds_export_hbm_resource()`（[nds.h#L119](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/include/transport/nvmeof_transport/nds.h#L119)）导出设备级 HBM 资源，并通过 master 元数据把该资源随 nvmeof 段描述符一起发布；B 在**自己的** **`nds_init()`** **之前**构造 `nds_external_hbm_config_t` 并调用 `nds_configure_external_hbm()`（[nds.h#L131](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/include/transport/nvmeof_transport/nds.h#L131)）完成导入。**其余读写流程保持不变**。

当前状况：

* `nds_export_hbm_resource` / `nds_configure_external_hbm` 仅在头文件中声明，**全仓 C++ 无任何调用**。

* `encodeSegmentDesc`（[transfer\_metadata.cpp#L277-L463](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transfer_metadata.cpp#L277-L463)）**缺少** **`nvmeof`** **分支**，会落到 `else` 返回 `ERR_METADATA`——即 C++ 目前根本无法发布 protocol=="nvmeof" 的段描述符（nvmeof 段只由 `scripts/register.py` 直写 etcd）。因此必须补该分支。

## 已确认设计决策

1. **承载方式**：扩展 nvmeof 段描述符（`SegmentDesc` 顶层新增字段 + 补 `encodeSegmentDesc` 的 nvmeof 分支）。
2. **B 的识别方式**：自动扫描进程内已缓存的段描述符，找到携带该资源的 nvmeof desc。
3. **B 触发位置**：`NVMeoFTransport::registerLocalMemory` 内、`nds_init()` 之前。
4. **远端 HBM 地址**：由应用层显式传入作为 IO `buf`；元数据仅携带资源（并附 addr/length 供参考）。
5. **A 发布目标**：`local_server_name_` 对应的 nvmeof 段描述符。
6. **调用顺序约定**：要求调用方**先** **`openSegment`** **再** **`registerLocalMemory`**（保证 B 扫描时缓存已命中）。
7. **B 侧注册/IO**：external HBM 模式下跳过 `nds_buf_register`/`nds_buf_deregister`；`submitTransferTask` 仍走 `nds_batch_io_*` 不变。

## 实现步骤

### 1. 元数据结构 —— `mooncake-transfer-engine/include/transfer_metadata.h`

在 `NVMeoFBufferDesc`（[:67-71](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/include/transfer_metadata.h#L67-L71)）之后新增两个**纯 POD/可 JSON 序列化**结构（**不 include** **`nds.h`**，避免把 NDS 头暴露给所有 transport；`eid` 用 32 字符十六进制字符串，风格同 `DeviceDesc::eid`）：

```cpp
struct NdsHbmResourceDesc {
    uint32_t version = 0;
    uint32_t struct_size = 0;
    std::string eid;          // 16 字节 -> 32 hex
    uint32_t uasid = 0;
    uint32_t jetty_id = 0;
    uint32_t token_id = 0;
    uint32_t token_value = 0;
    uint32_t seg_attr = 0;
    uint64_t addr = 0;        // 远端 HBM VA，仅作参考
    uint64_t length = 0;      // 远端已注册长度，仅作参考
};

struct NdsExternalHbmDesc {
    uint32_t version = 0;     // 写入时 = NDS_EXTERNAL_HBM_CONFIG_VERSION
    uint32_t flags = 0;
    std::string owner;        // 发布者 segment_name，便于日志定位
    NdsHbmResourceDesc resource;
};
```

在 `SegmentDesc` 中、紧跟 `nvmeof_buffers`（[:96](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/include/transfer_metadata.h#L96)）之后新增：

```cpp
        bool has_nds_external_hbm = false;   // 用显式 bool，避免 version 默认值歧义
        NdsExternalHbmDesc nds_external_hbm;
```

新增公共方法声明（[:166](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/include/transfer_metadata.h#L166) 附近）：

```cpp
    // A 侧：对已存在的 nvmeof 段描述符做 JSON 读-改-写，写入资源子树。
    int publishNvmeofExternalHbm(const std::string &segment_name,
                                 const NdsExternalHbmDesc &hbm);
    // B 侧：返回已缓存 desc 中第一个携带资源的 nvmeof 段（无则 nullptr）。
    std::shared_ptr<SegmentDesc> findNvmeofExternalHbmDesc();
```

### 2. 编解码与新增 API —— `mooncake-transfer-engine/src/transfer_metadata.cpp`

* 在文件内匿名命名空间抽两个复用函数，避免键名漂移：

  * `static Json::Value encodeNdsExternalHbm(const NdsExternalHbmDesc &)`

  * `static bool decodeNdsExternalHbm(const Json::Value &, NdsExternalHbmDesc &)`

  * 注意 JsonCpp 的 `uint32_t` 重载歧义，统一 `static_cast<Json::UInt>(...)`。

* **`encodeSegmentDesc`** **新增 nvmeof 分支**：插在 cxl 分支（[:444-456](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transfer_metadata.cpp#L444-L456)）与 `else`（[:457-461](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transfer_metadata.cpp#L457-L461)）之间。

  * `segmentJSON["buffers"]` 写 `nvmeof_buffers`（`file_path` / `length` / `local_path_map`），键名与 decode 对齐；

  * 若 `desc.has_nds_external_hbm`，写 `segmentJSON["nds_external_hbm"]`。

* **`decodeSegmentDesc`** **nvmeof 分支补解析**（[:776-787](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transfer_metadata.cpp#L776-L787)）：用 `isMember` 宽容读取 `nds_external_hbm`，`has_nds_external_hbm = (eid.size()==32)`；**不做整体失败返回**，保证老客户端/无该字段时仍可解析。

* **`publishNvmeofExternalHbm`**：采用 **JSON 级读-改-写**（`storage_plugin_->get(getFullMetadataKey(name))` → 设置 `nds_external_hbm` → `set(...)`），从而**保留** **`register.py`** **写入的** **`server_name`** **等未知字段**（若改走 `encodeSegmentDesc` 会丢字段）。写后清理本地缓存条目，确保后续 `getSegmentDescByName` 重新拉取。

* **`findNvmeofExternalHbmDesc`**：按 `syncSegmentCache`（[:936-947](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transfer_metadata.cpp#L936-L947)）方式加 `segment_lock_` 读锁遍历 `segment_id_to_desc_map_`，返回首个 `protocol=="nvmeof" && has_nds_external_hbm` 的 desc。

* 可选：在 [transfer\_metadata\_dump.cpp#L37](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transfer_metadata_dump.cpp#L37) 后加一行日志打印 `eid/token_id/addr/length`，便于验证。

### 3. 传输层 —— `nvmeof_transport.h` / `nvmeof_transport.cpp`

头文件（`include/transport/nvmeof_transport/nvmeof_transport.h`，`#ifdef USE_NDS` 段 [:140-168](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/include/transport/nvmeof_transport/nvmeof_transport.h#L140-L168) 内）新增：

```cpp
    std::mutex nds_init_mutex_;              // 串行化 nds_init/configure
    bool external_hbm_configured_ = false;   // B 侧：已配置外部 HBM
    bool nds_hbm_exported_ = false;          // A 侧：已导出并发布资源
    void ensureNdsInitialized();             // 抽出 registerLocalMemory 内的初始化块
#ifndef HAVE_ACL
    int tryConfigureExternalHbm();           // 扫描缓存 + 构造 config + configure
#endif
```

`.cpp` 改动（[nvmeof\_transport.cpp](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transport/nvmeof_transport/nvmeof_transport.cpp)）：

* 匿名命名空间新增 `eidToHex(const uint8_t[16])` / `hexToEid(const std::string&, uint8_t[16])`（不要用十进制 `parseFromString`）。

* 把 `registerLocalMemory` 中 `if (!nds_initialized_) { … }`（[:492-538](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transport/nvmeof_transport/nvmeof_transport.cpp#L492-L538)）抽为 `ensureNdsInitialized()`，用 `nds_init_mutex_` 串行化，顺序：

  * `HAVE_ACL`：`aclrtSetDevice`；

  * 非 `HAVE_ACL`：先 `tryConfigureExternalHbm()`；**成功则跳过**原有硬编码 `nds_remote_configure`，失败则回退到原行为（不改现网）；

  * `nds_init()` → `nds_initialized_=true` → `initializeNdsThreadPool()` → 预分配 handle（`preAllocateHandles` 保持走 `nds_batch_io_setup`，IO 不变）。

* **A 侧（`#ifdef HAVE_ACL`）**：在 `nds_buf_register` 成功（[:539-545](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transport/nvmeof_transport/nvmeof_transport.cpp#L539-L545)）之后，若 `!nds_hbm_exported_`：调用 `nds_export_hbm_resource(&res)` → 转成 `NdsExternalHbmDesc`（`version=NDS_EXTERNAL_HBM_CONFIG_VERSION`、`owner=local_server_name_`、`addr=reinterpret_cast<uint64_t>(addr)`、`length`）→ `metadata_->publishNvmeofExternalHbm(local_server_name_, hbm)` → 置 `nds_hbm_exported_=true`。导出是设备级共享，只做一次。

* **B 侧（`#else`）**：`tryConfigureExternalHbm()` 用 `metadata_->findNvmeofExternalHbmDesc()` 命中后，把 `resource` 各字段（`eid` 经 `hexToEid` 还原 16 字节）填入 `nds_external_hbm_config_t`，`version=NDS_EXTERNAL_HBM_CONFIG_VERSION`、`struct_size=sizeof(...)`、`flags` 取 desc 值，调用 `nds_configure_external_hbm(&config)`，成功置 `external_hbm_configured_=true` 并打日志（含 `owner`/`addr`/`length`）。

* **B 侧跳过注册**：在 `registerLocalMemory` 里，`external_hbm_configured_` 为真时**跳过** **`nds_buf_register`**（[:539](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transport/nvmeof_transport/nvmeof_transport.cpp#L539)）；`unregisterLocalMemory`（[:552-567](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transport/nvmeof_transport/nvmeof_transport.cpp#L552-L567)）同理跳过 `nds_buf_deregister`。

* **析构**：`~NVMeoFTransport`（[:106-121](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transport/nvmeof_transport/nvmeof_transport.cpp#L106-L121)）在 `nds_deinit()` **之后**，若 `external_hbm_configured_` 则调用 `nds_configure_external_hbm(nullptr)` 复位（[nds.h#L122](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/include/transport/nvmeof_transport/nds.h#L122)：NULL 在 deinit 后关闭）。

### 4. Stub 补符号 —— `src/transport/nvmeof_transport/nds_stub.cpp`

`NDS_USE_STUB` 构建目前**缺少这两个符号会链接失败**。补 `nds_export_hbm_resource`（返回 version/struct\_size + 固定 `eid=0..15`，便于断言）与 `nds_configure_external_hbm`（`NULL` 复位、否则记录已配置）。

### 5. 调用顺序约定（应用/测试侧）

B 侧必须先 `openSegment`（`TransferEngineImpl::openSegment` → `getSegmentID` 会把 desc 拉入缓存，见 [transfer\_metadata.cpp#L1037-L1057](file:///home/qiuruiqi/prj/Mooncake/mooncake-transfer-engine/src/transfer_metadata.cpp#L1037-L1057)），再 `registerLocalMemory`，扫描才能命中。测试 `tests/nvmeof_nds_transport_test.cpp` 的 `SetUp` 中把 `registerLocalMemory` 与 `openSegment` 顺序互换即可。

## 验证

1. 构建：A/B 分别 `cmake -DUSE_NVMEOF=ON -DUSE_NDS=ON -DHAVE_ACL=ON/OFF`；用 `-- VERBOSE=1` 确认编译命令含 `-DHAVE_ACL`（前情曾在此踩坑）。
2. A 侧：`python scripts/register.py <etcd> <seg> <file/dev>` 建段 → 运行 A（HAVE\_ACL）→ 期望日志出现 `nds_buf_register success` → `published NDS HBM resource to segment …`；`etcdctl get mooncake/nvmeof/<seg>` 应出现 `nds_external_hbm` 子树。
3. B 侧：先 `openSegment(A 的 nvmeof 段名)` 再 `registerLocalMemory` → 期望日志 `external HBM configured from segment … , remote_addr=0x…`，且打印 `skip nds_buf_register under external HBM mode`。
4. 单机 stub 冒烟：`-DNDS_USE_STUB=ON` 下跑 `nvmeof_nds_transport_test`，验证 `publishNvmeofExternalHbm → decode → nds_configure_external_hbm` 的字段映射闭环。
5. 回归：`nvmeof_gds_transport_test`（GDS `#else` 分支不受影响，只是 `SegmentDesc` 多了字段）、非 NDS 的 nvmeof 用例，确认 `encodeSegmentDesc` 新增分支不影响既有协议。

## 主要风险

* **nds.h 注释**：external 模式下 `buf_register/deregister` 与 legacy batch IO 被拒——按决策 7，B 跳过 buf\_register 但保留 batch IO（依用户要求"读写流程不变"）；若实测 `nds_batch_io_submit` 被拒，需改走 `nds_aio_*`（会扩大改动，另行确认）。

* **段名一致性**：A 用 `local_server_name_`、B 用 `openSegment` 的名字，二者经同一 `getFullMetadataKey` 派生 key，必须一致（store nvmeof 部署需保证该名即 nvmeof 段名）。

* **多 A 场景**：`findNvmeofExternalHbmDesc` 取首个命中，多个外部 HBM owner 时行为未定义，本次按单 A 处理。

