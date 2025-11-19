# Keywords Index: column_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/column_ut.cpp`
**Total Keywords:** 246

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def2);
        Status status = txn->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Append`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col.AppendValue(std::move(v));
            }
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `AppendValue`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col.AppendValue(std::move(v));
            }
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
    {
        const char *str = "abcdefghijklmnopqrstuvwxyz";
        size_t str_len = strlen(str);
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnColumn, test_add_columns) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `add_column_and_add_column`

```

TEST_P(TestTxnColumn, add_column_and_add_column) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `add_column_and_drop_db`

```

TEST_P(TestTxnColumn, add_column_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `add_column_and_drop_table`

```

TEST_P(TestTxnColumn, add_column_and_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `alter_column`

```

TEST_P(TestTxnColumn, alter_column) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `append`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v) {
            for (u32 i = 0; i...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `append_to_col`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v) {
            for (u32 i = 0; i...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](column_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnColumn : public BaseTestParamStr {};

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `BlockID`

```
        SegmentID segment_id = 0;
        BlockID block_id = 0;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `BlockMeta`

```
        SegmentMeta segment_meta(segment_id, *table_meta);
        BlockMeta block_meta(block_id, segment_meta);

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `block`

```
import :txn_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `block_id`

```
        SegmentID segment_id = 0;
        BlockID block_id = 0;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&](Value v1) {
```

[↑ Back to docs](column_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Cleanup`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status status = txn->Cle...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `ColumnMeta`

```

        ColumnMeta column_meta(1, block_meta);

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `ColumnVector`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v) {
            for (u32 i = 0; i...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `ColumnVectorMode`

```
        ColumnVector col;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOn...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `ConstantExpr`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `c_str`

```
        EXPECT_EQ(table_info->column_defs_.size(), 2);
        EXPECT_STREQ(table_info->column_defs_[0]->name_.c_str(), "col1");
        EXPECT_STREQ(...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `char`

```
    {
        const char *str = "abcdefghijklmnopqrstuvwxyz";
        size_t str_len = strlen(str);
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `class`

```

class TestTxnColumn : public BaseTestParamStr {};

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `cleanup`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status status = txn->Cle...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `col`

```

module infinity_core:ut.column;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `col2`

```
    auto column_def2 =
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>(), "...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `col3`

```
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto column_def3 = std::...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `col4`

```
        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column`

```

module infinity_core:ut.column;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_def2`

```
    }
    auto column_def2 =
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_def3`

```
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto column_def3 = std::...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_def4`

```
        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_defs_`

```
        EXPECT_TRUE(table_status.ok());
        EXPECT_EQ(table_info->column_defs_.size(), 2);
        EXPECT_STREQ(table_info->column_defs_[0]->name_...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_meta`

```
import :table_index_meta;
import :column_meta;
import :table_def;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_names`

```

        std::vector<std::string> column_names;
        column_names.emplace_back(column_def2->name());
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `columns`

```

TEST_P(TestTxnColumn, test_add_columns) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `columns3`

```
        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `columns4`

```
        auto column_def4 = std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kVarchar), "col4", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `commit`

```
        // add column and drop table
        //  t1            drop table    commit (success)
        //  |--------------|---------------|
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `const`

```
import logical_type;
import constant_expr;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](column_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `DataBlock`

```
    auto make_input_block = [&](Value v1) {
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &c...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `DropColumns`

```
        column_names.emplace_back(column_def2->name());
        Status status = txn->DropColumns(*db_name, *table_name, column_names);
        EXPECT_...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn6->DropDatabase("d...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `DropTable`

```

        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        status = txn5->DropTabl...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `data_block`

```
import :txn_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `database`

```

        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `default_value2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `drop`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `drop_column_and_add_column`

```

TEST_P(TestTxnColumn, drop_column_and_add_column) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `drop_column_and_drop_column`

```

TEST_P(TestTxnColumn, drop_column_and_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `drop_column_and_drop_db`

```

TEST_P(TestTxnColumn, drop_column_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `drop_column_and_drop_table`

```

TEST_P(TestTxnColumn, drop_column_and_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(row_count, block_row_cnt);

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        status = new_txn_mgr->CommitTxn(txn3);
        EXPECT_FALSE(status.ok());
    }
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        EXPECT_EQ(table_info->column_defs_.size(), 2);
        EXPECT_STREQ(table_info->column_defs_[0]->name_.c_str(), "col1");
        EXPECT_STREQ(...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
      ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def2);
        Status status = txn->AddColumns(*db_name, ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](column_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `fail`

```
        // add column and drop db
        //  t1            add column     commit (fail)
        //  |--------------|---------------|
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_ut_cpp_docs.md)


## G

### `GetColumnVector`

```
        ColumnVector col;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOn...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `GetRowCnt1`

```
        size_t row_count = 0;
        std::tie(row_count, status) = block_meta.GetRowCnt1();

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `GetTableInfo`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
        auto [table_info, table_status...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `GetValueByIndex`

```
        for (u32 i = 0; i < row_count; ++i) {
            EXPECT_EQ(col.GetValueByIndex(i), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `get`

```
        ColumnVector col;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOn...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `get_column_def`

```
        ColumnVector col;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOn...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnColumn,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `InfinityContext`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Initialize`

```
        };
        // Initialize input block
        {
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `InsertVector`

```
            append_to_col(*col1, v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.column;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.column;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `input`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&](Value v1) {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&](Value v1) {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `instance`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](column_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `LiteralType`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import constant_expr;
```

[↑ Back to docs](column_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `MakeInt`

```

        auto input_block = make_input_block(Value::MakeInt(1));
        Status status = txn->Append(*db_name, *table_name, input_block);
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `MakeVarchar`

```
        for (u32 i = 0; i < row_count; ++i) {
            EXPECT_EQ(col.GetValueByIndex(i), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `make_input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&](Value v1) {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `malloc`

```
        size_t str_len = strlen(str);
        default_value2->str_value_ = (char *)malloc(str_len + 1);
        strncpy(default_value2->str_value_, st...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](column_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnColumn,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnColumn,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `NewCatalog`

```
        ColumnVector col;
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOn...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `NewTxnManager`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `name_`

```
        EXPECT_EQ(table_info->column_defs_.size(), 2);
        EXPECT_STREQ(table_info->column_defs_[0]->name_.c_str(), "col1");
        EXPECT_STREQ(...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `new_txn_mgr`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```

        new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `public`

```

class TestTxnColumn : public BaseTestParamStr {};

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> column_names;
        column_names.push_back("col3");
        column_names.push_back("col2");
```

[↑ Back to docs](column_ut_cpp_docs.md)


## R

### `RollBackTxn`

```
        }
        status = new_txn_mgr->RollBackTxn(txn4);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `return`

```
        input_block->Finalize();
        return input_block;
    };
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `rollback`

```
        // drop column and drop column
        //    t1         drop column(fail)      rollback (success)
        //    |--------------|--------------...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `row_count`

```

        size_t row_count = 0;
        std::tie(row_count, status) = block_meta.GetRowCnt1();
```

[↑ Back to docs](column_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `SegmentID`

```

        SegmentID segment_id = 0;
        BlockID block_id = 0;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `SegmentMeta`

```

        SegmentMeta segment_meta(segment_id, *table_meta);
        BlockMeta block_meta(block_id, segment_meta);
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `scan`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `segment_id`

```

        SegmentID segment_id = 0;
        BlockID block_id = 0;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `segment_meta`

```
import :table_def;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `size`

```
        const char *str = "abcdefghijklmnopqrstuvwxyz";
        size_t str_len = strlen(str);
        default_value2->str_value_ = (char *)malloc(str_...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `size_t`

```
        const char *str = "abcdefghijklmnopqrstuvwxyz";
        size_t str_len = strlen(str);
        default_value2->str_value_ = (char *)malloc(str_...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `storage`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `str_len`

```
        const char *str = "abcdefghijklmnopqrstuvwxyz";
        size_t str_len = strlen(str);
        default_value2->str_value_ = (char *)malloc(str_...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `str_value_`

```
        size_t str_len = strlen(str);
        default_value2->str_value_ = (char *)malloc(str_len + 1);
        strncpy(default_value2->str_value_, st...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `strlen`

```
        const char *str = "abcdefghijklmnopqrstuvwxyz";
        size_t str_len = strlen(str);
        default_value2->str_value_ = (char *)malloc(str_...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `strncpy`

```
        default_value2->str_value_ = (char *)malloc(str_len + 1);
        strncpy(default_value2->str_value_, str, str_len + 1);
    }
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `success`

```
        // add column and drop table
        //  t1            drop table    commit (success)
        //  |--------------|---------------|
```

[↑ Back to docs](column_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnColumn, test_add_columns) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `TestTxnColumn`

```

class TestTxnColumn : public BaseTestParamStr {};

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnColumn,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `table`

```
import :db_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `table_def`

```
import :column_meta;
import :table_def;
import :segment_meta;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `table_def1`

```
        // create table tb1
        auto table_def1 =
            TableDef::Make(db_name, std::make_shared<std::string>(table_name), std::make_shared<...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :column_meta;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `table_info`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
        auto [table_info, table_status...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `table_name`

```
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>(), "", default_value2);
   ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `table_status`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
        auto [table_info, table_status...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `tb1`

```
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>(), "", default_value2);
   ...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `test_add_columns`

```

TEST_P(TestTxnColumn, test_add_columns) {
    using namespace infinity;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `testing`

```
                         TestTxnColumn,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `tie`

```
        size_t row_count = 0;
        std::tie(row_count, status) = block_meta.GetRowCnt1();

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `txn1`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `txn2`

```
            TableDef::Make(db_name, std::make_shared<std::string>(table_name), std::make_shared<std::string>(), {column_def1, column_def2});
        a...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `txn3`

```

        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto column_def3 = std:...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `txn4`

```

        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::stri...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `txn5`

```

        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        status = txn5->DropTabl...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `txn6`

```
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :data_block;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](column_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&](Value v1) {
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](column_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](column_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnColumn,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Values`

```
                         TestTxnColumn,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CO...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](column_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
