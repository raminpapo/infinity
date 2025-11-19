# Keywords Index: storage.cppm

**Source:** `src/storage/storage.cppm`
**Total Keywords:** 169

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_cppm_docs.md)

### `AdminToReader`

```
    Status SetStorageMode(StorageMode mode);
    Status AdminToReaderBottom(TxnTimeStamp system_start_ts);

```

[↑ Back to docs](storage_cppm_docs.md)

### `AdminToReaderBottom`

```
    Status SetStorageMode(StorageMode mode);
    Status AdminToReaderBottom(TxnTimeStamp system_start_ts);

```

[↑ Back to docs](storage_cppm_docs.md)

### `AdminToWriter`

```
    Status AdminToReader();
    Status AdminToWriter();

```

[↑ Back to docs](storage_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_cppm_docs.md)

### `AttachCatalog`

```

    void AttachCatalog(TxnTimeStamp checkpoint_ts);
    void RecoverMemIndex();
```

[↑ Back to docs](storage_cppm_docs.md)

### `admin`

```

    // Used for admin
    Status InitToAdmin();
```

[↑ Back to docs](storage_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](storage_cppm_docs.md)

### `BGMemIndexTracer`

```
class BGTaskProcessor;
class BGMemIndexTracer;
class ObjectStorageProcess;
```

[↑ Back to docs](storage_cppm_docs.md)

### `BGTaskProcessor`

```
class MemIndexAppender;
class BGTaskProcessor;
class BGMemIndexTracer;
```

[↑ Back to docs](storage_cppm_docs.md)

### `BufferManager`

```

    [[nodiscard]] inline BufferManager *buffer_manager() noexcept { return buffer_mgr_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `bg_processor`

```

    [[nodiscard]] inline BGTaskProcessor *bg_processor() const noexcept { return bg_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `bg_processor_`

```

    [[nodiscard]] inline BGTaskProcessor *bg_processor() const noexcept { return bg_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `buffer_manager`

```
import :status;
import :buffer_manager;
import :config;
```

[↑ Back to docs](storage_cppm_docs.md)

### `buffer_mgr_`

```

    [[nodiscard]] inline BufferManager *buffer_manager() noexcept { return buffer_mgr_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_cppm_docs.md)

### `CompactionProcessor`

```
class PeriodicTriggerThread;
class CompactionProcessor;
class OptimizationProcessor;
```

[↑ Back to docs](storage_cppm_docs.md)

### `Config`

```
class ObjectStorageProcess;
// export class Config;
class PersistenceManager;
```

[↑ Back to docs](storage_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `CreateDefaultDB`

```

    void CreateDefaultDB();

```

[↑ Back to docs](storage_cppm_docs.md)

### `checkpoint_ts`

```

    void AttachCatalog(TxnTimeStamp checkpoint_ts);
    void RecoverMemIndex();
```

[↑ Back to docs](storage_cppm_docs.md)

### `class`

```

class ResultCacheManager;
export struct NewCatalog;
```

[↑ Back to docs](storage_cppm_docs.md)

### `compact_processor_`

```

    [[nodiscard]] inline CompactionProcessor *compaction_processor() const noexcept { return compact_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `compaction_processor`

```

    [[nodiscard]] inline CompactionProcessor *compaction_processor() const noexcept { return compact_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)

### `config`

```
import :buffer_manager;
import :config;

```

[↑ Back to docs](storage_cppm_docs.md)

### `config_ptr`

```
public:
    explicit Storage(Config *config_ptr);

```

[↑ Back to docs](storage_cppm_docs.md)

### `config_ptr_`

```

    Config *config() const { return config_ptr_; }
    ReaderInitPhase reader_init_phase() const { return reader_init_phase_; }
```

[↑ Back to docs](storage_cppm_docs.md)

### `const`

```

    [[nodiscard]] inline NewTxnManager *new_txn_manager() const noexcept { return new_txn_mgr_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `current_storage_mode_`

```
    mutable std::mutex mutex_;
    StorageMode current_storage_mode_{StorageMode::kUnInitialized};
    ReaderInitPhase reader_init_phase_{ReaderInitPh...
```

[↑ Back to docs](storage_cppm_docs.md)


## D

### `DumpIndexProcessor`

```
class OptimizationProcessor;
class DumpIndexProcessor;
class MemIndexAppender;
```

[↑ Back to docs](storage_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](storage_cppm_docs.md)

### `dump_index_processor`

```

    [[nodiscard]] inline DumpIndexProcessor *dump_index_processor() const noexcept { return dump_index_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `dump_index_processor_`

```

    [[nodiscard]] inline DumpIndexProcessor *dump_index_processor() const noexcept { return dump_index_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_cppm_docs.md)

### `enum`

```

export enum class ReaderInitPhase {
    kInvalid,
```

[↑ Back to docs](storage_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)

### `explicit`

```
public:
    explicit Storage(Config *config_ptr);

```

[↑ Back to docs](storage_cppm_docs.md)

### `export`

```

export module infinity_core:storage;

```

[↑ Back to docs](storage_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)

### `follower`

```

    // Used for follower and learner
    Status ReaderToAdmin();
```

[↑ Back to docs](storage_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_cppm_docs.md)


## G

### `GetResultCacheManagerPtr`

```

    [[nodiscard]] ResultCacheManager *GetResultCacheManagerPtr() const noexcept;

```

[↑ Back to docs](storage_cppm_docs.md)

### `GetStorageMode`

```

    StorageMode GetStorageMode() const;
    Status SetStorageMode(StorageMode mode);
```

[↑ Back to docs](storage_cppm_docs.md)

### `get`

```

    [[nodiscard]] inline NewCatalog *new_catalog() noexcept { return new_catalog_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `InitToAdmin`

```
    // Used for admin
    Status InitToAdmin();
    Status UnInitFromAdmin();
```

[↑ Back to docs](storage_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_cppm_docs.md)

### `import`

```

import :wal_manager;
import :log_file;
```

[↑ Back to docs](storage_cppm_docs.md)

### `infinity`

```

export module infinity_core:storage;

```

[↑ Back to docs](storage_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:storage;

```

[↑ Back to docs](storage_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline NewCatalog *new_catalog() noexcept { return new_catalog_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_cppm_docs.md)

### `KVInstance`

```
class KVStore;
class KVInstance;
class PeriodicTriggerThread;
```

[↑ Back to docs](storage_cppm_docs.md)

### `KVStore`

```
class NewTxnManager;
class KVStore;
class KVInstance;
```

[↑ Back to docs](storage_cppm_docs.md)

### `kv_store`

```

    [[nodiscard]] KVStore *kv_store() const { return kv_store_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `kv_store_`

```

    [[nodiscard]] KVStore *kv_store() const { return kv_store_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_cppm_docs.md)

### `leader`

```

    // Used for leader and standalone
    Status WriterToAdmin();
```

[↑ Back to docs](storage_cppm_docs.md)

### `learner`

```

    // Used for follower and learner
    Status ReaderToAdmin();
```

[↑ Back to docs](storage_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](storage_cppm_docs.md)

### `log_file`

```
import :wal_manager;
import :log_file;
import :status;
```

[↑ Back to docs](storage_cppm_docs.md)


## M

### `MemIndexAppender`

```
class DumpIndexProcessor;
class MemIndexAppender;
class BGTaskProcessor;
```

[↑ Back to docs](storage_cppm_docs.md)

### `MetaCache`

```
class PersistenceManager;
class MetaCache;

```

[↑ Back to docs](storage_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)

### `mem_index_appender`

```

    [[nodiscard]] inline MemIndexAppender *mem_index_appender() const noexcept { return mem_index_appender_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `mem_index_appender_`

```

    [[nodiscard]] inline MemIndexAppender *mem_index_appender() const noexcept { return mem_index_appender_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `memindex_tracer`

```

    [[nodiscard]] inline BGMemIndexTracer *memindex_tracer() noexcept { return memory_index_tracer_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `memory_index_tracer_`

```

    [[nodiscard]] inline BGMemIndexTracer *memindex_tracer() noexcept { return memory_index_tracer_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `meta_cache`

```

    [[nodiscard]] MetaCache *meta_cache() const { return meta_cache_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `meta_cache_`

```

    [[nodiscard]] MetaCache *meta_cache() const { return meta_cache_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `mode`

```
    StorageMode GetStorageMode() const;
    Status SetStorageMode(StorageMode mode);
    Status AdminToReaderBottom(TxnTimeStamp system_start_ts);
```

[↑ Back to docs](storage_cppm_docs.md)

### `module`

```

export module infinity_core:storage;

```

[↑ Back to docs](storage_cppm_docs.md)

### `mutable`

```

    mutable std::mutex mutex_;
    StorageMode current_storage_mode_{StorageMode::kUnInitialized};
```

[↑ Back to docs](storage_cppm_docs.md)

### `mutex`

```

    mutable std::mutex mutex_;
    StorageMode current_storage_mode_{StorageMode::kUnInitialized};
```

[↑ Back to docs](storage_cppm_docs.md)

### `mutex_`

```

    mutable std::mutex mutex_;
    StorageMode current_storage_mode_{StorageMode::kUnInitialized};
```

[↑ Back to docs](storage_cppm_docs.md)


## N

### `NewCatalog`

```
class ResultCacheManager;
export struct NewCatalog;
class NewTxnManager;
```

[↑ Back to docs](storage_cppm_docs.md)

### `NewTxnManager`

```
export struct NewCatalog;
class NewTxnManager;
class KVStore;
```

[↑ Back to docs](storage_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](storage_cppm_docs.md)

### `new_catalog`

```

    [[nodiscard]] inline NewCatalog *new_catalog() noexcept { return new_catalog_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `new_catalog_`

```

    [[nodiscard]] inline NewCatalog *new_catalog() noexcept { return new_catalog_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `new_txn_manager`

```

    [[nodiscard]] inline NewTxnManager *new_txn_manager() const noexcept { return new_txn_mgr_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `new_txn_mgr_`

```

    [[nodiscard]] inline NewTxnManager *new_txn_manager() const noexcept { return new_txn_mgr_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline NewCatalog *new_catalog() noexcept { return new_catalog_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `noexcept`

```

    [[nodiscard]] inline NewCatalog *new_catalog() noexcept { return new_catalog_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)


## O

### `ObjectStorageProcess`

```
class BGMemIndexTracer;
class ObjectStorageProcess;
// export class Config;
```

[↑ Back to docs](storage_cppm_docs.md)

### `OptimizationProcessor`

```
class CompactionProcessor;
class OptimizationProcessor;
class DumpIndexProcessor;
```

[↑ Back to docs](storage_cppm_docs.md)

### `object_storage_processor`

```

    [[nodiscard]] inline ObjectStorageProcess *object_storage_processor() const noexcept { return object_storage_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `object_storage_processor_`

```

    [[nodiscard]] inline ObjectStorageProcess *object_storage_processor() const noexcept { return object_storage_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `optimization_processor`

```

    [[nodiscard]] inline OptimizationProcessor *optimization_processor() const noexcept { return optimize_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `optimize_processor_`

```

    [[nodiscard]] inline OptimizationProcessor *optimization_processor() const noexcept { return optimize_processor_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_cppm_docs.md)


## P

### `PeriodicTriggerThread`

```
class KVInstance;
class PeriodicTriggerThread;
class CompactionProcessor;
```

[↑ Back to docs](storage_cppm_docs.md)

### `PersistenceManager`

```
// export class Config;
class PersistenceManager;
class MetaCache;
```

[↑ Back to docs](storage_cppm_docs.md)

### `periodic_trigger_thread`

```

    [[nodiscard]] inline PeriodicTriggerThread *periodic_trigger_thread() const noexcept { return periodic_trigger_thread_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `periodic_trigger_thread_`

```

    [[nodiscard]] inline PeriodicTriggerThread *periodic_trigger_thread() const noexcept { return periodic_trigger_thread_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_cppm_docs.md)

### `persistence_manager`

```

    [[nodiscard]] inline PersistenceManager *persistence_manager() noexcept { return persistence_manager_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `persistence_manager_`

```

    [[nodiscard]] inline PersistenceManager *persistence_manager() noexcept { return persistence_manager_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `private`

```

private:
    Config *config_ptr_{};
```

[↑ Back to docs](storage_cppm_docs.md)

### `public`

```
export class Storage {
public:
    explicit Storage(Config *config_ptr);
```

[↑ Back to docs](storage_cppm_docs.md)


## R

### `ReaderInitPhase`

```

export enum class ReaderInitPhase {
    kInvalid,
```

[↑ Back to docs](storage_cppm_docs.md)

### `ReaderToAdmin`

```
    // Used for follower and learner
    Status ReaderToAdmin();
    Status ReaderToWriter();
```

[↑ Back to docs](storage_cppm_docs.md)

### `ReaderToWriter`

```
    Status ReaderToAdmin();
    Status ReaderToWriter();
    Status UnInitFromReader();
```

[↑ Back to docs](storage_cppm_docs.md)

### `RecoverMemIndex`

```
    void AttachCatalog(TxnTimeStamp checkpoint_ts);
    void RecoverMemIndex();

```

[↑ Back to docs](storage_cppm_docs.md)

### `ResultCacheManager`

```

class ResultCacheManager;
export struct NewCatalog;
```

[↑ Back to docs](storage_cppm_docs.md)

### `reader_init_phase`

```
    Config *config() const { return config_ptr_; }
    ReaderInitPhase reader_init_phase() const { return reader_init_phase_; }

```

[↑ Back to docs](storage_cppm_docs.md)

### `reader_init_phase_`

```
    Config *config() const { return config_ptr_; }
    ReaderInitPhase reader_init_phase() const { return reader_init_phase_; }

```

[↑ Back to docs](storage_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `result_cache_manager`

```

    [[nodiscard]] ResultCacheManager *result_cache_manager() const noexcept;

```

[↑ Back to docs](storage_cppm_docs.md)

### `result_cache_manager_`

```
    std::unique_ptr<PersistenceManager> persistence_manager_{};
    std::unique_ptr<ResultCacheManager> result_cache_manager_{};
    std::unique_ptr<B...
```

[↑ Back to docs](storage_cppm_docs.md)

### `return`

```

    [[nodiscard]] inline NewCatalog *new_catalog() noexcept { return new_catalog_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](storage_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_cppm_docs.md)

### `SetStorageMode`

```
    StorageMode GetStorageMode() const;
    Status SetStorageMode(StorageMode mode);
    Status AdminToReaderBottom(TxnTimeStamp system_start_ts);
```

[↑ Back to docs](storage_cppm_docs.md)

### `Status`

```
    StorageMode GetStorageMode() const;
    Status SetStorageMode(StorageMode mode);
    Status AdminToReaderBottom(TxnTimeStamp system_start_ts);
```

[↑ Back to docs](storage_cppm_docs.md)

### `Storage`

```
class BGMemIndexTracer;
class ObjectStorageProcess;
// export class Config;
```

[↑ Back to docs](storage_cppm_docs.md)

### `StorageMode`

```

    StorageMode GetStorageMode() const;
    Status SetStorageMode(StorageMode mode);
```

[↑ Back to docs](storage_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](storage_cppm_docs.md)

### `standalone`

```

    // Used for leader and standalone
    Status WriterToAdmin();
```

[↑ Back to docs](storage_cppm_docs.md)

### `status`

```
import :log_file;
import :status;
import :buffer_manager;
```

[↑ Back to docs](storage_cppm_docs.md)

### `std`

```

    std::unique_ptr<KVInstance> KVInstance();

```

[↑ Back to docs](storage_cppm_docs.md)

### `storage`

```

export module infinity_core:storage;

```

[↑ Back to docs](storage_cppm_docs.md)

### `struct`

```
class ResultCacheManager;
export struct NewCatalog;
class NewTxnManager;
```

[↑ Back to docs](storage_cppm_docs.md)

### `system_start_ts`

```
    Status SetStorageMode(StorageMode mode);
    Status AdminToReaderBottom(TxnTimeStamp system_start_ts);

```

[↑ Back to docs](storage_cppm_docs.md)


## T

### `TxnTimeStamp`

```
    Status SetStorageMode(StorageMode mode);
    Status AdminToReaderBottom(TxnTimeStamp system_start_ts);

```

[↑ Back to docs](storage_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)


## U

### `UnInitFromAdmin`

```
    Status InitToAdmin();
    Status UnInitFromAdmin();
    Status AdminToReader();
```

[↑ Back to docs](storage_cppm_docs.md)

### `UnInitFromReader`

```
    Status ReaderToWriter();
    Status UnInitFromReader();

```

[↑ Back to docs](storage_cppm_docs.md)

### `UnInitFromWriter`

```
    Status WriterToReader();
    Status UnInitFromWriter();

```

[↑ Back to docs](storage_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_cppm_docs.md)

### `Used`

```

    // Used for admin
    Status InitToAdmin();
```

[↑ Back to docs](storage_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<KVInstance> KVInstance();

```

[↑ Back to docs](storage_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](storage_cppm_docs.md)

### `void`

```

    void AttachCatalog(TxnTimeStamp checkpoint_ts);
    void RecoverMemIndex();
```

[↑ Back to docs](storage_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](storage_cppm_docs.md)

### `WalManager`

```

    [[nodiscard]] inline WalManager *wal_manager() const noexcept { return wal_mgr_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `WriterToAdmin`

```
    // Used for leader and standalone
    Status WriterToAdmin();
    Status WriterToReader();
```

[↑ Back to docs](storage_cppm_docs.md)

### `WriterToReader`

```
    Status WriterToAdmin();
    Status WriterToReader();
    Status UnInitFromWriter();
```

[↑ Back to docs](storage_cppm_docs.md)

### `wal_manager`

```

import :wal_manager;
import :log_file;
```

[↑ Back to docs](storage_cppm_docs.md)

### `wal_mgr_`

```

    [[nodiscard]] inline WalManager *wal_manager() const noexcept { return wal_mgr_.get(); }

```

[↑ Back to docs](storage_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](storage_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](storage_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](storage_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](storage_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
