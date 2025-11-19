# Keywords Index: base_txn_store_impl.cpp

**Source:** `src/storage/new_txn/base_txn_store_impl.cpp`
**Total Keywords:** 260

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `AddColumnsTxnStore`

```

std::string AddColumnsTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, columns: {}",
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `AlterIndexTxnStore`

```

std::string AlterIndexTxnStore::ToString() const {
    std::string result;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `AppendTxnStore`

```

std::string AppendTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, appended: {}",
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `AppendWith`

```
            for (size_t i = 0; i < input_blocks_.size(); ++i) {
                input_block->AppendWith(input_blocks_[i]);
            }
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `alter_index_command`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmdAlterIndexV2> alter_index_command =
        std::make_shared<WalCmdAlterIndexV2>(db_n...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `appended`

```
std::string AppendTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, appended: {}",
          ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `auto`

```
    std::vector<WalCmdRestoreTableSnapshot> restore_table_wal_cmds;
    for (const auto &restore_table_txn_store : restore_table_txn_stores_) {
      ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `BaseTxnStore`

```

void BaseTxnStore::ClearData() { return; }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `base_txn_store`

```

module infinity_core:base_txn_store.impl;

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `CheckpointTxnStore`

```

std::string CheckpointTxnStore::ToString() const { return fmt::format("{}: max_commit_ts_: {}", TransactionType2Str(type_), max_commit_ts_); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `ChunkID`

```
        size_t size = store_entry.new_chunk_infos_.size();
        std::vector<ChunkID> chunk_ids(size);
        for (size_t i = 0; i < size; ++i) {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `CleanupTxnStore`

```

std::string CleanupTxnStore::ToString() const { return fmt::format("{}: timestamp: {}", TransactionType2Str(type_), timestamp_); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `ClearData`

```

void BaseTxnStore::ClearData() { return; }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `CompactTxnStore`

```

std::string CompactTxnStore::ToString() const {

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `Create`

```

std::string CreateDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", TransactionType2Str(type_), db_nam...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `CreateDBTxnStore`

```

std::string CreateDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", TransactionType2Str(type_), db_nam...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `CreateIndexTxnStore`

```

std::string CreateIndexTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, index_id: {}",
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `CreateTableSnapshotTxnStore`

```

std::string CreateTableSnapshotTxnStore::ToString() const {
    return fmt::format("{}: database: {}, table: {}, snapshot: {}, max_commit_ts: {}",
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `CreateTableTxnStore`

```

std::string CreateTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table_id: {}", TransactionType2Str(type_), d...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `check`

```

// check if we need it
std::shared_ptr<WalEntry> CreateTableSnapshotTxnStore::ToWalEntry(TxnTimeStamp commit_ts) const {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `chunk_id_`

```
        for (size_t i = 0; i < size; ++i) {
            chunk_ids[i] = store_entry.new_chunk_infos_[i].chunk_id_;
        }
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `chunk_ids`

```
        size_t size = store_entry.new_chunk_infos_.size();
        std::vector<ChunkID> chunk_ids(size);
        for (size_t i = 0; i < size; ++i) {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `chunk_infos_`

```
    for (const auto &store_entry : entries_) {
        size_t size = store_entry.new_chunk_infos_.size();
        std::vector<ChunkID> chunk_ids(size)...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `chunk_infos_in_segments_`

```
                                                               segment_id,
                                                               chunk_infos_...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `clear`

```

void UpdateTxnStore::ClearData() { input_blocks_.clear(); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `cmds_`

```
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdDummy>();
    wal_entry->cmds_.push_back(wal_command);
    return wal_entry;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `column_defs_`

```
                       table_id_str_,
                       column_defs_.size());
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `column_ids_`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdDropColumnsV2>(db_name_, db_id_str_, table_name_, table_id_str_, column_names...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `column_idx_list_`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdAddColumnsV2>(db_name_, db_id_str_, table_name_, table_id_str_, column_idx_li...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `column_keys_`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdDropColumnsV2>(db_name_, db_id_str_, table_name_, table_id_str_, column_names...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `column_names_`

```
                       table_id_str_,
                       column_names_.size());
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `columns`

```
std::string AddColumnsTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, columns: {}",
       ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `comment`

```
std::string CreateDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", TransactionType2Str(type_), db_name...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `comment_ptr_`

```
std::string CreateDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", TransactionType2Str(type_), db_name...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `commit_ts`

```

std::shared_ptr<WalEntry> DummyTxnStore::ToWalEntry(TxnTimeStamp commit_ts) const {
    std::shared_ptr<WalEntry> wal_entry = std::make_shared<WalEnt...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `commit_ts_`

```
    std::shared_ptr<WalEntry> wal_entry = std::make_shared<WalEntry>();
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `const`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `create`

```
std::string DropDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, create_ts: {}", TransactionType2Str(type_), db_nam...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `create_ts`

```
std::string DropDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, create_ts: {}", TransactionType2Str(type_), db_nam...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `create_ts_`

```
std::string DropDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, create_ts: {}", TransactionType2Str(type_), db_nam...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## D

### `DEFAULT_SEGMENT_CAPACITY`

```
//     size_t segment_count =
//         row_count_ % DEFAULT_SEGMENT_CAPACITY == 0 ? row_count_ / DEFAULT_SEGMENT_CAPACITY : row_count_ / DEFAULT_SEG...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DataBlock`

```
    if (!input_blocks_.empty()) {
        std::shared_ptr<DataBlock> input_block = nullptr;
        if (input_blocks_.size() == 1) {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DeleteTxnStore`

```

std::string DeleteTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, deleted: {}",
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DropColumnsTxnStore`

```

std::string DropColumnsTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, columns: {}",
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DropDBTxnStore`

```

std::string DropDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, create_ts: {}", TransactionType2Str(type_), db_na...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DropIndexTxnStore`

```

std::string DropIndexTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, index: {}, index_id: ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DropTableTxnStore`

```

std::string DropTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, table: {}, table_id: {}, create_ts: {}",
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DummyTxnStore`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DumpIndexCause`

```
                                                           store_entry.table_key_);
        dump_command->dump_cause_ = DumpIndexCause::kOptimizeIndex...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `DumpMemIndexTxnStore`

```

std::string DumpMemIndexTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, index: {}, index_i...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `data`

```
import :wal_entry;
import :data_block;
import :default_values;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `data_block`

```
import :wal_entry;
import :data_block;
import :default_values;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `database`

```
std::string CreateDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", TransactionType2Str(type_), db_name...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `db_comment_`

```
    }
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdRestoreDatabaseSnapshot>(db_name_, db_id_str_, db_comment_, restore_table_wal_c...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `db_id`

```
std::string CreateDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", TransactionType2Str(type_), db_name...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `db_id_`

```
std::string CreateDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", TransactionType2Str(type_), db_name...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `db_id_str_`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdCreateDatabaseV2>(db_name_, db_id_str_, *comme...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `db_name_`

```
std::string CreateDBTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id:{}, comment: {}", TransactionType2Str(type_), db_name...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `default_values`

```
import :data_block;
import :default_values;
import :meta_cache;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `deleted`

```
std::string DeleteTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, deleted: {}",
           ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `deprecate_chunks`

```
        result += fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, table_key: {}, index: {}, index_id: {}, segment_id: {}, "
       ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `deprecate_chunks_`

```
                              fmt::join(chunk_ids, " "),
                              fmt::join(store_entry.deprecate_chunks_, " "));
    }
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `deprecate_ids_in_segments_`

```
                                                               chunk_infos_in_segments_.at(segment_id),
                                              ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `deprecated_segment_ids`

```

    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, new_segment_id: {}, deprecated_segment_ids: {}",
                      ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `deprecated_segment_ids_`

```
                       new_segment_id_,
                       fmt::join(deprecated_segment_ids_, " "));
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `directly`

```
    for (const auto &restore_table_txn_store : restore_table_txn_stores_) {
        // Create WalCmdRestoreTableSnapshot directly from the stored data...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `dummy`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `dump_cause_`

```
                                                           store_entry.table_key_);
        dump_command->dump_cause_ = DumpIndexCause::kOptimizeIndex...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `dump_command`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmdDumpIndexV2> dump_command;
    for (const auto &store_entry : entries_) {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `else`

```
            input_block = input_blocks_[0];
        } else {
            size_t total_row_count = 0;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `empty`

```
    wal_entry->cmds_.push_back(wal_command1);
    if (!input_blocks_.empty()) {
        std::shared_ptr<DataBlock> input_block = nullptr;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `entries_`

```
    std::string result;
    for (const auto &store_entry : entries_) {
        size_t size = store_entry.new_chunk_infos_.size();
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## F

### `Finalize`

```
            }
            input_block->Finalize();
        }
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `files_`

```
                                                                                       index_cmds_,
                                                  ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `fmt`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `format`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `from`

```
    for (const auto &restore_table_txn_store : restore_table_txn_stores_) {
        // Create WalCmdRestoreTableSnapshot directly from the stored data...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## I

### `ImportTxnStore`

```

std::string ImportTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}", TransactionType2Str(typ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `Init`

```
            input_block = std::make_shared<DataBlock>();
            input_block->Init(input_blocks_[0]->types(), total_row_count);
            for (s...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `import`

```

import :base_txn_store;
import :wal_entry;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index`

```
                                                                                       segment_infos_,
                                               ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_base_`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdCreateIndexV2>(db_name_, db_id_str_, table_name_, table_id_str_, index_id_str...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_cmds_`

```
                                                                                       segment_infos_,
                                               ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_id`

```
std::string CreateIndexTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, index_id: {}",
     ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_id_`

```
                       table_id_str_,
                       index_id_str_);
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_id_str_`

```
                       table_id_str_,
                       index_id_str_);
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_ids_str_`

```
                                                               index_names_[i],
                                                               index_i...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_key_`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdDropIndexV2>(db_name_, db_id_str_, table_name_, table_id_str_, index_name_, i...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_name_`

```
                       table_id_str_,
                       index_name_,
                       index_id_str_,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `index_names_`

```
    for (const SegmentID &segment_id : segment_ids_) {
        for (size_t i = 0; i < index_names_.size(); ++i) {
            dump_command = std::make...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:base_txn_store.impl;

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:base_txn_store.impl;

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `input_block`

```

// size_t AppendTxnStore::RowCount() const { return input_block_->row_count(); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `input_block_`

```

// size_t AppendTxnStore::RowCount() const { return input_block_->row_count(); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `input_blocks_`

```
    wal_entry->cmds_.push_back(wal_command1);
    if (!input_blocks_.empty()) {
        std::shared_ptr<DataBlock> input_block = nullptr;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## J

### `join`

```
                              store_entry.segment_id_,
                              fmt::join(chunk_ids, " "),
                              fmt::joi...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<WalEntry> DummyTxnStore::ToWalEntry(TxnTimeStamp commit_ts) const {
    std::shared_ptr<WalEntry> wal_entry = std::make_shared<WalEntr...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `max_commit_ts`

```
std::string CreateTableSnapshotTxnStore::ToString() const {
    return fmt::format("{}: database: {}, table: {}, snapshot: {}, max_commit_ts: {}",
   ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `max_commit_ts_`

```
                       snapshot_name_,
                       max_commit_ts_);
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `meta_cache`

```
import :default_values;
import :meta_cache;

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `module`

```

module infinity_core:base_txn_store.impl;

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `move`

```
    std::shared_ptr<WalCmdAlterIndexV2> alter_index_command =
        std::make_shared<WalCmdAlterIndexV2>(db_name_, db_id_str_, table_name_, table_id...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `need`

```

// check if we need it
std::shared_ptr<WalEntry> CreateTableSnapshotTxnStore::ToWalEntry(TxnTimeStamp commit_ts) const {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `new_chunk_infos`

```
    for (const auto &store_entry : entries_) {
        size_t size = store_entry.new_chunk_infos_.size();
        std::vector<ChunkID> chunk_ids(size)...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `new_chunk_infos_`

```
    for (const auto &store_entry : entries_) {
        size_t size = store_entry.new_chunk_infos_.size();
        std::vector<ChunkID> chunk_ids(size)...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `new_segment_id`

```

    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, new_segment_id: {}, deprecated_segment_ids: {}",
                      ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `new_segment_id_`

```
                       table_id_str_,
                       new_segment_id_,
                       fmt::join(deprecated_segment_ids_, " "));
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `new_table_name`

```
std::string RenameTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, old_table: {}, table_id: {}, new_table_name: ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `new_table_name_`

```
                       table_id_str_,
                       new_table_name_);
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `nullptr`

```

void AppendTxnStore::ClearData() { input_block_ = nullptr; }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## O

### `OptimizeIndexTxnStore`

```

std::string OptimizeIndexTxnStore::ToString() const {
    std::string result;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `old_table`

```
std::string RenameTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, old_table: {}, table_id: {}, new_table_name: ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `old_table_key_`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdRenameTableV2>(db_name_, db_id_str_, old_table_name_, table_id_str_, new_tabl...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `old_table_name_`

```
                       db_id_str_,
                       old_table_name_,
                       table_id_str_,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## P

### `PopulateIndex`

```

// It is not used as wal_entry_ is populated via PopulateIndex() for "create index"
std::shared_ptr<WalEntry> CreateIndexTxnStore::ToWalEntry(TxnTime...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `params`

```
    std::string result;
    size_t size = params_.size();
    std::vector<std::string> params(size);
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `params_`

```
    std::string result;
    size_t size = params_.size();
    std::vector<std::string> params(size);
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `populated`

```

// It is not used as wal_entry_ is populated via PopulateIndex() for "create index"
std::shared_ptr<WalEntry> CreateIndexTxnStore::ToWalEntry(TxnTime...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `push_back`

```
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdDummy>();
    wal_entry->cmds_.push_back(wal_command);
    return wal_entry;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## R

### `RenameTableTxnStore`

```

std::string RenameTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, old_table: {}, table_id: {}, new_table_name:...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `RestoreDatabaseTxnStore`

```

std::string RestoreDatabaseTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}", TransactionType2Str(type_), db_name_, d...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `RestoreTableTxnStore`

```

std::string RestoreTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}", TransactionType2S...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `RowCount`

```

// size_t AppendTxnStore::RowCount() const { return input_block_->row_count(); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `raw_params`

```
    }
    result = fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, index: {}, index_id: {}, raw_params: {{{}}}\n",
                ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `restore_table_cmd`

```
        // Create WalCmdRestoreTableSnapshot directly from the stored data
        WalCmdRestoreTableSnapshot restore_table_cmd(restore_table_txn_stor...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `restore_table_txn_store`

```
    std::vector<WalCmdRestoreTableSnapshot> restore_table_wal_cmds;
    for (const auto &restore_table_txn_store : restore_table_txn_stores_) {
      ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `restore_table_txn_stores_`

```
    std::vector<WalCmdRestoreTableSnapshot> restore_table_wal_cmds;
    for (const auto &restore_table_txn_store : restore_table_txn_stores_) {
      ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `restore_table_wal_cmds`

```
    wal_entry->commit_ts_ = commit_ts;
    std::vector<WalCmdRestoreTableSnapshot> restore_table_wal_cmds;
    for (const auto &restore_table_txn_stor...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `result`

```
std::string OptimizeIndexTxnStore::ToString() const {
    std::string result;
    for (const auto &store_entry : entries_) {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `return`

```

void BaseTxnStore::ClearData() { return; }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `row_count`

```

// size_t AppendTxnStore::RowCount() const { return input_block_->row_count(); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `row_count_`

```
//     size_t segment_count =
//         row_count_ % DEFAULT_SEGMENT_CAPACITY == 0 ? row_count_ / DEFAULT_SEGMENT_CAPACITY : row_count_ / DEFAULT_SEG...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `row_ids_`

```
                       table_id_,
                       row_ids_.size());
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `row_ranges_`

```
                       table_id_,
                       row_ranges_.size());
}
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `SegmentCount`

```

// size_t ImportTxnStore::SegmentCount() const {
//     size_t segment_count =
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `SegmentID`

```
    std::shared_ptr<WalCmdDumpIndexV2> dump_command{};
    for (const SegmentID &segment_id : segment_ids_) {
        for (size_t i = 0; i < index_nam...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `second`

```
            for (size_t i = 0; i < row_ranges_.size(); ++i) {
                total_row_count += row_ranges_[i].second;
            }
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `segment_count`

```
// size_t ImportTxnStore::SegmentCount() const {
//     size_t segment_count =
//         row_count_ % DEFAULT_SEGMENT_CAPACITY == 0 ? row_count_ / DE...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `segment_id`

```
        }
        result += fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, table_key: {}, index: {}, index_id: {}, segment_id: {},...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `segment_id_`

```
                              store_entry.index_id_str_,
                              store_entry.segment_id_,
                              fmt::joi...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `segment_ids_`

```
    std::shared_ptr<WalCmdDumpIndexV2> dump_command{};
    for (const SegmentID &segment_id : segment_ids_) {
        for (size_t i = 0; i < index_nam...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `segment_infos_`

```
                                                                                       table_def_,
                                                   ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<WalEntry> DummyTxnStore::ToWalEntry(TxnTimeStamp commit_ts) const {
    std::shared_ptr<WalEntry> wal_entry = std::make_shared<WalEnt...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `size`

```
    for (const auto &store_entry : entries_) {
        size_t size = store_entry.new_chunk_infos_.size();
        std::vector<ChunkID> chunk_ids(size)...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `size_t`

```
    for (const auto &store_entry : entries_) {
        size_t size = store_entry.new_chunk_infos_.size();
        std::vector<ChunkID> chunk_ids(size)...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `snapshot`

```
std::string CreateTableSnapshotTxnStore::ToString() const {
    return fmt::format("{}: database: {}, table: {}, snapshot: {}, max_commit_ts: {}",
   ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `snapshot_name_`

```
                       table_name_,
                       snapshot_name_,
                       max_commit_ts_);
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `static_pointer_cast`

```
        dump_command->dump_cause_ = DumpIndexCause::kOptimizeIndex;
        wal_entry->cmds_.push_back(static_pointer_cast<WalCmd>(dump_command));
   ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `store_entry`

```
    std::string result;
    for (const auto &store_entry : entries_) {
        size_t size = store_entry.new_chunk_infos_.size();
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `stored`

```
    for (const auto &restore_table_txn_store : restore_table_txn_stores_) {
        // Create WalCmdRestoreTableSnapshot directly from the stored data...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `string`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## T

### `ToString`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `ToWalEntry`

```

std::shared_ptr<WalEntry> DummyTxnStore::ToWalEntry(TxnTimeStamp commit_ts) const {
    std::shared_ptr<WalEntry> wal_entry = std::make_shared<WalEnt...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `TransactionType2Str`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `TxnTimeStamp`

```

std::shared_ptr<WalEntry> DummyTxnStore::ToWalEntry(TxnTimeStamp commit_ts) const {
    std::shared_ptr<WalEntry> wal_entry = std::make_shared<WalEnt...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `table`

```
std::string CreateTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table_id: {}", TransactionType2Str(type_), db...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `table_def_`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdCreateTableV2>(db_name_, db_id_str_, table_id_...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `table_id`

```
std::string CreateTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table_id: {}", TransactionType2Str(type_), db...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `table_id_`

```
std::string CreateTableTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table_id: {}", TransactionType2Str(type_), db...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `table_id_str_`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdCreateTableV2>(db_name_, db_id_str_, table_id_...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `table_key`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdDropTableV2>(db_name_, db_id_str_, table_name_, table_id_str_, create_ts_, ta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `table_key_`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdDropTableV2>(db_name_, db_id_str_, table_name_, table_id_str_, create_ts_, ta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `table_name_`

```
                       db_name_,
                       table_name_,
                       snapshot_name_,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `timestamp`

```

std::string CleanupTxnStore::ToString() const { return fmt::format("{}: timestamp: {}", TransactionType2Str(type_), timestamp_); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `timestamp_`

```

std::string CleanupTxnStore::ToString() const { return fmt::format("{}: timestamp: {}", TransactionType2Str(type_), timestamp_); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `total_row_count`

```
        } else {
            size_t total_row_count = 0;
            for (size_t i = 0; i < row_ranges_.size(); ++i) {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `type_`

```

std::string DummyTxnStore::ToString() const { return fmt::format("{}: dummy", TransactionType2Str(type_)); }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `types`

```
            input_block = std::make_shared<DataBlock>();
            input_block->Init(input_blocks_[0]->types(), total_row_count);
            for (s...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `UpdateTxnStore`

```

std::string UpdateTxnStore::ToString() const {
    return fmt::format("{}: database: {}, db_id: {}, table: {}, table_id: {}, appended: {}, deleted: {...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `used`

```

// It is not used as wal_entry_ is populated via PopulateIndex() for "create index"
std::shared_ptr<WalEntry> CreateIndexTxnStore::ToWalEntry(TxnTime...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `vector`

```
    wal_entry->commit_ts_ = commit_ts;
    std::vector<WalCmdRestoreTableSnapshot> restore_table_wal_cmds;
    for (const auto &restore_table_txn_stor...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `via`

```

// It is not used as wal_entry_ is populated via PopulateIndex() for "create index"
std::shared_ptr<WalEntry> CreateIndexTxnStore::ToWalEntry(TxnTime...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `void`

```

void BaseTxnStore::ClearData() { return; }

```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmd`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdDummy>();
    wal_entry->cmds_.push_back(wal_c...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdAddColumnsV2`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdAddColumnsV2>(db_name_, db_id_str_, table_name_, table_id_str_, column_idx_li...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdAlterIndexV2`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmdAlterIndexV2> alter_index_command =
        std::make_shared<WalCmdAlterIndexV2>(db_n...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdAppendV2`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdAppendV2>(db_name_, db_id_str_, table_name_, table_id_str_, row_ranges_, inpu...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdCheckpointV2`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdCheckpointV2>(max_commit_ts_);
    wal_entry->...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdCleanup`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdCleanup>(timestamp_);
    wal_entry->cmds_.pus...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdCompactV2`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmdCompactV2> wal_command = std::make_shared<WalCmdCompactV2>(db_name_,
                ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdCreateDatabaseV2`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdCreateDatabaseV2>(db_name_, db_id_str_, *comme...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdCreateIndexV2`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdCreateIndexV2>(db_name_, db_id_str_, table_name_, table_id_str_, index_id_str...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdCreateTableSnapshot`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdCreateTableSnapshot>(db_name_, table_name_, sn...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdCreateTableV2`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdCreateTableV2>(db_name_, db_id_str_, table_id_...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdDeleteV2`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdDeleteV2>(db_name_, db_id_str_, table_name_, t...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdDropColumnsV2`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdDropColumnsV2>(db_name_, db_id_str_, table_name_, table_id_str_, column_names...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdDropDatabaseV2`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdDropDatabaseV2>(db_name_, db_id_str_, create_t...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdDropIndexV2`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdDropIndexV2>(db_name_, db_id_str_, table_name_, table_id_str_, index_name_, i...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdDropTableV2`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdDropTableV2>(db_name_, db_id_str_, table_name_, table_id_str_, create_ts_, ta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdDummy`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdDummy>();
    wal_entry->cmds_.push_back(wal_c...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdDumpIndexV2`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmdDumpIndexV2> dump_command;
    for (const auto &store_entry : entries_) {
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdImportV2`

```
    for (size_t i = 0; i < segment_infos_.size(); ++i) {
        std::shared_ptr<WalCmdImportV2> wal_command =
            std::make_shared<WalCmdImpo...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdRenameTableV2`

```
    std::shared_ptr<WalCmd> wal_command =
        std::make_shared<WalCmdRenameTableV2>(db_name_, db_id_str_, old_table_name_, table_id_str_, new_tabl...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdRestoreDatabaseSnapshot`

```
    }
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdRestoreDatabaseSnapshot>(db_name_, db_id_str_, db_comment_, restore_table_wal_c...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalCmdRestoreTableSnapshot`

```

    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdRestoreTableSnapshot>(db_name_,
                                                    ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `WalEntry`

```

std::shared_ptr<WalEntry> DummyTxnStore::ToWalEntry(TxnTimeStamp commit_ts) const {
    std::shared_ptr<WalEntry> wal_entry = std::make_shared<WalEnt...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `wal_command`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command = std::make_shared<WalCmdDummy>();
    wal_entry->cmds_.push_back(wal_c...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `wal_command1`

```
    wal_entry->commit_ts_ = commit_ts;
    std::shared_ptr<WalCmd> wal_command1 = std::make_shared<WalCmdDeleteV2>(db_name_, db_id_str_, table_name_, ...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `wal_command2`

```
        }
        std::shared_ptr<WalCmd> wal_command2 =
            std::make_shared<WalCmdAppendV2>(db_name_, db_id_str_, table_name_, table_id_str_...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `wal_entry`

```
import :base_txn_store;
import :wal_entry;
import :data_block;
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `wal_entry_`

```

// It is not used as wal_entry_ is populated via PopulateIndex() for "create index"
std::shared_ptr<WalEntry> CreateIndexTxnStore::ToWalEntry(TxnTime...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_txn_store_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
