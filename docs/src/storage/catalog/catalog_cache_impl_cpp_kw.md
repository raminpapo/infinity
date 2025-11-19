# Keywords Index: catalog_cache_impl.cpp

**Source:** `src/storage/catalog/catalog_cache_impl.cpp`
**Total Keywords:** 253

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `AddDbCacheNolock`

```
    auto db_cache = std::make_shared<DbCache>(db_id, db_name, 0);
    Status status = this->AddDbCacheNolock(db_cache);
    if (!status.ok()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `AddNewDbCache`

```

void SystemCache::AddNewDbCache(const std::string &db_name, u64 db_id) {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `AddNewIndexCache`

```

void SystemCache::AddNewIndexCache(u64 db_id, u64 table_id, const std::string &index_name) {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `AddNewTableCache`

```

void DbCache::AddNewTableCacheNolock(u64 table_id, const std::string &table_name) {
    std::shared_ptr<TableCache> table_cache = std::make_shared<Ta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `AddNewTableCacheNolock`

```

void DbCache::AddNewTableCacheNolock(u64 table_id, const std::string &table_name) {
    std::shared_ptr<TableCache> table_cache = std::make_shared<Ta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `AddTableCacheNolock`

```

void DbCache::AddTableCacheNolock(const std::shared_ptr<TableCache> &table_cache) {
    auto [iter, insert_success] = table_cache_map_.emplace(table_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `AddTableIndexCacheNolock`

```

void TableCache::AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache) {
    auto [iter, insert_success] = index_cache_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Adding`

```
    }
    // LOG_TRACE(fmt::format("Adding db cache with id: {} and name: {}, name_map_size: {}, cache_map_size: {}",
    //                      db_c...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `AppendPrepareInfo`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `ApplySegmentIDs`

```

std::vector<SegmentID> TableCache::ApplySegmentIDsNolock(u64 segment_count) {
    std::vector<SegmentID> segment_ids;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `ApplySegmentIDsNolock`

```

std::vector<SegmentID> TableCache::ApplySegmentIDsNolock(u64 segment_count) {
    std::vector<SegmentID> segment_ids;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Attempt`

```
    if (row_count > MAX_BLOCK_CAPACITY or row_count == 0) {
        UnrecoverableError(fmt::format("Attempt to append row_count: {}", row_count));
   ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `add`

```
        if (unsealed_segment_cache_->row_count_ + row_count < DEFAULT_SEGMENT_CAPACITY) {
            // Don't need to add a new segment
            a...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `all`

```
    if (unsealed_segment_cache_ == nullptr) {
        // Used when system is restarted and all segments are sealed.
        unsealed_segment_cache_ = ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `allocated`

```
        append_info->ranges_.emplace_back(RowID(next_segment_id_, 0), row_count);
        LOG_DEBUG(fmt::format("TableCache.PrepareAppendNolock alloca...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `already`

```
    if (!insert_success) {
        UnrecoverableError(fmt::format("Table index cache with id: {} already exists", table_index_cache->index_id_));
    ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `append`

```
    if (row_count > MAX_BLOCK_CAPACITY or row_count == 0) {
        UnrecoverableError(fmt::format("Attempt to append row_count: {}", row_count));
   ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `append_info`

```

    std::shared_ptr<AppendPrepareInfo> append_info = std::make_shared<AppendPrepareInfo>();
    append_info->transaction_id_ = txn_id;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `auto`

```
    const std::vector<std::pair<RowID, u64>> &ranges = append_info->ranges_;
    for (const auto &range : ranges) {
        commit_segment_id_ = range...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Can`

```
    if (db_cache == nullptr) {
        UnrecoverableError(fmt::format("Can't find database {} in cache", db_id));
    }
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `CommitAppendNolock`

```

void TableCache::CommitAppendNolock(const std::shared_ptr<AppendPrepareInfo> &append_info, TransactionID txn_id) {
    std::shared_ptr<AppendPrepareI...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `cache`

```

module infinity_core:catalog_cache.impl;

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `cache_iter`

```
    // LOG_TRACE(fmt::format("Dropping db cache with id: {} db_cache_size: {}, db_name_size: {}", db_id, db_cache_map_.size(), db_name_map_.size()));
...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `cache_map_size`

```
    }
    // LOG_TRACE(fmt::format("Adding db cache with id: {} and name: {}, name_map_size: {}, cache_map_size: {}",
    //                      db_c...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `cache_mtx_`

```
void SystemCache::AddNewDbCache(const std::string &db_name, u64 db_id) {
    std::unique_lock lock(cache_mtx_);
    auto db_cache = std::make_shared<D...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `capacity`

```
                UnrecoverableError(
                    fmt::format("Segment id: {} row count: {} exceed default capacity", commit_segment_id_, segmen...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `catalog_cache`

```

module infinity_core:catalog_cache.impl;

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `commit`

```
TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `commit_segment_id_`

```
TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `commit_segment_offset_`

```
    : prepare_segment_id_(unsealed_segment_id), prepare_segment_offset_(unsealed_segment_offset), commit_segment_id_(unsealed_segment_id),
      commi...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `const`

```

void TableCache::CommitAppendNolock(const std::shared_ptr<AppendPrepareInfo> &append_info, TransactionID txn_id) {
    std::shared_ptr<AppendPrepareI...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `count`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `create`

```

            // create a new segment
            unsealed_segment_cache_ = std::make_shared<SegmentCache>(next_segment_id_, second_row_count);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## D

### `DEFAULT_SEGMENT_CAPACITY`

```
    } else {
        if (unsealed_segment_cache_->row_count_ + row_count < DEFAULT_SEGMENT_CAPACITY) {
            // Don't need to add a new segment
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Database`

```
    if (table_cache == nullptr) {
        LOG_WARN(fmt::format("Database: {}, table: {} is already dropped", db_id, table_id));
        return;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `DbCache`

```

void DbCache::AddNewTableCacheNolock(u64 table_id, const std::string &table_name) {
    std::shared_ptr<TableCache> table_cache = std::make_shared<Ta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Don`

```
        if (unsealed_segment_cache_->row_count_ + row_count < DEFAULT_SEGMENT_CAPACITY) {
            // Don't need to add a new segment
            a...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `DropDbCache`

```

void SystemCache::DropDbCache(u64 db_id) {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `DropIndexCache`

```

void SystemCache::DropIndexCache(u64 db_id, u64 table_id, u64 index_id) {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `DropTableCache`

```

void DbCache::DropTableCacheNolock(u64 table_id) {
    auto iter = table_cache_map_.find(table_id);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `DropTableCacheNolock`

```

void DbCache::DropTableCacheNolock(u64 table_id) {
    auto iter = table_cache_map_.find(table_id);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `DropTableIndexCacheNolock`

```

void TableCache::DropTableIndexCacheNolock(u64 index_id) {
    auto iter = index_cache_map_.find(index_id);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Dropping`

```
    std::unique_lock lock(cache_mtx_);
    // LOG_TRACE(fmt::format("Dropping db cache with id: {} db_cache_size: {}, db_name_size: {}", db_id, db_cac...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `database`

```
    if (db_cache == nullptr) {
        UnrecoverableError(fmt::format("Can't find database {} in cache", db_id));
    }
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `db_cache`

```
    std::unique_lock lock(cache_mtx_);
    auto db_cache = std::make_shared<DbCache>(db_id, db_name, 0);
    Status status = this->AddDbCacheNolock(db...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `db_cache_map_`

```
    std::unique_lock lock(cache_mtx_);
    // LOG_TRACE(fmt::format("Dropping db cache with id: {} db_cache_size: {}, db_name_size: {}", db_id, db_cac...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `db_cache_size`

```
    std::unique_lock lock(cache_mtx_);
    // LOG_TRACE(fmt::format("Dropping db cache with id: {} db_cache_size: {}, db_name_size: {}", db_id, db_cac...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `db_id`

```

void SystemCache::AddNewDbCache(const std::string &db_name, u64 db_id) {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `db_iter`

```
DbCache *SystemCache::GetDbCacheNolock(u64 db_id) {
    auto db_iter = db_cache_map_.find(db_id);
    if (db_iter == db_cache_map_.end()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `db_name`

```

void SystemCache::AddNewDbCache(const std::string &db_name, u64 db_id) {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `db_name_map_`

```
    std::unique_lock lock(cache_mtx_);
    // LOG_TRACE(fmt::format("Dropping db cache with id: {} db_cache_size: {}, db_name_size: {}", db_id, db_cac...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `db_name_size`

```
    std::unique_lock lock(cache_mtx_);
    // LOG_TRACE(fmt::format("Dropping db cache with id: {} db_cache_size: {}, db_name_size: {}", db_id, db_cac...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `default`

```
import :catalog_cache;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `default_values`

```
import :catalog_cache;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `dropped`

```
    if (table_cache == nullptr) {
        LOG_WARN(fmt::format("Database: {}, table: {} is already dropped", db_id, table_id));
        return;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `else`

```
        ++next_segment_id_;
    } else {
        if (unsealed_segment_cache_->row_count_ + row_count < DEFAULT_SEGMENT_CAPACITY) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `emplace`

```

        append_info->ranges_.emplace_back(RowID(next_segment_id_, 0), row_count);
        LOG_DEBUG(fmt::format("TableCache.PrepareAppendNolock alloc...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `emplace_back`

```

        append_info->ranges_.emplace_back(RowID(next_segment_id_, 0), row_count);
        LOG_DEBUG(fmt::format("TableCache.PrepareAppendNolock alloc...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `end`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `erase`

```
    }
    index_cache_map_.erase(iter);
}
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `exceed`

```
                UnrecoverableError(
                    fmt::format("Segment id: {} row count: {} exceed default capacity", commit_segment_id_, segmen...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `exists`

```
    if (!insert_success) {
        UnrecoverableError(fmt::format("Table index cache with id: {} already exists", table_index_cache->index_id_));
    ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## F

### `false`

```
        unsealed_segment_cache_ = std::make_shared<SegmentCache>(prepare_segment_id_, commit_segment_offset_);
        unsealed_segment_cache_->sealed...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `find`

```

        auto segment_iter = segment_cache_map_.find(commit_segment_id_);
        if (segment_iter == segment_cache_map_.end()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `first`

```
        } else {
            size_t first_row_count = DEFAULT_SEGMENT_CAPACITY - unsealed_segment_cache_->row_count_;
            append_info->ranges_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `first_row_count`

```
        } else {
            size_t first_row_count = DEFAULT_SEGMENT_CAPACITY - unsealed_segment_cache_->row_count_;
            append_info->ranges_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `fmt`

```
        unsealed_segment_cache_->sealed_ = false;
        LOG_INFO(fmt::format("TableCache initialized with unsealed_segment_cache_({}, {})", prepare_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `format`

```
        unsealed_segment_cache_->sealed_ = false;
        LOG_INFO(fmt::format("TableCache initialized with unsealed_segment_cache_({}, {})", prepare_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `found`

```
    if (iter == index_cache_map_.end()) {
        LOG_ERROR(fmt::format("Table index cache with id: {} not found", index_id));
        return;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `front`

```
void TableCache::CommitAppendNolock(const std::shared_ptr<AppendPrepareInfo> &append_info, TransactionID txn_id) {
    std::shared_ptr<AppendPrepareIn...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## G

### `GetDbCache`

```
    std::unique_lock lock(cache_mtx_);
    DbCache *db_cache = this->GetDbCacheNolock(db_id);
    if (db_cache == nullptr) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `GetDbCacheNolock`

```
    std::unique_lock lock(cache_mtx_);
    DbCache *db_cache = this->GetDbCacheNolock(db_id);
    if (db_cache == nullptr) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `GetTableCacheNolock`

```
    std::unique_lock lock(cache_mtx_);
    TableCache *table_cache = this->GetTableCacheNolock(db_id, table_id);
    u64 index_id = table_cache->next_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `get`

```
        } else {
            SegmentCache *segment_cache = segment_iter->second.get();
            segment_cache->row_count_ += range.second;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `import`

```

import :catalog_cache;
import :default_values;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index`

```
import :logger;
import :index_base;
import :catalog_cache;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index_base`

```
import :logger;
import :index_base;
import :catalog_cache;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index_cache`

```

            for (const auto &index_pair : index_cache_map_) {
                auto index_cache = index_pair.second;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index_cache_map_`

```

            for (const auto &index_pair : index_cache_map_) {
                auto index_cache = index_pair.second;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index_id`

```
void TableCache::AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache) {
    auto [iter, insert_success] = index_cache_m...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index_id_`

```
void TableCache::AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache) {
    auto [iter, insert_success] = index_cache_m...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index_iter`

```
    }
    auto index_iter = table_cache->index_cache_map_.find(index_id);
    if (index_iter == table_cache->index_cache_map_.end()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index_name`

```

void SystemCache::AddNewIndexCache(u64 db_id, u64 table_id, const std::string &index_name) {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `index_pair`

```

            for (const auto &index_pair : index_cache_map_) {
                auto index_cache = index_pair.second;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:catalog_cache.impl;

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:catalog_cache.impl;

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `info`

```

    std::shared_ptr<AppendPrepareInfo> append_info = std::make_shared<AppendPrepareInfo>();
    append_info->transaction_id_ = txn_id;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `initialized`

```
        unsealed_segment_cache_->sealed_ = false;
        LOG_INFO(fmt::format("TableCache initialized with unsealed_segment_cache_({}, {})", prepare_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `insert_success`

```
void TableCache::AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache) {
    auto [iter, insert_success] = index_cache_m...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `iter`

```

        auto segment_iter = segment_cache_map_.find(commit_segment_id_);
        if (segment_iter == segment_cache_map_.end()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json SystemCache::ToJson() const {
    nlohmann::json result;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        append_info->ranges_.emplace_back(RowID(next_segment_id_, 0), row_count);
        LOG_DEBUG(fmt::format("TableCache.PrepareAppendNolock alloca...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (iter == index_cache_map_.end()) {
        LOG_ERROR(fmt::format("Table index cache with id: {} not found", index_id));
        return;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `LOG_INFO`

```
        unsealed_segment_cache_->sealed_ = false;
        LOG_INFO(fmt::format("TableCache initialized with unsealed_segment_cache_({}, {})", prepare_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `LOG_TRACE`

```
    std::unique_lock lock(cache_mtx_);
    // LOG_TRACE(fmt::format("Dropping db cache with id: {} db_cache_size: {}, db_name_size: {}", db_id, db_cac...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (db_cache == nullptr) {
        LOG_WARN(fmt::format("Can't find database: {}", db_id));
        return;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `lock`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :index_base;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## M

### `MAX_BLOCK_CAPACITY`

```
std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY or...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `make_shared`

```
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std::make_shared<SegmentCache>(prepare_seg...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `module`

```

module infinity_core:catalog_cache.impl;

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## N

### `Need`

```
        } else if (unsealed_segment_cache_->row_count_ + row_count == DEFAULT_SEGMENT_CAPACITY) {
            // Need to add a new segment
           ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `name_map_size`

```
    }
    // LOG_TRACE(fmt::format("Adding db cache with id: {} and name: {}, name_map_size: {}, cache_map_size: {}",
    //                      db_c...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `need`

```
        if (unsealed_segment_cache_->row_count_ + row_count < DEFAULT_SEGMENT_CAPACITY) {
            // Don't need to add a new segment
            a...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `new`

```
        if (unsealed_segment_cache_->row_count_ + row_count < DEFAULT_SEGMENT_CAPACITY) {
            // Don't need to add a new segment
            a...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `next_chunk_id_`

```
                auto segment_index_cache = std::make_shared<SegmentIndexCache>(commit_segment_id_);
                segment_index_cache->next_chunk_id...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `next_index_id_`

```
    TableCache *table_cache = this->GetTableCacheNolock(db_id, table_id);
    u64 index_id = table_cache->next_index_id_;
    std::shared_ptr<TableInd...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `next_segment_id`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `next_segment_id_`

```
    : prepare_segment_id_(unsealed_segment_id), prepare_segment_offset_(unsealed_segment_offset), commit_segment_id_(unsealed_segment_id),
      commi...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json SystemCache::ToJson() const {
    nlohmann::json result;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `nullptr`

```
    append_info->transaction_id_ = txn_id;
    if (unsealed_segment_cache_ == nullptr) {
        // Used when system is restarted and all segments are...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## P

### `PrepareAppend`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `PrepareAppendNolock`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `pair`

```
    uncommitted_append_infos_.pop_front();
    const std::vector<std::pair<RowID, u64>> &ranges = append_info->ranges_;
    for (const auto &range : r...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `pop_front`

```
    }
    uncommitted_append_infos_.pop_front();
    const std::vector<std::pair<RowID, u64>> &ranges = append_info->ranges_;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `prepare`

```
TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `prepare_segment_id_`

```
TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `prepare_segment_offset_`

```
TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## R

### `RowID`

```

        append_info->ranges_.emplace_back(RowID(next_segment_id_, 0), row_count);
        LOG_DEBUG(fmt::format("TableCache.PrepareAppendNolock alloc...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `range`

```

        append_info->ranges_.emplace_back(RowID(next_segment_id_, 0), row_count);
        LOG_DEBUG(fmt::format("TableCache.PrepareAppendNolock alloc...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `ranges`

```

        append_info->ranges_.emplace_back(RowID(next_segment_id_, 0), row_count);
        LOG_DEBUG(fmt::format("TableCache.PrepareAppendNolock alloc...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `ranges_`

```

        append_info->ranges_.emplace_back(RowID(next_segment_id_, 0), row_count);
        LOG_DEBUG(fmt::format("TableCache.PrepareAppendNolock alloc...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `restarted`

```
    if (commit_segment_offset_ != 0) {
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `result`

```
nlohmann::json SystemCache::ToJson() const {
    nlohmann::json result;
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `return`

```
    uncommitted_append_infos_.emplace_back(append_info);
    return append_info;
}
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `row`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `row_count`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `row_count_`

```
    } else {
        if (unsealed_segment_cache_->row_count_ + row_count < DEFAULT_SEGMENT_CAPACITY) {
            // Don't need to add a new segment
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Segment`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `SegmentCache`

```
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std::make_shared<SegmentCache>(prepare_seg...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `SegmentID`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `SegmentIndexCache`

```

                auto segment_index_cache = std::make_shared<SegmentIndexCache>(commit_segment_id_);
                segment_index_cache->next_chunk_i...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `SegmentOffset`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Status`

```
    auto db_cache = std::make_shared<DbCache>(db_id, db_name, 0);
    Status status = this->AddDbCacheNolock(db_cache);
    if (!status.ok()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `SystemCache`

```

void SystemCache::AddNewDbCache(const std::string &db_name, u64 db_id) {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `saved_append_info`

```
void TableCache::CommitAppendNolock(const std::shared_ptr<AppendPrepareInfo> &append_info, TransactionID txn_id) {
    std::shared_ptr<AppendPrepareIn...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `sealed`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `sealed_`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `second`

```
            // Update prepare info
            size_t second_row_count = row_count - first_row_count;
            prepare_segment_id_ = next_segment_i...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `second_row_count`

```
            // Update prepare info
            size_t second_row_count = row_count - first_row_count;
            prepare_segment_id_ = next_segment_i...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_cache`

```
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std::make_shared<SegmentCache>(prepare_seg...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_cache_map_`

```
            unsealed_segment_cache_->sealed_ = true;
            segment_cache_map_.emplace(unsealed_segment_cache_->segment_id_, unsealed_segment_cac...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_count`

```

std::vector<SegmentID> TableCache::ApplySegmentIDsNolock(u64 segment_count) {
    std::vector<SegmentID> segment_ids;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_id`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_id_`

```
TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_ids`

```
std::vector<SegmentID> TableCache::ApplySegmentIDsNolock(u64 segment_count) {
    std::vector<SegmentID> segment_ids;
    segment_ids.reserve(segment_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_index_cache`

```

                auto segment_index_cache = std::make_shared<SegmentIndexCache>(commit_segment_id_);
                segment_index_cache->next_chunk_i...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_index_cache_map_`

```
                segment_index_cache->next_chunk_id_ = 0;
                index_cache->segment_index_cache_map_.emplace(commit_segment_id_, segment_ind...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segment_iter`

```

        auto segment_iter = segment_cache_map_.find(commit_segment_id_);
        if (segment_iter == segment_cache_map_.end()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `segments`

```
    if (unsealed_segment_cache_ == nullptr) {
        // Used when system is restarted and all segments are sealed.
        unsealed_segment_cache_ = ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `size`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `size_t`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `status`

```
    auto db_cache = std::make_shared<DbCache>(db_id, db_name, 0);
    Status status = this->AddDbCacheNolock(db_cache);
    if (!status.ok()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `string`

```

void DbCache::AddNewTableCacheNolock(u64 table_id, const std::string &table_name) {
    std::shared_ptr<TableCache> table_cache = std::make_shared<Ta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `system`

```
    if (commit_segment_offset_ != 0) {
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## T

### `Table`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `TableCache`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `TableIndexCache`

```

void TableCache::AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache) {
    auto [iter, insert_success] = index_cache_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `ToJson`

```

nlohmann::json SystemCache::ToJson() const {
    nlohmann::json result;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `TransactionID`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `table`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `table_cache`

```
void DbCache::AddNewTableCacheNolock(u64 table_id, const std::string &table_name) {
    std::shared_ptr<TableCache> table_cache = std::make_shared<Tab...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `table_cache_map_`

```
    std::shared_ptr<TableCache> table_cache = std::make_shared<TableCache>(table_id, table_name);
    auto [iter, insert_success] = table_cache_map_.e...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `table_id`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `table_id_`

```
    : prepare_segment_id_(unsealed_segment_id), prepare_segment_offset_(unsealed_segment_offset), commit_segment_id_(unsealed_segment_id),
      commi...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `table_index_cache`

```

void TableCache::AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache) {
    auto [iter, insert_success] = index_cache_...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `table_iter`

```

    auto table_iter = db_cache->table_cache_map_.find(table_id);
    if (table_iter == db_cache->table_cache_map_.end()) {
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `table_name`

```

void DbCache::AddNewTableCacheNolock(u64 table_id, const std::string &table_name) {
    std::shared_ptr<TableCache> table_cache = std::make_shared<Ta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `there`

```
    if (commit_segment_offset_ != 0) {
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `transaction`

```
    std::shared_ptr<AppendPrepareInfo> append_info = std::make_shared<AppendPrepareInfo>();
    append_info->transaction_id_ = txn_id;
    if (unseale...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `transaction_id_`

```
    std::shared_ptr<AppendPrepareInfo> append_info = std::make_shared<AppendPrepareInfo>();
    append_info->transaction_id_ = txn_id;
    if (unseale...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `true`

```
            unsealed_segment_cache_->row_count_ += row_count;
            unsealed_segment_cache_->sealed_ = true;
            segment_cache_map_.empl...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `txn_id`

```

std::shared_ptr<AppendPrepareInfo> TableCache::PrepareAppendNolock(size_t row_count, TransactionID txn_id) {
    if (row_count > MAX_BLOCK_CAPACITY o...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (row_count > MAX_BLOCK_CAPACITY or row_count == 0) {
        UnrecoverableError(fmt::format("Attempt to append row_count: {}", row_count));
   ...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Update`

```
        unsealed_segment_cache_->sealed_ = false;
        // Update prepare info
        prepare_segment_id_ = next_segment_id_;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `Used`

```
    if (commit_segment_offset_ != 0) {
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `u64`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `uncommitted_append_infos_`

```

    uncommitted_append_infos_.emplace_back(append_info);
    return append_info;
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `unique_lock`

```
void SystemCache::AddNewDbCache(const std::string &db_name, u64 db_id) {
    std::unique_lock lock(cache_mtx_);
    auto db_cache = std::make_shared<D...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `unsealed`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `unsealed_segment_cache_`

```
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std::make_shared<SegmentCache>(prepare_seg...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `unsealed_segment_id`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `unsealed_segment_offset`

```

TableCache::TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID next_segment_id)
    : prepare_s...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `vector`

```
    uncommitted_append_infos_.pop_front();
    const std::vector<std::pair<RowID, u64>> &ranges = append_info->ranges_;
    for (const auto &range : r...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `void`

```

void TableCache::CommitAppendNolock(const std::shared_ptr<AppendPrepareInfo> &append_info, TransactionID txn_id) {
    std::shared_ptr<AppendPrepareI...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `when`

```
    if (commit_segment_offset_ != 0) {
        // Used when system is restarted and there's an unsealed segment.
        unsealed_segment_cache_ = std...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
