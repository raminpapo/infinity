# Keywords Index: cleanup_internal_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/cleanup_internal_ut.cpp`
**Total Keywords:** 276

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Append`

```
            for (size_t i = 0; i < block_row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < block_row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
            input_block->InsertVec...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `abcdefghijklmnoprstuvwxyz`

```
            Status status =
                txn->Import(*db_name, *table_name, {make_input_block(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmn...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `absolute`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `append`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            Status status...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `append_to_col`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v) {
            for (u32 i = 0; i...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `auto`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnCleanupInternal : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `BeginTxn`

```
    void Cleanup() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status s...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :status;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `block_row_cnt`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    size_t block_row_cnt = 8192...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn_store;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `CheckFilePaths`

```

        CheckFilePaths(delete_file_paths_, exist_file_paths_);
    }
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Checkpoint`

```

    void Checkpoint() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Cleanup`

```

class TestTxnCleanupInternal : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `ColumnVector`

```
        auto make_column = [&](const Value &v) {
            auto col = ColumnVector::Make(std::make_shared<DataType>(v.type()));
            col->Ini...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr_->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Compact`

```
    {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
        Status status;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = tx...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `CreateDatabase`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = tx...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `CreateIndex`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(fmt::format("create index {}", *index_base->index_name_)),
                  ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `CreateTable`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            St...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `checkpoint`

```
    void Checkpoint() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
    ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `class`

```

class TestTxnCleanupInternal : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `cleanup`

```

module infinity_core:ut.cleanup_internal;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `cleanup_internal`

```

module infinity_core:ut.cleanup_internal;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `column_names`

```

        std::vector<std::string> column_names = {column_def2->name_};
        status = txn->DropColumns(*db_name, *table_name, column_names);
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_compact) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `config_path`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `create`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status s...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `create_index`

```

    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## D

### `DataBlock`

```
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataBlock>();
        auto make_column...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `DropColumns`

```
        std::vector<std::string> column_names = {column_def2->name_};
        status = txn->DropColumns(*db_name, *table_name, column_names);
        ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `DropDatabase`

```

            status = txn->DropDatabase(*db_name, ConflictType::kError);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `DropIndexByName`

```
            EXPECT_TRUE(status.ok());
            status = txn->DropIndexByName(*db_name, *table_name, *index_name1, ConflictType::kError);
          ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `DropTable`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
            Status...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `DumpMemIndex`

```
    auto dump_index = [&](const std::string &index_name) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("dump index"), Tra...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `db1`

```
TEST_P(TestTxnCleanupInternal, test_cleanup_db) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `db_name`

```
TEST_P(TestTxnCleanupInternal, test_cleanup_db) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `default_db`

```
TEST_P(TestTxnCleanupInternal, test_cleanup_table) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `delete_file_paths_`

```
    WalManager *wal_manager_;
    std::vector<std::string> delete_file_paths_;
    std::vector<std::string> exist_file_paths_;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `drop`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `dump`

```
    };
    auto dump_index = [&](const std::string &index_name) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("dump index...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `dump_index`

```
    };
    auto dump_index = [&](const std::string &index_name) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("dump index...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        size_t kv_num = new_txn_mgr_->KeyValueNum();
        EXPECT_EQ(kv_num, 3);

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->Cleanup();
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr_->CommitTxn(txn);
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `exist_file_paths_`

```
    std::vector<std::string> delete_file_paths_;
    std::vector<std::string> exist_file_paths_;
};
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `false`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn-...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `file_name`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `filesystem`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `fmt`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(f...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `format`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(f...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## G

### `GetColumnFilePaths`

```

        Status status = txn->GetColumnFilePaths(*db_name, *table_name, column_def2->name_, delete_file_paths_);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `GetDBFilePaths`

```

            Status status = txn->GetDBFilePaths(*db_name, delete_file_paths_);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `GetParam`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `GetSegmentIndexFilepaths`

```
        {
            Status status = txn->GetSegmentIndexFilepaths(*db_name, *table_name, index_name, segment_id, delete_file_paths_);
            EX...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `GetTableFilePaths`

```

            status = txn->GetTableFilePaths(*db_name, *table_name, exist_file_paths_);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `GetTableIndexFilePaths`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
            Status status = ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCleanupInternal,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Import`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            Status status...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `IndexBase`

```

    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `IndexFullText`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `InfinityContext`

```

        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Init`

```

    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `InitPhase1`

```
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::instance().InitPha...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Initialize`

```
            auto col = ColumnVector::Make(std::make_shared<DataType>(v.type()));
            col->Initialize();
            for (size_t i = 0; i < blo...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `InsertVector`

```
            auto col1 = make_column(v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :status;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_def1`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_def2`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;
import :wal_manager;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_name`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_name1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_name2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_name_`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(f...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.cleanup_internal;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.cleanup_internal;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `input`

```
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataB...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `input_block`

```
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataB...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `instance`

```

        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `into`

```
TEST_P(TestTxnCleanupInternal, test_cleanup_drop_index_and_checkpoint_and_restart) {
    // move it into restart test
    using namespace infinity;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `KeyValueNum`

```

        size_t kv_num = new_txn_mgr_->KeyValueNum();
        EXPECT_EQ(kv_num, 3);
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `kv_num`

```

        size_t kv_num = new_txn_mgr_->KeyValueNum();
        EXPECT_EQ(kv_num, 3);
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `LastCheckpointTS`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn-...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `MakeInt`

```
            Status status =
                txn->Import(*db_name, *table_name, {make_input_block(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmn...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `MakeVarchar`

```
            Status status =
                txn->Import(*db_name, *table_name, {make_input_block(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmn...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `make_column`

```
        auto input_block = std::make_shared<DataBlock>();
        auto make_column = [&](const Value &v) {
            auto col = ColumnVector::Make(s...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `make_input_block`

```
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataB...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `make_shared`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `make_unique`

```
    void Cleanup() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status s...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `maybe_unused`

```
    }
    [[maybe_unused]] auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr_->BeginTxn(std::mak...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `merge`

```

    auto merge_index = [&](SegmentID segment_id, const std::string &index_name) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::st...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `merge_index`

```

    auto merge_index = [&](SegmentID segment_id, const std::string &index_name) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::st...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `move`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            Status statu...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `my_file_name`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnCleanupInternal,
                         ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_CONFIG_PATH, BaseTestParamSt...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnCleanupInternal,
                         ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_CONFIG_PATH, BaseTestParamSt...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `NewTxnManager`

```
protected:
    NewTxnManager *new_txn_mgr_;
    WalManager *wal_manager_;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `name_`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(f...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `new_txn_mgr_`

```

        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `new_txn_store`

```
import :new_txn;
import :new_txn_store;
import :buffer_obj;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `nullptr`

```

        new_txn_mgr_ = nullptr;
        BaseTestParamStr::TearDown();
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```
    auto merge_index = [&](SegmentID segment_id, const std::string &index_name) {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::str...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `override`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```
    void TearDown() override {
        new_txn_mgr_->PrintAllKeyValue();

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `protected`

```

protected:
    NewTxnManager *new_txn_mgr_;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `public`

```

class TestTxnCleanupInternal : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `restart`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_drop_index_and_checkpoint_and_restart) {
    // move it into restart test
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `SegmentID`

```
    size_t block_row_cnt = 8192;
    SegmentID segment_id = 0;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `SetUp`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status status = txn->Cleanup(...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `segment_id`

```
    size_t block_row_cnt = 8192;
    SegmentID segment_id = 0;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `shared_ptr`

```
TEST_P(TestTxnCleanupInternal, test_cleanup_db) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `size_t`

```

        size_t kv_num = new_txn_mgr_->KeyValueNum();
        EXPECT_EQ(kv_num, 3);
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `status`

```
import :ut.base_test;
import :status;
import :new_catalog;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `std`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `storage`

```

        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `string`

```
    void Init() {
        auto config_path = std::make_shared<std::string>(std::filesystem::absolute(GetParam()));
        infinity::InfinityContext::...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_db) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        new_txn_mgr_->PrintAllKeyValue();
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `TestTxnCleanupInternal`

```

class TestTxnCleanupInternal : public BaseTestParamStr {
public:
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCleanupInternal,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `TransactionType`

```
    void Cleanup() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status s...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `test_cleanup_compact`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_compact) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `test_cleanup_db`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_db) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `test_cleanup_drop_column`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_drop_column) {
    using namespace infinity;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `test_cleanup_drop_index_and_checkpoint_and_restart`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_drop_index_and_checkpoint_and_restart) {
    // move it into restart test
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `test_cleanup_index`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_index) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `test_cleanup_optimize`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_optimize) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `test_cleanup_table`

```

TEST_P(TestTxnCleanupInternal, test_cleanup_table) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `testing`

```
                         TestTxnCleanupInternal,
                         ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_CONFIG_PATH, BaseTestParamSt...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## U

### `UnInit`

```

    void UnInit() {
        new_txn_mgr_->PrintAllKeyValue();
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## V

### `Value`

```
    void TearDown() override {
        new_txn_mgr_->PrintAllKeyValue();

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Values`

```
                         TestTxnCleanupInternal,
                         ::testing::Values(BaseTestParamStr::NEW_VFS_OFF_CONFIG_PATH, BaseTestParamSt...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `void`

```
public:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `WalManager`

```
    NewTxnManager *new_txn_mgr_;
    WalManager *wal_manager_;
    std::vector<std::string> delete_file_paths_;
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `wal_manager`

```
import :index_emvb;
import :wal_manager;

```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `wal_manager_`

```
        new_txn_mgr_ = infinity::InfinityContext::instance().storage()->new_txn_manager();
        wal_manager_ = infinity::InfinityContext::instance(...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_internal_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
