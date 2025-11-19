# Keywords Index: storage_impl.cpp

**Source:** `src/storage/storage_impl.cpp`
**Total Keywords:** 407

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Admin`

```

Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `AdminToReader`

```

Status Storage::AdminToReader() {
    LOG_INFO(fmt::format("Start to update storage from admin mode to reader"));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `AdminToReaderBottom`

```

Status Storage::AdminToReaderBottom(TxnTimeStamp system_start_ts) {

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `AdminToWriter`

```

Status Storage::AdminToWriter() {

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `AttachCatalog`

```

    this->AttachCatalog(max_checkpoint_ts);

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Attempt`

```
            if (target_mode != StorageMode::kAdmin) {
                UnrecoverableError("Attempt to set storage mode from UnInit to UnInit");
       ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `admin`

```
Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `after`

```

    // start WalManager after TxnManager since it depends on TxnManager.
    wal_mgr_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `appender`

```
import :txn_state;
import :mem_index_appender;
import :catalog_cache;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `attempt`

```
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError("Unexpected: attempt to init initialized status sto...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `auto`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `BGMemIndexTracer`

```
    }
    memory_index_tracer_ = std::make_unique<BGMemIndexTracer>(config_ptr_->MemIndexMemoryQuota(), new_txn_mgr_.get());
    memory_index_tracer_-...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `BGTaskProcessor`

```
    }
    bg_processor_ = std::make_unique<BGTaskProcessor>();

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Background`

```
    if (bg_processor_ != nullptr) {
        UnrecoverableError("Background processor was initialized before.");
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `BeginRecoveryTxn`

```
    //    }
    std::unique_ptr<NewTxn> recovery_txn = new_txn_mgr_->BeginRecoveryTxn();
    Status status = NewCatalog::MemIndexRecover(recovery_txn....
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `BeginTxn`

```

    auto *new_txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `BufferManager`

```
    }
    buffer_mgr_ = std::make_unique<BufferManager>(config_ptr_->BufferManagerSize(),
                                                  std::make_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `BufferManagerSize`

```
    }
    buffer_mgr_ = std::make_unique<BufferManager>(config_ptr_->BufferManagerSize(),
                                                  std::make_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `BuiltinFunctions`

```

    BuiltinFunctions builtin_functions(new_catalog_.get());
    builtin_functions.Init();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `background_process`

```
import :status;
import :background_process;
import :dump_index_process;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `before`

```
        if (wal_mgr_ != nullptr) {
            UnrecoverableError("WAL manager was initialized before.");
        }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `bg_processor_`

```

    if (bg_processor_ != nullptr) {
        UnrecoverableError("Background processor was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `bg_task`

```
import :status;
import :bg_task;
import :periodic_trigger_thread;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `break`

```
                // Not init remote store
                break;
            }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `buffer`

```
import :config;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `buffer_manager`

```
import :config;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `buffer_mgr_`

```
    // Construct buffer manager
    if (buffer_mgr_ != nullptr) {
        buffer_mgr_->Stop();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `builtin_functions`

```
import :new_txn_manager;
import :builtin_functions;
import :logger;
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CacheResultNum`

```
    }
    size_t cache_result_num = config_ptr_->CacheResultNum();
    if (result_cache_manager_ == nullptr) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Can`

```
            if (!status.ok()) {
                UnrecoverableError("Can't rollback txn for creating 'default_db'");
            }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Catalog`

```
    kv_store_ = std::make_unique<KVStore>();
    Status status = kv_store_->Init(config_ptr_->CatalogDir());
    if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CatalogDir`

```
    kv_store_ = std::make_unique<KVStore>();
    Status status = kv_store_->Init(config_ptr_->CatalogDir());
    if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Checkpoint`

```

    auto *new_txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CheckpointInterval`

```

    i64 checkpoint_interval_sec = config_ptr_->CheckpointInterval() > 0 ? config_ptr_->CheckpointInterval() : 0;
    periodic_trigger_thread_->checkp...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CheckpointPeriodicTrigger`

```
    i64 checkpoint_interval_sec = config_ptr_->CheckpointInterval() > 0 ? config_ptr_->CheckpointInterval() : 0;
    periodic_trigger_thread_->checkpo...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CleanupInterval`

```

    i64 cleanup_interval = config_ptr_->CleanupInterval() > 0 ? config_ptr_->CleanupInterval() : 0;
    periodic_trigger_thread_->new_cleanup_trigger...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CleanupPeriodicTrigger`

```
    i64 cleanup_interval = config_ptr_->CleanupInterval() > 0 ? config_ptr_->CleanupInterval() : 0;
    periodic_trigger_thread_->new_cleanup_trigger_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Commit`

```
                                                config_ptr_->WALCompactThreshold(),
                                                config_ptr_->Flush...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CommitRecovery`

```
    }
    status = recovery_txn->CommitRecovery();
    if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CommitTxn`

```
    }
    status = new_txn_mgr_->CommitTxn(new_txn);
    if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CompactInterval`

```

    i64 compact_interval = std::max(config_ptr_->CompactInterval(), {0});
    periodic_trigger_thread_->compact_trigger_ = std::make_shared<CompactPe...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CompactPeriodicTrigger`

```
    i64 compact_interval = std::max(config_ptr_->CompactInterval(), {0});
    periodic_trigger_thread_->compact_trigger_ = std::make_shared<CompactPer...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CompactionProcessor`

```
    }
    compact_processor_ = std::make_unique<CompactionProcessor>();
    compact_processor_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Config`

```

Storage::Storage(Config *config_ptr) : config_ptr_(config_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ConflictType`

```
    NewTxn *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create default_db"), TransactionType::kCreateDB);
    Status status = txn->Cre...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Construct`

```

        // Construct wal manager
        if (wal_mgr_ != nullptr) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CreateBucket`

```
        try {
            status = VirtualStore::CreateBucket();
        } catch (std::exception &e) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CreateDatabase`

```
    NewTxn *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create default_db"), TransactionType::kCreateDB);
    Status status = txn->Cre...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `CreateDefaultDB`

```
    if (system_start_ts == 0) {
        CreateDefaultDB();
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `cache_result_num`

```
    }
    size_t cache_result_num = config_ptr_->CacheResultNum();
    if (result_cache_manager_ == nullptr) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `case`

```
        switch (config_ptr_->StorageType()) {
            case StorageType::kLocal: {
                // Not init remote store
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `catalog`

```
import :wal_manager;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `catalog_cache`

```
import :mem_index_appender;
import :catalog_cache;
import :meta_cache;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `catch`

```
            status = VirtualStore::CreateBucket();
        } catch (std::exception &e) {
            status = Status::Unknown(e.what());
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `change`

```
Status Storage::UnInitFromReader() {
    LOG_INFO(fmt::format("Start to change storage from readable mode to un-init"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `changing`

```
    }
    LOG_INFO(fmt::format("Finishing changing storage from readable mode to un-init"));
    return Status::OK();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `checkpoint`

```

    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `checkpoint_interval_sec`

```

    i64 checkpoint_interval_sec = config_ptr_->CheckpointInterval() > 0 ? config_ptr_->CheckpointInterval() : 0;
    periodic_trigger_thread_->checkp...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `checkpoint_trigger_`

```
    i64 checkpoint_interval_sec = config_ptr_->CheckpointInterval() > 0 ? config_ptr_->CheckpointInterval() : 0;
    periodic_trigger_thread_->checkpo...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `checkpoint_ts`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `cleanup_interval`

```

    i64 cleanup_interval = config_ptr_->CleanupInterval() > 0 ? config_ptr_->CleanupInterval() : 0;
    periodic_trigger_thread_->new_cleanup_trigger...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `code_`

```
    if (!status.ok()) {
        if (status.code_ == ErrorCode::kDuplicateDatabaseName) {
            // Only valid for unit test
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `commit`

```
        if (wal_system_start_ts < system_start_ts) {
            LOG_WARN(fmt::format("Wal max commit ts: {} is less than checkpoint txn commit ts: {}...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `compact`

```
import :dump_index_process;
import :compaction_process;
import :object_storage_process;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `compact_interval`

```

    i64 compact_interval = std::max(config_ptr_->CompactInterval(), {0});
    periodic_trigger_thread_->compact_trigger_ = std::make_shared<CompactPe...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `compact_processor_`

```

    if (compact_processor_ != nullptr) {
        UnrecoverableError("compact processor was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `compact_trigger_`

```
    i64 compact_interval = std::max(config_ptr_->CompactInterval(), {0});
    periodic_trigger_thread_->compact_trigger_ = std::make_shared<CompactPer...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `compaction_process`

```
import :dump_index_process;
import :compaction_process;
import :object_storage_process;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `config`

```
import :storage;
import :config;
import :buffer_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `config_ptr`

```

Storage::Storage(Config *config_ptr) : config_ptr_(config_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `config_ptr_`

```

Storage::Storage(Config *config_ptr) : config_ptr_(config_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `const`

```

ResultCacheManager *Storage::result_cache_manager() const noexcept {
    if (config_ptr_->ResultCache() != "on") {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `correct`

```

    // Set correct txn_id and timestamp
    new_txn_mgr_->SetCurrentTransactionID(max_txn_id);
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `create`

```
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_entries);
    // Init database, ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `creating`

```
            if (!status.ok()) {
                UnrecoverableError("Can't rollback txn for creating 'default_db'");
            }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `current`

```
        std::unique_lock<std::mutex> lock(mutex_);
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError(...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `current_mode`

```
Status Storage::SetStorageMode(StorageMode target_mode) {
    StorageMode current_mode = GetStorageMode();
    if (current_mode == target_mode) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `current_storage_mode_`

```
        std::unique_lock<std::mutex> lock(mutex_);
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError(...
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## D

### `DEFAULT_META_CACHE_SIZE`

```

    meta_cache_ = std::make_unique<MetaCache>(DEFAULT_META_CACHE_SIZE);

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `DataDir`

```
                                                config_ptr_->WALDir(),
                                                config_ptr_->DataDir(),
       ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("Storage");
#endif
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Different`

```
    if (compact_processor_ != nullptr) {
        compact_processor_->Stop(); // Different from Readable
        compact_processor_.reset(); // Differe...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `DumpIndexProcessor`

```
    }
    dump_index_processor_ = std::make_unique<DumpIndexProcessor>();
    dump_index_processor_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `database`

```
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_entries);
    // Init database, ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `default`

```
import :buffer_manager;
import :default_values;
import :wal_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `default_db`

```
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_entries);
    // Init database, ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `default_values`

```
import :buffer_manager;
import :default_values;
import :wal_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `depends`

```

    // start WalManager after TxnManager since it depends on TxnManager.
    wal_mgr_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `dump`

```
import :background_process;
import :dump_index_process;
import :compaction_process;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `dump_index_process`

```
import :background_process;
import :dump_index_process;
import :compaction_process;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `dump_index_processor_`

```

    if (dump_index_processor_ != nullptr) {
        UnrecoverableError("dump index processor was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## E

### `Error`

```
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError("Unexpected: attempt to init initialized status sto...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ErrorCode`

```
    if (!status.ok()) {
        if (status.code_ == ErrorCode::kDuplicateDatabaseName) {
            // Only valid for unit test
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Expect`

```
    if (reader_init_phase_ != ReaderInitPhase::kPhase1) {
        UnrecoverableError(fmt::format("Expect current storage mode is READER with Phase1"))...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `empty`

```
        std::string persistence_dir = config_ptr_->PersistenceDir();
        if (!persistence_dir.empty()) {
            if (persistence_manager_ != n...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("Storage");
#endif
}
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `exception`

```
import :new_txn;
import :infinity_exception;
import :status;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import global_resource_usage;
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## F

### `Failed`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Failed to checkpoint: {}", status.message()));
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Finish`

```
    }
    LOG_INFO(fmt::format("Finish initializing storage from un-init mode to admin"));
    return Status::OK();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Finishing`

```
    }
    LOG_INFO(fmt::format("Finishing un-initializing storage from admin mode to un-init"));
    return Status::OK();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `FlushMethodAtCommit`

```
                                                config_ptr_->WALCompactThreshold(),
                                                config_ptr_->Flush...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `failed`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Init catalog failed: {}", status.message()));
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `files`

```
    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] =...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `finish`

```
    builtin_functions.Init();
    // Catalog finish init here.

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `fmt`

```
Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `follower`

```

// Used for follower and learner
Status Storage::UnInitFromReader() {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `format`

```
Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `found`

```

    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `from`

```
Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## G

### `GetInstance`

```

std::unique_ptr<KVInstance> Storage::KVInstance() { return kv_store_->GetInstance(); }

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `GetReplayEntries`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `GetResultCacheManagerPtr`

```

ResultCacheManager *Storage::GetResultCacheManagerPtr() const noexcept { return result_cache_manager_.get(); }

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `GetStorageMode`

```

StorageMode Storage::GetStorageMode() const {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Storage");
#endif
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `get`

```
                                                  std::make_shared<std::string>(config_ptr_->TempDir()),
                                             ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `global_resource_usage`

```
import extra_ddl_info;
import global_resource_usage;

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## H

### `here`

```
    builtin_functions.Init();
    // Catalog finish init here.

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
Storage::Storage(Config *config_ptr) : config_ptr_(config_ptr) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Storage");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Storage");
#endif
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Init`

```

Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `InitCatalog`

```

    Status status = NewCatalog::InitCatalog(meta_cache_.get(), kv_instance.get(), checkpoint_ts);
    if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `InitMemUsed`

```
    memory_index_tracer_ = std::make_unique<BGMemIndexTracer>(config_ptr_->MemIndexMemoryQuota(), new_txn_mgr_.get());
    memory_index_tracer_->InitM...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `InitRemoteStore`

```
                if (VirtualStore::IsInit()) {
                    VirtualStore::UnInitRemoteStore();
                }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `InitToAdmin`

```

Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `IsInit`

```
            case StorageType::kMinio: {
                if (VirtualStore::IsInit()) {
                    VirtualStore::UnInitRemoteStore();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `i64`

```
            }
            i64 persistence_object_size_limit = config_ptr_->PersistenceObjectSizeLimit();
            persistence_manager_ =
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ifdef`

```
Storage::Storage(Config *config_ptr) : config_ptr_(config_ptr) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Storage");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `import`

```

import :storage;
import :config;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `index`

```
import :background_process;
import :dump_index_process;
import :compaction_process;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:storage.impl;

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `infinity_context`

```
import :log_file;
import :infinity_context;
import :memindex_tracer;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:storage.impl;

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_txn;
import :infinity_exception;
import :status;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `init`

```

module infinity_core:storage.impl;

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `initialize`

```
Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `initialized`

```
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError("Unexpected: attempt to init initialized status sto...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `initializing`

```
    }
    LOG_INFO(fmt::format("Finish initializing storage from un-init mode to admin"));
    return Status::OK();
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `KVInstance`

```

std::unique_ptr<KVInstance> Storage::KVInstance() { return kv_store_->GetInstance(); }

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `KVStore`

```
    // Replay wal file wrap init catalog
    kv_store_ = std::make_unique<KVStore>();
    Status status = kv_store_->Init(config_ptr_->CatalogDir());
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `kv_instance`

```
void Storage::AttachCatalog(TxnTimeStamp checkpoint_ts) {
    auto kv_instance = this->KVInstance();

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `kv_store`

```
import :logger;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `kv_store_`

```
    // Replay wal file wrap init catalog
    kv_store_ = std::make_unique<KVStore>();
    Status status = kv_store_->Init(config_ptr_->CatalogDir());
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `LOG_INFO`

```
Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `LOG_WARN`

```
        if (wal_max_txn_id < max_txn_id) {
            LOG_WARN(fmt::format("Wal max txn id: {} is less than checkpoint txn id: {}", wal_max_txn_id, m...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `LRUNum`

```
                                                  persistence_manager_.get(),
                                                  config_ptr_->LRUNum())...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `LastCheckpointTS`

```

    status = new_txn->Checkpoint(wal_mgr_->LastCheckpointTS(), true);
    if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `learner`

```

// Used for follower and learner
Status Storage::UnInitFromReader() {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `lock`

```
    {
        std::unique_lock<std::mutex> lock(mutex_);
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `log`

```
import :wal_manager;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `log_file`

```
import :periodic_trigger;
import :log_file;
import :infinity_context;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `logger`

```
import :builtin_functions;
import :logger;
import :kv_store;
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## M

### `MemIndexAppender`

```
    }
    mem_index_appender_ = std::make_unique<MemIndexAppender>();
    mem_index_appender_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `MemIndexMemoryQuota`

```
    }
    memory_index_tracer_ = std::make_unique<BGMemIndexTracer>(config_ptr_->MemIndexMemoryQuota(), new_txn_mgr_.get());
    memory_index_tracer_-...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `MemIndexRecover`

```
    //    txn->SetReplay(true);
    //    Status status = NewCatalog::MemIndexRecover(txn);
    //    if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Memory`

```
    if (memory_index_tracer_ != nullptr) {
        UnrecoverableError("Memory index tracer was initialized before.");
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `MetaCache`

```

    meta_cache_ = std::make_unique<MetaCache>(DEFAULT_META_CACHE_SIZE);

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Must`

```

    // Must init catalog before txn manager.
    // Replay wal file wrap init catalog
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `make_shared`

```
    buffer_mgr_ = std::make_unique<BufferManager>(config_ptr_->BufferManagerSize(),
                                                  std::make_shared...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `make_unique`

```

        wal_mgr_ = std::make_unique<WalManager>(this,
                                                config_ptr_->WALDir(),
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `manager`

```
import :config;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `many`

```

    // wal_manager stop won't reset many member. We need to recreate the wal_manager object.
    wal_mgr_ = std::make_unique<WalManager>(this,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `max`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `max_checkpoint_ts`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `max_txn_id`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `mem`

```
import :infinity_context;
import :memindex_tracer;
import :persistence_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `mem_index_appender`

```
import :txn_state;
import :mem_index_appender;
import :catalog_cache;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `mem_index_appender_`

```

    if (mem_index_appender_ != nullptr) {
        UnrecoverableError("mem index appender was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `member`

```

    // wal_manager stop won't reset many member. We need to recreate the wal_manager object.
    wal_mgr_ = std::make_unique<WalManager>(this,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `memindex_tracer`

```
import :infinity_context;
import :memindex_tracer;
import :persistence_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `memory_index_tracer_`

```

        if (memory_index_tracer_ != nullptr) {
            memory_index_tracer_.reset();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Failed to checkpoint: {}", status.message()));
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `meta_cache`

```
import :catalog_cache;
import :meta_cache;
import :wal_entry;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `meta_cache_`

```

    meta_cache_ = std::make_unique<MetaCache>(DEFAULT_META_CACHE_SIZE);

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `mode`

```
Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `module`

```

module infinity_core:storage.impl;

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `move`

```
    std::unique_ptr<SystemCache> system_cache = new_catalog_->RestoreCatalogCache(this);
    new_txn_mgr_->SetSystemCache(std::move(system_cache));

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `mutex`

```
    {
        std::unique_lock<std::mutex> lock(mutex_);
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `mutex_`

```
    {
        std::unique_lock<std::mutex> lock(mutex_);
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## N

### `New`

```
    }
    new_catalog_ = std::make_unique<NewCatalog>(kv_store_.get());

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `NewCatalog`

```
    }
    new_catalog_ = std::make_unique<NewCatalog>(kv_store_.get());

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `NewTxn`

```
    }
    new_txn_mgr_ = std::make_unique<NewTxnManager>(this, kv_store_.get(), system_start_ts);
    new_txn_mgr_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `NewTxnManager`

```
    }
    new_txn_mgr_ = std::make_unique<NewTxnManager>(this, kv_store_.get(), system_start_ts);
    new_txn_mgr_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Not`

```
            case StorageType::kLocal: {
                // Not init remote store
                break;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `need`

```
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_entries);
    // Init database, ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `new`

```
import :wal_manager;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `new_catalog`

```
import :wal_manager;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `new_catalog_`

```
    }
    new_catalog_ = std::make_unique<NewCatalog>(kv_store_.get());

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `new_cleanup_trigger_`

```
    i64 cleanup_interval = config_ptr_->CleanupInterval() > 0 ? config_ptr_->CleanupInterval() : 0;
    periodic_trigger_thread_->new_cleanup_trigger_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :builtin_functions;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :builtin_functions;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `new_txn_mgr_`

```

    if (new_txn_mgr_) {
        UnrecoverableError("New transaction manager was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `noexcept`

```

ResultCacheManager *Storage::result_cache_manager() const noexcept {
    if (config_ptr_->ResultCache() != "on") {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `nullptr`

```
        // Construct wal manager
        if (wal_mgr_ != nullptr) {
            UnrecoverableError("WAL manager was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## O

### `ObjectStorageAccessKey`

```
                                                              config_ptr_->ObjectStorageHttps(),
                                                     ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ObjectStorageBucket`

```
                                                              config_ptr_->ObjectStorageSecretKey(),
                                                 ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ObjectStorageHttps`

```
                                                              config_ptr_->ObjectStorageUrl(),
                                                       ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ObjectStorageProcess`

```
                }
                object_storage_processor_ = std::make_unique<ObjectStorageProcess>();
                object_storage_processor_->Sta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ObjectStorageSecretKey`

```
                                                              config_ptr_->ObjectStorageAccessKey(),
                                                 ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ObjectStorageUrl`

```
                }
                LOG_INFO(fmt::format("Init remote store url: {}", config_ptr_->ObjectStorageUrl()));
                Status status =...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Only`

```
        if (status.code_ == ErrorCode::kDuplicateDatabaseName) {
            // Only valid for unit test
            status = new_txn_mgr_->RollBackTx...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `OptimizationProcessor`

```
    }
    optimize_processor_ = std::make_unique<OptimizationProcessor>();
    optimize_processor_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `OptimizeIndexInterval`

```

    i64 optimize_interval = config_ptr_->OptimizeIndexInterval() > 0 ? config_ptr_->OptimizeIndexInterval() : 0;
    periodic_trigger_thread_->optimi...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `OptimizeIndexPeriodicTrigger`

```
    i64 optimize_interval = config_ptr_->OptimizeIndexInterval() > 0 ? config_ptr_->OptimizeIndexInterval() : 0;
    periodic_trigger_thread_->optimiz...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `object`

```
import :compaction_process;
import :object_storage_process;
import :status;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `object_stats`

```
import :wal_entry;
import :object_stats;

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `object_storage_process`

```
import :compaction_process;
import :object_storage_process;
import :status;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `object_storage_processor_`

```

                if (object_storage_processor_ != nullptr) {
                    object_storage_processor_->Stop();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `optimize`

```

    if (optimize_processor_ != nullptr) {
        UnrecoverableError("optimize processor was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `optimize_index_trigger_`

```
    i64 optimize_interval = config_ptr_->OptimizeIndexInterval() > 0 ? config_ptr_->OptimizeIndexInterval() : 0;
    periodic_trigger_thread_->optimiz...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `optimize_interval`

```

    i64 optimize_interval = config_ptr_->OptimizeIndexInterval() > 0 ? config_ptr_->OptimizeIndexInterval() : 0;
    periodic_trigger_thread_->optimi...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `optimize_processor_`

```

    if (optimize_processor_ != nullptr) {
        UnrecoverableError("optimize processor was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## P

### `PeriodicTriggerThread`

```
    }
    periodic_trigger_thread_ = std::make_unique<PeriodicTriggerThread>();

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `PersistenceDir`

```
        // Construct persistence store
        std::string persistence_dir = config_ptr_->PersistenceDir();
        if (!persistence_dir.empty()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `PersistenceManager`

```
            persistence_manager_ =
                std::make_unique<PersistenceManager>(this, persistence_dir, config_ptr_->DataDir(), (size_t)persist...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `PersistenceObjectSizeLimit`

```
            }
            i64 persistence_object_size_limit = config_ptr_->PersistenceObjectSizeLimit();
            persistence_manager_ =
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Phase1`

```
    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
    return Status:...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `PrintPMKeyValue`

```
    new_txn_mgr_->SetNewSystemTS(system_start_ts);
    new_txn_mgr_->PrintPMKeyValue();

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `periodic`

```
import :bg_task;
import :periodic_trigger_thread;
import :periodic_trigger;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `periodic_trigger`

```
import :bg_task;
import :periodic_trigger_thread;
import :periodic_trigger;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `periodic_trigger_thread`

```
import :bg_task;
import :periodic_trigger_thread;
import :periodic_trigger;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `periodic_trigger_thread_`

```

    if (periodic_trigger_thread_ != nullptr) {
        UnrecoverableError("periodic trigger was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `persistence`

```
import :memindex_tracer;
import :persistence_manager;
import :virtual_store;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `persistence_dir`

```
        // Construct persistence store
        std::string persistence_dir = config_ptr_->PersistenceDir();
        if (!persistence_dir.empty()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `persistence_manager`

```
import :memindex_tracer;
import :persistence_manager;
import :virtual_store;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `persistence_manager_`

```
        if (!persistence_dir.empty()) {
            if (persistence_manager_ != nullptr) {
                persistence_manager_.reset();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `persistence_object_size_limit`

```
            }
            i64 persistence_object_size_limit = config_ptr_->PersistenceObjectSizeLimit();
            persistence_manager_ =
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `phase`

```
    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
    return Status:...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `processor`

```

                if (object_storage_processor_ != nullptr) {
                    object_storage_processor_->Stop();
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## R

### `READER`

```

    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Read`

```

Status Storage::AdminToReader() {
    LOG_INFO(fmt::format("Start to update storage from admin mode to reader"));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Readable`

```
    if (compact_processor_ != nullptr) {
        compact_processor_->Stop(); // Different from Readable
        compact_processor_.reset(); // Differe...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ReaderInitPhase`

```
    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
    return Status:...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ReaderToAdmin`

```

Status Storage::ReaderToAdmin() {
    LOG_INFO(fmt::format("Start to change storage from readable mode to admin"));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ReaderToWriter`

```

Status Storage::ReaderToWriter() {
    if (compact_processor_ != nullptr) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `RecoverMemIndex`

```

    this->RecoverMemIndex();

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Replay`

```
    // Must init catalog before txn manager.
    // Replay wal file wrap init catalog
    kv_store_ = std::make_unique<KVStore>();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ReplayWal`

```
    // Replay wal
    if (config_ptr_->ReplayWal() && !replay_entries.empty()) {
        auto [wal_max_txn_id, wal_system_start_ts] = wal_mgr_->Replay...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ReplayWalEntries`

```
    if (config_ptr_->ReplayWal() && !replay_entries.empty()) {
        auto [wal_max_txn_id, wal_system_start_ts] = wal_mgr_->ReplayWalEntries(replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `RestoreCatalogCache`

```

    std::unique_ptr<SystemCache> system_cache = new_catalog_->RestoreCatalogCache(this);
    new_txn_mgr_->SetSystemCache(std::move(system_cache));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ResultCache`

```
    if (result_cache_manager_ == nullptr) {
        result_cache_manager_ = std::make_unique<ResultCacheManager>(cache_result_num);
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ResultCacheManager`

```
    if (result_cache_manager_ == nullptr) {
        result_cache_manager_ = std::make_unique<ResultCacheManager>(cache_result_num);
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `RollBackTxn`

```
            // Only valid for unit test
            status = new_txn_mgr_->RollBackTxn(txn);
            if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `readable`

```
Status Storage::UnInitFromReader() {
    LOG_INFO(fmt::format("Start to change storage from readable mode to un-init"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `reader`

```
Status Storage::AdminToReader() {
    LOG_INFO(fmt::format("Start to update storage from admin mode to reader"));
    std::unique_lock<std::mutex> loc...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `reader_init_phase_`

```
    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
    return Status:...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `recover`

```
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError("Unexpected: attempt to init initialized status sto...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `recovery_txn`

```
    //    }
    std::unique_ptr<NewTxn> recovery_txn = new_txn_mgr_->BeginRecoveryTxn();
    Status status = NewCatalog::MemIndexRecover(recovery_txn....
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `recreate`

```

    // wal_manager stop won't reset many member. We need to recreate the wal_manager object.
    wal_mgr_ = std::make_unique<WalManager>(this,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `remote`

```
            case StorageType::kLocal: {
                // Not init remote store
                break;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `replay_entries`

```

    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    LOG_INFO("Read WAL files");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `replication`

```

    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `reset`

```
                    object_storage_processor_->Stop();
                    object_storage_processor_.reset();
                }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `result_cache_manager`

```
import :virtual_store;
import :result_cache_manager;
import :txn_state;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `result_cache_manager_`

```

    if (result_cache_manager_ != nullptr) {
        result_cache_manager_.reset();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `return`

```
                    VirtualStore::UnInitRemoteStore();
                    return status;
                }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `rollback`

```
            if (!status.ok()) {
                UnrecoverableError("Can't rollback txn for creating 'default_db'");
            }
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Set`

```

    // Set correct txn_id and timestamp
    new_txn_mgr_->SetCurrentTransactionID(max_txn_id);
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `SetCurrentTransactionID`

```
    // Set correct txn_id and timestamp
    new_txn_mgr_->SetCurrentTransactionID(max_txn_id);
    new_txn_mgr_->SetNewSystemTS(system_start_ts);
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `SetKvStore`

```
    if (persistence_manager_) {
        persistence_manager_->SetKvStore(kv_store_.get());
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `SetNewSystemTS`

```
    new_txn_mgr_->SetCurrentTransactionID(max_txn_id);
    new_txn_mgr_->SetNewSystemTS(system_start_ts);
    new_txn_mgr_->PrintPMKeyValue();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `SetReplay`

```
    //    NewTxn *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("recover mem index"), TransactionType::kInvalid);
    //    txn->SetRepla...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `SetStorageMode`

```

Status Storage::SetStorageMode(StorageMode target_mode) {
    StorageMode current_mode = GetStorageMode();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `SetSystemCache`

```
    std::unique_ptr<SystemCache> system_cache = new_catalog_->RestoreCatalogCache(this);
    new_txn_mgr_->SetSystemCache(std::move(system_cache));

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Start`

```
Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
    {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Status`

```

Status Storage::InitToAdmin() {
    LOG_INFO(fmt::format("Start to initialize storage from un-init mode to admin"));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Stop`

```
                if (object_storage_processor_ != nullptr) {
                    object_storage_processor_->Stop();
                    object_storage_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Storage`

```

Storage::Storage(Config *config_ptr) : config_ptr_(config_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `StorageMode`

```
        std::unique_lock<std::mutex> lock(mutex_);
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError(...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `StorageType`

```

        switch (config_ptr_->StorageType()) {
            case StorageType::kLocal: {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `SystemCache`

```

    std::unique_ptr<SystemCache> system_cache = new_catalog_->RestoreCatalogCache(this);
    new_txn_mgr_->SetSystemCache(std::move(system_cache));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `set`

```
                    object_storage_processor_->Stop();
                    object_storage_processor_.reset();
                }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `shared_ptr`

```

    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    LOG_INFO("Read WAL files");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `since`

```

    // start WalManager after TxnManager since it depends on TxnManager.
    wal_mgr_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `size_t`

```
            persistence_manager_ =
                std::make_unique<PersistenceManager>(this, persistence_dir, config_ptr_->DataDir(), (size_t)persist...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `start`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :background_process;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `stop`

```

    // wal_manager stop won't reset many member. We need to recreate the wal_manager object.
    wal_mgr_ = std::make_unique<WalManager>(this,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `storage`

```

module infinity_core:storage.impl;

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `store`

```
import :logger;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `string`

```
        // Construct persistence store
        std::string persistence_dir = config_ptr_->PersistenceDir();
        if (!persistence_dir.empty()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `switch`

```

        switch (config_ptr_->StorageType()) {
            case StorageType::kLocal: {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `system_cache`

```

    std::unique_ptr<SystemCache> system_cache = new_catalog_->RestoreCatalogCache(this);
    new_txn_mgr_->SetSystemCache(std::move(system_cache));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `system_start_ts`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## T

### `TODO`

```

    // TODO: new txn manager
    new_txn_mgr_ = std::make_unique<NewTxnManager>(this, kv_store_.get(), system_start_ts);
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `TempDir`

```
                                                  std::make_shared<std::string>(config_ptr_->DataDir()),
                                             ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `ToString`

```
            default: {
                UnrecoverableError(fmt::format("Unsupported storage type: {}.", ToString(config_ptr_->StorageType())));
       ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `TransactionType`

```

    auto *new_txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `TxnManager`

```
    }
    new_txn_mgr_ = std::make_unique<NewTxnManager>(this, kv_store_.get(), system_start_ts);
    new_txn_mgr_->Start();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `TxnTimeStamp`

```

Status Storage::AdminToReaderBottom(TxnTimeStamp system_start_ts) {

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `target_mode`

```

Status Storage::SetStorageMode(StorageMode target_mode) {
    StorageMode current_mode = GetStorageMode();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `test`

```
        if (status.code_ == ErrorCode::kDuplicateDatabaseName) {
            // Only valid for unit test
            status = new_txn_mgr_->RollBackTx...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `than`

```
        if (wal_max_txn_id < max_txn_id) {
            LOG_WARN(fmt::format("Wal max txn id: {} is less than checkpoint txn id: {}", wal_max_txn_id, m...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `timestamp`

```

    // Set correct txn_id and timestamp
    new_txn_mgr_->SetCurrentTransactionID(max_txn_id);
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `tracer`

```
import :infinity_context;
import :memindex_tracer;
import :persistence_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `transaction`

```
    if (new_txn_mgr_) {
        UnrecoverableError("New transaction manager was initialized before.");
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `trigger`

```
import :bg_task;
import :periodic_trigger_thread;
import :periodic_trigger;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `true`

```

    status = new_txn->Checkpoint(wal_mgr_->LastCheckpointTS(), true);
    if (!status.ok()) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `try`

```
import :meta_cache;
import :wal_entry;
import :object_stats;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :builtin_functions;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `txn_id`

```
    LOG_INFO("Read WAL files");
    auto [max_txn_id, system_start_ts, max_checkpoint_ts] = wal_mgr_->GetReplayEntries(StorageMode::kWritable, replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `txn_state`

```
import :result_cache_manager;
import :txn_state;
import :mem_index_appender;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `type`

```
            default: {
                UnrecoverableError(fmt::format("Unsupported storage type: {}.", ToString(config_ptr_->StorageType())));
       ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## U

### `UnInit`

```
        std::unique_lock<std::mutex> lock(mutex_);
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError(...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `UnInitFromAdmin`

```

Status Storage::UnInitFromAdmin() {
    LOG_INFO(fmt::format("Start to un-initialize storage from admin mode to un-init"));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `UnInitFromReader`

```
// Used for follower and learner
Status Storage::UnInitFromReader() {
    LOG_INFO(fmt::format("Start to change storage from readable mode to un-init"...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `UnInitFromWriter`

```
}
Status Storage::UnInitFromWriter() {
    LOG_INFO("Uninit from writer");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `UnInitRemoteStore`

```
                if (VirtualStore::IsInit()) {
                    VirtualStore::UnInitRemoteStore();
                }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Unexpected`

```
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError("Unexpected: attempt to init initialized status sto...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Uninit`

```
Status Storage::UnInitFromWriter() {
    LOG_INFO("Uninit from writer");
    if (periodic_trigger_thread_ != nullptr) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Unknown`

```
        } catch (std::exception &e) {
            status = Status::Unknown(e.what());
        }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
            UnrecoverableError("Unexpected: attempt to init initialized status sto...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Unsupported`

```
            default: {
                UnrecoverableError(fmt::format("Unsupported storage type: {}.", ToString(config_ptr_->StorageType())));
       ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Used`

```
    memory_index_tracer_ = std::make_unique<BGMemIndexTracer>(config_ptr_->MemIndexMemoryQuota(), new_txn_mgr_.get());
    memory_index_tracer_->InitM...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `unchanged`

```
    if (current_mode == target_mode) {
        LOG_WARN(fmt::format("Set unchanged mode"));
        return Status::OK();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `unique_lock`

```
    {
        std::unique_lock<std::mutex> lock(mutex_);
        if (current_storage_mode_ != StorageMode::kUnInitialized) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<SystemCache> system_cache = new_catalog_->RestoreCatalogCache(this);
    new_txn_mgr_->SetSystemCache(std::move(system_cache));
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `unit`

```
        if (status.code_ == ErrorCode::kDuplicateDatabaseName) {
            // Only valid for unit test
            status = new_txn_mgr_->RollBackTx...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `update`

```
Status Storage::AdminToReader() {
    LOG_INFO(fmt::format("Start to update storage from admin mode to reader"));
    std::unique_lock<std::mutex> loc...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `url`

```
                }
                LOG_INFO(fmt::format("Init remote store url: {}", config_ptr_->ObjectStorageUrl()));
                Status status =...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `VirtualStore`

```
            case StorageType::kMinio: {
                if (VirtualStore::IsInit()) {
                    VirtualStore::UnInitRemoteStore();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `valid`

```
void Storage::RecoverMemIndex() {
    //    NewTxn *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("recover mem index"), TransactionType::...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `vector`

```

    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    LOG_INFO("Read WAL files");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `virtual_store`

```
import :persistence_manager;
import :virtual_store;
import :result_cache_manager;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `void`

```

void Storage::AttachCatalog(TxnTimeStamp checkpoint_ts) {
    auto kv_instance = this->KVInstance();
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## W

### `WAL`

```
        if (wal_mgr_ != nullptr) {
            UnrecoverableError("WAL manager was initialized before.");
        }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `WALCompactThreshold`

```
                                                config_ptr_->DataDir(),
                                                config_ptr_->WALCompactThresho...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `WALDir`

```
        wal_mgr_ = std::make_unique<WalManager>(this,
                                                config_ptr_->WALDir(),
                         ...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Wal`

```

        wal_mgr_ = std::make_unique<WalManager>(this,
                                                config_ptr_->WALDir(),
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `WalEntry`

```

    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    LOG_INFO("Read WAL files");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `WalManager`

```

        wal_mgr_ = std::make_unique<WalManager>(this,
                                                config_ptr_->WALDir(),
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `Writable`

```
        std::unique_lock<std::mutex> lock(mutex_);
        current_storage_mode_ = StorageMode::kWritable;
    }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `WriterToAdmin`

```

Status Storage::WriterToAdmin() {
    if (periodic_trigger_thread_ != nullptr) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `WriterToReader`

```
}
Status Storage::WriterToReader() {
    if (periodic_trigger_thread_ != nullptr) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `waiting`

```

    LOG_INFO("No checkpoint found in READER mode, waiting for log replication");
    reader_init_phase_ = ReaderInitPhase::kPhase1;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `wal`

```
import :default_values;
import :wal_manager;
import :new_catalog;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `wal_entry`

```
import :meta_cache;
import :wal_entry;
import :object_stats;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `wal_manager`

```
import :default_values;
import :wal_manager;
import :new_catalog;
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `wal_max_txn_id`

```
    if (config_ptr_->ReplayWal() && !replay_entries.empty()) {
        auto [wal_max_txn_id, wal_system_start_ts] = wal_mgr_->ReplayWalEntries(replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `wal_mgr_`

```
        // Construct wal manager
        if (wal_mgr_ != nullptr) {
            UnrecoverableError("WAL manager was initialized before.");
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `wal_system_start_ts`

```
    if (config_ptr_->ReplayWal() && !replay_entries.empty()) {
        auto [wal_max_txn_id, wal_system_start_ts] = wal_mgr_->ReplayWalEntries(replay_...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `was`

```
        if (wal_mgr_ != nullptr) {
            UnrecoverableError("WAL manager was initialized before.");
        }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `what`

```
        } catch (std::exception &e) {
            status = Status::Unknown(e.what());
        }
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `won`

```

    // wal_manager stop won't reset many member. We need to recreate the wal_manager object.
    wal_mgr_ = std::make_unique<WalManager>(this,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `wrap`

```
    // Must init catalog before txn manager.
    // Replay wal file wrap init catalog
    kv_store_ = std::make_unique<KVStore>();
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `writable`

```
    current_storage_mode_ = StorageMode::kUnInitialized;
    LOG_INFO("Storage, un-initialized from writable mode to un-initialized");
    return Stat...
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `writer`

```
Status Storage::UnInitFromWriter() {
    LOG_INFO("Uninit from writer");
    if (periodic_trigger_thread_ != nullptr) {
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](storage_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
