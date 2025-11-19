# Keywords Index: result_cache_manager_impl.cpp

**Source:** `src/storage/result_cache_manager_impl.cpp`
**Total Keywords:** 185

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `AddCache`

```

bool CacheResultMap::AddCache(
    std::unique_ptr<CachedNodeBase> cached_node,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `AppendColumns`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `add_columns`

```

            std::vector<size_t> add_columns;
            for (size_t i = 0; i < new_output_names->size(); ++i) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `append`

```
            if (!updated_content) {
                LOG_WARN("Failed to append columns to cache content");
                old_content = std::move(*ne...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `auto`

```
    std::vector<std::unique_ptr<DataBlock>> data_blocks;
    for (const auto &block : data_blocks_) {
        data_blocks.push_back(block->Clone());
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `back`

```
    for (size_t idx : column_idxes) {
        result->column_names_->push_back((*(other.column_names_))[idx]);
    }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `begin`

```
    lru_list_.emplace_front(std::move(cached_node), cache_content);
    lru_map_.emplace_hint(mp_iter, cached_node_ptr, lru_list_.begin());
    return...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `block`

```
std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_blo...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `bool`

```
        const DataBlock &new_block = *other.data_blocks_[i];
        bool success = old_block.AppendColumns(new_block, column_idxes);
        if (!suc...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `CacheContent`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `CacheOutput`

```

std::optional<CacheOutput> ResultCacheManager::GetCache(const CachedNodeBase &cached_node) {
    std::shared_ptr<CacheContent> cache_content = cache_...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `CacheResultMap`

```

bool CacheResultMap::AddCache(
    std::unique_ptr<CachedNodeBase> cached_node,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `CachedNodeBase`

```
bool CacheResultMap::AddCache(
    std::unique_ptr<CachedNodeBase> cached_node,
    std::vector<std::unique_ptr<DataBlock>> data_blocks,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `CachedScanBase`

```
            case LogicalNodeType::kMatch: {
                const auto &cached_scan_base = static_cast<const CachedScanBase &>(cached_node_base);
    ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `ClearCache`

```

void CacheResultMap::ClearCache() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `Clone`

```
    }
    std::unique_ptr<CacheContent> result = Clone();
    for (size_t i = 0; i < result->data_blocks_.size(); ++i) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cache`

```

module infinity_core:result_cache_manager.impl;

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cache_content`

```
    if (mp_iter != lru_map_.end()) {
        CacheContent &old_content = *mp_iter->second->cache_content_;
        update_content_func(std::move(cache...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cache_content_`

```
    if (mp_iter != lru_map_.end()) {
        CacheContent &old_content = *mp_iter->second->cache_content_;
        update_content_func(std::move(cache...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cache_map_`

```
        };
    return cache_map_.AddCache(std::move(cached_node), std::move(data_blocks), update_content_func);
}
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cache_num_capacity`

```
    }
    if (lru_list_.size() >= cache_num_capacity_) {
        LRUEntry &envict_entry = lru_list_.back();
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cache_num_capacity_`

```
    }
    if (lru_list_.size() >= cache_num_capacity_) {
        LRUEntry &envict_entry = lru_list_.back();
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cached_node`

```
bool CacheResultMap::AddCache(
    std::unique_ptr<CachedNodeBase> cached_node,
    std::vector<std::unique_ptr<DataBlock>> data_blocks,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cached_node_`

```
        LRUEntry &envict_entry = lru_list_.back();
        size_t remove_n = lru_map_.erase(envict_entry.cached_node_.get());
        if (remove_n != ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cached_node_base`

```
size_t ResultCacheManager::DropTable(const std::string &schema_name, const std::string &table_name) {
    auto pred = [&](const CachedNodeBase &cached...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cached_node_ptr`

```
    }
    auto *cached_node_ptr = cached_node.get();
    auto cache_content = std::make_shared<CacheContent>(std::move(data_blocks), cached_node->outp...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `cached_scan_base`

```
import :result_cache_manager;
import :cached_scan_base;
import :infinity_exception;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `case`

```
        switch (cached_node_base.type()) {
            case LogicalNodeType::kMatch: {
                const auto &cached_scan_base = static_cast<cons...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `clear`

```
    std::lock_guard<std::mutex> lock(mtx_);
    lru_list_.clear();
    lru_map_.clear();
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `column_idxes`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `column_iter`

```
    for (const std::string &output_name : *output_names) {
        auto column_iter = std::find(cache_content->column_names_->begin(), cache_content->...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `column_map`

```

    std::vector<size_t> column_map;
    for (const std::string &output_name : *output_names) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `column_names_`

```
    for (size_t idx : column_idxes) {
        result->column_names_->push_back((*(other.column_names_))[idx]);
    }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `columns`

```

            std::vector<size_t> add_columns;
            for (size_t i = 0; i < new_output_names->size(); ++i) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `const`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `content`

```
    std::vector<std::unique_ptr<DataBlock>> data_blocks,
    const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::vector<std...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## D

### `DataBlock`

```
    for (size_t i = 0; i < result->data_blocks_.size(); ++i) {
        DataBlock &old_block = *result->data_blocks_[i];
        const DataBlock &new_b...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `DropIF`

```

size_t CacheResultMap::DropIF(std::function<bool(const CachedNodeBase &)> pred) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `DropTable`

```

size_t ResultCacheManager::DropTable(const std::string &schema_name, const std::string &table_name) {
    auto pred = [&](const CachedNodeBase &cache...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `data_blocks`

```
std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_blo...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `data_blocks_`

```
std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_blo...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                return false;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `else`

```
            ++removed;
        } else {
            ++mp_iter;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `emplace_front`

```
    auto cache_content = std::make_shared<CacheContent>(std::move(data_blocks), cached_node->output_names());
    lru_list_.emplace_front(std::move(ca...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `emplace_hint`

```
    lru_list_.emplace_front(std::move(cached_node), cache_content);
    lru_map_.emplace_hint(mp_iter, cached_node_ptr, lru_list_.begin());
    return...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `empty`

```
            }
            if (add_columns.empty()) {
                return;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `end`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `entry`

```
    if (lru_list_.size() >= cache_num_capacity_) {
        LRUEntry &envict_entry = lru_list_.back();
        size_t remove_n = lru_map_.erase(envict_...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `envict_entry`

```
    if (lru_list_.size() >= cache_num_capacity_) {
        LRUEntry &envict_entry = lru_list_.back();
        size_t remove_n = lru_map_.erase(envict_...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `erase`

```
        LRUEntry &envict_entry = lru_list_.back();
        size_t remove_n = lru_map_.erase(envict_entry.cached_node_.get());
        if (remove_n != ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## F

### `Failed`

```
        if (remove_n != 1) {
            UnrecoverableError("Failed to remove cache entry from lru_map_");
        }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `false`

```
        update_content_func(std::move(cached_node), old_content, std::move(data_blocks));
        return false;
    }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `find`

```
    std::lock_guard<std::mutex> lock(mtx_);
    auto mp_iter = lru_map_.find(cached_node.get());
    if (mp_iter != lru_map_.end()) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `from`

```
        if (remove_n != 1) {
            UnrecoverableError("Failed to remove cache entry from lru_map_");
        }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `function`

```
    std::vector<std::unique_ptr<DataBlock>> data_blocks,
    const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::vector<std...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## G

### `GetCache`

```

std::shared_ptr<CacheContent> CacheResultMap::GetCache(const CachedNodeBase &cached_node) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `get`

```
    std::lock_guard<std::mutex> lock(mtx_);
    auto mp_iter = lru_map_.find(cached_node.get());
    if (mp_iter != lru_map_.end()) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `idx`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `import`

```

import :result_cache_manager;
import :cached_scan_base;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:result_cache_manager.impl;

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:result_cache_manager.impl;

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `infinity_exception`

```
import :cached_scan_base;
import :infinity_exception;
import :logical_match;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `iter`

```
    std::lock_guard<std::mutex> lock(mtx_);
    auto mp_iter = lru_map_.find(cached_node.get());
    if (mp_iter != lru_map_.end()) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `LOG_INFO`

```
            } else {
                LOG_INFO("Success update cache content");
                old_content = std::move(*updated_content);
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `LOG_WARN`

```
            if (!updated_content) {
                LOG_WARN("Failed to append columns to cache content");
                old_content = std::move(*ne...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `LRUEntry`

```
    if (lru_list_.size() >= cache_num_capacity_) {
        LRUEntry &envict_entry = lru_list_.back();
        size_t remove_n = lru_map_.erase(envict_...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `LogicalNodeType`

```
        switch (cached_node_base.type()) {
            case LogicalNodeType::kMatch: {
                const auto &cached_scan_base = static_cast<cons...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `lock`

```
std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_blo...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `lock_guard`

```
    const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::vector<std::unique_ptr<DataBlock>>)> &update_content_func) {
    st...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `logger`

```
import :logical_node_type;
import :logger;

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `logical_match`

```
import :infinity_exception;
import :logical_match;
import :physical_match;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `logical_node_type`

```
import :physical_match;
import :logical_node_type;
import :logger;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `lru_list_`

```
    }
    if (lru_list_.size() >= cache_num_capacity_) {
        LRUEntry &envict_entry = lru_list_.back();
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `lru_map_`

```
    std::lock_guard<std::mutex> lock(mtx_);
    auto mp_iter = lru_map_.find(cached_node.get());
    if (mp_iter != lru_map_.end()) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## M

### `make_shared`

```
    auto *cached_node_ptr = cached_node.get();
    auto cache_content = std::make_shared<CacheContent>(std::move(data_blocks), cached_node->output_nam...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `make_unique`

```
    }
    return std::make_unique<CacheContent>(std::move(data_blocks), column_names_);
}
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `move`

```
    }
    return std::make_unique<CacheContent>(std::move(data_blocks), column_names_);
}
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `mp_iter`

```
    std::lock_guard<std::mutex> lock(mtx_);
    auto mp_iter = lru_map_.find(cached_node.get());
    if (mp_iter != lru_map_.end()) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `mtx_`

```
    const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::vector<std::unique_ptr<DataBlock>>)> &update_content_func) {
    st...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `mutex`

```
    const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::vector<std::unique_ptr<DataBlock>>)> &update_content_func) {
    st...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `new_block`

```
        DataBlock &old_block = *result->data_blocks_[i];
        const DataBlock &new_block = *other.data_blocks_[i];
        bool success = old_block...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `new_content`

```
        [](std::unique_ptr<CachedNodeBase> cached_node, CacheContent &old_content, std::vector<std::unique_ptr<DataBlock>> data_blocks) {
            ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `new_output_names`

```
            auto new_content = std::make_shared<CacheContent>(std::move(data_blocks), cached_node->output_names());
            std::shared_ptr<std::v...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `nullopt`

```
    if (!cache_content) {
        return std::nullopt;
    }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `nullptr`

```
    if (data_blocks_.size() != other.data_blocks_.size()) {
        return nullptr;
    }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `old_block`

```
    for (size_t i = 0; i < result->data_blocks_.size(); ++i) {
        DataBlock &old_block = *result->data_blocks_[i];
        const DataBlock &new_b...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `old_content`

```
    if (mp_iter != lru_map_.end()) {
        CacheContent &old_content = *mp_iter->second->cache_content_;
        update_content_func(std::move(cache...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `old_output_names`

```
            std::shared_ptr<std::vector<std::string>> new_output_names = new_content->column_names_;
            std::shared_ptr<std::vector<std::stri...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `optional`

```

std::optional<CacheOutput> ResultCacheManager::GetCache(const CachedNodeBase &cached_node) {
    std::shared_ptr<CacheContent> cache_content = cache_...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `other`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `output_name`

```
    auto *cached_node_ptr = cached_node.get();
    auto cache_content = std::make_shared<CacheContent>(std::move(data_blocks), cached_node->output_nam...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `output_names`

```
    auto *cached_node_ptr = cached_node.get();
    auto cache_content = std::make_shared<CacheContent>(std::move(data_blocks), cached_node->output_nam...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `physical_match`

```
import :logical_match;
import :physical_match;
import :logical_node_type;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `pop_back`

```
        }
        lru_list_.pop_back();
    }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `pred`

```

size_t CacheResultMap::DropIF(std::function<bool(const CachedNodeBase &)> pred) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `push_back`

```
    for (size_t idx : column_idxes) {
        result->column_names_->push_back((*(other.column_names_))[idx]);
    }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## R

### `ResetCacheNumCapacity`

```

void CacheResultMap::ResetCacheNumCapacity(size_t cache_num_capacity) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `ResultCacheManager`

```

bool ResultCacheManager::AddCache(std::unique_ptr<CachedNodeBase> cached_node, std::vector<std::unique_ptr<DataBlock>> data_blocks) {
    if (cached_...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `remove`

```
        LRUEntry &envict_entry = lru_list_.back();
        size_t remove_n = lru_map_.erase(envict_entry.cached_node_.get());
        if (remove_n != ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `remove_n`

```
        LRUEntry &envict_entry = lru_list_.back();
        size_t remove_n = lru_map_.erase(envict_entry.cached_node_.get());
        if (remove_n != ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `removed`

```
    std::lock_guard<std::mutex> lock(mtx_);
    size_t removed = 0;
    for (auto mp_iter = lru_map_.begin(); mp_iter != lru_map_.end();) {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `result`

```

module infinity_core:result_cache_manager.impl;

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `result_cache_manager`

```

module infinity_core:result_cache_manager.impl;

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `return`

```
    if (data_blocks_.size() != other.data_blocks_.size()) {
        return nullptr;
    }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `Success`

```
            } else {
                LOG_INFO("Success update cache content");
                old_content = std::move(*updated_content);
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `schema_name`

```

size_t ResultCacheManager::DropTable(const std::string &schema_name, const std::string &table_name) {
    auto pred = [&](const CachedNodeBase &cache...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `second`

```
    if (mp_iter != lru_map_.end()) {
        CacheContent &old_content = *mp_iter->second->cache_content_;
        update_content_func(std::move(cache...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<CacheContent> CacheResultMap::GetCache(const CachedNodeBase &cached_node) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `size`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `size_t`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `splice`

```
    auto iter = mp_iter->second;
    lru_list_.splice(lru_list_.begin(), lru_list_, iter);
    return iter->cache_content_;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `static_cast`

```
            case LogicalNodeType::kMatch: {
                const auto &cached_scan_base = static_cast<const CachedScanBase &>(cached_node_base);
    ...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `string`

```
            auto new_content = std::make_shared<CacheContent>(std::move(data_blocks), cached_node->output_names());
            std::shared_ptr<std::v...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `success`

```
        const DataBlock &new_block = *other.data_blocks_[i];
        bool success = old_block.AppendColumns(new_block, column_idxes);
        if (!suc...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `switch`

```
    auto pred = [&](const CachedNodeBase &cached_node_base) {
        switch (cached_node_base.type()) {
            case LogicalNodeType::kMatch: {
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## T

### `table_name`

```

size_t ResultCacheManager::DropTable(const std::string &schema_name, const std::string &table_name) {
    auto pred = [&](const CachedNodeBase &cache...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `true`

```
    lru_map_.emplace_hint(mp_iter, cached_node_ptr, lru_list_.begin());
    return true;
}
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `type`

```
import :physical_match;
import :logical_node_type;
import :logger;
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (remove_n != 1) {
            UnrecoverableError("Failed to remove cache entry from lru_map_");
        }
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `update`

```
    std::vector<std::unique_ptr<DataBlock>> data_blocks,
    const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::vector<std...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `update_content_func`

```
    std::vector<std::unique_ptr<DataBlock>> data_blocks,
    const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::vector<std...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `updated_content`

```
            }
            std::unique_ptr<CacheContent> updated_content = old_content.AppendColumns(*new_content, add_columns);
            if (!updat...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `vector`

```

std::unique_ptr<CacheContent> CacheContent::AppendColumns(const CacheContent &other, const std::vector<size_t> &column_idxes) const {
    if (data_bl...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `void`

```
    std::vector<std::unique_ptr<DataBlock>> data_blocks,
    const std::function<void(std::unique_ptr<CachedNodeBase>, CacheContent &, std::vector<std...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `while`

```
    cache_num_capacity_ = cache_num_capacity;
    while (lru_list_.size() > cache_num_capacity_) {
        LRUEntry &envict_entry = lru_list_.back();
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](result_cache_manager_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
