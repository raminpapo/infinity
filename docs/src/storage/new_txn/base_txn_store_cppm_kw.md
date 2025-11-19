# Keywords Index: base_txn_store.cppm

**Source:** `src/storage/new_txn/base_txn_store.cppm`
**Total Keywords:** 236

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `AddColumnsTxnStore`

```

export struct AddColumnsTxnStore final : public BaseTxnStore {
    AddColumnsTxnStore() : BaseTxnStore(TransactionType::kAddColumn) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `AlterIndexTxnStore`

```

export struct AlterIndexTxnStore final : public BaseTxnStore {
    AlterIndexTxnStore() : BaseTxnStore(TransactionType::kInvalid) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `AppendTxnStore`

```

export struct AppendTxnStore final : public BaseTxnStore {
    AppendTxnStore() : BaseTxnStore(TransactionType::kAppend) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `append`

```
    std::shared_ptr<DataBlock> input_block_{};
    std::vector<std::string> index_ids_{}; // indexes will be appended

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `appended`

```
    std::shared_ptr<DataBlock> input_block_{};
    std::vector<std::string> index_ids_{}; // indexes will be appended

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `auto_check_point_`

```
    explicit CheckpointTxnStore(TxnTimeStamp checkpoint_ts, bool auto_checkpoint)
        : BaseTxnStore(TransactionType::kNewCheckpoint), max_commit_...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `auto_checkpoint`

```
export struct CheckpointTxnStore final : public BaseTxnStore {
    explicit CheckpointTxnStore(TxnTimeStamp checkpoint_ts, bool auto_checkpoint)
     ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `BaseTxnStore`

```

export struct BaseTxnStore {
    explicit BaseTxnStore(TransactionType type) : type_(type) {};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `BlockID`

```
export struct FlushDataEntry {
    explicit FlushDataEntry(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id, BlockI...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `base_txn_store`

```

export module infinity_core:base_txn_store;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `block_id`

```
export struct FlushDataEntry {
    explicit FlushDataEntry(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id, BlockI...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `block_id_`

```
    explicit FlushDataEntry(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id, BlockID block_id)
        : db_id_str...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `bool`

```
export struct CheckpointTxnStore final : public BaseTxnStore {
    explicit CheckpointTxnStore(TxnTimeStamp checkpoint_ts, bool auto_checkpoint)
     ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `CheckpointTxnStore`

```

export struct CheckpointTxnStore final : public BaseTxnStore {
    explicit CheckpointTxnStore(TxnTimeStamp checkpoint_ts, bool auto_checkpoint)
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `ChunkID`

```
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
    SegmentOffset start_offset_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `CleanupTxnStore`

```

export struct CleanupTxnStore final : public BaseTxnStore {
    CleanupTxnStore() : BaseTxnStore(TransactionType::kCleanup) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `ClearData`

```
    virtual ~BaseTxnStore() = default;
    virtual void ClearData();
};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `ColumnDef`

```
    std::vector<u32> column_idx_list_{};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
    std::string table_key_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `ColumnID`

```
    std::vector<std::string> column_names_{};
    std::vector<ColumnID> column_ids_{};
    std::string table_key_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `CompactTxnStore`

```

export struct CompactTxnStore final : public BaseTxnStore {
    CompactTxnStore() : BaseTxnStore(TransactionType::kCompact) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `CreateDBTxnStore`

```

export struct CreateDBTxnStore final : public BaseTxnStore {
    CreateDBTxnStore() : BaseTxnStore(TransactionType::kCreateDB) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `CreateIndexTxnStore`

```

export struct CreateIndexTxnStore final : public BaseTxnStore {
    CreateIndexTxnStore() : BaseTxnStore(TransactionType::kCreateIndex) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `CreateTableSnapshotTxnStore`

```

export struct CreateTableSnapshotTxnStore final : public BaseTxnStore {
    CreateTableSnapshotTxnStore() : BaseTxnStore(TransactionType::kCreateTabl...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `CreateTableTxnStore`

```

export struct CreateTableTxnStore final : public BaseTxnStore {
    CreateTableTxnStore() : BaseTxnStore(TransactionType::kCreateTable) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `checkpoint`

```
// };
// kCheckpoint, // Develop know it's a checkpoint txn
// kRead,       // Developer know it's a read txn
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `checkpoint_ts`

```
export struct CheckpointTxnStore final : public BaseTxnStore {
    explicit CheckpointTxnStore(TxnTimeStamp checkpoint_ts, bool auto_checkpoint)
     ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `chunk_id_`

```
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
    SegmentOffset start_offset_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `chunk_infos_in_segments_`

```
    std::vector<SegmentID> segment_ids_{};
    std::map<SegmentID, std::vector<WalChunkIndexInfo>> chunk_infos_in_segments_{};
    std::map<SegmentID,...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `class`

```
struct DataBlock;
class IndexBase;
class TableDef;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `column_def`

```

import column_def;
import internal_types;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `column_defs_`

```
    std::vector<u32> column_idx_list_{};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
    std::string table_key_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `column_ids_`

```
    std::vector<std::string> column_names_{};
    std::vector<ColumnID> column_ids_{};
    std::string table_key_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `column_idx_list_`

```

    std::vector<u32> column_idx_list_{};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `column_keys_`

```
    std::string table_key_{};
    std::vector<std::string> column_keys_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `column_names_`

```

    std::vector<std::string> column_names_{};
    std::vector<ColumnID> column_ids_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `comment_ptr_`

```
    std::string db_id_str_{};
    std::shared_ptr<std::string> comment_ptr_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `commit_ts`

```
    virtual std::string ToString() const = 0;
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
    virtual ~BaseTxn...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `const`

```

    virtual std::string ToString() const = 0;
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `create_ts_`

```
    u64 db_id_{};
    TxnTimeStamp create_ts_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## D

### `DataBlock`

```

struct DataBlock;
class IndexBase;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `DeleteTxnStore`

```

export struct DeleteTxnStore final : public BaseTxnStore {
    DeleteTxnStore() : BaseTxnStore(TransactionType::kDelete) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `Develop`

```
// };
// kCheckpoint, // Develop know it's a checkpoint txn
// kRead,       // Developer know it's a read txn
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `Developer`

```
// kCheckpoint, // Develop know it's a checkpoint txn
// kRead,       // Developer know it's a read txn
// kNormal,     // Developer doesn't know what...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `DropColumnsTxnStore`

```

export struct DropColumnsTxnStore final : public BaseTxnStore {
    DropColumnsTxnStore() : BaseTxnStore(TransactionType::kDropColumn) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `DropDBTxnStore`

```

export struct DropDBTxnStore final : public BaseTxnStore {
    DropDBTxnStore() : BaseTxnStore(TransactionType::kDropDB) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `DropIndexTxnStore`

```

export struct DropIndexTxnStore final : public BaseTxnStore {
    DropIndexTxnStore() : BaseTxnStore(TransactionType::kDropIndex) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `DropTableTxnStore`

```

export struct DropTableTxnStore final : public BaseTxnStore {
    DropTableTxnStore() : BaseTxnStore(TransactionType::kDropTable) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `DummyTxnStore`

```

// DummyTxnStore is only used in test
export struct DummyTxnStore final : public BaseTxnStore {
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `DumpMemIndexTxnStore`

```

export struct DumpMemIndexTxnStore final : public BaseTxnStore {
    DumpMemIndexTxnStore() : BaseTxnStore(TransactionType::kDumpMemIndex) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `data`

```

    // For data append
    std::vector<std::pair<RowID, u64>> row_ranges_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `db_comment_`

```
    std::string db_id_str_{};
    std::string db_comment_{};
    std::vector<std::shared_ptr<RestoreTableTxnStore>> restore_table_txn_stores_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `db_id_`

```
    std::string db_name_{};
    u64 db_id_{};
    std::string db_id_str_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `db_id_str`

```
    u64 db_id_{};
    std::string db_id_str_{};
    std::shared_ptr<std::string> comment_ptr_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `db_id_str_`

```
    u64 db_id_{};
    std::string db_id_str_{};
    std::shared_ptr<std::string> comment_ptr_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `db_name_`

```

    std::string db_name_{};
    u64 db_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `db_names_`

```

    std::vector<std::string> db_names_{};
    std::map<std::string, std::vector<std::string>> table_names_in_db_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `default`

```
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
    virtual ~BaseTxnStore() = default;
    virtual void ClearData(...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `delete`

```

    // For delete
    std::vector<RowID> row_ids_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `deprecate_chunks_`

```
    std::vector<WalChunkIndexInfo> new_chunk_infos_;
    std::vector<ChunkID> deprecate_chunks_;
};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `deprecate_ids_in_segments_`

```
    std::map<SegmentID, std::vector<WalChunkIndexInfo>> chunk_infos_in_segments_{};
    std::map<SegmentID, std::vector<ChunkID>> deprecate_ids_in_seg...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `deprecated_segment_ids_`

```
    std::vector<WalSegmentInfo> segment_infos_{};
    std::vector<SegmentID> deprecated_segment_ids_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `doesn`

```
// kRead,       // Developer know it's a read txn
// kNormal,     // Developer doesn't know what type is this txn
// kReplay,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `dropped_keys_`

```

    std::vector<std::string> dropped_keys_;
    std::vector<std::shared_ptr<MetaKey>> metas_;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `during`

```
    std::string import_tmp_path_{};
    std::vector<std::string> import_file_names_{}; // used during rollback
    std::vector<WalSegmentInfo> segment...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## E

### `EraseBaseCache`

```
class TableDef;
struct EraseBaseCache;
struct MetaKey;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `entries_`

```
    std::map<std::string, std::vector<std::string>> table_names_in_db_{};
    std::vector<OptimizeIndexStoreEntry> entries_;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `enum`

```

// enum class TxnStoreType {
//     kInvalid,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `explicit`

```
export struct BaseTxnStore {
    explicit BaseTxnStore(TransactionType type) : type_(type) {};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `export`

```

export module infinity_core:base_txn_store;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## F

### `FlushDataEntry`

```

export struct FlushDataEntry {
    explicit FlushDataEntry(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id, Block...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `For`

```

    // For data append
    std::vector<std::pair<RowID, u64>> row_ranges_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `files_`

```
    std::vector<WalCmdCreateIndexV2> index_cmds_{};
    std::vector<std::string> files_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `final`

```
// DummyTxnStore is only used in test
export struct DummyTxnStore final : public BaseTxnStore {
    DummyTxnStore() : BaseTxnStore(TransactionType::kI...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## I

### `ImportTxnStore`

```

export struct ImportTxnStore final : public BaseTxnStore {
    ImportTxnStore() : BaseTxnStore(TransactionType::kImport) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `IndexBase`

```
struct DataBlock;
class IndexBase;
class TableDef;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `InitParameter`

```
    u64 index_id_{};
    mutable std::vector<std::unique_ptr<InitParameter>> params_;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `i64`

```
    std::vector<std::shared_ptr<FlushDataEntry>> entries_{};
    i64 max_commit_ts_{};
    bool auto_check_point_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `import`

```

import :txn_state;
import :wal_entry;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `import_file_names_`

```
    std::string import_tmp_path_{};
    std::vector<std::string> import_file_names_{}; // used during rollback
    std::vector<WalSegmentInfo> segment...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `import_tmp_path_`

```
    std::string table_key_{};
    std::string import_tmp_path_{};
    std::vector<std::string> import_file_names_{}; // used during rollback
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index`

```
export struct MemIndexRange {
    std::string index_id_{};
    SegmentID segment_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_base_`

```
    u64 table_id_{};
    std::shared_ptr<IndexBase> index_base_{};
    std::string index_id_str_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_cmds_`

```
    std::vector<WalSegmentInfoV2> segment_infos_{};
    std::vector<WalCmdCreateIndexV2> index_cmds_{};
    std::vector<std::string> files_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_id_`

```
export struct MemIndexRange {
    std::string index_id_{};
    SegmentID segment_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_id_str_`

```
    std::shared_ptr<IndexBase> index_base_{};
    std::string index_id_str_{};
    std::string table_key_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_ids_`

```
    std::shared_ptr<DataBlock> input_block_{};
    std::vector<std::string> index_ids_{}; // indexes will be appended

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_ids_str_`

```
    std::vector<std::string> index_names_{};
    std::vector<std::string> index_ids_str_{};
    std::vector<u64> index_ids_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_key_`

```
    TxnTimeStamp create_ts_{};
    std::string index_key_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_name_`

```
    u64 table_id_{};
    std::string index_name_{};
    std::string index_id_str_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `index_names_`

```

    std::vector<std::string> index_names_{};
    std::vector<std::string> index_ids_str_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `indexes`

```
    std::shared_ptr<DataBlock> input_block_{};
    std::vector<std::string> index_ids_{}; // indexes will be appended

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `infinity`

```

export module infinity_core:base_txn_store;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:base_txn_store;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `input_block_`

```

    std::shared_ptr<DataBlock> input_block_{};
    std::vector<std::string> index_ids_{}; // indexes will be appended
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `input_blocks_`

```

    std::vector<std::shared_ptr<DataBlock>> input_blocks_{};
    std::vector<std::string> index_ids_{}; // indexes will be appended
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `internal_types`

```
import column_def;
import internal_types;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `know`

```
// };
// kCheckpoint, // Develop know it's a checkpoint txn
// kRead,       // Developer know it's a read txn
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## M

### `MemIndexRange`

```

export struct MemIndexRange {
    std::string index_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `MetaKey`

```
struct EraseBaseCache;
struct MetaKey;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `map`

```
    std::vector<std::string> db_names_{};
    std::map<std::string, std::vector<std::string>> table_names_in_db_{};
    std::vector<OptimizeIndexStore...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `max_commit_ts_`

```
    std::string snapshot_name_{};
    TxnTimeStamp max_commit_ts_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `mem`

```

    // For mem index
    std::vector<MemIndexRange> mem_indexes_to_append_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `mem_indexes_to_append_`

```
    // For mem index
    std::vector<MemIndexRange> mem_indexes_to_append_{};
    std::vector<MemIndexRange> mem_indexes_to_dump_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `mem_indexes_to_dump_`

```
    std::vector<MemIndexRange> mem_indexes_to_append_{};
    std::vector<MemIndexRange> mem_indexes_to_dump_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `metas_`

```
    std::vector<std::string> dropped_keys_;
    std::vector<std::shared_ptr<MetaKey>> metas_;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `module`

```

export module infinity_core:base_txn_store;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `mutable`

```
    u64 index_id_{};
    mutable std::vector<std::unique_ptr<InitParameter>> params_;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `new_chunk_infos_`

```
    SegmentID segment_id_{};
    std::vector<WalChunkIndexInfo> new_chunk_infos_;
    std::vector<ChunkID> deprecate_chunks_;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `new_segment_id_`

```

    SegmentID new_segment_id_{};
    std::vector<WalSegmentInfo> segment_infos_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `new_table_name_`

```
    std::string table_id_str_{};
    std::string new_table_name_{};
    std::string old_table_key_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## O

### `OptimizeIndexStoreEntry`

```

export struct OptimizeIndexStoreEntry {
    std::string db_name_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `OptimizeIndexTxnStore`

```

export struct OptimizeIndexTxnStore final : public BaseTxnStore {
    OptimizeIndexTxnStore() : BaseTxnStore(TransactionType::kOptimizeIndex) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `old_table_key_`

```
    std::string new_table_name_{};
    std::string old_table_key_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `old_table_name_`

```
    std::string db_id_str_{};
    std::string old_table_name_{};
    std::string table_id_str_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `only`

```

// DummyTxnStore is only used in test
export struct DummyTxnStore final : public BaseTxnStore {
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `override`

```
    DummyTxnStore() : BaseTxnStore(TransactionType::kInvalid) {}
    ~DummyTxnStore() override = default;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## P

### `pair`

```
    // For data append
    std::vector<std::pair<RowID, u64>> row_ranges_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `params_`

```
    u64 index_id_{};
    mutable std::vector<std::unique_ptr<InitParameter>> params_;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `public`

```
// DummyTxnStore is only used in test
export struct DummyTxnStore final : public BaseTxnStore {
    DummyTxnStore() : BaseTxnStore(TransactionType::kI...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## R

### `RenameTableTxnStore`

```

export struct RenameTableTxnStore final : public BaseTxnStore {
    RenameTableTxnStore() : BaseTxnStore(TransactionType::kRenameTable) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `RestoreDatabaseTxnStore`

```

export struct RestoreDatabaseTxnStore final : public BaseTxnStore {
    RestoreDatabaseTxnStore() : BaseTxnStore(TransactionType::kRestoreDatabase) {...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `RestoreTableTxnStore`

```

export struct RestoreTableTxnStore final : public BaseTxnStore {
    RestoreTableTxnStore() : BaseTxnStore(TransactionType::kRestoreTable) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `RowCount`

```
    void ClearData() final;
    // size_t RowCount() const;
};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `RowID`

```
    // For data append
    std::vector<std::pair<RowID, u64>> row_ranges_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `read`

```
// kCheckpoint, // Develop know it's a checkpoint txn
// kRead,       // Developer know it's a read txn
// kNormal,     // Developer doesn't know what...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `restore_table_txn_stores_`

```
    std::string db_comment_{};
    std::vector<std::shared_ptr<RestoreTableTxnStore>> restore_table_txn_stores_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `rollback`

```
    std::string import_tmp_path_{};
    std::vector<std::string> import_file_names_{}; // used during rollback
    std::vector<WalSegmentInfo> segment...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `row_count_`

```
    SegmentOffset start_offset_{};
    size_t row_count_{};
};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `row_ids_`

```

    std::vector<RowID> row_ids_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `row_ranges_`

```
    // For data append
    std::vector<std::pair<RowID, u64>> row_ranges_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `SegmentCount`

```

    // size_t SegmentCount() const;
};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `SegmentID`

```
    std::string index_id_{};
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `SegmentOffset`

```
    ChunkID chunk_id_{};
    SegmentOffset start_offset_{};
    size_t row_count_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `segment_id`

```
    std::string index_id_{};
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `segment_id_`

```
    std::string index_id_{};
    SegmentID segment_id_{};
    ChunkID chunk_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `segment_ids_`

```
    std::vector<u64> index_ids_{};
    std::vector<SegmentID> segment_ids_{};
    std::map<SegmentID, std::vector<WalChunkIndexInfo>> chunk_infos_in_s...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `segment_infos_`

```
    std::shared_ptr<TableDef> table_def_{};
    std::vector<WalSegmentInfoV2> segment_infos_{};
    std::vector<WalCmdCreateIndexV2> index_cmds_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `shared_ptr`

```
    virtual std::string ToString() const = 0;
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
    virtual ~BaseTxn...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `size_t`

```
    SegmentOffset start_offset_{};
    size_t row_count_{};
};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `snapshot_name_`

```
    std::string table_name_{};
    std::string snapshot_name_{};
    TxnTimeStamp max_commit_ts_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `start_offset_`

```
    ChunkID chunk_id_{};
    SegmentOffset start_offset_{};
    size_t row_count_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `string`

```
export struct MemIndexRange {
    std::string index_id_{};
    SegmentID segment_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `struct`

```

struct DataBlock;
class IndexBase;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## T

### `TableDef`

```
class IndexBase;
class TableDef;
struct EraseBaseCache;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `ToString`

```

    virtual std::string ToString() const = 0;
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `ToWalEntry`

```
    virtual std::string ToString() const = 0;
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
    virtual ~BaseTxn...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `TransactionType`

```
export struct BaseTxnStore {
    explicit BaseTxnStore(TransactionType type) : type_(type) {};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `TxnStoreType`

```

// enum class TxnStoreType {
//     kInvalid,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `TxnTimeStamp`

```
    virtual std::string ToString() const = 0;
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
    virtual ~BaseTxn...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `table_def_`

```
    u64 table_id_{};
    std::shared_ptr<TableDef> table_def_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `table_id_`

```
    std::string table_name_{};
    std::string table_id_str_{};
    u64 table_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `table_id_str`

```
    std::string table_name_{};
    std::string table_id_str_{};
    u64 table_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `table_id_str_`

```
    std::string table_name_{};
    std::string table_id_str_{};
    u64 table_id_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `table_key_`

```
    TxnTimeStamp create_ts_{};
    std::string table_key_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `table_name_`

```
    u64 db_id_{};
    std::string table_name_{};
    std::string table_id_str_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `table_names_in_db_`

```
    std::vector<std::string> db_names_{};
    std::map<std::string, std::vector<std::string>> table_names_in_db_{};
    std::vector<OptimizeIndexStore...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `test`

```

// DummyTxnStore is only used in test
export struct DummyTxnStore final : public BaseTxnStore {
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `timestamp_`

```

    i64 timestamp_{};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `to_flush_`

```
    BlockID block_id_{};
    std::string to_flush_{};
};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `txn`

```

export module infinity_core:base_txn_store;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `txn_state`

```

import :txn_state;
import :wal_entry;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `type`

```
import column_def;
import internal_types;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `type_`

```
export struct BaseTxnStore {
    explicit BaseTxnStore(TransactionType type) : type_(type) {};

```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `UpdateTxnStore`

```

export struct UpdateTxnStore final : public BaseTxnStore {
    UpdateTxnStore() : BaseTxnStore(TransactionType::kUpdate) {}
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `u32`

```

    std::vector<u32> column_idx_list_{};
    std::vector<std::shared_ptr<ColumnDef>> column_defs_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `u64`

```
    std::string db_name_{};
    u64 db_id_{};
    std::string db_id_str_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `unique_ptr`

```
    u64 index_id_{};
    mutable std::vector<std::unique_ptr<InitParameter>> params_;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `used`

```

// DummyTxnStore is only used in test
export struct DummyTxnStore final : public BaseTxnStore {
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `vector`

```
    std::shared_ptr<TableDef> table_def_{};
    std::vector<WalSegmentInfoV2> segment_infos_{};
    std::vector<WalCmdCreateIndexV2> index_cmds_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `virtual`

```

    virtual std::string ToString() const = 0;
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `void`

```
    virtual ~BaseTxnStore() = default;
    virtual void ClearData();
};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `WalChunkIndexInfo`

```
    SegmentID segment_id_{};
    std::vector<WalChunkIndexInfo> new_chunk_infos_;
    std::vector<ChunkID> deprecate_chunks_;
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `WalCmdCreateIndexV2`

```
    std::vector<WalSegmentInfoV2> segment_infos_{};
    std::vector<WalCmdCreateIndexV2> index_cmds_{};
    std::vector<std::string> files_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `WalEntry`

```
    virtual std::string ToString() const = 0;
    virtual std::shared_ptr<WalEntry> ToWalEntry(TxnTimeStamp commit_ts) const = 0;
    virtual ~BaseTxn...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `WalSegmentInfo`

```
    std::shared_ptr<TableDef> table_def_{};
    std::vector<WalSegmentInfoV2> segment_infos_{};
    std::vector<WalCmdCreateIndexV2> index_cmds_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `WalSegmentInfoV2`

```
    std::shared_ptr<TableDef> table_def_{};
    std::vector<WalSegmentInfoV2> segment_infos_{};
    std::vector<WalCmdCreateIndexV2> index_cmds_{};
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `wal_entry`

```
import :txn_state;
import :wal_entry;

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `what`

```
// kRead,       // Developer know it's a read txn
// kNormal,     // Developer doesn't know what type is this txn
// kReplay,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `will`

```
    std::shared_ptr<DataBlock> input_block_{};
    std::vector<std::string> index_ids_{}; // indexes will be appended

```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_txn_store_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
