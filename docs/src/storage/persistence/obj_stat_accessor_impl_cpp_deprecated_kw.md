# Keywords Index: obj_stat_accessor_impl.cpp.deprecated

**Source:** `src/storage/persistence/obj_stat_accessor_impl.cpp.deprecated`
**Total Keywords:** 247

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `AddObjStatToKVStore`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `added`

```
// void ObjectStatAccessor_LocalStorage::Deserialize(std::string_view obj_str) {
//     simdjson::padded_string obj_json(obj_str);
//     simdjson::pa...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `already`

```
//         map_iter->second->obj_stat_ = std::move(obj_stat);
//         LOG_DEBUG(fmt::format("PutNew: {} is already in object map", key));
//       ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `array`

```
//     json_obj["obj_stat_size"] = obj_map_.size();
//     json_obj["obj_stat_array"] = nlohmann::json::array();
//     for (auto &[obj_key, obj_stat]...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `auto`

```
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `begin`

```
//     if (obj_stat->ref_count_ == 0) {
//         using_list_.splice(using_list_.begin(), lru_list_, lru_iter);
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `bool`

```
//
// std::pair<bool, ObjStat *> ObjectStatMap::Release(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `break`

```
//         if (lru_entry == nullptr) {
//             break;
//         }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `CheckValid`

```

void ObjectStatAccessor_LocalStorage::CheckValid(size_t current_object_size) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `cached`

```
//     auto expect = ObjCached::kNotCached;
//     if (not obj_stat.cached_.compare_exchange_strong(expect, ObjCached::kCached)) {
//         Unrecove...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `cached_`

```
//     auto expect = ObjCached::kNotCached;
//     if (not obj_stat.cached_.compare_exchange_strong(expect, ObjCached::kCached)) {
//         Unrecove...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `can`

```
    obj_stat.cached_ = ObjCached::kCached;
    this->AddObjStatToKVStore(key, obj_stat); // obj_stat.ref_count_ isn't update if key can be found in ob...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `capacity`

```
//
// ObjectStatAccessor_ObjectStorage::ObjectStatAccessor_ObjectStorage(size_t disk_capacity_limit) : disk_capacity_limit_(disk_capacity_limit) {}
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `cleaned`

```
//     if (not obj_stat.cached_.compare_exchange_strong(expect, ObjCached::kCached)) {
//         UnrecoverableError(fmt::format("Recover object {} no...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `cleanuped_list_`

```
//     }
//     lru_list_.splice(lru_list_.begin(), cleanuped_list_, lru_iter);
//     auto expect = ObjCached::kNotCached;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `compare_exchange_strong`

```
//     auto expect = ObjCached::kNotCached;
//     if (not obj_stat.cached_.compare_exchange_strong(expect, ObjCached::kCached)) {
//         Unrecove...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `const`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `count`

```
// ObjectStatMap::~ObjectStatMap() {
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `current_object_size`

```

void ObjectStatAccessor_LocalStorage::CheckValid(size_t current_object_size) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## D

### `Delete`

```
    }
    Status status = kv_store->Delete(KeyEncode::PMObjectStatKey(key));
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Deserialize`

```
//
// void ObjectStatAccessor_LocalStorage::Deserialize(std::string_view obj_str) {
//     simdjson::padded_string obj_json(obj_str);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `default`

```
//
// ObjectStatAccessor_ObjectStorage::~ObjectStatAccessor_ObjectStorage() = default;
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `disk`

```
//
// ObjectStatAccessor_ObjectStorage::ObjectStatAccessor_ObjectStorage(size_t disk_capacity_limit) : disk_capacity_limit_(disk_capacity_limit) {}
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `disk_capacity_limit`

```
//
// ObjectStatAccessor_ObjectStorage::ObjectStatAccessor_ObjectStorage(size_t disk_capacity_limit) : disk_capacity_limit_(disk_capacity_limit) {}
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `disk_capacity_limit_`

```
//
// ObjectStatAccessor_ObjectStorage::ObjectStatAccessor_ObjectStorage(size_t disk_capacity_limit) : disk_capacity_limit_(disk_capacity_limit) {}
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `disk_used_`

```
//     }
//     if (disk_used_ < obj_stat->obj_size_) {
//         UnrecoverableError(fmt::format("Object {} size {} is larger than disk used {}", key...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `doc`

```
//     simdjson::parser parser;
//     simdjson::document doc = parser.iterate(obj_json);
//     std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `document`

```
//     simdjson::parser parser;
//     simdjson::document doc = parser.iterate(obj_json);
//     std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `downloading`

```
//     if (cached == ObjCached::kDownloading) {
//         UnrecoverableError(fmt::format("Invalidate object {} is downloading", key));
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `drop_keys`

```

std::optional<ObjStat> ObjectStatAccessor_LocalStorage::Release(const std::string &key, std::vector<std::string> &drop_keys) {
    std::unique_lock<s...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## E

### `Envict`

```
//
// LRUListEntry *ObjectStatMap::EnvictLast() {
//     if (lru_list_.empty()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `EnvictLast`

```
//
// LRUListEntry *ObjectStatMap::EnvictLast() {
//     if (lru_list_.empty()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `EnvictNoLock`

```
//     if (disk_used_ > disk_capacity_limit_) {
//         EnvictNoLock(drop_keys);
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `else`

```
//         lru_list_.erase(lru_iter);
//     } else {
//         cleanuped_list_.erase(lru_iter);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `emplace`

```
//     }
//     lru_list_.emplace_front(key, std::move(obj_stat));
//     obj_map_.emplace(key, lru_list_.begin());
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `emplace_back`

```
//         pair["obj_stat"] = obj_stat.Serialize();
//         json_obj["obj_stat_array"].emplace_back(pair);
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `emplace_front`

```
//     }
//     lru_list_.emplace_front(key, std::move(obj_stat));
//     obj_map_.emplace(key, lru_list_.begin());
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `emplace_hint`

```
    obj_stat.cached_ = ObjCached::kCached;
    obj_map_.emplace_hint(map_iter, key, std::move(obj_stat));
}
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `empty`

```
// LRUListEntry *ObjectStatMap::EnvictLast() {
//     if (lru_list_.empty()) {
//         return nullptr;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `end`

```
//     auto map_iter = obj_map_.find(key);
//     if (map_iter == obj_map_.end()) {
//         return nullptr;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `erase`

```
//     if (cached == ObjCached::kCached) {
//         lru_list_.erase(lru_iter);
//     } else {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `error`

```
//     // size_t len = 0;
//     // if (auto item = doc["obj_stat_size"]; item.error() == simdjson::SUCCESS) {
//     //     len = item.get<size_t>();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `expect`

```
//     lru_list_.splice(lru_list_.begin(), cleanuped_list_, lru_iter);
//     auto expect = ObjCached::kNotCached;
//     if (not obj_stat.cached_.com...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## F

### `false`

```
//     if (map_iter == obj_map_.end()) {
//         return {false, nullptr};
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `find`

```
// ObjStat *ObjectStatMap::Get(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
//     if (map_iter == obj_map_.end()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `fmt`

```
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
//             LOG_ERROR(fmt::format("ObjectStatMap {} still has ref count {}", lru_iter.key_, lru...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `format`

```
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
//             LOG_ERROR(fmt::format("ObjectStatMap {} still has ref count {}", lru_iter.key_, lru...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `found`

```
//     if (map_iter == obj_map_.end()) {
//         UnrecoverableError(fmt::format("Recover object {} not found", key));
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## G

### `Get`

```
//
// ObjStat *ObjectStatMap::Get(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `GetAllObjects`

```

std::unordered_map<std::string, ObjStat> ObjectStatAccessor_LocalStorage::GetAllObjects() const {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `GetIterator`

```

    auto iter = kv_instance->GetIterator();
    iter->Seek(obj_stat_prefix);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `GetNoCount`

```
//
// ObjStat *ObjectStatMap::GetNoCount(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `get`

```
//     // size_t len = 0;
//     // if (size_t len_json; doc["obj_stat_size"].get<size_t>(len_json) == simdjson::SUCCESS) {
//     //     len = len_js...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## H

### `has`

```
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
//             LOG_ERROR(fmt::format("ObjectStatMap {} still has ref count {}", lru_iter.key_, lru...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `has_value`

```
//     std::optional<ObjStat> obj_stat = obj_map_.Invalidate(key);
//     if (!obj_stat.has_value()) {
//         return std::nullopt;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `InfinityContext`

```
void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance()...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Invalidate`

```
//
// std::optional<ObjStat> ObjectStatMap::Invalidate(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `import`

```

import :obj_stat_accessor;
import :infinity_exception;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `infinity`

```

module infinity_core:obj_stat_accessor.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `infinity_context`

```
import :status;
import :infinity_context;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `infinity_core`

```

module infinity_core:obj_stat_accessor.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `infinity_exception`

```
import :obj_stat_accessor;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `insert_or_assign`

```
    }
    obj_map_.insert_or_assign(key, std::move(obj_stat));
}
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `instance`

```
void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance()...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `isn`

```
    obj_stat.cached_ = ObjCached::kCached;
    this->AddObjStatToKVStore(key, obj_stat); // obj_stat.ref_count_ isn't update if key can be found in ob...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `item`

```
//     // }
//     for (simdjson::array array = doc["obj_stat_array"]; auto item : array) {
//         std::string obj_key = item["obj_key"].get<std::...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `iter`

```
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `iterate`

```
//     simdjson::parser parser;
//     simdjson::document doc = parser.iterate(obj_json);
//     std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## J

### `json`

```

// nlohmann::json ObjectStatAccessor_LocalStorage::Serialize() {
//     std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `json_obj`

```
//     std::unique_lock<std::mutex> lock(mutex_);
//     nlohmann::json json_obj;
//     json_obj["obj_stat_size"] = obj_map_.size();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `KVInstance`

```

void ObjectStatAccessor_LocalStorage::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix()...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `KVStore`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Key`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat.ToString());
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `KeyEncode`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat.ToString());
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `key`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `key_`

```
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
//             LOG_ERROR(fmt::format("ObjectStatMap {} still has ref count {}", lru_iter.key_, lru...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `kv_code`

```
import :storage;
import :kv_code;
import :status;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `kv_instance`

```

void ObjectStatAccessor_LocalStorage::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix()...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `kv_store`

```
import :obj_status;
import :kv_store;
import :storage;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `LOG_DEBUG`

```
//         map_iter->second->obj_stat_ = std::move(obj_stat);
//         LOG_DEBUG(fmt::format("PutNew: {} is already in object map", key));
//       ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `LOG_ERROR`

```
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
//             LOG_ERROR(fmt::format("ObjectStatMap {} still has ref count {}", lru_iter.key_, lru...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `LOG_TRACE`

```
//         obj_map_.emplace(obj_key, std::move(obj_stat));
//         LOG_TRACE(fmt::format("Deserialize added object {}", obj_key));
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `LOG_WARN`

```
//     if (disk_used_ > disk_capacity_limit_) {
//         LOG_WARN(fmt::format("Envict disk used {} is larger than disk capacity limit {}", disk_used...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `LRUListEntry`

```
//
// LRUListEntry *ObjectStatMap::EnvictLast() {
//     if (lru_list_.empty()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `LRUListIter`

```
//     }
//     LRUListIter lru_iter = map_iter->second;
//     ObjStat *obj_stat = &lru_iter->obj_stat_;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `larger`

```
//     if (disk_used_ < obj_stat->obj_size_) {
//         UnrecoverableError(fmt::format("Object {} size {} is larger than disk used {}", key, obj_sta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `len`

```
//     std::unique_lock<std::mutex> lock(mutex_);
//     // size_t len = 0;
//     // if (size_t len_json; doc["obj_stat_size"].get<size_t>(len_json) ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `len_json`

```
//     // size_t len = 0;
//     // if (size_t len_json; doc["obj_stat_size"].get<size_t>(len_json) == simdjson::SUCCESS) {
//     //     len = len_js...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `load`

```
//     }
//     ObjCached cached = obj_stat.cached_.load();
//     if (cached == ObjCached::kDownloading) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `lock`

```
ObjectStatAccessor_LocalStorage::~ObjectStatAccessor_LocalStorage() {
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_r...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :obj_status;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `lru_entry`

```
//     while (disk_used_ > disk_capacity_limit_) {
//         LRUListEntry *lru_entry = obj_map_.EnvictLast();
//         if (lru_entry == nullptr) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `lru_iter`

```
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `lru_list_`

```
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## M

### `map`

```
// ObjStat *ObjectStatMap::Get(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
//     if (map_iter == obj_map_.end()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `map_iter`

```
// ObjStat *ObjectStatMap::Get(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
//     if (map_iter == obj_map_.end()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `maybe_unused`

```
// ObjectStatMap::~ObjectStatMap() {
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `module`

```

module;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `move`

```

void ObjectStatAccessorBase::RemoveObjStatFromKVStore(const std::string &key) {
    Storage *storage = InfinityContext::instance().storage();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `mutex`

```
ObjectStatAccessor_LocalStorage::~ObjectStatAccessor_LocalStorage() {
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_r...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `mutex_`

```
ObjectStatAccessor_LocalStorage::~ObjectStatAccessor_LocalStorage() {
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_r...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## N

### `Next`

```
        obj_map_.emplace(std::move(obj_key), std::move(obj_stat));
        iter->Next();
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `nlohmann`

```

// nlohmann::json ObjectStatAccessor_LocalStorage::Serialize() {
//     std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `nullopt`

```
//     if (map_iter == obj_map_.end()) {
//         return std::nullopt;
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `nullptr`

```
//     if (map_iter == obj_map_.end()) {
//         return nullptr;
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## O

### `ObjCached`

```
//     lru_list_.splice(lru_list_.begin(), cleanuped_list_, lru_iter);
//     auto expect = ObjCached::kNotCached;
//     if (not obj_stat.cached_.com...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `ObjStat`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Object`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `ObjectStatAccessor`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `ObjectStatAccessorBase`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `ObjectStatAccessor_LocalStorage`

```

// ObjectStatAccessor_LocalStorage

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `ObjectStatAccessor_ObjectStorage`

```

// // ObjectStatAccessor_ObjectStorage
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `ObjectStatMap`

```

// // ObjectStatMap
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_json`

```
// void ObjectStatAccessor_LocalStorage::Deserialize(std::string_view obj_str) {
//     simdjson::padded_string obj_json(obj_str);
//     simdjson::pa...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_key`

```
    std::unique_lock<std::mutex> lock(mutex_);
    for (auto &[obj_key, obj_stat] : obj_map_) {
        obj_stat.CheckValid(obj_key, current_object_si...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_map`

```
// ObjStat *ObjectStatMap::Get(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
//     if (map_iter == obj_map_.end()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_map_`

```
// ObjStat *ObjectStatMap::Get(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
//     if (map_iter == obj_map_.end()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_size_`

```
//     }
//     if (disk_used_ < obj_stat->obj_size_) {
//         UnrecoverableError(fmt::format("Object {} size {} is larger than disk used {}", key...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_stat`

```

module infinity_core:obj_stat_accessor.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_stat_`

```

module infinity_core:obj_stat_accessor.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_stat_accessor`

```

module infinity_core:obj_stat_accessor.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_stat_array`

```
//     json_obj["obj_stat_size"] = obj_map_.size();
//     json_obj["obj_stat_array"] = nlohmann::json::array();
//     for (auto &[obj_key, obj_stat]...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_stat_prefix`

```
void ObjectStatAccessor_LocalStorage::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_stat_prefix_len`

```
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
    size_t obj_stat_prefix_len = obj_stat_prefix.size();

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_stat_size`

```
//     nlohmann::json json_obj;
//     json_obj["obj_stat_size"] = obj_map_.size();
//     json_obj["obj_stat_array"] = nlohmann::json::array();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_status`

```
import :logger;
import :obj_status;
import :kv_store;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_str`

```
//
// void ObjectStatAccessor_LocalStorage::Deserialize(std::string_view obj_str) {
//     simdjson::padded_string obj_json(obj_str);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obj_value`

```
        std::string obj_key = iter->Key().ToString().substr(obj_stat_prefix_len);
        std::string obj_value = iter->Value().ToString();
        Ob...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `object`

```
//     if (obj_stat->ref_count_ <= 0) {
//         UnrecoverableError(fmt::format("Release object {} ref count is {}", key, obj_stat->ref_count_));
//...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `optional`

```
//
// std::optional<ObjStat> ObjectStatMap::Invalidate(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## P

### `PMObjectStatKey`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat.ToString());
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `PMObjectStatPrefix`

```
void ObjectStatAccessor_LocalStorage::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Put`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat.ToString());
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `PutNew`

```
//
// void ObjectStatMap::PutNew(const std::string &key, ObjStat obj_stat) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `PutNoCount`

```

void ObjectStatAccessor_LocalStorage::PutNoCount(const std::string &key, ObjStat obj_stat) {
    obj_stat.cached_ = ObjCached::kCached;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `padded_string`

```
// void ObjectStatAccessor_LocalStorage::Deserialize(std::string_view obj_str) {
//     simdjson::padded_string obj_json(obj_str);
//     simdjson::pa...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `pair`

```
//
// std::pair<bool, ObjStat *> ObjectStatMap::Release(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `parser`

```
//     simdjson::padded_string obj_json(obj_str);
//     simdjson::parser parser;
//     simdjson::document doc = parser.iterate(obj_json);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `prev`

```
//     }
//     LRUListIter lru_iter = std::prev(lru_list_.end());
//     ObjStat &obj_stat = lru_iter->obj_stat_;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `push_back`

```
//         }
//         drop_keys.push_back(lru_entry->key_);
//         disk_used_ -= lru_entry->obj_stat_.obj_size_;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## R

### `Recover`

```
//
// void ObjectStatMap::Recover(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Release`

```
//
// std::pair<bool, ObjStat *> ObjectStatMap::Release(const std::string &key) {
//     auto map_iter = obj_map_.find(key);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `RemoveObjStatFromKVStore`

```

void ObjectStatAccessorBase::RemoveObjStatFromKVStore(const std::string &key) {
    Storage *storage = InfinityContext::instance().storage();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `raw_json`

```
//         ObjStat obj_stat;
//         obj_stat.Deserialize(item["obj_stat"].raw_json());
//         obj_stat.cached_ = ObjCached::kCached;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `ref`

```
// ObjectStatMap::~ObjectStatMap() {
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `ref_count_`

```
//     for (const auto &lru_iter : lru_list_) {
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
//             LOG_ERROR(fmt::format("ObjectStatMa...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `release_ok`

```
//     std::unique_lock<std::shared_mutex> lock(mutex_);
//     auto [release_ok, obj_stat] = obj_map_.Release(key);
//     if (!release_ok) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `res`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `return`

```
    if (!storage) {
        return;
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## S

### `SUCCESS`

```
//     // size_t len = 0;
//     // if (size_t len_json; doc["obj_stat_size"].get<size_t>(len_json) == simdjson::SUCCESS) {
//     //     len = len_js...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Seek`

```
    auto iter = kv_instance->GetIterator();
    iter->Seek(obj_stat_prefix);
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Serialize`

```

// nlohmann::json ObjectStatAccessor_LocalStorage::Serialize() {
//     std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Status`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat.ToString());
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Storage`

```
void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance()...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `second`

```
//     }
//     LRUListIter lru_iter = map_iter->second;
//     ObjStat *obj_stat = &lru_iter->obj_stat_;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `shared_lock`

```
// std::optional<ObjStat> ObjectStatAccessor_ObjectStorage::GetNoCount(const std::string &key) {
//     std::shared_lock<std::shared_mutex> lock(mutex...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `shared_mutex`

```
// std::optional<ObjStat> ObjectStatAccessor_ObjectStorage::Get(const std::string &key) {
//     std::unique_lock<std::shared_mutex> lock(mutex_);
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `simdjson`

```
// void ObjectStatAccessor_LocalStorage::Deserialize(std::string_view obj_str) {
//     simdjson::padded_string obj_json(obj_str);
//     simdjson::pa...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `size`

```
// ObjectStatMap::~ObjectStatMap() {
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `size_t`

```
// ObjectStatMap::~ObjectStatMap() {
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `splice`

```
//     if (obj_stat->ref_count_ == 0) {
//         using_list_.splice(using_list_.begin(), lru_list_, lru_iter);
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `starts_with`

```
    std::unique_lock<std::mutex> lock(mutex_);
    while (iter->Valid() && iter->Key().starts_with(obj_stat_prefix)) {
        std::string obj_key = i...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `status`

```
import :logger;
import :obj_status;
import :kv_store;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `still`

```
//         if (lru_iter.obj_stat_.ref_count_ > 0) {
//             LOG_ERROR(fmt::format("ObjectStatMap {} still has ref count {}", lru_iter.key_, lru...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `storage`

```
import :kv_store;
import :storage;
import :kv_code;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `string`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `string_view`

```
//
// void ObjectStatAccessor_LocalStorage::Deserialize(std::string_view obj_str) {
//     simdjson::padded_string obj_json(obj_str);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `substr`

```
    while (iter->Valid() && iter->Key().starts_with(obj_stat_prefix)) {
        std::string obj_key = iter->Key().ToString().substr(obj_stat_prefix_le...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `sum_ref_count`

```
// ObjectStatMap::~ObjectStatMap() {
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## T

### `ToString`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat.ToString());
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `than`

```
//     if (disk_used_ < obj_stat->obj_size_) {
//         UnrecoverableError(fmt::format("Object {} size {} is larger than disk used {}", key, obj_sta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `true`

```
//     lru_list_.splice(lru_list_.begin(), using_list_, lru_iter);
//     return {true, obj_stat};
// }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `unique_lock`

```
ObjectStatAccessor_LocalStorage::~ObjectStatAccessor_LocalStorage() {
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_r...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `unordered_map`

```

std::unordered_map<std::string, ObjStat> ObjectStatAccessor_LocalStorage::GetAllObjects() const {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `update`

```
    obj_stat.cached_ = ObjCached::kCached;
    this->AddObjStatToKVStore(key, obj_stat); // obj_stat.ref_count_ isn't update if key can be found in ob...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `used`

```
// ObjectStatMap::~ObjectStatMap() {
//     [[maybe_unused]] size_t sum_ref_count = 0;
//     for (const auto &lru_iter : lru_list_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `using_list_`

```
//     if (obj_stat->ref_count_ == 0) {
//         using_list_.splice(using_list_.begin(), lru_list_, lru_iter);
//     }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## V

### `Valid`

```

void ObjectStatAccessor_LocalStorage::CheckValid(size_t current_object_size) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Value`

```
        std::string obj_key = iter->Key().ToString().substr(obj_stat_prefix_len);
        std::string obj_value = iter->Value().ToString();
        Ob...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `vector`

```

std::optional<ObjStat> ObjectStatAccessor_LocalStorage::Release(const std::string &key, std::vector<std::string> &drop_keys) {
    std::unique_lock<s...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `void`

```

void ObjectStatAccessorBase::AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat) {
    Storage *storage = InfinityContext::instance(...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `while`

```
    std::unique_lock<std::mutex> lock(mutex_);
    while (iter->Valid() && iter->Key().starts_with(obj_stat_prefix)) {
        std::string obj_key = i...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_deprecated_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
