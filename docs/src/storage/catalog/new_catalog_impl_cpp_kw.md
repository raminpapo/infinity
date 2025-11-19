# Keywords Index: new_catalog_impl.cpp

**Source:** `src/storage/catalog/new_catalog_impl.cpp`
**Total Keywords:** 371

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `AddBlockLock`

```

Status NewCatalog::AddBlockLock(std::string block_key) {
    bool insert_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `AddFtIndexCache`

```

Status NewCatalog::AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache) {
    bool insert_success =...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `AddSegmentUpdateTS`

```

Status NewCatalog::AddSegmentUpdateTS(std::string segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> segment_update_ts) {
    bool insert_succes...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `all_key_values`

```
    auto kv_instance_ptr = kv_store_->GetInstance();
    auto all_key_values = kv_instance_ptr->GetAllKeyValue();
    auto meta_count = all_key_values...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `already`

```
    if (!insert_success) {
        return Status::CatalogError(fmt::format("Block key: {} already exists", iter->first));
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `auto`

```
Status NewCatalog::Init(KVStore *kv_store) {
    auto kv_instance = kv_store->GetInstance();
    std::string db_string_id;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `avoid`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Block`

```

Status NewCatalog::AddBlockLock(std::string block_key) {
    bool insert_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `BlockLock`

```

Status NewCatalog::AddBlockLock(std::string block_key) {
    bool insert_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `BlockMetaKey`

```
        } else if (type_str == "blk") {
            metas.emplace_back(std::make_shared<BlockMetaKey>(std::move(meta_infos[0]),
                      ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `begin`

```
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), metas.en...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `blk`

```
            metas.emplace_back(std::make_shared<SegmentMetaKey>(std::move(meta_infos[0]), std::move(meta_infos[1]), std::stoull(meta_infos[2])));
    ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `blk_col`

```
            metas.emplace_back(std::move(table_column_meta_key));
        } else if (type_str == "blk_col") {
            metas.emplace_back(std::make...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `block_key`

```

Status NewCatalog::AddBlockLock(std::string block_key) {
    bool insert_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `block_lock`

```
    {
        std::unique_lock lock(block_lock_mtx_);
        std::tie(iter, insert_success) = block_lock_map_.emplace(std::move(block_key), std::make...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `block_lock_map_`

```
        std::unique_lock lock(block_lock_mtx_);
        std::tie(iter, insert_success) = block_lock_map_.emplace(std::move(block_key), std::make_share...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `block_lock_mtx_`

```
    {
        std::unique_lock lock(block_lock_mtx_);
        std::tie(iter, insert_success) = block_lock_map_.emplace(std::move(block_key), std::make...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `bmp`

```
import :index_full_text;
import :index_bmp;
import :index_emvb;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `bool`

```
Status NewCatalog::AddBlockLock(std::string block_key) {
    bool insert_success = false;
    std::unordered_map<std::string, std::shared_ptr<BlockLoc...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `break`

```
                keys_encode.emplace_back(KeyEncode::CatalogDbKey(db_meta_key->db_name_, db_meta_key->commit_ts_));
                break;
            ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `buffer_manager`

```
import :utility;
import :buffer_manager;
import :infinity_context;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Can`

```
    if (!status.ok()) {
        UnrecoverableError("Can't initialize latest ID");
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `CatalogDbKey`

```
                auto *db_meta_key = static_cast<DBMetaKey *>(meta.get());
                keys_encode.emplace_back(KeyEncode::CatalogDbKey(db_meta_key...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `CatalogError`

```
    if (!insert_success) {
        return Status::CatalogError(fmt::format("Block key: {} already exists", iter->first));
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `CatalogIndexKey`

```
                auto *table_index_meta_key = static_cast<TableIndexMetaKey *>(meta.get());
                keys_encode.emplace_back(KeyEncode::Catalog...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `CatalogTableKey`

```
                keys_encode.emplace_back(
                    KeyEncode::CatalogTableKey(table_meta_key->db_id_str_, table_meta_key->table_name_, tabl...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `CatalogTableSegmentKey`

```
                keys_encode.emplace_back(
                    KeyEncode::CatalogTableSegmentKey(segment_meta_key->db_id_str_, segment_meta_key->table_...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Check`

```
    auto meta_tree = this->MakeMetaTree();
    // std::vector<> = meta_tree->Check();
    // std::string meta_tree_str = meta_tree->ToJson().dump(4);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ChunkIndexMetaKey`

```
        } else if (type_str == "idx_chunk") {
            metas.emplace_back(std::make_shared<ChunkIndexMetaKey>(std::move(meta_infos[0]),
           ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ColumnDef`

```
                                                               std::stoull(meta_infos[3]),
                                                           ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ColumnMetaKey`

```
        } else if (type_str == "tbl_col") {
            std::shared_ptr<TableColumnMetaKey> table_column_meta_key =
                std::make_shared<T...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Commit`

```
    }
    status = kv_instance->Commit();
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `cache`

```
import :meta_key;
import :catalog_cache;
import :meta_type;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `case`

```
        switch (meta->type_) {
            case MetaType::kDB: {
                auto *db_meta_key = static_cast<DBMetaKey *>(meta.get());
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `catalog`

```

module infinity_core:new_catalog.impl;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `catalog_cache`

```
import :meta_key;
import :catalog_cache;
import :meta_type;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `checkpoint_ts`

```

Status NewCatalog::AddBlockLock(std::string block_key, TxnTimeStamp checkpoint_ts) {
    bool insert_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `cleanup_ts`

```

void NewCatalog::SetLastCleanupTS(TxnTimeStamp cleanup_ts) { last_cleanup_ts_ = cleanup_ts; }

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import create_index_info;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `column_index_reader`

```
import :mem_index;
import :column_index_reader;
import :meta_key;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_index_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `column_name_`

```
                                                                   table_column_meta_key->table_id_str_,
                                             ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `commit_ts_`

```
                std::make_shared<TableMetaKey>(std::move(meta_infos[0]), std::move(meta_infos[3]), std::move(meta_infos[1]));
            table_meta_k...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `commit_ts_str`

```
        std::string drop_key = iter->Key().ToString();
        std::string commit_ts_str = iter->Value().ToString();
        drop_ts = std::stoull(com...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `config`

```
import :kv_code;
import :config;
import :virtual_store;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `const`

```
import parsed_expr;
import constant_expr;
import extra_ddl_info;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `constant_expr`

```
import parsed_expr;
import constant_expr;
import extra_ddl_info;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `constexpr`

```

    static constexpr std::string drop_prefix = "drop";
    auto iter = kv_instance->GetIterator();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `continue`

```
                result.push_back({mem_index_pair.first, "hnsw"});
                continue;
            }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `create_index_info`

```
import column_def;
import create_index_info;
import statement_common;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `current_segment_row_count`

```
    //     SegmentID next_segment_id = table_ptr->GetNextSegmentID();
    //     size_t current_segment_row_count = table_ptr->GetCurrentSegmentRowCou...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## D

### `DBMetaKey`

```
        if (type_str == "db") {
            metas.emplace_back(std::make_shared<DBMetaKey>(std::move(meta_infos[2]), std::move(meta_infos[0]), std::st...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Delete`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `DropBlockLockByBlockKey`

```

Status NewCatalog::DropBlockLockByBlockKey(const std::string &block_key) {
    bool delete_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `DropFtIndexCacheByFtIndexCacheKey`

```

Status NewCatalog::DropFtIndexCacheByFtIndexCacheKey(const std::string &ft_index_cache_key) {
    bool delete_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `DropMemIndexByMemIndexKey`

```

Status NewCatalog::DropMemIndexByMemIndexKey(const std::string &mem_index_key) {
    bool delete_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `DropSegmentUpdateTSByKey`

```

void NewCatalog::DropSegmentUpdateTSByKey(const std::string &segment_update_ts_key) {
    std::unique_lock lock(segment_update_ts_mtx_);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `data`

```
import statement_common;
import data_type;
import parsed_expr;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import parsed_expr;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `db_id_str_`

```
                keys_encode.emplace_back(
                    KeyEncode::CatalogTableKey(table_meta_key->db_id_str_, table_meta_key->table_name_, tabl...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `db_meta`

```
import :meta_key;
import :db_meta;
import :table_def;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `db_meta_key`

```
            case MetaType::kDB: {
                auto *db_meta_key = static_cast<DBMetaKey *>(meta.get());
                keys_encode.emplace_back(K...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `db_name_`

```
                auto *db_meta_key = static_cast<DBMetaKey *>(meta.get());
                keys_encode.emplace_back(KeyEncode::CatalogDbKey(db_meta_key...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `db_string_id`

```
    auto kv_instance = kv_store->GetInstance();
    std::string db_string_id;
    Status status = kv_instance->Get(NEXT_DATABASE_ID.data(), db_string_...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `default`

```
import :infinity_exception;
import :default_values;
import :mem_index;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :mem_index;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `delete_success`

```
Status NewCatalog::DropBlockLockByBlockKey(const std::string &block_key) {
    bool delete_success = false;
    {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `drop`

```
                                  std::vector<std::shared_ptr<MetaKey>> &metas,
                                  std::vector<std::string> &drop_keys)...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `drop_key`

```
                                  std::vector<std::shared_ptr<MetaKey>> &metas,
                                  std::vector<std::string> &drop_keys)...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `drop_keys`

```
                                  std::vector<std::shared_ptr<MetaKey>> &metas,
                                  std::vector<std::string> &drop_keys)...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `drop_prefix`

```

    static constexpr std::string drop_prefix = "drop";
    auto iter = kv_instance->GetIterator();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `drop_ts`

```
    iter->Seek(drop_prefix);
    TxnTimeStamp drop_ts;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `dropped`

```

    std::vector<std::string> dropped_keys;
    std::vector<std::shared_ptr<MetaKey>> metas;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `dropped_keys`

```

    std::vector<std::string> dropped_keys;
    std::vector<std::shared_ptr<MetaKey>> metas;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `dump`

```
    // std::vector<> = meta_tree->Check();
    // std::string meta_tree_str = meta_tree->ToJson().dump(4);
    // LOG_INFO(meta_tree_str);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `else`

```
        mem_index = iter->second;
    } else {
        mem_index = std::make_shared<MemIndex>();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `emplace`

```
        std::unique_lock lock(block_lock_mtx_);
        std::tie(iter, insert_success) = block_lock_map_.emplace(std::move(block_key), std::make_share...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `emplace_back`

```
        if (type_str == "db") {
            metas.emplace_back(std::make_shared<DBMetaKey>(std::move(meta_infos[2]), std::move(meta_infos[0]), std::st...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `empty`

```
            }
            result.push_back({mem_index_pair.first, "empty"});
        }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `emvb`

```
import :index_bmp;
import :index_emvb;
import :kv_code;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `encode`

```

    // Get encode keys for dropped metas.
    std::vector<std::string> keys_encode = GetEncodeKeys(metas);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `end`

```
        std::shared_lock<std::shared_mutex> lck(block_lock_mtx_);
        if (auto iter = block_lock_map_.find(block_key); iter != block_lock_map_.end...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `entities`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `entries`

```
std::shared_ptr<MetaTree> NewCatalog::MakeMetaTree() const {
    auto entries = this->MakeMetaKeys();
    auto meta_tree_ptr = MetaTree::MakeMetaTree(...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `erase`

```
        std::unique_lock lock(block_lock_mtx_);
        delete_success = block_lock_map_.erase(block_key) > 0;
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `exists`

```
    if (!insert_success) {
        return Status::CatalogError(fmt::format("Block key: {} already exists", iter->first));
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `extra_ddl_info`

```
import constant_expr;
import extra_ddl_info;
import third_party;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## F

### `FromJson`

```
                                                               std::stoull(meta_infos[3]),
                                                           ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `FtIndexCache`

```

Status NewCatalog::AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache) {
    bool insert_success =...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `failed`

```
    if (auto status = GetCleanedMeta(MAX_TIMESTAMP, kv_instance_ptr.get(), metas, dropped_keys); !status.ok()) {
        LOG_ERROR((fmt::format("GetCl...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `false`

```
Status NewCatalog::AddBlockLock(std::string block_key) {
    bool insert_success = false;
    std::unordered_map<std::string, std::shared_ptr<BlockLoc...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `fast_rough_filter`

```
import :infinity_context;
import :fast_rough_filter;
import :persistence_manager;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `find`

```
        std::shared_lock<std::shared_mutex> lck(block_lock_mtx_);
        if (auto iter = block_lock_map_.find(block_key); iter != block_lock_map_.end...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `first`

```
    if (!insert_success) {
        return Status::CatalogError(fmt::format("Block key: {} already exists", iter->first));
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `fmt`

```
    if (!insert_success) {
        return Status::CatalogError(fmt::format("Block key: {} already exists", iter->first));
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `for_update`

```

std::shared_ptr<MemIndex> NewCatalog::GetMemIndex(const std::string &mem_index_key, bool for_update) {
    std::shared_ptr<MemIndex> mem_index = null...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `format`

```
    if (!insert_success) {
        return Status::CatalogError(fmt::format("Block key: {} already exists", iter->first));
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `found`

```
    if (block_lock == nullptr) {
        return Status::CatalogError(fmt::format("Block key: {} not found", block_key));
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ft_index_cache`

```

Status NewCatalog::AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache) {
    bool insert_success =...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ft_index_cache_key`

```

Status NewCatalog::AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache) {
    bool insert_success =...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ft_index_cache_map_`

```
        std::unique_lock lock(ft_index_cache_mtx_);
        std::tie(iter, insert_success) = ft_index_cache_map_.emplace(std::move(ft_index_cache_key)...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ft_index_cache_mtx_`

```
    {
        std::unique_lock lock(ft_index_cache_mtx_);
        std::tie(iter, insert_success) = ft_index_cache_map_.emplace(std::move(ft_index_cach...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `full`

```
import :index_hnsw;
import :index_full_text;
import :index_bmp;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## G

### `Get`

```
Status NewCatalog::Init(KVStore *kv_store) {
    auto kv_instance = kv_store->GetInstance();
    std::string db_string_id;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetAllKeyValue`

```
    auto kv_instance_ptr = kv_store_->GetInstance();
    auto all_key_values = kv_instance_ptr->GetAllKeyValue();
    auto meta_count = all_key_values...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetAllMemIndexInfo`

```

std::vector<std::pair<std::string, std::string>> NewCatalog::GetAllMemIndexInfo() {
    std::vector<std::pair<std::string, std::string>> result;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetBMPIndex`

```
            }
            if (mem_index_pair.second->GetBMPIndex() != nullptr) {
                result.push_back({mem_index_pair.first, "bmp"});
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetBlockLock`

```

Status NewCatalog::GetBlockLock(const std::string &block_key, std::shared_ptr<BlockLock> &block_lock) {
    block_lock = nullptr;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetCleanedMeta`

```

Status NewCatalog::GetCleanedMeta(TxnTimeStamp ts,
                                  KVInstance *kv_instance,
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetCleanedMetaImpl`

```
                                  std::vector<std::string> &drop_keys) {
    auto GetCleanedMetaImpl = [&](const std::vector<std::string> &keys) {
   ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetCurrentSegmentRowCount`

```
    //     SegmentID next_segment_id = table_ptr->GetNextSegmentID();
    //     size_t current_segment_row_count = table_ptr->GetCurrentSegmentRowCou...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetEMVBIndex`

```
            }
            if (mem_index_pair.second->GetEMVBIndex() != nullptr) {
                result.push_back({mem_index_pair.first, "emvb"});
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetEncodeKeys`

```
    // Get encode keys for dropped metas.
    std::vector<std::string> keys_encode = GetEncodeKeys(metas);

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetFtIndexCache`

```

Status NewCatalog::GetFtIndexCache(const std::string &ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> &ft_index_cache) {
    std::unique_l...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetFulltextIndex`

```
            }
            if (mem_index_pair.second->GetFulltextIndex() != nullptr) {
                result.push_back({mem_index_pair.first, "full-te...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetHnswIndex`

```
        for (const auto &mem_index_pair : mem_index_map_) {
            if (mem_index_pair.second->GetHnswIndex() != nullptr) {
                result...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetIVFIndex`

```
            }
            if (mem_index_pair.second->GetIVFIndex() != nullptr) {
                result.push_back({mem_index_pair.first, "ivf"});
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetInstance`

```
Status NewCatalog::Init(KVStore *kv_store) {
    auto kv_instance = kv_store->GetInstance();
    std::string db_string_id;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetIterator`

```
    static constexpr std::string drop_prefix = "drop";
    auto iter = kv_instance->GetIterator();
    iter->Seek(drop_prefix);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetLastCleanupTS`

```

TxnTimeStamp NewCatalog::GetLastCleanupTS() const { return last_cleanup_ts_; }

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetMemIndex`

```

std::shared_ptr<MemIndex> NewCatalog::GetMemIndex(const std::string &mem_index_key, bool for_update) {
    std::shared_ptr<MemIndex> mem_index = null...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetNextSegmentID`

```
    //     SegmentID unsealed_segment_id = table_ptr->GetUnsealedSegmentID();
    //     SegmentID next_segment_id = table_ptr->GetNextSegmentID();
  ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetSecondaryIndex`

```
            }
            if (mem_index_pair.second->GetSecondaryIndex() != nullptr) {
                result.push_back({mem_index_pair.first, "second...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetSegmentUpdateTS`

```

Status NewCatalog::GetSegmentUpdateTS(const std::string &segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> &segment_update_ts) {
    segment_up...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetTableName`

```
    //     LOG_INFO(fmt::format("Table: {}, unsealed_segment_id: {}, next_segment_id: {}, current_segment_row_count: {}",
    //                      ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `GetUnsealedSegmentID`

```
    // for (const auto &table_ptr : table_ptrs) {
    //     SegmentID unsealed_segment_id = table_ptr->GetUnsealedSegmentID();
    //     SegmentID n...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `get`

```
    std::vector<std::shared_ptr<MetaKey>> metas;
    if (auto status = GetCleanedMeta(MAX_TIMESTAMP, kv_instance_ptr.get(), metas, dropped_keys); !sta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## H

### `hierarchy`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `higher`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `hnsw`

```
import :index_ivf;
import :index_hnsw;
import :index_full_text;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Init`

```

Status NewCatalog::Init(KVStore *kv_store) {
    auto kv_instance = kv_store->GetInstance();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `idx`

```
                                                               ColumnDef::FromJson(meta_infos[4])));
        } else if (type_str == "idx") {
         ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `idx_chunk`

```
                                                                     std::stoull(meta_infos[3])));
        } else if (type_str == "idx_chunk") {
     ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `idx_seg`

```
            metas.emplace_back(std::move(table_index_meta_key));
        } else if (type_str == "idx_seg") {
            metas.emplace_back(std::make_...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `import`

```

import :new_catalog;
import :new_txn;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `index_bmp`

```
import :index_full_text;
import :index_bmp;
import :index_emvb;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `index_emvb`

```
import :index_bmp;
import :index_emvb;
import :kv_code;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `index_full_text`

```
import :index_hnsw;
import :index_full_text;
import :index_bmp;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `index_hnsw`

```
import :index_ivf;
import :index_hnsw;
import :index_full_text;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_hnsw;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `index_name_`

```
                                                                    table_index_meta_key->table_id_str_,
                                             ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `index_secondary`

```
import :table_index_meta;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:new_catalog.impl;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `infinity_context`

```
import :buffer_manager;
import :infinity_context;
import :fast_rough_filter;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:new_catalog.impl;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `initialize`

```
    if (!status.ok()) {
        UnrecoverableError("Can't initialize latest ID");
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `insert_success`

```
Status NewCatalog::AddBlockLock(std::string block_key) {
    bool insert_success = false;
    std::unordered_map<std::string, std::shared_ptr<BlockLoc...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `iter`

```
    bool insert_success = false;
    std::unordered_map<std::string, std::shared_ptr<BlockLock>>::iterator iter;
    {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `iterator`

```
    bool insert_success = false;
    std::unordered_map<std::string, std::shared_ptr<BlockLock>>::iterator iter;
    {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ivf`

```
import :index_secondary;
import :index_ivf;
import :index_hnsw;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## K

### `KEY`

```
        } else {
            LOG_INFO(fmt::format("META[{}] KEY: {}", idx, meta_key->ToString()));
        }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `KVInstance`

```
Status NewCatalog::GetCleanedMeta(TxnTimeStamp ts,
                                  KVInstance *kv_instance,
                                  std::v...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `KVStore`

```

NewCatalog::NewCatalog(KVStore *kv_store) : kv_store_(kv_store) {}

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Key`

```

Status NewCatalog::DropBlockLockByBlockKey(const std::string &block_key) {
    bool delete_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `KeyEncode`

```
                auto *db_meta_key = static_cast<DBMetaKey *>(meta.get());
                keys_encode.emplace_back(KeyEncode::CatalogDbKey(db_meta_key...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `key`

```
import :column_index_reader;
import :meta_key;
import :db_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `keys`

```
                                  std::vector<std::shared_ptr<MetaKey>> &metas,
                                  std::vector<std::string> &drop_keys)...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `keys_encode`

```
    // Get encode keys for dropped metas.
    std::vector<std::string> keys_encode = GetEncodeKeys(metas);

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `kv_code`

```
import :index_emvb;
import :kv_code;
import :config;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `kv_instance`

```
Status NewCatalog::Init(KVStore *kv_store) {
    auto kv_instance = kv_store->GetInstance();
    std::string db_string_id;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `kv_instance_ptr`

```
std::vector<std::shared_ptr<MetaKey>> NewCatalog::MakeMetaKeys() const {
    auto kv_instance_ptr = kv_store_->GetInstance();
    auto all_key_values ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `kv_store`

```
import :status;
import :kv_store;
import :logger;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `kv_store_`

```

NewCatalog::NewCatalog(KVStore *kv_store) : kv_store_(kv_store) {}

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (auto status = GetCleanedMeta(MAX_TIMESTAMP, kv_instance_ptr.get(), metas, dropped_keys); !status.ok()) {
        LOG_ERROR((fmt::format("GetCl...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `LOG_INFO`

```
        } else {
            LOG_INFO(fmt::format("META[{}] KEY: {}", idx, meta_key->ToString()));
        }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (!delete_success) {
        LOG_WARN(fmt::format("Block key: {} not found", block_key));
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ListTables`

```
    std::unique_ptr<SystemCache> system_cache = meta_tree->RestoreSystemCache(storage_ptr);
    // std::vector<MetaTableObject *> table_ptrs = meta_tr...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `last_cleanup_ts_`

```

void NewCatalog::SetLastCleanupTS(TxnTimeStamp cleanup_ts) { last_cleanup_ts_ = cleanup_ts; }

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `latest`

```
    if (!status.ok()) {
        UnrecoverableError("Can't initialize latest ID");
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `lck`

```
    {
        std::shared_lock<std::shared_mutex> lck(block_lock_mtx_);
        if (auto iter = block_lock_map_.find(block_key); iter != block_lock_ma...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `level`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `lhs`

```
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), metas.en...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `lock`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `logger`

```
import :kv_store;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `lower`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## M

### `MAX_TIMESTAMP`

```
    std::vector<std::shared_ptr<MetaKey>> metas;
    if (auto status = GetCleanedMeta(MAX_TIMESTAMP, kv_instance_ptr.get(), metas, dropped_keys); !sta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `META`

```
        } else {
            LOG_INFO(fmt::format("META[{}] KEY: {}", idx, meta_key->ToString()));
        }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `MakeMetaKeys`

```
std::shared_ptr<MetaTree> NewCatalog::MakeMetaTree() const {
    auto entries = this->MakeMetaKeys();
    auto meta_tree_ptr = MetaTree::MakeMetaTree(...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `MakeMetaTree`

```

std::shared_ptr<MetaTree> NewCatalog::MakeMetaTree() const {
    auto entries = this->MakeMetaKeys();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `MemIndex`

```

std::shared_ptr<MemIndex> NewCatalog::GetMemIndex(const std::string &mem_index_key, bool for_update) {
    std::shared_ptr<MemIndex> mem_index = null...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `MetaKey`

```
                                  KVInstance *kv_instance,
                                  std::vector<std::shared_ptr<MetaKey>> &metas,
           ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `MetaParse`

```

        std::shared_ptr<MetaKey> meta_key = MetaParse(pair.first, pair.second);
        if (meta_key == nullptr) {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `MetaTableObject`

```
    std::unique_ptr<SystemCache> system_cache = meta_tree->RestoreSystemCache(storage_ptr);
    // std::vector<MetaTableObject *> table_ptrs = meta_tr...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `MetaTree`

```

std::shared_ptr<MetaTree> NewCatalog::MakeMetaTree() const {
    auto entries = this->MakeMetaKeys();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `MetaType`

```
        switch (meta->type_) {
            case MetaType::kDB: {
                auto *db_meta_key = static_cast<DBMetaKey *>(meta.get());
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `make_shared`

```
        std::unique_lock lock(block_lock_mtx_);
        std::tie(iter, insert_success) = block_lock_map_.emplace(std::move(block_key), std::make_share...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `mem_index`

```
import :default_values;
import :mem_index;
import :column_index_reader;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `mem_index_key`

```

std::shared_ptr<MemIndex> NewCatalog::GetMemIndex(const std::string &mem_index_key, bool for_update) {
    std::shared_ptr<MemIndex> mem_index = null...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `mem_index_map_`

```
    std::unique_lock<std::shared_mutex> lck(mem_index_mtx_);
    if (auto iter = mem_index_map_.find(mem_index_key); iter != mem_index_map_.end()) {
 ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `mem_index_mtx_`

```
    std::shared_ptr<MemIndex> mem_index = nullptr;
    std::unique_lock<std::shared_mutex> lck(mem_index_mtx_);
    if (auto iter = mem_index_map_.fin...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `mem_index_pair`

```
        std::unique_lock lock(mem_index_mtx_);
        for (const auto &mem_index_pair : mem_index_map_) {
            if (mem_index_pair.second->GetH...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `message`

```
    if (auto status = GetCleanedMeta(MAX_TIMESTAMP, kv_instance_ptr.get(), metas, dropped_keys); !status.ok()) {
        LOG_ERROR((fmt::format("GetCl...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta`

```
import :column_index_reader;
import :meta_key;
import :db_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_count`

```
    auto all_key_values = kv_instance_ptr->GetAllKeyValue();
    auto meta_count = all_key_values.size();

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_infos`

```
        const std::string &meta_str = keys[2];
        auto meta_infos = infinity::Partition(meta_str, '/');
        if (type_str == "db") {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_key`

```
import :column_index_reader;
import :meta_key;
import :db_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_keys`

```

    std::vector<std::shared_ptr<MetaKey>> meta_keys;
    meta_keys.reserve(meta_count);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_str`

```
        const std::string &type_str = keys[1];
        const std::string &meta_str = keys[2];
        auto meta_infos = infinity::Partition(meta_str, ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_tree`

```
    auto entries = this->MakeMetaKeys();
    auto meta_tree_ptr = MetaTree::MakeMetaTree(entries);
    return meta_tree_ptr;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_tree_ptr`

```
    auto entries = this->MakeMetaKeys();
    auto meta_tree_ptr = MetaTree::MakeMetaTree(entries);
    return meta_tree_ptr;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_tree_str`

```
    // std::vector<> = meta_tree->Check();
    // std::string meta_tree_str = meta_tree->ToJson().dump(4);
    // LOG_INFO(meta_tree_str);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `meta_type`

```
import :catalog_cache;
import :meta_type;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `metas`

```
                                  KVInstance *kv_instance,
                                  std::vector<std::shared_ptr<MetaKey>> &metas,
           ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `missing`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `module`

```

module infinity_core:new_catalog.impl;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `move`

```
        std::unique_lock lock(block_lock_mtx_);
        std::tie(iter, insert_success) = block_lock_map_.emplace(std::move(block_key), std::make_share...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## N

### `NEXT_DATABASE_ID`

```
    std::string db_string_id;
    Status status = kv_instance->Get(NEXT_DATABASE_ID.data(), db_string_id);
    if (!status.ok()) {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `NewCatalog`

```

NewCatalog::NewCatalog(KVStore *kv_store) : kv_store_(kv_store) {}

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Next`

```
        }
        iter->Next();
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `new_catalog`

```

module infinity_core:new_catalog.impl;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn;
import :status;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `next_segment_id`

```
    //     SegmentID unsealed_segment_id = table_ptr->GetUnsealedSegmentID();
    //     SegmentID next_segment_id = table_ptr->GetNextSegmentID();
  ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `nullptr`

```
Status NewCatalog::GetBlockLock(const std::string &block_key, std::shared_ptr<BlockLock> &block_lock) {
    block_lock = nullptr;
    {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## P

### `Partition`

```
        const std::string &meta_str = keys[2];
        auto meta_infos = infinity::Partition(meta_str, '/');
        if (type_str == "db") {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `PopMemIndex`

```

std::shared_ptr<MemIndex> NewCatalog::PopMemIndex(const std::string &mem_index_key) {
    std::unique_lock<std::shared_mutex> lck(mem_index_mtx_);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Put`

```
    if (!status.ok()) {
        kv_instance->Put(NEXT_DATABASE_ID.data(), "0");
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `pair`

```

std::vector<std::pair<std::string, std::string>> NewCatalog::GetAllMemIndexInfo() {
    std::vector<std::pair<std::string, std::string>> result;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `parse`

```
import data_type;
import parsed_expr;
import constant_expr;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `parsed_expr`

```
import data_type;
import parsed_expr;
import constant_expr;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `persistence_manager`

```
import :fast_rough_filter;
import :persistence_manager;
import :meta_key;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `push_back`

```
            if (mem_index_pair.second->GetHnswIndex() != nullptr) {
                result.push_back({mem_index_pair.first, "hnsw"});
                ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## R

### `Restore`

```

std::unique_ptr<SystemCache> NewCatalog::RestoreCatalogCache(Storage *storage_ptr) {
    LOG_INFO("Restore catalog cache");
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `RestoreCatalogCache`

```

std::unique_ptr<SystemCache> NewCatalog::RestoreCatalogCache(Storage *storage_ptr) {
    LOG_INFO("Restore catalog cache");
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `RestoreSystemCache`

```
    // LOG_INFO(meta_tree_str);
    std::unique_ptr<SystemCache> system_cache = meta_tree->RestoreSystemCache(storage_ptr);
    // std::vector<MetaTab...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `removing`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `result`

```
std::vector<std::pair<std::string, std::string>> NewCatalog::GetAllMemIndexInfo() {
    std::vector<std::pair<std::string, std::string>> result;
    {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `return`

```
    }
    return Status::OK();
}
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `rhs`

```
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), metas.en...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Seek`

```
    auto iter = kv_instance->GetIterator();
    iter->Seek(drop_prefix);
    TxnTimeStamp drop_ts;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `SegmentID`

```
    // for (const auto &table_ptr : table_ptrs) {
    //     SegmentID unsealed_segment_id = table_ptr->GetUnsealedSegmentID();
    //     SegmentID n...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `SegmentIndexMetaKey`

```
        } else if (type_str == "idx_seg") {
            metas.emplace_back(std::make_shared<SegmentIndexMetaKey>(std::move(meta_infos[0]),
           ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `SegmentMetaKey`

```
        } else if (type_str == "seg") {
            metas.emplace_back(std::make_shared<SegmentMetaKey>(std::move(meta_infos[0]), std::move(meta_infos...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `SegmentUpdateTS`

```

Status NewCatalog::AddSegmentUpdateTS(std::string segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> segment_update_ts) {
    bool insert_succes...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `SetLastCleanupTS`

```

void NewCatalog::SetLastCleanupTS(TxnTimeStamp cleanup_ts) { last_cleanup_ts_ = cleanup_ts; }

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Skip`

```
        const auto &pair = all_key_values[idx];
        // Skip dropped metas.
        if (!keys_encode.empty() && std::find(keys_encode.begin(), keys...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Status`

```

Status NewCatalog::Init(KVStore *kv_store) {
    auto kv_instance = kv_store->GetInstance();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Storage`

```

std::unique_ptr<SystemCache> NewCatalog::RestoreCatalogCache(Storage *storage_ptr) {
    LOG_INFO("Restore catalog cache");
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `SystemCache`

```

std::unique_ptr<SystemCache> NewCatalog::RestoreCatalogCache(Storage *storage_ptr) {
    LOG_INFO("Restore catalog cache");
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `second`

```
import :table_index_meta;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `secondary`

```
import :table_index_meta;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `seg`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `segment_id_`

```
                keys_encode.emplace_back(
                    KeyEncode::CatalogTableSegmentKey(segment_meta_key->db_id_str_, segment_meta_key->table_...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `segment_meta_key`

```
            case MetaType::kSegment: {
                auto *segment_meta_key = static_cast<SegmentMetaKey *>(meta.get());
                keys_encode...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `segment_update_ts`

```

Status NewCatalog::AddSegmentUpdateTS(std::string segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> segment_update_ts) {
    bool insert_succes...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `segment_update_ts_key`

```

Status NewCatalog::AddSegmentUpdateTS(std::string segment_update_ts_key, std::shared_ptr<SegmentUpdateTS> segment_update_ts) {
    bool insert_succes...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `segment_update_ts_map_`

```
        std::unique_lock lock(segment_update_ts_mtx_);
        std::tie(iter, insert_success) = segment_update_ts_map_.emplace(std::move(segment_updat...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `segment_update_ts_mtx_`

```
    {
        std::unique_lock lock(segment_update_ts_mtx_);
        std::tie(iter, insert_success) = segment_update_ts_map_.emplace(std::move(segment...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `shared_lock`

```
    {
        std::shared_lock<std::shared_mutex> lck(block_lock_mtx_);
        if (auto iter = block_lock_map_.find(block_key); iter != block_lock_ma...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `shared_mutex`

```
    {
        std::shared_lock<std::shared_mutex> lck(block_lock_mtx_);
        if (auto iter = block_lock_map_.find(block_key); iter != block_lock_ma...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `shared_ptr`

```
    bool insert_success = false;
    std::unordered_map<std::string, std::shared_ptr<BlockLock>>::iterator iter;
    {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `size`

```
    std::sort(metas.begin(), metas.end(), [&](const std::shared_ptr<MetaKey> &lhs, const std::shared_ptr<MetaKey> &rhs) {
        return static_cast<s...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `size_t`

```
    std::sort(metas.begin(), metas.end(), [&](const std::shared_ptr<MetaKey> &lhs, const std::shared_ptr<MetaKey> &rhs) {
        return static_cast<s...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `sort`

```
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), metas.en...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `starts_with`

```

    while (iter->Valid() && iter->Key().starts_with(drop_prefix)) {
        std::string drop_key = iter->Key().ToString();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `statement_common`

```
import create_index_info;
import statement_common;
import data_type;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `static`

```

    static constexpr std::string drop_prefix = "drop";
    auto iter = kv_instance->GetIterator();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `static_cast`

```
    std::sort(metas.begin(), metas.end(), [&](const std::shared_ptr<MetaKey> &lhs, const std::shared_ptr<MetaKey> &rhs) {
        return static_cast<s...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `status`

```
import :new_txn;
import :status;
import :kv_store;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `storage_ptr`

```

std::unique_ptr<SystemCache> NewCatalog::RestoreCatalogCache(Storage *storage_ptr) {
    LOG_INFO("Restore catalog cache");
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `stoull`

```
        if (type_str == "db") {
            metas.emplace_back(std::make_shared<DBMetaKey>(std::move(meta_infos[2]), std::move(meta_infos[0]), std::st...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `string`

```
    auto kv_instance = kv_store->GetInstance();
    std::string db_string_id;
    Status status = kv_instance->Get(NEXT_DATABASE_ID.data(), db_string_...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `switch`

```
    for (auto &meta : metas) {
        switch (meta->type_) {
            case MetaType::kDB: {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `system_cache`

```
    // LOG_INFO(meta_tree_str);
    std::unique_ptr<SystemCache> system_cache = meta_tree->RestoreSystemCache(storage_ptr);
    // std::vector<MetaTab...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## T

### `Table`

```

Status NewCatalog::AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache) {
    bool insert_success =...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `TableColumnKey`

```
                auto *table_column_meta_key = static_cast<TableColumnMetaKey *>(meta.get());
                keys_encode.emplace_back(KeyEncode::Table...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `TableColumnMetaKey`

```
        } else if (type_str == "tbl_col") {
            std::shared_ptr<TableColumnMetaKey> table_column_meta_key =
                std::make_shared<T...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `TableIndexMetaKey`

```
        } else if (type_str == "idx") {
            std::shared_ptr<TableIndexMetaKey> table_index_meta_key = std::make_shared<TableIndexMetaKey>(std:...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `TableIndexReaderCache`

```

Status NewCatalog::AddFtIndexCache(std::string ft_index_cache_key, std::shared_ptr<TableIndexReaderCache> ft_index_cache) {
    bool insert_success =...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `TableMetaKey`

```
        } else if (type_str == "tbl") {
            std::shared_ptr<TableMetaKey> table_meta_key =
                std::make_shared<TableMetaKey>(std:...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `TableNameMetaKey`

```
        } else if (type_str == "tbl_name") {
            std::shared_ptr<TableNameMetaKey> table_name_meta_key =
                std::make_shared<Tabl...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ToJson`

```
    // std::vector<> = meta_tree->Check();
    // std::string meta_tree_str = meta_tree->ToJson().dump(4);
    // LOG_INFO(meta_tree_str);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `ToString`

```
    while (iter->Valid() && iter->Key().starts_with(drop_prefix)) {
        std::string drop_key = iter->Key().ToString();
        std::string commit_...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `TxnTimeStamp`

```

Status NewCatalog::AddBlockLock(std::string block_key, TxnTimeStamp checkpoint_ts) {
    bool insert_success = false;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_column_meta_key`

```
        } else if (type_str == "tbl_col") {
            std::shared_ptr<TableColumnMetaKey> table_column_meta_key =
                std::make_shared<T...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_def`

```
import :db_meta;
import :table_def;
import :table_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_id_str_`

```
                keys_encode.emplace_back(KeyEncode::TableColumnKey(table_column_meta_key->db_id_str_,
                                                ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_index_meta`

```
import :column_meta;
import :table_index_meta;
import :index_secondary;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_index_meta_key`

```
        } else if (type_str == "idx") {
            std::shared_ptr<TableIndexMetaKey> table_index_meta_key = std::make_shared<TableIndexMetaKey>(std:...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_meta`

```
import :table_def;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_meta_key`

```
        } else if (type_str == "tbl") {
            std::shared_ptr<TableMetaKey> table_meta_key =
                std::make_shared<TableMetaKey>(std:...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_name_`

```
        } else if (type_str == "tbl_name") {
            std::shared_ptr<TableNameMetaKey> table_name_meta_key =
                std::make_shared<Tabl...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_name_meta_key`

```
        } else if (type_str == "tbl_name") {
            std::shared_ptr<TableNameMetaKey> table_name_meta_key =
                std::make_shared<Tabl...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_ptr`

```
    std::unique_ptr<SystemCache> system_cache = meta_tree->RestoreSystemCache(storage_ptr);
    // std::vector<MetaTableObject *> table_ptrs = meta_tr...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `table_ptrs`

```
    std::unique_ptr<SystemCache> system_cache = meta_tree->RestoreSystemCache(storage_ptr);
    // std::vector<MetaTableObject *> table_ptrs = meta_tr...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `tbl`

```
            metas.emplace_back(std::make_shared<DBMetaKey>(std::move(meta_infos[2]), std::move(meta_infos[0]), std::stoull(meta_infos[1])));
        }...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `tbl_col`

```
                                                              std::stoull(meta_infos[3])));
        } else if (type_str == "tbl_col") {
            st...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `tbl_name`

```
            metas.emplace_back(std::move(table_meta_key));
        } else if (type_str == "tbl_name") {
            std::shared_ptr<TableNameMetaKey> ...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `text`

```
import :index_hnsw;
import :index_full_text;
import :index_bmp;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `them`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `tie`

```
        std::unique_lock lock(block_lock_mtx_);
        std::tie(iter, insert_success) = block_lock_map_.emplace(std::move(block_key), std::make_share...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `type`

```
import :catalog_cache;
import :meta_type;

```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `type_`

```
    auto GetCleanedMetaImpl = [&](const std::vector<std::string> &keys) {
        const std::string &type_str = keys[1];
        const std::string &me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `type_str`

```
    auto GetCleanedMetaImpl = [&](const std::vector<std::string> &keys) {
        const std::string &type_str = keys[1];
        const std::string &me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## U

### `Unknown`

```
        } else {
            UnrecoverableError("Unknown meta key type.");
        }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError("Can't initialize latest ID");
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `UpdateBegin`

```
    if (for_update) {
        mem_index->UpdateBegin();
    }
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `unique_lock`

```
    {
        std::unique_lock lock(block_lock_mtx_);
        std::tie(iter, insert_success) = block_lock_map_.emplace(std::move(block_key), std::make...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<SystemCache> NewCatalog::RestoreCatalogCache(Storage *storage_ptr) {
    LOG_INFO("Restore catalog cache");
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `unordered_map`

```
    bool insert_success = false;
    std::unordered_map<std::string, std::shared_ptr<BlockLock>>::iterator iter;
    {
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `unsealed_segment_id`

```
    // for (const auto &table_ptr : table_ptrs) {
    //     SegmentID unsealed_segment_id = table_ptr->GetUnsealedSegmentID();
    //     SegmentID n...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `utility`

```
import :logger;
import :utility;
import :buffer_manager;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## V

### `Valid`

```

    while (iter->Valid() && iter->Key().starts_with(drop_prefix)) {
        std::string drop_key = iter->Key().ToString();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Value`

```
        std::string drop_key = iter->Key().ToString();
        std::string commit_ts_str = iter->Value().ToString();
        drop_ts = std::stoull(com...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `vector`

```

std::vector<std::pair<std::string, std::string>> NewCatalog::GetAllMemIndexInfo() {
    std::vector<std::pair<std::string, std::string>> result;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `virtual_store`

```
import :config;
import :virtual_store;
import :logger;
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `void`

```

void NewCatalog::DropSegmentUpdateTSByKey(const std::string &segment_update_ts_key) {
    std::unique_lock lock(segment_update_ts_mtx_);
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `when`

```
    }
    // Delete entities at lower hierarchy level first to avoid missing them when removing higher-level entities.
    std::sort(metas.begin(), me...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `while`

```

    while (iter->Valid() && iter->Key().starts_with(drop_prefix)) {
        std::string drop_key = iter->Key().ToString();
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
