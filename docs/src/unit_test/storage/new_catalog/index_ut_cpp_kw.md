# Keywords Index: index_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/index_ut.cpp`
**Total Keywords:** 255

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def4);
        status = txn4->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnIndex, create_index_add_column) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](index_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnIndex : public BaseTestParamStr {};

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `BeginTxn`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](index_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn1);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `CreateIndex`

```
        // create index idx1
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `CreateTable`

```
        // create table
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `can`

```
        status = txn6->DropIndexByName(*db_name, *table_name, *index_name1, ConflictType::kError);
        EXPECT_FALSE(status.ok()); // column isn't ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `class`

```

class TestTxnIndex : public BaseTestParamStr {};

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `col3`

```
        std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128)),
        "col3",
    ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `col4`

```
        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column_def3`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column_def4`

```
        auto column_def3 = std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>());
    ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column_meta`

```
import :table_index_meta;
import :column_meta;
import :index_base;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column_names`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::strin...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `columns`

```

        // add columns
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `commit`

```
        // create index and drop db
        //  t1            create index   commit (success)
        //  |--------------|---------------|
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `const`

```

        for (const auto &index_name : index_names) {
            std::cout << std::string("Index name: ") << index_name << std::endl;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `cout`

```
        for (const auto &index_name : index_names) {
            std::cout << std::string("Index name: ") << index_name << std::endl;
        }
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `create`

```
    {
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `create_index_add_column`

```

TEST_P(TestTxnIndex, create_index_add_column) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `create_index_and_drop_db`

```

TEST_P(TestTxnIndex, create_index_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `create_index_and_drop_index`

```

TEST_P(TestTxnIndex, create_index_and_drop_index) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `create_index_and_drop_table`

```

TEST_P(TestTxnIndex, create_index_and_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `create_index_drop_column`

```

TEST_P(TestTxnIndex, create_index_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `create_index_rename_table`

```

TEST_P(TestTxnIndex, create_index_rename_table) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `createindex_wrong_conflicttype`

```

TEST_P(TestTxnIndex, createindex_wrong_conflicttype) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `DISABLED_SLOW_create_index_create_index`

```

TEST_P(TestTxnIndex, DISABLED_SLOW_create_index_create_index) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `DeferFn`

```
        std::vector<InitParameter *> index_param_list;
        DeferFn defer([&index_param_list]() {
            for (auto *param : index_param_list) ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `DropColumns`

```
        column_names.push_back(column_def1->name());
        status = txn4->DropColumns(*db_name, *table_name, column_names);
        EXPECT_FALSE(sta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kDropDB);
        Status status = txn5->DropDa...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `DropIndexByName`

```

        status = txn4->DropIndexByName(*db_name, *table_name, *index_name, ConflictType::kError);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `DropTable`

```
        // drop table
        auto *txn8 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        st...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `data_block`

```
import :txn_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `database`

```
    {
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kDropDB);
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `def`

```
import :index_bmp;
import :table_def;
import :defer_op;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `defer`

```
import :table_def;
import :defer_op;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `defer_op`

```
import :table_def;
import :defer_op;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `delete`

```
            for (auto *param : index_param_list) {
                delete param;
            }
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `drop`

```
    {
        // list and drop index
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropInd...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `drop_index_add_column`

```

TEST_P(TestTxnIndex, drop_index_add_column) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `drop_index_and_drop_db`

```

TEST_P(TestTxnIndex, drop_index_and_drop_db) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `drop_index_and_drop_index`

```

TEST_P(TestTxnIndex, drop_index_and_drop_index) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `drop_index_and_drop_table`

```

TEST_P(TestTxnIndex, drop_index_and_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `drop_index_and_rename_table`

```

TEST_P(TestTxnIndex, drop_index_and_rename_table) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `drop_index_drop_column`

```

TEST_P(TestTxnIndex, drop_index_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `dropindex_wrong_conflicttype`

```

TEST_P(TestTxnIndex, dropindex_wrong_conflicttype) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(*index_def1, *index_base);
    }
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        Status status = txn3->CreateIndex(*db_name, *table_name, index_def1, ConflictType::kInvalid);
        EXPECT_FALSE(status.ok());
        statu...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn1->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
     ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `EmbeddingDataType`

```
        2,
        std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128)),
        "...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `EmbeddingInfo`

```
        2,
        std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128)),
        "...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def3);
        columns.emplace_back(column_def4);
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `endl`

```
        for (const auto &index_name : index_names) {
            std::cout << std::string("Index name: ") << index_name << std::endl;
        }
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `existed`

```
        status = txn6->DropIndexByName(*db_name, *table_name, *index_name1, ConflictType::kError);
        EXPECT_FALSE(status.ok()); // column isn't ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](index_ut_cpp_docs.md)


## F

### `fail`

```
        // create index and drop db
        //  t1            create index   commit (fail)
        //  |--------------|---------------|
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `file_name`

```
    auto index_name = std::make_shared<std::string>("idx1");
    auto index_base = IndexSecondary::Make(index_name, std::make_shared<std::string>(), "...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `find`

```
        status = txn6->DropIndexByName(*db_name, *table_name, *index_name1, ConflictType::kError);
        EXPECT_FALSE(status.ok()); // column isn't ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `fulltext`

```
    {
        // create fulltext index idx2
        auto index_name2 = std::make_shared<std::string>("idx2");
```

[↑ Back to docs](index_ut_cpp_docs.md)


## G

### `GetIndexBase`

```

        std::tie(index_def1, status) = index_meta->GetIndexBase();
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn3_1->GetTableIndexMeta(*db_name, *table_name, *index_name, db_meta, table_meta, index_meta, ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `get`

```
    {
        // get index def
        auto *txn3_1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get index"), TransactionType::kRead);
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_ut_cpp_docs.md)


## H

### `hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnIndex,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `Index`

```

class TestTxnIndex : public BaseTestParamStr {};

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `IndexBase`

```
        auto *txn3_1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get index"), TransactionType::kRead);
        std::shared_ptr<IndexBase> i...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `IndexFullText`

```
        auto index_name2 = std::make_shared<std::string>("idx2");
        auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::str...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `IndexHnsw`

```
        index_param_list.push_back(new InitParameter("metric", "l2"));
        auto index_def3 = IndexHnsw::Make(index_name3, std::make_shared<std::st...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name = std::make_shared<std::string>("idx1");
    auto index_base = IndexSecondary::Make(index_name, std::make_shared<std::string>(), "...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `InfinityContext`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `InitParameter`

```
        auto index_name3 = std::make_shared<std::string>("idx3");
        std::vector<InitParameter *> index_param_list;
        DeferFn defer([&index...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `idx1`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto index_name = std::make...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `idx2`

```
    {
        // create fulltext index idx2
        auto index_name2 = std::make_shared<std::string>("idx2");
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `idx3`

```
    {
        // create hnsw index idx3
        auto index_name3 = std::make_shared<std::string>("idx3");
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index`

```

module infinity_core:ut.index;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_base`

```
import :column_meta;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :table_def;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_def1`

```
        auto *txn3_1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get index"), TransactionType::kRead);
        std::shared_ptr<IndexBase> i...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_def2`

```
        auto index_name2 = std::make_shared<std::string>("idx2");
        auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::str...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_def3`

```
        index_param_list.push_back(new InitParameter("metric", "l2"));
        auto index_def3 = IndexHnsw::Make(index_name3, std::make_shared<std::st...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn3_1->GetTableIndexMeta(*db_name, *table_name, *index_name, db...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_meta`

```
import :table_meta;
import :table_index_meta;
import :column_meta;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_name`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto index_name = std::make...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_name1`

```
        // create secondary index idx1
        auto index_name1 = std::make_shared<std::string>("idx1");
        auto index_def1 = IndexSecondary::Mak...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_name2`

```
        // create fulltext index idx2
        auto index_name2 = std::make_shared<std::string>("idx2");
        auto index_def2 = IndexFullText::Make(...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_name3`

```
        // create hnsw index idx3
        auto index_name3 = std::make_shared<std::string>("idx3");
        std::vector<InitParameter *> index_param_l...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_names`

```

        std::vector<std::string> index_names;
        Status status = txn4->ListIndex(*db_name, *table_name, index_names);
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_param_list`

```
        auto index_name3 = std::make_shared<std::string>("idx3");
        std::vector<InitParameter *> index_param_list;
        DeferFn defer([&index...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_test1`

```

TEST_P(TestTxnIndex, index_test1) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `index_test2`

```

TEST_P(TestTxnIndex, index_test2) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.index;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.index;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `instance`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `isn`

```
        status = txn6->DropIndexByName(*db_name, *table_name, *index_name1, ConflictType::kError);
        EXPECT_FALSE(status.ok()); // column isn't ...
```

[↑ Back to docs](index_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `List`

```
        std::vector<std::string> index_names;
        Status status = txn4->ListIndex(*db_name, *table_name, index_names);
        EXPECT_TRUE(status....
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `ListIndex`

```
        std::vector<std::string> index_names;
        Status status = txn4->ListIndex(*db_name, *table_name, index_names);
        EXPECT_TRUE(status....
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `list`

```
    {
        // list and drop index
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropInd...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](index_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `make_unique`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `metric`

```
        });
        index_param_list.push_back(new InitParameter("metric", "l2"));
        auto index_def3 = IndexHnsw::Make(index_name3, std::make_sh...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `move`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn2...
```

[↑ Back to docs](index_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `NewTxnManager`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `new`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `new_table_name`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto new_table_name = std::make_shared<std::string>("tb2");
    auto table_def = Table...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `new_txn_mgr`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```

        new_txn_mgr->PrintAllKeyValue();
    }
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `param`

```
        auto index_name3 = std::make_shared<std::string>("idx3");
        std::vector<InitParameter *> index_param_list;
        DeferFn defer([&index...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `public`

```

class TestTxnIndex : public BaseTestParamStr {};

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `push_back`

```
        });
        index_param_list.push_back(new InitParameter("metric", "l2"));
        auto index_def3 = IndexHnsw::Make(index_name3, std::make_sh...
```

[↑ Back to docs](index_ut_cpp_docs.md)


## R

### `RenameTable`

```
        // rename
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename"), TransactionType::kRenameTable);
        status =...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `RollBackTxn`

```
        EXPECT_FALSE(status.ok());
        status = new_txn_mgr->RollBackTxn(txn3);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnIndex, create_index_rename_table) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `rollback`

```
        // create index and drop db
        //                             t1                     create index (fail) rollback
        //             ...
```

[↑ Back to docs](index_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `Status`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `size`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(index_names.size(), 3);
        for (const auto &index_name : index_names) {
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `storage`

```
    using namespace infinity;
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `success`

```
        // create index and drop db
        //  t1            create index   commit (success)
        //  |--------------|---------------|
```

[↑ Back to docs](index_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnIndex, index_test1) {
    using namespace infinity;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> index_meta;
        std::string table_key;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> index_meta;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `TestTxnIndex`

```

class TestTxnIndex : public BaseTestParamStr {};

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnIndex,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `TransactionType`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `table`

```
import :db_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `table_def`

```
import :index_bmp;
import :table_def;
import :defer_op;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :column_meta;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `tb2`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto new_table_name = std::make_shared<std::string>("tb2");
    auto table_def = Table...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `testing`

```
                         TestTxnIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `tie`

```

        std::tie(index_def1, status) = index_meta->GetIndexBase();
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn1`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn2`

```
        // create table
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    ...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn3`

```
        // create index idx1
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn3_1`

```
        // get index def
        auto *txn3_1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get index"), TransactionType::kRead);
        std...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn4`

```
        // list and drop index
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn5`

```
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kDropDB);
        Sta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn6`

```
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Statu...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn7`

```
        // drop database
        auto *txn7 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn8`

```
        // drop table
        auto *txn8 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        st...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn9`

```
        // drop database
        auto *txn9 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        statu...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :data_block;
```

[↑ Back to docs](index_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](index_ut_cpp_docs.md)


## V

### `Values`

```
                         TestTxnIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_CON...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](index_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
