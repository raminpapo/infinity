# Keywords Index: table_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/table_ut.cpp`
**Total Keywords:** 203

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def4);
        status = txn4->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `add`

```

    // with add columns 1
    {
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `again`

```

        // rename table again
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnTable : public BaseTestParamStr {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `BeginTxn`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `between`

```
    using namespace infinity;
    // Conflict between drop db and create table
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance()....
```

[↑ Back to docs](table_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn1);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Conflict`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `CreateTable`

```
        // create table
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `class`

```

class TestTxnTable : public BaseTestParamStr {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col3`

```

        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
   ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `col4`

```
        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_def3`

```

        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
   ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_def4`

```
        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_names`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::strin...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `columns`

```

    // with add columns 1
    {
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `commit`

```
    {
        //   t1    create table    commit (success)
        //   |--------|-------------|
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `conflict`

```
}
TEST_P(TestTxnTable, createtable_wrong_conflicttype) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `const`

```

        for (const auto &table_name : table_names) {
            std::cout << std::string("Table name: ") << table_name << std::endl;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `cout`

```
        for (const auto &table_name : table_names) {
            std::cout << std::string("Table name: ") << table_name << std::endl;
            auto...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `create`

```
    {
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `createdb_createtable_test`

```

TEST_P(TestTxnTable, createdb_createtable_test) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `createtable_createtable`

```

TEST_P(TestTxnTable, createtable_createtable) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `createtable_dropdb_test`

```

TEST_P(TestTxnTable, createtable_dropdb_test) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `createtable_droptable_test`

```

TEST_P(TestTxnTable, createtable_droptable_test) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `createtable_wrong_conflicttype`

```
}
TEST_P(TestTxnTable, createtable_wrong_conflicttype) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## D

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Drop`

```
        // drop table
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `DropColumns`

```
        column_names.push_back("col2");
        status = txn4->DropColumns(*db_name, *table_name, column_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn4->DropDatabase("d...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `DropTable`

```
        // drop table
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `database`

```

        // drop database
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `drop`

```

        // drop table
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `dropdb_droptable_test`

```

TEST_P(TestTxnTable, dropdb_droptable_test) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `droptable_droptable_test`

```

TEST_P(TestTxnTable, droptable_droptable_test) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `droptable_wrong_conflicttype`

```

TEST_P(TestTxnTable, droptable_wrong_conflicttype) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## E

### `EXPECT_FALSE`

```
        Status status = txn2->CreateTable(*db_name, std::move(table_def), ConflictType::kReplace);
        EXPECT_FALSE(status.ok());
        status =...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn1->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
     ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def3);
        columns.emplace_back(column_def4);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `endl`

```
        for (const auto &table_name : table_names) {
            std::cout << std::string("Table name: ") << table_name << std::endl;
            auto...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## F

### `fail`

```
        //       |-----------------------|------------------------|
        //       t2                  create table (fail)        rollback

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `faile`

```
        //       |-------------|------------------------|
        //       t2         create table (faile)     rollback

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## G

### `GetTableInfo`

```
            std::cout << std::string("Table name: ") << table_name << std::endl;
            auto [table_info, table_status] = txn3->GetTableInfo(*db_...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnTable,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `InfinityContext`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.new_catalog_table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.new_catalog_table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `instance`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `ListTable`

```
        std::vector<std::string> table_names;
        status = txn3->ListTable(*db_name, table_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `list`

```

        // - list tables
        std::vector<std::string> table_names;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](table_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `make_unique`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `move`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        status = txn2->Creat...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnTable,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnTable,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `NewTxnManager`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `new_catalog`

```

module infinity_core:ut.new_catalog_table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `new_catalog_table`

```

module infinity_core:ut.new_catalog_table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `new_table_name`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto new_table_name = std::...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `new_txn_mgr`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## P

### `PrintAllDroppedKeys`

```
    new_txn_mgr->PrintAllKeyValue();
    new_txn_mgr->PrintAllDroppedKeys();
    PrintTransactionHistory();
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `PrintAllKeyValue`

```

        new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `PrintTransactionHistory`

```
    new_txn_mgr->PrintAllDroppedKeys();
    PrintTransactionHistory();
}
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `public`

```

class TestTxnTable : public BaseTestParamStr {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> column_names;
        column_names.push_back("col2");
        status = txn4->DropColumns(*db_name, *table_name, colum...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## R

### `RenameTable`

```
        // rename table
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `RollBackTxn`

```
        EXPECT_FALSE(status.ok());
        status = new_txn_mgr->RollBackTxn(txn2);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnTable, rename_table_test) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `rename_table_test`

```

TEST_P(TestTxnTable, rename_table_test) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `rollback`

```
        //       |-----------------------|------------------------|
        //       t2                  create table (fail)        rollback

```

[↑ Back to docs](table_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Status`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Success`

```
    auto table_def2 = TableDef::Make(db_name, new_table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    // Success rename
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `start`

```
        //       t2       drop(fail)  rollback
        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `storage`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `success`

```
    {
        //   t1    create table    commit (success)
        //   |--------|-------------|
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `sucess`

```
        //         |--------------------|-------------------------|
        //        t2                    drop db              commit (sucess)
     ...
```

[↑ Back to docs](table_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnTable, table_test1) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Table`

```

class TestTxnTable : public BaseTestParamStr {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `TestTxnTable`

```

class TestTxnTable : public BaseTestParamStr {};

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnTable,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `TransactionType`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table`

```

module infinity_core:ut.new_catalog_table;

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_def1`

```
        // create table tb1
        auto table_def1 = TableDef::Make(db_name, std::make_shared<std::string>("tb1"), std::make_shared<std::string>(), {...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_def2`

```
        // create table tb2
        auto table_def2 = TableDef::Make(db_name, std::make_shared<std::string>("tb2"), std::make_shared<std::string>(), {...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_def3`

```
        // create table tb3
        auto table_def3 = TableDef::Make(db_name, std::make_shared<std::string>("tb3"), std::make_shared<std::string>(), {...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_info`

```
            std::cout << std::string("Table name: ") << table_name << std::endl;
            auto [table_info, table_status] = txn3->GetTableInfo(*db_...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_name_`

```
            auto [table_info, table_status] = txn3->GetTableInfo(*db_name, table_name);
            std::cout << *table_info->table_name_ << std::endl...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_names`

```
        // - list tables
        std::vector<std::string> table_names;
        status = txn3->ListTable(*db_name, table_names);
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_status`

```
            std::cout << std::string("Table name: ") << table_name << std::endl;
            auto [table_info, table_status] = txn3->GetTableInfo(*db_...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_test1`

```

TEST_P(TestTxnTable, table_test1) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `table_test2`

```

TEST_P(TestTxnTable, table_test2) {
    using namespace infinity;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `tables`

```

        // - list tables
        std::vector<std::string> table_names;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `tb2`

```

        // create table tb2
        auto table_def2 = TableDef::Make(db_name, std::make_shared<std::string>("tb2"), std::make_shared<std::string>(), ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `tb3`

```

        // create table tb3
        auto table_def3 = TableDef::Make(db_name, std::make_shared<std::string>("tb3"), std::make_shared<std::string>(), ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `testing`

```
                         TestTxnTable,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `txn1`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `txn2`

```
        // create table
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    ...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `txn3`

```
        // drop table
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `txn4`

```
        // drop database
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `txn5`

```
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `txn6`

```
        // drop db1
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = t...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](table_ut_cpp_docs.md)


## V

### `Values`

```
                         TestTxnTable,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](table_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
