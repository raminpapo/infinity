# Keywords Index: obj_stat_accessor_impl.cpp

**Source:** `src/storage/persistence/obj_stat_accessor_impl.cpp`
**Total Keywords:** 173

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `AddObjStatToKVStore`

```
void ObjectStats::PutNew(const std::string &key, const std::shared_ptr<ObjStat> &obj_stat) {
    this->AddObjStatToKVStore(key, obj_stat);

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `added`

```
        obj_stat->cached_ = ObjCached::kCached;
        LOG_TRACE(fmt::format("Deserialize added object {}", obj_key));
        obj_map_.emplace(std::...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `already`

```
        obj_stat->ref_count_ = map_iter->second->ref_count_;
        LOG_DEBUG(fmt::format("PutNew: {} is already in object map", key));
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `auto`

```
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
        if (obj_stat->ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Can`

```
    if (map_iter == obj_map_.end()) {
        UnrecoverableError(fmt::format("Can't find object {}", key));
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `CheckValid`

```

void ObjectStats::CheckValid(size_t current_object_size) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `cached_`

```
    std::unique_lock<std::mutex> lock(mutex_);
    obj_stat->cached_ = ObjCached::kCached;
    obj_map_[key] = obj_stat;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `can`

```
    obj_stat->cached_ = ObjCached::kCached;
    this->AddObjStatToKVStore(key, obj_stat); // obj_stat->ref_count_ isn't update if key can be found in ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `const`

```
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
        if (obj_stat->ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `count`

```
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `current_object_size`

```

void ObjectStats::CheckValid(size_t current_object_size) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## D

### `Delete`

```
    }
    Status status = kv_store->Delete(KeyEncode::PMObjectStatKey(key), false);
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Deserialize`

```

void ObjectStats::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `emplace`

```
        LOG_TRACE(fmt::format("Deserialize added object {}", obj_key));
        obj_map_.emplace(std::move(obj_key), std::move(obj_stat));
        ite...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `end`

```
    auto map_iter = obj_map_.find(key);
    if (map_iter == obj_map_.end()) {
        UnrecoverableError(fmt::format("Can't find object {}", key));
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `erase`

```
    std::shared_ptr<ObjStat> obj_stat = std::move(iter->second);
    obj_map_.erase(iter);

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## F

### `false`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat->ToString(), false);
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `find`

```
    std::unique_lock<std::mutex> lock(mutex_);
    auto map_iter = obj_map_.find(key);
    if (map_iter == obj_map_.end()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `fmt`

```
        if (obj_stat->ref_count_ > 0) {
            LOG_WARN(fmt::format("ObjectStats {} still has ref count {}", key, obj_stat->ref_count_));
       ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `format`

```
        if (obj_stat->ref_count_ > 0) {
            LOG_WARN(fmt::format("ObjectStats {} still has ref count {}", key, obj_stat->ref_count_));
       ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `found`

```
    obj_stat->cached_ = ObjCached::kCached;
    this->AddObjStatToKVStore(key, obj_stat); // obj_stat->ref_count_ isn't update if key can be found in ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## G

### `Get`

```

std::shared_ptr<ObjStat> ObjectStats::Get(const std::string &key) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `GetAllObjects`

```

std::unordered_map<std::string, std::shared_ptr<ObjStat>> ObjectStats::GetAllObjects() const {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `GetIterator`

```

    auto iter = kv_instance->GetIterator();
    iter->Seek(obj_stat_prefix);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `GetNoCount`

```

std::shared_ptr<ObjStat> ObjectStats::GetNoCount(const std::string &key) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## H

### `has`

```
        if (obj_stat->ref_count_ > 0) {
            LOG_WARN(fmt::format("ObjectStats {} still has ref count {}", key, obj_stat->ref_count_));
       ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `InfinityContext`

```
    }
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    if (!pm) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Invalidate`

```

std::shared_ptr<ObjStat> ObjectStats::Invalidate(const std::string &key) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `import`

```

import :object_stats;
import :infinity_exception;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:object_stats.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `infinity_context`

```
import :status;
import :infinity_context;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:object_stats.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `infinity_exception`

```
import :object_stats;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `insert_or_assign`

```
    }
    obj_map_.insert_or_assign(key, std::move(obj_stat));
}
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `instance`

```

void ObjectStats::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `isn`

```
    obj_stat->cached_ = ObjCached::kCached;
    this->AddObjStatToKVStore(key, obj_stat); // obj_stat->ref_count_ isn't update if key can be found in ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `iter`

```
    std::unique_lock<std::mutex> lock(mutex_);
    auto map_iter = obj_map_.find(key);
    if (map_iter == obj_map_.end()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## K

### `KEY_EMPTY`

```
void ObjectStats::AddObjStatToKVStore(const std::string &key, const std::shared_ptr<ObjStat> &obj_stat) {
    if (key == "KEY_EMPTY") {
        return...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `KVInstance`

```

void ObjectStats::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `KVStore`

```
void ObjectStats::PutNew(const std::string &key, const std::shared_ptr<ObjStat> &obj_stat) {
    this->AddObjStatToKVStore(key, obj_stat);

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Key`

```
void ObjectStats::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
    size_t obj_stat...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `KeyEncode`

```
void ObjectStats::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
    size_t obj_stat...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `key`

```
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
        if (obj_stat->ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `kv_code`

```
import :storage;
import :kv_code;
import :status;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `kv_instance`

```

void ObjectStats::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `kv_store`

```
import :obj_status;
import :kv_store;
import :storage;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        obj_stat->ref_count_ = map_iter->second->ref_count_;
        LOG_DEBUG(fmt::format("PutNew: {} is already in object map", key));
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `LOG_TRACE`

```
        obj_stat->cached_ = ObjCached::kCached;
        LOG_TRACE(fmt::format("Deserialize added object {}", obj_key));
        obj_map_.emplace(std::...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `LOG_WARN`

```
        if (obj_stat->ref_count_ > 0) {
            LOG_WARN(fmt::format("ObjectStats {} still has ref count {}", key, obj_stat->ref_count_));
       ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `lock`

```
ObjectStats::~ObjectStats() {
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :obj_status;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## M

### `make_shared`

```
        std::string obj_value = iter->Value().ToString();
        std::shared_ptr<ObjStat> obj_stat = std::make_shared<ObjStat>();
        obj_stat->D...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `map`

```
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
        if (obj_stat->ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `map_iter`

```
    std::unique_lock<std::mutex> lock(mutex_);
    auto map_iter = obj_map_.find(key);
    if (map_iter == obj_map_.end()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `maybe_unused`

```
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `move`

```
    }
    obj_map_.insert_or_assign(key, std::move(obj_stat));
}
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `mutex`

```
ObjectStats::~ObjectStats() {
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `mutex_`

```
ObjectStats::~ObjectStats() {
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## N

### `Next`

```
        obj_map_.emplace(std::move(obj_key), std::move(obj_stat));
        iter->Next();
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Non`

```
    if (sum_ref_count != 0) {
        LOG_WARN(fmt::format("Non-zero reference count of object stats", sum_ref_count));
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `nullptr`

```
    if (map_iter == obj_map_.end()) {
        return nullptr;
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## O

### `ObjCached`

```
    std::unique_lock<std::mutex> lock(mutex_);
    obj_stat->cached_ = ObjCached::kCached;
    obj_map_[key] = obj_stat;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `ObjStat`

```

std::shared_ptr<ObjStat> ObjectStats::Get(const std::string &key) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `ObjectStats`

```

// ObjectStats
ObjectStats::~ObjectStats() {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `obj_key`

```
    std::unique_lock<std::mutex> lock(mutex_);
    for (auto &[obj_key, obj_stat] : obj_map_) {
        obj_stat->CheckValid(obj_key, current_object_s...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `obj_map_`

```
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
        if (obj_stat->ref_count_ > 0) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `obj_stat`

```
import :logger;
import :obj_status;
import :kv_store;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `obj_stat_prefix`

```
void ObjectStats::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
    size_t obj_stat...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `obj_stat_prefix_len`

```
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
    size_t obj_stat_prefix_len = obj_stat_prefix.size();

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `obj_status`

```
import :logger;
import :obj_status;
import :kv_store;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `obj_value`

```
        std::string obj_key = iter->Key().ToString().substr(obj_stat_prefix_len);
        std::string obj_value = iter->Value().ToString();
        st...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `object`

```

module infinity_core:object_stats.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `object_stats`

```

module infinity_core:object_stats.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## P

### `PMObjectStatKey`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat->ToString(), false);
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `PMObjectStatPrefix`

```
void ObjectStats::Deserialize(KVInstance *kv_instance) {
    const std::string &obj_stat_prefix = KeyEncode::PMObjectStatPrefix();
    size_t obj_stat...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `PersistenceManager`

```
    }
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    if (!pm) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Put`

```

void ObjectStats::PutNew(const std::string &key, const std::shared_ptr<ObjStat> &obj_stat) {
    this->AddObjStatToKVStore(key, obj_stat);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `PutNew`

```

void ObjectStats::PutNew(const std::string &key, const std::shared_ptr<ObjStat> &obj_stat) {
    this->AddObjStatToKVStore(key, obj_stat);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `PutNoCount`

```

void ObjectStats::PutNoCount(const std::string &key, std::shared_ptr<ObjStat> obj_stat) {
    obj_stat->cached_ = ObjCached::kCached;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `persistence_manager`

```
    }
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    if (!pm) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## R

### `Release`

```

std::shared_ptr<ObjStat> ObjectStats::Release(const std::string &key) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `RemoveObjStatFromKVStore`

```

    this->RemoveObjStatFromKVStore(key);
    return obj_stat;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `ref`

```
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `ref_count_`

```
    for (const auto &[key, obj_stat] : obj_map_) {
        if (obj_stat->ref_count_ > 0) {
            LOG_WARN(fmt::format("ObjectStats {} still has ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `reference`

```
    if (sum_ref_count != 0) {
        LOG_WARN(fmt::format("Non-zero reference count of object stats", sum_ref_count));
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `return`

```
    ++map_iter->second->ref_count_;
    return map_iter->second;
}
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Seek`

```
    auto iter = kv_instance->GetIterator();
    iter->Seek(obj_stat_prefix);
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Status`

```
    }
    Status status = kv_store->Put(KeyEncode::PMObjectStatKey(key), obj_stat->ToString(), false);
    if (!status.ok()) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `second`

```
    }
    ++map_iter->second->ref_count_;
    return map_iter->second;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<ObjStat> ObjectStats::Get(const std::string &key) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `size`

```
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `size_t`

```
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `starts_with`

```
    std::unique_lock<std::mutex> lock(mutex_);
    while (iter->Valid() && iter->Key().starts_with(obj_stat_prefix)) {
        std::string obj_key = i...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `stats`

```

module infinity_core:object_stats.impl;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `status`

```
import :logger;
import :obj_status;
import :kv_store;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `still`

```
        if (obj_stat->ref_count_ > 0) {
            LOG_WARN(fmt::format("ObjectStats {} still has ref count {}", key, obj_stat->ref_count_));
       ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `storage`

```
import :kv_store;
import :storage;
import :kv_code;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<ObjStat> ObjectStats::Get(const std::string &key) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `substr`

```
    while (iter->Valid() && iter->Key().starts_with(obj_stat_prefix)) {
        std::string obj_key = iter->Key().ToString().substr(obj_stat_prefix_le...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `sum_ref_count`

```
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
    for (const auto &[key, obj_stat] : obj_map_) {
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## T

### `ToString`

```
    while (iter->Valid() && iter->Key().starts_with(obj_stat_prefix)) {
        std::string obj_key = iter->Key().ToString().substr(obj_stat_prefix_le...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (map_iter == obj_map_.end()) {
        UnrecoverableError(fmt::format("Can't find object {}", key));
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `unique_lock`

```
ObjectStats::~ObjectStats() {
    std::unique_lock<std::mutex> lock(mutex_);
    [[maybe_unused]] size_t sum_ref_count = 0;
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `unordered_map`

```

std::unordered_map<std::string, std::shared_ptr<ObjStat>> ObjectStats::GetAllObjects() const {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `update`

```
    obj_stat->cached_ = ObjCached::kCached;
    this->AddObjStatToKVStore(key, obj_stat); // obj_stat->ref_count_ isn't update if key can be found in ...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## V

### `Valid`

```

void ObjectStats::CheckValid(size_t current_object_size) {
    std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Value`

```
        std::string obj_key = iter->Key().ToString().substr(obj_stat_prefix_len);
        std::string obj_value = iter->Value().ToString();
        st...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `void`

```

void ObjectStats::PutNew(const std::string &key, const std::shared_ptr<ObjStat> &obj_stat) {
    this->AddObjStatToKVStore(key, obj_stat);
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `while`

```
    std::unique_lock<std::mutex> lock(mutex_);
    while (iter->Valid() && iter->Key().starts_with(obj_stat_prefix)) {
        std::string obj_key = i...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


## Z

### `zero`

```
    if (sum_ref_count != 0) {
        LOG_WARN(fmt::format("Non-zero reference count of object stats", sum_ref_count));
    }
```

[↑ Back to docs](obj_stat_accessor_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
