# Keywords Index: result_cache_manager.cppm

**Source:** `src/storage/result_cache_manager.cppm`
**Total Keywords:** 146

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `AddCache`

```

    bool AddCache(
        std::unique_ptr<CachedNodeBase> cached_node,
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `AppendColumns`

```

    std::unique_ptr<CacheContent> AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `bool`

```

        bool operator()(const CachedNodeBase *key1, const CachedNodeBase *key2) const { return key1->Eq(*key2); }
    };
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `CacheContent`

```

export struct CacheContent {
public:
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `CacheOutput`

```

export struct CacheOutput {
    std::shared_ptr<CacheContent> cache_content_;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `CacheResultMap`

```

class CacheResultMap {
public:
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `CachedLogicalMatchBaseEq`

```

    struct CachedLogicalMatchBaseEq {
        using is_transparent = std::true_type;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `CachedLogicalMatchBaseHash`

```
public:
    struct CachedLogicalMatchBaseHash {
        using is_transparent = std::true_type;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `CachedNodeBase`

```

        size_t operator()(const CachedNodeBase *key) const { return key->Hash(); }
    };
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `ClearCache`

```

    void ClearCache();

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `Clone`

```

    std::unique_ptr<CacheContent> Clone() const;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `cache_content_`

```
export struct CacheOutput {
    std::shared_ptr<CacheContent> cache_content_;
    std::vector<size_t> column_map_;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `cache_map_`

```
public:
    ResultCacheManager(size_t cache_num_capacity) : cache_map_(cache_num_capacity) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `cache_num_capacity`

```

    CacheResultMap(size_t cache_num_capacity) : cache_num_capacity_(cache_num_capacity) {}

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `cache_num_capacity_`

```

    CacheResultMap(size_t cache_num_capacity) : cache_num_capacity_(cache_num_capacity) {}

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `cache_num_used`

```

    size_t cache_num_used() {
        std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `cached_node`

```

import :cached_node_base;
import :data_block;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `cached_node_`

```

import :cached_node_base;
import :data_block;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `cached_node_base`

```

import :cached_node_base;
import :data_block;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `class`

```

class LogicalNode;
class PhysicalOperator;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `column_idxes`

```

    std::unique_ptr<CacheContent> AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `column_map_`

```
    std::shared_ptr<CacheContent> cache_content_;
    std::vector<size_t> column_map_;
};
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `column_names`

```
public:
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_b...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `column_names_`

```
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_blocks_(s...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `const`

```

    std::unique_ptr<CacheContent> AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## D

### `DataBlock`

```
public:
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_b...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("ResultCacheManager");
#endif
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `DropIF`

```

    size_t DropIF(std::function<bool(const CachedNodeBase &)> pred);

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `DropTable`

```

    size_t DropTable(const std::string &schema_name, const std::string &table_name);

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `data_block`

```
import :cached_node_base;
import :data_block;
import :logical_read_cache;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `data_blocks`

```
public:
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_b...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `data_blocks_`

```
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_blocks_(s...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("ResultCacheManager");
#endif
    }
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `export`

```

export module infinity_core:result_cache_manager;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `function`

```
        std::vector<std::unique_ptr<DataBlock>> data_blocks,
        const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::ve...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## G

### `GetCache`

```

    std::shared_ptr<CacheContent> GetCache(const CachedNodeBase &cached_node);

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ResultCacheManager");
#endif
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## H

### `Hash`

```
public:
    struct CachedLogicalMatchBaseHash {
        using is_transparent = std::true_type;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    ResultCacheManager(size_t cache_num_capacity) : cache_map_(cache_num_capacity) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCoun...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ResultCacheManager");
#endif
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `ifdef`

```
    ResultCacheManager(size_t cache_num_capacity) : cache_map_(cache_num_capacity) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCoun...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `import`

```

import :cached_node_base;
import :data_block;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `infinity`

```

export module infinity_core:result_cache_manager;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:result_cache_manager;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `is_transparent`

```
    struct CachedLogicalMatchBaseHash {
        using is_transparent = std::true_type;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `iterator`

```
    using LRUList = std::list<LRUEntry>;
    using LRUMap = std::unordered_map<CachedNodeBase *, LRUList::iterator, CachedLogicalMatchBaseHash, Cached...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `key`

```

        size_t operator()(const CachedNodeBase *key) const { return key->Hash(); }
    };
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `key1`

```

        bool operator()(const CachedNodeBase *key1, const CachedNodeBase *key2) const { return key1->Eq(*key2); }
    };
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `key2`

```

        bool operator()(const CachedNodeBase *key1, const CachedNodeBase *key2) const { return key1->Eq(*key2); }
    };
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `LRUEntry`

```
private:
    struct LRUEntry {
        std::unique_ptr<CachedNodeBase> cached_node_;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `LRUList`

```
    };
    using LRUList = std::list<LRUEntry>;
    using LRUMap = std::unordered_map<CachedNodeBase *, LRUList::iterator, CachedLogicalMatchBaseHash,...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `LRUMap`

```
    using LRUList = std::list<LRUEntry>;
    using LRUMap = std::unordered_map<CachedNodeBase *, LRUList::iterator, CachedLogicalMatchBaseHash, Cached...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `LogicalNode`

```

class LogicalNode;
class PhysicalOperator;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `list`

```
    };
    using LRUList = std::list<LRUEntry>;
    using LRUMap = std::unordered_map<CachedNodeBase *, LRUList::iterator, CachedLogicalMatchBaseHash,...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `lock`

```
import :cached_node_base;
import :data_block;
import :logical_read_cache;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `lock_guard`

```
    size_t cache_num_used() {
        std::lock_guard<std::mutex> lock(mtx_);
        return lru_map_.size();
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `logical_read_cache`

```
import :data_block;
import :logical_read_cache;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `lru_list_`

```
    size_t cache_num_capacity_;
    LRUList lru_list_;
    LRUMap lru_map_;
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `lru_map_`

```
        std::lock_guard<std::mutex> lock(mtx_);
        return lru_map_.size();
    }
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `module`

```

export module infinity_core:result_cache_manager;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `move`

```
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_blocks_(s...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `mtx_`

```
    size_t cache_num_used() {
        std::lock_guard<std::mutex> lock(mtx_);
        return lru_map_.size();
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `mutex`

```
    size_t cache_num_used() {
        std::lock_guard<std::mutex> lock(mtx_);
        return lru_map_.size();
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `operator`

```

        size_t operator()(const CachedNodeBase *key) const { return key->Hash(); }
    };
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `optional`

```

    std::optional<CacheOutput> GetCache(const CachedNodeBase &cached_node);

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `other`

```

    std::unique_ptr<CacheContent> AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## P

### `PhysicalOperator`

```
class LogicalNode;
class PhysicalOperator;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `pred`

```

    size_t DropIF(std::function<bool(const CachedNodeBase &)> pred);

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `private`

```

private:
    struct LRUEntry {
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `public`

```
export struct CacheContent {
public:
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> c...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## R

### `ResetCacheNumCapacity`

```

    void ResetCacheNumCapacity(size_t cache_num_capacity);

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `ResultCacheManager`

```

export class ResultCacheManager {
public:
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `result_cache_manager`

```

export module infinity_core:result_cache_manager;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `return`

```

        size_t operator()(const CachedNodeBase *key) const { return key->Hash(); }
    };
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `schema_name`

```

    size_t DropTable(const std::string &schema_name, const std::string &table_name);

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `shared_ptr`

```
public:
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_b...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `size`

```

    std::unique_ptr<CacheContent> AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `size_t`

```

    std::unique_ptr<CacheContent> AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `string`

```
public:
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_b...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `struct`

```

export struct CacheContent {
public:
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## T

### `table_name`

```

    size_t DropTable(const std::string &schema_name, const std::string &table_name);

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `true_type`

```
    struct CachedLogicalMatchBaseHash {
        using is_transparent = std::true_type;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `unique_ptr`

```
public:
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_b...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `unordered_map`

```
    using LRUList = std::list<LRUEntry>;
    using LRUMap = std::unordered_map<CachedNodeBase *, LRUList::iterator, CachedLogicalMatchBaseHash, Cached...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `update_content_func`

```
        std::vector<std::unique_ptr<DataBlock>> data_blocks,
        const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::ve...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `using`

```
    struct CachedLogicalMatchBaseHash {
        using is_transparent = std::true_type;

```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `vector`

```
public:
    CacheContent(std::vector<std::unique_ptr<DataBlock>> data_blocks, std::shared_ptr<std::vector<std::string>> column_names)
        : data_b...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `void`

```
        std::vector<std::unique_ptr<DataBlock>> data_blocks,
        const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::ve...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
