# Keywords Index: segment_meta_impl.cpp

**Source:** `src/storage/catalog/meta/segment_meta_impl.cpp`
**Total Keywords:** 269

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `AddBlockID1`

```

std::pair<BlockID, Status> SegmentMeta::AddBlockID1(TxnTimeStamp commit_ts) {
    Status status;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `AddBlockWithID`

```

Status SegmentMeta::AddBlockWithID(TxnTimeStamp commit_ts, BlockID block_id) {
    Status status;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `AddCacheInfo`

```
    if (table_cache.get() != nullptr && table_meta_.txn() != nullptr) {
        table_meta_.txn()->AddCacheInfo(
            std::make_shared<TableCac...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `actual_row_count_`

```
    }
    segment_info->actual_row_count_ = segment_info->row_count_;
    for (BlockID block_id : *block_ids_ptr) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `allowed`

```
                BlockID block_id = std::stoull(iter->Key().ToString().substr(block_id_prefix.size()));
                UnrecoverableError(fmt::format(...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `auto`

```
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_id_);
...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Block`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `BlockID`

```
            if (commit_ts > begin_ts and commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
                BlockID block_id = std::stoull(iter-...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `BlockMeta`

```

            BlockMeta block_meta(block_ids_ptr->back(), *this);
            size_t block_row_cnt;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `back`

```
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(iter->Key().ToString());
            i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `before`

```
            }
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(iter->Key().ToString());
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `begin`

```
SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `begin_ts`

```
SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `begin_ts_`

```
SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_count_`

```
    }
    segment_info->block_count_ = block_ids_ptr->size();
    std::tie(segment_info->row_count_, status) = GetRowCnt1();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_id`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_id_key`

```
    Status status;
    std::string block_id_key = KeyEncode::CatalogTableSegmentBlockKey(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_id_prefix`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_ids1_`

```
        }
        block_ids1_.reset();
    }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_ids_`

```
    {
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = GetBlockIDs1(commit_ts);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_ids_ptr`

```
    {
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = GetBlockIDs1(commit_ts);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_meta`

```
import :infinity_exception;
import :block_meta;
import :meta_info;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_row_cnt`

```
            BlockMeta block_meta(block_ids_ptr->back(), *this);
            size_t block_row_cnt;
            std::tie(block_row_cnt, status) = block_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_snapshot`

```
        BlockMeta block_meta(block_id, *this);
        auto [block_snapshot, block_status] = block_meta.MapMetaToSnapShotInfo();
        if (!block_st...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_snapshots_`

```
        }
        segment_snapshot_info->block_snapshots_.push_back(block_snapshot);
    }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `block_status`

```
        BlockMeta block_meta(block_id, *this);
        auto [block_snapshot, block_status] = block_meta.MapMetaToSnapShotInfo();
        if (!block_st...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `bool`

```

Status SegmentMeta::RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files) {
    if (!is_link_files) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `CatalogTableSegmentBlockKey`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `CatalogTableSegmentBlockKeyPrefix`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `CatalogTableSegmentKey`

```
TxnTimeStamp SegmentMeta::GetCreateTimestampFromKV() const {
    std::string segment_key = KeyEncode::CatalogTableSegmentKey(table_meta_.db_id_str(), ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `CatalogTableSegmentTagKey`

```
std::string SegmentMeta::GetSegmentTag(const std::string &tag) const {
    return KeyEncode::CatalogTableSegmentTagKey(table_meta_.db_id_str(), table_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `ColumnDef`

```
    auto segment_info = std::make_shared<SegmentInfo>();
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs = nullptr;
    i64 c...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `CommitBlock`

```

Status SegmentMeta::CommitBlock(BlockID block_id, TxnTimeStamp commit_ts) {
    std::string block_id_key = KeyEncode::CatalogTableSegmentBlockKey(tab...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `called`

```

// called when restore segment from snapshot with segment meta
// restore segment meta from snapshot with segment meta
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `code`

```
import :kv_store;
import :kv_code;
import :default_values;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `column_count`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs = nullptr;
    i64 column_count = 0;
    SegmentID unsealed_segment_id = 0;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `column_count_`

```
        (segment_id_ == unsealed_segment_id) ? SegmentStatus::kUnsealed : SegmentStatus::kSealed; // TODO: How to determine other status?
    segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `column_defs`

```
    auto segment_info = std::make_shared<SegmentInfo>();
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs = nullptr;
    i64 c...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `commit_ts`

```
SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `commit_ts_`

```
SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `commit_ts_str`

```
    std::string block_id_key = KeyEncode::CatalogTableSegmentBlockKey(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_id_, block_id);
   ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `committed`

```
            }
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(iter->Key().ToString());
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `const`

```
        }
        for (const std::string &key : delete_keys) {
            Status status = kv_instance_.Delete(key);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `create_ts_`

```
    std::string segment_key = KeyEncode::CatalogTableSegmentKey(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_id_);
    std::string cre...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `create_ts_str`

```
    std::string segment_key = KeyEncode::CatalogTableSegmentKey(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_id_);
    std::string cre...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
        if (block_ids_ptr->size() > 0) {
            row_cnt += DEFAULT_BLOCK_CAPACITY * (block_ids_ptr->size() - 1);

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Delete`

```

Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `DeserializeFromString`

```
    fast_rough_filter_ = std::make_shared<FastRoughFilter>();
    fast_rough_filter_->DeserializeFromString(filter_str);
    fast_rough_filter = fast_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `db_id`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `db_id_str`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `default_values`

```
import :kv_code;
import :default_values;
import :table_meta;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `delete_keys`

```
        iter->Seek(block_id_prefix);
        std::vector<std::string> delete_keys;
        while (iter->Valid() && iter->Key().starts_with(block_id_pr...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `determine`

```
    segment_info->status_ =
        (segment_id_ == unsealed_segment_id) ? SegmentStatus::kUnsealed : SegmentStatus::kSealed; // TODO: How to determin...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## E

### `ErrorCode`

```
        if (!status.ok()) {
            if (status.code() != ErrorCode::kNotFound) {
                return status;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `else`

```
    return {*row_cnt_, Status::OK()};
#else
    size_t row_cnt = 0;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `empty`

```
        }
        block_id = block_ids_ptr->empty() ? 0 : block_ids_ptr->back() + 1;
        block_ids1_->push_back(block_id);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `end`

```
    return {row_cnt, Status::OK()};
#endif
}
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `endif`

```
    return {row_cnt, Status::OK()};
#endif
}
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## F

### `FastRoughFilter`

```

Status SegmentMeta::GetFastRoughFilter(std::shared_ptr<FastRoughFilter> &fast_rough_filter) {
    fast_rough_filter.reset();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `fast_rough_filter`

```
import :new_catalog;
import :fast_rough_filter;
import :kv_utility;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `fast_rough_filter_`

```

    if (fast_rough_filter_) {
        fast_rough_filter = fast_rough_filter_;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `file_paths`

```
        BlockMeta block_meta(block_id, *this);
        std::vector<std::string> file_paths;
        status = NewCatalog::GetBlockFilePaths(block_meta,...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `files_`

```
        }
        segment_info->files_.insert(segment_info->files_.end(), file_paths.begin(), file_paths.end());
    }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `filter_key`

```
    {
        std::string filter_key = GetSegmentTag("fast_rough_filter");
        Status status = kv_instance_.Delete(filter_key);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `filter_str`

```
    std::string filter_key = GetSegmentTag("fast_rough_filter");
    std::string filter_str;
    Status status = kv_instance_.Get(filter_key, filter_s...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `first_delete_ts`

```

Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `first_delete_ts_`

```
Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `first_delete_ts_key`

```
Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `first_delete_ts_str`

```
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::string first_delete_ts_str = fmt::format("{}", first_delete_ts);
    ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `fmt`

```
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::string first_delete_ts_str = fmt::format("{}", first_delete_ts);
    ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `format`

```
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::string first_delete_ts_str = fmt::format("{}", first_delete_ts);
    ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `from`

```

// called when restore segment from snapshot with segment meta
// restore segment meta from snapshot with segment meta
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## G

### `Get`

```
Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetBlockFilePaths`

```
        std::vector<std::string> file_paths;
        status = NewCatalog::GetBlockFilePaths(block_meta, file_paths, nullptr);
        if (!status.ok()...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = GetBlockIDs1(commit_ts);
        if (!status.ok()) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetColumnDefs`

```
    Status status;
    std::tie(column_defs, status) = table_meta_.GetColumnDefs();
    if (!status.ok()) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetCreateTimestampFromKV`

```

TxnTimeStamp SegmentMeta::GetCreateTimestampFromKV() const {
    std::string segment_key = KeyEncode::CatalogTableSegmentKey(table_meta_.db_id_str(),...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetFastRoughFilter`

```

Status SegmentMeta::GetFastRoughFilter(std::shared_ptr<FastRoughFilter> &fast_rough_filter) {
    fast_rough_filter.reset();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetFirstDeleteTS`

```

Status SegmentMeta::GetFirstDeleteTS(TxnTimeStamp &first_delete_ts) {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetIterator`

```
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_id_);
...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetRowCnt1`

```

std::tuple<size_t, Status> SegmentMeta::GetRowCnt1() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetSegmentInfo`

```

std::tuple<std::shared_ptr<SegmentInfo>, Status> SegmentMeta::GetSegmentInfo() {
    auto segment_info = std::make_shared<SegmentInfo>();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetSegmentRowCount`

```
#if 1
    row_cnt_ = infinity::GetSegmentRowCount(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), segment_id_, begin_ts_, commit_t...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetSegmentTag`

```
Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetTable`

```
    MetaCache *meta_cache = table_meta_.meta_cache();
    table_cache = meta_cache->GetTable(db_id, table_name, begin_ts_);
    if (table_cache.get() ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetTableSegmentBlocks`

```
        block_ids1_ =
            infinity::GetTableSegmentBlocks(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), segment_id_, beg...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `GetUnsealedSegmentID`

```
    column_count = column_defs->size();
    status = table_meta_.GetUnsealedSegmentID(unsealed_segment_id);
    if (!status.ok()) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `get`

```
    table_cache = meta_cache->GetTable(db_id, table_name, begin_ts_);
    if (table_cache.get() != nullptr) {
        auto tag_value = table_cache->ge...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `get_segment_tag`

```
    if (table_cache.get() != nullptr) {
        auto tag_value = table_cache->get_segment_tag(segment_id_, first_delete_ts_key);
        if (tag_value...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## H

### `How`

```
    segment_info->status_ =
        (segment_id_ == unsealed_segment_id) ? SegmentStatus::kUnsealed : SegmentStatus::kSealed; // TODO: How to determin...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `has_value`

```
Status SegmentMeta::LoadFirstDeleteTS() {
    if (first_delete_ts_.has_value()) {
        return Status::OK();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## I

### `INVALID_BLOCK_ID`

```
        if (!status.ok()) {
            return {INVALID_BLOCK_ID, status};
        }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `INVALID_SEGMENT_ID`

```
    if (!status.ok()) {
        unsealed_segment_id = INVALID_SEGMENT_ID;
    }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Init`

```

Status SegmentMeta::InitSet() {
    {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `InitSet`

```

Status SegmentMeta::InitSet() {
    {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `i64`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs = nullptr;
    i64 column_count = 0;
    SegmentID unsealed_segment_id = 0;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `import`

```

import :segment_meta;
import :kv_store;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:segment_meta.impl;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:segment_meta.impl;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `infinity_exception`

```
import :table_meta;
import :infinity_exception;
import :block_meta;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `insert`

```
        }
        segment_info->files_.insert(segment_info->files_.end(), file_paths.begin(), file_paths.end());
    }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `is_link_files`

```

Status SegmentMeta::RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files) {
    if (!is_link_files) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `isn`

```
            }
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(iter->Key().ToString());
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `iter`

```
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_id_);
...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Key`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `KeyEncode`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `key`

```
Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `kv_code`

```
import :kv_store;
import :kv_code;
import :default_values;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `kv_instance`

```
SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `kv_instance_`

```
SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `kv_store`

```
import :segment_meta;
import :kv_store;
import :kv_code;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `kv_utility`

```
import :fast_rough_filter;
import :kv_utility;
import :snapshot_info;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `LoadFirstDeleteTS`

```

Status SegmentMeta::LoadFirstDeleteTS() {
    if (first_delete_ts_.has_value()) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `lock`

```
import :infinity_exception;
import :block_meta;
import :meta_info;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `lock_guard`

```
std::tuple<std::vector<BlockID> *, Status> SegmentMeta::GetBlockIDs1() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!block_ids1_) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

std::tuple<std::shared_ptr<SegmentSnapshotInfo>, Status> SegmentMeta::MapMetaToSnapShotInfo() {

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `MetaCache`

```
    const std::string &table_name = table_meta_.table_name();
    MetaCache *meta_cache = table_meta_.meta_cache();
    table_cache = meta_cache->GetT...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `MetaTableCache`

```

    std::shared_ptr<MetaTableCache> table_cache{};
    u64 db_id = table_meta_.db_id();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `make_shared`

```
        table_meta_.txn()->AddCacheInfo(
            std::make_shared<TableCacheSegmentTagInfo>(db_id, table_name, begin_ts_, segment_id_, first_delet...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `max`

```
            TxnTimeStamp commit_ts = std::stoull(iter->Value().ToString());
            if (commit_ts > begin_ts and commit_ts != std::numeric_limits<...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `meta`

```

module infinity_core:segment_meta.impl;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `meta_cache`

```
import :snapshot_info;
import :meta_cache;
import :new_txn;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `meta_info`

```
import :block_meta;
import :meta_info;
import :new_catalog;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `move`

```
                BlockID block_id = std::stoull(iter->Key().ToString().substr(block_id_prefix.size()));
                UnrecoverableError(fmt::format(...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `mtx_`

```
std::tuple<std::vector<BlockID> *, Status> SegmentMeta::GetBlockIDs1() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!block_ids1_) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `mutex`

```
std::tuple<std::vector<BlockID> *, Status> SegmentMeta::GetBlockIDs1() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (!block_ids1_) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## N

### `NewCatalog`

```
        std::vector<std::string> file_paths;
        status = NewCatalog::GetBlockFilePaths(block_meta, file_paths, nullptr);
        if (!status.ok()...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Next`

```
            delete_keys.push_back(iter->Key().ToString());
            iter->Next();
        }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `new_catalog`

```
import :meta_info;
import :new_catalog;
import :fast_rough_filter;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `new_txn`

```
import :meta_cache;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `new_txn_manager`

```
import :new_txn;
import :new_txn_manager;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `nullptr`

```
    table_cache = meta_cache->GetTable(db_id, table_name, begin_ts_);
    if (table_cache.get() != nullptr) {
        auto tag_value = table_cache->ge...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `numeric_limits`

```
            TxnTimeStamp commit_ts = std::stoull(iter->Value().ToString());
            if (commit_ts > begin_ts and commit_ts != std::numeric_limits<...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `other`

```
    segment_info->status_ =
        (segment_id_ == unsealed_segment_id) ? SegmentStatus::kUnsealed : SegmentStatus::kSealed; // TODO: How to determin...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## P

### `Put`

```
    std::string first_delete_ts_str = fmt::format("{}", first_delete_ts);
    Status status = kv_instance_.Put(first_delete_ts_key, first_delete_ts_st...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `pair`

```

std::pair<BlockID, Status> SegmentMeta::AddBlockID1(TxnTimeStamp commit_ts) {
    Status status;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `push_back`

```
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(iter->Key().ToString());
            i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## R

### `RestoreFromSnapshot`

```

Status SegmentMeta::RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files) {
    if (!is_link_files) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `RestoreSet`

```
// restore segment meta from snapshot with segment meta
Status SegmentMeta::RestoreSet() {
    {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `removed`

```
                BlockID block_id = std::stoull(iter->Key().ToString().substr(block_id_prefix.size()));
                UnrecoverableError(fmt::format(...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `reset`

```
        }
        block_ids1_.reset();
    }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `restore`

```

// called when restore segment from snapshot with segment meta
// restore segment meta from snapshot with segment meta
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `return`

```
    if (!status.ok()) {
        return status;
    }
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `row_capacity_`

```
    segment_info->column_count_ = column_count;
    segment_info->row_capacity_ = segment_capacity();
    segment_info->storage_size_ = 0; // TODO: Ho...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `row_cnt`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (row_cnt_) {
        return {*row_cnt_, Status::OK()};
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `row_cnt_`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (row_cnt_) {
        return {*row_cnt_, Status::OK()};
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `row_count_`

```
    segment_info->block_count_ = block_ids_ptr->size();
    std::tie(segment_info->row_count_, status) = GetRowCnt1();
    if (!status.ok()) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Seek`

```
        auto iter = kv_instance_.GetIterator();
        iter->Seek(block_id_prefix);
        std::vector<std::string> delete_keys;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `SegmentID`

```

SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `SegmentInfo`

```

std::tuple<std::shared_ptr<SegmentInfo>, Status> SegmentMeta::GetSegmentInfo() {
    auto segment_info = std::make_shared<SegmentInfo>();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `SegmentMeta`

```

SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `SegmentSnapshotInfo`

```

std::tuple<std::shared_ptr<SegmentSnapshotInfo>, Status> SegmentMeta::MapMetaToSnapShotInfo() {

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `SegmentStatus`

```
    segment_info->status_ =
        (segment_id_ == unsealed_segment_id) ? SegmentStatus::kUnsealed : SegmentStatus::kSealed; // TODO: How to determin...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `SerializeToString`

```
    std::string filter_key = GetSegmentTag("fast_rough_filter");
    std::string filter_str = fast_rough_filter->SerializeToString();
    std::lock_gu...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `SetFastRoughFilter`

```

Status SegmentMeta::SetFastRoughFilter(std::shared_ptr<FastRoughFilter> fast_rough_filter) {
    std::string filter_key = GetSegmentTag("fast_rough_f...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `SetFirstDeleteTS`

```

Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Status`

```

Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `segment`

```

module infinity_core:segment_meta.impl;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `segment_capacity`

```
    segment_info->column_count_ = column_count;
    segment_info->row_capacity_ = segment_capacity();
    segment_info->storage_size_ = 0; // TODO: Ho...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `segment_id`

```

SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `segment_id_`

```
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_instance_(*table_meta.kv_instance()), table_meta_(table_meta),
      se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `segment_info`

```
std::tuple<std::shared_ptr<SegmentInfo>, Status> SegmentMeta::GetSegmentInfo() {
    auto segment_info = std::make_shared<SegmentInfo>();
    std::sha...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `segment_key`

```
TxnTimeStamp SegmentMeta::GetCreateTimestampFromKV() const {
    std::string segment_key = KeyEncode::CatalogTableSegmentKey(table_meta_.db_id_str(), ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `segment_meta`

```

module infinity_core:segment_meta.impl;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `segment_snapshot_info`

```

    std::shared_ptr<SegmentSnapshotInfo> segment_snapshot_info = std::make_shared<SegmentSnapshotInfo>();
    Status status;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<MetaTableCache> table_cache{};
    u64 db_id = table_meta_.db_id();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `size`

```
            if (commit_ts > begin_ts and commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
                BlockID block_id = std::stoull(iter-...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `size_t`

```

std::tuple<size_t, Status> SegmentMeta::GetRowCnt1() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `snapshot`

```
import :kv_utility;
import :snapshot_info;
import :meta_cache;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `snapshot_info`

```
import :kv_utility;
import :snapshot_info;
import :meta_cache;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `starts_with`

```
        std::vector<std::string> delete_keys;
        while (iter->Valid() && iter->Key().starts_with(block_id_prefix)) {
            TxnTimeStamp com...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `status`

```
    std::string first_delete_ts_str = fmt::format("{}", first_delete_ts);
    Status status = kv_instance_.Put(first_delete_ts_key, first_delete_ts_st...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `status_`

```
    segment_info->segment_id_ = segment_id_;
    segment_info->status_ =
        (segment_id_ == unsealed_segment_id) ? SegmentStatus::kUnsealed : Seg...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `storage`

```
    segment_info->row_capacity_ = segment_capacity();
    segment_info->storage_size_ = 0; // TODO: How to determine storage size?
    std::vector<Blo...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `storage_size_`

```
    segment_info->row_capacity_ = segment_capacity();
    segment_info->storage_size_ = 0; // TODO: How to determine storage size?
    std::vector<Blo...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `stoull`

```
        while (iter->Valid() && iter->Key().starts_with(block_id_prefix)) {
            TxnTimeStamp commit_ts = std::stoull(iter->Value().ToString())...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `string`

```
Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
    std::...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `substr`

```
            if (commit_ts > begin_ts and commit_ts != std::numeric_limits<TxnTimeStamp>::max()) {
                BlockID block_id = std::stoull(iter-...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## T

### `TODO`

```
    segment_info->status_ =
        (segment_id_ == unsealed_segment_id) ? SegmentStatus::kUnsealed : SegmentStatus::kSealed; // TODO: How to determin...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `TableCacheSegmentTagInfo`

```
        table_meta_.txn()->AddCacheInfo(
            std::make_shared<TableCacheSegmentTagInfo>(db_id, table_name, begin_ts_, segment_id_, first_delet...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `TableMeta`

```

SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `ToString`

```
        while (iter->Valid() && iter->Key().starts_with(block_id_prefix)) {
            TxnTimeStamp commit_ts = std::stoull(iter->Value().ToString())...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `TxnTimeStamp`

```

Status SegmentMeta::SetFirstDeleteTS(TxnTimeStamp first_delete_ts) {
    std::string first_delete_ts_key = GetSegmentTag("first_delete_ts");
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `table_cache`

```

    std::shared_ptr<MetaTableCache> table_cache{};
    u64 db_id = table_meta_.db_id();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `table_id_str`

```
    {
        std::string block_id_prefix = KeyEncode::CatalogTableSegmentBlockKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), segment_...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `table_meta`

```
import :default_values;
import :table_meta;
import :infinity_exception;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `table_meta_`

```
SegmentMeta::SegmentMeta(SegmentID segment_id, TableMeta &table_meta)
    : begin_ts_(table_meta.begin_ts()), commit_ts_(table_meta.commit_ts()), kv_i...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `table_name`

```
    u64 db_id = table_meta_.db_id();
    const std::string &table_name = table_meta_.table_name();
    MetaCache *meta_cache = table_meta_.meta_cache(...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `tag`

```
    if (table_cache.get() != nullptr) {
        auto tag_value = table_cache->get_segment_tag(segment_id_, first_delete_ts_key);
        if (tag_value...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `tag_value`

```
    if (table_cache.get() != nullptr) {
        auto tag_value = table_cache->get_segment_tag(segment_id_, first_delete_ts_key);
        if (tag_value...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `tie`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = GetBlockIDs1(commit_ts);
        if (!status.ok()) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::vector<BlockID> *, Status> SegmentMeta::GetBlockIDs1() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `txn`

```
import :meta_cache;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## U

### `UNCOMMIT_TS`

```
    {
        Status status = SetFirstDeleteTS(UNCOMMIT_TS);
        if (!status.ok()) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `UninitSet`

```

// Status SegmentMeta::UninitSet(UsageFlag usage_flag) { return UninitSet(usage_flag, begin_ts_); }

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `UnrecoverableError`

```
                BlockID block_id = std::stoull(iter->Key().ToString().substr(block_id_prefix.size()));
                UnrecoverableError(fmt::format(...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `UsageFlag`

```

// Status SegmentMeta::UninitSet(UsageFlag usage_flag) { return UninitSet(usage_flag, begin_ts_); }

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `u64`

```
    std::shared_ptr<MetaTableCache> table_cache{};
    u64 db_id = table_meta_.db_id();
    const std::string &table_name = table_meta_.table_name();
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `unique_lock`

```

    std::unique_lock lock(mtx_);

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `unsealed_segment_id`

```
    i64 column_count = 0;
    SegmentID unsealed_segment_id = 0;
    Status status;
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `usage_flag`

```

// Status SegmentMeta::UninitSet(UsageFlag usage_flag) { return UninitSet(usage_flag, begin_ts_); }

```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## V

### `Valid`

```
        std::vector<std::string> delete_keys;
        while (iter->Valid() && iter->Key().starts_with(block_id_prefix)) {
            TxnTimeStamp com...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Value`

```
        while (iter->Valid() && iter->Key().starts_with(block_id_prefix)) {
            TxnTimeStamp commit_ts = std::stoull(iter->Value().ToString())...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `value_or`

```
    {
        Status status = SetFirstDeleteTS(first_delete_ts_.value_or(UNCOMMIT_TS));
        if (!status.ok()) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `vector`

```
        iter->Seek(block_id_prefix);
        std::vector<std::string> delete_keys;
        while (iter->Valid() && iter->Key().starts_with(block_id_pr...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `WalSegmentInfoV2`

```

Status SegmentMeta::RestoreFromSnapshot(const WalSegmentInfoV2 &segment_info, bool is_link_files) {
    if (!is_link_files) {
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `when`

```

// called when restore segment from snapshot with segment meta
// restore segment meta from snapshot with segment meta
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `while`

```
        std::vector<std::string> delete_keys;
        while (iter->Valid() && iter->Key().starts_with(block_id_prefix)) {
            TxnTimeStamp com...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
