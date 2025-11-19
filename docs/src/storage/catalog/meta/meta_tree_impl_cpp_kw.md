# Keywords Index: meta_tree_impl.cpp

**Source:** `src/storage/catalog/meta/meta_tree_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `AddDbCacheNolock`

```
        std::shared_ptr<DbCache> db_cache = meta_db_object->RestoreDbCache(storage_ptr);
        system_cache->AddDbCacheNolock(db_cache);
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `AddTableCacheNolock`

```
        std::shared_ptr<TableCache> table_cache = meta_table_object->RestoreTableCache(storage_ptr);
        db_cache->AddTableCacheNolock(table_cache...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `all`

```
    size_t meta_count = meta_keys_ref.size();
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `attach`

```

    // Get all tables and attach to the db
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `auto`

```
    meta_tree->metas_ = std::move(meta_keys);
    auto &meta_keys_ref = meta_tree->metas_;
    size_t meta_count = meta_keys_ref.size();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Block`

```
        switch (meta_key->type_) {
            case MetaType::kBlock: {
                auto block_key = static_cast<BlockMetaKey *>(meta_key.get());
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BlockExistInMetas`

```

bool MetaTree::BlockExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id, BlockID block_id) const {
    r...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BlockID`

```
    TableMetaKey *table_meta_key = static_cast<TableMetaKey *>(meta_key_.get());
    BlockID current_block_id = segment_object->GetCurrentBlockID();
 ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BlockLock`

```
    {
        std::shared_ptr<BlockLock> block_lock{};
        NewCatalog *new_catalog = storage_ptr->new_catalog();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BlockMetaKey`

```
            case MetaType::kBlock: {
                auto block_key = static_cast<BlockMetaKey *>(meta_key.get());
                auto db_iter = meta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BlockTagMetaKey`

```
            case MetaType::kBlockTag: {
                auto block_tag = static_cast<BlockTagMetaKey *>(meta_key.get());
                auto db_iter ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BlockVersion`

```
                                               current_block_id,
                                               BlockVersion::PATH);
    BufferObj *ve...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BufferHandle`

```
    }
    BufferHandle buffer_handle = version_buffer->Load();
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.Ge...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BufferManager`

```
    BlockID current_block_id = segment_object->GetCurrentBlockID();
    BufferManager *buffer_mgr_ptr = storage_ptr->buffer_manager();
    Config *con...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `BufferObj`

```
                                               BlockVersion::PATH);
    BufferObj *version_buffer = buffer_mgr_ptr->GetBufferObject(version_filepath);...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `back`

```
    for (const auto &tag_pair : system_tag_map_) {
        json_res["system_tags"].push_back({{"tag_name", tag_pair.first}, {"value", tag_pair.second}...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `begin`

```
    }
    std::sort(segments.begin(), segments.end());
    SegmentID next_segment_id = segments.empty() ? 0 : segments.back() + 1;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `blk_`

```
    Config *config_ptr = storage_ptr->config();
    std::string version_filepath = fmt::format("{}/db_{}/tbl_{}/seg_{}/blk_{}/{}",
                   ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block`

```
import :buffer_manager;
import :block_version;
import :buffer_handle;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_count`

```
    auto segment_object = static_cast<MetaSegmentObject *>(seg_iter->second.get());
    size_t block_count = segment_object->block_map_.size();
    if...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_dic_`

```
                auto *block_meta = static_cast<BlockMetaKey *>(meta.get());
                block_dic_.emplace(block_meta->db_id_str_, block_meta->tab...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_id`

```
                auto &block_map = segment_object->block_map_;
                block_map.emplace(block_key->block_id_, block_object);
                b...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_id_`

```
                auto &block_map = segment_object->block_map_;
                block_map.emplace(block_key->block_id_, block_object);
                b...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_iter`

```
                auto &block_map = segment_object->block_map_;
                auto block_iter = block_map.find(block_tag->block_id_);
                ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_key`

```
            case MetaType::kBlock: {
                auto block_key = static_cast<BlockMetaKey *>(meta_key.get());
                auto db_iter = meta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_lock`

```
    {
        std::shared_ptr<BlockLock> block_lock{};
        NewCatalog *new_catalog = storage_ptr->new_catalog();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_lock_key`

```
        NewCatalog *new_catalog = storage_ptr->new_catalog();
        std::string block_lock_key = KeyEncode::CatalogTableSegmentBlockTagKey(table_met...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_map`

```
                auto block_object = std::make_shared<MetaBlockObject>(meta_key);
                auto &block_map = segment_object->block_map_;
       ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_map_`

```
                auto block_object = std::make_shared<MetaBlockObject>(meta_key);
                auto &block_map = segment_object->block_map_;
       ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_meta`

```
            case MetaType::kBlock: {
                auto *block_meta = static_cast<BlockMetaKey *>(meta.get());
                block_dic_.emplace(bl...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_object`

```
                auto *segment_object = static_cast<MetaSegmentObject *>(segment_iter->second.get());
                auto block_object = std::make_sha...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_pair`

```
    nlohmann::json json_res = meta_key_->ToJson();
    for (const auto &block_pair : block_map_) {
        json_res["blocks"].push_back(block_pair.sec...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_tag`

```
            case MetaType::kBlockTag: {
                auto block_tag = static_cast<BlockTagMetaKey *>(meta_key.get());
                auto db_iter ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `block_version`

```
import :buffer_manager;
import :block_version;
import :buffer_handle;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `blocks`

```

    // Get all blocks and attach to segment
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `bool`

```

bool MetaTree::PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str) {
    switch (tag) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `break`

```
                }
                break;
            }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `buffer_handle`

```
import :block_version;
import :buffer_handle;
import :new_catalog;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `buffer_manager`

```
import :config;
import :buffer_manager;
import :block_version;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `buffer_mgr_ptr`

```
    BlockID current_block_id = segment_object->GetCurrentBlockID();
    BufferManager *buffer_mgr_ptr = storage_ptr->buffer_manager();
    Config *con...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `buffer_obj`

```
import :logger;
import :buffer_obj;
import :storage;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Can`

```
    } else {
        UnrecoverableError(fmt::format("Can't find 'latest database id' in system tag"));
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `CatalogTableSegmentBlockTagKey`

```
        NewCatalog *new_catalog = storage_ptr->new_catalog();
        std::string block_lock_key = KeyEncode::CatalogTableSegmentBlockTagKey(table_met...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Check`

```

                // Check if duplicated
                if (db_names.contains(db_key->db_name_)) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `CheckData`

```

bool MetaTree::CheckData(const std::string &path) {
    Prepare();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `CheckMetaDataMapping`

```

std::vector<std::string> MetaTree::CheckMetaDataMapping(CheckStmtType tag, std::optional<std::string> db_table_str) {
    const auto *pm = InfinityCo...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `CheckStmtType`

```

bool MetaTree::PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str) {
    switch (tag) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ChunkID`

```
            std::shared_ptr<SegmentIndexCache> segment_index_cache = std::make_shared<SegmentIndexCache>(segment_id);
            ChunkID max_chunk_id...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ChunkIndexExistInMetas`

```

bool MetaTree::ChunkIndexExistInMetas(const std::string &db_id_str,
                                      const std::string &table_id_str,
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ChunkIndexMetaKey`

```
            case MetaType::kChunkIndex: {
                auto chunk_index_key = static_cast<ChunkIndexMetaKey *>(meta_key.get());
                aut...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ColumnExistInMetas`

```

bool MetaTree::ColumnExistInMetas(const std::string &db_id_str, const std::string &table_id_str, ColumnID column_id) const {
    return column_dic_.c...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ColumnID`

```
                simdjson::document doc = parser.iterate(json_pad);
                auto meta_column_id = (ColumnID)doc["column_definition"]["column_id...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Config`

```
    BufferManager *buffer_mgr_ptr = storage_ptr->buffer_manager();
    Config *config_ptr = storage_ptr->config();
    std::string version_filepath = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `CurrentTS`

```

    TxnTimeStamp current_ts = storage_ptr->new_txn_manager()->CurrentTS();
    KVStore *kv_store = storage_ptr->new_catalog()->kv_store();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `case`

```
        switch (meta_key->type_) {
            case MetaType::kDB: {
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `catalog_cache`

```
import :kv_code;
import :catalog_cache;
import :kv_utility;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `catch`

```
            next_db_id = std::stoull(tag_iter->second);
        } catch (const std::exception &e) {
            UnrecoverableError(fmt::format("Latest...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `cause`

```
        } catch (const std::exception &e) {
            UnrecoverableError(fmt::format("Latest database id is invalid: {}, cause: {}", tag_iter->secon...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `check_statement`

```

import check_statement;
import internal_types;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk`

```

    // Get all chunk indexes and attach to segment index
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_`

```
            case MetaType::kChunkIndex: {
                auto chunk_index_key = static_cast<ChunkIndexMetaKey *>(meta_key.get());
                aut...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_id`

```
                auto &chunk_map = segment_index_object->chunk_map_;
                chunk_map.emplace(chunk_index_key->chunk_id_, meta_key);
         ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_id_`

```
                auto &chunk_map = segment_index_object->chunk_map_;
                chunk_map.emplace(chunk_index_key->chunk_id_, meta_key);
         ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_index_dic_`

```
                auto *chunk_index_meta = static_cast<ChunkIndexMetaKey *>(meta.get());
                chunk_index_dic_.emplace(chunk_index_meta->db_i...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_index_key`

```
            case MetaType::kChunkIndex: {
                auto chunk_index_key = static_cast<ChunkIndexMetaKey *>(meta_key.get());
                aut...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_index_meta`

```
            case MetaType::kChunkIndex: {
                auto *chunk_index_meta = static_cast<ChunkIndexMetaKey *>(meta.get());
                chunk...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_index_pair`

```
            ChunkID max_chunk_id = 0;
            for (const auto &chunk_index_pair : segment_index_obj->chunk_map_) {
                ChunkID chunk_i...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_map`

```
                auto *segment_index_object = static_cast<MetaSegmentIndexObject *>(segment_index_iter->second.get());
                auto &chunk_map ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_map_`

```
                auto *segment_index_object = static_cast<MetaSegmentIndexObject *>(segment_index_iter->second.get());
                auto &chunk_map ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunk_pair`

```
    nlohmann::json json_res = meta_key_->ToJson();
    for (const auto &chunk_pair : chunk_map_) {
        json_res["chunks"].push_back(chunk_pair.sec...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `chunks`

```
    for (const auto &chunk_pair : chunk_map_) {
        json_res["chunks"].push_back(chunk_pair.second->ToJson());
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `col`

```

    // Get all table segments / table tag / table index / table column and attach them to the table
    for (size_t idx = 0; idx < meta_count; ++idx)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `col_`

```
    Prepare();
    static const re2::RE2 regex_column(R"(^(?:db_(\d+)/tbl_(\d+)/seg_(\d+)/blk_(\d+)/(?:version|(\d+)\.col|col_(\d+)_out))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column`

```

    // Get all table segments / table tag / table index / table column and attach them to the table
    for (size_t idx = 0; idx < meta_count; ++idx)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column_definition`

```
                simdjson::document doc = parser.iterate(json_pad);
                auto meta_column_id = (ColumnID)doc["column_definition"]["column_id...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column_dic_`

```
                auto meta_column_id = (ColumnID)doc["column_definition"]["column_id"].get<ColumnID>();
                column_dic_.emplace(column_meta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column_id`

```
                simdjson::document doc = parser.iterate(json_pad);
                auto meta_column_id = (ColumnID)doc["column_definition"]["column_id...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column_map`

```
                auto *table_object = static_cast<MetaTableObject *>(table_iter->second.get());
                auto &column_map = table_object->column...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column_map_`

```
                auto *table_object = static_cast<MetaTableObject *>(table_iter->second.get());
                auto &column_map = table_object->column...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column_meta`

```
            case MetaType::kTableColumn: {
                auto table_column_meta_key = static_cast<TableColumnMetaKey *>(meta_key.get());
           ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column_name_`

```
                auto &column_map = table_object->column_map_;
                column_map.emplace(table_column_meta_key->column_name_, meta_key);
     ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `column_pair`

```
    nlohmann::json json_res = meta_key_->ToJson();
    for (const auto &column_pair : column_map_) {
        json_res["columns"].push_back(column_pair...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `columns`

```
    for (const auto &column_pair : column_map_) {
        json_res["columns"].push_back(column_pair.second->ToJson());
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `compacted`

```
                if (segment_iter == segment_map.end()) {
                    // Segment is compacted
                    std::string error_msg = fmt::...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `config`

```
import :storage;
import :config;
import :buffer_manager;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `config_ptr`

```
    BufferManager *buffer_mgr_ptr = storage_ptr->buffer_manager();
    Config *config_ptr = storage_ptr->config();
    std::string version_filepath = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `contains`

```
                // Check if duplicated
                if (db_names.contains(db_key->db_name_)) {
                    UnrecoverableError(fmt::format("...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `continue`

```
                    // DB is dropped
                    continue;
                }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `current_block_id`

```
    TableMetaKey *table_meta_key = static_cast<TableMetaKey *>(meta_key_.get());
    BlockID current_block_id = segment_object->GetCurrentBlockID();
 ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `current_ts`

```

    TxnTimeStamp current_ts = storage_ptr->new_txn_manager()->CurrentTS();
    KVStore *kv_store = storage_ptr->new_catalog()->kv_store();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## D

### `DBMetaKey`

```
            case MetaType::kDB: {
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
                auto db_object = std::make_s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `DBTagMetaKey`

```
            case MetaType::kDBTag: {
                auto db_tag_key = static_cast<DBTagMetaKey *>(meta_key.get());
                auto db_iter = met...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `DEFAULT_BLOCK_CAPACITY`

```
    }
    size_t segment_row_count = (block_count - 1) * DEFAULT_BLOCK_CAPACITY + row_cnt;
    return segment_row_count;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `DataDir`

```
    std::string version_filepath = fmt::format("{}/db_{}/tbl_{}/seg_{}/blk_{}/{}",
                                               config_ptr->DataDir(...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `DbCache`

```
        MetaDBObject *meta_db_object = static_cast<MetaDBObject *>(db_pair.second.get());
        std::shared_ptr<DbCache> db_cache = meta_db_object->...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Duplicate`

```
                if (db_names.contains(db_key->db_name_)) {
                    UnrecoverableError(fmt::format("Duplicate db name: {}, idx: {}", db_key...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `data`

```
    for (const auto &db_pair : db_map_) {
        json_res["databases"].push_back(db_pair.second->ToJson());
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `data_dir`

```
    std::unordered_set<std::string> data_path_set;
    std::filesystem::path data_dir = InfinityContext::instance().config()->DataDir();

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `data_mismatch_entry`

```

    std::vector<std::string> data_mismatch_entry;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `data_path_set`

```
std::unordered_set<std::string> MetaTree::GetDataVfsPathSet() {
    std::unordered_set<std::string> data_path_set;
    const auto *pm = InfinityContex...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `database`

```
    for (const auto &db_pair : db_map_) {
        json_res["databases"].push_back(db_pair.second->ToJson());
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `databases`

```
    for (const auto &db_pair : db_map_) {
        json_res["databases"].push_back(db_pair.second->ToJson());
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_`

```
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_cache`

```
        MetaDBObject *meta_db_object = static_cast<MetaDBObject *>(db_pair.second.get());
        std::shared_ptr<DbCache> db_cache = meta_db_object->...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_id`

```
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_id_str`

```
                auto db_object = std::make_shared<MetaDBObject>(meta_key);
                meta_tree->db_map_.emplace(db_key->db_id_str_, db_object);

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_id_str_`

```
                auto db_object = std::make_shared<MetaDBObject>(meta_key);
                meta_tree->db_map_.emplace(db_key->db_id_str_, db_object);

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_ids`

```
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_iter`

```
                auto db_tag_key = static_cast<DBTagMetaKey *>(meta_key.get());
                auto db_iter = meta_tree->db_map_.find(db_tag_key->db_i...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_key`

```
            case MetaType::kDB: {
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
                auto db_object = std::make_s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_map_`

```
                auto db_object = std::make_shared<MetaDBObject>(meta_key);
                meta_tree->db_map_.emplace(db_key->db_id_str_, db_object);

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_name_`

```
                // Check if duplicated
                if (db_names.contains(db_key->db_name_)) {
                    UnrecoverableError(fmt::format("...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_names`

```
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_object`

```
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
                auto db_object = std::make_shared<MetaDBObject>(meta_key);
   ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_pair`

```

    for (const auto &db_pair : db_map_) {
        json_res["databases"].push_back(db_pair.second->ToJson());
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_table_str`

```

bool MetaTree::PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str) {
    switch (tag) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `db_tag_key`

```
            case MetaType::kDBTag: {
                auto db_tag_key = static_cast<DBTagMetaKey *>(meta_key.get());
                auto db_iter = met...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `dbs`

```
    size_t meta_count = meta_keys_ref.size();
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `default`

```
import :infinity_exception;
import :default_values;
import :logger;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :logger;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `dic`

```
                auto *segment_meta = static_cast<const SegmentMetaKey *>(meta.get());
                segment_dic_.emplace(segment_meta->db_id_str_, s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `doc`

```
                simdjson::parser parser;
                simdjson::document doc = parser.iterate(json);
                std::string object_key = doc["...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `document`

```
                simdjson::parser parser;
                simdjson::document doc = parser.iterate(json);
                std::string object_key = doc["...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `dropped`

```
                    LOG_WARN(error_msg);
                    // DB is dropped
                    continue;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `dump`

```
                auto *column_meta = static_cast<TableColumnMetaKey *>(meta.get());
                simdjson::padded_string json_pad(column_meta->ToJso...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `duplicated`

```

                // Check if duplicated
                if (db_names.contains(db_key->db_name_)) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `else`

```
                    UnrecoverableError(fmt::format("Duplicate db name: {}, idx: {}", db_key->ToString(), idx));
                } else {
             ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `emplace`

```
                auto db_object = std::make_shared<MetaDBObject>(meta_key);
                meta_tree->db_map_.emplace(db_key->db_id_str_, db_object);

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `emplace_back`

```
        if (CheckData(path) && PathFilter(path, tag, db_table_str)) {
            data_mismatch_entry.emplace_back(path);
        }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `empty`

```
    std::sort(segments.begin(), segments.end());
    SegmentID next_segment_id = segments.empty() ? 0 : segments.back() + 1;
    return next_segment_i...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `end`

```
                auto iter = meta_tree->db_map_.find(table_key->db_id_str_);
                if (iter == meta_tree->db_map_.end()) {
                  ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `entity`

```
        case CheckStmtType::kInvalid: {
            UnrecoverableError("Invalid entity tag");
        }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `entry`

```

    for (const auto &entry : std::filesystem::recursive_directory_iterator{data_dir}) {
        if (entry.is_regular_file()) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `error_msg`

```
                if (iter == meta_tree->db_map_.end()) {
                    std::string error_msg = fmt::format("DB not found for table: {}, idx: {}",...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `exception`

```
import :infinity_context;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## F

### `FullMatch`

```

    if (re2::RE2::FullMatch(path, regex_column, &sp1, &sp2, &sp3, &sp4, &sp5, &sp6)) {
        // db_{1}, tbl_{2}, seg_{3}, blk_{4}, {5}.col, col_{6}...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `false`

```
        default:
            return false;
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `files`

```
    const auto *pm = InfinityContext::instance().storage()->buffer_manager()->persistence_manager();
    for (auto files = pm->GetAllFiles(); const au...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `filesystem`

```
    std::unordered_set<std::string> data_path_set;
    std::filesystem::path data_dir = InfinityContext::instance().config()->DataDir();

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `find`

```

                auto iter = meta_tree->db_map_.find(table_key->db_id_str_);
                if (iter == meta_tree->db_map_.end()) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `first`

```
    for (const auto &tag_pair : system_tag_map_) {
        json_res["system_tags"].push_back({{"tag_name", tag_pair.first}, {"value", tag_pair.second}...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `fmt`

```
                if (db_names.contains(db_key->db_name_)) {
                    UnrecoverableError(fmt::format("Duplicate db name: {}, idx: {}", db_key...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `format`

```
                if (db_names.contains(db_key->db_name_)) {
                    UnrecoverableError(fmt::format("Duplicate db name: {}, idx: {}", db_key...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `found`

```
                if (iter == meta_tree->db_map_.end()) {
                    std::string error_msg = fmt::format("DB not found for table: {}, idx: {}",...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `from`

```
    if (version_buffer == nullptr) {
        UnrecoverableError(fmt::format("Can't get version from: {}", version_filepath));
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ft_`

```

    static const re2::RE2 regex_index(R"(^(?:db_(\d+)/tbl_(\d+)/idx_(\d+)/seg_(\d+)/(?:chunk_(\d+)\.idx|ft_(\d+)\.(\w+)))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## G

### `Get`

```
    size_t meta_count = meta_keys_ref.size();
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetAllFiles`

```
    const auto *pm = InfinityContext::instance().storage()->buffer_manager()->persistence_manager();
    for (auto files = pm->GetAllFiles(); const au...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetBlockLock`

```
                                                                               "lock");
        Status status = new_catalog->GetBlockLock(block_lock_k...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetBufferObject`

```
                                               BlockVersion::PATH);
    BufferObj *version_buffer = buffer_mgr_ptr->GetBufferObject(version_filepath);...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetCurrentBlockID`

```
    TableMetaKey *table_meta_key = static_cast<TableMetaKey *>(meta_key_.get());
    BlockID current_block_id = segment_object->GetCurrentBlockID();
 ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetCurrentSegmentRowCount`

```

size_t MetaTableObject::GetCurrentSegmentRowCount(Storage *storage_ptr) const {
    if (segment_map_.empty()) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetData`

```
    BufferHandle buffer_handle = version_buffer->Load();
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.GetData(...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetDataVfsOffPathSet`

```

std::unordered_set<std::string> MetaTree::GetDataVfsOffPathSet() {
    std::unordered_set<std::string> data_path_set;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetDataVfsPathSet`

```

std::unordered_set<std::string> MetaTree::GetDataVfsPathSet() {
    std::unordered_set<std::string> data_path_set;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetInstance`

```
    KVStore *kv_store = storage_ptr->new_catalog()->kv_store();
    auto kv_instance_ptr = kv_store->GetInstance();
    for (const auto &segment_pair ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetNextSegmentID`

```

SegmentID MetaTableObject::GetNextSegmentID() const {
    std::vector<SegmentID> segments;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetRowCount`

```
        std::shared_lock lock(block_lock->mtx_);
        row_cnt = block_version->GetRowCount();
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetSegmentRowCount`

```
        } else {
            size_t segment_row_count = infinity::GetSegmentRowCount(kv_instance_ptr.get(),
                                          ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetTableName`

```

// const std::string &MetaTableObject::GetTableName() const {
//     TableMetaKey *table_meta_key = static_cast<TableMetaKey *>(meta_key_.get());
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `GetUnsealedSegmentID`

```

SegmentID MetaTableObject::GetUnsealedSegmentID() const {
    auto meta_iter = tag_map_.find("unsealed_segment_id");
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `get`

```
            case MetaType::kDB: {
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
                auto db_object = std::make_s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## I

### `INVALID_BLOCK_ID`

```
    SegmentID segment_id = INVALID_SEGMENT_ID;
    BlockID block_id = INVALID_BLOCK_ID;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `INVALID_SEGMENT_ID`

```

    SegmentID unsealed_segment_id{INVALID_SEGMENT_ID};
    try {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `IndexExistInMetas`

```

bool MetaTree::IndexExistInMetas(const std::string &db_id_str, const std::string &table_id_str, const std::string &index_id_str) const {
    return i...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `InfinityContext`

```
    std::unordered_set<std::string> data_path_set;
    const auto *pm = InfinityContext::instance().storage()->buffer_manager()->persistence_manager()...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Invalid`

```
        }
        case CheckStmtType::kInvalid: {
            UnrecoverableError("Invalid entity tag");
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `idx`

```
    std::unordered_set<std::string> db_names, db_ids;
    for (size_t idx = 0; idx < meta_count; ++idx) {
        const std::shared_ptr<MetaKey> &meta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `idx_`

```

    static const re2::RE2 regex_index(R"(^(?:db_(\d+)/tbl_(\d+)/idx_(\d+)/seg_(\d+)/(?:chunk_(\d+)\.idx|ft_(\d+)\.(\w+)))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `import`

```

import :meta_tree;
import :infinity_context;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `include`

```

#include <ranges>

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index`

```

    // Get all table segments / table tag / table index / table column and attach them to the table
    for (size_t idx = 0; idx < meta_count; ++idx)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_cache_map_`

```
            segment_index_cache->next_chunk_id_ = max_chunk_id + 1;
            table_index_cache->segment_index_cache_map_.emplace(segment_id, segmen...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_dic_`

```
                auto *index_meta = static_cast<TableIndexMetaKey *>(meta.get());
                index_dic_.emplace(index_meta->db_id_str_, index_meta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_id`

```
                auto &index_map = table_object->index_map_;
                index_map.emplace(table_index_meta_key->index_id_str_, table_index_object)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_id_str`

```
                auto &index_map = table_object->index_map_;
                index_map.emplace(table_index_meta_key->index_id_str_, table_index_object)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_id_str_`

```
                auto &index_map = table_object->index_map_;
                index_map.emplace(table_index_meta_key->index_id_str_, table_index_object)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_map`

```
                auto *table_object = static_cast<MetaTableObject *>(table_iter->second.get());
                auto &index_map = table_object->index_m...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_map_`

```
                auto *table_object = static_cast<MetaTableObject *>(table_iter->second.get());
                auto &index_map = table_object->index_m...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_meta`

```
            case MetaType::kTableIndex: {
                auto table_index_meta_key = static_cast<TableIndexMetaKey *>(meta_key.get());
              ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_name`

```
    for (const auto &index_pair : index_map_) {
        const std::string &index_name = index_pair.first;
        MetaTableIndexObject *table_index_ob...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_name_`

```
    }
    std::shared_ptr<TableIndexCache> table_index_cache = std::make_shared<TableIndexCache>(db_id, table_id, index_id, table_index_key->index_nam...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `index_pair`

```
    }
    for (const auto &index_pair : index_map_) {
        json_res["indexes"].push_back(index_pair.second->ToJson());
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `indexes`

```

    // Get all segment indexes and attach to table index
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:meta_tree.impl;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `infinity_context`

```
import :meta_tree;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:meta_tree.impl;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `infinity_type`

```
import :utility;
import :infinity_type;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `instance`

```
    KVStore *kv_store = storage_ptr->new_catalog()->kv_store();
    auto kv_instance_ptr = kv_store->GetInstance();
    for (const auto &segment_pair ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `internal_types`

```
import check_statement;
import internal_types;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `invalid`

```
        } catch (const std::exception &e) {
            UnrecoverableError(fmt::format("Latest database id is invalid: {}, cause: {}", tag_iter->secon...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `is_regular_file`

```
    for (const auto &entry : std::filesystem::recursive_directory_iterator{data_dir}) {
        if (entry.is_regular_file()) {
            auto relati...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `iter`

```

                auto iter = meta_tree->db_map_.find(table_key->db_id_str_);
                if (iter == meta_tree->db_map_.end()) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `iterate`

```
                simdjson::parser parser;
                simdjson::document doc = parser.iterate(json);
                std::string object_key = doc["...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## J

### `json`

```
                auto pm_path_key = static_cast<PmObjectMetaKey *>(meta_key.get());
                simdjson::padded_string json(pm_path_key->value_);
...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `json_pad`

```
                auto *column_meta = static_cast<TableColumnMetaKey *>(meta.get());
                simdjson::padded_string json_pad(column_meta->ToJso...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `json_res`

```
nlohmann::json MetaTree::ToJson() const {
    nlohmann::json json_res;
    for (const auto &tag_pair : system_tag_map_) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## K

### `KEY_EMPTY`

```
                std::string object_key = doc["obj_key"].get<std::string>();
                if (object_key == "KEY_EMPTY") {
                    conti...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `KVStore`

```
    TxnTimeStamp current_ts = storage_ptr->new_txn_manager()->CurrentTS();
    KVStore *kv_store = storage_ptr->new_catalog()->kv_store();
    auto kv...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `KeyEncode`

```
        NewCatalog *new_catalog = storage_ptr->new_catalog();
        std::string block_lock_key = KeyEncode::CatalogTableSegmentBlockTagKey(table_met...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `key`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `keys`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `kv_code`

```
import :status;
import :kv_code;
import :catalog_cache;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `kv_instance_ptr`

```
    KVStore *kv_store = storage_ptr->new_catalog()->kv_store();
    auto kv_instance_ptr = kv_store->GetInstance();
    for (const auto &segment_pair ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `kv_store`

```
import :kv_utility;
import :kv_store;
import :new_txn_manager;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `kv_utility`

```
import :catalog_cache;
import :kv_utility;
import :kv_store;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `LOG_WARN`

```
                    std::string error_msg = fmt::format("DB not found for table: {}, idx: {}", table_key->ToString(), idx);
                    LOG_WA...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Latest`

```
        } catch (const std::exception &e) {
            UnrecoverableError(fmt::format("Latest database id is invalid: {}, cause: {}", tag_iter->secon...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ListTables`

```

// std::vector<MetaTableObject *> MetaTree::ListTables() const {
//     std::vector<MetaTableObject *> tables;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Load`

```
    }
    BufferHandle buffer_handle = version_buffer->Load();
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.Ge...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `latest`

```
    } else {
        UnrecoverableError(fmt::format("Can't find 'latest database id' in system tag"));
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `len`

```
        // chunk_{5}.idx,
        // ft_{6}.{7}   sp[7] == len | pos | dic
        db_id_str = sp1.data();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `lock`

```
import :buffer_manager;
import :block_version;
import :buffer_handle;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `logger`

```
import :default_values;
import :logger;
import :buffer_obj;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## M

### `MAX_TIMESTAMP`

```
                                                                    current_ts,
                                                                    MA...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MakeMetaTree`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaBlockColumnObject`

```

nlohmann::json MetaBlockColumnObject::ToJson() const {
    nlohmann::json json_res = meta_key_->ToJson();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaBlockObject`

```
                auto *segment_object = static_cast<MetaSegmentObject *>(segment_iter->second.get());
                auto block_object = std::make_sha...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaChunkIndexObject`

```

nlohmann::json MetaChunkIndexObject::ToJson() const {
    nlohmann::json json_res = meta_key_->ToJson();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaDBObject`

```
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
                auto db_object = std::make_shared<MetaDBObject>(meta_key);
   ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaKey`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaPmObject`

```

                auto pm_object = std::make_shared<MetaPmObject>(meta_key);
                meta_tree->pm_object_map_.emplace(pm_obj_key->object_key_,...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaSegmentIndexObject`

```
                auto *table_index_object = static_cast<MetaTableIndexObject *>(table_index_iter->second.get());
                auto segment_index_obj...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaSegmentObject`

```

                auto segment_object = std::make_shared<MetaSegmentObject>(meta_key);
                segment_map.emplace(segment_key->segment_id_, se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaTableIndexObject`

```

                auto table_index_object = std::make_shared<MetaTableIndexObject>(meta_key);
                auto *table_object = static_cast<MetaTabl...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaTableObject`

```
                auto table_key = static_cast<TableMetaKey *>(meta_key.get());
                auto table_object = std::make_shared<MetaTableObject>(me...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaTree`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `MetaType`

```
        switch (meta_key->type_) {
            case MetaType::kDB: {
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `make_shared`

```
std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `make_unique`

```

    std::unique_ptr<SystemCache> system_cache = std::make_unique<SystemCache>(next_db_id);
    for (const auto &db_pair : db_map_) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `max_chunk_id`

```
            std::shared_ptr<SegmentIndexCache> segment_index_cache = std::make_shared<SegmentIndexCache>(segment_id);
            ChunkID max_chunk_id...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `maybe`

```
                    // Segment is compacted
                    std::string error_msg = fmt::format("Segment not found, maybe is compacted: {}, idx: {...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta`

```

module infinity_core:meta_tree.impl;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_column_id`

```
                simdjson::document doc = parser.iterate(json_pad);
                auto meta_column_id = (ColumnID)doc["column_definition"]["column_id...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_count`

```
    auto &meta_keys_ref = meta_tree->metas_;
    size_t meta_count = meta_keys_ref.size();
    // Get all dbs
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_db_object`

```
    for (const auto &db_pair : db_map_) {
        MetaDBObject *meta_db_object = static_cast<MetaDBObject *>(db_pair.second.get());
        std::share...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_iter`

```
SegmentID MetaTableObject::GetUnsealedSegmentID() const {
    auto meta_iter = tag_map_.find("unsealed_segment_id");
    if (meta_iter == tag_map_.end...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_key`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_key_`

```
nlohmann::json MetaDBObject::ToJson() const {
    nlohmann::json json_res = meta_key_->ToJson();
    for (const auto &table_pair : table_map_) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_keys`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_keys_ref`

```
    meta_tree->metas_ = std::move(meta_keys);
    auto &meta_keys_ref = meta_tree->metas_;
    size_t meta_count = meta_keys_ref.size();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_table_object`

```
    for (const auto &table_pair : table_map_) {
        MetaTableObject *meta_table_object = static_cast<MetaTableObject *>(table_pair.second.get());
...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `meta_tree`

```

module infinity_core:meta_tree.impl;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `metas_`

```
    std::shared_ptr<MetaTree> meta_tree = std::make_shared<MetaTree>();
    meta_tree->metas_ = std::move(meta_keys);
    auto &meta_keys_ref = meta_t...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `move`

```
    std::shared_ptr<MetaTree> meta_tree = std::make_shared<MetaTree>();
    meta_tree->metas_ = std::move(meta_keys);
    auto &meta_keys_ref = meta_t...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `mtx_`

```
        }
        std::shared_lock lock(block_lock->mtx_);
        row_cnt = block_version->GetRowCount();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## N

### `NEXT_DATABASE_ID`

```
    u64 next_db_id{0};
    auto tag_iter = system_tag_map_.find(NEXT_DATABASE_ID.data());
    if (tag_iter != system_tag_map_.end()) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `NewCatalog`

```
        std::shared_ptr<BlockLock> block_lock{};
        NewCatalog *new_catalog = storage_ptr->new_catalog();
        std::string block_lock_key = Ke...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `new_catalog`

```
import :buffer_handle;
import :new_catalog;
import :status;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `new_txn_manager`

```
import :kv_store;
import :new_txn_manager;
import :utility;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `next`

```
std::unique_ptr<SystemCache> MetaTree::RestoreSystemCache(Storage *storage_ptr) const {
    u64 next_db_id{0};
    auto tag_iter = system_tag_map_.fin...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `next_chunk_id_`

```
            }
            segment_index_cache->next_chunk_id_ = max_chunk_id + 1;
            table_index_cache->segment_index_cache_map_.emplace(segm...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `next_db_id`

```
std::unique_ptr<SystemCache> MetaTree::RestoreSystemCache(Storage *storage_ptr) const {
    u64 next_db_id{0};
    auto tag_iter = system_tag_map_.fin...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `next_segment_id`

```
    std::sort(segments.begin(), segments.end());
    SegmentID next_segment_id = segments.empty() ? 0 : segments.back() + 1;
    return next_segment_i...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json MetaTree::ToJson() const {
    nlohmann::json json_res;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `npos`

```
            auto table_str = fmt::format("{}", db_table_str.value());
            return path.find(table_str) != std::string::npos;
        }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `nullptr`

```
    BufferObj *version_buffer = buffer_mgr_ptr->GetBufferObject(version_filepath);
    if (version_buffer == nullptr) {
        UnrecoverableError(fmt...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## O

### `obj_key`

```
            case MetaType::kPmStat: {
                auto pm_obj_key = static_cast<PmStatMetaKey *>(meta_key.get());
                auto pm_obj_iter...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `object`

```
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
                auto db_object = std::make_shared<MetaDBObject>(meta_key);
   ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `object_key`

```
                auto pm_obj_key = static_cast<PmStatMetaKey *>(meta_key.get());
                auto pm_obj_iter = meta_tree->pm_object_map_.find(pm_o...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `object_key_`

```
                auto pm_obj_key = static_cast<PmStatMetaKey *>(meta_key.get());
                auto pm_obj_iter = meta_tree->pm_object_map_.find(pm_o...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `objects`

```
    for (const auto &pm : pm_object_map_) {
        json_res["objects"].push_back(pm.second->ToJson());
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `optional`

```

bool MetaTree::PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str) {
    switch (tag) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `out`

```
    Prepare();
    static const re2::RE2 regex_column(R"(^(?:db_(\d+)/tbl_(\d+)/seg_(\d+)/blk_(\d+)/(?:version|(\d+)\.col|col_(\d+)_out))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## P

### `PATH`

```
                                               current_block_id,
                                               BlockVersion::PATH);
    BufferObj *ve...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `PathFilter`

```

bool MetaTree::PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str) {
    switch (tag) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `PmObjectMetaKey`

```
            case MetaType::kPmObject: {
                auto pm_path_key = static_cast<PmObjectMetaKey *>(meta_key.get());
                simdjson::p...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `PmStatMetaKey`

```
            case MetaType::kPmStat: {
                auto pm_obj_key = static_cast<PmStatMetaKey *>(meta_key.get());
                auto pm_obj_iter...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Prepare`

```

void MetaTree::Prepare() {
    for (const auto &meta : metas_) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `padded_string`

```
                auto pm_path_key = static_cast<PmObjectMetaKey *>(meta_key.get());
                simdjson::padded_string json(pm_path_key->value_);
...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `parser`

```
                simdjson::padded_string json(pm_path_key->value_);
                simdjson::parser parser;
                simdjson::document doc = p...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `path`

```
            case MetaType::kPmObject: {
                auto pm_path_key = static_cast<PmObjectMetaKey *>(meta_key.get());
                simdjson::p...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `path_key_`

```

                pm_obj_iter->second->path_map_.emplace(pm_path_key->path_key_, meta_key);
                break;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `path_map_`

```

                pm_obj_iter->second->path_map_.emplace(pm_path_key->path_key_, meta_key);
                break;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `path_pair`

```
    nlohmann::json json_res = meta_key_->ToJson();
    for (const auto &path_pair : path_map_) {
        json_res["paths"].push_back(path_pair.second-...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `paths`

```
    for (const auto &path_pair : path_map_) {
        json_res["paths"].push_back(path_pair.second->ToJson());
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `persistence_manager`

```
    std::unordered_set<std::string> data_path_set;
    const auto *pm = InfinityContext::instance().storage()->buffer_manager()->persistence_manager()...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `pm_obj_iter`

```
                auto pm_obj_key = static_cast<PmStatMetaKey *>(meta_key.get());
                auto pm_obj_iter = meta_tree->pm_object_map_.find(pm_o...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `pm_obj_key`

```
            case MetaType::kPmStat: {
                auto pm_obj_key = static_cast<PmStatMetaKey *>(meta_key.get());
                auto pm_obj_iter...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `pm_object`

```
                auto pm_obj_key = static_cast<PmStatMetaKey *>(meta_key.get());
                auto pm_obj_iter = meta_tree->pm_object_map_.find(pm_o...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `pm_object_map_`

```
                auto pm_obj_key = static_cast<PmStatMetaKey *>(meta_key.get());
                auto pm_obj_iter = meta_tree->pm_object_map_.find(pm_o...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `pm_path_key`

```
            case MetaType::kPmObject: {
                auto pm_path_key = static_cast<PmObjectMetaKey *>(meta_key.get());
                simdjson::p...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `pos`

```
            auto table_str = fmt::format("{}", db_table_str.value());
            return path.find(table_str) != std::string::npos;
        }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `push_back`

```
    for (const auto &tag_pair : system_tag_map_) {
        json_res["system_tags"].push_back({{"tag_name", tag_pair.first}, {"value", tag_pair.second}...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## R

### `RE2`

```
    Prepare();
    static const re2::RE2 regex_column(R"(^(?:db_(\d+)/tbl_(\d+)/seg_(\d+)/blk_(\d+)/(?:version|(\d+)\.col|col_(\d+)_out))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `RestoreDbCache`

```
        MetaDBObject *meta_db_object = static_cast<MetaDBObject *>(db_pair.second.get());
        std::shared_ptr<DbCache> db_cache = meta_db_object->...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `RestoreSystemCache`

```

std::unique_ptr<SystemCache> MetaTree::RestoreSystemCache(Storage *storage_ptr) const {
    u64 next_db_id{0};
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `RestoreTableCache`

```
        MetaTableObject *meta_table_object = static_cast<MetaTableObject *>(table_pair.second.get());
        std::shared_ptr<TableCache> table_cache ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `RestoreTableIndexCache`

```

std::shared_ptr<TableIndexCache> MetaTableIndexObject::RestoreTableIndexCache(Storage *storage_ptr) const {
    auto table_index_key = static_cast<Ta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ranges`

```

#include <ranges>

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `re2`

```
    Prepare();
    static const re2::RE2 regex_column(R"(^(?:db_(\d+)/tbl_(\d+)/seg_(\d+)/blk_(\d+)/(?:version|(\d+)\.col|col_(\d+)_out))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `recursive_directory_iterator`

```

    for (const auto &entry : std::filesystem::recursive_directory_iterator{data_dir}) {
        if (entry.is_regular_file()) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `regex_column`

```
    Prepare();
    static const re2::RE2 regex_column(R"(^(?:db_(\d+)/tbl_(\d+)/seg_(\d+)/blk_(\d+)/(?:version|(\d+)\.col|col_(\d+)_out))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `regex_index`

```

    static const re2::RE2 regex_index(R"(^(?:db_(\d+)/tbl_(\d+)/idx_(\d+)/seg_(\d+)/(?:chunk_(\d+)\.idx|ft_(\d+)\.(\w+)))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `reinterpret_cast`

```
    BufferHandle buffer_handle = version_buffer->Load();
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.GetData(...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `relative`

```
        if (entry.is_regular_file()) {
            auto relative_path = std::filesystem::relative(entry.path(), data_dir);
            data_path_set.e...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `relative_path`

```
        if (entry.is_regular_file()) {
            auto relative_path = std::filesystem::relative(entry.path(), data_dir);
            data_path_set.e...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `return`

```

    return meta_tree;
}
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `row_cnt`

```
    const auto *block_version = reinterpret_cast<const BlockVersion *>(buffer_handle.GetData());
    size_t row_cnt = 0;
    {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Segment`

```
        switch (meta_key->type_) {
            case MetaType::kSegment: {
                auto segment_key = static_cast<SegmentMetaKey *>(meta_key.ge...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentCache`

```
        SegmentID segment_id = segment_pair.first;
        std::shared_ptr<SegmentCache> segment_cache = nullptr;
        if (segment_id == unsealed_s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentExistInMetas`

```

bool MetaTree::SegmentExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id) const {
    return segment_di...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentID`

```

SegmentID MetaTableObject::GetNextSegmentID() const {
    std::vector<SegmentID> segments;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentIndexCache`

```
            MetaSegmentIndexObject *segment_index_obj = static_cast<MetaSegmentIndexObject *>(segment_index_pair.second.get());
            std::share...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentIndexExistInMetas`

```

bool MetaTree::SegmentIndexExistInMetas(const std::string &db_id_str,
                                        const std::string &table_id_str,
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentIndexMetaKey`

```
            case MetaType::kSegmentIndex: {
                auto segment_index_key = static_cast<SegmentIndexMetaKey *>(meta_key.get());
             ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentMetaKey`

```
            case MetaType::kSegment: {
                auto segment_key = static_cast<SegmentMetaKey *>(meta_key.get());
                auto db_iter ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentOffset`

```
    SegmentID unsealed_segment_id = 0;
    SegmentOffset unsealed_segment_offset = 0;
    SegmentID next_segment_id = 0;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SegmentTagMetaKey`

```
            case MetaType::kSegmentTag: {
                auto segment_tag = static_cast<SegmentTagMetaKey *>(meta_key.get());
                auto db...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Status`

```
                                                                               "lock");
        Status status = new_catalog->GetBlockLock(block_lock_k...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Storage`

```

std::unique_ptr<SystemCache> MetaTree::RestoreSystemCache(Storage *storage_ptr) const {
    u64 next_db_id{0};
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SystemCache`

```

std::unique_ptr<SystemCache> MetaTree::RestoreSystemCache(Storage *storage_ptr) const {
    u64 next_db_id{0};
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `SystemTagMetaKey`

```
            case MetaType::kSystemTag: {
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_t...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `second`

```

                auto &table_map = iter->second->table_map_;
                if (table_map.contains(table_key->table_id_str_)) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `seg_`

```
    SegmentID unsealed_segment_id = this->GetUnsealedSegmentID();
    auto seg_iter = segment_map_.find(unsealed_segment_id);
    if (seg_iter == segm...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `seg_iter`

```
    SegmentID unsealed_segment_id = this->GetUnsealedSegmentID();
    auto seg_iter = segment_map_.find(unsealed_segment_id);
    if (seg_iter == segm...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment`

```

    // Get all table segments / table tag / table index / table column and attach them to the table
    for (size_t idx = 0; idx < meta_count; ++idx)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_cache`

```
        SegmentID segment_id = segment_pair.first;
        std::shared_ptr<SegmentCache> segment_cache = nullptr;
        if (segment_id == unsealed_s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_cache_map_`

```
        }
        table_cache->segment_cache_map_.emplace(segment_id, segment_cache);
    }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_dic_`

```
                auto *segment_meta = static_cast<const SegmentMetaKey *>(meta.get());
                segment_dic_.emplace(segment_meta->db_id_str_, s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_id`

```
                auto &segment_map = table_object->segment_map_;
                if (segment_map.contains(segment_key->segment_id_)) {
                ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_id_`

```
                auto &segment_map = table_object->segment_map_;
                if (segment_map.contains(segment_key->segment_id_)) {
                ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_cache`

```
            MetaSegmentIndexObject *segment_index_obj = static_cast<MetaSegmentIndexObject *>(segment_index_pair.second.get());
            std::share...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_cache_map_`

```
            segment_index_cache->next_chunk_id_ = max_chunk_id + 1;
            table_index_cache->segment_index_cache_map_.emplace(segment_id, segmen...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_dic_`

```
                auto *segment_index_meta = static_cast<SegmentIndexMetaKey *>(meta.get());
                segment_index_dic_.emplace(segment_index_me...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_iter`

```
                auto &segment_map = table_index_object->segment_map_;
                auto segment_index_iter = segment_map.find(chunk_index_key->segm...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_key`

```
            case MetaType::kSegmentIndex: {
                auto segment_index_key = static_cast<SegmentIndexMetaKey *>(meta_key.get());
             ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_meta`

```
            case MetaType::kSegmentIndex: {
                auto *segment_index_meta = static_cast<SegmentIndexMetaKey *>(meta.get());
               ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_obj`

```
                auto *table_index_object = static_cast<MetaTableIndexObject *>(table_index_iter->second.get());
                auto segment_index_obj...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_object`

```
                auto *table_index_object = static_cast<MetaTableIndexObject *>(table_index_iter->second.get());
                auto segment_index_obj...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_index_pair`

```
        std::shared_ptr<TableIndexCache> table_index_cache = std::make_shared<TableIndexCache>(db_id, table_id, index_id, index_name);
        for (co...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_iter`

```
                auto &segment_map = table_object->segment_map_;
                auto segment_iter = segment_map.find(block_key->segment_id_);
        ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_key`

```
            case MetaType::kSegment: {
                auto segment_key = static_cast<SegmentMetaKey *>(meta_key.get());
                auto db_iter ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_map`

```
                auto *table_object = static_cast<MetaTableObject *>(table_iter->second.get());
                auto &segment_map = table_object->segme...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_map_`

```
                auto *table_object = static_cast<MetaTableObject *>(table_iter->second.get());
                auto &segment_map = table_object->segme...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_meta`

```
            case MetaType::kSegment: {
                auto *segment_meta = static_cast<const SegmentMetaKey *>(meta.get());
                segment_d...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_object`

```

                auto segment_object = std::make_shared<MetaSegmentObject>(meta_key);
                segment_map.emplace(segment_key->segment_id_, se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_pair`

```

    for (const auto &segment_pair : segment_map_) {
        json_res["segments"].push_back(segment_pair.second->ToJson());
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_row_count`

```
    }
    size_t segment_row_count = (block_count - 1) * DEFAULT_BLOCK_CAPACITY + row_cnt;
    return segment_row_count;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segment_tag`

```
            case MetaType::kSegmentTag: {
                auto segment_tag = static_cast<SegmentTagMetaKey *>(meta_key.get());
                auto db...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `segments`

```

    // Get all table segments / table tag / table index / table column and attach them to the table
    for (size_t idx = 0; idx < meta_count; ++idx)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `shared_lock`

```
        }
        std::shared_lock lock(block_lock->mtx_);
        row_cnt = block_version->GetRowCount();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `simdjson`

```
                auto pm_path_key = static_cast<PmObjectMetaKey *>(meta_key.get());
                simdjson::padded_string json(pm_path_key->value_);
...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `size`

```
    auto &meta_keys_ref = meta_tree->metas_;
    size_t meta_count = meta_keys_ref.size();
    // Get all dbs
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `size_t`

```
    auto &meta_keys_ref = meta_tree->metas_;
    size_t meta_count = meta_keys_ref.size();
    // Get all dbs
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `sort`

```
    }
    std::sort(segments.begin(), segments.end());
    SegmentID next_segment_id = segments.empty() ? 0 : segments.back() + 1;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `sp1`

```

    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `sp2`

```

    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `sp3`

```

    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `sp4`

```

    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `sp5`

```

    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `sp6`

```

    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `sp7`

```

    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `stat`

```
import :new_catalog;
import :status;
import :kv_code;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `static`

```
            case MetaType::kDB: {
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
                auto db_object = std::make_s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `static_cast`

```
            case MetaType::kDB: {
                auto db_key = static_cast<DBMetaKey *>(meta_key.get());
                auto db_object = std::make_s...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :kv_code;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `storage`

```
import :buffer_obj;
import :storage;
import :config;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `storage_ptr`

```

std::unique_ptr<SystemCache> MetaTree::RestoreSystemCache(Storage *storage_ptr) const {
    u64 next_db_id{0};
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `stoull`

```
        try {
            next_db_id = std::stoull(tag_iter->second);
        } catch (const std::exception &e) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `string`

```
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `string_view`

```

bool MetaTree::PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str) {
    switch (tag) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `suffix`

```
    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
    SegmentID segmen...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `suffix_id`

```
    std::string_view sp1, sp2, sp3, sp4, sp5, sp6, sp7;
    std::string db_id_str, table_id_str, index_id_str, suffix_id, suffix;
    SegmentID segmen...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `switch`

```
        const std::shared_ptr<MetaKey> &meta_key = meta_keys_ref[idx];
        switch (meta_key->type_) {
            case MetaType::kDB: {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `system`

```
            case MetaType::kSystemTag: {
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_t...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `system_cache`

```

    std::unique_ptr<SystemCache> system_cache = std::make_unique<SystemCache>(next_db_id);
    for (const auto &db_pair : db_map_) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `system_tag_key`

```
            case MetaType::kSystemTag: {
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_t...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `system_tag_map_`

```
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_tree->system_tag_map_.emplace(system_tag_k...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `system_tags`

```
    for (const auto &tag_pair : system_tag_map_) {
        json_res["system_tags"].push_back({{"tag_name", tag_pair.first}, {"value", tag_pair.second}...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## T

### `TODO`

```
    if (suffix == "dic" || suffix == "pos" || suffix == "len") {
        // TODO...
        return false;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Table`

```
        switch (meta_key->type_) {
            case MetaType::kTable: {
                auto table_key = static_cast<TableMetaKey *>(meta_key.get());
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `TableCache`

```
        MetaTableObject *meta_table_object = static_cast<MetaTableObject *>(table_pair.second.get());
        std::shared_ptr<TableCache> table_cache ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `TableColumnMetaKey`

```
            case MetaType::kTableColumn: {
                auto table_column_meta_key = static_cast<TableColumnMetaKey *>(meta_key.get());
           ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `TableIndexCache`

```
        u64 index_id = std::stoull(table_index_meta_key->index_id_str_);
        std::shared_ptr<TableIndexCache> table_index_cache = std::make_shared...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `TableIndexMetaKey`

```
            case MetaType::kTableIndex: {
                auto table_index_meta_key = static_cast<TableIndexMetaKey *>(meta_key.get());
              ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `TableIndexTagMetaKey`

```
            case MetaType::kTableIndexTag: {
                auto table_index_tag_key = static_cast<TableIndexTagMetaKey *>(meta_key.get());
         ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `TableMetaKey`

```
            case MetaType::kTable: {
                auto table_key = static_cast<TableMetaKey *>(meta_key.get());
                auto table_object =...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `TableTagMetaKey`

```
            case MetaType::kTableTag: {
                auto table_tag_key = static_cast<TableTagMetaKey *>(meta_key.get());
                auto db_i...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `The`

```
                    LOG_WARN(error_msg);
                    // The Table is dropped
                    continue;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ToJson`

```

nlohmann::json MetaTree::ToJson() const {
    nlohmann::json json_res;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `ToString`

```
                if (db_names.contains(db_key->db_name_)) {
                    UnrecoverableError(fmt::format("Duplicate db name: {}, idx: {}", db_key...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `TxnTimeStamp`

```

    TxnTimeStamp current_ts = storage_ptr->new_txn_manager()->CurrentTS();
    KVStore *kv_store = storage_ptr->new_catalog()->kv_store();
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table`

```

    // Get all tables and attach to the db
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_cache`

```
        MetaTableObject *meta_table_object = static_cast<MetaTableObject *>(table_pair.second.get());
        std::shared_ptr<TableCache> table_cache ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_column_meta_key`

```
            case MetaType::kTableColumn: {
                auto table_column_meta_key = static_cast<TableColumnMetaKey *>(meta_key.get());
           ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_id`

```
                auto &table_map = iter->second->table_map_;
                if (table_map.contains(table_key->table_id_str_)) {
                    Un...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_id_str`

```
                auto &table_map = iter->second->table_map_;
                if (table_map.contains(table_key->table_id_str_)) {
                    Un...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_id_str_`

```
                auto &table_map = iter->second->table_map_;
                if (table_map.contains(table_key->table_id_str_)) {
                    Un...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_index_cache`

```
        u64 index_id = std::stoull(table_index_meta_key->index_id_str_);
        std::shared_ptr<TableIndexCache> table_index_cache = std::make_shared...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_index_iter`

```
                auto &index_map = table_object->index_map_;
                auto table_index_iter = index_map.find(segment_index_key->index_id_str_);
...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_index_key`

```
std::shared_ptr<TableIndexCache> MetaTableIndexObject::RestoreTableIndexCache(Storage *storage_ptr) const {
    auto table_index_key = static_cast<Tab...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_index_meta_key`

```
            case MetaType::kTableIndex: {
                auto table_index_meta_key = static_cast<TableIndexMetaKey *>(meta_key.get());
              ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_index_obj`

```

                auto table_index_object = std::make_shared<MetaTableIndexObject>(meta_key);
                auto *table_object = static_cast<MetaTabl...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_index_object`

```

                auto table_index_object = std::make_shared<MetaTableIndexObject>(meta_key);
                auto *table_object = static_cast<MetaTabl...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_index_tag_key`

```
            case MetaType::kTableIndexTag: {
                auto table_index_tag_key = static_cast<TableIndexTagMetaKey *>(meta_key.get());
         ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_iter`

```
                auto &table_map = db_iter->second->table_map_;
                auto table_iter = table_map.find(segment_key->table_id_str_);
         ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_key`

```
            case MetaType::kTable: {
                auto table_key = static_cast<TableMetaKey *>(meta_key.get());
                auto table_object =...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_map`

```

                auto &table_map = iter->second->table_map_;
                if (table_map.contains(table_key->table_id_str_)) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_map_`

```

                auto &table_map = iter->second->table_map_;
                if (table_map.contains(table_key->table_id_str_)) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_meta_key`

```
// const std::string &MetaTableObject::GetTableName() const {
//     TableMetaKey *table_meta_key = static_cast<TableMetaKey *>(meta_key_.get());
//  ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_name_`

```
//     TableMetaKey *table_meta_key = static_cast<TableMetaKey *>(meta_key_.get());
//     return table_meta_key->table_name_;
// }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_object`

```
                auto table_key = static_cast<TableMetaKey *>(meta_key.get());
                auto table_object = std::make_shared<MetaTableObject>(me...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_pair`

```
//     for (const auto &db_pair : db_map_) {
//         for (const auto &table_pair : db_pair.second->table_map_) {
//             tables.push_back(st...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_str`

```

bool MetaTree::PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str) {
    switch (tag) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_tag_key`

```
            case MetaType::kTableTag: {
                auto table_tag_key = static_cast<TableTagMetaKey *>(meta_key.get());
                auto db_i...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `table_tag_meta_key`

```
    MetaKey *meta_key = meta_iter->second.get();
    TableTagMetaKey *table_tag_meta_key = static_cast<TableTagMetaKey *>(meta_key);

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tables`

```

    // Get all tables and attach to the db
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tag`

```
            case MetaType::kSystemTag: {
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_t...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tag_iter`

```
    u64 next_db_id{0};
    auto tag_iter = system_tag_map_.find(NEXT_DATABASE_ID.data());
    if (tag_iter != system_tag_map_.end()) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tag_map`

```
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_tree->system_tag_map_.emplace(system_tag_k...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tag_map_`

```
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_tree->system_tag_map_.emplace(system_tag_k...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tag_name`

```
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_tree->system_tag_map_.emplace(system_tag_k...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tag_name_`

```
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_tree->system_tag_map_.emplace(system_tag_k...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tag_pair`

```
    nlohmann::json json_res;
    for (const auto &tag_pair : system_tag_map_) {
        json_res["system_tags"].push_back({{"tag_name", tag_pair.first...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tags`

```
    for (const auto &tag_pair : system_tag_map_) {
        json_res["system_tags"].push_back({{"tag_name", tag_pair.first}, {"value", tag_pair.second}...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `tbl_`

```
    Config *config_ptr = storage_ptr->config();
    std::string version_filepath = fmt::format("{}/db_{}/tbl_{}/seg_{}/blk_{}/{}",
                   ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `them`

```

    // Get all table segments / table tag / table index / table column and attach them to the table
    for (size_t idx = 0; idx < meta_count; ++idx)...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `true`

```
        case CheckStmtType::kSystem: {
            return true;
        }
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `try`

```
    if (tag_iter != system_tag_map_.end()) {
        try {
            next_db_id = std::stoull(tag_iter->second);
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `type_`

```
        const std::shared_ptr<MetaKey> &meta_key = meta_keys_ref[idx];
        switch (meta_key->type_) {
            case MetaType::kDB: {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `UnrecoverableError`

```
                if (db_names.contains(db_key->db_name_)) {
                    UnrecoverableError(fmt::format("Duplicate db name: {}, idx: {}", db_key...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `Unsealed`

```

SegmentID MetaTableObject::GetUnsealedSegmentID() const {
    auto meta_iter = tag_map_.find("unsealed_segment_id");
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `u64`

```
std::unique_ptr<SystemCache> MetaTree::RestoreSystemCache(Storage *storage_ptr) const {
    u64 next_db_id{0};
    auto tag_iter = system_tag_map_.fin...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<SystemCache> MetaTree::RestoreSystemCache(Storage *storage_ptr) const {
    u64 next_db_id{0};
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `unordered_set`

```
    // Get all dbs
    std::unordered_set<std::string> db_names, db_ids;
    for (size_t idx = 0; idx < meta_count; ++idx) {
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `unsealed`

```
SegmentID MetaTableObject::GetUnsealedSegmentID() const {
    auto meta_iter = tag_map_.find("unsealed_segment_id");
    if (meta_iter == tag_map_.end...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `unsealed_segment_cache_`

```
        if (segment_id == unsealed_segment_id) {
            table_cache->unsealed_segment_cache_ = std::make_shared<SegmentCache>(segment_id, unseale...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `unsealed_segment_id`

```
SegmentID MetaTableObject::GetUnsealedSegmentID() const {
    auto meta_iter = tag_map_.find("unsealed_segment_id");
    if (meta_iter == tag_map_.end...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `unsealed_segment_offset`

```
    SegmentID unsealed_segment_id = 0;
    SegmentOffset unsealed_segment_offset = 0;
    SegmentID next_segment_id = 0;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `utility`

```
import :catalog_cache;
import :kv_utility;
import :kv_store;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `value`

```
import :infinity_exception;
import :default_values;
import :logger;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `value_`

```
                auto system_tag_key = static_cast<SystemTagMetaKey *>(meta_key.get());
                meta_tree->system_tag_map_.emplace(system_tag_k...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `vector`

```

std::shared_ptr<MetaTree> MetaTree::MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys) {
    std::shared_ptr<MetaTree> meta_tree = ...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `version`

```
import :buffer_manager;
import :block_version;
import :buffer_handle;
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `version_buffer`

```
                                               BlockVersion::PATH);
    BufferObj *version_buffer = buffer_mgr_ptr->GetBufferObject(version_filepath);...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


## _

### `_out`

```
    Prepare();
    static const re2::RE2 regex_column(R"(^(?:db_(\d+)/tbl_(\d+)/seg_(\d+)/blk_(\d+)/(?:version|(\d+)\.col|col_(\d+)_out))$)");

```

[↑ Back to docs](meta_tree_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
