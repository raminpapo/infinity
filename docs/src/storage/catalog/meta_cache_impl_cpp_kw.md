# Keywords Index: meta_cache_impl.cpp

**Source:** `src/storage/catalog/meta_cache_impl.cpp`
**Total Keywords:** 321

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `auto`

```
    std::unique_lock lock(mtx_);
    auto segment_iter = segment2tag2value_.find(segment_id);
    if (segment_iter == segment2tag2value_.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `back`

```
    while (lru_.size() > capacity_) {
        CacheItem &item = lru_.back();
        switch (item.meta_cache_->type()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `begin`

```
                    const std::vector<std::shared_ptr<CacheInfo>> &cache_infos,
                    TxnTimeStamp begin_ts) {
    std::unique_lock lock...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `begin_ts`

```
                    const std::vector<std::shared_ptr<CacheInfo>> &cache_infos,
                    TxnTimeStamp begin_ts) {
    std::unique_lock lock...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `begin_ts_`

```
                    DBCacheInfo *db_cache_info = static_cast<DBCacheInfo *>(cache_info.get());
                    std::shared_ptr<MetaDbCache> db_cac...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `bool`

```
}
bool MetaDbCache::is_dropped() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `break`

```
                    PutDbNolock(db_cache);
                    break;
                }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `CacheInfo`

```
void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>> ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `CacheItem`

```
    if (iter != dbs_.end()) {
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        auto cache_iter = db_map_ref.f...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `CacheStatus`

```

CacheStatus MetaCache::GetCacheStatus(MetaCacheType cache_type) const {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `CacheType`

```

std::string ToString(MetaCacheType type) {
    switch (type) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `CatalogDbPrefix`

```
void MetaCache::PutDbNolock(const std::shared_ptr<MetaDbCache> &db_cache) {
    const std::string name = KeyEncode::CatalogDbPrefix(db_cache->name());...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `CatalogIndexPrefix`

```
    const u64 table_id = index_cache->table_id();
    const std::string name = KeyEncode::CatalogIndexPrefix(std::to_string(db_id), std::to_string(tab...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `CatalogTablePrefix`

```
    u64 db_id = table_cache->db_id();
    std::string name = KeyEncode::CatalogTablePrefix(std::to_string(db_id), table_name);
    TxnTimeStamp commit...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `ColumnDef`

```

std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> MetaTableCache::get_columns() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Commit`

```

Status MetaCache::EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts) ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache`

```

module infinity_core:meta_cache.impl;

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache_info`

```
void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>> ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache_infos`

```
void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>> ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache_item`

```

void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>>...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache_items`

```

void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>>...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache_iter`

```
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        auto cache_iter = db_map_ref.find(commit_ts);
        if (ca...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache_mtx_`

```
                    TxnTimeStamp begin_ts) {
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache_type`

```
        for (const auto &cache_info : cache_infos) {
            switch (cache_info->cache_type_) {
                case CacheType::kDb: {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cache_type_`

```
        for (const auto &cache_info : cache_infos) {
            switch (cache_info->cache_type_) {
                case CacheType::kDb: {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `cached`

```
    for (const auto &db : dbs_) {
        LOG_TRACE(fmt::format("cached db: {}", db.first));
    }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `caches`

```
                    std::shared_ptr<MetaDbCache> db_cache = GetDbNolock(db_cache_info->db_name_, db_cache_info->begin_ts_);
                    // The...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `capacity_`

```
void MetaCache::TrimCacheNolock() {
    while (lru_.size() > capacity_) {
        CacheItem &item = lru_.back();
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `case`

```
    switch (type) {
        case MetaCacheType::kCreateDB: {
            return "database";
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `columns`

```

std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> MetaTableCache::get_columns() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `columns_`

```
    std::unique_lock lock(mtx_);
    return columns_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `columns_ptr_`

```
                                TableCacheColumnInfo *table_cache_column_info = static_cast<TableCacheColumnInfo *>(cache_info.get());
               ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `comment`

```
}
void MetaDbCache::set_comment(const std::shared_ptr<std::string> &comment) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `comment_`

```
    std::unique_lock lock(mtx_);
    get_comment_ = true;
    comment_ = comment;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `commit`

```
}
u64 MetaDbCache::commit_ts() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `commit_ts`

```
}
u64 MetaDbCache::commit_ts() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `commit_ts_`

```
    std::unique_lock lock(mtx_);
    return commit_ts_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `const`

```

MetaCacheType MetaBaseCache::type() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `contains`

```
                if (iter != dbs_.end()) {
                    if (iter->second.contains(db_cache->commit_ts())) {
                        result.push_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `created`

```
    std::unique_lock lock(mtx_);
    std::string extend = is_dropped_ ? "dropped" : "created";
    return fmt::format("db_name: {}, db_id: {}, commit_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## D

### `DBCacheCommentInfo`

```
                            case DBCacheInfoType::kComment: {
                                DBCacheCommentInfo *db_cache_info = static_cast<DBCacheC...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `DBCacheInfo`

```
                case CacheType::kDb: {
                    DBCacheInfo *db_cache_info = static_cast<DBCacheInfo *>(cache_info.get());
                ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `DBCacheInfoType`

```
                        switch (db_cache_info->info_type_) {
                            case DBCacheInfoType::kComment: {
                           ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `database`

```
        case MetaCacheType::kCreateDB: {
            return "database";
        }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_cache`

```
                case MetaCacheType::kCreateDB: {
                    std::shared_ptr<MetaDbCache> db_cache = std::static_pointer_cast<MetaDbCache>(cac...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_cache_info`

```
                case CacheType::kDb: {
                    DBCacheInfo *db_cache_info = static_cast<DBCacheInfo *>(cache_info.get());
                ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_cache_ptr`

```
            case EraseCacheType::kEraseDB: {
                const MetaEraseDbCache *db_cache_ptr = static_cast<MetaEraseDbCache *>(cache_item.get());...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_hit_count_`

```
            if (begin_ts > commit_ts) {
                ++db_hit_count_;
                TouchNolock(r_cache_iter->second);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_id`

```
}
u64 MetaDbCache::db_id() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_id_`

```
    std::unique_lock lock(mtx_);
    return db_id_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_key`

```
}
const std::string &MetaDbCache::db_key() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_key_`

```
    std::unique_lock lock(mtx_);
    return db_key_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_map_ref`

```
    if (iter != dbs_.end()) {
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        auto cache_iter = db_map_ref.f...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_name`

```
    std::unique_lock lock(mtx_);
    return db_name_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_name_`

```
    std::unique_lock lock(mtx_);
    return db_name_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `db_request_count_`

```
    const std::string name = KeyEncode::CatalogDbPrefix(db_name);
    ++db_request_count_;
    auto iter = dbs_.find(name);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `dbs_`

```

    auto iter = dbs_.find(name);
    if (iter != dbs_.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Invalid meta type");
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `detail`

```
}
std::string MetaDbCache::detail() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `dropped`

```
    std::unique_lock lock(mtx_);
    std::string extend = is_dropped_ ? "dropped" : "created";
    return fmt::format("db_name: {}, db_id: {}, commit_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## E

### `Erase`

```

Status MetaCache::EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts) ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `EraseAndCommitKV`

```

Status MetaCache::EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts) ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `EraseBaseCache`

```

Status MetaCache::EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts) ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `EraseCacheType`

```
        switch (cache_item->type_) {
            case EraseCacheType::kEraseDB: {
                const MetaEraseDbCache *db_cache_ptr = static_cast<M...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `EraseDbNolock`

```
                const MetaEraseDbCache *db_cache_ptr = static_cast<MetaEraseDbCache *>(cache_item.get());
                EraseDbNolock(db_cache_ptr->...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `EraseIndexNolock`

```
                const MetaEraseIndexCache *index_cache_ptr = static_cast<MetaEraseIndexCache *>(cache_item.get());
                EraseIndexNolock(in...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `EraseTableNolock`

```
                const MetaEraseTableCache *table_cache_ptr = static_cast<MetaEraseTableCache *>(cache_item.get());
                EraseTableNolock(ta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `empty`

```

    if (!cache_items.empty()) {
        latest_erased_ts_ = commit_ts;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `end`

```
    std::unique_lock lock(mtx_);
    std::string extend = is_dropped_ ? "dropped" : "created";
    return fmt::format("db_name: {}, db_id: {}, commit_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `erase`

```
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_era...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `erased`

```
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_era...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `error`

```
        default: {
            UnrecoverableError("Unexpected error");
        }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `extend`

```
    std::unique_lock lock(mtx_);
    std::string extend = is_dropped_ ? "dropped" : "created";
    return fmt::format("db_name: {}, db_id: {}, commit_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## F

### `Find`

```
    if (iter != tables_.end()) {
        LOG_TRACE(fmt::format("Find table cache name: {}", name));
        std::map<u64, std::list<CacheItem>::iterat...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `find`

```
    std::unique_lock lock(mtx_);
    auto segment_iter = segment2tag2value_.find(segment_id);
    if (segment_iter == segment2tag2value_.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `first`

```
        for (auto r_cache_iter = db_map_ref.rbegin(); r_cache_iter != db_map_ref.rend(); ++r_cache_iter) {
            TxnTimeStamp commit_ts = r_cach...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `fmt`

```
    std::string extend = is_dropped_ ? "dropped" : "created";
    return fmt::format("db_name: {}, db_id: {}, commit_ts: {},  {}", db_name_, db_id_, c...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `format`

```
    std::string extend = is_dropped_ ? "dropped" : "created";
    return fmt::format("db_name: {}, db_id: {}, commit_ts: {},  {}", db_name_, db_id_, c...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `from`

```
                    std::shared_ptr<MetaDbCache> db_cache = GetDbNolock(db_cache_info->db_name_, db_cache_info->begin_ts_);
                    // The...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## G

### `GetAllCacheItems`

```

std::vector<std::shared_ptr<MetaBaseCache>> MetaCache::GetAllCacheItems() const {
    std::vector<std::shared_ptr<MetaBaseCache>> result;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `GetCacheStatus`

```

CacheStatus MetaCache::GetCacheStatus(MetaCacheType cache_type) const {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `GetDb`

```
                    DBCacheInfo *db_cache_info = static_cast<DBCacheInfo *>(cache_info.get());
                    std::shared_ptr<MetaDbCache> db_cac...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `GetDbNolock`

```
                    DBCacheInfo *db_cache_info = static_cast<DBCacheInfo *>(cache_info.get());
                    std::shared_ptr<MetaDbCache> db_cac...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `GetIndex`

```
                    const IndexCacheInfo *index_cache_info = static_cast<IndexCacheInfo *>(cache_info.get());
                    std::shared_ptr<Meta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `GetIndexNolock`

```
                    const IndexCacheInfo *index_cache_info = static_cast<IndexCacheInfo *>(cache_info.get());
                    std::shared_ptr<Meta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `GetTable`

```
                    std::shared_ptr<MetaTableCache> table_cache =
                        GetTableNolock(table_cache_info->db_id_, table_cache_info->t...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `GetTableNolock`

```
                    std::shared_ptr<MetaTableCache> table_cache =
                        GetTableNolock(table_cache_info->db_id_, table_cache_info->t...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `get`

```
    std::unique_lock lock(mtx_);
    get_comment_ = true;
    comment_ = comment;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `get_columns`

```

std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> MetaTableCache::get_columns() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `get_comment`

```
    std::unique_lock lock(mtx_);
    get_comment_ = true;
    comment_ = comment;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `get_comment_`

```
    std::unique_lock lock(mtx_);
    get_comment_ = true;
    comment_ = comment;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `get_index_def`

```

std::shared_ptr<IndexBase> MetaIndexCache::get_index_def() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `get_index_ids`

```

std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> MetaTableCache::get_index_ids() const {
    std::uni...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `get_segment_tag`

```

std::optional<u64> MetaTableCache::get_segment_tag(SegmentID segment_id, const std::string &tag) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `get_segments`

```

std::shared_ptr<std::vector<SegmentID>> MetaTableCache::get_segments() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `IndexBase`

```

std::shared_ptr<IndexBase> MetaIndexCache::get_index_def() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `IndexCacheIndexDefInfo`

```
                            case IndexCacheInfoType::kIndexDef: {
                                IndexCacheIndexDefInfo *index_cache_index_def_info =...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `IndexCacheInfo`

```
                case CacheType::kIndex: {
                    const IndexCacheInfo *index_cache_info = static_cast<IndexCacheInfo *>(cache_info.get())...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `IndexCacheInfoType`

```
                        switch (index_cache_info->info_type_) {
                            case IndexCacheInfoType::kIndexDef: {
                    ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError("Invalid meta type");
        }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `import`

```

import :meta_cache;
import std;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index`

```
        case MetaCacheType::kCreateIndex: {
            return "index";
        }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_cache`

```
                case MetaCacheType::kCreateIndex: {
                    std::shared_ptr<MetaIndexCache> index_cache = std::static_pointer_cast<MetaInd...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_cache_index_def_info`

```
                            case IndexCacheInfoType::kIndexDef: {
                                IndexCacheIndexDefInfo *index_cache_index_def_info =...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_cache_info`

```
                case CacheType::kIndex: {
                    const IndexCacheInfo *index_cache_info = static_cast<IndexCacheInfo *>(cache_info.get())...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_cache_ptr`

```
            case EraseCacheType::kEraseIndex: {
                const MetaEraseIndexCache *index_cache_ptr = static_cast<MetaEraseIndexCache *>(cache_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_def_`

```
    std::unique_lock lock(mtx_);
    return index_def_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_def_ptr`

```

void MetaIndexCache::set_index_def(const std::shared_ptr<IndexBase> &index_def_ptr) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_hit_count_`

```
            if (begin_ts > commit_ts) {
                ++index_hit_count_;
                TouchNolock(r_cache_iter->second);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_id`

```

std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> MetaTableCache::get_index_ids() const {
    std::uni...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_id_`

```
    std::unique_lock lock(mtx_);
    return index_id_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_ids`

```

std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> MetaTableCache::get_index_ids() const {
    std::uni...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_ids_ptr_`

```
    std::unique_lock lock(mtx_);
    return {index_ids_ptr_, index_names_ptr_};
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_key`

```

const std::string &MetaIndexCache::index_key() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_key_`

```
    std::unique_lock lock(mtx_);
    return index_key_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_map_ref`

```
    if (iter != indexes_.end()) {
        std::map<u64, std::list<CacheItem>::iterator> &index_map_ref = iter->second;
        for (auto r_cache_iter ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_name`

```
    std::unique_lock lock(mtx_);
    return {index_ids_ptr_, index_names_ptr_};
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_name_`

```
    std::unique_lock lock(mtx_);
    return index_name_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_names`

```
    std::unique_lock lock(mtx_);
    return {index_ids_ptr_, index_names_ptr_};
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_names_ptr_`

```
    std::unique_lock lock(mtx_);
    return {index_ids_ptr_, index_names_ptr_};
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `index_request_count_`

```
    const std::string name = KeyEncode::CatalogIndexPrefix(std::to_string(db_id), std::to_string(table_id), index_name);
    ++index_request_count_;
 ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `indexes_`

```

    auto iter = indexes_.find(name);
    if (iter != indexes_.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:meta_cache.impl;

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:meta_cache.impl;

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `infinity_exception`

```
import std;
import :infinity_exception;
import :kv_code;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `info`

```
void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>> ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `info_type_`

```
                    if (db_cache != nullptr) {
                        switch (db_cache_info->info_type_) {
                            case DBCacheIn...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `infos`

```
void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>> ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `is_dropped`

```
    std::unique_lock lock(mtx_);
    std::string extend = is_dropped_ ? "dropped" : "created";
    return fmt::format("db_name: {}, db_id: {}, commit_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `is_dropped_`

```
    std::unique_lock lock(mtx_);
    std::string extend = is_dropped_ ? "dropped" : "created";
    return fmt::format("db_name: {}, db_id: {}, commit_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `item`

```

void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>>...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `items`

```

void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>>...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `iter`

```
    std::unique_lock lock(mtx_);
    auto segment_iter = segment2tag2value_.find(segment_id);
    if (segment_iter == segment2tag2value_.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `iterator`

```
    if (iter != dbs_.end()) {
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        auto cache_iter = db_map_ref.f...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `KVInstance`

```

Status MetaCache::EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts) ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `KeyEncode`

```
void MetaCache::PutDbNolock(const std::shared_ptr<MetaDbCache> &db_cache) {
    const std::string name = KeyEncode::CatalogDbPrefix(db_cache->name());...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `kv_code`

```
import :infinity_exception;
import :kv_code;
import :logger;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `kv_instance`

```

Status MetaCache::EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts) ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `kv_store`

```
import :logger;
import :kv_store;

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `LOG_INFO`

```
        }
        LOG_INFO(fmt::format("name: {}, commit: {}", item.name_, commit_ts));
    }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `LOG_TRACE`

```
        }
        LOG_TRACE(fmt::format("Put cache items: {}", cache_items.size()));

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `larger`

```
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_era...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `latest_erased_ts_`

```
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_erased_ts_) {
        for (const auto &cac...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `list`

```
    if (iter != dbs_.end()) {
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        auto cache_iter = db_map_ref.f...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `lock`

```
MetaCacheType MetaBaseCache::type() const {
    std::unique_lock lock(mtx_);
    return type_;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `logger`

```
import :kv_code;
import :logger;
import :kv_store;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `lru_`

```
    // db is not in map
    lru_.push_front({name, db_cache});
    dbs_[name][commit_ts] = lru_.begin();
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## M

### `MetaBaseCache`

```

MetaCacheType MetaBaseCache::type() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `MetaCache`

```

std::string ToString(MetaCacheType type) {
    switch (type) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `MetaCacheType`

```

std::string ToString(MetaCacheType type) {
    switch (type) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `MetaDbCache`

```

MetaDbCache::~MetaDbCache() = default;

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `MetaEraseDbCache`

```
            case EraseCacheType::kEraseDB: {
                const MetaEraseDbCache *db_cache_ptr = static_cast<MetaEraseDbCache *>(cache_item.get());...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `MetaEraseIndexCache`

```
            case EraseCacheType::kEraseIndex: {
                const MetaEraseIndexCache *index_cache_ptr = static_cast<MetaEraseIndexCache *>(cache_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `MetaEraseTableCache`

```
            case EraseCacheType::kEraseTable: {
                const MetaEraseTableCache *table_cache_ptr = static_cast<MetaEraseTableCache *>(cache_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `MetaIndexCache`

```

std::string MetaIndexCache::name() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `MetaTableCache`

```

std::string MetaTableCache::name() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `map`

```
    if (iter != dbs_.end()) {
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        auto cache_iter = db_map_ref.f...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `meta`

```

module infinity_core:meta_cache.impl;

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `meta_base_cache`

```

void MetaCache::PutOrEraseNolock(const std::shared_ptr<MetaBaseCache> &meta_base_cache) {
    switch (meta_base_cache->type()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `meta_cache`

```

module infinity_core:meta_cache.impl;

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `meta_cache_`

```
            TouchNolock(cache_iter->second);
            cache_iter->second->meta_cache_ = db_cache;
            return;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `might`

```
                    std::shared_ptr<MetaDbCache> db_cache = GetDbNolock(db_cache_info->db_name_, db_cache_info->begin_ts_);
                    // The...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `more`

```
                    std::shared_ptr<MetaDbCache> db_cache = GetDbNolock(db_cache_info->db_name_, db_cache_info->begin_ts_);
                    // The...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `mtx_`

```
MetaCacheType MetaBaseCache::type() const {
    std::unique_lock lock(mtx_);
    return type_;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `name_`

```
    std::unique_lock lock(mtx_);
    return db_name_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `nullopt`

```
    if (segment_iter == segment2tag2value_.end()) {
        return std::nullopt;
    }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `nullptr`

```
                    // The cache might be erased from meta cache by TrimCacheNolock() while more caches are put to meta cache
                    if (...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `optional`

```

std::optional<u64> MetaTableCache::get_segment_tag(SegmentID segment_id, const std::string &tag) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## P

### `PrintLRU`

```

void MetaCache::PrintLRU() const {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Put`

```

void MetaCache::Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
                    const std::vector<std::shared_ptr<CacheInfo>>...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `PutDbNolock`

```
                    std::shared_ptr<MetaDbCache> db_cache = std::static_pointer_cast<MetaDbCache>(cache_item);
                    PutDbNolock(db_cach...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `PutIndexNolock`

```
                    std::shared_ptr<MetaIndexCache> index_cache = std::static_pointer_cast<MetaIndexCache>(cache_item);
                    PutIndexNo...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `PutOrErase`

```

Status MetaCache::PutOrErase(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items, KVInstance *kv_instance) {
    std::unique_lock lock(cac...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `PutOrEraseNolock`

```
    for (const auto &cache_item : cache_items) {
        PutOrEraseNolock(cache_item);
    }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `PutTableNolock`

```
                    std::shared_ptr<MetaTableCache> table_cache = std::static_pointer_cast<MetaTableCache>(cache_item);
                    PutTableNo...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `pop_back`

```
        }
        lru_.pop_back();
    }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `push_back`

```
                    if (iter->second.contains(db_cache->commit_ts())) {
                        result.push_back(item.meta_cache_);
                  ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `push_front`

```
    // db is not in map
    lru_.push_front({name, db_cache});
    dbs_[name][commit_ts] = lru_.begin();
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `put`

```
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_era...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## R

### `r_cache_iter`

```
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        for (auto r_cache_iter = db_map_ref.rbegin(); r_cache_iter !...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `rbegin`

```
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        for (auto r_cache_iter = db_map_ref.rbegin(); r_cache_iter !...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `rend`

```
        std::map<u64, std::list<CacheItem>::iterator> &db_map_ref = iter->second;
        for (auto r_cache_iter = db_map_ref.rbegin(); r_cache_iter !...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `result`

```
std::vector<std::shared_ptr<MetaBaseCache>> MetaCache::GetAllCacheItems() const {
    std::vector<std::shared_ptr<MetaBaseCache>> result;
    std::uni...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `return`

```
        case MetaCacheType::kCreateDB: {
            return "database";
        }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `SegmentID`

```

std::shared_ptr<std::vector<SegmentID>> MetaTableCache::get_segments() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Size`

```

size_t MetaCache::Size() const {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Status`

```

Status MetaCache::EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts) ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `second`

```
    }
    auto tag_iter = segment_iter->second.find(tag);
    if (tag_iter == segment_iter->second.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `segment2tag2value_`

```
    std::unique_lock lock(mtx_);
    segment2tag2value_[segment_id][tag] = value;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `segment_id`

```
    std::unique_lock lock(mtx_);
    return segment_ids_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `segment_id_`

```
                                TableCacheSegmentTagInfo *table_cache_segment_tag_info = static_cast<TableCacheSegmentTagInfo *>(cache_info.get());
  ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `segment_ids_`

```
    std::unique_lock lock(mtx_);
    return segment_ids_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `segment_iter`

```
    std::unique_lock lock(mtx_);
    auto segment_iter = segment2tag2value_.find(segment_id);
    if (segment_iter == segment2tag2value_.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `segments`

```

std::shared_ptr<std::vector<SegmentID>> MetaTableCache::get_segments() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `segments_`

```
                                TableCacheSegmentInfo *table_cache_segment_info = static_cast<TableCacheSegmentInfo *>(cache_info.get());
            ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `set_columns`

```

void MetaTableCache::set_columns(const std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> &columns) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `set_comment`

```
}
void MetaDbCache::set_comment(const std::shared_ptr<std::string> &comment) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `set_index_def`

```

void MetaIndexCache::set_index_def(const std::shared_ptr<IndexBase> &index_def_ptr) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `set_index_ids`

```

void MetaTableCache::set_index_ids(const std::shared_ptr<std::vector<std::string>> &index_ids,
                                   const std::shared_p...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `set_segment_tag`

```

void MetaTableCache::set_segment_tag(SegmentID segment_id, const std::string &tag, u64 value) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `set_segments`

```

void MetaTableCache::set_segments(const std::shared_ptr<std::vector<SegmentID>> &segments) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `shared_ptr`

```
}
void MetaDbCache::set_comment(const std::shared_ptr<std::string> &comment) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `should`

```
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_era...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `size`

```
        }
        LOG_TRACE(fmt::format("Put cache items: {}", cache_items.size()));

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `size_t`

```

size_t MetaCache::Size() const {
    std::unique_lock lock(cache_mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `splice`

```

void MetaCache::TouchNolock(std::list<CacheItem>::iterator iter) { lru_.splice(lru_.begin(), lru_, iter); }

```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `static_cast`

```
                case CacheType::kDb: {
                    DBCacheInfo *db_cache_info = static_cast<DBCacheInfo *>(cache_info.get());
                ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `static_pointer_cast`

```
                case MetaCacheType::kCreateDB: {
                    std::shared_ptr<MetaDbCache> db_cache = std::static_pointer_cast<MetaDbCache>(cac...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `std`

```
import :meta_cache;
import std;
import :infinity_exception;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `string`

```

std::string ToString(MetaCacheType type) {
    switch (type) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `switch`

```
std::string ToString(MetaCacheType type) {
    switch (type) {
        case MetaCacheType::kCreateDB: {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## T

### `TableCacheColumnInfo`

```
                            case TableCacheInfoType::kColumn: {
                                TableCacheColumnInfo *table_cache_column_info = static...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `TableCacheIndexInfo`

```
                            case TableCacheInfoType::kIndex: {
                                TableCacheIndexInfo *table_cache_index_info = static_ca...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `TableCacheInfo`

```
                case CacheType::kTable: {
                    TableCacheInfo *table_cache_info = static_cast<TableCacheInfo *>(cache_info.get());
    ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `TableCacheInfoType`

```
                        switch (table_cache_info->info_type_) {
                            case TableCacheInfoType::kIndex: {
                       ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `TableCacheSegmentInfo`

```
                            case TableCacheInfoType::kSegment: {
                                TableCacheSegmentInfo *table_cache_segment_info = sta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `TableCacheSegmentTagInfo`

```
                            case TableCacheInfoType::kSegmentTag: {
                                TableCacheSegmentTagInfo *table_cache_segment_tag_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `The`

```
                    std::shared_ptr<MetaDbCache> db_cache = GetDbNolock(db_cache_info->db_name_, db_cache_info->begin_ts_);
                    // The...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `ToString`

```

std::string ToString(MetaCacheType type) {
    switch (type) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `TouchNolock`

```
        if (cache_iter != db_map_ref.end()) {
            TouchNolock(cache_iter->second);
            cache_iter->second->meta_cache_ = db_cache;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `TrimCacheNolock`

```
                    std::shared_ptr<MetaDbCache> db_cache = GetDbNolock(db_cache_info->db_name_, db_cache_info->begin_ts_);
                    // The...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                    const std::vector<std::shared_ptr<CacheInfo>> &cache_infos,
                    TxnTimeStamp begin_ts) {
    std::unique_lock lock...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table`

```
        case MetaCacheType::kCreateTable: {
            return "table";
        }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_cache`

```
                case MetaCacheType::kCreateTable: {
                    std::shared_ptr<MetaTableCache> table_cache = std::static_pointer_cast<MetaTab...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_cache_column_info`

```
                            case TableCacheInfoType::kColumn: {
                                TableCacheColumnInfo *table_cache_column_info = static...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_cache_index_info`

```
                            case TableCacheInfoType::kIndex: {
                                TableCacheIndexInfo *table_cache_index_info = static_ca...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_cache_info`

```
                case CacheType::kTable: {
                    TableCacheInfo *table_cache_info = static_cast<TableCacheInfo *>(cache_info.get());
    ...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_cache_ptr`

```
            case EraseCacheType::kEraseTable: {
                const MetaEraseTableCache *table_cache_ptr = static_cast<MetaEraseTableCache *>(cache_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_cache_segment_info`

```
                            case TableCacheInfoType::kSegment: {
                                TableCacheSegmentInfo *table_cache_segment_info = sta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_cache_segment_tag_info`

```
                            case TableCacheInfoType::kSegmentTag: {
                                TableCacheSegmentTagInfo *table_cache_segment_tag_...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_hit_count_`

```
            if (begin_ts > commit_ts) {
                ++table_hit_count_;
                TouchNolock(r_cache_iter->second);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_id`

```
}
u64 MetaTableCache::table_id() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_id_`

```
    std::unique_lock lock(mtx_);
    return table_id_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_key`

```
}
const std::string &MetaTableCache::table_key() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_key_`

```
    std::unique_lock lock(mtx_);
    return table_key_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_map_ref`

```
        LOG_TRACE(fmt::format("Find table cache name: {}", name));
        std::map<u64, std::list<CacheItem>::iterator> &table_map_ref = iter->second...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_name`

```
    std::unique_lock lock(mtx_);
    return table_name_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_name_`

```
    std::unique_lock lock(mtx_);
    return table_name_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `table_request_count_`

```
    std::string name = KeyEncode::CatalogTablePrefix(std::to_string(db_id), table_name);
    ++table_request_count_;
    auto iter = tables_.find(name...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `tables_`

```

    auto iter = tables_.find(name);
    if (iter != tables_.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `tag`

```

void MetaTableCache::set_segment_tag(SegmentID segment_id, const std::string &tag, u64 value) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `tag_`

```
    }
    auto tag_iter = segment_iter->second.find(tag);
    if (tag_iter == segment_iter->second.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `tag_iter`

```
    }
    auto tag_iter = segment_iter->second.find(tag);
    if (tag_iter == segment_iter->second.end()) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `than`

```
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_era...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `to_string`

```
    u64 db_id = table_cache->db_id();
    std::string name = KeyEncode::CatalogTablePrefix(std::to_string(db_id), table_name);
    TxnTimeStamp commit...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `true`

```
    std::unique_lock lock(mtx_);
    get_comment_ = true;
    comment_ = comment;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> MetaTableCache::get_index_ids() const {
    std::uni...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `txn`

```
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_era...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `type`

```

std::string ToString(MetaCacheType type) {
    switch (type) {
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `type_`

```
    std::unique_lock lock(mtx_);
    return type_;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## U

### `Unexpected`

```
        default: {
            UnrecoverableError("Unexpected error");
        }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Invalid meta type");
        }
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `u64`

```
}
u64 MetaDbCache::db_id() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `unique_lock`

```
MetaCacheType MetaBaseCache::type() const {
    std::unique_lock lock(mtx_);
    return type_;
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `value`

```

void MetaTableCache::set_segment_tag(SegmentID segment_id, const std::string &tag, u64 value) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `value_`

```
    std::unique_lock lock(mtx_);
    segment2tag2value_[segment_id][tag] = value;
}
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `vector`

```

std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> MetaTableCache::get_columns() const {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `void`

```
}
void MetaDbCache::set_comment(const std::shared_ptr<std::string> &comment) {
    std::unique_lock lock(mtx_);
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `When`

```
    std::unique_lock lock(cache_mtx_);
    // When put txn's begin ts should be larger than the erased ts by erased txn.
    if (begin_ts > latest_era...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `while`

```
                    std::shared_ptr<MetaDbCache> db_cache = GetDbNolock(db_cache_info->db_name_, db_cache_info->begin_ts_);
                    // The...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
