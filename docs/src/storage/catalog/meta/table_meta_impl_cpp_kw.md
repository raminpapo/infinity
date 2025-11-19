# Keywords Index: table_meta_impl.cpp

**Source:** `src/storage/catalog/meta/table_meta_impl.cpp`
**Total Keywords:** 479

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Add`

```
    if (txn_ != nullptr and txn_->readonly()) {
        txn_->AddMetaCache(std::make_shared<
                           MetaIndexCache>(db_id_, table_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `AddCacheInfo`

```
    if (table_cache.get() != nullptr && txn_ != nullptr && txn_->readonly()) {
        txn_->AddCacheInfo(std::make_shared<TableCacheColumnInfo>(db_id...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `AddColumn`

```

Status TableMeta::AddColumn(const ColumnDef &column_def) {
    std::string column_key = KeyEncode::TableColumnKey(db_id_str_, table_id_str_, column_d...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `AddFtIndexCache`

```
            LOG_DEBUG(fmt::format("Add ft index cache for table: {}, commit ts: {}", table_id_str_, commit_ts_));
            status = AddFtIndexCache...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `AddMetaCache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        txn_->AddMetaCache(std::make_shared<
                           MetaIndexCache>(db_id_, table_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `AddSegmentWithID`

```

Status TableMeta::AddSegmentWithID(TxnTimeStamp commit_ts, SegmentID segment_id) {
    const std::string segment_id_key = KeyEncode::CatalogTableSegm...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `allowed`

```
                UnrecoverableError(
                    fmt::format("Segment id: {} is not allowed to be removed. commit_ts: {}, begin_ts: {}", segmen...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `array`

```
    //     std::string table_segment_ids_key = GetTableTag("segment_ids");
    //     std::string table_segment_ids_str = nlohmann::json::array().dump...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `auto`

```
    std::string index_key_prefix = KeyEncode::CatalogIndexPrefix(db_id_str_, table_id_str_, index_name);
    auto iter2 = kv_instance_->GetIterator();...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `BeginTS`

```
    }
    begin_ts_ = txn->BeginTS();
    commit_ts_ = txn->CommitTS();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `BlockID`

```
        SegmentMeta segment_meta(segment_id, *this);
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `BlockMeta`

```
        for (auto &block_id : *block_ids_ptr) {
            BlockMeta block_meta(block_id, segment_meta);
            NewTxnGetVisibleRangeState state...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `BlockOffset`

```

            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `back`

```
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        index_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToSt...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `before`

```
            }
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(kv_iter->Key().ToString(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `begin`

```
                     KVInstance *kv_instance,
                     TxnTimeStamp begin_ts,
                     TxnTimeStamp commit_ts,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `begin_ts`

```
                     KVInstance *kv_instance,
                     TxnTimeStamp begin_ts,
                     TxnTimeStamp commit_ts,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `begin_ts_`

```
                     MetaCache *meta_cache)
    : begin_ts_(begin_ts), commit_ts_(commit_ts), kv_instance_(kv_instance), meta_cache_(meta_cache), db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `block_count`

```
    }
    size_t block_count = 0;
    for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `block_count_`

```
    }
    table_detail.block_count_ = block_count;
    table_detail.segment_count_ = segment_ids_ptr->size();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `block_id`

```
        SegmentMeta segment_meta(segment_id, *this);
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `block_ids_ptr`

```
        SegmentMeta segment_meta(segment_id, *this);
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :kv_utility;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `bool`

```

Status TableMeta::RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files) {
    for (const WalSegmentInfoV2 &...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `CatalogIndexPrefix`

```

    std::string index_key_prefix = KeyEncode::CatalogIndexPrefix(db_id_str_, table_id_str_, index_name);
    auto iter2 = kv_instance_->GetIterator()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `CatalogTableIndexPrefix`

```

    const std::string index_prefix = KeyEncode::CatalogTableIndexPrefix(db_id_str_, table_id_str_);
    auto iter = kv_instance_->GetIterator();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `CatalogTableSegmentKey`

```

    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str_, table_id_str_);
    auto kv_iter = kv_instance_->GetIterator(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `CatalogTableSegmentKeyPrefix`

```

    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str_, table_id_str_);
    auto kv_iter = kv_instance_->GetIterator(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `CatalogTableTagKey`

```

std::string TableMeta::GetTableTag(const std::string &tag) const { return KeyEncode::CatalogTableTagKey(db_id_str_, table_id_str_, tag); }

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `CheckSegments`

```

Status TableMeta::CheckSegments(const std::vector<SegmentID> &segment_ids) {
    for (SegmentID segment_id : segment_ids) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `ColumnDef`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std:...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `ColumnID`

```
    size_t column_size = table_def->column_count();
    status = SetNextColumnID(column_size);
    if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `ColumnNotExist`

```
    }
    return {nullptr, Status::ColumnNotExist(column_name)};
}
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `CommitSegment`

```

Status TableMeta::CommitSegment(SegmentID segment_id, TxnTimeStamp commit_ts) {
    const std::string segment_id_key = KeyEncode::CatalogTableSegment...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `CommitTS`

```
    begin_ts_ = txn->BeginTS();
    commit_ts_ = txn->CommitTS();
    kv_instance_ = txn->kv_instance();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Create`

```

    // Create table comment;
    if (table_def->table_comment() != nullptr and !table_def->table_comment()->empty()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `cache`

```
import :new_txn;
import :meta_cache;
import :new_txn_manager;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `cause`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // not found is ok
            LOG_ERROR(fmt::format("Fail to get table comment f...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `code`

```
import :status;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column`

```
import :kv_utility;
import :column_index_reader;
import :new_txn;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_count`

```
    // Create table column id;
    size_t column_size = table_def->column_count();
    status = SetNextColumnID(column_size);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_count_`

```
              [](const std::shared_ptr<ColumnDef> &a, const std::shared_ptr<ColumnDef> &b) { return a->id_ < b->id_; });
    table_info.column_count_ ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_def`

```
import row_id;
import column_def;
import create_index_info;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_defs`

```
    std::unique_lock<std::mutex> lock(mtx_);
    if (column_defs_ == nullptr) {
        Status status = LoadColumnDefs();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_defs_`

```
    std::unique_lock<std::mutex> lock(mtx_);
    if (column_defs_ == nullptr) {
        Status status = LoadColumnDefs();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_idx`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std:...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_idx_ptr`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std:...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_index_reader`

```
import :kv_utility;
import :column_index_reader;
import :new_txn;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_key`

```
    for (const auto &column : table_def->columns()) {
        const std::string column_key = KeyEncode::TableColumnKey(db_id_str_, table_id_str_, colu...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_kv`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs = std::make_shared<std::vector<std::shared_ptr<ColumnDef>>>();
    std::map<s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_kvs`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs = std::make_shared<std::vector<std::shared_ptr<ColumnDef>>>();
    std::map<s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_kvs_map`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs = std::make_shared<std::vector<std::shared_ptr<ColumnDef>>>();
    std::map<s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_name`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std:...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_name_value`

```
    std::string column_key = KeyEncode::TableColumnKey(db_id_str_, table_id_str_, column_def.name(), commit_ts_);
    std::string column_name_value;
 ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_prefix`

```

    const std::string table_column_prefix = KeyEncode::TableColumnPrefix(db_id_str_, table_id_str_);
    auto iter2 = kv_instance_->GetIterator();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_size`

```
    // Create table column id;
    size_t column_size = table_def->column_count();
    status = SetNextColumnID(column_size);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `column_value`

```
        std::string column_key = iter->Key().ToString();
        std::string column_value = iter->Value().ToString();
        size_t start = column_pr...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `columns`

```

    for (const auto &column : table_def->columns()) {
        const std::string column_key = KeyEncode::TableColumnKey(db_id_str_, table_id_str_, col...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `columns_`

```
    // size_t row_count_{};
    // std::vector<std::shared_ptr<ColumnDef>> columns_{};
    // std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `comment`

```
Status TableMeta::GetComment(TableInfo &table_info) {
    if (!comment_) {
        std::string table_comment_key = GetTableTag("comment");
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `comment_`

```
Status TableMeta::GetComment(TableInfo &table_info) {
    if (!comment_) {
        std::string table_comment_key = GetTableTag("comment");
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `commit`

```
                     TxnTimeStamp begin_ts,
                     TxnTimeStamp commit_ts,
                     MetaCache *meta_cache)
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `commit_ts`

```
                     TxnTimeStamp begin_ts,
                     TxnTimeStamp commit_ts,
                     MetaCache *meta_cache)
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `commit_ts_`

```
                     MetaCache *meta_cache)
    : begin_ts_(begin_ts), commit_ts_(commit_ts), kv_instance_(kv_instance), meta_cache_(meta_cache), db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `commit_ts_str`

```
    const std::string segment_id_key = KeyEncode::CatalogTableSegmentKey(db_id_str_, table_id_str_, segment_id);
    const std::string commit_ts_str =...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `committed`

```
            }
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(kv_iter->Key().ToString(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `config`

```
    table_info.table_full_dir_ =
        std::make_shared<std::string>(fmt::format("{}/db_{}/tbl_{}", InfinityContext::instance().config()->DataDir(),...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `const`

```

TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `contains`

```
        SegmentID segment_id = std::stoull(kv_iter->Key().ToString().substr(segment_id_prefix.size()));
        if (segment_ids_set.contains(segment_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `create_index_info`

```
import column_def;
import create_index_info;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `create_index_ts`

```

Status TableMeta::GetIndexID(const std::string &index_name, std::string &index_key, std::string &index_id_str, TxnTimeStamp &create_index_ts) {

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `create_ts_`

```

    // table_snapshot_info->create_ts_ = table_info.create_ts_;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## D

### `DataDir`

```
    table_info.table_full_dir_ =
        std::make_shared<std::string>(fmt::format("{}/db_{}/tbl_{}", InfinityContext::instance().config()->DataDir(),...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `DelUnsealedSegmentID`

```

Status TableMeta::DelUnsealedSegmentID() {
    std::string unsealed_id_key = GetTableTag("unsealed_segment_id");
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Delete`

```
    for (const std::string &key : delete_keys) {
        Status status = kv_instance_->Delete(key);
        if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `DropFtIndexCacheByFtIndexCacheKey`

```
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog();
    Status status = new_catalog->DropFtIndexCacheByFtIndexCacheKey...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `DropSegmentKey`

```
        std::string drop_segment_ts{};
        kv_instance_->Get(KeyEncode::DropSegmentKey(db_id_str_, table_id_str_, segment_id), drop_segment_ts);
 ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `DropTableColumnKey`

```
            const std::string &column_value = column_kv[max_visible_column_index].second;
            kv_instance_->Get(KeyEncode::DropTableColumnKey(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `DropTableIndexKey`

```
    std::string drop_index_ts{};
    kv_instance_->Get(KeyEncode::DropTableIndexKey(db_id_str_, table_id_str_, index_name, max_commit_ts, index_id_str...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `data`

```
    // Create next index id;
    const std::string next_index_id_key = GetTableTag(NEXT_INDEX_ID.data());
    status = kv_instance_->Put(next_index_id...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `db_`

```

TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `db_id`

```

TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `db_id_`

```

TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `db_id_str`

```

TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `db_id_str_`

```
                     MetaCache *meta_cache)
    : begin_ts_(begin_ts), commit_ts_(commit_ts), kv_instance_(kv_instance), meta_cache_(meta_cache), db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `db_name`

```
    }
    table_detail.db_name_ = std::make_shared<std::string>(db_name_);
    table_detail.table_name_ = std::make_shared<std::string>(table_name_);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `db_name_`

```
    }
    table_detail.db_name_ = std::make_shared<std::string>(db_name_);
    table_detail.table_name_ = std::make_shared<std::string>(table_name_);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `default_values`

```
import :kv_store;
import :default_values;
import :logger;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `defs`

```
    std::unique_lock<std::mutex> lock(mtx_);
    if (column_defs_ == nullptr) {
        Status status = LoadColumnDefs();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `delete`

```
    kv_iter->Seek(segment_id_prefix);
    std::vector<std::string> delete_keys;
    while (kv_iter->Valid() && kv_iter->Key().starts_with(segment_id_p...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `delete_keys`

```
    kv_iter->Seek(segment_id_prefix);
    std::vector<std::string> delete_keys;
    while (kv_iter->Valid() && kv_iter->Key().starts_with(segment_id_p...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `drop_column_ts`

```
        if (max_visible_column_index != std::numeric_limits<size_t>::max()) {
            std::string drop_column_ts{};
            const std::string ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `drop_index_ts`

```

    std::string drop_index_ts{};
    kv_instance_->Get(KeyEncode::DropTableIndexKey(db_id_str_, table_id_str_, index_name, max_commit_ts, index_id_st...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `drop_segment_ts`

```

        std::string drop_segment_ts{};
        kv_instance_->Get(KeyEncode::DropSegmentKey(db_id_str_, table_id_str_, segment_id), drop_segment_ts);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `dump`

```
    //     std::string table_segment_ids_key = GetTableTag("segment_ids");
    //     std::string table_segment_ids_str = nlohmann::json::array().dump...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## E

### `ErrorCode`

```
        Status status = kv_instance_->Get(table_comment_key, table_comment);
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `else`

```
                iter = segment_ids1_->erase(iter);
            } else {
                ++iter;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `emplace`

```
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        index_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToSt...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `emplace_back`

```
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        index_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToSt...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `empty`

```

    if (index_kvs.empty()) {
        return Status::IndexNotExist(index_name);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `end`

```
Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `erase`

```
            if (segment_ids_set.contains(*iter)) {
                iter = segment_ids1_->erase(iter);
            } else {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## F

### `Fail`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // not found is ok
            LOG_ERROR(fmt::format("Fail to get table comment f...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `FromJson`

```
            if (drop_column_ts.empty() || std::stoull(drop_column_ts) > begin_ts_) {
                auto column_def = ColumnDef::FromJson(column_valu...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `false`

```
        txn_->AddMetaCache(std::make_shared<
                           MetaIndexCache>(db_id_, table_id_, index_name, std::stoull(index_id_str), max_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `fields`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `figure`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `find`

```
        size_t start = column_prefix.size();
        size_t end = column_key.find('|', start);
        std::string column_name = column_key.substr(sta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `first`

```
    for (size_t i = 0; i < index_kvs.size(); ++i) {
        TxnTimeStamp commit_ts = infinity::GetTimestampFromKey(index_kvs[i].first);
        if ((c...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `fmt`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // not found is ok
            LOG_ERROR(fmt::format("Fail to get table comment f...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `format`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // not found is ok
            LOG_ERROR(fmt::format("Fail to get table comment f...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `found`

```
        Status status = kv_instance_->Get(table_comment_key, table_comment);
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `from`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // not found is ok
            LOG_ERROR(fmt::format("Fail to get table comment f...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `ft_index_cache`

```
        if (index_def->index_type_ == IndexType::kFullText) {
            auto ft_index_cache = std::make_shared<TableIndexReaderCache>(db_id_str_, ta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `ft_index_cache_key`

```
Status TableMeta::AddFtIndexCache(std::shared_ptr<TableIndexReaderCache> ft_index_cache) {
    std::string ft_index_cache_key = GetTableTag("ft_index_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## G

### `Get`

```

Status TableMeta::GetComment(TableInfo &table_info) {
    if (!comment_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        if (!status.ok()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetBlockVisibleRange`

```
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts_, commit_ts_, state);
       ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetColumnDefByColumnName`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std:...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetColumnDefs`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs;
    std::tie(column_defs, status) = this->GetColumnDefs();
    if (!status.o...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetColumnIDByColumnName`

```

std::tuple<ColumnID, Status> TableMeta::GetColumnIDByColumnName(const std::string &column_name) {
    Status status;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetColumnKeyByColumnName`

```

std::tuple<std::string, Status> TableMeta::GetColumnKeyByColumnName(const std::string &column_name) const {
    std::vector<std::shared_ptr<ColumnDef...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetComm`

```

Status TableMeta::GetComment(TableInfo &table_info) {
    if (!comment_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetComment`

```

Status TableMeta::GetComment(TableInfo &table_info) {
    if (!comment_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetFtIndexCache`

```

Status TableMeta::GetFtIndexCache(std::shared_ptr<TableIndexReaderCache> &ft_index_cache) {
    std::string ft_index_cache_key = GetTableTag("ft_inde...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetIndex`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetIndexBase`

```
        TableIndexMeta table_index_meta(index_id_str, index_name_str, *this);
        auto [index_def, status] = table_index_meta.GetIndexBase();
    ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetIndexID`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetIndexIDs`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetIterator`

```
    std::string index_key_prefix = KeyEncode::CatalogIndexPrefix(db_id_str_, table_id_str_, index_name);
    auto iter2 = kv_instance_->GetIterator();...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetLastPartOfKey`

```
        for (size_t i = 0; i < column_kv.size(); ++i) {
            std::string commit_ts_str = GetLastPartOfKey(column_kv[i].first, '|');
           ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetNextColumnID`

```

Status TableMeta::GetNextColumnID(ColumnID &next_column_id) {
    if (!next_column_id_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetNextIndexID`

```

std::tuple<std::string, Status> TableMeta::GetNextIndexID() {
    std::string next_index_id_key = GetTableTag(NEXT_INDEX_ID.data());
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetNextRowID`

```

// Status TableMeta::GetNextRowID(RowID &next_row_id) {
//     SegmentID unsealed_segment_id = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetRowCnt1`

```
//     size_t seg_row_cnt = 0;
//     std::tie(seg_row_cnt, status) = segment_meta.GetRowCnt1();
//     if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = GetSegmentIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetTable`

```
    if (!comment_) {
        std::string table_comment_key = GetTableTag("comment");
        std::string table_comment;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetTableDetail`

```

Status TableMeta::GetTableDetail(TableDetail &table_detail) {
    TableInfo table_info;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetTableDir`

```

std::shared_ptr<std::string> TableMeta::GetTableDir() { return {std::make_shared<std::string>(table_id_str_)}; }

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetTableInfo`

```

Status TableMeta::GetTableInfo(TableInfo &table_info) {
    Status status;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetTableRowCount`

```

std::tuple<size_t, Status> TableMeta::GetTableRowCount() {
    Status status{};
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetTableSegments`

```

        segment_ids1_ = infinity::GetTableSegments(kv_instance_, db_id_str_, table_id_str_, begin_ts_, commit_ts_);
    }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetTableTag`

```
    if (!comment_) {
        std::string table_comment_key = GetTableTag("comment");
        std::string table_comment;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetTimestampFromKey`

```
    for (size_t i = 0; i < index_kvs.size(); ++i) {
        TxnTimeStamp commit_ts = infinity::GetTimestampFromKey(index_kvs[i].first);
        if ((c...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `GetUnsealedSegmentID`

```

Status TableMeta::GetUnsealedSegmentID(SegmentID &unsealed_segment_id) {
    if (!unsealed_segment_id_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `get`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // not found is ok
            LOG_ERROR(fmt::format("Fail to get table comment f...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `get_columns`

```
            if (table_cache.get() != nullptr) {
                column_defs_ = table_cache->get_columns();
                if (column_defs_ != nullptr...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `get_index_ids`

```
            if (table_cache.get() != nullptr) {
                auto [index_ids_ptr, index_names_ptr] = table_cache->get_index_ids();
                ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `get_segments`

```
            if (table_cache.get() != nullptr) {
                segment_ids1_ = table_cache->get_segments();
                if (segment_ids1_ != null...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## H

### `here`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## I

### `INVALID_COLUMN_ID`

```
    if (!status.ok()) {
        return {INVALID_COLUMN_ID, status};
    }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `IndexNotExist`

```
            if (index_cache->is_dropped()) {
                return Status::IndexNotExist(index_name);
            }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `IndexType`

```
        }
        if (index_def->index_type_ == IndexType::kFullText) {
            auto ft_index_cache = std::make_shared<TableIndexReaderCache>(db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `InfinityContext`

```
    table_info.table_full_dir_ =
        std::make_shared<std::string>(fmt::format("{}/db_{}/tbl_{}", InfinityContext::instance().config()->DataDir(),...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `InitSet`

```

Status TableMeta::InitSet(std::shared_ptr<TableDef> table_def) {
    Status status;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Invalidate`

```

Status TableMeta::InvalidateFtIndexCache() {
    std::string ft_index_cache_key = GetTableTag("ft_index_cache");
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `InvalidateFtIndexCache`

```

Status TableMeta::InvalidateFtIndexCache() {
    std::string ft_index_cache_key = GetTableTag("ft_index_cache");
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `IsReplay`

```
        TxnTimeStamp commit_ts = infinity::GetTimestampFromKey(index_kvs[i].first);
        if ((commit_ts <= begin_ts_ || (txn_ != nullptr && txn_->I...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `id_`

```

TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `ids`

```

Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `idx`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std:...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `import`

```

import :table_meta;
import :status;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index`

```
import :new_catalog;
import :table_index_meta;
import :segment_meta;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_cache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaIndexCache> index_cache = meta_cache_->GetIndex(db_id_, table_id_, index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_count`

```

    size_t index_count = index_id_strs_ptr->size();
    for (size_t idx = 0; idx < index_count; ++idx) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_def`

```
        TableIndexMeta table_index_meta(index_id_str, index_name_str, *this);
        auto [index_def, status] = table_index_meta.GetIndexBase();
    ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_id`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_id_str`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_id_strs`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_id_strs_`

```
Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_na...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_id_strs_ptr`

```
Status TableMeta::LoadSet() {
    std::vector<std::string> *index_id_strs_ptr = nullptr;
    std::vector<std::string> *index_name_strs_ptr = nullptr;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_ids_ptr`

```
            if (table_cache.get() != nullptr) {
                auto [index_ids_ptr, index_names_ptr] = table_cache->get_index_ids();
                ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_key`

```

Status TableMeta::GetIndexID(const std::string &index_name, std::string &index_key, std::string &index_id_str, TxnTimeStamp &create_index_ts) {

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_key_prefix`

```

    std::string index_key_prefix = KeyEncode::CatalogIndexPrefix(db_id_str_, table_id_str_, index_name);
    auto iter2 = kv_instance_->GetIterator()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_kv`

```

    std::vector<std::pair<std::string, std::string>> index_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_kvs`

```

    std::vector<std::pair<std::string, std::string>> index_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_kvs_map`

```
    std::vector<std::string> &index_names = *index_names_ptr;
    std::map<std::string, std::vector<std::pair<std::string, std::string>>> index_kvs_ma...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_name`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_name_str`

```
Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_na...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_name_strs_`

```
Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_na...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_name_strs_ptr`

```
    std::vector<std::string> *index_id_strs_ptr = nullptr;
    std::vector<std::string> *index_name_strs_ptr = nullptr;
    Status status = this->GetI...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_names`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_names_ptr`

```
            if (table_cache.get() != nullptr) {
                auto [index_ids_ptr, index_names_ptr] = table_cache->get_index_ids();
                ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_prefix`

```

    const std::string index_prefix = KeyEncode::CatalogTableIndexPrefix(db_id_str_, table_id_str_);
    auto iter = kv_instance_->GetIterator();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `index_type_`

```
        }
        if (index_def->index_type_ == IndexType::kFullText) {
            auto ft_index_cache = std::make_shared<TableIndexReaderCache>(db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `indexes`

```
    }
    LOG_DEBUG(fmt::format("LoadSet for table: {} with number of indexes: {}", table_id_str_, index_id_strs_ptr->size()));

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:table_meta.impl;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `infinity_context`

```
import :meta_info;
import :infinity_context;
import :storage;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:table_meta.impl;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `infinity_exception`

```
import :table_def;
import :infinity_exception;
import :meta_info;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `instance`

```
                     const std::string &table_name,
                     KVInstance *kv_instance,
                     TxnTimeStamp begin_ts,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `is_dropped`

```
        if (index_cache.get() != nullptr) {
            if (index_cache->is_dropped()) {
                return Status::IndexNotExist(index_name);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `is_link_files`

```

Status TableMeta::RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files) {
    for (const WalSegmentInfoV2 &...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `isn`

```
            }
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(kv_iter->Key().ToString(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `iter`

```
    std::string index_key_prefix = KeyEncode::CatalogIndexPrefix(db_id_str_, table_id_str_, index_name);
    auto iter2 = kv_instance_->GetIterator();...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `iter2`

```
    std::string index_key_prefix = KeyEncode::CatalogIndexPrefix(db_id_str_, table_id_str_, index_name);
    auto iter2 = kv_instance_->GetIterator();...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## J

### `json`

```
    //     std::string table_segment_ids_key = GetTableTag("segment_ids");
    //     std::string table_segment_ids_str = nlohmann::json::array().dump...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `KVInstance`

```
                     const std::string &table_name,
                     KVInstance *kv_instance,
                     TxnTimeStamp begin_ts,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Key`

```

    std::string index_key_prefix = KeyEncode::CatalogIndexPrefix(db_id_str_, table_id_str_, index_name);
    auto iter2 = kv_instance_->GetIterator()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `KeyEncode`

```

    std::string index_key_prefix = KeyEncode::CatalogIndexPrefix(db_id_str_, table_id_str_, index_name);
    auto iter2 = kv_instance_->GetIterator()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `key`

```
    if (!comment_) {
        std::string table_comment_key = GetTableTag("comment");
        std::string table_comment;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `kv_code`

```
import :status;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `kv_instance`

```
                     const std::string &table_name,
                     KVInstance *kv_instance,
                     TxnTimeStamp begin_ts,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `kv_instance_`

```
                     MetaCache *meta_cache)
    : begin_ts_(begin_ts), commit_ts_(commit_ts), kv_instance_(kv_instance), meta_cache_(meta_cache), db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `kv_iter`

```
    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str_, table_id_str_);
    auto kv_iter = kv_instance_->GetIterator()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :default_values;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `kv_utility`

```
import :block_meta;
import :kv_utility;
import :column_index_reader;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    }
    LOG_DEBUG(fmt::format("LoadSet for table: {} with number of indexes: {}", table_id_str_, index_id_strs_ptr->size()));

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LOG_ERROR`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // not found is ok
            LOG_ERROR(fmt::format("Fail to get table comment f...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LOG_TRACE`

```
            create_index_ts = index_cache->commit_ts();
            LOG_TRACE(
                fmt::format("Get table index meta from cache, db_id: {}...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LoadColumnDefs`

```
    if (column_defs_ == nullptr) {
        Status status = LoadColumnDefs();
        if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LoadIndexIDs`

```
    if (!index_id_strs_ || !index_name_strs_) {
        Status status = LoadIndexIDs();
        if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LoadNextColumnID`

```
    if (!next_column_id_) {
        Status status = LoadNextColumnID();
        if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LoadNextSegmentID`

```

// Status TableMeta::LoadNextSegmentID() {
//     std::string next_seg_id_key = GetTableTag("next_segment_id");
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LoadSet`

```

Status TableMeta::LoadSet() {
    std::vector<std::string> *index_id_strs_ptr = nullptr;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `LoadUnsealedSegmentID`

```

Status TableMeta::LoadUnsealedSegmentID() {
    std::string unsealed_seg_id_key = GetTableTag("unsealed_segment_id");
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `lock`

```
import :segment_meta;
import :block_meta;
import :kv_utility;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `lock_guard`

```
std::tuple<std::vector<SegmentID> *, Status> TableMeta::GetSegmentIDs1() {
    std::lock_guard<std::mutex> lock(mtx_);
    std::shared_ptr<MetaTableCa...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `logger`

```
import :default_values;
import :logger;
import :table_def;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> TableMeta::MapMetaToSnapShotInfo(const std::string &db_name, const std::string &table_name) {
...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `MetaCache`

```
                     TxnTimeStamp commit_ts,
                     MetaCache *meta_cache)
    : begin_ts_(begin_ts), commit_ts_(commit_ts), kv_instance...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `MetaIndexCache`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaIndexCache> index_cache = meta_cache_->GetIndex(db_id_, table_id_, index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `MetaTableCache`

```

    std::shared_ptr<MetaTableCache> table_cache{};
    if (column_defs_ == nullptr) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `make_shared`

```
    }
    table_info.table_comment_ = std::make_shared<std::string>(*comment_);
    return Status::OK();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `map`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs = std::make_shared<std::vector<std::shared_ptr<ColumnDef>>>();
    std::map<s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `max`

```

    size_t max_visible_index_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `max_commit_ts`

```
    size_t max_visible_index_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
    for (size_t i = 0; i < index_kvs.size...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `max_commit_ts_`

```

    // TxnTimeStamp max_commit_ts_{};
    // std::string table_entry_dir_{};
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `max_visible_column_index`

```
    for (const auto &[column_name, column_kv] : column_kvs_map) {
        size_t max_visible_column_index = std::numeric_limits<size_t>::max();
      ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `max_visible_index_index`

```

    size_t max_visible_index_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `message`

```
        if (!status.ok() && status.code() != ErrorCode::kNotFound) { // not found is ok
            LOG_ERROR(fmt::format("Fail to get table comment f...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `meta`

```

module infinity_core:table_meta.impl;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `meta_cache`

```
import :new_txn;
import :meta_cache;
import :new_txn_manager;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `meta_cache_`

```
                     MetaCache *meta_cache)
    : begin_ts_(begin_ts), commit_ts_(commit_ts), kv_instance_(kv_instance), meta_cache_(meta_cache), db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `meta_info`

```
import :infinity_exception;
import :meta_info;
import :infinity_context;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `move`

```
        }
        comment_ = std::move(table_comment);
    }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `mtx_`

```
std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std::...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `mutex`

```
std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std::...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## N

### `NEXT_COLUMN_ID`

```
    // Delete table column id;
    const std::string table_latest_column_id_key = GetTableTag(NEXT_COLUMN_ID.data());
    status = kv_instance_->Delet...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `NEXT_INDEX_ID`

```
    // Create next index id;
    const std::string next_index_id_key = GetTableTag(NEXT_INDEX_ID.data());
    status = kv_instance_->Put(next_index_id...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `NewCatalog`

```
    std::string ft_index_cache_key = GetTableTag("ft_index_cache");
    NewCatalog *new_catalog = InfinityContext::instance().storage()->new_catalog()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `NewTxn`

```

TableMeta::TableMeta(const std::string &db_id_str, const std::string &table_id_str, const std::string &table_name, NewTxn *txn)
    : txn_(txn), db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
            BlockMeta block_meta(block_id, segment_meta);
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisib...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Next`

```
        index_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToString());
        iter2->Next();
    }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Null`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `new_catalog`

```
import :storage;
import :new_catalog;
import :table_index_meta;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `new_txn`

```
import :column_index_reader;
import :new_txn;
import :meta_cache;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `new_txn_manager`

```
import :meta_cache;
import :new_txn_manager;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next`

```

    // Create the next segment id;
    const std::string table_latest_segment_id_key = GetTableTag("next_segment_id");
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_column_id`

```

Status TableMeta::GetNextColumnID(ColumnID &next_column_id) {
    if (!next_column_id_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_column_id_`

```
Status TableMeta::GetNextColumnID(ColumnID &next_column_id) {
    if (!next_column_id_) {
        Status status = LoadNextColumnID();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_column_id_str`

```
    std::string table_latest_column_id_key = GetTableTag(NEXT_COLUMN_ID.data());
    std::string next_column_id_str = fmt::format("{}", next_column_id...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_id_key`

```
//     next_segment_id_ = next_segment_id;
//     std::string next_id_key = GetTableTag("next_segment_id");
//     std::string next_id_str = fmt::form...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_id_str`

```
//     std::string next_id_key = GetTableTag("next_segment_id");
//     std::string next_id_str = fmt::format("{}", next_segment_id);
//     Status st...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_index_id`

```
    // Create next index id;
    const std::string next_index_id_key = GetTableTag(NEXT_INDEX_ID.data());
    status = kv_instance_->Put(next_index_id...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_index_id_key`

```
    // Create next index id;
    const std::string next_index_id_key = GetTableTag(NEXT_INDEX_ID.data());
    status = kv_instance_->Put(next_index_id...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_index_id_str`

```
    std::string next_index_id_key = GetTableTag(NEXT_INDEX_ID.data());
    std::string next_index_id_str;
    Status status = kv_instance_->Get(next_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_row_id`

```

// Status TableMeta::GetNextRowID(RowID &next_row_id) {
//     SegmentID unsealed_segment_id = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_seg_id_key`

```
// Status TableMeta::LoadNextSegmentID() {
//     std::string next_seg_id_key = GetTableTag("next_segment_id");
//     std::string next_seg_id_str;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_seg_id_str`

```
//     std::string next_seg_id_key = GetTableTag("next_segment_id");
//     std::string next_seg_id_str;
//     Status status = kv_instance_.Get(next_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_segment_id`

```
    // Create the next segment id;
    const std::string table_latest_segment_id_key = GetTableTag("next_segment_id");
    status = kv_instance_->Put(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `next_segment_id_`

```
//     }
//     next_segment_id_ = std::stoull(next_seg_id_str);
//     return Status::OK();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `nlohmann`

```
    //     std::string table_segment_ids_key = GetTableTag("segment_ids");
    //     std::string table_segment_ids_str = nlohmann::json::array().dump...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `nullopt`

```
    std::shared_ptr<MetaTableCache> table_cache{};
    if (index_id_strs_ == std::nullopt or index_name_strs_ == std::nullopt) {
        if (txn_ != n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `nullptr`

```
    : txn_(txn), db_id_str_(db_id_str), table_id_str_(table_id_str), table_name_(table_name) {
    if (txn == nullptr) {
        UnrecoverableError("N...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `number`

```
    }
    LOG_DEBUG(fmt::format("LoadSet for table: {} with number of indexes: {}", table_id_str_, index_id_strs_ptr->size()));

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `numeric_limits`

```

    size_t max_visible_index_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `offset`

```
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
            while (state.Next(offset, range)) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `out`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## P

### `Put`

```
    const std::string commit_ts_str = fmt::format("{}", commit_ts);
    return kv_instance_->Put(segment_id_key, commit_ts_str);
}
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `pair`

```

    std::vector<std::pair<std::string, std::string>> index_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `place`

```
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        index_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToSt...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `pointer`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `push_back`

```
            // the key is committed before the txn or the key isn't committed
            delete_keys.push_back(kv_iter->Key().ToString());
        }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## R

### `RemoveFtIndexCache`

```
    if (usage_flag == UsageFlag::kOther) {
        status = RemoveFtIndexCache();
        if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `RemoveSegmentIDs1`

```

Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `RestoreFromSnapshot`

```

Status TableMeta::RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files) {
    for (const WalSegmentInfoV2 &...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `RowID`

```

// Status TableMeta::GetNextRowID(RowID &next_row_id) {
//     SegmentID unsealed_segment_id = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `range`

```

            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `readonly`

```

    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaIndexCache> index_cache = meta_cache_->GetIndex(db_id_, table_id_, index_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `remove`

```
                UnrecoverableError(
                    fmt::format("Segment id: {} is not allowed to be removed. commit_ts: {}, begin_ts: {}", segmen...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `removed`

```
                UnrecoverableError(
                    fmt::format("Segment id: {} is not allowed to be removed. commit_ts: {}, begin_ts: {}", segmen...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `restore_table_snapshot_cmd`

```

Status TableMeta::RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files) {
    for (const WalSegmentInfoV2 &...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `return`

```
            LOG_ERROR(fmt::format("Fail to get table comment from kv store, key: {}, cause: {}", table_comment_key, status.message()));
            re...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `row_count`

```
    // SegmentID next_segment_id_{};
    // size_t row_count_{};
    // std::vector<std::shared_ptr<ColumnDef>> columns_{};
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `row_count_`

```
    // SegmentID next_segment_id_{};
    // size_t row_count_{};
    // std::vector<std::shared_ptr<ColumnDef>> columns_{};
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `row_id`

```
import third_party;
import row_id;
import column_def;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Seek`

```
    auto iter2 = kv_instance_->GetIterator();
    iter2->Seek(index_key_prefix);

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Segment`

```

Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SegmentID`

```

Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SegmentMeta`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        SegmentMeta segment_meta(segment_id, *this);
        std::vector<BlockID> *block_ids_ptr =...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SegmentNotExist`

```
        if (!drop_segment_ts.empty() && std::stoull(drop_segment_ts) <= begin_ts_) {
            return Status::SegmentNotExist(segment_id);
        }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SegmentSnapshotInfo`

```
    // std::vector<std::shared_ptr<ColumnDef>> columns_{};
    // std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SetBeginTS`

```

Status TableMeta::SetBeginTS(TxnTimeStamp begin_ts) {
    begin_ts_ = begin_ts;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SetNextColumnID`

```
    size_t column_size = table_def->column_count();
    status = SetNextColumnID(column_size);
    if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SetNextIndexID`

```

Status TableMeta::SetNextIndexID(const std::string &index_id_str) {
    std::string next_index_id_key = GetTableTag(NEXT_INDEX_ID.data());
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SetNextSegmentID`

```

// Status TableMeta::SetNextSegmentID(SegmentID next_segment_id) {
//     next_segment_id_ = next_segment_id;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `SetUnsealedSegmentID`

```

Status TableMeta::SetUnsealedSegmentID(SegmentID unsealed_segment_id) {
    unsealed_segment_id_ = unsealed_segment_id;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Status`

```

Status TableMeta::GetComment(TableInfo &table_info) {
    if (!comment_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `second`

```

    index_id_str = index_kvs[max_visible_index_index].second;
    index_key = index_kvs[max_visible_index_index].first;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `seg_row_cnt`

```
//     SegmentMeta segment_meta(unsealed_segment_id, *this);
//     size_t seg_row_cnt = 0;
//     std::tie(seg_row_cnt, status) = segment_meta.GetRow...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `seg_status`

```
    size_t row_count{};
    auto [segment_ids, seg_status] = GetSegmentIDs1();
    for (auto &segment_id : *segment_ids) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment`

```
import :table_index_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_count_`

```
    }
    table_info.segment_count_ = segment_ids_ptr->size();
    return Status::OK();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_id`

```

Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_id_`

```

    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str_, table_id_str_);
    auto kv_iter = kv_instance_->GetIterator(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_id_key`

```
Status TableMeta::AddSegmentWithID(TxnTimeStamp commit_ts, SegmentID segment_id) {
    const std::string segment_id_key = KeyEncode::CatalogTableSegme...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_id_prefix`

```

    std::string segment_id_prefix = KeyEncode::CatalogTableSegmentKeyPrefix(db_id_str_, table_id_str_);
    auto kv_iter = kv_instance_->GetIterator(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_ids`

```

Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_ids1_`

```

    if (segment_ids1_ != nullptr) {
        for (auto iter = segment_ids1_->begin(); iter != segment_ids1_->end();) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_ids_key`

```
    //     // Create segment ids
    //     std::string table_segment_ids_key = GetTableTag("segment_ids");
    //     std::string table_segment_ids_s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_ids_ptr`

```
    {
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = GetSegmentIDs1();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_ids_set`

```
Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_info`

```
Status TableMeta::RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files) {
    for (const WalSegmentInfoV2 &s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_infos_`

```
Status TableMeta::RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files) {
    for (const WalSegmentInfoV2 &s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_key`

```
    for (SegmentID segment_id : segment_ids) {
        std::string segment_key = KeyEncode::CatalogTableSegmentKey(db_id_str_, table_id_str_, segment_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_meta`

```
import :table_index_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_snapshot`

```
    // std::vector<std::shared_ptr<ColumnDef>> columns_{};
    // std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_snapshots_`

```
    // std::vector<std::shared_ptr<ColumnDef>> columns_{};
    // std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `segment_status`

```
        SegmentMeta segment_meta(segment_id, *this);
        auto [segment_snapshot, segment_status] = segment_meta.MapMetaToSnapShotInfo();
        i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `set`

```
Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `shared_ptr`

```
    if (txn_ != nullptr and txn_->readonly()) {
        std::shared_ptr<MetaIndexCache> index_cache = meta_cache_->GetIndex(db_id_, table_id_, index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `size`

```

    size_t max_visible_index_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `size_t`

```

    size_t max_visible_index_index = std::numeric_limits<size_t>::max();
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `sort`

```
    table_info.column_defs_ = *column_defs;
    std::sort(table_info.column_defs_.begin(),
              table_info.column_defs_.end(),
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `start`

```
    std::vector<std::pair<std::string, std::string>> index_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        ind...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `starts_with`

```
    std::vector<std::pair<std::string, std::string>> index_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        ind...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `state`

```
            BlockMeta block_meta(block_id, segment_meta);
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisib...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `status`

```
import :table_meta;
import :status;
import :kv_code;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `storage`

```
import :infinity_context;
import :storage;
import :new_catalog;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `store`

```
import :kv_code;
import :kv_store;
import :default_values;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `stoull`

```
      table_id_str_(table_id_str), table_name_(table_name) {
    db_id_ = std::stoull(db_id_str);
    table_id_ = std::stoull(table_id_str);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `string`

```

TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `substr`

```
        TxnTimeStamp commit_ts = std::stoull(kv_iter->Value().ToString());
        SegmentID segment_id = std::stoull(kv_iter->Key().ToString().substr...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## T

### `TODO`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableCacheColumnInfo`

```
    if (table_cache.get() != nullptr && txn_ != nullptr && txn_->readonly()) {
        txn_->AddCacheInfo(std::make_shared<TableCacheColumnInfo>(db_id...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableCacheIndexInfo`

```
    if (table_cache.get() != nullptr && txn_ != nullptr && txn_->readonly()) {
        txn_->AddCacheInfo(std::make_shared<TableCacheIndexInfo>(db_id_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableCacheSegmentInfo`

```
    if (table_cache.get() != nullptr && txn_ != nullptr && txn_->readonly()) {
        txn_->AddCacheInfo(std::make_shared<TableCacheSegmentInfo>(db_i...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableColumnKey`

```
    for (const auto &column : table_def->columns()) {
        const std::string column_key = KeyEncode::TableColumnKey(db_id_str_, table_id_str_, colu...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableColumnPrefix`

```

    const std::string table_column_prefix = KeyEncode::TableColumnPrefix(db_id_str_, table_id_str_);
    auto iter2 = kv_instance_->GetIterator();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableDef`

```

Status TableMeta::InitSet(std::shared_ptr<TableDef> table_def) {
    Status status;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableDetail`

```

Status TableMeta::GetTableDetail(TableDetail &table_detail) {
    TableInfo table_info;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableIndexMeta`

```
        const std::string &index_name_str = index_name_strs_ptr->at(idx);
        TableIndexMeta table_index_meta(index_id_str, index_name_str, *this)...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableIndexReaderCache`

```
        if (index_def->index_type_ == IndexType::kFullText) {
            auto ft_index_cache = std::make_shared<TableIndexReaderCache>(db_id_str_, ta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableIndexSnapshotInfo`

```
    // std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    // std::map<std::string, std::shared_ptr<TableIndexSnapshot...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableInfo`

```

Status TableMeta::GetComment(TableInfo &table_info) {
    if (!comment_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableMeta`

```

TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TableSnapshotInfo`

```

std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> TableMeta::MapMetaToSnapShotInfo(const std::string &db_name, const std::string &table_name) {
...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `ToJson`

```
        const std::string column_key = KeyEncode::TableColumnKey(db_id_str_, table_id_str_, column->name(), commit_ts_);
        status = kv_instance_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `ToString`

```
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        index_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToSt...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TxnID`

```
        txn_->AddMetaCache(std::make_shared<
                           MetaIndexCache>(db_id_, table_id_, index_name, std::stoull(index_id_str), max_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                     KVInstance *kv_instance,
                     TxnTimeStamp begin_ts,
                     TxnTimeStamp commit_ts,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table`

```

module infinity_core:table_meta.impl;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_cache`

```

    std::shared_ptr<MetaTableCache> table_cache{};
    if (column_defs_ == nullptr) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_column_key`

```
    while (iter2->Valid() && iter2->Key().starts_with(table_column_prefix)) {
        const std::string table_column_key = iter2->Key().ToString();
  ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_column_prefix`

```

    const std::string table_column_prefix = KeyEncode::TableColumnPrefix(db_id_str_, table_id_str_);
    auto iter2 = kv_instance_->GetIterator();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_comment`

```
    if (!comment_) {
        std::string table_comment_key = GetTableTag("comment");
        std::string table_comment;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_comment_`

```
    if (!comment_) {
        std::string table_comment_key = GetTableTag("comment");
        std::string table_comment;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_comment_key`

```
    if (!comment_) {
        std::string table_comment_key = GetTableTag("comment");
        std::string table_comment;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_def`

```
import :logger;
import :table_def;
import :infinity_exception;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_detail`

```

Status TableMeta::GetTableDetail(TableDetail &table_detail) {
    TableInfo table_info;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_entry_dir_`

```
    // TxnTimeStamp max_commit_ts_{};
    // std::string table_entry_dir_{};
    // ColumnID next_column_id_{};
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_full_dir_`

```

    table_info.table_full_dir_ =
        std::make_shared<std::string>(fmt::format("{}/db_{}/tbl_{}", InfinityContext::instance().config()->DataDir()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_id`

```
TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
                     const std::string &table...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_id_`

```
TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
                     const std::string &table...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_id_str`

```
TableMeta::TableMeta(const std::string &db_id_str,
                     const std::string &table_id_str,
                     const std::string &table...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_id_str_`

```
    : begin_ts_(begin_ts), commit_ts_(commit_ts), kv_instance_(kv_instance), meta_cache_(meta_cache), db_id_str_(db_id_str),
      table_id_str_(table...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_index_meta`

```
import :new_catalog;
import :table_index_meta;
import :segment_meta;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_index_snapshot`

```
    // std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    // std::map<std::string, std::shared_ptr<TableIndexSnapshot...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_index_snapshots_`

```
    // std::map<SegmentID, std::shared_ptr<SegmentSnapshotInfo>> segment_snapshots_{};
    // std::map<std::string, std::shared_ptr<TableIndexSnapshot...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_index_status`

```
        TableIndexMeta table_index_meta(index_id, index_name, *this);
        auto [table_index_snapshot, table_index_status] = table_index_meta.MapMe...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_info`

```

Status TableMeta::GetComment(TableInfo &table_info) {
    if (!comment_) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_latest_column_id_key`

```
    // Delete table column id;
    const std::string table_latest_column_id_key = GetTableTag(NEXT_COLUMN_ID.data());
    status = kv_instance_->Delet...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_latest_segment_id_key`

```
    // Create the next segment id;
    const std::string table_latest_segment_id_key = GetTableTag("next_segment_id");
    status = kv_instance_->Put(...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_meta`

```

module infinity_core:table_meta.impl;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_name`

```
                     const std::string &table_id_str,
                     const std::string &table_name,
                     KVInstance *kv_instance...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_name_`

```
    : begin_ts_(begin_ts), commit_ts_(commit_ts), kv_instance_(kv_instance), meta_cache_(meta_cache), db_id_str_(db_id_str),
      table_id_str_(table...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_segment_ids_key`

```
    //     // Create segment ids
    //     std::string table_segment_ids_key = GetTableTag("segment_ids");
    //     std::string table_segment_ids_s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_segment_ids_str`

```
    //     std::string table_segment_ids_key = GetTableTag("segment_ids");
    //     std::string table_segment_ids_str = nlohmann::json::array().dump...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `table_snapshot_info`

```
    // std::map<std::string, std::shared_ptr<TableIndexSnapshotInfo>> table_index_snapshots_{};
    std::shared_ptr<TableSnapshotInfo> table_snapshot_...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `tag`

```

std::string TableMeta::GetTableTag(const std::string &tag) const { return KeyEncode::CatalogTableTagKey(db_id_str_, table_id_str_, tag); }

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `tbl_`

```
    table_info.table_full_dir_ =
        std::make_shared<std::string>(fmt::format("{}/db_{}/tbl_{}", InfinityContext::instance().config()->DataDir(),...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `these`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `they`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;
import row_id;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `tie`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = GetSegmentIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `to_string`

```
            index_key = index_cache->index_key();
            index_id_str = std::to_string(index_cache->index_id());
            create_index_ts = in...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std:...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `two`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `txn`

```
import :column_index_reader;
import :new_txn;
import :meta_cache;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `txn_`

```
import :meta_cache;
import :new_txn_manager;

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `txn_id_`

```
std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> TableMeta::MapMetaToSnapShotInfo(const std::string &db_name, const std::string &table_name) {
 ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `txn_mgr`

```
    kv_instance_ = txn->kv_instance();
    meta_cache_ = txn->txn_mgr()->storage()->meta_cache();
    db_id_ = std::stoull(db_id_str);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## U

### `UninitSet`

```

Status TableMeta::UninitSet(UsageFlag usage_flag) {

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (txn == nullptr) {
        UnrecoverableError("Null txn pointer");
    }
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `UsageFlag`

```

Status TableMeta::UninitSet(UsageFlag usage_flag) {

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `u64`

```

u64 TableMeta::db_id() const { return db_id_; }

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unique_lock`

```
std::tuple<std::shared_ptr<ColumnDef>, Status> TableMeta::GetColumnDefByColumnName(const std::string &column_name, size_t *column_idx_ptr) {
    std::...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unordered_set`

```
Status TableMeta::RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids) {
    std::unordered_set<SegmentID> segment_ids_set(segment_ids.begin()...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unsealed`

```

    const std::string unsealed_seg_id_key = GetTableTag("unsealed_segment_id");
    status = kv_instance_->Delete(unsealed_seg_id_key);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unsealed_id_`

```
    unsealed_segment_id_ = unsealed_segment_id;
    std::string unsealed_id_key = GetTableTag("unsealed_segment_id");
    std::string unsealed_id_str ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unsealed_id_key`

```
    unsealed_segment_id_ = unsealed_segment_id;
    std::string unsealed_id_key = GetTableTag("unsealed_segment_id");
    std::string unsealed_id_str ...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unsealed_id_str`

```
    std::string unsealed_id_key = GetTableTag("unsealed_segment_id");
    std::string unsealed_id_str = fmt::format("{}", unsealed_segment_id);
    St...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unsealed_seg_id_key`

```

    const std::string unsealed_seg_id_key = GetTableTag("unsealed_segment_id");
    status = kv_instance_->Delete(unsealed_seg_id_key);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unsealed_seg_id_str`

```
    std::string unsealed_seg_id_key = GetTableTag("unsealed_segment_id");
    std::string unsealed_seg_id_str;
    Status status = kv_instance_->Get(u...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unsealed_segment_id`

```

    const std::string unsealed_seg_id_key = GetTableTag("unsealed_segment_id");
    status = kv_instance_->Delete(unsealed_seg_id_key);
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `unsealed_segment_id_`

```
    }
    unsealed_segment_id_ = std::stoull(unsealed_seg_id_str);
    return Status::OK();
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `usage_flag`

```

Status TableMeta::UninitSet(UsageFlag usage_flag) {

```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## V

### `Valid`

```
    std::vector<std::pair<std::string, std::string>> index_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        ind...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Value`

```
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        index_kvs.emplace_back(iter2->Key().ToString(), iter2->Value().ToSt...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `value`

```
import :kv_store;
import :default_values;
import :logger;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `vector`

```

Status TableMeta::GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names) {
    if (!index_id_strs_ || !index_n...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `WalCmdRestoreTableSnapshot`

```

Status TableMeta::RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files) {
    for (const WalSegmentInfoV2 &...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `WalSegmentInfoV2`

```
Status TableMeta::RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files) {
    for (const WalSegmentInfoV2 &s...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `while`

```
    std::vector<std::pair<std::string, std::string>> index_kvs;
    while (iter2->Valid() && iter2->Key().starts_with(index_key_prefix)) {
        ind...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `why`

```

    // TODO: remove these two fields and figure out why they are here in the first place
    // table_snapshot_info->begin_ts_ = begin_ts_;
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
