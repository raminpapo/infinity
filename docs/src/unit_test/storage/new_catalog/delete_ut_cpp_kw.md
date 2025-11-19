# Keywords Index: delete_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/delete_ut.cpp`
**Total Keywords:** 320

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Add`

```

        // Add columns
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def4);
        status = txn5->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Append`

```
            col1->Initialize();
            col1->AppendValue(Value::MakeInt(1));
            col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `AppendValue`

```
            col1->Initialize();
            col1->AppendValue(Value::MakeInt(1));
            col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `abc`

```
            col2->Initialize();
            col2->AppendValue(Value::MakeVarchar("abc"));
            col2->AppendValue(Value::MakeVarchar("abcdefghij...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `abc_`

```
            for (size_t i = 0; i < insert_row; ++i) {
                col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
            }
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            col2->AppendValue(Value::MakeVarchar("abc"));
            col2->AppendValue(Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
           ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnDelete, test_delete_and_add_column) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `append`

```
    for (int i = 0; i < 2; ++i) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `append_to_col`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const Value &v) {
            for (u32 i...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `appended`

```

        // Check the appended data.
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnDelete : public BaseTestParamStr {
public:
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `BlockID`

```
        SegmentID segment_id = 0;
        BlockID block_id = 0;
        NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `BlockMeta`

```

        BlockMeta block_meta(block_id, segment_meta);

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `BlockOffset`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `block_id`

```
        SegmentID segment_id = 0;
        BlockID block_id = 0;
        NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `bool`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `break`

```
                if (!has_next) {
                    break;
                }
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Check`

```

    // Check data
    {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `CheckTable`

```

    auto CheckTable = [&](const std::vector<SegmentID> &segment_ids) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `CheckTableCompactedWithoutDelete`

```

    auto CheckTableCompactedWithoutDelete = [&](const std::vector<SegmentID> &segment_ids) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_uniq...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `CheckTableNoCompact`

```

    auto CheckTableNoCompact = [&](const std::vector<SegmentID> &segment_ids) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::strin...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `ColumnVector`

```
        {
            auto col1 = ColumnVector::Make(column_def1->type());
            col1->Initialize();
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `CommitTS`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Compact`

```

    auto PrepareForCompact = [&] {
        {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `ConstantExpr`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `CreateIndex`

```
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
        auto *txn5 =...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `check`

```

    auto check_data = [&]() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `check_data`

```

    auto check_data = [&]() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `class`

```

class TestTxnDelete : public BaseTestParamStr {
public:
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `clear`

```
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        row_ids.clear();
        for (s...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `code`

```
        status = txn7->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        EXPECT_EQ(status.code(), ErrorCode::kDBNotE...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `col3`

```
        auto column_def3 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintTy...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `col4`

```
        auto column_def4 =
            std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kVarchar), "col4", std::set<ConstraintTy...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column_def3`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto column_def3 =
     ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column_def4`

```
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
  ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column_names`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::strin...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `columns`

```

        // Add columns
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `commit`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `commit_ts`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestTxnDelete, test_delete_and_compact) {

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `const`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `DataBlock`

```

    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Delete`

```

class TestTxnDelete : public BaseTestParamStr {
public:
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Drop`

```
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `DropColumns`

```
        column_names.push_back("col2");
        status = txn5->DropColumns(*db_name, *table_name, column_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `DropDB`

```
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn6->DropDatabase("d...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        status = txn6->DropIndex...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `DropTable`

```
        // drop table
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        st...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `DumpMemIndex`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDump...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `data`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `database`

```

        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :default_values;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `default_values`

```
import :db_meta;
import :default_values;
import :logger;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `default_varchar`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `delete`

```

module infinity_core:ut.delete1;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `delete1`

```

module infinity_core:ut.delete1;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestTxnDelete, test_delete_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `dump`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDump...
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(first_delete_ts, first_delete_ts);
        }
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            has_next = state.Next(offset, range);
            EXPECT_FALSE(has_next);
        }
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
      ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `ErrorCode`

```
        status = txn7->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        EXPECT_EQ(status.code(), ErrorCode::kDBNotE...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def3);
        columns.emplace_back(column_def4);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `end`

```
            col1->Initialize();
            col1->AppendValue(Value::MakeInt(1));
            col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
    }
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `For`

```

    auto PrepareForCompact = [&] {
        {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `fail`

```

    //    t1      delete                                            commit (fail)
    //    |----------|---------------------------------------------...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `false`

```
        txn->PrintVersionInBlock(block_meta, std::vector<BlockOffset>{1, 3}, true);
        txn->PrintVersionInBlock(block_meta, std::vector<BlockOffs...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `file_name`

```
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::st...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `first`

```
    }
    TxnTimeStamp first_delete_ts = 0;
    {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `first_delete_ts`

```
    }
    TxnTimeStamp first_delete_ts = 0;
    {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `fmt`

```
            for (size_t i = 0; i < insert_row; ++i) {
                col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
            }
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `format`

```
            for (size_t i = 0; i < insert_row; ++i) {
                col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
            }
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```

        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `GetFirstDeleteTS`

```
            TxnTimeStamp first_delete_ts = 0;
            Status status = segment_meta.GetFirstDeleteTS(first_delete_ts);
            EXPECT_TRUE(stat...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](delete_ut_cpp_docs.md)


## H

### `has_next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnDelete,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Import`

```

        // Import data
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `IndexSecondary`

```
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::st...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `InfinityContext`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Initialize`

```
    {
        // Initialize input block
        {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `InsertVector`

```
            col1->AppendValue(Value::MakeInt(2));
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `idx1`

```

        // create index idx1
        auto index_name1 = std::make_shared<std::string>("idx1");
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `index`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `index1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `index_def1`

```
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::st...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `index_name1`

```
        // create index idx1
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Make(index_na...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `index_secondary`

```
import :logger;
import :index_secondary;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.delete1;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.delete1;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `input`

```

    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `input_block`

```

    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `input_block1`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto input_block1 = std::ma...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `input_block2`

```
    auto make_block = [&]() {
        auto input_block2 = std::make_shared<DataBlock>();
        // Initialize input block
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `input_blocks`

```
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `insert_row`

```
    auto input_block1 = std::make_shared<DataBlock>();
    size_t insert_row = 8192;
    {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `instance`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `int`

```
import constant_expr;
import internal_types;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `internal_types`

```
import constant_expr;
import internal_types;

```

[↑ Back to docs](delete_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `LiteralType`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `logger`

```
import :default_values;
import :logger;
import :index_secondary;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import constant_expr;
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `MakeInt`

```
            col1->Initialize();
            col1->AppendValue(Value::MakeInt(1));
            col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `MakeVarchar`

```
            col2->Initialize();
            col2->AppendValue(Value::MakeVarchar("abc"));
            col2->AppendValue(Value::MakeVarchar("abcdefghij...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `make_block`

```
    }
    auto make_block = [&]() {
        auto input_block2 = std::make_shared<DataBlock>();
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `make_column`

```
    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `make_input_block`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnDelete,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnDelete,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `NewCatalog`

```

        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
        BlockID block_id = 0;
        NewTxnGetVisibleRangeState state;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `NewTxnManager`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `new_txn_mgr`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```
        // optimize index
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex)...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `offset`

```
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `optimize`

```

TEST_P(TestTxnDelete, test_delete_and_optimize_index) {

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## P

### `PrepareForCompact`

```

    auto PrepareForCompact = [&] {
        {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `PrepareForCompactAndOptimize`

```

    auto PrepareForCompactAndOptimize = [&] {
        {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `PrintAllKeyValue`

```

            //            new_txn_mgr->PrintAllKeyValue();
            {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `PrintVersion`

```

        txn->PrintVersionInBlock(block_meta, std::vector<BlockOffset>{1, 3}, true);
        txn->PrintVersionInBlock(block_meta, std::vector<BlockOff...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `PrintVersionInBlock`

```

        txn->PrintVersionInBlock(block_meta, std::vector<BlockOffset>{1, 3}, true);
        txn->PrintVersionInBlock(block_meta, std::vector<BlockOff...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `pair`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `public`

```

class TestTxnDelete : public BaseTestParamStr {
public:
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `push_back`

```
        std::vector<RowID> row_ids;
        row_ids.push_back(RowID(0, 1));
        row_ids.push_back(RowID(0, 3));
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## R

### `Rename`

```

        // Rename table
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `RenameTable`

```
        // Rename table
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
    ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `RollBackTxn`

```
        EXPECT_EQ(status.code(), ErrorCode::kDBNotExist);
        status = new_txn_mgr->RollBackTxn(txn7);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `RowID`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `range`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnDelete, test_delete_and_rename) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `rollback`

```

    //                                                           t1                  append(fail)                          rollback (success)
    // ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `row_cnt`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `row_id`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `row_ids`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `SegmentID`

```

        SegmentID segment_id = 0;
        BlockID block_id = 0;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `SegmentMeta`

```

        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `scan`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->B...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `second`

```
import :logger;
import :index_secondary;

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `segment_id`

```

        SegmentID segment_id = 0;
        BlockID block_id = 0;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `segment_ids`

```

    auto CheckTable = [&](const std::vector<SegmentID> &segment_ids) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `segment_meta`

```
import :new_txn;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `size`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `size_t`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `storage`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `success`

```

    //    t1      delete      commit (success)
    //    |----------|---------|
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnDelete, test_delete) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `TestTxnDelete`

```

class TestTxnDelete : public BaseTestParamStr {
public:
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnDelete,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `TxnTimeStamp`

```
    }
    TxnTimeStamp first_delete_ts = 0;
    {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `table2`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, "table2", db_meta, table_meta, create_timestamp);
        E...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete`

```

TEST_P(TestTxnDelete, test_delete) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_add_column`

```

TEST_P(TestTxnDelete, test_delete_and_add_column) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_append`

```

TEST_P(TestTxnDelete, test_delete_and_append) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_compact`

```

TEST_P(TestTxnDelete, test_delete_and_compact) {

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_create_index`

```

TEST_P(TestTxnDelete, test_delete_and_create_index) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_delete`

```

TEST_P(TestTxnDelete, test_delete_and_delete) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_drop_column`

```

TEST_P(TestTxnDelete, test_delete_and_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_drop_db`

```

TEST_P(TestTxnDelete, test_delete_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_drop_index`

```

TEST_P(TestTxnDelete, test_delete_and_drop_index) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_drop_table`

```

TEST_P(TestTxnDelete, test_delete_and_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_import`

```

TEST_P(TestTxnDelete, test_delete_and_import) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_optimize_index`

```

TEST_P(TestTxnDelete, test_delete_and_optimize_index) {

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_and_rename`

```

TEST_P(TestTxnDelete, test_delete_and_rename) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `test_delete_multiple_blocks`

```

TEST_P(TestTxnDelete, test_delete_multiple_blocks) {
    using namespace infinity;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `testing`

```
                         TestTxnDelete,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `tie`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `true`

```

        txn->PrintVersionInBlock(block_meta, std::vector<BlockOffset>{1, 3}, true);
        txn->PrintVersionInBlock(block_meta, std::vector<BlockOff...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn1`

```
        auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
        auto *txn1 = new_tx...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn2`

```
        EXPECT_TRUE(status.ok());
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTa...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn3`

```

        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        status = txn3->Append(*db_name...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn4`

```

        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn5`

```
        // drop table
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        st...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn6`

```
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn7`

```
        // Check the appended data.
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
       ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn8`

```
        // Check the appended data.
        auto *txn8 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
       ...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](delete_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnDelete,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Values`

```
                         TestTxnDelete,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `while`

```
            size_t row_id = 0;
            while (true) {
                bool has_next = state.Next(offset, range);
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](delete_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](delete_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
