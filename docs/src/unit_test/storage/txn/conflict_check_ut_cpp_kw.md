# Keywords Index: conflict_check_ut.cpp

**Source:** `src/unit_test/storage/txn/conflict_check_ut.cpp`
**Total Keywords:** 196

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Append`

```

        txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
        std::vector<std::shared_ptr<Column...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < row_cnt; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `auto`

```
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
  ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `BaseTest`

```

class ConflictCheckTest : public BaseTest {

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `BeginTxn`

```
    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = txn...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_context;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Check`

```

class ConflictCheckTest : public BaseTest {

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `CheckRowCnt`

```

    void CheckRowCnt(const std::string &db_name, const std::string &table_name, size_t expected_row_cnt) {
        auto *txn = txn_mgr_->BeginTxn(std...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `CleanupDbDirs`

```
        infinity::InfinityContext::instance().UnInit();
        CleanupDbDirs();
    }
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `ColumnDef`

```
    auto table_name = std::make_shared<std::string>("table1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logica...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `ColumnVector`

```
        txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
        std::vector<std::shared_ptr<ColumnV...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `CommitTxn`

```
    void ExpectConflict(NewTxn *txn) {
        Status status = txn_mgr_->CommitTxn(txn);
        EXPECT_EQ(status.code(), ErrorCode::kTxnConflict);
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `ConflictCheckTest`

```

class ConflictCheckTest : public BaseTest {

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `ConflictType`

```

        Status status = txn->CreateTable(db_name, table_def, ConflictType::kError);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `ConstraintType`

```
    auto table_name = std::make_shared<std::string>("table1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logica...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `CreateTable`

```
    void InitTable(const std::string &db_name, const std::string &table_name, std::shared_ptr<TableDef> table_def, size_t row_cnt) {
        auto *txn...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `cases`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `class`

```

class ConflictCheckTest : public BaseTest {

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `code`

```
        Status status = txn_mgr_->CommitTxn(txn);
        EXPECT_EQ(status.code(), ErrorCode::kTxnConflict);
    };
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `col1`

```
    auto table_name = std::make_shared<std::string>("table1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logica...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `column_def`

```
import compilation_config;
import column_def;
import data_type;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `column_def1`

```
    auto table_name = std::make_shared<std::string>("table1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logica...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `column_vector`

```
import :new_txn;
import :column_vector;
import :data_block;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `column_vectors`

```
        txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
        std::vector<std::shared_ptr<ColumnV...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `columns`

```
        {
            auto column_vector = std::make_shared<ColumnVector>(table_def->columns()[0]->type());
            column_vector->Initialize();
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;
import column_def;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `config`

```

import compilation_config;
import column_def;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `config_path`

```
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
  ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `conflict_check`

```

module infinity_core:ut.conflict_check;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `conflict_check_delete`

```

TEST_F(ConflictCheckTest, conflict_check_delete) {
    auto db_name = std::make_shared<std::string>("default_db");
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `const`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `count`

```
    void CheckRowCnt(const std::string &db_name, const std::string &table_name, size_t expected_row_cnt) {
        auto *txn = txn_mgr_->BeginTxn(std:...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(db_name, table_name, d...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `DataBlock`

```
        }
        auto data_block = DataBlock::Make();
        data_block->Init(column_vectors);
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `DataType`

```
    auto table_name = std::make_shared<std::string>("table1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logica...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Delete`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `DeleteRow`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Destroy`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `data_block`

```
import :column_vector;
import :data_block;
import :value;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `db_meta`

```
import :txn_state;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `db_name`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `default_db`

```
TEST_F(ConflictCheckTest, conflict_check_delete) {
    auto db_name = std::make_shared<std::string>("default_db");
    auto table_name = std::make_sha...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `dirty`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        Status status = txn_mgr_->CommitTxn(txn);
        EXPECT_EQ(status.code(), ErrorCode::kTxnConflict);
    };
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->Delete(db_name, table_name, row_ids);
        EXPECT_TRUE(status.ok());
        return txn;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Earlier`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `ErrorCode`

```
        Status status = txn_mgr_->CommitTxn(txn);
        EXPECT_EQ(status.code(), ErrorCode::kTxnConflict);
    };
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `ExpectConflict`

```

    void ExpectConflict(NewTxn *txn) {
        Status status = txn_mgr_->CommitTxn(txn);
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `expected_row_cnt`

```

    void CheckRowCnt(const std::string &db_name, const std::string &table_name, size_t expected_row_cnt) {
        auto *txn = txn_mgr_->BeginTxn(std...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `extra_ddl_info`

```
import logical_type;
import extra_ddl_info;
import row_id;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `first`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## G

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(db_name, table_name, db_meta, table_meta, create_timestamp);
        ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `GetTableRowCount`

```
        EXPECT_TRUE(status.ok());
        auto [row_cnt, status2] = table_meta->GetTableRowCount();
        EXPECT_TRUE(status2.ok());
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `InfinityContext`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Remove...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Init`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Remove...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `InitPhase1`

```
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
        infinity::Infinity...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `InitTable`

```

    void InitTable(const std::string &db_name, const std::string &table_name, std::shared_ptr<TableDef> table_def, size_t row_cnt) {
        auto *tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Initialize`

```
            auto column_vector = std::make_shared<ColumnVector>(table_def->columns()[0]->type());
            column_vector->Initialize();
           ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_context;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.conflict_check;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `infinity_context`

```
import :ut.base_test;
import :infinity_context;
import :table_def;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.conflict_check;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `infinity_exception`

```
import :value;
import :infinity_exception;
import :status;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `insert`

```

        txn = txn_mgr_->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
        std::vector<std::shared_ptr<Column...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `instance`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `LogicalType`

```
    auto table_name = std::make_shared<std::string>("table1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logica...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `leave`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import extra_ddl_info;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## M

### `Make`

```
            for (size_t i = 0; i < row_cnt; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `MakeInt`

```
            for (size_t i = 0; i < row_cnt; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `make_shared`

```
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
  ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `make_unique`

```
    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = txn...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## N

### `NewTxn`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `NewTxnManager`

```
    Storage *storage_;
    NewTxnManager *txn_mgr_;
};
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `new_txn`

```
import :storage;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `new_txn_manager`

```
import :storage;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `protected`

```

protected:
    void SetUp() override {
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `public`

```

class ConflictCheckTest : public BaseTest {

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `push_back`

```
        for (auto segment_offset : segment_offsets) {
            row_ids.push_back(RowID(0 /*segment_id*/, segment_offset));
        }
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## R

### `RemoveDbDirs`

```
        infinity::InfinityContext::instance().UnInit();
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(t...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `RowID`

```

        std::vector<RowID> row_ids;
        for (auto segment_offset : segment_offsets) {
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `return`

```
        EXPECT_TRUE(status.ok());
        return txn;
    };
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `row`

```
import extra_ddl_info;
import row_id;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `row_cnt`

```

    void InitTable(const std::string &db_name, const std::string &table_name, std::shared_ptr<TableDef> table_def, size_t row_cnt) {
        auto *tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `row_id`

```
import extra_ddl_info;
import row_id;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `row_ids`

```

        std::vector<RowID> row_ids;
        for (auto segment_offset : segment_offsets) {
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `SegmentOffset`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Status`

```

        Status status = txn->Delete(db_name, table_name, row_ids);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Storage`

```
protected:
    Storage *storage_;
    NewTxnManager *txn_mgr_;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `segment_id`

```
        for (auto segment_offset : segment_offsets) {
            row_ids.push_back(RowID(0 /*segment_id*/, segment_offset));
        }
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `segment_offset`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `segment_offsets`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `set`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `shared_ptr`

```

    void InitTable(const std::string &db_name, const std::string &table_name, std::shared_ptr<TableDef> table_def, size_t row_cnt) {
        auto *tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `size_t`

```

    void InitTable(const std::string &db_name, const std::string &table_name, std::shared_ptr<TableDef> table_def, size_t row_cnt) {
        auto *tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :txn_state;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `status2`

```
        EXPECT_TRUE(status.ok());
        auto [row_cnt, status2] = table_meta->GetTableRowCount();
        EXPECT_TRUE(status2.ok());
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `std`

```
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
  ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `storage`

```
import :table_def;
import :storage;
import :new_txn_manager;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `storage_`

```

        storage_ = InfinityContext::instance().storage();
        txn_mgr_ = storage_->new_txn_manager();
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `string`

```
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
  ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ConflictCheckTest, conflict_check_delete) {
    auto db_name = std::make_shared<std::string>("default_db");
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `TableDef`

```

    void InitTable(const std::string &db_name, const std::string &table_name, std::shared_ptr<TableDef> table_def, size_t row_cnt) {
        auto *tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `TransactionID`

```
        auto *txn3 = DeleteRow(*db_name, *table_name, {0});
        std::vector<TransactionID> txn_ids{txn1->TxnID(), txn2->TxnID(), txn3->TxnID()};

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `TransactionType`

```
    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = txn...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `TxnID`

```
        auto *txn3 = DeleteRow(*db_name, *table_name, {0});
        std::vector<TransactionID> txn_ids{txn1->TxnID(), txn2->TxnID(), txn3->TxnID()};

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(db_name, table_name, d...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `table`

```
import :infinity_context;
import :table_def;
import :storage;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `table1`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto table_name = std::make_shared<std::string>("table1");
    auto column_def1 = ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `table_def`

```
import :infinity_context;
import :table_def;
import :storage;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `table_name`

```

    NewTxn *DeleteRow(const std::string &db_name, const std::string &table_name, std::vector<SegmentOffset> segment_offsets) {
        auto *txn = tx...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `test_close_bgtask`

```
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
  ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `test_data_path`

```
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
  ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `toml`

```
        RemoveDbDirs();
        auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_bgtask.toml");
  ...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `txn`

```
import :storage;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `txn1`

```
    {
        auto *txn1 = DeleteRow(*db_name, *table_name, {0});
        auto *txn2 = DeleteRow(*db_name, *table_name, {0});
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `txn2`

```
        auto *txn1 = DeleteRow(*db_name, *table_name, {0});
        auto *txn2 = DeleteRow(*db_name, *table_name, {0});
        auto *txn3 = DeleteRow...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `txn3`

```
        auto *txn2 = DeleteRow(*db_name, *table_name, {0});
        auto *txn3 = DeleteRow(*db_name, *table_name, {0});
        std::vector<Transactio...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `txn_ids`

```
        auto *txn3 = DeleteRow(*db_name, *table_name, {0});
        std::vector<TransactionID> txn_ids{txn1->TxnID(), txn2->TxnID(), txn3->TxnID()};

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `txn_mgr_`

```
        storage_ = InfinityContext::instance().storage();
        txn_mgr_ = storage_->new_txn_manager();
    }
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `txn_state`

```
import :status;
import :txn_state;
import :db_meta;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## U

### `UnInit`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Remove...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## V

### `Value`

```
            for (size_t i = 0; i < row_cnt; i++) {
                column_vector->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `value`

```
import :data_block;
import :value;
import :infinity_exception;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `vector`

```
import :new_txn;
import :column_vector;
import :data_block;
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_check_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
