# Keywords Index: update_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/update_ut.cpp`
**Total Keywords:** 385

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Add`

```

        // Add column in another transaction
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("add_column"), Transactio...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `AddColumns`

```
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
  ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Append`

```

void AppendData(TestSetup &setup, const std::shared_ptr<DataBlock> &input_block) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `AppendData`

```

void AppendData(TestSetup &setup, const std::shared_ptr<DataBlock> &input_block) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `AppendValue`

```
            col1->Initialize();
            col1->AppendValue(Value::MakeInt(1));
            col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `abc`

```
            col2->Initialize();
            col2->AppendValue(Value::MakeVarchar("abc"));
            col2->AppendValue(Value::MakeVarchar("def"));
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `abc_`

```
            for (size_t i = 0; i < insert_row; ++i) {
                col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
            }
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
        auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = make_in...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnUpdate, test_update_and_add_drop_column_conflicts) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `add_column`

```
        // Add column in another transaction
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("add_column"), Transaction...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `added`

```

        // Verify that the column was not added
        auto *txn7 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionT...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `after`

```

    void verify_data_after_delete_conflict() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRe...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `all`

```

        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `already`

```

        // Add column later - should fail due to update already committed
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `another`

```

        // Add column in another transaction
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("add_column"), Transactio...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `append`

```
            }
            // Since we appended one whole block, we expect one large range
            total_rows += (range.second - range.first);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `appended`

```
            }
            // Since we appended one whole block, we expect one large range
            total_rows += (range.second - range.first);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `auto`

```
    void verify_original_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
        T...
```

[↑ Back to docs](update_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnUpdate : public BaseTestParamStr {};

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginT...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `BeginTxn`

```
    void verify_original_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
        T...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Block`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `BlockMeta`

```
        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
        status = ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `BlockOffset`

```

        std::pair<BlockOffset, BlockOffset> range;
        BlockOffset offset = 0;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Blocks`

```
            if (block_id < 2) {
                // Blocks 0 and 1: only even-numbered rows are visible
                size_t row_id = 0;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginT...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `block`

```
import :index_full_text;
import :data_block;
import :column_vector;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `block_id`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `bool`

```
        while (true) {
            bool has_next = state.Next(offset, range);
            if (!has_next) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `both`

```

    // Test Case: Update vs Delete with different row IDs (both should succeed)
    //    t1      update                                             ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `break`

```
            if (!has_next) {
                break;
            }
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :segment_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Case`

```

    // Test Case 1: Update vs Compact (Update should fail)
    //    t1      update                                            commit (fail)
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Check`

```

        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> index_name;
    std::shared_ptr<ColumnDef> column_def1;
    std::shared_ptr<ColumnDef> column_def2;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `ColumnVector`

```
        {
            auto col1 = ColumnVector::Make(setup.column_def1->type());
            col1->Initialize();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Commit`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `CommitTS`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `CommitTxn`

```

        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Compact`

```

    // Test Case 1: Update vs Compact (Update should fail)
    //    t1      update                                            commit (fail)
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `ConflictType`

```
    auto *txn1 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
    Status status = txn1->Create...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `ConstantExpr`

```
    // Define default value for varchar columns
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStrin...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `ConstraintType`

```
        index_name = std::make_shared<std::string>("idx1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalTyp...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Create`

```

void CreateDatabaseAndTable(TestSetup &setup) {
    // Create database
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `CreateDatabase`

```

void CreateDatabaseAndTable(TestSetup &setup) {
    // Create database
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `CreateDatabaseAndTable`

```

void CreateDatabaseAndTable(TestSetup &setup) {
    // Create database
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `CreateIndex`

```

void CreateIndex(TestSetup &setup) {
    auto *txn_idx = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `CreateTable`

```
    // Create table
    auto *txn2 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    st...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `change`

```

        // Verify that data remains unchanged after failed update
        setup.verify_original_data();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `check`

```
    void verify_original_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
        T...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `check_data`

```

    void check_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `check_data_no_conflicts`

```

    void check_data_no_conflicts() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `class`

```

class TestTxnUpdate : public BaseTestParamStr {};

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `code`

```
        status = txn7->GetTableMeta(*setup.db_name, *setup.table_name, db_meta, table_meta, create_timestamp);
        EXPECT_EQ(status.code(), ErrorC...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `col1`

```
        index_name = std::make_shared<std::string>("idx1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalTyp...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `col2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `col3`

```
        auto new_column_def =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<Constrain...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> index_name;
    std::shared_ptr<ColumnDef> column_def1;
    std::shared_ptr<ColumnDef> column_def2;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `column_def2`

```
    std::shared_ptr<ColumnDef> column_def1;
    std::shared_ptr<ColumnDef> column_def2;
    std::shared_ptr<TableDef> table_def;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `column_defs`

```
        // Should only have 2 columns (col1 and col2), col3 should not exist
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_d...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `columns`

```

    // Define default value for varchar columns
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStri...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `commit`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `commit_ts`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `committed`

```

        // Add column later - should fail due to update already committed
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestTxnUpdate, test_update_and_compact_conflicts) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `conflict`

```

    void verify_data_after_delete_conflict() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRe...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `const`

```
import internal_types;
import constant_expr;
import create_index_info;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `constant_expr`

```
import internal_types;
import constant_expr;
import create_index_info;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `create`

```
import constant_expr;
import create_index_info;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `create_index`

```
import constant_expr;
import create_index_info;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `create_index_info`

```
import constant_expr;
import create_index_info;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `creation`

```

        // Try to commit the update transaction - should fail due to index creation
        status = setup.new_txn_mgr->CommitTxn(txn4);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `custom`

```

    // Create custom input block for this test
    auto input_block1 = std::make_shared<DataBlock>();
```

[↑ Back to docs](update_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DataBlock`

```

void AppendData(TestSetup &setup, const std::shared_ptr<DataBlock> &input_block) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DataType`

```
        index_name = std::make_shared<std::string>("idx1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalTyp...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Define`

```

    // Define default value for varchar columns
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStri...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Delete`

```

    // Test Case 1: Update vs Delete with same row IDs (Update should fail)
    //    t1      update                                            commi...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Drop`

```

void DropDatabase(TestSetup &setup) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB)...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DropColumns`

```
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop_column"), TransactionType::kDropColumn);
        status = txn5->D...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DropDatabase`

```

void DropDatabase(TestSetup &setup) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB)...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DropIndex`

```

void DropIndex(TestSetup &setup) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropInd...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DropIndexByName`

```
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
    Status status = txn->DropIn...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DropTable`

```

void DropTable(TestSetup &setup) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTab...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DumpIndex`

```

void DumpIndex(TestSetup &setup) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("dump index"), TransactionType::kDumpMem...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `DumpMemIndex`

```
void DumpIndex(TestSetup &setup) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("dump index"), TransactionType::kDumpMemI...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `data`

```
import :index_full_text;
import :data_block;
import :column_vector;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `data_block`

```
import :index_full_text;
import :data_block;
import :column_vector;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `database`

```
void CreateDatabaseAndTable(TestSetup &setup) {
    // Create database
    auto *txn1 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("cre...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `db1`

```
    TestSetup() {
        db_name = std::make_shared<std::string>("db1");
        table_name = std::make_shared<std::string>("tb1");
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `db_name`

```
struct TestSetup {
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<std::string> table_name;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `def`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `default`

```

    // Define default value for varchar columns
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStri...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `default_varchar`

```
    // Define default value for varchar columns
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStrin...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `delete`

```

    void verify_data_after_delete_conflict() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRe...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `delete_row_ids`

```
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> delete...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `deleted`

```

        // Check that only even-numbered rows are visible (odd rows were deleted)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `deletions`

```

        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `different`

```

    // Test Case: Update vs Delete with different row IDs (both should succeed)
    //    t1      update                                             ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `drop`

```
void DropDatabase(TestSetup &setup) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `drop_column`

```

TEST_P(TestTxnUpdate, test_update_and_add_drop_column_conflicts) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `dropped`

```

        // Verify that the column was not dropped
        auto *txn7 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), Transactio...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `due`

```

        // Try to commit the update transaction - should fail due to schema change
        status = setup.new_txn_mgr->CommitTxn(txn4);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `dump`

```
void DumpIndex(TestSetup &setup) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("dump index"), TransactionType::kDumpMemI...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `dump_index`

```

TEST_P(TestTxnUpdate, test_update_and_dump_index) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        // Should only have original block (no update block since update failed)
        EXPECT_EQ(*block_ids_ptr, std::vector<BlockID>({0}));

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
                has_next = state.Next(offset, range);
                EXPECT_FALSE(has_next);
            }
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        EXPECT_TRUE(status.ok());

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `ErrorCode`

```
        status = txn7->GetTableMeta(*setup.db_name, *setup.table_name, db_meta, table_meta, create_timestamp);
        EXPECT_EQ(status.code(), ErrorC...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Even`

```
        // Should have 4096 total visible rows (only the updated odd-numbered rows)
        // Even-numbered rows were deleted, odd-numbered rows were...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `else`

```
                }
            } else {
                // Block 1: all updated rows are visible (full block from append)
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `even`

```

        // Check that only even-numbered rows are visible (odd rows were deleted)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `exist`

```

        // Should only have 2 columns (col1 and col2), col3 should not exist
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `expect`

```
            }
            // Since we appended one whole block, we expect one large range
            total_rows += (range.second - range.first);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](update_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
    }
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `fail`

```
        EXPECT_TRUE(status.ok());
        // Should only have original block (no update block since update failed)
        EXPECT_EQ(*block_ids_ptr, s...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `failed`

```
        EXPECT_TRUE(status.ok());
        // Should only have original block (no update block since update failed)
        EXPECT_EQ(*block_ids_ptr, s...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `false`

```
        EXPECT_FALSE(status.ok());
        // false due to delete conflict

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `file_name`

```
    auto *txn_idx = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
    auto index_def1 = I...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `first`

```
            // Since we appended one whole block, we expect one large range
            total_rows += (range.second - range.first);
            offset...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `fmt`

```
            for (size_t i = 0; i < insert_row; ++i) {
                col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
            }
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `format`

```
            for (size_t i = 0; i < insert_row; ++i) {
                col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
            }
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `from`

```
        }
        // Should have all 8192 rows visible (no deletions from failed update)
        EXPECT_EQ(total_rows, 8192);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `full`

```
import :index_secondary;
import :index_full_text;
import :data_block;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `functions`

```

// Helper functions for test preparation
namespace {
```

[↑ Back to docs](update_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
        BlockMeta block_meta(0, segment_meta);
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
        EXPE...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `GetColumnDefs`

```
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs;
        std::tie(column_defs, status) = table_meta->GetColumnDefs();
   ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](update_ut_cpp_docs.md)


## H

### `Helper`

```

// Helper functions for test preparation
namespace {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `has_next`

```
        while (true) {
            bool has_next = state.Next(offset, range);
            if (!has_next) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `have`

```
        EXPECT_TRUE(status.ok());
        // Should only have original block (no update block since update failed)
        EXPECT_EQ(*block_ids_ptr, s...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](update_ut_cpp_docs.md)


## I

### `IDs`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnUpdate,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Index`

```

void CreateIndex(TestSetup &setup) {
    auto *txn_idx = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto *txn_idx = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
    auto index_def1 = I...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `InfinityContext`

```
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
        new_txn_mgr = infinity::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Initialize`

```
    {
        // Initialize input block
        {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `InsertVector`

```
            col1->AppendValue(Value::MakeInt(2));
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `idx1`

```
        table_name = std::make_shared<std::string>("tb1");
        index_name = std::make_shared<std::string>("idx1");
        column_def1 = std::make...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `index_def`

```
    auto *txn_idx = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
    auto index_def1 = I...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `index_def1`

```
    auto *txn_idx = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
    auto index_def1 = I...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `index_full_text`

```
import :index_secondary;
import :index_full_text;
import :data_block;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `index_name`

```
    std::shared_ptr<std::string> table_name;
    std::shared_ptr<std::string> index_name;
    std::shared_ptr<ColumnDef> column_def1;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.update1;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.update1;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `input`

```

void AppendData(TestSetup &setup, const std::shared_ptr<DataBlock> &input_block) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `input_block`

```

void AppendData(TestSetup &setup, const std::shared_ptr<DataBlock> &input_block) {
    auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `input_block1`

```
    // Create custom input block for this test
    auto input_block1 = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `insert_row`

```
    TestSetup setup;
    size_t insert_row = 8192;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `instance`

```
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
        new_txn_mgr = infinity::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;
import constant_expr;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import constant_expr;
```

[↑ Back to docs](update_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](update_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `LiteralType`

```
    // Define default value for varchar columns
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStrin...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `LogicalType`

```
        index_name = std::make_shared<std::string>("idx1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalTyp...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `large`

```
            }
            // Since we appended one whole block, we expect one large range
            total_rows += (range.second - range.first);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `later`

```

        // Add column later - should fail due to update already committed
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](update_ut_cpp_docs.md)


## M

### `Make`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `MakeInt`

```
            col1->Initialize();
            col1->AppendValue(Value::MakeInt(1));
            col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `MakeVarchar`

```
            col2->Initialize();
            col2->AppendValue(Value::MakeVarchar("abc"));
            col2->AppendValue(Value::MakeVarchar("def"));
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `make_column`

```
    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `make_input_block`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `make_shared`

```
    TestSetup() {
        db_name = std::make_shared<std::string>("db1");
        table_name = std::make_shared<std::string>("tb1");
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `make_unique`

```
    void verify_original_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
        T...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `move`

```
    auto *txn2 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    status = txn2->CreateT...
```

[↑ Back to docs](update_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnUpdate,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnUpdate,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `NewCatalog`

```
        BlockMeta block_meta(0, segment_meta);
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
        EXPE...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
        SegmentID segment_id = 0;
        NewTxnGetVisibleRangeState state;
        SegmentMeta segment_meta(segment_id, *table_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `NewTxnManager`

```
    std::shared_ptr<TableDef> table_def;
    NewTxnManager *new_txn_mgr;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Next`

```
        while (true) {
            bool has_next = state.Next(offset, range);
            if (!has_next) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `new_column_def`

```
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("add_column"), TransactionType::kAddColumn);
        auto new_column_de...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `new_txn_mgr`

```
    std::shared_ptr<TableDef> table_def;
    NewTxnManager *new_txn_mgr;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `numbered`

```

        // Check that only even-numbered rows are visible (odd rows were deleted)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `odd`

```

        // Check that only even-numbered rows are visible (odd rows were deleted)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `offset`

```
        std::pair<BlockOffset, BlockOffset> range;
        BlockOffset offset = 0;
        size_t total_rows = 0;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `one`

```
            }
            // Since we appended one whole block, we expect one large range
            total_rows += (range.second - range.first);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `only`

```
        EXPECT_TRUE(status.ok());
        // Should only have original block (no update block since update failed)
        EXPECT_EQ(*block_ids_ptr, s...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `operations`

```

        // Verify that both operations succeeded
        // setup.check_data_no_conflicts();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `original`

```

    void verify_original_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](update_ut_cpp_docs.md)


## P

### `pair`

```

        std::pair<BlockOffset, BlockOffset> range;
        BlockOffset offset = 0;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `preparation`

```

// Helper functions for test preparation
namespace {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `public`

```

class TestTxnUpdate : public BaseTestParamStr {};

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `push_back`

```
        std::vector<RowID> row_ids;
        row_ids.push_back(RowID(0, 1));
        row_ids.push_back(RowID(0, 3));
```

[↑ Back to docs](update_ut_cpp_docs.md)


## R

### `RowID`

```
        auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("update"), TransactionType::kUpdate);
        std::vector<RowID> row_ids...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `range`

```

        std::pair<BlockOffset, BlockOffset> range;
        BlockOffset offset = 0;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `remains`

```

        // Verify that data remains unchanged after failed update
        setup.verify_original_data();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `row`

```

        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `row_cnt`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `row_id`

```
        size_t total_rows = 0;
        size_t row_id = 0;
        while (true) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `row_ids`

```
        auto *txn = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("update"), TransactionType::kUpdate);
        std::vector<RowID> row_ids...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `rows`

```

        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `SegmentID`

```

        SegmentID segment_id = 0;
        NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `SegmentMeta`

```
        NewTxnGetVisibleRangeState state;
        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Should`

```
        EXPECT_TRUE(status.ok());
        // Should only have original block (no update block since update failed)
        EXPECT_EQ(*block_ids_ptr, s...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Since`

```
            }
            // Since we appended one whole block, we expect one large range
            total_rows += (range.second - range.first);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Status`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `same`

```

    // Test Case 1: Update vs Delete with same row IDs (Update should fail)
    //    t1      update                                            commi...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `scan`

```
    void check_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `schema`

```

        // Try to commit the update transaction - should fail due to schema change
        status = setup.new_txn_mgr->CommitTxn(txn4);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `second`

```
import :index_base;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `see`

```
            }
            // Should only see even-numbered rows (0, 2, 4, ..., 8190)
            EXPECT_EQ(range.first, row_id);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `segment_id`

```

        SegmentID segment_id = 0;
        NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `segment_meta`

```
import :buffer_obj;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `set`

```
        index_name = std::make_shared<std::string>("idx1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalTyp...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `setup`

```

void CreateDatabaseAndTable(TestSetup &setup) {
    // Create database
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `shared_ptr`

```
struct TestSetup {
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<std::string> table_name;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `should`

```

        // Try to commit the update transaction - should fail due to schema change
        status = setup.new_txn_mgr->CommitTxn(txn4);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `since`

```
        EXPECT_TRUE(status.ok());
        // Should only have original block (no update block since update failed)
        EXPECT_EQ(*block_ids_ptr, s...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `size`

```
        BlockOffset offset = 0;
        size_t total_rows = 0;
        while (true) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `size_t`

```
        BlockOffset offset = 0;
        size_t total_rows = 0;
        while (true) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `std`

```
struct TestSetup {
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<std::string> table_name;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `still`

```

        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `storage`

```
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
        new_txn_mgr = infinity::...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `string`

```
struct TestSetup {
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<std::string> table_name;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `struct`

```
namespace {
struct TestSetup {
    std::shared_ptr<std::string> db_name;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `succeed`

```

    // Test Case: Update vs Delete with different row IDs (both should succeed)
    //    t1      update                                             ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `succeeded`

```

        // Verify that both operations succeeded
        // setup.check_data_no_conflicts();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `success`

```

    //    t1      update      commit (success)
    //    |----------|---------|
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `successfully`

```

        // Verify that data was updated successfully
        setup.check_data();
```

[↑ Back to docs](update_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnUpdate, test_update) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `TableDef`

```
    std::shared_ptr<ColumnDef> column_def2;
    std::shared_ptr<TableDef> table_def;
    NewTxnManager *new_txn_mgr;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Test`

```

class TestTxnUpdate : public BaseTestParamStr {};

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `TestSetup`

```
namespace {
struct TestSetup {
    std::shared_ptr<std::string> db_name;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `TestTxnUpdate`

```

class TestTxnUpdate : public BaseTestParamStr {};

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnUpdate,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `TransactionType`

```
    void verify_original_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
        T...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Try`

```

        // Try to commit the update transaction - should fail due to schema change
        status = setup.new_txn_mgr->CommitTxn(txn4);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginT...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `table_name`

```
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<std::string> table_name;
    std::shared_ptr<std::string> index_name;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `tb1`

```
        db_name = std::make_shared<std::string>("db1");
        table_name = std::make_shared<std::string>("tb1");
        index_name = std::make_shar...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update`

```

TEST_P(TestTxnUpdate, test_update) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_add_drop_column_conflicts`

```

TEST_P(TestTxnUpdate, test_update_and_add_drop_column_conflicts) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_compact_conflicts`

```

TEST_P(TestTxnUpdate, test_update_and_compact_conflicts) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_create_index_conflicts`

```

TEST_P(TestTxnUpdate, test_update_and_create_index_conflicts) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_delete_conflicts`

```

TEST_P(TestTxnUpdate, test_update_and_delete_conflicts) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_delete_no_conflicts`

```

TEST_P(TestTxnUpdate, test_update_and_delete_no_conflicts) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_drop_db`

```

TEST_P(TestTxnUpdate, test_update_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_drop_index`

```

TEST_P(TestTxnUpdate, test_update_and_drop_index) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_drop_table`

```

TEST_P(TestTxnUpdate, test_update_and_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_and_dump_index`

```

TEST_P(TestTxnUpdate, test_update_and_dump_index) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `test_update_multiple_blocks`

```

TEST_P(TestTxnUpdate, test_update_multiple_blocks) {
    using namespace infinity;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `testing`

```
                         TestTxnUpdate,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `that`

```

        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `tie`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `total`

```
        BlockOffset offset = 0;
        size_t total_rows = 0;
        while (true) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `total_rows`

```
        BlockOffset offset = 0;
        size_t total_rows = 0;
        while (true) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `total_visible_rows`

```

        size_t total_visible_rows = 0;
        for (const auto block_id : *block_ids_ptr) {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `transaction`

```

        // Add column in another transaction
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("add_column"), Transactio...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `true`

```
        size_t total_rows = 0;
        while (true) {
            bool has_next = state.Next(offset, range);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn1`

```
    // Create database
    auto *txn1 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
    Statu...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn2`

```
    // Create table
    auto *txn2 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    st...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn4`

```

        auto *txn4 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("update"), TransactionType::kUpdate);
        std::vector<RowID> row_i...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn5`

```
        // drop table
        auto *txn5 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn6`

```
        // drop database
        auto *txn6 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn7`

```
        // Check the updated data.
        auto *txn7 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
  ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn_idx`

```
void CreateIndex(TestSetup &setup) {
    auto *txn_idx = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::k...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](update_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Update`

```

class TestTxnUpdate : public BaseTestParamStr {};

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `unchanged`

```

        // Verify that data remains unchanged after failed update
        setup.verify_original_data();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `update`

```

module infinity_core:ut.update1;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `update1`

```

module infinity_core:ut.update1;

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `update_block`

```
    // Create update block
    auto update_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `update_row_ids`

```
        auto *txn4 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("update"), TransactionType::kUpdate);
        std::vector<RowID> update...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `updated`

```
            } else {
                // Block 1: all updated rows are visible (full block from append)
                bool has_next = state.Next(offs...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `updated_abc`

```
            col2->Initialize();
            col2->AppendValue(Value::MakeVarchar("updated_abc"));
            col2->AppendValue(Value::MakeVarchar("up...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `updated_abc_`

```
            for (size_t i = 0; i < insert_row; ++i) {
                col2->AppendValue(Value::MakeVarchar(fmt::format("updated_abc_{}", i)));
       ...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `updated_def`

```
            col2->AppendValue(Value::MakeVarchar("updated_abc"));
            col2->AppendValue(Value::MakeVarchar("updated_def"));
            update...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `updated_value`

```
    // Create update block
    auto update_block = make_input_block(Value::MakeInt(999), Value::MakeVarchar("updated_value"), 8192);

```

[↑ Back to docs](update_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](update_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnUpdate,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Values`

```
                         TestTxnUpdate,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Verify`

```

        // Verify that data remains unchanged after failed update
        setup.verify_original_data();
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `varchar`

```

    // Define default value for varchar columns
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStri...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `verify_data_after_delete_conflict`

```

    void verify_data_after_delete_conflict() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRe...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `verify_original_data`

```

    void verify_original_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `visible`

```

        // Check that all rows in the original block are still visible (no deletions)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `void`

```

    void verify_original_data() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](update_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `was`

```

        // Verify that the column was not added
        auto *txn7 = setup.new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionT...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `were`

```

        // Check that only even-numbered rows are visible (odd rows were deleted)
        BlockMeta block_meta(0, segment_meta);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `while`

```
        size_t total_rows = 0;
        while (true) {
            bool has_next = state.Next(offset, range);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `whole`

```
            }
            // Since we appended one whole block, we expect one large range
            total_rows += (range.second - range.first);
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](update_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](update_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](update_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
