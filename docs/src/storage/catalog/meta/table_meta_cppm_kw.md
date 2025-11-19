# Keywords Index: table_meta.cppm

**Source:** `src/storage/catalog/meta/table_meta.cppm`
**Total Keywords:** 221

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `AddColumn`

```

    Status AddColumn(const ColumnDef &column_def);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `AddFtIndexCache`

```

    Status AddFtIndexCache(std::shared_ptr<TableIndexReaderCache> ft_index_cache);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `AddSegmentWithID`

```

    Status AddSegmentWithID(TxnTimeStamp commit_ts, SegmentID segment_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `actual`

```
     * @return std::tuple containing the create timestamp and status
     * @note This parses the actual key in KV store to get the creation timestamp...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `begin_ts`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `begin_ts_`

```

    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `bool`

```

    Status RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files = false);

```

[↑ Back to docs](table_meta_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `CheckSegments`

```
    std::tuple<std::vector<SegmentID> *, Status> GetSegmentIDs1();
    Status CheckSegments(const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `ColumnDef`

```

    std::tuple<std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>>, Status> GetColumnDefs();
    std::tuple<std::shared_ptr<ColumnDef>, Status> ...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `ColumnID`

```

    std::tuple<ColumnID, Status> GetColumnIDByColumnName(const std::string &column_name);
    std::tuple<std::string, Status> GetColumnKeyByColumnNam...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `CommitSegment`

```

    Status CommitSegment(SegmentID segment_id, TxnTimeStamp commit_ts);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `class`

```

class KVInstance;
class TableDef;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `column_def`

```
import row_id;
import column_def;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `column_defs_`

```
    std::optional<std::string> comment_;
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_;
    // std::optional<std::vector<S...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `column_idx`

```
    std::tuple<std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>>, Status> GetColumnDefs();
    std::tuple<std::shared_ptr<ColumnDef>, Status> G...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `column_name`

```

    std::tuple<ColumnID, Status> GetColumnIDByColumnName(const std::string &column_name);
    std::tuple<std::string, Status> GetColumnKeyByColumnNam...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `comment_`

```

    std::optional<std::string> comment_;
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `commit_ts`

```
              TxnTimeStamp begin_ts,
              TxnTimeStamp commit_ts,
              MetaCache *meta_cache);
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `commit_ts_`

```
    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `const`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `containing`

```
     * Get the table creation timestamp from KV instance
     * @return std::tuple containing the create timestamp and status
     * @note This parses...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `create`

```
     * Get the table creation timestamp from KV instance
     * @return std::tuple containing the create timestamp and status
     * @note This parses...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `create_index_ts`

```

    Status GetIndexID(const std::string &index_name, std::string &index_key, std::string &index_id_str, TxnTimeStamp &create_index_ts);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `creation`

```
    /**
     * Get the table creation timestamp from KV instance
     * @return std::tuple containing the create timestamp and status
```

[↑ Back to docs](table_meta_cppm_docs.md)


## D

### `DelUnsealedSegmentID`

```

    Status DelUnsealedSegmentID();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `db_id`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `db_id_`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `db_id_str`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `db_id_str_`

```
    const std::string &table_id_str() const { return table_id_str_; }
    const std::string &db_id_str() const { return db_id_str_; }

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `db_name`

```

    std::pair<std::string, std::string> GetDBTableName() const { return std::make_pair(db_name_, table_name_); }
    void SetDBTableName(const std::s...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `db_name_`

```

    std::pair<std::string, std::string> GetDBTableName() const { return std::make_pair(db_name_, table_name_); }
    void SetDBTableName(const std::s...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_meta_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `export`

```

export module infinity_core:table_meta;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_cppm_docs.md)


## F

### `false`

```

    Status RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files = false);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `from`

```
    /**
     * Get the table creation timestamp from KV instance
     * @return std::tuple containing the create timestamp and status
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `ft_index_cache`

```

    Status AddFtIndexCache(std::shared_ptr<TableIndexReaderCache> ft_index_cache);

```

[↑ Back to docs](table_meta_cppm_docs.md)


## G

### `Get`

```
    /**
     * Get the table creation timestamp from KV instance
     * @return std::tuple containing the create timestamp and status
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetColumnDefByColumnName`

```
    std::tuple<std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>>, Status> GetColumnDefs();
    std::tuple<std::shared_ptr<ColumnDef>, Status> G...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetColumnDefs`

```

    std::tuple<std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>>, Status> GetColumnDefs();
    std::tuple<std::shared_ptr<ColumnDef>, Status> ...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetColumnIDByColumnName`

```

    std::tuple<ColumnID, Status> GetColumnIDByColumnName(const std::string &column_name);
    std::tuple<std::string, Status> GetColumnKeyByColumnNam...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetColumnKeyByColumnName`

```
    std::tuple<ColumnID, Status> GetColumnIDByColumnName(const std::string &column_name);
    std::tuple<std::string, Status> GetColumnKeyByColumnName...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetComment`

```

    Status GetComment(TableInfo &table_info);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetCreateTimestampFromKV`

```
     */
    std::tuple<TxnTimeStamp, Status> GetCreateTimestampFromKV(const std::string &table_name);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetDBTableName`

```

    std::pair<std::string, std::string> GetDBTableName() const { return std::make_pair(db_name_, table_name_); }
    void SetDBTableName(const std::s...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetFtIndexCache`

```

    Status GetFtIndexCache(std::shared_ptr<TableIndexReaderCache> &ft_index_cache);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetIndexID`

```

    Status GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names = nullptr);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetIndexIDs`

```

    Status GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names = nullptr);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetNextColumnID`

```

    Status GetNextColumnID(ColumnID &next_column_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetNextIndexID`

```

    std::tuple<std::string, Status> GetNextIndexID();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetNextRowID`

```

    // Status GetNextRowID(RowID &next_row_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetSegmentIDs1`

```

    std::tuple<std::vector<SegmentID> *, Status> GetSegmentIDs1();
    Status CheckSegments(const std::vector<SegmentID> &segment_ids);
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetTableDetail`

```

    Status GetTableDetail(TableDetail &table_detail);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetTableDir`

```
    std::tuple<std::string, Status> GetColumnKeyByColumnName(const std::string &column_name) const;
    std::shared_ptr<std::string> GetTableDir();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetTableInfo`

```

    Status GetTableInfo(TableInfo &table_info);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetTableRowCount`

```

    std::tuple<size_t, Status> GetTableRowCount();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetTableTag`

```

    std::string GetTableTag(const std::string &tag) const;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `GetUnsealedSegmentID`

```

    Status GetUnsealedSegmentID(SegmentID &unsealed_segment_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `get`

```
     * @return std::tuple containing the create timestamp and status
     * @note This parses the actual key in KV store to get the creation timestamp...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `InitSet`

```

    Status InitSet(std::shared_ptr<TableDef> table_def);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `InvalidateFtIndexCache`

```

    Status InvalidateFtIndexCache();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `import`

```

import :status;
import :new_catalog;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `index_id_str`

```

    Status GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names = nullptr);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `index_id_strs`

```

    Status GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names = nullptr);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `index_id_strs_`

```

    std::optional<std::vector<std::string>> index_id_strs_;
    std::optional<std::vector<std::string>> index_name_strs_;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `index_key`

```

    Status GetIndexID(const std::string &index_name, std::string &index_key, std::string &index_id_str, TxnTimeStamp &create_index_ts);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `index_name`

```

    Status GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names = nullptr);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `index_name_strs_`

```
    std::optional<std::vector<std::string>> index_id_strs_;
    std::optional<std::vector<std::string>> index_name_strs_;
    std::optional<SegmentID>...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `index_names`

```

    Status GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names = nullptr);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `infinity`

```

export module infinity_core:table_meta;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:table_meta;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `instance`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `is_link_files`

```

    Status RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files = false);

```

[↑ Back to docs](table_meta_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
class TableDef;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `key`

```
     * @return std::tuple containing the create timestamp and status
     * @note This parses the actual key in KV store to get the creation timestamp...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `kv_instance`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `kv_instance_`

```

    KVInstance *kv_instance() const { return kv_instance_; }

```

[↑ Back to docs](table_meta_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `LoadColumnDefs`

```
private:
    Status LoadColumnDefs();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `LoadIndexIDs`

```

    Status LoadIndexIDs();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `LoadNextColumnID`

```

    Status LoadNextColumnID();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `LoadSet`

```

    Status LoadSet();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `LoadUnsealedSegmentID`

```

    Status LoadUnsealedSegmentID();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_meta_cppm_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

    std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> MapMetaToSnapShotInfo(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `MetaCache`

```
              TxnTimeStamp commit_ts,
              MetaCache *meta_cache);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `MetaTableCache`

```
struct TableDetail;
class MetaTableCache;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `make_pair`

```

    std::pair<std::string, std::string> GetDBTableName() const { return std::make_pair(db_name_, table_name_); }
    void SetDBTableName(const std::s...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `meta_cache`

```
              TxnTimeStamp commit_ts,
              MetaCache *meta_cache);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `meta_cache_`

```
    KVInstance *kv_instance_{};
    MetaCache *meta_cache_{};

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `module`

```

export module infinity_core:table_meta;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `mtx_`

```
private:
    std::mutex mtx_;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `mutex`

```
private:
    std::mutex mtx_;

```

[↑ Back to docs](table_meta_cppm_docs.md)


## N

### `NewTxn`

```
class TableIndexReaderCache;
class NewTxn;
// struct SegmentUpdateTS;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :snapshot_info;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `next_column_id`

```

    Status GetNextColumnID(ColumnID &next_column_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `next_column_id_`

```
    std::optional<SegmentID> unsealed_segment_id_;
    std::optional<ColumnID> next_column_id_;
};
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `next_row_id`

```

    // Status GetNextRowID(RowID &next_row_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `next_segment_id_`

```
    std::optional<std::vector<std::string>> index_name_strs_;
    std::optional<SegmentID> next_segment_id_;
    std::optional<SegmentID> unsealed_seg...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `note`

```
     * @return std::tuple containing the create timestamp and status
     * @note This parses the actual key in KV store to get the creation timestamp...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `nullptr`

```

    Status GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names = nullptr);

```

[↑ Back to docs](table_meta_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `optional`

```

    std::optional<std::string> comment_;
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_cppm_docs.md)


## P

### `pair`

```

    std::pair<std::string, std::string> GetDBTableName() const { return std::make_pair(db_name_, table_name_); }
    void SetDBTableName(const std::s...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `parses`

```
     * @return std::tuple containing the create timestamp and status
     * @note This parses the actual key in KV store to get the creation timestamp...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `private`

```

private:
    Status LoadColumnDefs();
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `public`

```
export class TableMeta {
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp...
```

[↑ Back to docs](table_meta_cppm_docs.md)


## R

### `RemoveFtIndexCache`

```

    Status RemoveFtIndexCache();

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `RemoveSegmentIDs1`

```

    Status RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `RestoreFromSnapshot`

```

    Status RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files = false);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `RowID`

```

    // Status GetNextRowID(RowID &next_row_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `restore_table_snapshot_cmd`

```

    Status RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files = false);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `return`

```

    TxnTimeStamp begin_ts() const { return begin_ts_; }
    TxnTimeStamp commit_ts() const { return commit_ts_; }
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `row_id`

```

import row_id;
import column_def;
```

[↑ Back to docs](table_meta_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `SegmentID`

```

    Status GetUnsealedSegmentID(SegmentID &unsealed_segment_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `SegmentUpdateTS`

```
class NewTxn;
// struct SegmentUpdateTS;
struct TableDetail;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `SetBeginTS`

```

    Status SetBeginTS(TxnTimeStamp begin_ts);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `SetDBTableName`

```
    std::pair<std::string, std::string> GetDBTableName() const { return std::make_pair(db_name_, table_name_); }
    void SetDBTableName(const std::st...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `SetNextColumnID`

```

    Status SetNextColumnID(ColumnID next_column_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `SetNextIndexID`

```

    Status SetNextIndexID(const std::string &index_id_str);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `SetUnsealedSegmentID`

```

    Status SetUnsealedSegmentID(SegmentID unsealed_segment_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `Status`

```
     */
    std::tuple<TxnTimeStamp, Status> GetCreateTimestampFromKV(const std::string &table_name);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `segment_id`

```

    Status GetUnsealedSegmentID(SegmentID &unsealed_segment_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `segment_ids`

```

    Status RemoveSegmentIDs1(const std::vector<SegmentID> &segment_ids);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `segment_ids1_`

```
    // std::optional<std::vector<SegmentID>> segment_ids_;
    std::shared_ptr<std::vector<SegmentID>> segment_ids1_;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `segment_ids_`

```
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_;
    // std::optional<std::vector<SegmentID>> segment_ids_;
    std::shared_...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `shared_ptr`

```

    Status InitSet(std::shared_ptr<TableDef> table_def);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `size_t`

```
    std::tuple<std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>>, Status> GetColumnDefs();
    std::tuple<std::shared_ptr<ColumnDef>, Status> G...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `snapshot_info`

```
import :new_catalog;
import :snapshot_info;
import :wal_entry;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `status`

```

import :status;
import :new_catalog;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `std`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `store`

```
     * @return std::tuple containing the create timestamp and status
     * @note This parses the actual key in KV store to get the creation timestamp...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `string`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `struct`

```
class TableDef;
struct TableInfo;
class TableIndexReaderCache;
```

[↑ Back to docs](table_meta_cppm_docs.md)


## T

### `TableDef`

```
class KVInstance;
class TableDef;
struct TableInfo;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `TableDetail`

```
// struct SegmentUpdateTS;
struct TableDetail;
class MetaTableCache;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `TableIndexReaderCache`

```
struct TableInfo;
class TableIndexReaderCache;
class NewTxn;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `TableInfo`

```
class TableDef;
struct TableInfo;
class TableIndexReaderCache;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `TableMeta`

```

export class TableMeta {
public:
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `TableSnapshotInfo`

```

    std::tuple<std::shared_ptr<TableSnapshotInfo>, Status> MapMetaToSnapShotInfo(const std::string &db_name, const std::string &table_name);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `This`

```
     * @return std::tuple containing the create timestamp and status
     * @note This parses the actual key in KV store to get the creation timestamp...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `TxnTimeStamp`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table`

```

export module infinity_core:table_meta;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_def`

```

    Status InitSet(std::shared_ptr<TableDef> table_def);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_detail`

```

    Status GetTableDetail(TableDetail &table_detail);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_id`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_id_`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_id_str`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_id_str_`

```

    const std::string &table_id_str() const { return table_id_str_; }
    const std::string &db_id_str() const { return db_id_str_; }
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_info`

```

    Status GetComment(TableInfo &table_info);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_meta`

```

export module infinity_core:table_meta;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_name`

```
              const std::string &table_id_str,
              const std::string &table_name,
              KVInstance *kv_instance,
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `table_name_`

```

    std::pair<std::string, std::string> GetDBTableName() const { return std::make_pair(db_name_, table_name_); }
    void SetDBTableName(const std::s...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `tag`

```

    std::string GetTableTag(const std::string &tag) const;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `timestamp`

```
    /**
     * Get the table creation timestamp from KV instance
     * @return std::tuple containing the create timestamp and status
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `tuple`

```
     * Get the table creation timestamp from KV instance
     * @return std::tuple containing the create timestamp and status
     * @note This parses...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `txn`

```

    TableMeta(const std::string &db_id_str, const std::string &table_id_str, const std::string &table_name, NewTxn *txn);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `txn_`

```
    TxnTimeStamp commit_ts_;
    NewTxn *txn_{};
    KVInstance *kv_instance_{};
```

[↑ Back to docs](table_meta_cppm_docs.md)


## U

### `UninitSet`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `UsageEnum`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `UsageFlag`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `u64`

```

    u64 db_id() const;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `unsealed_segment_id`

```

    Status GetUnsealedSegmentID(SegmentID &unsealed_segment_id);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `unsealed_segment_id_`

```
    std::optional<SegmentID> next_segment_id_;
    std::optional<SegmentID> unsealed_segment_id_;
    std::optional<ColumnID> next_column_id_;
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `usage`

```
public:
    // TableMeta(const std::string &db_id_str, const std::string &table_id_str, KVInstance &kv_instance, TxnTimeStamp begin_ts, UsageEnum usag...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `usage_flag`

```

    Status UninitSet(UsageFlag usage_flag);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `vector`

```

    Status GetIndexIDs(std::vector<std::string> *&index_id_strs, std::vector<std::string> **index_names = nullptr);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `void`

```
    std::pair<std::string, std::string> GetDBTableName() const { return std::make_pair(db_name_, table_name_); }
    void SetDBTableName(const std::st...
```

[↑ Back to docs](table_meta_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `WalCmdRestoreTableSnapshot`

```

    Status RestoreFromSnapshot(WalCmdRestoreTableSnapshot *restore_table_snapshot_cmd, bool is_link_files = false);

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `wal_entry`

```
import :snapshot_info;
import :wal_entry;

```

[↑ Back to docs](table_meta_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
