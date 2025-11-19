# Keywords Index: buffer_manager.cppm

**Source:** `src/storage/buffer/buffer_manager.cppm`
**Total Keywords:** 193

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `AddCacheMissCount`

```
    inline void AddRequestCount() { ++total_request_count_; }
    inline void AddCacheMissCount() { ++cache_miss_count_; }
    inline u64 TotalRequest...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `AddRequestCount`

```

    inline void AddRequestCount() { ++total_request_count_; }
    inline void AddCacheMissCount() { ++cache_miss_count_; }
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `AddTemp`

```

    void AddTemp(BufferObj *buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `AddToCleanList`

```

    void AddToCleanList(BufferObj *buffer_obj, bool do_free);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `AllocateBufferObject`

```
    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fil...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `after`

```

    // BufferHandle calls it, after unload.
    void PushGCQueue(BufferObj *buffer_obj);
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `allocate`

```

    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `atomic`

```
    PersistenceManager *persistence_manager_;
    std::atomic<u64> current_memory_size_{};

```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `BufferHandle`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `BufferManager`

```

export class BufferManager {
public:
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `BufferObj`

```

// class BufferObj;
struct BufferObjectInfo;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `BufferObjectInfo`

```
// class BufferObj;
struct BufferObjectInfo;
class KVInstance;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `BufferedObjectCount`

```

    size_t BufferedObjectCount();

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `before`

```

    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `block`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `bool`

```

    bool RemoveFromGCQueue(BufferObj *buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `buffer_id_`

```
    std::unordered_map<std::string, std::unique_ptr<BufferObj>> buffer_map_{};
    std::atomic<u32> buffer_id_{};

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `buffer_manager`

```

export module infinity_core:buffer_manager;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `buffer_map_`

```
    std::mutex w_locker_{};
    std::unordered_map<std::string, std::unique_ptr<BufferObj>> buffer_map_{};
    std::atomic<u32> buffer_id_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `buffer_obj`

```
import :default_values;
import :buffer_obj;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `CacheMissCount`

```
    inline void AddRequestCount() { ++total_request_count_; }
    inline void AddCacheMissCount() { ++cache_miss_count_; }
    inline u64 TotalRequest...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `ChangeBufferObjectState`

```

    void ChangeBufferObjectState(const std::string &file_path);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Create`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `cache_miss_count_`

```
    inline void AddRequestCount() { ++total_request_count_; }
    inline void AddCacheMissCount() { ++cache_miss_count_; }
    inline u64 TotalRequest...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `calls`

```

    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `class`

```

// class BufferObj;
struct BufferObjectInfo;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `clean_list_`

```
    std::mutex clean_locker_{};
    std::vector<BufferObj *> clean_list_{};

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `clean_locker_`

```

    std::mutex clean_locker_{};
    std::vector<BufferObj *> clean_list_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `clean_temp_set_`

```
    std::unordered_set<BufferObj *> temp_set_;
    std::unordered_set<BufferObj *> clean_temp_set_;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `const`

```
public:
    void RemoveClean(const std::vector<BufferObj *> &buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `current_memory_size_`

```

    u64 memory_usage() { return current_memory_size_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## D

### `DEFAULT_BUFFER_MANAGER_LRU_COUNT`

```
                           PersistenceManager *persistence_manager,
                           size_t lru_count = DEFAULT_BUFFER_MANAGER_LRU_COUNT);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `data`

```
    explicit BufferManager(u64 memory_limit,
                           std::shared_ptr<std::string> data_dir,
                           std::shared_...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `data_dir`

```
    explicit BufferManager(u64 memory_limit,
                           std::shared_ptr<std::string> data_dir,
                           std::shared_...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `data_dir_`

```

    std::shared_ptr<std::string> GetFullDataDir() const { return data_dir_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `default_values`

```
import :file_worker;
import :default_values;
import :buffer_obj;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `disk`

```

    // Get an existing BufferHandle from memory or disk.
    BufferObj *GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart = false...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `do_free`

```

    void AddToCleanList(BufferObj *buffer_obj, bool do_free);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `existing`

```

    // Get an existing BufferHandle from memory or disk.
    BufferObj *GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart = false...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `explicit`

```
public:
    explicit BufferManager(u64 memory_limit,
                           std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `export`

```

export module infinity_core:buffer_manager;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## F

### `FileWorker`

```
    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fil...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `FreeUnloadBuffer`

```

    void FreeUnloadBuffer(BufferObj *buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `false`

```
    // Get an existing BufferHandle from memory or disk.
    BufferObj *GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart = false)...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `file_path`

```

    BufferObj *GetBufferObject(const std::string &file_path);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `file_worker`

```

import :file_worker;
import :default_values;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `freed`

```
    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
    bool R...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `friend`

```
private:
    friend class BufferObj;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `from`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## G

### `GCListIter`

```
    std::mutex locker_{};
    using GCListIter = std::list<BufferObj *>::iterator;
    std::unordered_map<BufferObj *, GCListIter> gc_map_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Get`

```

    // Get an existing BufferHandle from memory or disk.
    BufferObj *GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart = false...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `GetBufferObject`

```
    // Get an existing BufferHandle from memory or disk.
    BufferObj *GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart = false)...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `GetBufferObjectsInfo`

```

    std::vector<BufferObjectInfo> GetBufferObjectsInfo();

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `GetFullDataDir`

```

    std::shared_ptr<std::string> GetFullDataDir() const { return data_dir_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `GetTempDir`

```

    std::shared_ptr<std::string> GetTempDir() const { return temp_dir_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `gc_list_`

```
    std::unordered_map<BufferObj *, GCListIter> gc_map_{};
    std::list<BufferObj *> gc_list_{};
};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `gc_locker_`

```

    std::mutex gc_locker_{};
    std::vector<LRUCache> lru_caches_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `gc_map_`

```
    using GCListIter = std::list<BufferObj *>::iterator;
    std::unordered_map<BufferObj *, GCListIter> gc_map_{};
    std::list<BufferObj *> gc_list...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `import`

```

import :file_worker;
import :default_values;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `infinity`

```

export module infinity_core:buffer_manager;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:buffer_manager;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `inline`

```

    inline PersistenceManager *persistence_manager() const { return persistence_manager_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `is_ephemeral`

```

    std::unique_ptr<BufferObj> MakeBufferObj(std::unique_ptr<FileWorker> file_worker, bool is_ephemeral);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `iterator`

```
    std::mutex locker_{};
    using GCListIter = std::list<BufferObj *>::iterator;
    std::unordered_map<BufferObj *, GCListIter> gc_map_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `KVInstance`

```
struct BufferObjectInfo;
class KVInstance;
class PersistenceManager;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `kv_instance`

```

    Status RemoveClean(KVInstance *kv_instance);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `LRUCache`

```

class LRUCache {
public:
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `LRUIdx`

```

    size_t LRUIdx(BufferObj *buffer_obj) const;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `list`

```
    std::mutex locker_{};
    using GCListIter = std::list<BufferObj *>::iterator;
    std::unordered_map<BufferObj *, GCListIter> gc_map_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `lock`

```
private:
    std::mutex locker_{};
    using GCListIter = std::list<BufferObj *>::iterator;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `locker_`

```
private:
    std::mutex locker_{};
    using GCListIter = std::list<BufferObj *>::iterator;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `lru_caches_`

```
    std::mutex gc_locker_{};
    std::vector<LRUCache> lru_caches_{};
    size_t round_robin_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `lru_count`

```
                           PersistenceManager *persistence_manager,
                           size_t lru_count = DEFAULT_BUFFER_MANAGER_LRU_COUNT);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## M

### `MakeBufferObj`

```

    std::unique_ptr<BufferObj> MakeBufferObj(std::unique_ptr<FileWorker> file_worker, bool is_ephemeral);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `MoveTemp`

```

    void MoveTemp(BufferObj *buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `memory`

```
public:
    explicit BufferManager(u64 memory_limit,
                           std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `memory_limit`

```
public:
    explicit BufferManager(u64 memory_limit,
                           std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `memory_limit_`

```
        // memory_limit is const var, no need to lock
        return memory_limit_;
    }
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `memory_usage`

```

    u64 memory_usage() { return current_memory_size_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `module`

```

export module infinity_core:buffer_manager;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `mutex`

```
private:
    std::mutex locker_{};
    using GCListIter = std::list<BufferObj *>::iterator;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `necessary`

```

    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `need`

```

    size_t RequestSpace(size_t need_space);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `need_size`

```
    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
    bool R...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `need_space`

```

    size_t RequestSpace(size_t need_space);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `new`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## O

### `ObjAddr`

```
class PersistenceManager;
struct ObjAddr;
class Status;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `object_paths`

```

    void RemoveBufferObjects(const std::vector<std::string> &object_paths);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## P

### `PersistenceManager`

```
class KVInstance;
class PersistenceManager;
struct ObjAddr;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `PushGCQueue`

```

    void PushGCQueue(BufferObj *buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `persistence_manager`

```
                           std::shared_ptr<std::string> temp_dir,
                           PersistenceManager *persistence_manager,
                ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `persistence_manager_`

```

    inline PersistenceManager *persistence_manager() const { return persistence_manager_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `private`

```

private:
    std::mutex locker_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `process`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `public`

```
class LRUCache {
public:
    void RemoveClean(const std::vector<BufferObj *> &buffer_obj);
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## R

### `RemoveBufferObjects`

```

    void RemoveBufferObjects(const std::vector<std::string> &object_paths);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `RemoveClean`

```
public:
    void RemoveClean(const std::vector<BufferObj *> &buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `RemoveFromGCQueue`

```

    bool RemoveFromGCQueue(BufferObj *buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `RemoveTemp`

```

    void RemoveTemp(BufferObj *buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `RequestSpace`

```

    size_t RequestSpace(size_t need_space);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Return`

```
    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
    bool R...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `read`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `replay`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `restart`

```
    // Get an existing BufferHandle from memory or disk.
    BufferObj *GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart = false)...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `return`

```

    std::shared_ptr<std::string> GetFullDataDir() const { return data_dir_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `round_robin_`

```
    std::vector<LRUCache> lru_caches_{};
    size_t round_robin_{};

```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Start`

```
public:
    void Start();
    void Stop();
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Status`

```
struct ObjAddr;
class Status;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `Stop`

```
    void Start();
    void Stop();

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `shared_ptr`

```
    explicit BufferManager(u64 memory_limit,
                           std::shared_ptr<std::string> data_dir,
                           std::shared_...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `size_t`

```

    size_t WaitingGCObjectCount();

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `start`

```
    // Get an existing BufferHandle from memory or disk.
    BufferObj *GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart = false)...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `string`

```
    explicit BufferManager(u64 memory_limit,
                           std::shared_ptr<std::string> data_dir,
                           std::shared_...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `struct`

```
// class BufferObj;
struct BufferObjectInfo;
class KVInstance;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `successfully`

```
    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
    bool R...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## T

### `TotalRequestCount`

```
    inline void AddCacheMissCount() { ++cache_miss_count_; }
    inline u64 TotalRequestCount() { return total_request_count_; }
    inline u64 CacheM...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `temp_dir`

```
                           std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
                  ...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `temp_dir_`

```

    std::shared_ptr<std::string> GetTempDir() const { return temp_dir_; }

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `temp_locker_`

```

    std::mutex temp_locker_{};
    std::unordered_set<BufferObj *> temp_set_;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `temp_set_`

```
    std::mutex temp_locker_{};
    std::unordered_set<BufferObj *> temp_set_;
    std::unordered_set<BufferObj *> clean_temp_set_;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `total_request_count_`

```

    inline void AddRequestCount() { ++total_request_count_; }
    inline void AddCacheMissCount() { ++cache_miss_count_; }
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `u32`

```
    std::unordered_map<std::string, std::unique_ptr<BufferObj>> buffer_map_{};
    std::atomic<u32> buffer_id_{};

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `u64`

```
public:
    explicit BufferManager(u64 memory_limit,
                           std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `unique_ptr`

```
    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fil...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `unload`

```

    // BufferHandle calls it, after unload.
    void PushGCQueue(BufferObj *buffer_obj);
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `unordered_map`

```
    using GCListIter = std::list<BufferObj *>::iterator;
    std::unordered_map<BufferObj *, GCListIter> gc_map_{};
    std::list<BufferObj *> gc_list...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `unordered_set`

```
    std::mutex temp_locker_{};
    std::unordered_set<BufferObj *> temp_set_;
    std::unordered_set<BufferObj *> clean_temp_set_;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `using`

```
    std::mutex locker_{};
    using GCListIter = std::list<BufferObj *>::iterator;
    std::unordered_map<BufferObj *, GCListIter> gc_map_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `var`

```
    u64 memory_limit() const {
        // memory_limit is const var, no need to lock
        return memory_limit_;
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `vector`

```
public:
    void RemoveClean(const std::vector<BufferObj *> &buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `void`

```
public:
    void RemoveClean(const std::vector<BufferObj *> &buffer_obj);

```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `WaitingGCObjectCount`

```

    size_t WaitingGCObjectCount();

```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `w_locker_`

```

    std::mutex w_locker_{};
    std::unordered_map<std::string, std::unique_ptr<BufferObj>> buffer_map_{};
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `wal`

```

    // Create a new BufferHandle, or in replay process. (read data block from wal)
    BufferObj *AllocateBufferObject(std::unique_ptr<FileWorker> fi...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `whether`

```
    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
    bool R...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `will`

```

    // BufferHandle calls it, before allocate memory. It will start GC if necessary.
    // Return whether need_size is freed successfully.
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
