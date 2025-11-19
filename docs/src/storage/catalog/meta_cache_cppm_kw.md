# Keywords Index: meta_cache.cppm

**Source:** `src/storage/catalog/meta_cache.cppm`
**Total Keywords:** 256

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `begin_ts`

```
export struct DBCacheInfo : public CacheInfo {
    explicit DBCacheInfo(DBCacheInfoType type, const std::string &db_name, TxnTimeStamp begin_ts)
     ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `begin_ts_`

```
    explicit DBCacheInfo(DBCacheInfoType type, const std::string &db_name, TxnTimeStamp begin_ts)
        : CacheInfo(CacheType::kDb), info_type_(type...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `bool`

```
public:
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
        : type_(type), is_dropped_(is_dropped), r...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `CacheInfo`

```

export struct CacheInfo {
    explicit CacheInfo(CacheType type) : cache_type_(type) {}
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `CacheItem`

```

struct CacheItem {
    std::string name_;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `CacheStatus`

```

export struct CacheStatus {
    u64 item_count_;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `CacheType`

```

export enum class MetaCacheType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `ColumnDef`

```

    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> get_columns() const;
    void set_columns(const std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `cache_infos`

```
    void Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
             const std::vector<std::shared_ptr<CacheInfo>> &cache_infos,
...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `cache_items`

```

    void Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
             const std::vector<std::shared_ptr<CacheInfo>> &cache_infos,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `cache_mtx_`

```
private:
    mutable std::mutex cache_mtx_{};
    std::unordered_map<std::string, std::map<u64, std::list<CacheItem>::iterator>> dbs_;     // db_name ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `cache_type_`

```
export struct CacheInfo {
    explicit CacheInfo(CacheType type) : cache_type_(type) {}
    virtual ~CacheInfo() = default;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `capacity`

```

    size_t capacity_{0};
    std::list<CacheItem> lru_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `capacity_`

```

    size_t capacity_{0};
    std::list<CacheItem> lru_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `class`

```

class KVInstance;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `column_def`

```
import :index_base;
import column_def;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `columns`

```

    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> get_columns() const;
    void set_columns(const std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `columns_`

```
    std::string table_key_{};
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> columns_{};
    std::shared_ptr<std::vector<SegmentID>> seg...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `columns_ptr`

```
                                  TxnTimeStamp begin_ts,
                                  std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> co...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `columns_ptr_`

```
                                  std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> columns_ptr)
        : TableCacheInfo(TableCacheInfoType::k...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `comment`

```

    void set_comment(const std::shared_ptr<std::string> &comment);
    bool get_comment() const;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `comment_`

```

    bool get_comment_{false};
    std::shared_ptr<std::string> comment_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `commit_ts`

```
    virtual std::string name() const = 0;
    virtual u64 commit_ts() const = 0;
    virtual std::string detail() const = 0;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `commit_ts_`

```
    MetaDbCache(const std::string &db_name, u64 db_id, u64 commit_ts, const std::string &db_key, bool is_dropped, TransactionID reader_txn_id)
       ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `const`

```

    MetaCacheType type() const;
    virtual std::string name() const = 0;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## D

### `DBCacheCommentInfo`

```

export struct DBCacheCommentInfo : public DBCacheInfo {
    explicit DBCacheCommentInfo(const std::string &db_name, TxnTimeStamp begin_ts, std::share...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `DBCacheInfo`

```

export enum class DBCacheInfoType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `DBCacheInfoType`

```

export enum class DBCacheInfoType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_cache`

```
    void PutOrEraseNolock(const std::shared_ptr<MetaBaseCache> &meta_base_cache);
    void PutDbNolock(const std::shared_ptr<MetaDbCache> &db_cache);
...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_hit_count_`

```

    u64 db_hit_count_{};
    u64 table_hit_count_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_id`

```
public:
    MetaDbCache(const std::string &db_name, u64 db_id, u64 commit_ts, const std::string &db_key, bool is_dropped, TransactionID reader_txn_id)...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_id_`

```
    MetaDbCache(const std::string &db_name, u64 db_id, u64 commit_ts, const std::string &db_key, bool is_dropped, TransactionID reader_txn_id)
       ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_key`

```
public:
    MetaDbCache(const std::string &db_name, u64 db_id, u64 commit_ts, const std::string &db_key, bool is_dropped, TransactionID reader_txn_id)...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_key_`

```
        : MetaBaseCache(MetaCacheType::kCreateDB, is_dropped, reader_txn_id), db_name_(db_name), db_id_(db_id), commit_ts_(commit_ts),
          db_ke...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_name`

```
public:
    MetaDbCache(const std::string &db_name, u64 db_id, u64 commit_ts, const std::string &db_key, bool is_dropped, TransactionID reader_txn_id)...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_name_`

```
    MetaDbCache(const std::string &db_name, u64 db_id, u64 commit_ts, const std::string &db_key, bool is_dropped, TransactionID reader_txn_id)
       ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `db_request_count_`

```

    u64 db_request_count_{};
    u64 table_request_count_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `dbs_`

```
    mutable std::mutex cache_mtx_{};
    std::unordered_map<std::string, std::map<u64, std::list<CacheItem>::iterator>> dbs_;     // db_name -> (commi...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `default`

```
import std;
import :default_values;
import internal_types;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `default_values`

```
import std;
import :default_values;
import internal_types;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `detail`

```
    virtual u64 commit_ts() const = 0;
    virtual std::string detail() const = 0;
    virtual bool is_dropped() const = 0;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## E

### `EraseAndCommitKV`

```

    Status EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts);

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `EraseBaseCache`

```

export struct EraseBaseCache {
    explicit EraseBaseCache(EraseCacheType type) : type_(type) {}
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `EraseCacheType`

```

export enum class EraseCacheType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `EraseDbNolock`

```
    void PutDbNolock(const std::shared_ptr<MetaDbCache> &db_cache);
    void EraseDbNolock(const std::string &db_name);
    void PutTableNolock(const ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `EraseIndexNolock`

```
    void PutIndexNolock(const std::shared_ptr<MetaIndexCache> &index_cache);
    void EraseIndexNolock(u64 db_id, u64 table_id, const std::string &ind...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `EraseTableNolock`

```
    void PutTableNolock(const std::shared_ptr<MetaTableCache> &table_cache);
    void EraseTableNolock(u64 db_id, const std::string &table_name);
    ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `enum`

```

export enum class MetaCacheType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `explicit`

```
public:
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
        : type_(type), is_dropped_(is_dropped), r...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `export`

```

export module infinity_core:meta_cache;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## F

### `false`

```
    MetaCacheType type_{MetaCacheType::kInvalid};
    bool is_dropped_{false};
    TransactionID reader_txn_id_{MAX_TXN_ID};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `final`

```

export class MetaDbCache final : public MetaBaseCache {
public:
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## G

### `GetAllCacheItems`

```

    std::vector<std::shared_ptr<MetaBaseCache>> GetAllCacheItems() const;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `GetCacheStatus`

```

    CacheStatus GetCacheStatus(MetaCacheType type) const;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `GetDb`

```

    std::shared_ptr<MetaDbCache> GetDbNolock(const std::string &db_name, TxnTimeStamp begin_ts);
    std::shared_ptr<MetaTableCache> GetTableNolock(u...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `GetDbNolock`

```

    std::shared_ptr<MetaDbCache> GetDbNolock(const std::string &db_name, TxnTimeStamp begin_ts);
    std::shared_ptr<MetaTableCache> GetTableNolock(u...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `GetIndex`

```
    std::shared_ptr<MetaTableCache> GetTableNolock(u64 db_id, const std::string &table_name, TxnTimeStamp begin_ts);
    std::shared_ptr<MetaIndexCach...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `GetIndexNolock`

```
    std::shared_ptr<MetaTableCache> GetTableNolock(u64 db_id, const std::string &table_name, TxnTimeStamp begin_ts);
    std::shared_ptr<MetaIndexCach...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `GetTable`

```
    std::shared_ptr<MetaDbCache> GetDbNolock(const std::string &db_name, TxnTimeStamp begin_ts);
    std::shared_ptr<MetaTableCache> GetTableNolock(u6...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `GetTableNolock`

```
    std::shared_ptr<MetaDbCache> GetDbNolock(const std::string &db_name, TxnTimeStamp begin_ts);
    std::shared_ptr<MetaTableCache> GetTableNolock(u6...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `get_columns`

```

    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> get_columns() const;
    void set_columns(const std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `get_comment`

```
    void set_comment(const std::shared_ptr<std::string> &comment);
    bool get_comment() const;
    std::shared_ptr<std::string> comment() const;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `get_comment_`

```

    bool get_comment_{false};
    std::shared_ptr<std::string> comment_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `get_index_def`

```

    std::shared_ptr<IndexBase> get_index_def() const;
    void set_index_def(const std::shared_ptr<IndexBase> &index_def_ptr);
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `get_index_ids`

```

    std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> get_index_ids() const;
    void set_index_ids(co...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `get_segment_tag`

```
    void set_segment_tag(SegmentID segment_id, const std::string &tag, u64 value);
    std::optional<u64> get_segment_tag(SegmentID segment_id, const ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `get_segments`

```

    std::shared_ptr<std::vector<SegmentID>> get_segments() const;
    void set_segments(const std::shared_ptr<std::vector<SegmentID>> &segments);
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `get_tables_`

```

    bool get_tables_{false};
    std::vector<std::string> table_ids_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## H

### `hit_count_`

```
    u64 request_count_;
    u64 hit_count_;
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `IndexBase`

```

    std::shared_ptr<IndexBase> get_index_def() const;
    void set_index_def(const std::shared_ptr<IndexBase> &index_def_ptr);
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `IndexCacheIndexDefInfo`

```

export struct IndexCacheIndexDefInfo : public IndexCacheInfo {
    explicit IndexCacheIndexDefInfo(const u64 db_id,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `IndexCacheInfo`

```

export enum class IndexCacheInfoType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `IndexCacheInfoType`

```

export enum class IndexCacheInfoType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `import`

```

import std;
import :default_values;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_base`

```
import :status;
import :index_base;
import column_def;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_cache`

```
    void EraseTableNolock(u64 db_id, const std::string &table_name);
    void PutIndexNolock(const std::shared_ptr<MetaIndexCache> &index_cache);
    ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_def`

```

    std::shared_ptr<IndexBase> get_index_def() const;
    void set_index_def(const std::shared_ptr<IndexBase> &index_def_ptr);
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_def_`

```
    std::shared_ptr<IndexBase> get_index_def() const;
    void set_index_def(const std::shared_ptr<IndexBase> &index_def_ptr);

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_def_ptr`

```
    std::shared_ptr<IndexBase> get_index_def() const;
    void set_index_def(const std::shared_ptr<IndexBase> &index_def_ptr);

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_hit_count_`

```
    u64 table_hit_count_{};
    u64 index_hit_count_{};

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_id`

```

    std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> get_index_ids() const;
    void set_index_ids(co...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_id_`

```
        : MetaBaseCache(MetaCacheType::kCreateIndex, is_dropped, reader_txn_id), db_id_(db_id), table_id_(table_id), index_name_(index_name),
        ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_ids_ptr`

```
    void set_index_ids(const std::shared_ptr<std::vector<std::string>> &index_names_ptr,
                       const std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_ids_ptr_`

```
    std::shared_ptr<std::vector<std::string>> index_names_ptr_{};
    std::shared_ptr<std::vector<std::string>> index_ids_ptr_{};

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_key`

```
                   u64 commit_ts,
                   const std::string &index_key,
                   bool is_dropped,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_key_`

```
        : MetaBaseCache(MetaCacheType::kCreateIndex, is_dropped, reader_txn_id), db_id_(db_id), table_id_(table_id), index_name_(index_name),
        ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_name`

```
    std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> get_index_ids() const;
    void set_index_ids(con...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_name_`

```
                   TransactionID reader_txn_id)
        : MetaBaseCache(MetaCacheType::kCreateIndex, is_dropped, reader_txn_id), db_id_(db_id), table_...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_names_ptr`

```
    std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> get_index_ids() const;
    void set_index_ids(con...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_names_ptr_`

```
    std::shared_ptr<std::vector<SegmentID>> segment_ids_{};
    std::shared_ptr<std::vector<std::string>> index_names_ptr_{};
    std::shared_ptr<std:...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `index_request_count_`

```
    u64 table_request_count_{};
    u64 index_request_count_{};

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `indexes_`

```
    std::unordered_map<std::string, std::map<u64, std::list<CacheItem>::iterator>> tables_;  // table_name -> (commit_ts -> MetaTableCache)
    std::u...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `infinity`

```

export module infinity_core:meta_cache;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:meta_cache;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `info_type_`

```
    explicit DBCacheInfo(DBCacheInfoType type, const std::string &db_name, TxnTimeStamp begin_ts)
        : CacheInfo(CacheType::kDb), info_type_(type...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `internal_types`

```
import :default_values;
import internal_types;
import third_party;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `is_dropped`

```
public:
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
        : type_(type), is_dropped_(is_dropped), r...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `is_dropped_`

```
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
        : type_(type), is_dropped_(is_dropped), reader_tx...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `item_count_`

```
export struct CacheStatus {
    u64 item_count_;
    u64 request_count_;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `iter`

```
    mutable std::mutex cache_mtx_{};
    std::unordered_map<std::string, std::map<u64, std::list<CacheItem>::iterator>> dbs_;     // db_name -> (commi...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `iterator`

```
    mutable std::mutex cache_mtx_{};
    std::unordered_map<std::string, std::map<u64, std::list<CacheItem>::iterator>> dbs_;     // db_name -> (commi...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `KVInstance`

```

class KVInstance;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `kv_instance`

```

    Status EraseAndCommitKV(const std::vector<std::shared_ptr<EraseBaseCache>> &cache_items, KVInstance *kv_instance, TxnTimeStamp commit_ts);

```

[↑ Back to docs](meta_cache_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `latest_erased_ts_`

```
    std::list<CacheItem> lru_{};
    TxnTimeStamp latest_erased_ts_{};

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `list`

```
    mutable std::mutex cache_mtx_{};
    std::unordered_map<std::string, std::map<u64, std::list<CacheItem>::iterator>> dbs_;     // db_name -> (commi...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `lru_`

```
    size_t capacity_{0};
    std::list<CacheItem> lru_{};
    TxnTimeStamp latest_erased_ts_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## M

### `MAX_TXN_ID`

```
    bool is_dropped_{false};
    TransactionID reader_txn_id_{MAX_TXN_ID};
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaBaseCache`

```

class MetaBaseCache {
public:
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaCache`

```

export enum class MetaCacheType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaCacheType`

```

export enum class MetaCacheType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaDbCache`

```

export class MetaDbCache final : public MetaBaseCache {
public:
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaEraseDbCache`

```

export struct MetaEraseDbCache : public EraseBaseCache {
    explicit MetaEraseDbCache(const std::string &db_name) : EraseBaseCache(EraseCacheType::k...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaEraseIndexCache`

```

export struct MetaEraseIndexCache : public EraseBaseCache {
    explicit MetaEraseIndexCache(u64 db_id, u64 table_id, const std::string &index_name)
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaEraseTableCache`

```

export struct MetaEraseTableCache : public EraseBaseCache {
    explicit MetaEraseTableCache(u64 db_id, const std::string &table_name)
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaIndexCache`

```

export class MetaIndexCache final : public MetaBaseCache {
public:
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `MetaTableCache`

```

export class MetaTableCache final : public MetaBaseCache {
public:
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `map`

```

    std::map<u64, std::map<std::string, u64>> segment2tag2value_{};
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `meta_base_cache`

```
private:
    void PutOrEraseNolock(const std::shared_ptr<MetaBaseCache> &meta_base_cache);
    void PutDbNolock(const std::shared_ptr<MetaDbCache> &db...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `meta_cache`

```

export module infinity_core:meta_cache;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `meta_cache_`

```
    std::string name_;
    std::shared_ptr<MetaBaseCache> meta_cache_;
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `meta_type_`

```
    TxnTimeStamp commit_ts_{};
    MetaCacheType meta_type_{MetaCacheType::kInvalid};
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `mtx_`

```
protected:
    mutable std::mutex mtx_{};
    MetaCacheType type_{MetaCacheType::kInvalid};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `mutable`

```
protected:
    mutable std::mutex mtx_{};
    MetaCacheType type_{MetaCacheType::kInvalid};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `mutex`

```
protected:
    mutable std::mutex mtx_{};
    MetaCacheType type_{MetaCacheType::kInvalid};
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `name_`

```
    MetaDbCache(const std::string &db_name, u64 db_id, u64 commit_ts, const std::string &db_key, bool is_dropped, TransactionID reader_txn_id)
       ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `optional`

```
    void set_segment_tag(SegmentID segment_id, const std::string &tag, u64 value);
    std::optional<u64> get_segment_tag(SegmentID segment_id, const ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `override`

```
          commit_ts_(commit_ts), table_key_(table_key) {}
    ~MetaTableCache() override = default;

```

[↑ Back to docs](meta_cache_cppm_docs.md)


## P

### `PrintLRU`

```

    void PrintLRU() const;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `Put`

```

    void Put(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items,
             const std::vector<std::shared_ptr<CacheInfo>> &cache_infos,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `PutDbNolock`

```
    void PutOrEraseNolock(const std::shared_ptr<MetaBaseCache> &meta_base_cache);
    void PutDbNolock(const std::shared_ptr<MetaDbCache> &db_cache);
...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `PutIndexNolock`

```
    void EraseTableNolock(u64 db_id, const std::string &table_name);
    void PutIndexNolock(const std::shared_ptr<MetaIndexCache> &index_cache);
    ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `PutOrErase`

```

    Status PutOrErase(const std::vector<std::shared_ptr<MetaBaseCache>> &cache_items, KVInstance *kv_instance);

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `PutOrEraseNolock`

```
private:
    void PutOrEraseNolock(const std::shared_ptr<MetaBaseCache> &meta_base_cache);
    void PutDbNolock(const std::shared_ptr<MetaDbCache> &db...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `PutTableNolock`

```
    void EraseDbNolock(const std::string &db_name);
    void PutTableNolock(const std::shared_ptr<MetaTableCache> &table_cache);
    void EraseTableNo...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `private`

```

private:
    std::string db_name_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `protected`

```

protected:
    mutable std::mutex mtx_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `public`

```
class MetaBaseCache {
public:
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## R

### `reader_txn_id`

```
public:
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
        : type_(type), is_dropped_(is_dropped), r...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `reader_txn_id_`

```
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
        : type_(type), is_dropped_(is_dropped), reader_tx...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `request_count_`

```
    u64 item_count_;
    u64 request_count_;
    u64 hit_count_;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `SegmentID`

```

    std::shared_ptr<std::vector<SegmentID>> get_segments() const;
    void set_segments(const std::shared_ptr<std::vector<SegmentID>> &segments);
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `Size`

```

    size_t Size() const;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `Status`

```

export struct CacheStatus {
    u64 item_count_;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `segment2tag2value_`

```

    std::map<u64, std::map<std::string, u64>> segment2tag2value_{};
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `segment_id`

```

    void set_segment_tag(SegmentID segment_id, const std::string &tag, u64 value);
    std::optional<u64> get_segment_tag(SegmentID segment_id, const...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `segment_id_`

```
                                      u64 value)
        : TableCacheInfo(TableCacheInfoType::kSegmentTag, db_id, table_name, begin_ts), segment_id_(s...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `segment_ids_`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> columns_{};
    std::shared_ptr<std::vector<SegmentID>> segment_ids_{};
    std::shared_p...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `segments`

```

    std::shared_ptr<std::vector<SegmentID>> get_segments() const;
    void set_segments(const std::shared_ptr<std::vector<SegmentID>> &segments);
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `segments_`

```
    explicit TableCacheSegmentInfo(u64 db_id, const std::string &table_name, TxnTimeStamp begin_ts, std::shared_ptr<std::vector<SegmentID>> segments)
...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `set_columns`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> get_columns() const;
    void set_columns(const std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `set_comment`

```

    void set_comment(const std::shared_ptr<std::string> &comment);
    bool get_comment() const;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `set_index_def`

```
    std::shared_ptr<IndexBase> get_index_def() const;
    void set_index_def(const std::shared_ptr<IndexBase> &index_def_ptr);

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `set_index_ids`

```
    std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> get_index_ids() const;
    void set_index_ids(con...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `set_segment_tag`

```

    void set_segment_tag(SegmentID segment_id, const std::string &tag, u64 value);
    std::optional<u64> get_segment_tag(SegmentID segment_id, const...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `set_segments`

```
    std::shared_ptr<std::vector<SegmentID>> get_segments() const;
    void set_segments(const std::shared_ptr<std::vector<SegmentID>> &segments);

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `shared_ptr`

```

    void set_comment(const std::shared_ptr<std::string> &comment);
    bool get_comment() const;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `size_t`

```

    size_t capacity_{0};
    std::list<CacheItem> lru_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `status`

```
import third_party;
import :status;
import :index_base;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `std`

```

import std;
import :default_values;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `string`

```

export std::string ToString(MetaCacheType type);

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `struct`

```

export struct EraseBaseCache {
    explicit EraseBaseCache(EraseCacheType type) : type_(type) {}
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## T

### `TableCacheColumnInfo`

```

export struct TableCacheColumnInfo : public TableCacheInfo {
    explicit TableCacheColumnInfo(u64 db_id,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TableCacheIndexInfo`

```

export struct TableCacheIndexInfo : public TableCacheInfo {
    explicit TableCacheIndexInfo(u64 db_id,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TableCacheInfo`

```

export enum class TableCacheInfoType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TableCacheInfoType`

```

export enum class TableCacheInfoType {
    kInvalid,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TableCacheSegmentInfo`

```

export struct TableCacheSegmentInfo : public TableCacheInfo {
    explicit TableCacheSegmentInfo(u64 db_id, const std::string &table_name, TxnTimeSta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TableCacheSegmentTagInfo`

```

export struct TableCacheSegmentTagInfo : public TableCacheInfo {
    explicit TableCacheSegmentTagInfo(u64 db_id,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TableNameID`

```

struct TableNameID {
    std::string name_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `ToString`

```

export std::string ToString(MetaCacheType type);

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TouchNolock`

```
    void TrimCacheNolock();
    void TouchNolock(std::list<CacheItem>::iterator iter);
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TransactionID`

```
public:
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
        : type_(type), is_dropped_(is_dropped), r...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TrimCacheNolock`

```
    void EraseIndexNolock(u64 db_id, u64 table_id, const std::string &index_name);
    void TrimCacheNolock();
    void TouchNolock(std::list<CacheIte...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `TxnTimeStamp`

```
export struct DBCacheInfo : public CacheInfo {
    explicit DBCacheInfo(DBCacheInfoType type, const std::string &db_name, TxnTimeStamp begin_ts)
     ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_cache`

```
    void EraseDbNolock(const std::string &db_name);
    void PutTableNolock(const std::shared_ptr<MetaTableCache> &table_cache);
    void EraseTableNo...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_hit_count_`

```
    u64 db_hit_count_{};
    u64 table_hit_count_{};
    u64 index_hit_count_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_id`

```
    bool get_tables_{false};
    std::vector<std::string> table_ids_{};
    std::vector<std::string> table_names_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_id_`

```
                   TransactionID reader_txn_id)
        : MetaBaseCache(MetaCacheType::kCreateTable, is_dropped, reader_txn_id), db_id_(db_id), table_...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_ids_`

```
    bool get_tables_{false};
    std::vector<std::string> table_ids_{};
    std::vector<std::string> table_names_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_key`

```
                   u64 commit_ts,
                   const std::string &table_key,
                   bool is_dropped,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_key_`

```
        : MetaBaseCache(MetaCacheType::kCreateTable, is_dropped, reader_txn_id), db_id_(db_id), table_name_(table_name), table_id_(table_id),
        ...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_name`

```
    std::vector<std::string> table_ids_{};
    std::vector<std::string> table_names_{};
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_name_`

```
                   TransactionID reader_txn_id)
        : MetaBaseCache(MetaCacheType::kCreateTable, is_dropped, reader_txn_id), db_id_(db_id), table_...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_names_`

```
    std::vector<std::string> table_ids_{};
    std::vector<std::string> table_names_{};
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `table_request_count_`

```
    u64 db_request_count_{};
    u64 table_request_count_{};
    u64 index_request_count_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `tables_`

```

    bool get_tables_{false};
    std::vector<std::string> table_ids_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `tag`

```

    void set_segment_tag(SegmentID segment_id, const std::string &tag, u64 value);
    std::optional<u64> get_segment_tag(SegmentID segment_id, const...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `tag_`

```
                                      u64 value)
        : TableCacheInfo(TableCacheInfoType::kSegmentTag, db_id, table_name, begin_ts), segment_id_(s...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `third_party`

```
import internal_types;
import third_party;
import :status;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `tuple`

```

    std::tuple<std::shared_ptr<std::vector<std::string>>, std::shared_ptr<std::vector<std::string>>> get_index_ids() const;
    void set_index_ids(co...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `type`

```
import :default_values;
import internal_types;
import third_party;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `type_`

```
    explicit MetaBaseCache(MetaCacheType type, bool is_dropped, TransactionID reader_txn_id)
        : type_(type), is_dropped_(is_dropped), reader_tx...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `u64`

```
    virtual std::string name() const = 0;
    virtual u64 commit_ts() const = 0;
    virtual std::string detail() const = 0;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `unordered_map`

```
    mutable std::mutex cache_mtx_{};
    std::unordered_map<std::string, std::map<u64, std::list<CacheItem>::iterator>> dbs_;     // db_name -> (commi...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `value`

```
import std;
import :default_values;
import internal_types;
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `value_`

```

    std::map<u64, std::map<std::string, u64>> segment2tag2value_{};
};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `vector`

```
    bool get_tables_{false};
    std::vector<std::string> table_ids_{};
    std::vector<std::string> table_names_{};
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `virtual`

```
        : type_(type), is_dropped_(is_dropped), reader_txn_id_(reader_txn_id) {}
    virtual ~MetaBaseCache() = default;

```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `void`

```

    void set_comment(const std::shared_ptr<std::string> &comment);
    bool get_comment() const;
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
