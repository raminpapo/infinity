# Keywords Index: import_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/import_ut.cpp`
**Total Keywords:** 385

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Add`

```

        auto *txn_add_column = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        // Add two co...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def3);
        status = txn_add_column->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok(...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Append`

```
            for (u32 i = 0; i < block_row_cnt; i += 2) {
                col.AppendValue(v1);
                col.AppendValue(v2);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `AppendValue`

```
            for (u32 i = 0; i < block_row_cnt; i += 2) {
                col.AppendValue(v1);
                col.AppendValue(v2);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `abc`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `add`

```

        auto *txn_add_column = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        // Add two co...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `append`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `append2`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append2"), TransactionType::kAppend);
        auto input_block = make_i...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `append_to_col`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnImport : public BaseTestParamStr {};

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `BlockID`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `BlockMeta`

```

        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `BlockOffset`

```

            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `BufferObj`

```

            BufferObj *buffer_obj = nullptr;
            status = chunk_index_meta.GetIndexBuffer(buffer_obj);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `base_row_id_`

```
                EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt * 2);
                EXPECT_EQ(chunk_info->base_row_id_, RowID(segment_id, 0));
       ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `block`

```
import :index_full_text;
import :data_block;
import :column_vector;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `block_id`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `block_ids`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `block_ids_ptr`

```
            SegmentMeta segment_meta(0, *table_meta);
            auto [block_ids_ptr, status] = segment_meta.GetBlockIDs1();
            EXPECT_TRUE(...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `block_offset_end`

```

            size_t row_count = state.block_offset_end();
            {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `blocks`

```

    // Import two segments, each segments contains two blocks
    for (size_t i = 0; i < 2; ++i) {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `bool`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :segment_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Check`

```
        EXPECT_TRUE(status.ok());
        CheckFilePaths(delete_file_paths, exist_file_paths);
    }
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `CheckFilePaths`

```
        EXPECT_TRUE(status.ok());
        CheckFilePaths(delete_file_paths, exist_file_paths);
    }
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `CheckTable`

```

    auto CheckTable = [&](const std::vector<SegmentID> &segment_ids) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ChunkID`

```
            {
                std::vector<ChunkID> *chunk_ids = nullptr;
                std::tie(chunk_ids, status) = segment_index_meta.GetChunkIDs1...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
            ChunkID chunk_id = 0;
            ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
            {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
            {
                ChunkIndexMetaInfo *chunk_info = nullptr;
                Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ColumnID`

```

    auto CheckTable = [&](std::vector<ColumnID> column_idxes) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check table"...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ColumnMeta`

```
                size_t column_idx = 0;
                ColumnMeta column_meta(column_idx, block_meta);
                ColumnVector col;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ColumnVector`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ColumnVectorMode`

```

                Status status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `CommitTS`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Compact`

```

    auto PrepareForCompact = [&] {
        {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ConstantExpr`

```
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
    std::shared_ptr<C...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `CreateIndex`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("create index {}", *index_base->index_name_)),
                   ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check`

```

        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check_block`

```

        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check_index`

```
    }
    auto check_index = [&](const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check index...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check_no_data`

```
    };
    auto check_no_data = [&](TableMeta &table_meta, NewTxn *txn) {
        auto [segment_ids_ptr, seg_status] = table_meta.GetSegmentIDs1();
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check_no_index`

```
    };
    auto check_no_index = [&](TableMeta &table_meta, NewTxn *txn, const std::vector<SegmentID> &segment_ids) {
        auto [segment_ids_ptr, s...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check_segment`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check_table`

```
    };
    auto check_table_2segments = [&](TableMeta &table_meta, NewTxn *txn) {
        auto [segment_ids, seg_status] = table_meta.GetSegmentIDs1()...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check_table_1segment`

```
    };
    auto check_table_1segment = [&](TableMeta &table_meta, NewTxn *txn) {
        auto [segment_ids, seg_status] = table_meta.GetSegmentIDs1();
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `check_table_2segments`

```
    };
    auto check_table_2segments = [&](TableMeta &table_meta, NewTxn *txn) {
        auto [segment_ids, seg_status] = table_meta.GetSegmentIDs1()...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `chunk_id`

```
            {
                std::vector<ChunkID> *chunk_ids = nullptr;
                std::tie(chunk_ids, status) = segment_index_meta.GetChunkIDs1...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `chunk_ids`

```
            {
                std::vector<ChunkID> *chunk_ids = nullptr;
                std::tie(chunk_ids, status) = segment_index_meta.GetChunkIDs1...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
            SegmentIndexMeta segment_index_meta((*index_segment_ids_ptr)[0], *table_index_meta);
            std::vector<ChunkID> *chunk_ids_ptr = nul...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `chunk_info`

```
            {
                ChunkIndexMetaInfo *chunk_info = nullptr;
                Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `class`

```

class TestTxnImport : public BaseTestParamStr {};

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `code`

```
        status = txn7->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        EXPECT_EQ(status.code(), ErrorCode::kDBNotE...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `col3`

```
        auto column_def3 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintTy...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `col4`

```
        auto column_def4 =
            std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kVarchar), "col4", std::set<ConstraintTy...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_def3`

```
        // Add two columns
        auto column_def3 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "c...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_def4`

```
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
  ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_idx`

```
            {
                size_t column_idx = 0;
                ColumnMeta column_meta(column_idx, block_meta);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_idxes`

```

    auto CheckTable = [&](std::vector<ColumnID> column_idxes) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check table"...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_names`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::strin...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `columns`

```
        auto *txn_add_column = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        // Add two col...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `commit`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `commit_ts`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestTxnImport, test_import_and_compact) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `concurrent`

```

        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("concurrent append 1"), TransactionType::kAppend);
        status = txn6->Ap...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `const`

```
import internal_types;
import constant_expr;
import create_index_info;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `constant_expr`

```
import internal_types;
import constant_expr;
import create_index_info;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `contains`

```

    // Import two segments, each segments contains two blocks
    for (size_t i = 0; i < 2; ++i) {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `create`

```
import constant_expr;
import create_index_info;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `create_index`

```
import constant_expr;
import create_index_info;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `create_index_info`

```
import constant_expr;
import create_index_info;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `DataBlock`

```
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Drop`

```

        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn6->DropDatabase(*...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `DropColumns`

```
        column_names.push_back("col2");
        status = txn4->DropColumns(*db_name, *table_name, column_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `DropDB`

```

        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn6->DropDatabase(*...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn6->DropDatabase(*d...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        status = txn7->DropIndex...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `DropTable`

```

        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        status = txn6->DropTabl...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `DumpMemIndex`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDump...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `data`

```
import :index_full_text;
import :data_block;
import :column_vector;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `data_block`

```
import :index_full_text;
import :data_block;
import :column_vector;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `database`

```

        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `default_int`

```

    std::shared_ptr<ConstantExpr> default_int = std::make_shared<ConstantExpr>(LiteralType::kInteger);
    default_int->integer_value_ = 2;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `default_varchar`

```
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
    std::shared_ptr<C...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `delete_file_paths`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check path"), TransactionType::kRead);
        std::vector<std::string> delet...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestTxnImport, test_import_drop_db) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `dropdb`

```
    //                            |----------------------|----------|
    //                           t2                  dropdb      commit (success...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `dump`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDump...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(seg_status.ok());
        EXPECT_EQ(*segment_ids, std::vector<SegmentID>({0, 1}));

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            next = state.Next(offset, range);
            EXPECT_FALSE(next);

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
      ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `ErrorCode`

```
        status = txn7->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        EXPECT_EQ(status.code(), ErrorCode::kDBNotE...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `each`

```

    // Import two segments, each segments contains two blocks
    for (size_t i = 0; i < 2; ++i) {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def3);
        status = txn_add_column->AddColumns(*db_na...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `exist_file_paths`

```
        std::vector<std::string> delete_file_paths;
        std::vector<std::string> exist_file_paths;
        Status status = txn->GetBlockFilePaths(...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `expected_segments`

```

        std::vector<SegmentID> expected_segments{0, 1};
        EXPECT_EQ(*segment_ids_ptr, expected_segments);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](import_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `For`

```

    auto PrepareForCompact = [&] {
        {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `fail`

```

    //    t1      import                                          commit (fail)
    //    |----------|-----------------------------------------------...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `file_name`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `first`

```
            EXPECT_TRUE(next);
            EXPECT_EQ(range.first, 0);
            EXPECT_EQ(range.second, block_row_cnt);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `fmt`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `format`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## G

### `GetBlockFilePaths`

```
        std::vector<std::string> exist_file_paths;
        Status status = txn->GetBlockFilePaths(*db_name, *table_name, 0, 0, exist_file_paths);
    ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetBlockIDs1`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
            NewTxnGetVisibleRangeState state;
            Status status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
  ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetChunkIDs1`

```
                std::vector<ChunkID> *chunk_ids = nullptr;
                std::tie(chunk_ids, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetChunkInfo`

```
                ChunkIndexMetaInfo *chunk_info = nullptr;
                Status status = chunk_index_meta.GetChunkInfo(chunk_info);
                E...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetColumnVector`

```

                Status status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetIndexBase`

```
        TableIndexMeta table_index_meta(index_id_strs_ptr->at(0), index_names_ptr->at(0), table_meta);
        auto [index_base, index_status] = table...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetIndexBuffer`

```
            BufferObj *buffer_obj = nullptr;
            status = chunk_index_meta.GetIndexBuffer(buffer_obj);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetIndexIDs`

```
        std::vector<std::string> *index_names_ptr = nullptr;
        Status status = table_meta.GetIndexIDs(index_id_strs_ptr, &index_names_ptr);
    ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetSegmentFilePaths`

```
        std::vector<std::string> exist_file_paths;
        status = txn_import->GetSegmentFilePaths(*db_name, *table_name, 1, delete_file_paths);

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetSegmentIDs1`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        {
            auto [segment_ids, status] = table_index_meta->GetSegmentIndexIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_index_meta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `GetValueByIndex`

```

                EXPECT_EQ(col.GetValueByIndex(0), Value::MakeInt(1));
                EXPECT_EQ(col.GetValueByIndex(1), Value::MakeInt(2));
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `get_column_def`

```

                Status status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](import_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](import_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnImport,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Import`

```

class TestTxnImport : public BaseTestParamStr {};

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `IndexBase`

```
    }
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `IndexFullText`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `IndexType`

```
        EXPECT_EQ(*index_base->index_name_, std::string("idx1"));
        EXPECT_EQ(index_base->index_type_, IndexType::kSecondary);

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `InfinityContext`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Initialize`

```
        };
        // Initialize input block
        {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `InsertVector`

```
            append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `idx1`

```
        EXPECT_EQ(index_names_ptr->size(), 1);
        EXPECT_EQ(index_names_ptr->at(0), "idx1");

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `import`

```

module infinity_core:ut.import1;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `import1`

```

module infinity_core:ut.import1;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `import2`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import2"), TransactionType::kImport);
        std::vector<std::shared_p...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `imported`

```

        // Check the imported data.
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index1`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto index_name1 = std::mak...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_def1`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_def2`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_full_text`

```
import :index_secondary;
import :index_full_text;
import :data_block;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_id_strs_ptr`

```

        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_met...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_name`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto index_name1 = std::mak...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_name1`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto index_name1 = std::mak...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_name2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_name_`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_names_ptr`

```
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
        Status status = ta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_segment_ids_ptr`

```

        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta.GetSegmentIndexID...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_status`

```
        TableIndexMeta table_index_meta(index_id_strs_ptr->at(0), index_names_ptr->at(0), table_meta);
        auto [index_base, index_status] = table...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `index_type_`

```
        EXPECT_EQ(*index_base->index_name_, std::string("idx1"));
        EXPECT_EQ(index_base->index_type_, IndexType::kSecondary);

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.import1;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.import1;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `input`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `input_block1`

```

    auto input_block1 = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `input_block2`

```
        status = txn6->Append(*db_name, *table_name, input_block1);
        //        status = txn6->Append(*db_name, *table_name, input_block2);
    ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `input_blocks`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Data...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `input_blocks1`

```
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `input_blocks2`

```

        std::vector<std::shared_ptr<DataBlock>> input_blocks2 = {make_input_block(), make_input_block()};
        auto *txn6 = new_txn_mgr->BeginTxn(...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `instance`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;
import constant_expr;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `integer_value_`

```
    std::shared_ptr<ConstantExpr> default_int = std::make_shared<ConstantExpr>(LiteralType::kInteger);
    default_int->integer_value_ = 2;
    std::s...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import constant_expr;
```

[↑ Back to docs](import_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `LiteralType`

```
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
    std::shared_ptr<C...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](import_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `MakeInt`

```
            col1->Initialize();
            append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
            input_block->InsertVector(col1, 0)...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `MakeVarchar`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `make_input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnImport,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnImport,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `NewCatalog`

```
            NewTxnGetVisibleRangeState state;
            Status status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
  ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `NewTxn`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
            Status status = NewCatalog::GetBlock...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `NewTxnManager`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Next`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `new_txn_mgr`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `next`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `nullptr`

```
            {
                std::vector<ChunkID> *chunk_ids = nullptr;
                std::tie(chunk_ids, status) = segment_index_meta.GetChunkIDs1...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```
        // optimize index
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex)...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `offset`

```

            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `optimize`

```

TEST_P(TestTxnImport, test_import_and_optimize_index) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](import_ut_cpp_docs.md)


## P

### `PrepareForCompact`

```

    auto PrepareForCompact = [&] {
        {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `PrepareForCompactAndOptimize`

```

    auto PrepareForCompactAndOptimize = [&] {
        {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `PrintAllKeyValue`

```
    auto check_table = [&](TableMeta &table_meta, NewTxn *txn, std::vector<SegmentID> segment_ids) {
        new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `pair`

```
            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `path`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check path"), TransactionType::kRead);
        std::vector<std::string>...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `public`

```

class TestTxnImport : public BaseTestParamStr {};

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> column_names;
        column_names.push_back("col2");
        status = txn4->DropColumns(*db_name, *table_name, colum...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## R

### `RenameTable`

```
        // rename table
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
    ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `RollBackTxn`

```
        EXPECT_FALSE(status.ok());
        status = new_txn_mgr->RollBackTxn(txn5);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `RowID`

```
                EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt * 2);
                EXPECT_EQ(chunk_info->base_row_id_, RowID(segment_id, 0));
       ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `range`

```
            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnImport, test_import_rename) {
    using namespace infinity;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `return`

```
        input_block->Finalize();
        return input_block;
    };
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `rollback`

```

TEST_P(TestTxnImport, test_import_with_index_rollback) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `row_cnt_`

```
                EXPECT_TRUE(status.ok());
                EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt * 2);
                EXPECT_EQ(chunk_info->ba...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `row_count`

```

            size_t row_count = state.block_offset_end();
            {
```

[↑ Back to docs](import_ut_cpp_docs.md)


## S

### `Scan`

```

        // Scan and check
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `SegmentID`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
        auto check_segment = [&](SegmentID segment_id) {
            SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `SegmentMeta`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `scan`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->B...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `second`

```
import :index_base;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `seg_ids`

```

        auto [seg_ids, seg_status] = table_meta.GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `seg_status`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `segment`

```
import :buffer_obj;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `segment1`

```

        // Import 1 segment1, each segments contains two blocks
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), T...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `segment_id`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `segment_ids`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `segment_ids_ptr`

```
    auto check_table = [&](TableMeta &table_meta, NewTxn *txn, const std::vector<SegmentID> &segment_ids) {
        auto [segment_ids_ptr, seg_status]...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `segment_meta`

```
import :buffer_obj;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `segments`

```

    // Import two segments, each segments contains two blocks
    for (size_t i = 0; i < 2; ++i) {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `size`

```
    // Import two segments, each segments contains two blocks
    for (size_t i = 0; i < 2; ++i) {
        auto *txn = new_txn_mgr->BeginTxn(std::make...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `size_t`

```
    // Import two segments, each segments contains two blocks
    for (size_t i = 0; i < 2; ++i) {
        auto *txn = new_txn_mgr->BeginTxn(std::make...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `storage`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `success`

```

    //    t1      import      commit (success)
    //    |----------|---------|
```

[↑ Back to docs](import_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnImport, test_import1) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `TestTxnImport`

```

class TestTxnImport : public BaseTestParamStr {};

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnImport,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `table2`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        status = txn4->Renam...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import`

```

TEST_P(TestTxnImport, test_import1) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import1`

```

TEST_P(TestTxnImport, test_import1) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_add_columns`

```

TEST_P(TestTxnImport, test_import_add_columns) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_and_compact`

```

TEST_P(TestTxnImport, test_import_and_compact) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_and_create_index`

```

TEST_P(TestTxnImport, test_import_and_create_index) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_and_drop_index`

```

TEST_P(TestTxnImport, test_import_and_drop_index) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_and_optimize_index`

```

TEST_P(TestTxnImport, test_import_and_optimize_index) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_append_table`

```

TEST_P(TestTxnImport, test_import_append_table) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_drop_columns`

```

TEST_P(TestTxnImport, test_import_drop_columns) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_drop_db`

```

TEST_P(TestTxnImport, test_import_drop_db) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_drop_table`

```

TEST_P(TestTxnImport, test_import_drop_table) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_import_table`

```

TEST_P(TestTxnImport, test_import_import_table) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_rename`

```

TEST_P(TestTxnImport, test_import_rename) {
    using namespace infinity;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_with_index`

```

TEST_P(TestTxnImport, test_import_with_index) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_import_with_index_rollback`

```

TEST_P(TestTxnImport, test_import_with_index_rollback) {

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `test_insert_and_import`

```

TEST_P(TestTxnImport, test_insert_and_import) {
    using namespace infinity;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `testing`

```
                         TestTxnImport,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `tie`

```
                std::vector<ChunkID> *chunk_ids = nullptr;
                std::tie(chunk_ids, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `two`

```

    // Import two segments, each segments contains two blocks
    for (size_t i = 0; i < 2; ++i) {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn1`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn2`

```

        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        status = txn2->Crea...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn3`

```
        for (size_t i = 0; i < 2; ++i) {
            auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImp...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn4`

```
        // Add two columns
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
     ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn5`

```
        // Scan and check
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn6`

```

        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn6->DropDatabase(*...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn7`

```
        // Check the imported data.
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
       ...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn8`

```

        auto *txn8 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn8->DropDatabase(*...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn_add_column`

```

        auto *txn_add_column = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        // Add two co...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn_import`

```
    {
        auto *txn_import = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::sh...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](import_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](import_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](import_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnImport,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Values`

```
                         TestTxnImport,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Vector`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](import_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](import_ut_cpp_docs.md)


## X

### `xyz`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](import_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](import_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](import_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
