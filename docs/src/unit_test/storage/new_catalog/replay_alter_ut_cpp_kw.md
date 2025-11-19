# Keywords Index: replay_alter_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/replay_alter_ut.cpp`
**Total Keywords:** 218

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `AddColumns`

```

        Status status = txn->AddColumns(*db_name, *table_name, std::vector<std::shared_ptr<ColumnDef>>({column_def2}));
        EXPECT_TRUE(status.ok...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Append`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = make_input_bl...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnReplayAlter, test_add_column) {
    using namespace infinity;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `append`

```
    size_t row_cnt = 4;
    auto append = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kA...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `BeginTS`

```

        // TxnTimeStamp begin_ts = txn->BeginTS();

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `BlockMeta`

```

        BlockMeta block_meta(0, segment_meta);
        {
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `begin_ts`

```

        // TxnTimeStamp begin_ts = txn->BeginTS();

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Checkpoint`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status =...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `ColumnMeta`

```
        {
            ColumnMeta column_meta(1, block_meta);
            ColumnVector column_vector;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `ColumnVector`

```
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const Value &v) {
            auto col = ColumnVector::Make(column_def->type())...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `ColumnVectorMode`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_cnt, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `ConstantExpr`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `checkpoint`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status =...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `class`

```

class TestTxnReplayAlter : public NewReplayTest {
public:
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `col2`

```
    auto column_def2 =
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>(), d...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `column_def2`

```
    default_varchar->str_value_ = strdup("");
    auto column_def2 =
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kV...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `column_defs`

```

        auto [column_defs, status1] = table_meta->GetColumnDefs();
        EXPECT_TRUE(status1.ok());
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `const`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `DataBlock`

```
        };
        auto input_block = std::make_shared<DataBlock>();
        {
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `DropColumns`

```

        Status status = txn->DropColumns(*db_name, *table_name, std::vector<std::string>({column_def2->name_}));
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :default_values;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `default_values`

```
import :db_meta;
import :default_values;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `default_varchar`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestTxnReplayAlter, test_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({0}));
        SegmentID segment_id = (*segment_ids_ptr)[...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateTable(*db_name, std::move(table_def), ConflictType::kIgnore);
        EXPECT_TRUE(status.ok());
        status = ne...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `false`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `GetColumnDefs`

```

        auto [column_defs, status1] = table_meta->GetColumnDefs();
        EXPECT_TRUE(status1.ok());
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `GetColumnVector`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_cnt, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `GetRowCnt1`

```
        size_t segment_row_cnt = 0;
        std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
        EXPECT_EQ(segment_row_cnt, row_cnt)...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `GetValueByIndex`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                auto value = column_vector.GetValueByIndex(i);
                EXPECT_EQ(value, Val...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `get_column_def`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_cnt, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayAlter,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Initialize`

```
            auto col = ColumnVector::Make(column_def->type());
            col->Initialize();
            for (size_t i = 0; i < row_cnt; ++i) {
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `InsertVector`

```
            auto col1 = make_column(column_def1, v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.replay_alter;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.replay_alter;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `input_block`

```
    }
    auto make_input_block = [&](const Value &v1, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `internal_types`

```
import constant_expr;
import internal_types;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `LastCheckpointTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `LiteralType`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import constant_expr;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `MakeInt`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = make_input_bl...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `MakeVarchar`

```
                auto value = column_vector.GetValueByIndex(i);
                EXPECT_EQ(value, Value::MakeVarchar(""));
            }
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `make_column`

```
    auto make_input_block = [&](const Value &v1, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const Value ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `make_input_block`

```
    }
    auto make_input_block = [&](const Value &v1, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnReplayAlter,
                         ::testing::Values(TestTxnReplayAlter::NEW_CONFIG_PATH, TestTxnReplayAlter::NEW_V...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnReplayAlter,
                         ::testing::Values(TestTxnReplayAlter::NEW_CONFIG_PATH, TestTxnReplayAlter::NEW_V...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `NewCatalog`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_cnt, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnReplayAlter : public NewReplayTest {
public:
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `name_`

```

        Status status = txn->DropColumns(*db_name, *table_name, std::vector<std::string>({column_def2->name_}));
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `namespace`

```
TEST_P(TestTxnReplayAlter, test_add_column) {
    using namespace infinity;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `new_table_name`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto new_table_name = std::...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `new_table_name2`

```
    auto new_table_name = std::make_shared<std::string>("tb2");
    auto new_table_name2 = std::make_shared<std::string>("tb3");

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `new_txn_mgr`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```

    new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `public`

```

class TestTxnReplayAlter : public NewReplayTest {
public:
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## R

### `RenameTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename"), TransactionType::kRenameTable);
        Status status = txn->...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `RestartTxnMgr`

```

    RestartTxnMgr();

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnReplayAlter, test_rename) {
    using namespace infinity;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `replay_alter`

```

module infinity_core:ut.replay_alter;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `replay_test`

```
import :ut.base_test;
import :ut.replay_test;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `row_cnt`

```
    }
    auto make_input_block = [&](const Value &v1, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `SegmentID`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `SegmentMeta`

```

        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `scan`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `segment_id`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `segment_meta`

```
import :new_txn;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `segment_row_cnt`

```

        size_t segment_row_cnt = 0;
        std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `size`

```
    }
    auto make_input_block = [&](const Value &v1, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `size_t`

```
    }
    auto make_input_block = [&](const Value &v1, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `status1`

```

        auto [column_defs, status1] = table_meta->GetColumnDefs();
        EXPECT_TRUE(status1.ok());
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnReplayAlter, test_add_column) {
    using namespace infinity;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `TestTxnReplayAlter`

```

class TestTxnReplayAlter : public NewReplayTest {
public:
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayAlter,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `TxnTimeStamp`

```

        // TxnTimeStamp begin_ts = txn->BeginTS();

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `table_name`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `tb1`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `tb2`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto new_table_name = std::...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `tb3`

```
    auto new_table_name = std::make_shared<std::string>("tb2");
    auto new_table_name2 = std::make_shared<std::string>("tb3");

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `test_add_column`

```

TEST_P(TestTxnReplayAlter, test_add_column) {
    using namespace infinity;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `test_drop_column`

```

TEST_P(TestTxnReplayAlter, test_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `test_rename`

```

TEST_P(TestTxnReplayAlter, test_rename) {
    using namespace infinity;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `testing`

```
                         TestTxnReplayAlter,
                         ::testing::Values(TestTxnReplayAlter::NEW_CONFIG_PATH, TestTxnReplayAlter::NEW_V...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `tie`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `using`

```
TEST_P(TestTxnReplayAlter, test_add_column) {
    using namespace infinity;

```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnReplayAlter,
                         ::testing::Values(TestTxnReplayAlter::NEW_CONFIG_PATH, TestTxnReplayAlter::NEW_V...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Values`

```
                         TestTxnReplayAlter,
                         ::testing::Values(TestTxnReplayAlter::NEW_CONFIG_PATH, TestTxnReplayAlter::NEW_V...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `wal_manager_`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_alter_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
