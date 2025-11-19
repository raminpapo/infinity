# Keywords Index: alter_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/alter_ut.cpp`
**Total Keywords:** 232

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `AddColumns`

```
        auto column_defs = std::vector<std::shared_ptr<ColumnDef>>({column_def2});
        Status status = txn->AddColumns(*db_name, *table_name, colu...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Append`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col.AppendValue(v);
            }
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `AppendValue`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col.AppendValue(v);
            }
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
            input_block->InsertVec...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnAlter, add_column0) {
    using namespace infinity;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `add_column0`

```

TEST_P(TestTxnAlter, add_column0) {
    using namespace infinity;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `alter`

```

module infinity_core:ut.alter;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `append`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v) {
            for (u32 i = 0; i...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `append_to_col`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v) {
            for (u32 i = 0; i...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnAlter : public BaseTestParamStr {};

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `BlockID`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `BlockMeta`

```

        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `BlockOffset`

```

            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `block`

```
import :index_full_text;
import :data_block;
import :column_vector;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `block_id`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `block_ids`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `block_offset_end`

```

            size_t row_count = state.block_offset_end();
            {
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `bool`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :segment_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `ColumnMeta`

```

        auto check_column = [&](ColumnMeta &column_meta, const Value &v, size_t row_count) {
            ColumnVector col;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `ColumnVector`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v) {
            for (u32 i = 0; i...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `ColumnVectorMode`

```

            Status status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
    ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `CommitTS`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `ConstantExpr`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `check_block`

```

        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `check_column`

```

        auto check_column = [&](ColumnMeta &column_meta, const Value &v, size_t row_count) {
            ColumnVector col;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `check_segment`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `class`

```

class TestTxnAlter : public BaseTestParamStr {};

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `col2`

```
    auto column_def2 =
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>(), d...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column_defs`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto column_defs = std::v...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column_idx`

```
            {
                size_t column_idx = 0;
                ColumnMeta column_meta(column_idx, block_meta);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column_names`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::string...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `commit_ts`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `const`

```
import internal_types;
import constant_expr;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `constant_expr`

```
import internal_types;
import constant_expr;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `DataBlock`

```
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `DropColumns`

```
        std::vector<std::string> column_names = {column_def2->name_};
        Status status = txn->DropColumns(*db_name, *table_name, column_names);
 ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `data_block`

```
import :index_full_text;
import :data_block;
import :column_vector;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :logger;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `default_varchar`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestTxnAlter, drop_column0) {
    using namespace infinity;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `drop_column0`

```

TEST_P(TestTxnAlter, drop_column0) {
    using namespace infinity;
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            for (size_t i = 0; i < row_count; ++i) {
                EXPECT_EQ(col.GetValueByIndex(i), v);
            }
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            next = state.Next(offset, range);
            EXPECT_FALSE(next);

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateTable(*db_name, std::move(table_def), ConflictType::kIgnore);
        EXPECT_TRUE(status.ok());
        status = ne...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `first`

```
            EXPECT_TRUE(next);
            EXPECT_EQ(range.first, 0);
            EXPECT_EQ(range.second, block_row_cnt);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
            NewTxnGetVisibleRangeState state;
            Status status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
  ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `GetColumnVector`

```

            Status status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
    ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `GetSegmentIDs1`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `GetValueByIndex`

```
            for (size_t i = 0; i < row_count; ++i) {
                EXPECT_EQ(col.GetValueByIndex(i), v);
            }
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `get_column_def`

```

            Status status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
    ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](alter_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnAlter,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `InfinityContext`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Initialize`

```
        };
        // Initialize input block
        {
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `InsertVector`

```
            append_to_col(*col1, Value::MakeInt(1));
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `index_full_text`

```
import :index_secondary;
import :index_full_text;
import :data_block;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.alter;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.alter;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `input`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `instance`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import constant_expr;
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `LiteralType`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `logger`

```
import :db_meta;
import :logger;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `MakeInt`

```
            col1->Initialize();
            append_to_col(*col1, Value::MakeInt(1));
            input_block->InsertVector(col1, 0);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `MakeVarchar`

```
                ColumnMeta column_meta(column_idx, block_meta);
                check_column(column_meta, Value::MakeVarchar(""), row_count);
        ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `make_input_block`

```
    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnAlter,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnAlter,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `NewCatalog`

```

            Status status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
    ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
            Status status = NewCatalog::GetBlock...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `NewTxnManager`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Next`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `name_`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::string...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `new_txn_mgr`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `next`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `offset`

```

            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```
    {
        new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `pair`

```
            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `public`

```

class TestTxnAlter : public BaseTestParamStr {};

```

[↑ Back to docs](alter_ut_cpp_docs.md)


## R

### `range`

```
            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `return`

```
        input_block->Finalize();
        return input_block;
    };
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `row_count`

```

        auto check_column = [&](ColumnMeta &column_meta, const Value &v, size_t row_count) {
            ColumnVector col;
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `SegmentID`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `SegmentMeta`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `scan`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginT...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `second`

```
import :index_base;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `seg_status`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `segment_id`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `segment_ids`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `segment_meta`

```
import :buffer_obj;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `size_t`

```

    for (size_t i = 0; i < 2; ++i) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `storage`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnAlter, add_column0) {
    using namespace infinity;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `TestTxnAlter`

```

class TestTxnAlter : public BaseTestParamStr {};

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnAlter,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `table_name`

```
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>(), default_varchar);
    au...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `tb1`

```
        std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>(), default_varchar);
    au...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `testing`

```
                         TestTxnAlter,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](alter_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnAlter,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Values`

```
                         TestTxnAlter,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](alter_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](alter_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
