# Keywords Index: buffer_manager_impl.cpp

**Source:** `src/storage/buffer/buffer_manager_impl.cpp`
**Total Keywords:** 276

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `AddTemp`

```

void BufferManager::AddTemp(BufferObj *buffer_obj) {
    std::unique_lock lock(temp_locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `AddToCleanList`

```

void BufferManager::AddToCleanList(BufferObj *buffer_obj, bool do_free) {
    {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Allocate`

```

BufferObj *BufferManager::AllocateBufferObject(std::unique_ptr<FileWorker> file_worker) {
    std::string file_path = file_worker->GetFilePath();
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `AllocateBufferObject`

```

BufferObj *BufferManager::AllocateBufferObject(std::unique_ptr<FileWorker> file_worker) {
    std::string file_path = file_worker->GetFilePath();
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `add`

```
    if (free_space >= need_size) {
        [[maybe_unused]] auto cur_mem_size = current_memory_size_.fetch_add(need_size);
        return true;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `already`

```
        if (auto iter = buffer_map_.find(file_path); iter != buffer_map_.end()) {
            UnrecoverableError(fmt::format("BufferManager::Allocate:...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `attempt`

```
        if (!RemoveFromGCQueue(buffer_obj)) {
            UnrecoverableError(fmt::format("attempt to buffer: {} status is UNLOADED, but not in GC queu...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `auto`

```
    std::unique_lock lock(locker_);
    for (auto *buffer_obj : buffer_obj) {
        if (auto iter = gc_map_.find(buffer_obj); iter != gc_map_.end())...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Buffer`

```

void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `BufferManager`

```

BufferManager::BufferManager(u64 memory_limit,
                             std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `BufferObj`

```

void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `BufferObjectInfo`

```

std::vector<BufferObjectInfo> BufferManager::GetBufferObjectsInfo() {
    std::vector<BufferObjectInfo> result;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `BufferStatus`

```
        buffer_obj->SetType(BufferType::kPersistent);
        buffer_obj->SetStatus(BufferStatus::kFreed);
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `BufferType`

```
        BufferObj *buffer_obj = iter->second.get();
        buffer_obj->SetType(BufferType::kPersistent);
        buffer_obj->SetStatus(BufferStatus::...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `BufferedObjectCount`

```

size_t BufferManager::BufferedObjectCount() {
    std::unique_lock lock(w_locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `because`

```
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in kNew or kFree state, and `buffer_o...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `begin`

```
    std::unique_lock lock(locker_);
    auto iter = gc_list_.begin();
    while (free_space < need_space && iter != gc_list_.end()) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `bool`

```

bool LRUCache::RemoveFromGCQueue(BufferObj *buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer`

```

module infinity_core:buffer_manager.impl;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer_id_`

```
    auto *file_worker_ptr = file_worker.get();
    auto ret = std::make_unique<BufferObj>(this, is_ephemeral, std::move(file_worker), buffer_id_++);
 ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer_manager`

```

module infinity_core:buffer_manager.impl;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer_map_`

```
        std::unique_lock lock(w_locker_);
        if (auto iter = buffer_map_.find(file_path); iter != buffer_map_.end()) {
            UnrecoverableE...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer_obj`

```
import :infinity_exception;
import :buffer_obj;
import :file_worker_type;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer_object_info`

```
        for (const auto &buffer_pair : buffer_map_) {
            BufferObjectInfo buffer_object_info;
            buffer_object_info.object_path_ = b...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer_object_ptr`

```
            buffer_object_info.object_path_ = buffer_pair.first;
            BufferObj *buffer_object_ptr = buffer_pair.second.get();
            buff...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer_pair`

```
        result.reserve(buffer_map_.size());
        for (const auto &buffer_pair : buffer_map_) {
            BufferObjectInfo buffer_object_info;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffer_size`

```
    if (do_free) {
        size_t buffer_size = buffer_obj->GetBufferSize();
        [[maybe_unused]] auto memory_size = current_memory_size_.fetch_su...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffered_status_`

```
            BufferObj *buffer_object_ptr = buffer_pair.second.get();
            buffer_object_info.buffered_status_ = buffer_object_ptr->status();
  ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `buffered_type_`

```
            buffer_object_info.buffered_status_ = buffer_object_ptr->status();
            buffer_object_info.buffered_type_ = buffer_object_ptr->type...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `ChangeBufferObjectState`

```

void BufferManager::ChangeBufferObjectState(const std::string &file_path) {
    std::unique_lock lock(w_locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `CleanupDirectory`

```

    VirtualStore::CleanupDirectory(*temp_dir_);
}
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `CleanupFile`

```
    for (auto *buffer_obj : clean_list) {
        status = buffer_obj->CleanupFile();
        if (!status.ok()) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `CleanupTempFile`

```
    for (auto *buffer_obj : clean_temp_set) {
        buffer_obj->CleanupTempFile(); // cleanup_temp status?
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `c_str`

```
        if (auto iter = buffer_map_.find(file_path); iter != buffer_map_.end()) {
            UnrecoverableError(fmt::format("BufferManager::Allocate:...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `caller`

```
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in kNew or kFree state, and `buffer_o...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `clean`

```
        auto *buffer_obj = *iter;
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `clean_list`

```
    Status status;
    std::vector<BufferObj *> clean_list;
    {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `clean_list_`

```
        std::unique_lock lock(clean_locker_);
        clean_list.swap(clean_list_);
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `clean_locker_`

```
    {
        std::unique_lock lock(clean_locker_);
        clean_list.swap(clean_list_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `clean_temp_set`

```
    }
    std::unordered_set<BufferObj *> clean_temp_set;
    {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `clean_temp_set_`

```
        std::unique_lock lock(temp_locker_);
        clean_temp_set.swap(clean_temp_set_);
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `cleanup`

```
        auto *buffer_obj = *iter;
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `cleanup_temp`

```
    for (auto *buffer_obj : clean_temp_set) {
        buffer_obj->CleanupTempFile(); // cleanup_temp status?
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `const`

```

void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `cur_mem_size`

```
    if (free_space >= need_size) {
        [[maybe_unused]] auto cur_mem_size = current_memory_size_.fetch_add(need_size);
        return true;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `current_memory_size`

```
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), persistence_manager_(persistence_manager),
      cu...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `current_memory_size_`

```
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), persistence_manager_(persistence_manager),
      cu...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("BufferManager");
#endif
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `data_dir`

```
BufferManager::BufferManager(u64 memory_limit,
                             std::shared_ptr<std::string> data_dir,
                             std::s...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `data_dir_`

```
                             size_t lru_count)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), pers...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `dead`

```
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in kNew or kFree state, and `buffer_o...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `do_free`

```

void BufferManager::AddToCleanList(BufferObj *buffer_obj, bool do_free) {
    {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## E

### `Exists`

```
void BufferManager::Start() {
    if (!VirtualStore::Exists(*data_dir_)) {
        VirtualStore::MakeDirectory(*data_dir_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `else`

```
            gc_map_.erase(buffer_obj);
        } else {
            ++iter;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `emplace`

```
        }
        buffer_map_.emplace(file_path, std::move(buffer_obj));
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `emplace_back`

```
            buffer_object_info.object_size_ = buffer_object_ptr->GetBufferSize();
            result.emplace_back(buffer_object_info);
        }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `end`

```
    for (auto *buffer_obj : buffer_obj) {
        if (auto iter = gc_map_.find(buffer_obj); iter != gc_map_.end()) {
            gc_list_.erase(iter->...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("BufferManager");
#endif
}
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `erase`

```
        if (auto iter = gc_map_.find(buffer_obj); iter != gc_map_.end()) {
            gc_list_.erase(iter->second);
            gc_map_.erase(iter);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `erase_object`

```
    std::unique_lock lock(w_locker_);
    size_t erase_object = 0;
    for (auto &object_path : object_paths) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `err_msg`

```
        if (memory_size < buffer_size) {
            std::string err_msg = fmt::format("BufferManager::AddToCleanList: memory_size < buffer_size: {} <...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `error_msg`

```
        current_memory_size_ = 0;
        const std::string error_msg = fmt::format("BufferManager::FreeUnloadBuffer: memory_size < buffer_size: {} < ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `exists`

```
        if (auto iter = buffer_map_.find(file_path); iter != buffer_map_.end()) {
            UnrecoverableError(fmt::format("BufferManager::Allocate:...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## F

### `FileWorker`

```

BufferObj *BufferManager::AllocateBufferObject(std::unique_ptr<FileWorker> file_worker) {
    std::string file_path = file_worker->GetFilePath();
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `FileWorkerType`

```
    auto ret = std::make_unique<BufferObj>(this, is_ephemeral, std::move(file_worker), buffer_id_++);
    if (file_worker_ptr->Type() == FileWorkerTyp...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Free`

```
        auto *buffer_obj = *iter;
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `FreeUnloadBuffer`

```

void BufferManager::FreeUnloadBuffer(BufferObj *buffer_obj) {
    size_t buffer_size = buffer_obj->GetBufferSize();
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `false`

```
        auto *buffer_obj = *iter;
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `fetch_add`

```
    if (free_space >= need_size) {
        [[maybe_unused]] auto cur_mem_size = current_memory_size_.fetch_add(need_size);
        return true;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `fetch_sub`

```
        size_t buffer_size = buffer_obj->GetBufferSize();
        [[maybe_unused]] auto memory_size = current_memory_size_.fetch_sub(buffer_size);
   ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `file_path`

```
BufferObj *BufferManager::AllocateBufferObject(std::unique_ptr<FileWorker> file_worker) {
    std::string file_path = file_worker->GetFilePath();
    ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `file_type_`

```
            buffer_object_info.buffered_type_ = buffer_object_ptr->type();
            buffer_object_info.file_type_ = buffer_object_ptr->file_worker(...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `file_worker`

```
import :buffer_manager;
import :file_worker;
import :logger;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `file_worker_ptr`

```
std::unique_ptr<BufferObj> BufferManager::MakeBufferObj(std::unique_ptr<FileWorker> file_worker, bool is_ephemeral) {
    auto *file_worker_ptr = file...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `file_worker_type`

```
import :buffer_obj;
import :file_worker_type;
import :var_file_worker;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `find`

```
    for (auto *buffer_obj : buffer_obj) {
        if (auto iter = gc_map_.find(buffer_obj); iter != gc_map_.end()) {
            gc_list_.erase(iter->...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `first`

```
            BufferObjectInfo buffer_object_info;
            buffer_object_info.object_path_ = buffer_pair.first;
            BufferObj *buffer_object...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `fmt`

```
        if (auto iter = buffer_map_.find(file_path); iter != buffer_map_.end()) {
            UnrecoverableError(fmt::format("BufferManager::Allocate:...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `format`

```
        if (auto iter = buffer_map_.find(file_path); iter != buffer_map_.end()) {
            UnrecoverableError(fmt::format("BufferManager::Allocate:...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `found`

```
    }
    LOG_TRACE(fmt::format("BufferManager::GetBufferObject: file {} not found.", file_path));
    return nullptr;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `free_space`

```
size_t LRUCache::RequestSpace(size_t need_space) {
    size_t free_space = 0;
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `free_success`

```
    } while (freed_space + free_space < need_size && round_robin_ != round_robin);
    bool free_success = freed_space + free_space >= need_size;
    ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `freed`

```
        auto *buffer_obj = *iter;
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `freed_space`

```
    std::unique_lock lock(gc_locker_);
    size_t freed_space = 0;
    const size_t free_space = memory_limit_ - current_memory_size_;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## G

### `Get`

```
        if (buffer_obj->Free()) {
            free_space += buffer_obj->GetBufferSize();
            iter = gc_list_.erase(iter);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `GetBufferObject`

```

BufferObj *BufferManager::GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart) {
    std::string file_path = file_worker->GetFilePa...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `GetBufferObjectsInfo`

```

std::vector<BufferObjectInfo> BufferManager::GetBufferObjectsInfo() {
    std::vector<BufferObjectInfo> result;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `GetBufferSize`

```
        if (buffer_obj->Free()) {
            free_space += buffer_obj->GetBufferSize();
            iter = gc_list_.erase(iter);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `GetFilePath`

```
BufferObj *BufferManager::AllocateBufferObject(std::unique_ptr<FileWorker> file_worker) {
    std::string file_path = file_worker->GetFilePath();
    ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `GetFilename`

```
        for (auto *buffer_obj : clean_list) {
            auto file_path = buffer_obj->GetFilename();
            size_t remove_n = buffer_map_.erase(...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BufferManager");
#endif
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `gc_list_`

```
        if (auto iter = gc_map_.find(buffer_obj); iter != gc_map_.end()) {
            gc_list_.erase(iter->second);
            gc_map_.erase(iter);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `gc_locker_`

```
bool BufferManager::RequestSpace(size_t need_size) {
    std::unique_lock lock(gc_locker_);
    size_t freed_space = 0;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `gc_map_`

```
    for (auto *buffer_obj : buffer_obj) {
        if (auto iter = gc_map_.find(buffer_obj); iter != gc_map_.end()) {
            gc_list_.erase(iter->...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `get`

```

    BufferObj *res = buffer_obj.get();
    {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
      current_memory_size_(0), lru_caches_(lru_count) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BufferManager");
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BufferManager");
#endif
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `idx`

```
void BufferManager::PushGCQueue(BufferObj *buffer_obj) {
    size_t idx = LRUIdx(buffer_obj);
    lru_caches_[idx].PushGCQueue(buffer_obj);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `ifdef`

```
      current_memory_size_(0), lru_caches_(lru_count) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BufferManager");
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `import`

```

import :buffer_manager;
import :file_worker;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:buffer_manager.impl;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:buffer_manager.impl;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :buffer_obj;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `insert_ok`

```
    std::unique_lock lock(temp_locker_);
    auto [iter, insert_ok] = temp_set_.emplace(buffer_obj);
    if (!insert_ok) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `is_ephemeral`

```

std::unique_ptr<BufferObj> BufferManager::MakeBufferObj(std::unique_ptr<FileWorker> file_worker, bool is_ephemeral) {
    auto *file_worker_ptr = fil...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `iter`

```
    for (auto *buffer_obj : buffer_obj) {
        if (auto iter = gc_map_.find(buffer_obj); iter != gc_map_.end()) {
            gc_list_.erase(iter->...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `iter1`

```
    std::unique_lock lock(w_locker_);
    if (auto iter1 = buffer_map_.find(file_path); iter1 != buffer_map_.end()) {
        BufferObj *buffer_obj = ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `KVInstance`

```

Status BufferManager::RemoveClean(KVInstance *kv_instance) {
    LOG_TRACE(fmt::format("BufferManager::RemoveClean, start to clean objects"));
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `kv_instance`

```

Status BufferManager::RemoveClean(KVInstance *kv_instance) {
    LOG_TRACE(fmt::format("BufferManager::RemoveClean, start to clean objects"));
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `kv_store`

```
import :virtual_store;
import :kv_store;
import :status;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `LOG_INFO`

```
    RemoveClean(nullptr);
    LOG_INFO("Buffer manager is stopped.");
}
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `LOG_TRACE`

```
    std::string file_path = file_worker->GetFilePath();
    // LOG_TRACE(fmt::format("Get buffer object: {}", file_path));

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `LOG_WARN`

```
            std::string err_msg = fmt::format("BufferManager::AddToCleanList: memory_size < buffer_size: {} < {}", memory_size, buffer_size);
        ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `LRUCache`

```

void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `LRUIdx`

```
void BufferManager::PushGCQueue(BufferObj *buffer_obj) {
    size_t idx = LRUIdx(buffer_obj);
    lru_caches_[idx].PushGCQueue(buffer_obj);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `load`

```
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in kNew or kFree state, and `buffer_o...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `lock`

```
void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
    for (auto *buffer_obj : buffer_obj) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `locker_`

```
void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
    for (auto *buffer_obj : buffer_obj) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `logger`

```
import :file_worker;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `lru_cache`

```
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), persistence_manager_(persistence_manager),
      cu...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `lru_caches_`

```
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), persistence_manager_(persistence_manager),
      cu...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `lru_count`

```
                             PersistenceManager *persistence_manager,
                             size_t lru_count)
    : data_dir_(std::move(data_di...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## M

### `MakeBufferObj`

```
    std::string file_path = file_worker->GetFilePath();
    auto buffer_obj = MakeBufferObj(std::move(file_worker), true);

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `MakeDirectory`

```
    if (!VirtualStore::Exists(*data_dir_)) {
        VirtualStore::MakeDirectory(*data_dir_);
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `MoveTemp`

```

void BufferManager::MoveTemp(BufferObj *buffer_obj) {
    std::unique_lock lock(temp_locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `make_unique`

```
    auto *file_worker_ptr = file_worker.get();
    auto ret = std::make_unique<BufferObj>(this, is_ephemeral, std::move(file_worker), buffer_id_++);
 ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `manager`

```

module infinity_core:buffer_manager.impl;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `maybe_unused`

```
    if (free_space >= need_size) {
        [[maybe_unused]] auto cur_mem_size = current_memory_size_.fetch_add(need_size);
        return true;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `mem_usage`

```

    if (auto mem_usage = memory_usage(); mem_usage > memory_limit_) {
        size_t need_size = mem_usage - memory_limit_;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `memory_limit`

```

BufferManager::BufferManager(u64 memory_limit,
                             std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `memory_limit_`

```
                             size_t lru_count)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), pers...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `memory_size`

```
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), persistence_manager_(persistence_manager),
      cu...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `memory_usage`

```

    if (auto mem_usage = memory_usage(); mem_usage > memory_limit_) {
        size_t need_size = mem_usage - memory_limit_;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `minus`

```
    bool free_success = freed_space + free_space >= need_size;
    [[maybe_unused]] auto cur_mem_size = current_memory_size_.fetch_add(need_size - fre...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `module`

```

module infinity_core:buffer_manager.impl;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `move`

```

void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `need_size`

```

bool BufferManager::RequestSpace(size_t need_size) {
    std::unique_lock lock(gc_locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `need_space`

```

size_t LRUCache::RequestSpace(size_t need_space) {
    size_t free_space = 0;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `nullptr`

```
void BufferManager::Stop() {
    RemoveClean(nullptr);
    LOG_INFO("Buffer manager is stopped.");
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## O

### `obj`

```
import :infinity_exception;
import :buffer_obj;
import :file_worker_type;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `object`

```
    std::string file_path = file_worker->GetFilePath();
    // LOG_TRACE(fmt::format("Get buffer object: {}", file_path));

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `object_path`

```
            BufferObjectInfo buffer_object_info;
            buffer_object_info.object_path_ = buffer_pair.first;
            BufferObj *buffer_object...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `object_path_`

```
            BufferObjectInfo buffer_object_info;
            buffer_object_info.object_path_ = buffer_pair.first;
            BufferObj *buffer_object...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `object_paths`

```

void BufferManager::RemoveBufferObjects(const std::vector<std::string> &object_paths) {
    std::unique_lock lock(w_locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `object_size_`

```
            buffer_object_info.file_type_ = buffer_object_ptr->file_worker()->Type();
            buffer_object_info.object_size_ = buffer_object_ptr-...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `objects`

```
Status BufferManager::RemoveClean(KVInstance *kv_instance) {
    LOG_TRACE(fmt::format("BufferManager::RemoveClean, start to clean objects"));
    Sta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## P

### `PersistenceManager`

```
                             std::shared_ptr<std::string> temp_dir,
                             PersistenceManager *persistence_manager,
            ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `PushGCQueue`

```

void LRUCache::PushGCQueue(BufferObj *buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `persistence_manager`

```
import :var_file_worker;
import :persistence_manager;
import :virtual_store;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `persistence_manager_`

```
                             size_t lru_count)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), pers...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `push_back`

```
    }
    gc_list_.push_back(buffer_obj);
    gc_map_[buffer_obj] = --gc_list_.end();
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## Q

### `queue`

```
        if (!RemoveFromGCQueue(buffer_obj)) {
            UnrecoverableError(fmt::format("attempt to buffer: {} status is UNLOADED, but not in GC queu...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## R

### `RemoveBufferObjects`

```

void BufferManager::RemoveBufferObjects(const std::vector<std::string> &object_paths) {
    std::unique_lock lock(w_locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `RemoveClean`

```

void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `RemoveFromGCQueue`

```

bool LRUCache::RemoveFromGCQueue(BufferObj *buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `RemoveTemp`

```

void BufferManager::RemoveTemp(BufferObj *buffer_obj) {
    std::unique_lock lock(temp_locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `RequestSpace`

```

size_t LRUCache::RequestSpace(size_t need_space) {
    size_t free_space = 0;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `rehash`

```
        }
        buffer_map_.rehash(buffer_map_.size());
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `remove_n`

```
            auto file_path = buffer_obj->GetFilename();
            size_t remove_n = buffer_map_.erase(file_path);
            if (remove_n != 1) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `restart`

```

BufferObj *BufferManager::GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart) {
    std::string file_path = file_worker->GetFilePa...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `result`

```
std::vector<BufferObjectInfo> BufferManager::GetBufferObjectsInfo() {
    std::vector<BufferObjectInfo> result;
    {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `ret`

```
    std::unique_lock lock(locker_);
    return gc_map_.size();
}
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `return`

```
    std::unique_lock lock(locker_);
    return gc_map_.size();
}
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `round_robin`

```
    }
    size_t round_robin = round_robin_;
    do {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `round_robin_`

```
    }
    size_t round_robin = round_robin_;
    do {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `SetBufferObj`

```
        auto *var_file_worker = static_cast<VarFileWorker *>(file_worker_ptr);
        var_file_worker->SetBufferObj(ret.get());
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `SetStatus`

```
        buffer_obj->SetType(BufferType::kPersistent);
        buffer_obj->SetStatus(BufferStatus::kFreed);
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `SetType`

```
        BufferObj *buffer_obj = iter->second.get();
        buffer_obj->SetType(BufferType::kPersistent);
        buffer_obj->SetStatus(BufferStatus::...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Start`

```

void BufferManager::Start() {
    if (!VirtualStore::Exists(*data_dir_)) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Status`

```
        buffer_obj->SetType(BufferType::kPersistent);
        buffer_obj->SetStatus(BufferStatus::kFreed);
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Stop`

```

void BufferManager::Stop() {
    RemoveClean(nullptr);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `second`

```
        if (auto iter = gc_map_.find(buffer_obj); iter != gc_map_.end()) {
            gc_list_.erase(iter->second);
            gc_map_.erase(iter);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `set`

```
    }
    std::unordered_set<BufferObj *> clean_temp_set;
    {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `shared_ptr`

```
BufferManager::BufferManager(u64 memory_limit,
                             std::shared_ptr<std::string> data_dir,
                             std::s...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `size`

```

size_t LRUCache::WaitingGCObjectCount() {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `size_list`

```
std::vector<size_t> BufferManager::WaitingGCObjectCount() {
    std::vector<size_t> size_list(lru_caches_.size());
    for (size_t i = 0; i < lru_cach...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `size_t`

```

size_t LRUCache::WaitingGCObjectCount() {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `start`

```

BufferObj *BufferManager::GetBufferObject(std::unique_ptr<FileWorker> file_worker, bool restart) {
    std::string file_path = file_worker->GetFilePa...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `state`

```
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in kNew or kFree state, and `buffer_o...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `static_cast`

```
    if (file_worker_ptr->Type() == FileWorkerType::kVarFile) {
        auto *var_file_worker = static_cast<VarFileWorker *>(file_worker_ptr);
        ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `status`

```
import :kv_store;
import :status;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `stopped`

```
    RemoveClean(nullptr);
    LOG_INFO("Buffer manager is stopped.");
}
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `string`

```
BufferManager::BufferManager(u64 memory_limit,
                             std::shared_ptr<std::string> data_dir,
                             std::s...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `swap`

```
        std::unique_lock lock(clean_locker_);
        clean_list.swap(clean_list_);
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## T

### `Type`

```
        BufferObj *buffer_obj = iter->second.get();
        buffer_obj->SetType(BufferType::kPersistent);
        buffer_obj->SetStatus(BufferStatus::...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `temp`

```
                             std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
              ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `temp_dir`

```
                             std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
              ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `temp_dir_`

```
                             size_t lru_count)
    : data_dir_(std::move(data_dir)), temp_dir_(std::move(temp_dir)), memory_limit_(memory_limit), pers...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `temp_locker_`

```
    {
        std::unique_lock lock(temp_locker_);
        clean_temp_set.swap(clean_temp_set_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `temp_set_`

```
        std::unique_lock lock(temp_locker_);
        clean_temp_set.swap(clean_temp_set_);
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `those`

```
        size_t need_size = mem_usage - memory_limit_;
        // caller buffer obj is in kLoad state, and RequestSpace will lock those in kNew or kFre...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `true`

```
        gc_map_.erase(iter);
        return true;
    }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `type`

```
import :buffer_obj;
import :file_worker_type;
import :var_file_worker;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## U

### `UNLOADED`

```
        if (!RemoveFromGCQueue(buffer_obj)) {
            UnrecoverableError(fmt::format("attempt to buffer: {} status is UNLOADED, but not in GC queu...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (auto iter = buffer_map_.find(file_path); iter != buffer_map_.end()) {
            UnrecoverableError(fmt::format("BufferManager::Allocate:...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `UpdateFileWorkerInfo`

```
        if (restart) {
            buffer_obj->UpdateFileWorkerInfo(std::move(file_worker));
        }
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `u64`

```

BufferManager::BufferManager(u64 memory_limit,
                             std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `unique_lock`

```
void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
    for (auto *buffer_obj : buffer_obj) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `unique_ptr`

```

BufferObj *BufferManager::AllocateBufferObject(std::unique_ptr<FileWorker> file_worker) {
    std::string file_path = file_worker->GetFilePath();
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `unordered_set`

```
    }
    std::unordered_set<BufferObj *> clean_temp_set;
    {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## V

### `VarFileWorker`

```
    if (file_worker_ptr->Type() == FileWorkerType::kVarFile) {
        auto *var_file_worker = static_cast<VarFileWorker *>(file_worker_ptr);
        ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `VirtualStore`

```
void BufferManager::Start() {
    if (!VirtualStore::Exists(*data_dir_)) {
        VirtualStore::MakeDirectory(*data_dir_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `value`

```
    bool free_success = freed_space + free_space >= need_size;
    [[maybe_unused]] auto cur_mem_size = current_memory_size_.fetch_add(need_size - fre...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `var_file_worker`

```
import :file_worker_type;
import :var_file_worker;
import :persistence_manager;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `vector`

```

void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `virtual_store`

```
import :persistence_manager;
import :virtual_store;
import :kv_store;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `void`

```

void LRUCache::RemoveClean(const std::vector<BufferObj *> &buffer_obj) {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `WaitingGCObjectCount`

```

size_t LRUCache::WaitingGCObjectCount() {
    std::unique_lock lock(locker_);
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `w_locker_`

```
    {
        std::unique_lock lock(w_locker_);
        if (auto iter = buffer_map_.find(file_path); iter != buffer_map_.end()) {
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `when`

```
        auto *buffer_obj = *iter;
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in ...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `while`

```
    auto iter = gc_list_.begin();
    while (free_space < need_space && iter != gc_list_.end()) {
        auto *buffer_obj = *iter;
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `will`

```
        // Free return false when the buffer is freed by cleanup
        // will not dead lock because caller is in kNew or kFree state, and `buffer_o...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_manager_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
