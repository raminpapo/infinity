# Keywords Index: catalog_cache.cppm

**Source:** `src/storage/catalog/catalog_cache.cppm`
**Total Keywords:** 206

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `AddDbCacheNolock`

```
    // Used by restore
    Status AddDbCacheNolock(const std::shared_ptr<DbCache> &db_cache);
    std::shared_ptr<DbCache> GetDbCache(u64 db_id) const...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `AddNewDbCache`

```
    // Create db
    void AddNewDbCache(const std::string &db_name, u64 db_id);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `AddNewIndexCache`

```
    // Create index to cache
    void AddNewIndexCache(u64 db_id, u64 table_id, const std::string &index_name);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `AddNewTableCache`

```
    void AddTableCacheNolock(const std::shared_ptr<TableCache> &table_cache);
    void AddNewTableCacheNolock(u64 table_id, const std::string &table_n...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `AddNewTableCacheNolock`

```
    void AddTableCacheNolock(const std::shared_ptr<TableCache> &table_cache);
    void AddNewTableCacheNolock(u64 table_id, const std::string &table_n...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `AddTableCacheNolock`

```

    void AddTableCacheNolock(const std::shared_ptr<TableCache> &table_cache);
    void AddNewTableCacheNolock(u64 table_id, const std::string &table_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `AddTableIndexCacheNolock`

```

    void AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache);
    void DropTableIndexCacheNolock(u64 index_id);
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Append`

```

export struct AppendPrepareInfo {
    TransactionID transaction_id_;
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `AppendPrepareInfo`

```

export struct AppendPrepareInfo {
    TransactionID transaction_id_;
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `ApplySegmentIDs`

```

    std::vector<SegmentID> ApplySegmentIDsNolock(u64 segment_count);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `ApplySegmentIDsNolock`

```

    std::vector<SegmentID> ApplySegmentIDsNolock(u64 segment_count);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `append`

```
    std::shared_ptr<AppendPrepareInfo> PrepareAppendNolock(size_t row_count, TransactionID txn_id);
    void CommitAppendNolock(const std::shared_ptr<...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `append_info`

```
    std::shared_ptr<AppendPrepareInfo> PrepareAppendNolock(size_t row_count, TransactionID txn_id);
    void CommitAppendNolock(const std::shared_ptr<...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `bool`

```
    u64 row_count_{};
    bool sealed_{false}; // true if the segment is sealed
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `ChunkID`

```
    [[nodiscard]] SegmentID segment_id() const { return segment_id_; }
    [[nodiscard]] ChunkID next_chunk_id() const { return next_chunk_id_; }

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `CommitAppendNolock`

```
    std::shared_ptr<AppendPrepareInfo> PrepareAppendNolock(size_t row_count, TransactionID txn_id);
    void CommitAppendNolock(const std::shared_ptr<...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Create`

```
    explicit SystemCache(u64 next_db_id) : next_db_id_(next_db_id) {}
    // Create db
    void AddNewDbCache(const std::string &db_name, u64 db_id);
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `cache`

```

export module infinity_core:catalog_cache;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `cache_mtx_`

```

    mutable std::mutex cache_mtx_{};
    u64 next_db_id_{};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `catalog_cache`

```

export module infinity_core:catalog_cache;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `chunk_row_ranges_`

```
    ChunkID next_chunk_id_{};
    //    std::map<ChunkID, std::pair<RowID, u64>> chunk_row_ranges_{}; // For current segment
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `class`

```

class IndexBase;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `commit_segment_id`

```
    SegmentOffset prepare_segment_offset() const { return prepare_segment_offset_; }
    SegmentID commit_segment_id() const { return commit_segment_i...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `commit_segment_id_`

```
    SegmentOffset prepare_segment_offset() const { return prepare_segment_offset_; }
    SegmentID commit_segment_id() const { return commit_segment_i...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `commit_segment_offset`

```
    SegmentID commit_segment_id() const { return commit_segment_id_; }
    SegmentOffset commit_segment_offset() const { return commit_segment_offset_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `commit_segment_offset_`

```
    SegmentID commit_segment_id() const { return commit_segment_id_; }
    SegmentOffset commit_segment_offset() const { return commit_segment_offset_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `const`

```

    [[nodiscard]] SegmentID segment_id() const { return segment_id_; }
    [[nodiscard]] ChunkID next_chunk_id() const { return next_chunk_id_; }
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `create`

```
public:
    // Used when the table is created
    explicit TableCache(u64 table_id, const std::string &table_name_) : table_id_(table_id), table_name_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `created`

```
public:
    // Used when the table is created
    explicit TableCache(u64 table_id, const std::string &table_name_) : table_id_(table_id), table_name_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `current`

```
    ChunkID next_chunk_id_{};
    //    std::map<ChunkID, std::pair<RowID, u64>> chunk_row_ranges_{}; // For current segment
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## D

### `DbCache`

```

export struct DbCache {
public:
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Drop`

```
    void AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache);
    void DropTableIndexCacheNolock(u64 index_id);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `DropDbCache`

```
    // Drop db
    void DropDbCache(u64 db_id);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `DropIndexCache`

```
    // Drop index
    void DropIndexCache(u64 db_id, u64 table_id, u64 index_id);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `DropTableCache`

```
    void AddNewTableCacheNolock(u64 table_id, const std::string &table_name);
    void DropTableCacheNolock(u64 table_id);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `DropTableCacheNolock`

```
    void AddNewTableCacheNolock(u64 table_id, const std::string &table_name);
    void DropTableCacheNolock(u64 table_id);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `DropTableIndexCacheNolock`

```
    void AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache);
    void DropTableIndexCacheNolock(u64 index_id);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `db_cache`

```
    // Used by restore
    Status AddDbCacheNolock(const std::shared_ptr<DbCache> &db_cache);
    std::shared_ptr<DbCache> GetDbCache(u64 db_id) const...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `db_cache_map_`

```
    u64 next_db_id_{};
    std::map<u64, std::shared_ptr<DbCache>> db_cache_map_{}; // db_id -> db_cache
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `db_id`

```
public:
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `db_id_`

```
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id), index...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `db_name`

```
public:
    explicit DbCache(u64 db_id, const std::string &db_name, u64 next_table_id_) : db_id_(db_id), db_name_(db_name), next_table_id_(next_table_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `db_name_`

```
public:
    explicit DbCache(u64 db_id, const std::string &db_name, u64 next_table_id_) : db_id_(db_id), db_name_(db_name), next_table_id_(next_table_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `default_values`

```

import :default_values;
import :status;
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `deque`

```
    // Used by append
    std::deque<std::tuple<RowID, u64, TransactionID>> prepared_append_ranges_{};

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `dump`

```

    // Used by dump index / create index, index_id -> table_index_cache
    std::map<u64, std::shared_ptr<TableIndexCache>> index_cache_map_{}; // in...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `explicit`

```
public:
    explicit SegmentIndexCache(SegmentID segment_id) : segment_id_(segment_id) {}

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `export`

```

export module infinity_core:catalog_cache;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## F

### `For`

```
    ChunkID next_chunk_id_{};
    //    std::map<ChunkID, std::pair<RowID, u64>> chunk_row_ranges_{}; // For current segment
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `false`

```
    u64 row_count_{};
    bool sealed_{false}; // true if the segment is sealed
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## G

### `GetDbCache`

```
    Status AddDbCacheNolock(const std::shared_ptr<DbCache> &db_cache);
    std::shared_ptr<DbCache> GetDbCache(u64 db_id) const;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `GetDbCacheNolock`

```
private:
    DbCache *GetDbCacheNolock(u64 db_id);
    TableCache *GetTableCacheNolock(u64 db_id, u64 table_id);
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `GetTableCacheNolock`

```
    DbCache *GetDbCacheNolock(u64 db_id);
    TableCache *GetTableCacheNolock(u64 db_id, u64 table_id);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Getter`

```

    // Getter
    u64 table_id() const { return table_id_; };
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `IndexBase`

```

class IndexBase;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `import`

```

import :default_values;
import :status;
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `index`

```
public:
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `index_cache_map_`

```
    std::string index_name_{};
    std::map<SegmentID, std::shared_ptr<SegmentIndexCache>> segment_index_cache_map_{}; // segment_id -> segment_index_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `index_id`

```
public:
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `index_id_`

```
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id), index...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `index_name`

```
public:
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `index_name_`

```
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id), index...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `index_name_map_`

```
    std::map<u64, std::shared_ptr<TableIndexCache>> index_cache_map_{}; // index_id -> table_index_cache
    std::map<std::string, u64> index_name_map...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `infinity`

```

export module infinity_core:catalog_cache;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:catalog_cache;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## J

### `json`

```

    nlohmann::json ToJson() const;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## M

### `map`

```
    ChunkID next_chunk_id_{};
    //    std::map<ChunkID, std::pair<RowID, u64>> chunk_row_ranges_{}; // For current segment
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `module`

```

export module infinity_core:catalog_cache;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `mutable`

```

    mutable std::mutex cache_mtx_{};
    u64 next_db_id_{};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `mutex`

```

    mutable std::mutex cache_mtx_{};
    u64 next_db_id_{};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_chunk_id`

```
    [[nodiscard]] SegmentID segment_id() const { return segment_id_; }
    [[nodiscard]] ChunkID next_chunk_id() const { return next_chunk_id_; }

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_chunk_id_`

```
    [[nodiscard]] SegmentID segment_id() const { return segment_id_; }
    [[nodiscard]] ChunkID next_chunk_id() const { return next_chunk_id_; }

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_db_id`

```
public:
    explicit SystemCache(u64 next_db_id) : next_db_id_(next_db_id) {}
    // Create db
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_db_id_`

```
public:
    explicit SystemCache(u64 next_db_id) : next_db_id_(next_db_id) {}
    // Create db
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_index_id`

```
    SegmentID next_segment_id() const { return next_segment_id_; }
    u64 next_index_id() const { return next_index_id_; }

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_index_id_`

```
    SegmentID next_segment_id() const { return next_segment_id_; }
    u64 next_index_id() const { return next_index_id_; }

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_segment_id`

```
    // Used when system is restarted.
    TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID nex...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_segment_id_`

```

    SegmentID next_segment_id() const { return next_segment_id_; }
    u64 next_index_id() const { return next_index_id_; }
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `next_table_id_`

```
public:
    explicit DbCache(u64 db_id, const std::string &db_name, u64 next_table_id_) : db_id_(db_id), db_name_(db_name), next_table_id_(next_table_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `nlohmann`

```

    nlohmann::json ToJson() const;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] SegmentID segment_id() const { return segment_id_; }
    [[nodiscard]] ChunkID next_chunk_id() const { return next_chunk_id_; }
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## P

### `PrepareAppend`

```

    std::shared_ptr<AppendPrepareInfo> PrepareAppendNolock(size_t row_count, TransactionID txn_id);
    void CommitAppendNolock(const std::shared_ptr...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `PrepareAppendNolock`

```

    std::shared_ptr<AppendPrepareInfo> PrepareAppendNolock(size_t row_count, TransactionID txn_id);
    void CommitAppendNolock(const std::shared_ptr...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `pair`

```
    TransactionID transaction_id_;
    std::vector<std::pair<RowID, u64>> ranges_;
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `prepare_segment_id`

```

    SegmentID prepare_segment_id() const { return prepare_segment_id_; }
    SegmentOffset prepare_segment_offset() const { return prepare_segment_of...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `prepare_segment_id_`

```

    SegmentID prepare_segment_id() const { return prepare_segment_id_; }
    SegmentOffset prepare_segment_offset() const { return prepare_segment_of...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `prepare_segment_offset`

```
    SegmentID prepare_segment_id() const { return prepare_segment_id_; }
    SegmentOffset prepare_segment_offset() const { return prepare_segment_off...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `prepare_segment_offset_`

```
    SegmentID prepare_segment_id() const { return prepare_segment_id_; }
    SegmentOffset prepare_segment_offset() const { return prepare_segment_off...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `prepared_append_ranges_`

```
    // Used by append
    std::deque<std::tuple<RowID, u64, TransactionID>> prepared_append_ranges_{};

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `private`

```

private:
    DbCache *GetDbCacheNolock(u64 db_id);
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `public`

```
export struct SegmentIndexCache {
public:
    explicit SegmentIndexCache(SegmentID segment_id) : segment_id_(segment_id) {}
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## R

### `RowID`

```
    TransactionID transaction_id_;
    std::vector<std::pair<RowID, u64>> ranges_;
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `ranges_`

```
    TransactionID transaction_id_;
    std::vector<std::pair<RowID, u64>> ranges_;
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `restarted`

```

    // Used when system is restarted.
    TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID ne...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `restore`

```

    // Used by restore
    Status AddDbCacheNolock(const std::shared_ptr<DbCache> &db_cache);
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `return`

```

    [[nodiscard]] SegmentID segment_id() const { return segment_id_; }
    [[nodiscard]] ChunkID next_chunk_id() const { return next_chunk_id_; }
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `row_count`

```
public:
    SegmentCache(SegmentID segment_id, u64 row_count) : segment_id_(segment_id), row_count_(row_count) {}

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `row_count_`

```
public:
    SegmentCache(SegmentID segment_id, u64 row_count) : segment_id_(segment_id), row_count_(row_count) {}

```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `SegmentCache`

```

export struct SegmentCache {
public:
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `SegmentID`

```
public:
    explicit SegmentIndexCache(SegmentID segment_id) : segment_id_(segment_id) {}

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `SegmentIndexCache`

```

export struct SegmentIndexCache {
public:
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `SegmentOffset`

```
    // Used when system is restarted.
    TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID nex...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Status`

```
    // Used by restore
    Status AddDbCacheNolock(const std::shared_ptr<DbCache> &db_cache);
    std::shared_ptr<DbCache> GetDbCache(u64 db_id) const...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `SystemCache`

```

export class SystemCache {
public:
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `sealed`

```
    u64 row_count_{};
    bool sealed_{false}; // true if the segment is sealed
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `sealed_`

```
    u64 row_count_{};
    bool sealed_{false}; // true if the segment is sealed
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `segment`

```
public:
    explicit SegmentIndexCache(SegmentID segment_id) : segment_id_(segment_id) {}

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `segment_cache`

```

    std::map<SegmentID, std::shared_ptr<SegmentCache>> segment_cache_map_{}; // segment_id -> segment_cache

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `segment_cache_map_`

```

    std::map<SegmentID, std::shared_ptr<SegmentCache>> segment_cache_map_{}; // segment_id -> segment_cache

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `segment_count`

```

    std::vector<SegmentID> ApplySegmentIDsNolock(u64 segment_count);

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `segment_id`

```
public:
    explicit SegmentIndexCache(SegmentID segment_id) : segment_id_(segment_id) {}

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `segment_id_`

```
public:
    explicit SegmentIndexCache(SegmentID segment_id) : segment_id_(segment_id) {}

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `segment_index_cache`

```
    std::string index_name_{};
    std::map<SegmentID, std::shared_ptr<SegmentIndexCache>> segment_index_cache_map_{}; // segment_id -> segment_index_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `segment_index_cache_map_`

```
    std::string index_name_{};
    std::map<SegmentID, std::shared_ptr<SegmentIndexCache>> segment_index_cache_map_{}; // segment_id -> segment_index_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `shared_ptr`

```
    std::string index_name_{};
    std::map<SegmentID, std::shared_ptr<SegmentIndexCache>> segment_index_cache_map_{}; // segment_id -> segment_index_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `size_t`

```

    std::shared_ptr<AppendPrepareInfo> PrepareAppendNolock(size_t row_count, TransactionID txn_id);
    void CommitAppendNolock(const std::shared_ptr...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `status`

```
import :default_values;
import :status;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `std`

```
    TransactionID transaction_id_;
    std::vector<std::pair<RowID, u64>> ranges_;
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `string`

```
public:
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `struct`

```

export struct AppendPrepareInfo {
    TransactionID transaction_id_;
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `system`

```

    // Used when system is restarted.
    TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID ne...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## T

### `TableCache`

```

export class TableCache {
public:
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `TableIndexCache`

```

export struct TableIndexCache {
public:
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `ToJson`

```

    nlohmann::json ToJson() const;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `TransactionID`

```
export struct AppendPrepareInfo {
    TransactionID transaction_id_;
    std::vector<std::pair<RowID, u64>> ranges_;
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `table`

```
public:
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `table_cache`

```

    void AddTableCacheNolock(const std::shared_ptr<TableCache> &table_cache);
    void AddNewTableCacheNolock(u64 table_id, const std::string &table_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `table_cache_map_`

```
    u64 next_table_id_{};
    std::map<u64, std::shared_ptr<TableCache>> table_cache_map_{};
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `table_id`

```
public:
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `table_id_`

```
    explicit TableIndexCache(u64 db_id, u64 table_id, u64 index_id, const std::string &index_name)
        : db_id_(db_id), table_id_(table_id), index...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `table_index_cache`

```

    void AddTableIndexCacheNolock(const std::shared_ptr<TableIndexCache> &table_index_cache);
    void DropTableIndexCacheNolock(u64 index_id);
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `table_name`

```
    // Used when the table is created
    explicit TableCache(u64 table_id, const std::string &table_name_) : table_id_(table_id), table_name_(table_n...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `table_name_`

```
    // Used when the table is created
    explicit TableCache(u64 table_id, const std::string &table_name_) : table_id_(table_id), table_name_(table_n...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `transaction_id_`

```
export struct AppendPrepareInfo {
    TransactionID transaction_id_;
    std::vector<std::pair<RowID, u64>> ranges_;
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `true`

```
    u64 row_count_{};
    bool sealed_{false}; // true if the segment is sealed
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `tuple`

```
    // Used by append
    std::deque<std::tuple<RowID, u64, TransactionID>> prepared_append_ranges_{};

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `txn_id`

```

    std::shared_ptr<AppendPrepareInfo> PrepareAppendNolock(size_t row_count, TransactionID txn_id);
    void CommitAppendNolock(const std::shared_ptr...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `Used`

```
public:
    // Used when the table is created
    explicit TableCache(u64 table_id, const std::string &table_name_) : table_id_(table_id), table_name_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `u64`

```
    TransactionID transaction_id_;
    std::vector<std::pair<RowID, u64>> ranges_;
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `uncommitted_append_infos_`

```
    std::shared_ptr<SegmentCache> unsealed_segment_cache_{};
    std::deque<std::shared_ptr<AppendPrepareInfo>> uncommitted_append_infos_{};

```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `unsealed_segment_cache_`

```

    std::shared_ptr<SegmentCache> unsealed_segment_cache_{};
    std::deque<std::shared_ptr<AppendPrepareInfo>> uncommitted_append_infos_{};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `unsealed_segment_id`

```
    // Used when system is restarted.
    TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID nex...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `unsealed_segment_offset`

```
    // Used when system is restarted.
    TableCache(u64 table_id, SegmentID unsealed_segment_id, SegmentOffset unsealed_segment_offset, SegmentID nex...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `update`

```

    // Append and update
    std::shared_ptr<AppendPrepareInfo> PrepareAppend(u64 db_id, u64 table_id, size_t row_count, TransactionID txn_id);
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `vector`

```
    TransactionID transaction_id_;
    std::vector<std::pair<RowID, u64>> ranges_;
};
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `void`

```
    std::shared_ptr<AppendPrepareInfo> PrepareAppendNolock(size_t row_count, TransactionID txn_id);
    void CommitAppendNolock(const std::shared_ptr<...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `when`

```
public:
    // Used when the table is created
    explicit TableCache(u64 table_id, const std::string &table_name_) : table_id_(table_id), table_name_...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](catalog_cache_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](catalog_cache_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
