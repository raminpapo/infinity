# Keywords Index: persistence_manager_impl.cpp

**Source:** `src/storage/persistence/persistence_manager_impl.cpp`
**Total Keywords:** 423

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Add`

```

nlohmann::json ObjAddr::Serialize() const {
    nlohmann::json obj;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `AddObjAddrToKVStore`

```
//
// void PersistenceManager::SaveLocalPath(const std::string &file_path, const ObjAddr &object_addr) { AddObjAddrToKVStore(file_path, object_addr); ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `access`

```

    // Protect access to current_object_size_ with mutex
    size_t current_size;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `added`

```
void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
    simdjson::parser parser;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `after`

```
    // Check if the object for local path exists in the KV.
    // If it exists, we will delete the object later after we persist the local path to ne...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `any`

```
    }
    // Write any remaining bytes from the last read
    if (srcFile.gcount() > 0) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `app`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `append`

```
        fs::path dst_fp = workspace_;
        dst_fp.append(obj_key);
        fs::rename(src_fp, dst_fp, ec);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `auto`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chrono::high_resolution_clock::now();
    std...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `BUFFER_SIZE`

```
namespace infinity {
constexpr size_t BUFFER_SIZE = 1024 * 1024; // 1 MB

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `back`

```

    if (local_data_dir_.empty() || local_data_dir_.back() != '/') {
        local_data_dir_ += '/';
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `background`

```
// TODO:
// - Upload the finalized object to object store in background.
PersistWriteResult PersistenceManager::CurrentObjFinalize(bool validate) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `begin`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chrono::high_resolution_clock::now();
    std...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `binary`

```

    std::ifstream srcFile(src_fp, std::ios::binary);
    if (!srcFile.is_open()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `bool`

```
                                       size_t object_size_limit,
                                       bool local_storage)
    : storage_(storage), w...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `buf`

```
//
// void ObjAddr::WriteBufAdv(char *&buf) const {
//     ::infinity::WriteBufAdv(buf, obj_key_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `buffer`

```
    }
    char buffer[BUFFER_SIZE];
    while (srcFile.read(buffer, BUFFER_SIZE)) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `bytes`

```
    }
    // Write any remaining bytes from the last read
    if (srcFile.gcount() > 0) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Can`

```
        LOG_WARN(fmt::format("GetFileSize Failed to find object for local path {}: {}", local_path, status.message()));
        return {0, Status::Not...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Check`

```

    // Check if the object for local path exists in the KV.
    // If it exists, we will delete the object later after we persist the local path to n...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `CheckValid`

```
    if (validate) {
        CheckValid();
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Cleanup`

```

    //  Cleanup the old object for local path.
    if (!pm_fp_value.empty()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `CleanupNoLock`

```
        obj_addr.Deserialize(pm_fp_value);
        CleanupNoLock(obj_addr, result.persist_keys_, result.drop_from_remote_keys_);
        LOG_TRACE(fmt...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Completed`

```
    if (is_dict_file) {
        LOG_DEBUG(fmt::format("CurrentObjAppendNoLock: Completed processing dictionary file {} -> object {} (offset: {}, size:...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Cover`

```
        auto inst_it_prev = std::prev(inst_it);
        if (inst_it_prev->Cover(orig_range)) {
            // Check duplication. Cleanup could delete ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `CurrentObjAppendNoLock`

```
        ObjAddr obj_addr(current_object_key_, current_object_size_, src_size);
        CurrentObjAppendNoLock(tmp_file_path, src_size);
        fs::re...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `CurrentObjFinalize`

```
        if (int(src_size) >= CurrentObjRoomNoLock()) {
            CurrentObjFinalizeNoLock(result.persist_keys_);
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `CurrentObjFinalizeNoLock`

```
        if (int(src_size) >= CurrentObjRoomNoLock()) {
            CurrentObjFinalizeNoLock(result.persist_keys_);
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `CurrentObjRoomNoLock`

```
        std::lock_guard<std::mutex> lock(mtx_);
        if (int(src_size) >= CurrentObjRoomNoLock()) {
            CurrentObjFinalizeNoLock(result.per...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `cached_`

```
            auto expect = ObjCached::kCached;
            obj_stat->cached_.compare_exchange_strong(expect, ObjCached::kNotCached);
            result...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `cause`

```
        ObjAddr obj_addr(ObjAddr::KeyEmpty, 0, 0);
        fs::remove(tmp_file_path, ec); // This may cause the issue
        if (ec) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `cerrno`

```
#include <cassert>
#include <cerrno>

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `char`

```
//
// void ObjAddr::WriteBufAdv(char *&buf) const {
//     ::infinity::WriteBufAdv(buf, obj_key_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `check_ref_count`

```
                                       std::vector<std::string> &drop_from_remote_keys,
                                       bool check_ref_count) {...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `chrono`

```
void PersistenceManager::CheckValid() {
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chron...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `close`

```
            outFile.write((char *)&compose_format, sizeof(u32));
            outFile.close();
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `compare_exchange_strong`

```
            auto expect = ObjCached::kCached;
            obj_stat->cached_.compare_exchange_strong(expect, ObjCached::kNotCached);
            result...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `completion`

```

    // Debug: Log completion for dictionary files
    if (is_dict_file) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `compose_format`

```
            }
            const u32 compose_format = 1;
            outFile.write((char *)&compose_format, sizeof(u32));
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `composed`

```

        LOG_TRACE(fmt::format("Persist local path {} to composed ObjAddr ({}, {}, {})",
                              local_path,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `const`

```
namespace infinity {
constexpr size_t BUFFER_SIZE = 1024 * 1024; // 1 MB

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `constexpr`

```
namespace infinity {
constexpr size_t BUFFER_SIZE = 1024 * 1024; // 1 MB

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `continue`

```
        if (obj_addr.obj_key_ == ObjAddr::KeyEmpty) {
            continue;
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `could`

```
        if (inst_it_prev->Cover(orig_range)) {
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WAR...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `count`

```
    current_object_parts_ = 0;
    current_object_ref_count_ = 0;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `current`

```
    }
    current_object_key_ = ObjCreate();
    current_object_size_ = 0;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `current_object_key_`

```
    }
    current_object_key_ = ObjCreate();
    current_object_size_ = 0;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `current_object_parts_`

```
    current_object_size_ = 0;
    current_object_parts_ = 0;
    current_object_ref_count_ = 0;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `current_object_ref_count_`

```
    current_object_parts_ = 0;
    current_object_ref_count_ = 0;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `current_object_size_`

```
    current_object_key_ = ObjCreate();
    current_object_size_ = 0;
    current_object_parts_ = 0;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `current_size`

```
    // Protect access to current_object_size_ with mutex
    size_t current_size;
    {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## D

### `Debug`

```

    // Debug: Check if this is a dictionary file
    bool is_dict_file = tmp_file_path.find(".dic") != std::string::npos;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("PersistenceManager");
#endif
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Delete`

```

    LOG_TRACE(fmt::format("Deleted object {} range [{}, {})", object_addr.obj_key_, orig_range.start_, orig_range.end_));
    size_t obj_size = (obj_...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Deleted`

```

    LOG_TRACE(fmt::format("Deleted object {} range [{}, {})", object_addr.obj_key_, orig_range.start_, orig_range.end_));
    size_t obj_size = (obj_...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Deserialize`

```

void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `data`

```
                                       const std::string &workspace,
                                       const std::string &data_dir,
             ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `data_dir`

```
                                       const std::string &workspace,
                                       const std::string &data_dir,
             ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `dedicated`

```
        object_stats_->PutNew(obj_key, std::make_shared<ObjStat>(src_size, 1, 0));
        LOG_TRACE(fmt::format("Persist added dedicated object {}", ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `delete`

```
    // Check if the object for local path exists in the KV.
    // If it exists, we will delete the object later after we persist the local path to ne...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `deleted`

```
        CleanupNoLock(obj_addr, result.persist_keys_, result.drop_from_remote_keys_);
        LOG_TRACE(fmt::format("Persist deleted mapping from loca...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `deleted_ranges_`

```
    Range range(orig_range);
    auto inst_it = obj_stat->deleted_ranges_.lower_bound(range);

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `destination`

```
    if (!dstFile.is_open()) {
        UnrecoverableError(fmt::format("Failed to open destination file {} {}", strerror(errno), dst_fp.string()));
    ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `dic`

```
        object_stats_->PutNew(obj_key, std::make_shared<ObjStat>(src_size, 1, 0));
        LOG_TRACE(fmt::format("Persist added dedicated object {}", ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `dictionary`

```

    // Debug: Check if this is a dictionary file
    bool is_dict_file = tmp_file_path.find(".dic") != std::string::npos;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
    obj_key_ = doc["obj_key"].get<std::string>();
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
    obj_key_ = doc["obj_key"].get<std::string>();
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `doesn`

```
//     if (!VirtualStore::Exists(path_str)) {
//         return {0, Status::IOError(fmt::format("{} doesn't exist.", path_str))};
//     }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `drop_from_remote_keys`

```
        obj_addr.Deserialize(pm_fp_value);
        CleanupNoLock(obj_addr, result.persist_keys_, result.drop_from_remote_keys_);
        LOG_TRACE(fmt...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `drop_from_remote_keys_`

```
        obj_addr.Deserialize(pm_fp_value);
        CleanupNoLock(obj_addr, result.persist_keys_, result.drop_from_remote_keys_);
        LOG_TRACE(fmt...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `dst_fp`

```
        std::string obj_key = ObjCreate();
        fs::path dst_fp = workspace_;
        dst_fp.append(obj_key);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `dump`

```
        }
        status = kv_store_->Put(pm_fp_key, obj_addr.Serialize().dump(), false);
        if (!status.ok()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `duplication`

```
        if (inst_it_prev->Cover(orig_range)) {
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WAR...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `duration`

```
void PersistenceManager::CheckValid() {
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chron...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## E

### `Exists`

```

    if (!VirtualStore::Exists(workspace_)) {
        VirtualStore::MakeDirectory(workspace_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `else`

```
        object_stats_ = std::make_shared<ObjectStats>(storage);
    } else {
        UnrecoverableError("Remote storage is not supported yet.");
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `emplace`

```
        }
        drop_from_remote_keys.emplace_back(object_addr.obj_key_);
        object_stats_->Invalidate(object_addr.obj_key_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `emplace_back`

```
        }
        drop_from_remote_keys.emplace_back(object_addr.obj_key_);
        object_stats_->Invalidate(object_addr.obj_key_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `empty`

```

    if (local_data_dir_.empty() || local_data_dir_.back() != '/') {
        local_data_dir_ += '/';
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("PersistenceManager");
#endif
}
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `end_`

```
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WARN(fmt::format("CleanupNoLock delete [{}, {}) mo...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("PersistenceManager");
#endif
}
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `entry`

```
//     const fs::path path(path_str);
//     for (const auto &entry : fs::recursive_directory_iterator(path)) {
//         if (fs::is_regular_file(ent...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `erase`

```
            range.start_ = inst_it_prev->start_;
            inst_it = obj_stat->deleted_ranges_.erase(inst_it_prev);
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `errno`

```
#include <cassert>
#include <cerrno>

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `error_code`

```

    std::error_code ec;
    fs::path src_fp = tmp_file_path;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `exceeds`

```
        UnrecoverableError(
            fmt::format("CurrentObjAppendNoLock object {} size {} exceeds limit {}", current_object_key_, current_object_s...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `exist`

```

    // Check if the object for local path exists in the KV.
    // If it exists, we will delete the object later after we persist the local path to n...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `exists`

```

    // Check if the object for local path exists in the KV.
    // If it exists, we will delete the object later after we persist the local path to n...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `expect`

```
        if (!VirtualStore::Exists(read_path)) {
            auto expect = ObjCached::kCached;
            obj_stat->cached_.compare_exchange_strong(ex...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## F

### `Failed`

```
    if (local_path.empty()) {
        UnrecoverableError(fmt::format("Failed to find local path of {}", local_path));
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `false`

```
        }
        status = kv_store_->Put(pm_fp_key, obj_addr.Serialize().dump(), false);
        if (!status.ok()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `file_path`

```

PersistWriteResult PersistenceManager::Persist(const std::string &file_path, const std::string &tmp_file_path, bool try_compose) {
    PersistWriteRe...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `file_size`

```

    size_t src_size = fs::file_size(src_fp, ec);
    if (ec) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `files`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `finalized`

```
// TODO:
// - Upload the finalized object to object store in background.
PersistWriteResult PersistenceManager::CurrentObjFinalize(bool validate) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `find`

```
    if (local_path.empty()) {
        UnrecoverableError(fmt::format("Failed to find local path of {}", local_path));
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `float`

```
void PersistenceManager::CheckValid() {
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chron...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `fmt`

```
    if (local_path.empty()) {
        UnrecoverableError(fmt::format("Failed to find local path of {}", local_path));
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `footer`

```
        if (current_object_parts_ > 1) {
            // Add footer to composed object -- format version 1
            fs::path dst_fp = workspace_;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `format`

```
    if (local_path.empty()) {
        UnrecoverableError(fmt::format("Failed to find local path of {}", local_path));
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `from`

```
        obj_addr.Deserialize(pm_fp_value);
        CleanupNoLock(obj_addr, result.persist_keys_, result.drop_from_remote_keys_);
        LOG_TRACE(fmt...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## G

### `Get`

```

// size_t ObjAddr::GetSizeInBytes() const { return sizeof(int32_t) + obj_key_.size() + sizeof(size_t) + sizeof(size_t); }
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetAllFiles`

```

std::unordered_map<std::string, ObjAddr> PersistenceManager::GetAllFiles() const {
    std::unordered_map<std::string, ObjAddr> local_path_obj;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetAllObjects`

```

std::unordered_map<std::string, std::shared_ptr<ObjStat>> PersistenceManager::GetAllObjects() const { return object_stats_->GetAllObjects(); }

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetDirectorySize`

```

// std::tuple<size_t, Status> PersistenceManager::GetDirectorySize(const std::string &path_str) {
//     size_t total_size = 0;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetFileSize`

```

std::tuple<size_t, Status> PersistenceManager::GetFileSize(const std::string &file_path) {
    PersistReadResult result;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetInstance`

```
    size_t prefix_len = pm_object_prefix.size();
    std::unique_ptr<KVInstance> kv_instance = kv_store_->GetInstance();
    std::unique_ptr<KVIterato...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetIterator`

```
    std::unique_ptr<KVInstance> kv_instance = kv_store_->GetInstance();
    std::unique_ptr<KVIterator> iter = kv_instance->GetIterator();
    iter->S...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetNoCount`

```
        }
        std::shared_ptr<ObjStat> obj_stat = object_stats_->GetNoCount(obj_addr.obj_key_);
        if (obj_stat == nullptr) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetObjCache`

```

PersistReadResult PersistenceManager::GetObjCache(const std::string &file_path) {
    PersistReadResult result;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetObjCacheWithoutCnt`

```

// ObjAddr PersistenceManager::GetObjCacheWithoutCnt(const std::string &local_path) {
//     std::string lock_path = RemovePrefix(local_path);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetObjPath`

```
    }
    std::string read_path_empty = GetObjPath(ObjAddr::KeyEmpty);
    VirtualStore::Truncate(read_path_empty, 0);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetObjStatByObjAddr`

```

// ObjStat PersistenceManager::GetObjStatByObjAddr(const ObjAddr &obj_addr) {
//     std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GetSizeInBytes`

```

// size_t ObjAddr::GetSizeInBytes() const { return sizeof(int32_t) + obj_key_.size() + sizeof(size_t) + sizeof(size_t); }
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("PersistenceManager");
#endif
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `gcount`

```
    while (srcFile.read(buffer, BUFFER_SIZE)) {
        dstFile.write(buffer, srcFile.gcount());
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `get`

```
    simdjson::document doc = parser.iterate(obj_json);
    obj_key_ = doc["obj_key"].get<std::string>();
    part_offset_ = doc["part_offset"].get<siz...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `global_resource_usage`

```
import serialize;
import global_resource_usage;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## H

### `high_resolution_clock`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chrono::high_resolution_clock::now();
    std...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    VirtualStore::Truncate(read_path_empty, 0);
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("PersistenceManager");
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `IOError`

```
//     if (!VirtualStore::Exists(path_str)) {
//         return {0, Status::IOError(fmt::format("{} doesn't exist.", path_str))};
//     }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("PersistenceManager");
#endif
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Intersect`

```
            return;
        } else if (inst_it_prev->Intersect(orig_range)) {
            // Check intersection with prev range
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Invalidate`

```
        drop_from_remote_keys.emplace_back(object_addr.obj_key_);
        object_stats_->Invalidate(object_addr.obj_key_);
        LOG_TRACE(fmt::form...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ifdef`

```
    VirtualStore::Truncate(read_path_empty, 0);
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("PersistenceManager");
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ifstream`

```

    std::ifstream srcFile(src_fp, std::ios::binary);
    if (!srcFile.is_open()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `import`

```

import :persistence_manager;
import :uuid;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `include`

```

#include <cassert>
#include <cerrno>
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:persistence_manager.impl;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `infinity_context`

```
import :kv_code;
import :infinity_context;
import :object_stats;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:persistence_manager.impl;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `infinity_exception`

```
import :uuid;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `insert`

```

    auto [_, ok] = obj_stat->deleted_ranges_.insert(range);
    if (!ok) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `inst_it`

```
    Range range(orig_range);
    auto inst_it = obj_stat->deleted_ranges_.lower_bound(range);

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `inst_it_prev`

```
    if (inst_it != obj_stat->deleted_ranges_.begin()) {
        auto inst_it_prev = std::prev(inst_it);
        if (inst_it_prev->Cover(orig_range)) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `int`

```

// size_t ObjAddr::GetSizeInBytes() const { return sizeof(int32_t) + obj_key_.size() + sizeof(size_t) + sizeof(size_t); }
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `int32_t`

```

// size_t ObjAddr::GetSizeInBytes() const { return sizeof(int32_t) + obj_key_.size() + sizeof(size_t) + sizeof(size_t); }
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `intersection`

```
        } else if (inst_it_prev->Intersect(orig_range)) {
            // Check intersection with prev range
            UnrecoverableError(fmt::format...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `intersects`

```
            // Check intersection with prev range
            UnrecoverableError(fmt::format("ObjAddr {} range to delete [{}, {}) intersects with prev...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ios`

```
            dst_fp.append(current_object_key_);
            std::ofstream outFile(dst_fp, std::ios::app);
            if (!outFile.is_open()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `is_dict_file`

```
    // Debug: Check if this is a dictionary file
    bool is_dict_file = tmp_file_path.find(".dic") != std::string::npos;
    if (is_dict_file) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `is_open`

```
            std::ofstream outFile(dst_fp, std::ios::app);
            if (!outFile.is_open()) {
                UnrecoverableError(fmt::format("Failed...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `is_regular_file`

```
//     for (const auto &entry : fs::recursive_directory_iterator(path)) {
//         if (fs::is_regular_file(entry.status())) {
//             total_s...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `issue`

```
        ObjAddr obj_addr(ObjAddr::KeyEmpty, 0, 0);
        fs::remove(tmp_file_path, ec); // This may cause the issue
        if (ec) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `iter`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
    obj_key_ = doc["obj_key"].get<std::string>();
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
    obj_key_ = doc["obj_key"].get<std::string>();
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json ObjAddr::Serialize() const {
    nlohmann::json obj;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `KVInstance`

```
    size_t prefix_len = pm_object_prefix.size();
    std::unique_ptr<KVInstance> kv_instance = kv_store_->GetInstance();
    std::unique_ptr<KVIterato...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `KVIterator`

```
    std::unique_ptr<KVInstance> kv_instance = kv_store_->GetInstance();
    std::unique_ptr<KVIterator> iter = kv_instance->GetIterator();
    iter->S...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `KVStore`

```
//
// void PersistenceManager::SaveLocalPath(const std::string &file_path, const ObjAddr &object_addr) { AddObjAddrToKVStore(file_path, object_addr); ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Key`

```
    }
    std::string read_path_empty = GetObjPath(ObjAddr::KeyEmpty);
    VirtualStore::Truncate(read_path_empty, 0);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `KeyEmpty`

```
    }
    std::string read_path_empty = GetObjPath(ObjAddr::KeyEmpty);
    VirtualStore::Truncate(read_path_empty, 0);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `KeyEncode`

```
    }
    std::string pm_fp_key = KeyEncode::PMObjectKey(local_path);

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `key`

```
    nlohmann::json obj;
    obj["obj_key"] = obj_key_;
    obj["part_offset"] = part_offset_;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `kv_code`

```
import :kv_store;
import :kv_code;
import :infinity_context;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `kv_instance`

```
    size_t prefix_len = pm_object_prefix.size();
    std::unique_ptr<KVInstance> kv_instance = kv_store_->GetInstance();
    std::unique_ptr<KVIterato...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `kv_store`

```
import :logger;
import :kv_store;
import :kv_code;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `kv_store_`

```
    std::string pm_fp_value{};
    kv_store_->Get(pm_fp_key, pm_fp_value);

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `LOG_CRITICAL`

```
    if (!status.ok()) {
        LOG_CRITICAL(fmt::format("Failed to delete object for local path {}", local_path));
        return result;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    if (is_dict_file) {
        LOG_DEBUG(fmt::format("CurrentObjAppendNoLock: Processing dictionary file {} (size: {})", tmp_file_path, file_size));
...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `LOG_ERROR`

```
        if (obj_stat == nullptr) {
            LOG_ERROR(fmt::format("CheckValid Failed to find object for local path {}", local_path));
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `LOG_INFO`

```
    const auto part2_end = std::chrono::high_resolution_clock::now();
    LOG_INFO(fmt::format("PersistenceManager::CheckValid part 1: {} ms, part2: {...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `LOG_TRACE`

```
        object_stats_->PutNew(obj_key, std::make_shared<ObjStat>(src_size, 1, 0));
        LOG_TRACE(fmt::format("Persist added dedicated object {}", ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (src_size == 0) {
        LOG_WARN(fmt::format("Persist empty local path {}", file_path));
        ObjAddr obj_addr(ObjAddr::KeyEmpty, 0, 0);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Log`

```

    // Debug: Log completion for dictionary files
    if (is_dict_file) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `last`

```
    }
    // Write any remaining bytes from the last read
    if (srcFile.gcount() > 0) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `later`

```
    // Check if the object for local path exists in the KV.
    // If it exists, we will delete the object later after we persist the local path to ne...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `length`

```
    if (path.starts_with(local_data_dir_)) {
        return path.substr(local_data_dir_.length());
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `local`

```
                                       size_t object_size_limit,
                                       bool local_storage)
    : storage_(storage), w...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `local_data_dir_`

```
                                       bool local_storage)
    : storage_(storage), workspace_(workspace), local_data_dir_(data_dir), object_size_limi...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `local_path`

```

    std::string local_path = RemovePrefix(file_path);
    if (local_path.empty()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `local_path_obj`

```
std::unordered_map<std::string, ObjAddr> PersistenceManager::GetAllFiles() const {
    std::unordered_map<std::string, ObjAddr> local_path_obj;
    co...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `local_storage`

```
                                       size_t object_size_limit,
                                       bool local_storage)
    : storage_(storage), w...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `lock`

```
        ObjAddr obj_addr(obj_key, 0, src_size);
        std::lock_guard<std::mutex> lock(mtx_);
        object_stats_->PutNew(obj_key, std::make_share...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `lock_guard`

```
        ObjAddr obj_addr(obj_key, 0, src_size);
        std::lock_guard<std::mutex> lock(mtx_);
        object_stats_->PutNew(obj_key, std::make_share...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `lock_path`

```
// ObjAddr PersistenceManager::GetObjCacheWithoutCnt(const std::string &local_path) {
//     std::string lock_path = RemovePrefix(local_path);
//     ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `logger`

```
import :virtual_store;
import :logger;
import :kv_store;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `lower_bound`

```
    Range range(orig_range);
    auto inst_it = obj_stat->deleted_ranges_.lower_bound(range);

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## M

### `MakeDirectory`

```
    if (!VirtualStore::Exists(workspace_)) {
        VirtualStore::MakeDirectory(workspace_);
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `make_shared`

```
    if (local_storage) {
        object_stats_ = std::make_shared<ObjectStats>(storage);
    } else {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `mapping`

```
        CleanupNoLock(obj_addr, result.persist_keys_, result.drop_from_remote_keys_);
        LOG_TRACE(fmt::format("Persist deleted mapping from loca...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `merge`

```
        } else if (orig_range.start_ == inst_it_prev->end_) {
            // Try merge with prev range
            range.start_ = inst_it_prev->start_...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `milli`

```
void PersistenceManager::CheckValid() {
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chron...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `more`

```
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WARN(fmt::format("CleanupNoLock delete [{}, {}) mo...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `mtx_`

```
        ObjAddr obj_addr(obj_key, 0, src_size);
        std::lock_guard<std::mutex> lock(mtx_);
        object_stats_->PutNew(obj_key, std::make_share...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `multiple`

```
        if (inst_it_prev->Cover(orig_range)) {
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WAR...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `mutex`

```
        ObjAddr obj_addr(obj_key, 0, src_size);
        std::lock_guard<std::mutex> lock(mtx_);
        object_stats_->PutNew(obj_key, std::make_share...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## N

### `Next`

```
    iter->Seek(pm_object_prefix);
    for (; iter->Valid() && iter->Key().starts_with(pm_object_prefix); iter->Next()) {
        std::string local_pat...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `NotFound`

```
        LOG_WARN(fmt::format("GetFileSize Failed to find object for local path {}: {}", local_path, status.message()));
        return {0, Status::Not...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `new`

```
    // Check if the object for local path exists in the KV.
    // If it exists, we will delete the object later after we persist the local path to ne...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `next`

```
        } else if (inst_it->Intersect(orig_range)) {
            // Check intersection with next range
            UnrecoverableError(fmt::format("Obj...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json ObjAddr::Serialize() const {
    nlohmann::json obj;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `now`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chrono::high_resolution_clock::now();
    std...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `npos`

```
    // Debug: Check if this is a dictionary file
    bool is_dict_file = tmp_file_path.find(".dic") != std::string::npos;
    if (is_dict_file) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `nullptr`

```
        std::shared_ptr<ObjStat> obj_stat = object_stats_->GetNoCount(obj_addr.obj_key_);
        if (obj_stat == nullptr) {
            LOG_ERROR(fmt...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## O

### `ObjAddr`

```

nlohmann::json ObjAddr::Serialize() const {
    nlohmann::json obj;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ObjAlignment`

```
        }
        current_object_size_ = (current_object_size_ + ObjAlignment - 1) & ~(ObjAlignment - 1);
        ObjAddr obj_addr(current_object_key_...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ObjCached`

```
        if (!VirtualStore::Exists(read_path)) {
            auto expect = ObjCached::kCached;
            obj_stat->cached_.compare_exchange_strong(ex...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ObjCreate`

```
    }
    current_object_key_ = ObjCreate();
    current_object_size_ = 0;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ObjStat`

```
        std::lock_guard<std::mutex> lock(mtx_);
        object_stats_->PutNew(obj_key, std::make_shared<ObjStat>(src_size, 1, 0));
        LOG_TRACE(f...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ObjectStats`

```
    if (local_storage) {
        object_stats_ = std::make_shared<ObjectStats>(storage);
    } else {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj`

```
import :infinity_context;
import :object_stats;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_addr`

```
        LOG_WARN(fmt::format("Persist empty local path {}", file_path));
        ObjAddr obj_addr(ObjAddr::KeyEmpty, 0, 0);
        fs::remove(tmp_fil...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_addr_`

```
        result.persist_keys_.push_back(ObjAddr::KeyEmpty);
        result.obj_addr_ = obj_addr;
    } else if (!try_compose || src_size >= object_size...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_json`

```
void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
    simdjson::parser parser;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_key`

```
    nlohmann::json obj;
    obj["obj_key"] = obj_key_;
    obj["part_offset"] = part_offset_;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_key_`

```
    nlohmann::json obj;
    obj["obj_key"] = obj_key_;
    obj["part_offset"] = part_offset_;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_prefix`

```
    std::unordered_map<std::string, ObjAddr> local_path_obj;
    const std::string &obj_prefix = KeyEncode::PMObjectPrefix();
    size_t obj_prefix_le...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_prefix_len`

```
    const std::string &obj_prefix = KeyEncode::PMObjectPrefix();
    size_t obj_prefix_len = obj_prefix.size();

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_size`

```
    LOG_TRACE(fmt::format("Deleted object {} range [{}, {})", object_addr.obj_key_, orig_range.start_, orig_range.end_));
    size_t obj_size = (obj_s...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_size_`

```
    LOG_TRACE(fmt::format("Deleted object {} range [{}, {})", object_addr.obj_key_, orig_range.start_, orig_range.end_));
    size_t obj_size = (obj_s...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_stat`

```
        }
        std::shared_ptr<ObjStat> obj_stat = object_stats_->GetNoCount(obj_addr.obj_key_);
        if (obj_stat == nullptr) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_stat_`

```
            obj_stat->cached_.compare_exchange_strong(expect, ObjCached::kNotCached);
            result.obj_stat_ = obj_stat;
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obj_str`

```

void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `object`

```
import :infinity_context;
import :object_stats;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `object_addr`

```

void PersistenceManager::CleanupNoLock(const ObjAddr &object_addr,
                                       std::vector<std::string> &persist_keys,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `object_size_limit`

```
                                       const std::string &data_dir,
                                       size_t object_size_limit,
                 ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `object_size_limit_`

```
                                       bool local_storage)
    : storage_(storage), workspace_(workspace), local_data_dir_(data_dir), object_size_limi...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `object_stats`

```
import :infinity_context;
import :object_stats;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `object_stats_`

```
    if (local_storage) {
        object_stats_ = std::make_shared<ObjectStats>(storage);
    } else {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `offset`

```
    obj["obj_key"] = obj_key_;
    obj["part_offset"] = part_offset_;
    obj["part_size"] = part_size_;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ofstream`

```
            dst_fp.append(current_object_key_);
            std::ofstream outFile(dst_fp, std::ios::app);
            if (!outFile.is_open()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `old`

```

    //  Cleanup the old object for local path.
    if (!pm_fp_value.empty()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `once`

```
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WARN(fmt::format("CleanupNoLock delete [{}, {}) mo...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `one`

```
            // Check intersection with prev range
            UnrecoverableError(fmt::format("ObjAddr {} range to delete [{}, {}) intersects with prev...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `open`

```
            std::ofstream outFile(dst_fp, std::ios::app);
            if (!outFile.is_open()) {
                UnrecoverableError(fmt::format("Failed...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `orig_range`

```
    range_end = (range_end + ObjAlignment - 1) & ~(ObjAlignment - 1);
    Range orig_range(object_addr.part_offset_, range_end);
    Range range(orig_...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## P

### `PMObjectKey`

```
    }
    std::string pm_fp_key = KeyEncode::PMObjectKey(local_path);

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `PMObjectPrefix`

```
    const auto part1_begin = std::chrono::high_resolution_clock::now();
    std::string pm_object_prefix = KeyEncode::PMObjectPrefix();
    size_t pre...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Persist`

```

PersistenceManager::PersistenceManager(Storage *storage,
                                       const std::string &workspace,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `PersistReadResult`

```

PersistReadResult PersistenceManager::GetObjCache(const std::string &file_path) {
    PersistReadResult result;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `PersistWriteResult`

```

PersistWriteResult PersistenceManager::Persist(const std::string &file_path, const std::string &tmp_file_path, bool try_compose) {
    PersistWriteRe...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `PersistenceManager`

```

PersistenceManager::PersistenceManager(Storage *storage,
                                       const std::string &workspace,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Processing`

```
    if (is_dict_file) {
        LOG_DEBUG(fmt::format("CurrentObjAppendNoLock: Processing dictionary file {} (size: {})", tmp_file_path, file_size));
...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Protect`

```

    // Protect access to current_object_size_ with mutex
    size_t current_size;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Put`

```
        }
        status = kv_store_->Put(pm_fp_key, obj_addr.Serialize().dump(), false);
        if (!status.ok()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `PutNew`

```
        std::lock_guard<std::mutex> lock(mtx_);
        object_stats_->PutNew(obj_key, std::make_shared<ObjStat>(src_size, 1, 0));
        LOG_TRACE(f...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `PutNoCount`

```
    } else {
        object_stats_->PutNoCount(object_addr.obj_key_, obj_stat);
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `PutObjCache`

```

PersistWriteResult PersistenceManager::PutObjCache(const std::string &file_path) {
    PersistWriteResult result;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `padded_string`

```
void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
    simdjson::parser parser;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `pairs`

```
        LOG_WARN(fmt::format("GetObjCache Failed to find object for local path {}: {}", local_path, status.message()));
        // LOG_TRACE(fmt::form...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string obj_json(obj_str);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(obj_json);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part`

```
import std.compat;
import third_party;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part1_begin`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chrono::high_resolution_clock::now();
    std...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part2`

```
    }
    const auto part2_begin = std::chrono::high_resolution_clock::now();

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part2_begin`

```
    }
    const auto part2_begin = std::chrono::high_resolution_clock::now();

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part2_end`

```

    const auto part2_end = std::chrono::high_resolution_clock::now();
    LOG_INFO(fmt::format("PersistenceManager::CheckValid part 1: {} ms, part2: ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part_offset`

```
    obj["obj_key"] = obj_key_;
    obj["part_offset"] = part_offset_;
    obj["part_size"] = part_size_;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part_offset_`

```
    obj["obj_key"] = obj_key_;
    obj["part_offset"] = part_offset_;
    obj["part_size"] = part_size_;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part_size`

```
    obj["part_offset"] = part_offset_;
    obj["part_size"] = part_size_;
    return obj;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `part_size_`

```
    obj["part_offset"] = part_offset_;
    obj["part_size"] = part_size_;
    return obj;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `path`

```
    }
    std::string read_path_empty = GetObjPath(ObjAddr::KeyEmpty);
    VirtualStore::Truncate(read_path_empty, 0);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `path_str`

```

// std::tuple<size_t, Status> PersistenceManager::GetDirectorySize(const std::string &path_str) {
//     size_t total_size = 0;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `persist`

```

module infinity_core:persistence_manager.impl;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `persist_keys`

```

        result.persist_keys_.push_back(ObjAddr::KeyEmpty);
        result.obj_addr_ = obj_addr;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `persist_keys_`

```

        result.persist_keys_.push_back(ObjAddr::KeyEmpty);
        result.obj_addr_ = obj_addr;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `persistence_manager`

```

module infinity_core:persistence_manager.impl;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `pm_fp_key`

```
    }
    std::string pm_fp_key = KeyEncode::PMObjectKey(local_path);

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `pm_fp_value`

```
    // If it exists, we will delete the object later after we persist the local path to new object.
    std::string pm_fp_value{};
    kv_store_->Get(...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `pm_object_prefix`

```
    const auto part1_begin = std::chrono::high_resolution_clock::now();
    std::string pm_object_prefix = KeyEncode::PMObjectPrefix();
    size_t pre...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `prefix_len`

```
    std::string pm_object_prefix = KeyEncode::PMObjectPrefix();
    size_t prefix_len = pm_object_prefix.size();
    std::unique_ptr<KVInstance> kv_in...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `prev`

```
    if (inst_it != obj_stat->deleted_ranges_.begin()) {
        auto inst_it_prev = std::prev(inst_it);
        if (inst_it_prev->Cover(orig_range)) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `processing`

```
    if (is_dict_file) {
        LOG_DEBUG(fmt::format("CurrentObjAppendNoLock: Completed processing dictionary file {} -> object {} (offset: {}, size:...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `push_back`

```

        result.persist_keys_.push_back(ObjAddr::KeyEmpty);
        result.obj_addr_ = obj_addr;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## R

### `Range`

```
    range_end = (range_end + ObjAlignment - 1) & ~(ObjAlignment - 1);
    Range orig_range(object_addr.part_offset_, range_end);
    Range range(orig_...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ReadBufAdv`

```
//
// ObjAddr ObjAddr::ReadBufAdv(const char *&buf) {
//     ObjAddr ret;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Release`

```
    } else {
        std::shared_ptr<ObjStat> obj_stat = object_stats_->Release(obj_addr.obj_key_);
        if (obj_stat != nullptr) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Remote`

```
    } else {
        UnrecoverableError("Remote storage is not supported yet.");
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `RemovePrefix`

```

    std::string local_path = RemovePrefix(file_path);
    if (local_path.empty()) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `range`

```
    }
    size_t range_end = object_addr.part_offset_ + object_addr.part_size_;
    range_end = (range_end + ObjAlignment - 1) & ~(ObjAlignment - 1);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `range_end`

```
    }
    size_t range_end = object_addr.part_offset_ + object_addr.part_size_;
    range_end = (range_end + ObjAlignment - 1) & ~(ObjAlignment - 1);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `read`

```
    }
    std::string read_path_empty = GetObjPath(ObjAddr::KeyEmpty);
    VirtualStore::Truncate(read_path_empty, 0);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `read_path`

```
    }
    std::string read_path_empty = GetObjPath(ObjAddr::KeyEmpty);
    VirtualStore::Truncate(read_path_empty, 0);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `read_path_empty`

```
    }
    std::string read_path_empty = GetObjPath(ObjAddr::KeyEmpty);
    VirtualStore::Truncate(read_path_empty, 0);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `recursive_directory_iterator`

```
//     const fs::path path(path_str);
//     for (const auto &entry : fs::recursive_directory_iterator(path)) {
//         if (fs::is_regular_file(ent...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ref`

```
    current_object_parts_ = 0;
    current_object_ref_count_ = 0;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ref_count_`

```
    current_object_parts_ = 0;
    current_object_ref_count_ = 0;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `remaining`

```
    }
    // Write any remaining bytes from the last read
    if (srcFile.gcount() > 0) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `remove`

```
        ObjAddr obj_addr(ObjAddr::KeyEmpty, 0, 0);
        fs::remove(tmp_file_path, ec); // This may cause the issue
        if (ec) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `rename`

```
        dst_fp.append(obj_key);
        fs::rename(src_fp, dst_fp, ec);
        if (ec) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `result`

```
PersistWriteResult PersistenceManager::Persist(const std::string &file_path, const std::string &tmp_file_path, bool try_compose) {
    PersistWriteRes...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ret`

```
    obj["part_size"] = part_size_;
    return obj;
}
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `return`

```
    obj["part_size"] = part_size_;
    return obj;
}
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## S

### `SaveLocalPath`

```
//
// void PersistenceManager::SaveLocalPath(const std::string &file_path, const ObjAddr &object_addr) { AddObjAddrToKVStore(file_path, object_addr); ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `SaveObjStat`

```
//
// void PersistenceManager::SaveObjStat(const std::string &obj_key, const std::shared_ptr<ObjStat> &obj_stat) {
//     std::lock_guard<std::mutex> ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Seek`

```
    std::unique_ptr<KVIterator> iter = kv_instance->GetIterator();
    iter->Seek(pm_object_prefix);
    for (; iter->Valid() && iter->Key().starts_wi...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Serialize`

```

nlohmann::json ObjAddr::Serialize() const {
    nlohmann::json obj;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `SetKvStore`

```

void PersistenceManager::SetKvStore(KVStore *kv_store) {
    kv_store_ = kv_store;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Status`

```
    PersistWriteResult result;
    Status status;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Storage`

```

PersistenceManager::PersistenceManager(Storage *storage,
                                       const std::string &workspace,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `seekp`

```
    {
        dstFile.seekp(0, std::ios::end);
        size_t current_size = dstFile.tellp();
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `serialize`

```

import serialize;
import global_resource_usage;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `shared_ptr`

```
        }
        std::shared_ptr<ObjStat> obj_stat = object_stats_->GetNoCount(obj_addr.obj_key_);
        if (obj_stat == nullptr) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `simdjson`

```
void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
    simdjson::parser parser;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `size`

```
namespace infinity {
constexpr size_t BUFFER_SIZE = 1024 * 1024; // 1 MB

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `size_t`

```
namespace infinity {
constexpr size_t BUFFER_SIZE = 1024 * 1024; // 1 MB

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `sizeof`

```

// size_t ObjAddr::GetSizeInBytes() const { return sizeof(int32_t) + obj_key_.size() + sizeof(size_t) + sizeof(size_t); }
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `source`

```
import serialize;
import global_resource_usage;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `src_fp`

```
    std::error_code ec;
    fs::path src_fp = tmp_file_path;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `src_size`

```

    size_t src_size = fs::file_size(src_fp, ec);
    if (ec) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `start_`

```
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WARN(fmt::format("CleanupNoLock delete [{}, {}) mo...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `starts_with`

```
    iter->Seek(pm_object_prefix);
    for (; iter->Valid() && iter->Key().starts_with(pm_object_prefix); iter->Next()) {
        std::string local_pat...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `static_cast`

```
    LOG_INFO(fmt::format("PersistenceManager::CheckValid part 1: {} ms, part2: {} ms",
                         static_cast<TimeDurationType>(part2_be...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `status`

```
    PersistWriteResult result;
    Status status;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `storage`

```

PersistenceManager::PersistenceManager(Storage *storage,
                                       const std::string &workspace,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `storage_`

```
                                       bool local_storage)
    : storage_(storage), workspace_(workspace), local_data_dir_(data_dir), object_size_limi...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `store`

```
import :infinity_exception;
import :virtual_store;
import :logger;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `stored`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Failed to find file_path: {} stored object", local_path));
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `strerror`

```
    if (!dstFile.is_open()) {
        UnrecoverableError(fmt::format("Failed to open destination file {} {}", strerror(errno), dst_fp.string()));
    ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `string`

```

void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `string_view`

```

void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `substr`

```
    for (; iter->Valid() && iter->Key().starts_with(pm_object_prefix); iter->Next()) {
        std::string local_path = iter->Key().ToString().substr(...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `supported`

```
    } else {
        UnrecoverableError("Remote storage is not supported yet.");
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## T

### `TODO`

```

// TODO:
// - Upload the finalized object to object store in background.
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `This`

```
        ObjAddr obj_addr(ObjAddr::KeyEmpty, 0, 0);
        fs::remove(tmp_file_path, ec); // This may cause the issue
        if (ec) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `TimeDurationType`

```
void PersistenceManager::CheckValid() {
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chron...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `ToString`

```
    for (; iter->Valid() && iter->Key().starts_with(pm_object_prefix); iter->Next()) {
        std::string local_path = iter->Key().ToString().substr(...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Truncate`

```
    std::string read_path_empty = GetObjPath(ObjAddr::KeyEmpty);
    VirtualStore::Truncate(read_path_empty, 0);
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Try`

```
        } else if (orig_range.start_ == inst_it_prev->end_) {
            // Try merge with prev range
            range.start_ = inst_it_prev->start_...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `tellp`

```
        dstFile.seekp(0, std::ios::end);
        size_t current_size = dstFile.tellp();
        if (current_size < current_object_size_) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `than`

```
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WARN(fmt::format("CleanupNoLock delete [{}, {}) mo...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `times`

```
        if (inst_it_prev->Cover(orig_range)) {
            // Check duplication. Cleanup could delete a local file multiple times.
            LOG_WAR...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `tmp_file_path`

```

PersistWriteResult PersistenceManager::Persist(const std::string &file_path, const std::string &tmp_file_path, bool try_compose) {
    PersistWriteRe...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `to_string`

```

std::string PersistenceManager::ObjCreate() { return UUID().to_string(); }

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `total_size`

```
// std::tuple<size_t, Status> PersistenceManager::GetDirectorySize(const std::string &path_str) {
//     size_t total_size = 0;
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `true`

```

    CleanupNoLock(obj_addr, result.persist_keys_, result.drop_from_remote_keys_, true);
    LOG_TRACE(fmt::format("Deleted mapping from local path {}...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `try_compose`

```

PersistWriteResult PersistenceManager::Persist(const std::string &file_path, const std::string &tmp_file_path, bool try_compose) {
    PersistWriteRe...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `tuple`

```

// std::tuple<size_t, Status> PersistenceManager::GetDirectorySize(const std::string &path_str) {
//     size_t total_size = 0;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## U

### `UUID`

```

std::string PersistenceManager::ObjCreate() { return UUID().to_string(); }

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `UnrecoverableError`

```
    } else {
        UnrecoverableError("Remote storage is not supported yet.");
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Upload`

```
// TODO:
// - Upload the finalized object to object store in background.
PersistWriteResult PersistenceManager::CurrentObjFinalize(bool validate) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `u32`

```
            }
            const u32 compose_format = 1;
            outFile.write((char *)&compose_format, sizeof(u32));
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `unique_ptr`

```
    size_t prefix_len = pm_object_prefix.size();
    std::unique_ptr<KVInstance> kv_instance = kv_store_->GetInstance();
    std::unique_ptr<KVIterato...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `unknown`

```
        } else {
            LOG_WARN(fmt::format("PutObjCache object {} unknown ref count", obj_addr.obj_key_));
        }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `unordered_map`

```

std::unordered_map<std::string, std::shared_ptr<ObjStat>> PersistenceManager::GetAllObjects() const { return object_stats_->GetAllObjects(); }

```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `using`

```
void PersistenceManager::CheckValid() {
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto part1_begin = std::chron...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `uuid`

```
import :persistence_manager;
import :uuid;
import :infinity_exception;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## V

### `Valid`

```
    if (validate) {
        CheckValid();
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Value`

```
        ObjAddr obj_addr;
        obj_addr.Deserialize(iter->Value().ToString());
        if (obj_addr.obj_key_ == ObjAddr::KeyEmpty) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `VirtualStore`

```

    if (!VirtualStore::Exists(workspace_)) {
        VirtualStore::MakeDirectory(workspace_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `validate`

```
// - Upload the finalized object to object store in background.
PersistWriteResult PersistenceManager::CurrentObjFinalize(bool validate) {
    Persist...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `value`

```
    // If it exists, we will delete the object later after we persist the local path to new object.
    std::string pm_fp_value{};
    kv_store_->Get(...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `vector`

```

void PersistenceManager::CurrentObjFinalizeNoLock(std::vector<std::string> &persist_keys) {
    if (current_object_size_ > 0) {
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `version`

```
        if (current_object_parts_ > 1) {
            // Add footer to composed object -- format version 1
            fs::path dst_fp = workspace_;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;
import :logger;
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `void`

```

void ObjAddr::Deserialize(std::string_view obj_str) {
    simdjson::padded_string obj_json(obj_str);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `Write`

```
//
// void ObjAddr::WriteBufAdv(char *&buf) const {
//     ::infinity::WriteBufAdv(buf, obj_key_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `WriteBufAdv`

```
//
// void ObjAddr::WriteBufAdv(char *&buf) const {
//     ::infinity::WriteBufAdv(buf, obj_key_);
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `while`

```
    char buffer[BUFFER_SIZE];
    while (srcFile.read(buffer, BUFFER_SIZE)) {
        dstFile.write(buffer, srcFile.gcount());
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `will`

```
    // Check if the object for local path exists in the KV.
    // If it exists, we will delete the object later after we persist the local path to ne...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `workspace`

```
PersistenceManager::PersistenceManager(Storage *storage,
                                       const std::string &workspace,
                        ...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `workspace_`

```
                                       bool local_storage)
    : storage_(storage), workspace_(workspace), local_data_dir_(data_dir), object_size_limi...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `write`

```
            const u32 compose_format = 1;
            outFile.write((char *)&compose_format, sizeof(u32));
            outFile.close();
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `yet`

```
    } else {
        UnrecoverableError("Remote storage is not supported yet.");
    }
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


## Z

### `zero_padding`

```
        if (current_size < current_object_size_) {
            std::vector<char> zero_padding(current_object_size_ - current_size, 0);
            dst...
```

[↑ Back to docs](persistence_manager_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
