# Keywords Index: obj_stat_accessor.cppm.deprecated

**Source:** `src/storage/persistence/obj_stat_accessor.cppm.deprecated`
**Total Keywords:** 182

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `Add`

```
//
//     // Add new object to cache.
//     // the object[key] is not in obj_map, add key->obj_stat mapping. called by checkpoint.
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `AddObjStatToKVStore`

```
protected:
    void AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat);

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `add`

```
//     // Add new object to cache.
//     // the object[key] is not in obj_map, add key->obj_stat mapping. called by checkpoint.
//     void PutNew(co...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `bool`

```
//     // called when object file is closed, return true if object[key] exists and ref count -> 0
//     std::pair<bool, ObjStat *> Release(const std:...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `CheckValid`

```

    virtual void CheckValid(size_t current_object_size) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `cache`

```
//
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `called`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `checkpoint`

```
//     // Add new object to cache.
//     // the object[key] is not in obj_map, add key->obj_stat mapping. called by checkpoint.
//     void PutNew(co...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `class`

```

class KVInstance;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `cleaned`

```
//     // Invalidate object[key]
//     // called when the object[key] should be cleaned up in remote storage. remove mapping and return the obj_stat ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `cleanuped`

```
//     // Recover old object
//     // the object[key] must in obj_map, and must in cleanuped_list. called when download cleanuped object from remote ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `cleanuped_list`

```
//     // Recover old object
//     // the object[key] must in obj_map, and must in cleanuped_list. called when download cleanuped object from remote ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `cleanuped_list_`

```
//     LRUList using_list_{};
//     LRUList cleanuped_list_{};
// };
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `closed`

```
//     // Release object[key], decrease ref count by 1, if ref count 1 -> 0, move from using_list to lru_list
//     // called when object file is clo...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `compat`

```
import std;
import std.compat;
import third_party;
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `const`

```
//     // called when read object from local cache, ref count by 1, if ref count 0 -> 1, move from lru_list to using_list
//     ObjStat *Get(const st...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `count`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `current_object_size`

```

    virtual void CheckValid(size_t current_object_size) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## D

### `Deserialize`

```
    //
    // virtual void Deserialize(std::string_view obj_str) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `decrease`

```
//
//     // Release object[key], decrease ref count by 1, if ref count 1 -> 0, move from using_list to lru_list
//     // called when object file is ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `default`

```
public:
    virtual ~ObjectStatAccessorBase() = default;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `disk`

```
//     // Envict old object
//     // move the last object in lru_list to cleanuped_list. called when disk used over limit, return nullptr if lru_list...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `disk_capacity_limit`

```
// public:
//     ObjectStatAccessor_ObjectStorage(size_t disk_capacity_limit);
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `disk_capacity_limit_`

```
// private:
//     const size_t disk_capacity_limit_{};
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `disk_used`

```
//
//     size_t disk_used() const { return disk_used_; }
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `disk_used_`

```
//
//     size_t disk_used() const { return disk_used_; }
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `download`

```
//     // Recover old object
//     // the object[key] must in obj_map, and must in cleanuped_list. called when download cleanuped object from remote ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `drop_keys`

```

    virtual std::optional<ObjStat> Release(const std::string &key, std::vector<std::string> &drop_keys) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## E

### `Envict`

```
//
//     // Envict old object
//     // move the last object in lru_list to cleanuped_list. called when disk used over limit, return nullptr if lru_l...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `EnvictLast`

```
//     // move the last object in lru_list to cleanuped_list. called when disk used over limit, return nullptr if lru_list is empty
//     LRUListEntr...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `EnvictNoLock`

```
// private:
//     bool EnvictNoLock(std::vector<std::string> &drop_keys);
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `empty`

```
//     // Envict old object
//     // move the last object in lru_list to cleanuped_list. called when disk used over limit, return nullptr if lru_list...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `encapsulated`

```

// // envict and recover is encapsulated
// export class ObjectStatAccessor_ObjectStorage : public ObjectStatAccessorBase {
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `envict`

```

// // envict and recover is encapsulated
// export class ObjectStatAccessor_ObjectStorage : public ObjectStatAccessorBase {
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `exists`

```
//     // Release object[key], decrease ref count by 1, if ref count 1 -> 0, move from using_list to lru_list
//     // called when object file is clo...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `export`

```

export module infinity_core:obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `from`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## G

### `Get`

```
//
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `GetAllObjects`

```

    virtual std::unordered_map<std::string, ObjStat> GetAllObjects() const = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `GetNoCount`

```
//     // Get stat of object[key], and not update lru and ref count
//     ObjStat *GetNoCount(const std::string &key);
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `Invalidate`

```
//
//     // Invalidate object[key]
//     // called when the object[key] should be cleaned up in remote storage. remove mapping and return the obj_st...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `import`

```

import :obj_status;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `infinity`

```

export module infinity_core:obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `infinity_core`

```

export module infinity_core:obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `iterator`

```
//     using LRUList = std::list<LRUListEntry>;
//     using LRUListIter = LRUList::iterator;
//     using LRUMap = std::unordered_map<std::string, LR...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## J

### `json`

```

    // virtual nlohmann::json Serialize() = 0;
    //
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `KVInstance`

```

class KVInstance;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `key`

```
// struct LRUListEntry {
//     LRUListEntry(std::string key, ObjStat obj_stat) : key_(std::move(key)), obj_stat_(std::move(obj_stat)) {}
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `key_`

```
// struct LRUListEntry {
//     LRUListEntry(std::string key, ObjStat obj_stat) : key_(std::move(key)), obj_stat_(std::move(obj_stat)) {}
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `kv_instance`

```

    virtual void Deserialize(KVInstance *kv_instance) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `LRUList`

```

// struct LRUListEntry {
//     LRUListEntry(std::string key, ObjStat obj_stat) : key_(std::move(key)), obj_stat_(std::move(obj_stat)) {}
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `LRUListEntry`

```

// struct LRUListEntry {
//     LRUListEntry(std::string key, ObjStat obj_stat) : key_(std::move(key)), obj_stat_(std::move(obj_stat)) {}
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `LRUListIter`

```
//     using LRUList = std::list<LRUListEntry>;
//     using LRUListIter = LRUList::iterator;
//     using LRUMap = std::unordered_map<std::string, LR...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `LRUMap`

```
//     using LRUListIter = LRUList::iterator;
//     using LRUMap = std::unordered_map<std::string, LRUListIter>;
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `last`

```
//     // Envict old object
//     // move the last object in lru_list to cleanuped_list. called when disk used over limit, return nullptr if lru_list...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `list`

```
// class ObjectStatMap {
//     using LRUList = std::list<LRUListEntry>;
//     using LRUListIter = LRUList::iterator;
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `local`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `lru`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `lru_list`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `lru_list_`

```
//     LRUMap obj_map_{};
//     LRUList lru_list_{};
//     LRUList using_list_{};
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## M

### `mapping`

```
//     // Add new object to cache.
//     // the object[key] is not in obj_map, add key->obj_stat mapping. called by checkpoint.
//     void PutNew(co...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `module`

```

export module infinity_core:obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `move`

```
// struct LRUListEntry {
//     LRUListEntry(std::string key, ObjStat obj_stat) : key_(std::move(key)), obj_stat_(std::move(obj_stat)) {}
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `must`

```
//     // Recover old object
//     // the object[key] must in obj_map, and must in cleanuped_list. called when download cleanuped object from remote ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `mutable`

```
private:
    mutable std::mutex mutex_{}; // protect obj_map_
    std::unordered_map<std::string, ObjStat> obj_map_{};
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `mutex`

```
private:
    mutable std::mutex mutex_{}; // protect obj_map_
    std::unordered_map<std::string, ObjStat> obj_map_{};
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `mutex_`

```
private:
    mutable std::mutex mutex_{}; // protect obj_map_
    std::unordered_map<std::string, ObjStat> obj_map_{};
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `new`

```
//
//     // Add new object to cache.
//     // the object[key] is not in obj_map, add key->obj_stat mapping. called by checkpoint.
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `nlohmann`

```

    // virtual nlohmann::json Serialize() = 0;
    //
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `nullptr`

```
//
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## O

### `ObjStat`

```
// struct LRUListEntry {
//     LRUListEntry(std::string key, ObjStat obj_stat) : key_(std::move(key)), obj_stat_(std::move(obj_stat)) {}
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `ObjectStatAccessorBase`

```

export class ObjectStatAccessorBase {
public:
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `ObjectStatAccessor_LocalStorage`

```

export class ObjectStatAccessor_LocalStorage : public ObjectStatAccessorBase {
public:
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `ObjectStatAccessor_ObjectStorage`

```
// // envict and recover is encapsulated
// export class ObjectStatAccessor_ObjectStorage : public ObjectStatAccessorBase {
// public:
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `ObjectStatMap`

```

// class ObjectStatMap {
//     using LRUList = std::list<LRUListEntry>;
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `obj_map`

```
//     // Add new object to cache.
//     // the object[key] is not in obj_map, add key->obj_stat mapping. called by checkpoint.
//     void PutNew(co...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `obj_map_`

```
//
//     const LRUMap &obj_map() const { return obj_map_; }
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `obj_stat`

```

export module infinity_core:obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `obj_stat_`

```

export module infinity_core:obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `obj_stat_accessor`

```

export module infinity_core:obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `obj_status`

```

import :obj_status;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `obj_str`

```
    //
    // virtual void Deserialize(std::string_view obj_str) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `object`

```
//
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `old`

```
//
//     // Recover old object
//     // the object[key] must in obj_map, and must in cleanuped_list. called when download cleanuped object from remo...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `optional`

```
//     // called when the object[key] should be cleaned up in remote storage. remove mapping and return the obj_stat if exists
//     std::optional<Ob...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `over`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `override`

```
public:
    ~ObjectStatAccessor_LocalStorage() override;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## P

### `PutNew`

```
//     // the object[key] is not in obj_map, add key->obj_stat mapping. called by checkpoint.
//     void PutNew(const std::string &key, ObjStat obj_s...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `PutNoCount`

```

    virtual void PutNoCount(const std::string &key, ObjStat obj_stat) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `pair`

```
//     // called when object file is closed, return true if object[key] exists and ref count -> 0
//     std::pair<bool, ObjStat *> Release(const std:...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `private`

```
//
// private:
//     LRUMap obj_map_{};
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `protect`

```

protected:
    void AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat);
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `protected`

```

protected:
    void AddObjStatToKVStore(const std::string &key, const ObjStat &obj_stat);
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `public`

```
//
// public:
//     ~ObjectStatMap();
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## R

### `Recover`

```
//
//     // Recover old object
//     // the object[key] must in obj_map, and must in cleanuped_list. called when download cleanuped object from remo...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `Release`

```
//
//     // Release object[key], decrease ref count by 1, if ref count 1 -> 0, move from using_list to lru_list
//     // called when object file is ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `RemoveObjStatFromKVStore`

```

    void RemoveObjStatFromKVStore(const std::string &key);
};
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `read`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `recover`

```

// // envict and recover is encapsulated
// export class ObjectStatAccessor_ObjectStorage : public ObjectStatAccessorBase {
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `ref`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `remote`

```
//     // Recover old object
//     // the object[key] must in obj_map, and must in cleanuped_list. called when download cleanuped object from remote ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `remove`

```
//     // Invalidate object[key]
//     // called when the object[key] should be cleaned up in remote storage. remove mapping and return the obj_stat ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `return`

```
//
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `Serialize`

```

    // virtual nlohmann::json Serialize() = 0;
    //
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `shared_mutex`

```
//
//     mutable std::shared_mutex mutex_{}; // protect obj_map_, disk_used_
//     ObjectStatMap obj_map_{};
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `should`

```
//     // Invalidate object[key]
//     // called when the object[key] should be cleaned up in remote storage. remove mapping and return the obj_stat ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `size_t`

```

    virtual void CheckValid(size_t current_object_size) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `stat`

```

export module infinity_core:obj_stat_accessor;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `std`

```

import std;
import std.compat;
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `storage`

```
//     // Recover old object
//     // the object[key] must in obj_map, and must in cleanuped_list. called when download cleanuped object from remote ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `string`

```
// struct LRUListEntry {
//     LRUListEntry(std::string key, ObjStat obj_stat) : key_(std::move(key)), obj_stat_(std::move(obj_stat)) {}
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `string_view`

```
    //
    // virtual void Deserialize(std::string_view obj_str) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `struct`

```

// struct LRUListEntry {
//     LRUListEntry(std::string key, ObjStat obj_stat) : key_(std::move(key)), obj_stat_(std::move(obj_stat)) {}
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `true`

```
//     // Release object[key], decrease ref count by 1, if ref count 1 -> 0, move from using_list to lru_list
//     // called when object file is clo...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `unordered_map`

```
//     using LRUListIter = LRUList::iterator;
//     using LRUMap = std::unordered_map<std::string, LRUListIter>;
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `update`

```
//
//     // Get stat of object[key], and not update lru and ref count
//     ObjStat *GetNoCount(const std::string &key);
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `used`

```
//     // Envict old object
//     // move the last object in lru_list to cleanuped_list. called when disk used over limit, return nullptr if lru_list...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `using`

```
// class ObjectStatMap {
//     using LRUList = std::list<LRUListEntry>;
//     using LRUListIter = LRUList::iterator;
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `using_list`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `using_list_`

```
//     LRUList lru_list_{};
//     LRUList using_list_{};
//     LRUList cleanuped_list_{};
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `vector`

```

    virtual std::optional<ObjStat> Release(const std::string &key, std::vector<std::string> &drop_keys) = 0;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `virtual`

```
public:
    virtual ~ObjectStatAccessorBase() = default;

```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `void`

```
//     // the object[key] is not in obj_map, add key->obj_stat mapping. called by checkpoint.
//     void PutNew(const std::string &key, ObjStat obj_s...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `when`

```
//     // Get stat of object[key], if not in cache, return nullptr
//     // called when read object from local cache, ref count by 1, if ref count 0 ...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](obj_stat_accessor_cppm_deprecated_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
