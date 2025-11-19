# Keywords Index: wal_entry_ut.cpp

**Source:** `src/unit_test/storage/wal/wal_entry_ut.cpp`
**Total Keywords:** 338

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `AppendValue`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block->AppendValue(0, Value::MakeBool(i % 2 == 0));
            data_block->AppendVa...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `actual_row_count_`

```
    segment_info.column_count_ = column_count;
    segment_info.actual_row_count_ = segment_info.row_count_ = row_count;
    segment_info.row_capacity...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `actual_size`

```
        entry->WriteAdv(ptr);
        i32 actual_size = ptr - buf.data();
        EXPECT_EQ(actual_size, expect_size);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `app`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `auto`

```
            constraints.insert(ConstraintType::kNotNull);
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, s...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `BaseTest`

```

class WalEntryTest : public BaseTest {};

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `BaseTestNoParam`

```
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(BaseTestNoParam::NEW_CONFIG_PATH);
    infinity::InfinityContext::instance()....
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `base_name`

```
        info.chunk_id_ = 2;
        info.base_name_ = "base_name";
        info.base_rowid_ = RowID(0, 0);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `base_name_`

```
        info.chunk_id_ = 2;
        info.base_name_ = "base_name";
        info.base_rowid_ = RowID(0, 0);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `base_rowid_`

```
        info.base_name_ = "base_name";
        info.base_rowid_ = RowID(0, 0);
        info.row_count_ = 4;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_context;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `big_int_col`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kBigInt)),...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `binary`

```

        auto ofs = std::ofstream(wal_file_path, std::ios::app | std::ios::binary);
        if (!ofs.is_open()) {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `block_id_`

```
        WalBlockInfo block_info;
        block_info.block_id_ = 0;
        block_info.row_count_ = row_count;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `block_info`

```
    segment_info.row_capacity_ = row_count * 2;
    std::vector<WalBlockInfo> block_infos_;
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `block_infos_`

```
    segment_info.row_capacity_ = row_count * 2;
    std::vector<WalBlockInfo> block_infos_;
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `boolean_col`

```
        auto column_def3 =
            std::make_shared<ColumnDef>(3 /*column_id*/, std::make_shared<DataType>(LogicalType::kBoolean), "boolean_col", ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `break`

```
            if (wal_entry == nullptr) {
                break;
            }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `buf`

```
        i32 expect_size = entry->GetSizeInBytes();
        std::vector<char> buf(expect_size);
        char *ptr = buf.data();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `buf_beg`

```
    std::vector<char> buf(exp_size, char(0));
    char *buf_beg = buf.data();
    char *ptr = buf_beg;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## C

### `CMD`

```
            //            for (const auto &cmd : wal_entry->cmds_) {
            //                Println("  WAL CMD: ", WalCmd::WalCommandTypeToStri...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `COMMIT`

```
            }
            //            Println("WAL ENTRY COMMIT TS:", std::to_string(wal_entry->commit_ts_));
            //            for (const a...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Catalog`

```
                //                Println("Checkpoint Max Commit Ts: {}", std::to_string(max_commit_ts));
                //                Println("C...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Checkpoint`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCheckpointV2>(int64_t(123)));
        entry->...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ChunkID`

```
        std::vector<WalChunkIndexInfo> chunk_infos{info};
        std::vector<ChunkID> deprecate_ids{0, 1};
        entry->cmds_.push_back(
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ColumnDef`

```
    // Define columns
    std::vector<std::shared_ptr<ColumnDef>> columns;
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ColumnID`

```
                                                                     std::move(column_names),
                                                        ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Commit`

```

                //                Println("Checkpoint Max Commit Ts: {}", std::to_string(max_commit_ts));
                //                Println("...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ConstraintType`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `cases`

```
TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `catalog`

```
    std::string wal_file_path = std::string(GetFullWalDir()) + "/wal.log";
    std::string ckp_file_path = "catalog";
    std::string ckp_file_name = ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `catalog_path`

```
                //                Println("Checkpoint Max Commit Ts: {}", std::to_string(max_commit_ts));
                //                Println("C...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `char`

```
        i32 expect_size = entry->GetSizeInBytes();
        std::vector<char> buf(expect_size);
        char *ptr = buf.data();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `checkpoint_cmd`

```
            }
            WalCmdCheckpointV2 *checkpoint_cmd = nullptr;
            if (!wal_entry->IsCheckPoint(checkpoint_cmd)) {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `chunk_id_`

```
        WalChunkIndexInfo info;
        info.chunk_id_ = 2;
        info.base_name_ = "base_name";
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `chunk_infos`

```
        info.deprecate_ts_ = 0;
        std::vector<WalChunkIndexInfo> chunk_infos{info};
        std::vector<ChunkID> deprecate_ids{0, 1};
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ckp_file_name`

```

void MockWalFile(const std::string &wal_file_path, const std::string &ckp_file_path, const std::string &ckp_file_name) {
    for (int commit_ts = 0; ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ckp_file_path`

```

void MockWalFile(const std::string &wal_file_path, const std::string &ckp_file_path, const std::string &ckp_file_name) {
    for (int commit_ts = 0; ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `class`

```

class WalEntryTest : public BaseTest {};

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `close`

```
        ofs.flush();
        ofs.close();
    }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `cmd`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `cmds_`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `col1`

```
                                         "idx1_tbl1",
                                         std::vector<std::string>{"col1", "col2"},
             ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `col2`

```
                                         "idx1_tbl1",
                                         std::vector<std::string>{"col1", "col2"},
             ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column`

```
import internal_types;
import column_def;
import statement_common;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_count`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_count_`

```
    segment_info.segment_id_ = 0;
    segment_info.column_count_ = column_count;
    segment_info.actual_row_count_ = segment_info.row_count_ = row_co...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_def`

```
import internal_types;
import column_def;
import statement_common;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_def3`

```

        auto column_def3 =
            std::make_shared<ColumnDef>(3 /*column_id*/, std::make_shared<DataType>(LogicalType::kBoolean), "boolean_col",...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_def4`

```
        auto embedding_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 16);
        auto column_def4 = std::make_shared<ColumnDef>(4 /*colum...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_def_ptr`

```
            constraints.insert(ConstraintType::kNotNull);
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, s...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_defs`

```
        std::vector<u32> column_idx_list;
        std::vector<std::shared_ptr<ColumnDef>> column_defs;
        std::set<ConstraintType> constraints;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_id`

```
    {
        i64 column_id = 0;
        {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_idx_list`

```
    {
        std::vector<u32> column_idx_list;
        std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_key1`

```
        std::vector<std::string> column_keys;
        column_keys.push_back("column_key1");
        column_keys.push_back("column_key2");
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_key2`

```
        column_keys.push_back("column_key1");
        column_keys.push_back("column_key2");
        entry->cmds_.push_back(std::make_shared<WalCmdDrop...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_keys`

```
        column_names.push_back("embedding_col");
        std::vector<std::string> column_keys;
        column_keys.push_back("column_key1");
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_names`

```
    {
        std::vector<std::string> column_names;
        column_names.push_back("boolean_col");
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `column_types`

```
        auto data_block = DataBlock::Make();
        std::vector<std::shared_ptr<DataType>> column_types;
        column_types.emplace_back(std::make_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `columns`

```
std::shared_ptr<TableDef> MockTableDesc2() {
    // Define columns
    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `comment`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `commit`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `commit_ts`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `commit_ts_`

```
                                                                data_block));
        entry->commit_ts_ = commit_ts;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `config_path`

```
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(BaseTestNoParam::NEW_CONFIG_PATH);
    infinity::InfinityContext::instance()....
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `const`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `constraints`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `cout`

```

void Println(const std::string &message1, const std::string &message2) { std::cout << message1 << message2 << std::endl; }

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `create_directories`

```
    RemoveDbDirs();
    std::filesystem::create_directories(GetFullWalDir());
    std::string wal_file_path = std::string(GetFullWalDir()) + "/wal.log...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
    for (int commit_ts = 0; commit_ts < 3; ++commit_ts) {
        size_t row_count = DEFAULT_VECTOR_SIZE;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `DataBlock`

```

        auto data_block = DataBlock::Make();
        std::vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `DataType`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt))...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Define`

```
std::shared_ptr<TableDef> MockTableDesc2() {
    // Define columns
    std::vector<std::shared_ptr<ColumnDef>> columns;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Destroy`

```
TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `data`

```
import :value;
import :data_block;
import :default_values;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `data_block`

```
import :value;
import :data_block;
import :default_values;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import embedding_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `db1`

```
        RowID start_row(0, 0);
        entry->cmds_.push_back(std::make_shared<WalCmdAppendV2>("db1",
                                                ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `default2`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `default2_comment`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `default_db`

```

    return std::make_shared<TableDef>(std::make_shared<std::string>("default_db"),
                                      std::make_shared<std::string...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `default_values`

```
import :data_block;
import :default_values;
import :index_base;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `delete`

```
        for (auto parameter : parameters) {
            delete parameter;
        }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `deprecate_ids`

```
        std::vector<WalChunkIndexInfo> chunk_infos{info};
        std::vector<ChunkID> deprecate_ids{0, 1};
        entry->cmds_.push_back(
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `deprecate_ts_`

```
        info.row_count_ = 4;
        info.deprecate_ts_ = 0;
        std::vector<WalChunkIndexInfo> chunk_infos{info};
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `deprecated_segment_ids`

```
        std::vector<WalSegmentInfo> new_segment_infos(3, MakeSegmentInfo(1, 0, 2));
        std::vector<SegmentID> deprecated_segment_ids{0, 1, 2};
  ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `dirty`

```
TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `double_col`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kDouble)),...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## E

### `ENTRY`

```
            }
            //            Println("WAL ENTRY COMMIT TS:", std::to_string(wal_entry->commit_ts_));
            //            for (const a...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `EXPECT_EQ`

```
        i32 actual_size = ptr - buf.data();
        EXPECT_EQ(actual_size, expect_size);

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `EXPECT_NE`

```
    std::shared_ptr<WalEntry> entry2 = WalEntry::ReadAdv(ptr_r, exp_size);
    EXPECT_NE(entry2, nullptr);
    EXPECT_EQ(*entry == *entry2, true);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Earlier`

```
TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `EmbeddingDataType`

```
            std::make_shared<ColumnDef>(3 /*column_id*/, std::make_shared<DataType>(LogicalType::kBoolean), "boolean_col", constraints);
        auto ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `EmbeddingInfo`

```
            std::make_shared<ColumnDef>(3 /*column_id*/, std::make_shared<DataType>(LogicalType::kBoolean), "boolean_col", constraints);
        auto ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `else`

```
                replay_entries.push_back(wal_entry);
            } else {
                max_commit_ts = checkpoint_cmd->max_commit_ts_;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `embedding_col`

```
                                                       std::make_shared<DataType>(LogicalType::kEmbedding, embedding_info),
                          ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `embedding_info`

```
import data_type;
import embedding_info;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `emplace_back`

```
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt)), "tiny_int_col", constraints);
  ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `endl`

```

void Println(const std::string &message1, const std::string &message2) { std::cout << message1 << message2 << std::endl; }

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `entries`

```

    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `entry`

```

module infinity_core:ut.wal_entry;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `entry2`

```
    const char *ptr_r = buf_beg;
    std::shared_ptr<WalEntry> entry2 = WalEntry::ReadAdv(ptr_r, exp_size);
    EXPECT_NE(entry2, nullptr);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `exp_size`

```

    i32 exp_size = entry->GetSizeInBytes();
    std::vector<char> buf(exp_size, char(0));
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `expect_size`

```

        i32 expect_size = entry->GetSizeInBytes();
        std::vector<char> buf(expect_size);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## F

### `Failed`

```
        if (!ofs.is_open()) {
            UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_file_path));
        }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Finalize`

```
        }
        data_block->Finalize();

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `filesystem`

```
    RemoveDbDirs();
    std::filesystem::create_directories(GetFullWalDir());
    std::string wal_file_path = std::string(GetFullWalDir()) + "/wal.log...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `find`

```

        // phase 1: find the max commit ts and catalog path
        while (iterator->HasNext()) {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `first`

```
TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `flush`

```
        ofs.write(buf.data(), ptr - buf.data());
        ofs.flush();
        ofs.close();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `fmt`

```
        if (!ofs.is_open()) {
            UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_file_path));
        }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `format`

```
        if (!ofs.is_open()) {
            UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_file_path));
        }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `full`

```
    std::string ckp_file_path = "catalog";
    std::string ckp_file_name = std::string("META_123.full.json");
    MockWalFile(wal_file_path, ckp_file_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## G

### `GetFullWalDir`

```
    RemoveDbDirs();
    std::filesystem::create_directories(GetFullWalDir());
    std::string wal_file_path = std::string(GetFullWalDir()) + "/wal.log...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `GetSizeInBytes`

```

        i32 expect_size = entry->GetSizeInBytes();
        std::vector<char> buf(expect_size);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `GetType`

```
            //            for (const auto &cmd : wal_entry->cmds_) {
            //                Println("  WAL CMD: ", WalCmd::WalCommandTypeToStri...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `get`

```
        auto wal_entry = iterator1.Next();
        if (wal_entry.get() == nullptr) {
            break;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import logical_type;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## H

### `HasNext`

```

        while (iterator1->HasNext()) {
            auto wal_entry = iterator1->Next();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `IndexIVF`

```
        std::shared_ptr<std::string> index_name = std::make_shared<std::string>("idx1");
        auto index_base = IndexIVF::Make(index_name,
        ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `InfinityContext`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instance().UnInit();
    RemoveDbDirs();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Init`

```
        column_types.emplace_back(std::make_shared<DataType>(LogicalType::kTinyInt));
        data_block->Init(column_types);
        for (size_t i = ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `InitParameter`

```
    {
        std::vector<InitParameter *> parameters = {new InitParameter("metric", "ip")};
        std::shared_ptr<std::string> index_name = std::ma...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `InitPhase1`

```
    auto config_path = std::make_shared<std::string>(BaseTestNoParam::NEW_CONFIG_PATH);
    infinity::InfinityContext::instance().InitPhase1(config_pa...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `InitPhase2`

```
    infinity::InfinityContext::instance().InitPhase1(config_path);
    infinity::InfinityContext::instance().InitPhase2();
    std::shared_ptr<WalEntr...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `IsCheckPoint`

```
            WalCmdCheckpointV2 *checkpoint_cmd = nullptr;
            if (!wal_entry->IsCheckPoint(checkpoint_cmd)) {
                replay_entries.p...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `i32`

```

        i32 expect_size = entry->GetSizeInBytes();
        std::vector<char> buf(expect_size);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `i64`

```
    {
        i64 column_id = 0;
        {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ids`

```
        std::vector<WalSegmentInfo> new_segment_infos(3, MakeSegmentInfo(1, 0, 2));
        std::vector<SegmentID> deprecated_segment_ids{0, 1, 2};
  ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `idx1`

```
        std::vector<InitParameter *> parameters = {new InitParameter("metric", "ip")};
        std::shared_ptr<std::string> index_name = std::make_sha...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `idx1_tbl1`

```
                                         std::make_shared<std::string>("test comment"),
                                         "idx1_tbl1",
        ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_context;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `index_base`

```
import :default_values;
import :index_base;
import :index_ivf;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `index_ivf`

```
import :index_base;
import :index_ivf;
import :status;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `index_key`

```
    }
    entry->cmds_.push_back(std::make_shared<WalCmdDropIndexV2>("db1", "1", "tbl1", "2", "idx1", "3", 1, "index_key"));
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `index_name`

```
        std::vector<InitParameter *> parameters = {new InitParameter("metric", "ip")};
        std::shared_ptr<std::string> index_name = std::make_sha...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.wal_entry;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `infinity_context`

```
import :ut.base_test;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.wal_entry;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `info`

```
import data_type;
import embedding_info;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `insert`

```
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
            constraints.insert(ConstraintTy...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `instance`

```
TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;
import column_def;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `int64_t`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCheckpointV2>(int64_t(123)));
        entry->...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import column_def;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ios`

```

        auto ofs = std::ofstream(wal_file_path, std::ios::app | std::ios::binary);
        if (!ofs.is_open()) {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `is_open`

```
        auto ofs = std::ofstream(wal_file_path, std::ios::app | std::ios::binary);
        if (!ofs.is_open()) {
            UnrecoverableError(fmt::f...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `iterator`

```
    {
        auto iterator1 = WalEntryIterator::Make(wal_file_path, true);

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `iterator1`

```
    {
        auto iterator1 = WalEntryIterator::Make(wal_file_path, true);

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## J

### `json`

```
    std::string ckp_file_path = "catalog";
    std::string ckp_file_name = std::string("META_123.full.json");
    MockWalFile(wal_file_path, ckp_file_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `LogicalType`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt))...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `leave`

```
TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instanc...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `log`

```
import third_party;
import :logger;
import :table_def;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :table_def;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `logical_type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## M

### `META_123`

```
    std::string ckp_file_path = "catalog";
    std::string ckp_file_name = std::string("META_123.full.json");
    MockWalFile(wal_file_path, ckp_file_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Make`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `MakeBool`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block->AppendValue(0, Value::MakeBool(i % 2 == 0));
            data_block->AppendVa...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `MakeSegmentInfo`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `MakeTinyInt`

```
            data_block->AppendValue(0, Value::MakeBool(i % 2 == 0));
            data_block->AppendValue(1, Value::MakeTinyInt(static_cast<i8>(i)));
 ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Max`

```

                //                Println("Checkpoint Max Commit Ts: {}", std::to_string(max_commit_ts));
                //                Println("...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `MockTableDesc2`

```

std::shared_ptr<TableDef> MockTableDesc2() {
    // Define columns
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `MockWalFile`

```

void MockWalFile(const std::string &wal_file_path, const std::string &ckp_file_path, const std::string &ckp_file_name) {
    for (int commit_ts = 0; ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `make_shared`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt))...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `max`

```
    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    TxnTimeStamp max_commit_ts = 0;
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `max_commit_ts`

```
    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    TxnTimeStamp max_commit_ts = 0;
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `max_commit_ts_`

```
            } else {
                max_commit_ts = checkpoint_cmd->max_commit_ts_;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `message1`

```

void Println(const std::string &message1, const std::string &message2) { std::cout << message1 << message2 << std::endl; }

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `message2`

```

void Println(const std::string &message1, const std::string &message2) { std::cout << message1 << message2 << std::endl; }

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `metric`

```
    {
        std::vector<InitParameter *> parameters = {new InitParameter("metric", "ip")};
        std::shared_ptr<std::string> index_name = std::ma...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `move`

```
        outline_info.resize(column_count);
        block_info.outline_infos_ = std::move(outline_info);
    }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(BaseTestNoParam::NEW_CONFIG_PATH);
    infinity::InfinityContext::instance()....
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Next`

```

        while (iterator1->HasNext()) {
            auto wal_entry = iterator1->Next();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `names`

```

using namespace infinity;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `new`

```
        auto entry = std::make_shared<WalEntry>();
        std::vector<WalSegmentInfo> new_segment_infos(3, MakeSegmentInfo(1, 0, 2));
        std::ve...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `new_segment_infos`

```
        auto entry = std::make_shared<WalEntry>();
        std::vector<WalSegmentInfo> new_segment_infos(3, MakeSegmentInfo(1, 0, 2));
        std::ve...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `nullptr`

```
    std::shared_ptr<WalEntry> entry2 = WalEntry::ReadAdv(ptr_r, exp_size);
    EXPECT_NE(entry2, nullptr);
    EXPECT_EQ(*entry == *entry2, true);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ofs`

```

        auto ofs = std::ofstream(wal_file_path, std::ios::app | std::ios::binary);
        if (!ofs.is_open()) {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ofstream`

```

        auto ofs = std::ofstream(wal_file_path, std::ios::app | std::ios::binary);
        if (!ofs.is_open()) {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `old_table_key`

```
    {
        entry->cmds_.push_back(std::make_shared<WalCmdRenameTableV2>("db1", "1", "tbl1", "2", "tbl2", "old_table_key"));
    }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `open`

```
        auto ofs = std::ofstream(wal_file_path, std::ios::app | std::ios::binary);
        if (!ofs.is_open()) {
            UnrecoverableError(fmt::f...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `outline_info`

```
        block_info.row_capacity_ = row_count;
        std::vector<std::pair<u32, u64>> outline_info;
        outline_info.resize(column_count);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `outline_infos_`

```
        outline_info.resize(column_count);
        block_info.outline_infos_ = std::move(outline_info);
    }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## P

### `Path`

```
                //                Println("Checkpoint Max Commit Ts: {}", std::to_string(max_commit_ts));
                //                Println("C...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Println`

```

void Println(const std::string &message1, const std::string &message2) { std::cout << message1 << message2 << std::endl; }

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `pair`

```
        block_info.row_capacity_ = row_count;
        std::vector<std::pair<u32, u64>> outline_info;
        outline_info.resize(column_count);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `parameter`

```
    {
        std::vector<InitParameter *> parameters = {new InitParameter("metric", "ip")};
        std::shared_ptr<std::string> index_name = std::ma...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `parameters`

```
    {
        std::vector<InitParameter *> parameters = {new InitParameter("metric", "ip")};
        std::shared_ptr<std::string> index_name = std::ma...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `path`

```

void MockWalFile(const std::string &wal_file_path, const std::string &ckp_file_path, const std::string &ckp_file_name) {
    for (int commit_ts = 0; ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `phase`

```

        // phase 1: find the max commit ts and catalog path
        while (iterator->HasNext()) {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ptr`

```

std::shared_ptr<TableDef> MockTableDesc2() {
    // Define columns
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ptr_r`

```

    const char *ptr_r = buf_beg;
    std::shared_ptr<WalEntry> entry2 = WalEntry::ReadAdv(ptr_r, exp_size);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `public`

```

class WalEntryTest : public BaseTest {};

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `push_back`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## R

### `ReadAdv`

```
    const char *ptr_r = buf_beg;
    std::shared_ptr<WalEntry> entry2 = WalEntry::ReadAdv(ptr_r, exp_size);
    EXPECT_NE(entry2, nullptr);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `ReadWriteV2`

```

TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `RemoveDbDirs`

```
    infinity::InfinityContext::instance().UnInit();
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(BaseTestNoParam::NEW_CONF...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `RowID`

```

        RowID start_row(0, 0);
        entry->cmds_.push_back(std::make_shared<WalCmdAppendV2>("db1",
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `replay`

```

    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `replay_entries`

```

    std::vector<std::shared_ptr<WalEntry>> replay_entries;
    TxnTimeStamp max_commit_ts = 0;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `resize`

```
        std::vector<std::pair<u32, u64>> outline_info;
        outline_info.resize(column_count);
        block_info.outline_infos_ = std::move(outlin...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `return`

```

    return std::make_shared<TableDef>(std::make_shared<std::string>("default_db"),
                                      std::make_shared<std::string...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `row_capacity_`

```
    segment_info.actual_row_count_ = segment_info.row_count_ = row_count;
    segment_info.row_capacity_ = row_count * 2;
    std::vector<WalBlockInfo...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `row_count`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `row_count_`

```
    segment_info.column_count_ = column_count;
    segment_info.actual_row_count_ = segment_info.row_count_ = row_count;
    segment_info.row_capacity...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `row_ids`

```
    {
        std::vector<RowID> row_ids = {RowID(1, 3)};
        entry->cmds_.push_back(std::make_shared<WalCmdDeleteV2>("db1", "1", "tbl1", "2", row...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `row_ranges`

```
        data_block->Finalize();
        std::vector<std::pair<RowID, u64>> row_ranges = {{RowID(0, 0), row_count}};
        entry->cmds_.push_back(std...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `SegmentID`

```
        std::vector<WalSegmentInfo> new_segment_infos(3, MakeSegmentInfo(1, 0, 2));
        std::vector<SegmentID> deprecated_segment_ids{0, 1, 2};
  ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Start`

```
    // phase 3: replay the entries
    //    Println("Start to replay the entries", "");
    //    for (const auto &entry : replay_entries) {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `segment_id`

```
    WalSegmentInfo segment_info;
    segment_info.segment_id_ = 0;
    segment_info.column_count_ = column_count;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `segment_id_`

```
    WalSegmentInfo segment_info;
    segment_info.segment_id_ = 0;
    segment_info.column_count_ = column_count;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `segment_info`

```
WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
    segment_info.segm...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `set`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<TableDef> MockTableDesc2() {
    // Define columns
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `size`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `size_t`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `start_row`

```

        RowID start_row(0, 0);
        entry->cmds_.push_back(std::make_shared<WalCmdAppendV2>("db1",
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `statement_common`

```
import column_def;
import statement_common;
import data_type;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `static_cast`

```
            data_block->AppendValue(0, Value::MakeBool(i % 2 == 0));
            data_block->AppendValue(1, Value::MakeTinyInt(static_cast<i8>(i)));
 ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `status`

```
import :index_ivf;
import :status;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `std`

```

std::shared_ptr<TableDef> MockTableDesc2() {
    // Define columns
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `string`

```

    return std::make_shared<TableDef>(std::make_shared<std::string>("default_db"),
                                      std::make_shared<std::string...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(WalEntryTest, ReadWriteV2) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `TableDef`

```

std::shared_ptr<TableDef> MockTableDesc2() {
    // Define columns
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `TxnTimeStamp`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `table_def`

```
import :logger;
import :table_def;
import :wal_entry;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `table_key`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdDropTableV2>("db1", "2", "tbl1", "1", 1, "tab...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `tbl1`

```
    return std::make_shared<TableDef>(std::make_shared<std::string>("default_db"),
                                      std::make_shared<std::string>...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `tbl2`

```
    {
        entry->cmds_.push_back(std::make_shared<WalCmdRenameTableV2>("db1", "1", "tbl1", "2", "tbl2", "old_table_key"));
    }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :logger;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `tiny_int_col`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt))...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `to_string`

```
            }
            //            Println("WAL ENTRY COMMIT TS:", std::to_string(wal_entry->commit_ts_));
            //            for (const a...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `true`

```
    EXPECT_NE(entry2, nullptr);
    EXPECT_EQ(*entry == *entry2, true);
    EXPECT_EQ(ptr_r - buf_beg, exp_size);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## U

### `UnInit`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::InfinityContext::instance().UnInit();
    RemoveDbDirs();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `UnrecoverableError`

```
        if (!ofs.is_open()) {
            UnrecoverableError(fmt::format("Failed to open wal file: {}", wal_file_path));
        }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `u32`

```
        block_info.row_capacity_ = row_count;
        std::vector<std::pair<u32, u64>> outline_info;
        outline_info.resize(column_count);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `u64`

```
        block_info.row_capacity_ = row_count;
        std::vector<std::pair<u32, u64>> outline_info;
        outline_info.resize(column_count);
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## V

### `Value`

```
        for (size_t i = 0; i < row_count; ++i) {
            data_block->AppendValue(0, Value::MakeBool(i % 2 == 0));
            data_block->AppendVa...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `value`

```
import :wal_entry;
import :value;
import :data_block;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `vector`

```
    // Define columns
    std::vector<std::shared_ptr<ColumnDef>> columns;
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `void`

```

void MockWalFile(const std::string &wal_file_path, const std::string &ckp_file_path, const std::string &ckp_file_name) {
    for (int commit_ts = 0; ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## W

### `WAL`

```
            }
            //            Println("WAL ENTRY COMMIT TS:", std::to_string(wal_entry->commit_ts_));
            //            for (const a...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalBlockInfo`

```
    segment_info.row_capacity_ = row_count * 2;
    std::vector<WalBlockInfo> block_infos_;
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalChunkIndexInfo`

```
    {
        WalChunkIndexInfo info;
        info.chunk_id_ = 2;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmd`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdAddColumnsV2`

```
        entry->cmds_.push_back(
            std::make_shared<WalCmdAddColumnsV2>("db1", "1", "tbl1", "2", std::move(column_idx_list), std::move(column...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdAppendV2`

```
        RowID start_row(0, 0);
        entry->cmds_.push_back(std::make_shared<WalCmdAppendV2>("db1",
                                                ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdCheckpointV2`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCheckpointV2>(int64_t(123)));
        entry->...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdCompactV2`

```
        entry->cmds_.push_back(
            std::make_shared<WalCmdCompactV2>("db1", "2", "tbl1", "1", names, ids, std::move(new_segment_infos), std::...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdCreateDatabaseV2`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdCreateIndexV2`

```
        }
        entry->cmds_.push_back(std::make_shared<WalCmdCreateIndexV2>("db1", "1", "tbl1", "2", "3", index_base, "table_key"));
    }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdCreateTableV2`

```
        entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("default2", "1", "default2_comment"));
        entry->cmds_.push_back(std::mak...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdDeleteV2`

```
        std::vector<RowID> row_ids = {RowID(1, 3)};
        entry->cmds_.push_back(std::make_shared<WalCmdDeleteV2>("db1", "1", "tbl1", "2", row_ids))...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdDropColumnsV2`

```
        column_keys.push_back("column_key2");
        entry->cmds_.push_back(std::make_shared<WalCmdDropColumnsV2>("db1",
                            ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdDropDatabaseV2`

```
    entry->cmds_.push_back(std::make_shared<WalCmdCreateDatabaseV2>("db1", "1", "default2_comment"));
    entry->cmds_.push_back(std::make_shared<WalC...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdDropIndexV2`

```
    }
    entry->cmds_.push_back(std::make_shared<WalCmdDropIndexV2>("db1", "1", "tbl1", "2", "idx1", "3", 1, "index_key"));
    {
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdDropTableV2`

```
        auto entry = std::make_shared<WalEntry>();
        entry->cmds_.push_back(std::make_shared<WalCmdDropTableV2>("db1", "2", "tbl1", "1", 1, "tab...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdDumpIndexV2`

```
        entry->cmds_.push_back(
            std::make_shared<WalCmdDumpIndexV2>("db1", "1", "tbl1", "2", "idx1", "3", 0 /*segment_id*/, chunk_infos, d...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdImportV2`

```
        WalSegmentInfo segment_info = MakeSegmentInfo(row_count, commit_ts, 2);
        entry->cmds_.push_back(std::make_shared<WalCmdImportV2>("defau...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCmdRenameTableV2`

```
    {
        entry->cmds_.push_back(std::make_shared<WalCmdRenameTableV2>("db1", "1", "tbl1", "2", "tbl2", "old_table_key"));
    }
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalCommandTypeToString`

```
            //            for (const auto &cmd : wal_entry->cmds_) {
            //                Println("  WAL CMD: ", WalCmd::WalCommandTypeToStri...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalEntry`

```

class WalEntryTest : public BaseTest {};

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalEntryIterator`

```

TEST_F(WalEntryTest, WalEntryIterator) {
    using namespace infinity;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalEntryTest`

```

class WalEntryTest : public BaseTest {};

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalListIterator`

```

TEST_F(WalEntryTest, WalListIterator) {
    using namespace infinity;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WalSegmentInfo`

```

WalSegmentInfo MakeSegmentInfo(size_t row_count, TxnTimeStamp commit_ts, size_t column_count) {
    WalSegmentInfo segment_info;
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `WriteAdv`

```
        char *ptr = buf.data();
        entry->WriteAdv(ptr);
        i32 actual_size = ptr - buf.data();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `wal`

```

module infinity_core:ut.wal_entry;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `wal2`

```
    std::string wal_file_path1 = std::string(GetFullWalDir()) + "/wal.log";
    std::string wal_file_path2 = std::string(GetFullWalDir()) + "/wal2.log...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `wal_entry`

```

module infinity_core:ut.wal_entry;

```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `wal_file_path`

```

void MockWalFile(const std::string &wal_file_path, const std::string &ckp_file_path, const std::string &ckp_file_name) {
    for (int commit_ts = 0; ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `wal_file_path1`

```
    std::filesystem::create_directories(GetFullWalDir());
    std::string wal_file_path1 = std::string(GetFullWalDir()) + "/wal.log";
    std::string ...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `wal_file_path2`

```
    std::string wal_file_path1 = std::string(GetFullWalDir()) + "/wal.log";
    std::string wal_file_path2 = std::string(GetFullWalDir()) + "/wal2.log...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `while`

```

        while (iterator1->HasNext()) {
            auto wal_entry = iterator1->Next();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `write`

```
        }
        ofs.write(buf.data(), ptr - buf.data());
        ofs.flush();
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_entry_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
