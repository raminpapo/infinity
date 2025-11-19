# Keywords Index: append_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/append_ut.cpp`
**Total Keywords:** 370

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def4);
        status = txn4->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Append`

```

class TestTxnAppend : public BaseTestParamStr {
public:
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `AppendValue`

```
            col1->Initialize();
            col1->AppendValue(Value::MakeInt(1));
            col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `abc`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `abc_`

```
                        Value v1 = col.GetValueByIndex(row_id);
                        EXPECT_EQ(v1, Value::MakeVarchar(fmt::format("abc_{}", row_id)...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz_`

```
                        Value v1 = col.GetValueByIndex(row_id);
                        EXPECT_EQ(v1, Value::MakeVarchar(fmt::format("abcdefghijklmnop...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnAppend, test_append_add_column) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `again`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append again"), TransactionType::kAppend);

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `append`

```

module infinity_core:ut.append;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `append_`

```

TEST_P(TestTxnAppend, test_append_mismatch) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `appended`

```

    // Check the appended data.
    {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `auto`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto *txn = new_txn_mgr->BeginTxn(std::make_u...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnAppend : public BaseTestParamStr {
public:
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `BeginTS`

```
    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get row count"), TransactionType::kRead);
    TxnTimeStamp begin_ts = txn->BeginT...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `BeginTxn`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto *txn = new_txn_mgr->BeginTxn(std::make_u...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `BlockID`

```
        SegmentMeta segment_meta(segment_id, *table_meta);
        auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
        if (!status.o...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `BlockMeta`

```
        for (auto &block_id : *block_ids_ptr) {
            BlockMeta block_meta(block_id, segment_meta);
            NewTxnGetVisibleRangeState state...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `BlockOffset`

```
            }
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset block_offset_begin = 0;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `begin_ts`

```
    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get row count"), TransactionType::kRead);
    TxnTimeStamp begin_ts = txn->BeginT...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_count`

```

        size_t block_count = (total_row_count / DEFAULT_BLOCK_CAPACITY) + (total_row_count % DEFAULT_BLOCK_CAPACITY == 0 ? 0 : 1);
        EXPECT_EQ(...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_id`

```
        SegmentMeta segment_meta(segment_id, *table_meta);
        auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
        if (!status.o...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_ids`

```
        SegmentMeta segment_meta(segment_id, *table_meta);
        auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
        if (!status.o...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_ids_ptr`

```
        }
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_num`

```
        size_t loop_count = 128;
        size_t block_num = thread_count * loop_count / 2;
        for (size_t i = 0; i < thread_count; ++i) {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_offset_begin`

```
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset block_offset_begin = 0;
            while (state.Next(block_offset_begi...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_offset_end`

```

        size_t row_count = state.block_offset_end();

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_row_cnt`

```
        BlockMeta block_meta(block_id, segment_meta);
        size_t block_row_cnt = 0;
        std::tie(block_row_cnt, status) = block_meta.GetRowCnt...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `block_status`

```
        SegmentMeta segment_meta(segment_id, *table_meta);
        auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
        if (!status.o...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `bool`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](append_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Check`

```

    // Check the appended data.
    {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `CheckTable`

```

    auto CheckTable = [&](const std::vector<SegmentID> &segment_ids) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `CheckTableRollback`

```

    auto CheckTableRollback = [&](const std::vector<SegmentID> &segment_ids) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ChunkID`

```
        SegmentIndexMeta segment_index_meta((*index_segment_ids_ptr)[0], *table_index_meta);
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
  ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ColumnCountMismatch`

```
        Status status = txn->Append(*db_name, *table_name, input_block2);
        EXPECT_FALSE(status.ok()); // ColumnCountMismatch
        status = n...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ColumnMeta`

```
            size_t column_idx = 0;
            ColumnMeta column_meta(column_idx, block_meta);
            ColumnVector col;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ColumnVector`

```
        {
            auto col1 = ColumnVector::Make(column_def1->type());
            col1->Initialize();
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ColumnVectorMode`

```

            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
           ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `CommitTS`

```
    TxnTimeStamp begin_ts = txn->BeginTS();
    TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Compact`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto PrepareForCompact = [&...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ConstantExpr`

```

    std::shared_ptr<ConstantExpr> default_int = std::make_shared<ConstantExpr>(LiteralType::kInteger);
    default_int->integer_value_ = 2;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `CreateIndex`

```
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
        auto *txn7 =...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `check`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `check_index`

```

    auto check_index = [&]() {
        // Check the appended data.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `check_no_data`

```
    };
    auto check_no_data = [&] {
        // Check the appended data.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `check_no_index`

```
    };
    auto check_no_index = [&] {
        // Check the appended data.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `check_segment`

```

    auto check_segment = [&](SegmentMeta &segment_meta, NewTxn *txn) {
        Status status;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `check_table`

```
    };
    auto check_table = [&]() {
        // Check the appended data.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
        SegmentIndexMeta segment_index_meta((*index_segment_ids_ptr)[0], *table_index_meta);
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
  ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `class`

```

class TestTxnAppend : public BaseTestParamStr {
public:
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `code`

```
            Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
            EXPECT_EQ(status.code(), Erro...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `col3`

```
        auto column_def3 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintTy...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `col4`

```
        auto column_def4 =
            std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kVarchar), "col4", std::set<ConstraintTy...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_def3`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto column_def3 =
     ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_def4`

```
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
  ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_idx`

```
        {
            size_t column_idx = 0;
            ColumnMeta column_meta(column_idx, block_meta);
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_names`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::strin...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `columns`

```
            std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kVarchar), "col4", std::set<ConstraintType>(), default_varchar);
  ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `commit`

```
    TxnTimeStamp begin_ts = txn->BeginTS();
    TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `commit_ts`

```
    TxnTimeStamp begin_ts = txn->BeginTS();
    TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestTxnAppend, test_append_and_compact) {

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `concurrent`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("concurrent append 1"), TransactionType::kAppend);
        auto *txn2 = ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `conflict`

```

    //    t1      append                                   commit (conflict)
    //    |----------|------------------------------------------|
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `const`

```
import logical_type;
import constant_expr;
import create_index_info;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;
import create_index_info;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `count`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto *txn = new_txn_mgr->BeginTxn(std::make_u...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `create`

```
import constant_expr;
import create_index_info;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `create_index_info`

```
import constant_expr;
import create_index_info;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `create_timestamp`

```
    std::shared_ptr<TableMeta> table_meta;
    TxnTimeStamp create_timestamp;
    Status status = txn->GetTableMeta(db_name, table_name, db_meta, tabl...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## D

### `DBMeta`

```

    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DEFAULT_BLOCK_CAPACITY`

```

        size_t block_count = (total_row_count / DEFAULT_BLOCK_CAPACITY) + (total_row_count % DEFAULT_BLOCK_CAPACITY == 0 ? 0 : 1);
        EXPECT_EQ(...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DataBlock`

```

    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DataTypeMismatch`

```
        Status status = txn->Append(*db_name, *table_name, input_block3);
        EXPECT_FALSE(status.ok()); // DataTypeMismatch
        status = new_...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DropColumns`

```
        column_names.push_back("col2");
        status = txn4->DropColumns(*db_name, *table_name, column_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DropDB`

```
            // drop database
            auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
     ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DropDatabase`

```
            auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
            Status status = txn6->...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        status = txn5->DropIndex...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DropTable`

```
            // drop table
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
   ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `DumpMemIndex`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDump...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `data`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `database`

```
        {
            // drop database
            auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDrop...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :default_values;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `db_name`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `default_int`

```

    std::shared_ptr<ConstantExpr> default_int = std::make_shared<ConstantExpr>(LiteralType::kInteger);
    default_int->integer_value_ = 2;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `default_values`

```
import :db_meta;
import :default_values;
import :index_secondary;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `default_varchar`

```
    default_int->integer_value_ = 2;
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    def...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestTxnAppend, test_append_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `dropdb`

```
    //                            |----------------------|----------|
    //                           t2                  dropdb      commit (success...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `droptable`

```
    //                            |----------------------|----------|
    //                           t2                  droptable      commit (succ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `dump`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDump...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({0}));
        SegmentID segment_id = (*segment_ids_ptr)[...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            has_next = state.Next(offset, range);
            EXPECT_FALSE(has_next);
        }
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
      ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `ErrorCode`

```
            Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
            EXPECT_EQ(status.code(), Erro...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `else`

```
                    }
                } else {
                    for (size_t row_id = 0; row_id < row_count; ++row_id) {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def3);
        columns.emplace_back(column_def4);
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `endif`

```
    }
#endif
    //    t1                                                   append                                   commit (fail)
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](append_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
    }
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `For`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto PrepareForCompact = [&...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `fail`

```

    //    t1      append                                   commit (fail)
    //    |----------|------------------------------------------|
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `file_name`

```
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::st...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `first`

```
                block_offset_begin = range.second;
                row_count += range.second - range.first;
            }
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `fmt`

```
                        Value v1 = col.GetValueByIndex(row_id);
                        EXPECT_EQ(v1, Value::MakeVarchar(fmt::format("abc_{}", row_id)...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `format`

```
                        Value v1 = col.GetValueByIndex(row_id);
                        EXPECT_EQ(v1, Value::MakeVarchar(fmt::format("abc_{}", row_id)...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        SegmentMeta segment_meta(segment_id, *table_meta);
        auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
        if (!status.o...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
         ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetChunkIDs1`

```
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
        std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
        EXPECT_TRU...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetColumnVector`

```

            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
           ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetIndexBase`

```
        TableIndexMeta table_index_meta(index_id_strs_ptr->at(0), index_names_ptr->at(0), *table_meta);
        auto [index_base, index_status] = tabl...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetIndexIDs`

```
        std::vector<std::string> *index_names_ptr = nullptr;
        status = table_meta->GetIndexIDs(index_id_strs_ptr, &index_names_ptr);
        EX...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetRowCnt1`

```
        size_t segment_row_cnt = 0;
        std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
        EXPECT_EQ(segment_row_cnt, 8);
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
    size_t row_count = 0;
    auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta.GetSegmentIndexIDs...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        status = txn->GetTableIndexMeta(*index_name1, *table_meta, table_index_meta);
      ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetTableMeta`

```
    TxnTimeStamp create_timestamp;
    Status status = txn->GetTableMeta(db_name, table_name, db_meta, table_meta, create_timestamp);
    if (!status....
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetTableRowCount`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `GetValueByIndex`

```

            Value v1 = col.GetValueByIndex(0);
            EXPECT_EQ(v1, Value::MakeInt(1));
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `get`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto *txn = new_txn_mgr->BeginTxn(std::make_u...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `get_column_def`

```

            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
           ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](append_ut_cpp_docs.md)


## H

### `has_next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](append_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnAppend,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Import`

```
        for (int i = 0; i < 2; ++i) {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), Transa...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `IndexBase`

```
        TableIndexMeta table_index_meta(index_id_strs_ptr->at(0), index_names_ptr->at(0), *table_meta);
        auto [index_base, index_status] = tabl...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `IndexSecondary`

```
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::st...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `IndexType`

```
        EXPECT_EQ(*index_base->index_name_, std::string("idx1"));
        EXPECT_EQ(index_base->index_type_, IndexType::kSecondary);

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `InfinityContext`

```
std::tuple<size_t, Status> TestTxnAppend::GetTableRowCount(const std::string &db_name, const std::string &table_name) {
    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Initialize`

```
    {
        // Initialize input block
        {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `InsertVector`

```
            col1->AppendValue(Value::MakeInt(2));
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `idx`

```
        {
            size_t column_idx = 0;
            ColumnMeta column_meta(column_idx, block_meta);
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `idx1`

```
        EXPECT_EQ(index_names_ptr->size(), 1);
        EXPECT_EQ(index_names_ptr->at(0), "idx1");

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_base`

```
import :index_secondary;
import :index_base;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_def1`

```
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::st...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_id_strs_ptr`

```

        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_name1`

```
        // create index idx1
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Make(index_na...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_name_`

```
        EXPECT_TRUE(index_status.ok());
        EXPECT_EQ(*index_base->index_name_, std::string("idx1"));
        EXPECT_EQ(index_base->index_type_, I...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_names_ptr`

```
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
        status = table_met...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_secondary`

```
import :default_values;
import :index_secondary;
import :index_base;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_segment_ids_ptr`

```

        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta.GetSegmentIndexID...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_status`

```
        TableIndexMeta table_index_meta(index_id_strs_ptr->at(0), index_names_ptr->at(0), *table_meta);
        auto [index_base, index_status] = tabl...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `index_type_`

```
        EXPECT_EQ(*index_base->index_name_, std::string("idx1"));
        EXPECT_EQ(index_base->index_type_, IndexType::kSecondary);

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.append;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.append;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `input`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `input_block`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `input_block1`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block1 = MakeInputBlo...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `input_block2`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append again"), TransactionType::kAppend);
        auto input_block2 = MakeIn...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `input_block3`

```

    auto input_block3 = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `input_blocks`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), TransactionType::kImport);
            std::...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `insert_row`

```

    size_t insert_row = 8192;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `instance`

```
std::tuple<size_t, Status> TestTxnAppend::GetTableRowCount(const std::string &db_name, const std::string &table_name) {
    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `int`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `integer_value_`

```
    std::shared_ptr<ConstantExpr> default_int = std::make_shared<ConstantExpr>(LiteralType::kInteger);
    default_int->integer_value_ = 2;
    std::s...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## J

### `join`

```
        for (size_t i = 0; i < thread_count; ++i) {
            worker_threads[i].join();
        }
```

[↑ Back to docs](append_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `LiteralType`

```

    std::shared_ptr<ConstantExpr> default_int = std::make_shared<ConstantExpr>(LiteralType::kInteger);
    default_int->integer_value_ = 2;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import constant_expr;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `loop_count`

```
        size_t thread_count = 4;
        size_t loop_count = 128;
        size_t block_num = thread_count * loop_count / 2;
```

[↑ Back to docs](append_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `MakeInputBlock`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `MakeInputBlock1`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block1 = MakeInputBlo...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `MakeInputBlock2`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append again"), TransactionType::kAppend);
        auto input_block2 = MakeIn...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `MakeInt`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `MakeVarchar`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `make_unique`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto *txn = new_txn_mgr->BeginTxn(std::make_u...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnAppend,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnAppend,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `NewCatalog`

```
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
         ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `NewTxn`

```
std::tuple<size_t, Status> TestTxnAppend::GetTableRowCount(const std::string &db_name, const std::string &table_name) {
    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
            BlockMeta block_meta(block_id, segment_meta);
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisib...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `NewTxnManager`

```
std::tuple<size_t, Status> TestTxnAppend::GetTableRowCount(const std::string &db_name, const std::string &table_name) {
    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Next`

```
            BlockOffset block_offset_begin = 0;
            while (state.Next(block_offset_begin, range)) {
                block_offset_begin = range...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `new_txn_mgr`

```
std::tuple<size_t, Status> TestTxnAppend::GetTableRowCount(const std::string &db_name, const std::string &table_name) {
    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `nullptr`

```
        }
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](append_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```
        // optimize index
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex)...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `offset`

```
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset block_offset_begin = 0;
            while (state.Next(block_offset_begi...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `optimize`

```

TEST_P(TestTxnAppend, test_append_and_optimize_index) {

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](append_ut_cpp_docs.md)


## P

### `PrepareForAppendAndOptimize`

```

    auto PrepareForAppendAndOptimize = [&] {
        {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `PrepareForCompact`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto PrepareForCompact = [&...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `PrintAllKeyValue`

```

    new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `pair`

```
            }
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset block_offset_begin = 0;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `public`

```

class TestTxnAppend : public BaseTestParamStr {
public:
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> column_names;
        column_names.push_back("col2");
        status = txn4->DropColumns(*db_name, *table_name, colum...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## R

### `RenameTable`

```
        // rename table
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
    ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `RollBackTxn`

```
        EXPECT_FALSE(status.ok()); // ColumnCountMismatch
        status = new_txn_mgr->RollBackTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Rollback`

```

    auto CheckTableRollback = [&](const std::vector<SegmentID> &segment_ids) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `range`

```
            }
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset block_offset_begin = 0;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnAppend, test_append_rename) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `return`

```
    if (!status.ok()) {
        return {0, status};
    }
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `rollback`

```

    //                                                           t1                  append(fail)                          rollback (success)
    // ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `row`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto *txn = new_txn_mgr->BeginTxn(std::make_u...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `row_count`

```

    size_t row_count = 0;
    auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `row_id`

```
                if (idx % 2 == 0) {
                    for (size_t row_id = 0; row_id < row_count; ++row_id) {
                        Value v1 = col...
```

[↑ Back to docs](append_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `SegmentID`

```
    size_t row_count = 0;
    auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `SegmentIndexMeta`

```

        SegmentIndexMeta segment_index_meta((*index_segment_ids_ptr)[0], *table_index_meta);
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `SegmentMeta`

```
    for (auto &segment_id : *segment_ids) {
        SegmentMeta segment_meta(segment_id, *table_meta);
        auto [block_ids, block_status] = segmen...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Status`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `scan`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->B...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `second`

```
import :default_values;
import :index_secondary;
import :index_base;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `seg_status`

```
    size_t row_count = 0;
    auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `segment_id`

```
    size_t row_count = 0;
    auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `segment_ids`

```
    size_t row_count = 0;
    auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `segment_meta`

```
import :new_txn;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `segment_row_cnt`

```

        size_t segment_row_cnt = 0;
        std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `set`

```
            }
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset block_offset_begin = 0;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `size`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `size_t`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `static_cast`

```
            EXPECT_EQ(range.first, 0);
            EXPECT_EQ(range.second, static_cast<BlockOffset>(total_row_count));
            offset = range.seco...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `status1`

```

        Status status1 = txn->Append(*db_name, *table_name, input_block);
        EXPECT_TRUE(status1.ok());
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `status2`

```
        EXPECT_TRUE(status1.ok());
        Status status2 = txn2->Append(*db_name, *table_name, input_block);
        EXPECT_TRUE(status2.ok());
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `std`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `storage`

```
std::tuple<size_t, Status> TestTxnAppend::GetTableRowCount(const std::string &db_name, const std::string &table_name) {
    NewTxnManager *new_txn_mgr...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `string`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `success`

```
    }
    //    t1      append      commit (success)
    //    |----------|---------|
```

[↑ Back to docs](append_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnAppend, test_append0) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `TableIndexMeta`

```

        TableIndexMeta table_index_meta(index_id_strs_ptr->at(0), index_names_ptr->at(0), *table_meta);
        auto [index_base, index_status] = tab...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `TableMeta`

```
    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
    TxnTimeStamp create_timestamp;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `TestTxnAppend`

```

class TestTxnAppend : public BaseTestParamStr {
public:
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnAppend,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `TransactionType`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    auto *txn = new_txn_mgr->BeginTxn(std::make_u...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `TxnTimeStamp`

```
    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get row count"), TransactionType::kRead);
    TxnTimeStamp begin_ts = txn->BeginT...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `table2`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        status = txn4->Renam...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `table_name`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append0`

```

TEST_P(TestTxnAppend, test_append0) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append1`

```

TEST_P(TestTxnAppend, test_append1) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append2`

```

TEST_P(TestTxnAppend, test_append2) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_add_column`

```

TEST_P(TestTxnAppend, test_append_add_column) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_and_compact`

```

TEST_P(TestTxnAppend, test_append_and_compact) {

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_and_create_index`

```

TEST_P(TestTxnAppend, test_append_and_create_index) {

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_and_drop_index`

```

TEST_P(TestTxnAppend, test_append_and_drop_index) {

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_and_optimize_index`

```

TEST_P(TestTxnAppend, test_append_and_optimize_index) {

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_append`

```

TEST_P(TestTxnAppend, test_append_append) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_append_concurrent`

```

TEST_P(TestTxnAppend, test_append_append_concurrent) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_drop_column`

```

TEST_P(TestTxnAppend, test_append_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_drop_db`

```

TEST_P(TestTxnAppend, test_append_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_drop_table`

```

TEST_P(TestTxnAppend, test_append_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_mismatch`

```

TEST_P(TestTxnAppend, test_append_mismatch) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `test_append_rename`

```

TEST_P(TestTxnAppend, test_append_rename) {
    using namespace infinity;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `testing`

```
                         TestTxnAppend,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `thread`

```
    //               t1                  append    commit (success)
    //  thread1      |--------------------|----------|
    //  thread2      |-----...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `thread1`

```
    //               t1                  append    commit (success)
    //  thread1      |--------------------|----------|
    //  thread2      |-----...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `thread2`

```
    //  thread1      |--------------------|----------|
    //  thread2      |------------------- |----------|
    //               t2                 ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `thread_count`

```
        std::vector<std::thread> worker_threads;
        size_t thread_count = 4;
        size_t loop_count = 128;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `tie`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        if (!status.ok()...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `total_row_count`

```
    }
    size_t total_row_count = 8;

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `tuple`

```
public:
    std::tuple<size_t, Status> GetTableRowCount(const std::string &db_name, const std::string &table_name);
};
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn1`

```

        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Cre...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn2`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("concurrent append 1"), TransactionType::kAppend);
        auto *txn2 = new_tx...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn3`

```

        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block1 = MakeInputB...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn4`

```

        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn5`

```
        // Check the appended data.
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
       ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn6`

```
            // drop database
            auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
     ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn7`

```
        // Check the appended data.
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
       ...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](append_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](append_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](append_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnAppend,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Values`

```
                         TestTxnAppend,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](append_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `while`

```
            BlockOffset block_offset_begin = 0;
            while (state.Next(block_offset_begin, range)) {
                block_offset_begin = range...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `worker_threads`

```

        std::vector<std::thread> worker_threads;
        size_t thread_count = 4;
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](append_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](append_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](append_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
