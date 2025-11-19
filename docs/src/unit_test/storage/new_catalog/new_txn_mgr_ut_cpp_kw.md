# Keywords Index: new_txn_mgr_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/new_txn_mgr_ut.cpp`
**Total Keywords:** 222

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Append`

```
                col1->Initialize();
                col1->AppendValue(Value::MakeInt(1));
                col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `AppendValue`

```
                col1->Initialize();
                col1->AppendValue(Value::MakeInt(1));
                col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `abc`

```
                col2->Initialize();
                col2->AppendValue(Value::MakeVarchar("abc"));
                col2->AppendValue(Value::MakeVarchar...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
                col2->AppendValue(Value::MakeVarchar("abc"));
                col2->AppendValue(Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
   ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `append`

```
        for (size_t loop_i = 0; loop_i < loop_num; ++loop_i) {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `auto`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `BeginTS`

```

        txn1_begin_ts = txn->BeginTS();
        status = new_txn_mgr->CommitTxn(txn, &txn1_commit_ts);
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `BeginTxn`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `back`

```

        begin_tss.push_back(txn1_begin_ts);
        commit_tss.push_back(txn1_commit_ts);
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `before`

```
            } else {
                // LOG_INFO("std::thread 2: start to insert, before rollback");
                status = new_txn_mgr->RollBackTxn...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `begin_tss`

```

    std::vector<TxnTimeStamp> begin_tss;
    std::vector<TxnTimeStamp> commit_tss;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `ColumnDef`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `ColumnVector`

```
            {
                auto col1 = ColumnVector::Make(column_def1->type());
                col1->Initialize();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `CommitTxn`

```
        txn1_begin_ts = txn->BeginTS();
        status = new_txn_mgr->CommitTxn(txn, &txn1_commit_ts);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `ConflictType`

```

        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `ConstraintType`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Create`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `CreateDatabase`

```

        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `CreateTable`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
       ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `CurrentTS`

```

    EXPECT_EQ(new_txn_mgr->CurrentTS(), new_txn_mgr->PrepareCommitTS());
}
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `check`

```

TEST_F(TestTxnManagerTest, test_check_txns) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `check_empty`

```

    auto check_empty = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check empty"), TransactionType::kRead);
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `check_txn`

```

TEST_F(TestTxnManagerTest, test_check_txns) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `check_txn_ptrs`

```
        //        TxnTimeStamp fake_commit_ts = new_txn_mgr->CurrentTS() + 1;
        std::vector<std::shared_ptr<NewTxn>> check_txn_ptrs = new_txn_mg...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `check_txns`

```

TEST_F(TestTxnManagerTest, test_check_txns) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `class`

```

class TestTxnManagerTest : public NewBaseTestNoParam {
public:
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `col1`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `column_def1`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `commit`

```
    std::vector<TxnTimeStamp> begin_tss;
    std::vector<TxnTimeStamp> commit_tss;
    {
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `commit_tss`

```
    std::vector<TxnTimeStamp> begin_tss;
    std::vector<TxnTimeStamp> commit_tss;
    {
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `cout`

```
        worker_threads.push_back(std::thread([&, thread_i] {
            std::cout << "std::thread " << thread_i << " start" << std::endl;
           ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `create`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## D

### `DataBlock`

```

        auto input_block = std::make_shared<DataBlock>();
        {
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `DataType`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Done`

```
                    }
                    LOG_TRACE(fmt::format("std::thread: {}, txn_id: {} Done", thread_i, txn_id));
                }
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rollback txn"), TransactionType::kDropDB);
        Status status = txn->DropD...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `DropTable`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
           ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Dummy`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("txn1"), TransactionType::kDummy);
        status = txn1->Dummy();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `db1`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<std::string> db_name = std::m...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `db2`

```
        {
            auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db2"), TransactionType::kDropDB);
            status = tx...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `db_name`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<std::string> db_name = std::m...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `drop`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Status status = txn->DropDatab...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    EXPECT_GE(commit_tss[1], commit_tss[0]);
    EXPECT_EQ(begin_tss[1], commit_tss[1]);

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        status = new_txn_mgr->CommitTxn(txn, &txn4_commit_ts);
        EXPECT_FALSE(status.ok());

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `EXPECT_GE`

```

    EXPECT_GE(commit_tss[1], commit_tss[0]);
    EXPECT_EQ(begin_tss[1], commit_tss[1]);
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `EXPECT_LE`

```

    EXPECT_LE(new_txn_mgr->CurrentTS(), new_txn_mgr->PrepareCommitTS());
}
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `EXPECT_LT`

```
    }
    EXPECT_LT(begin_tss[0], commit_tss[0]);

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `else`

```
                                fmt::format("std::thread: {}, txn_id: {}, CreateDatabase CommitTxn failed: {}", thread_i, txn_id, status.message()));
...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `empty`

```

    auto check_empty = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check empty"), TransactionType::kRead);
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `endl`

```
        worker_threads.push_back(std::thread([&, thread_i] {
            std::cout << "std::thread " << thread_i << " start" << std::endl;
           ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## F

### `Finalize`

```
            }
            input_block->Finalize();
        }
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Finish`

```

        LOG_INFO("Finish thread: create / drop table");
    }));
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `failed`

```
                            LOG_WARN(
                                fmt::format("std::thread: {}, txn_id: {}, CreateDatabase CommitTxn failed: {}", ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `fake_commit_ts`

```
    auto get_check_txns = [&](NewTxn *txn) {
        //        TxnTimeStamp fake_commit_ts = new_txn_mgr->CurrentTS() + 1;
        std::vector<std::sh...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `fmt`

```
                    TransactionID txn_id = txn->TxnID();
                    LOG_TRACE(fmt::format("std::thread: {}, txn_id: {} CreateDatabase", threa...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `format`

```
                    TransactionID txn_id = txn->TxnID();
                    LOG_TRACE(fmt::format("std::thread: {}, txn_id: {} CreateDatabase", threa...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## G

### `GetCheckCandidateTxns`

```
        //        TxnTimeStamp fake_commit_ts = new_txn_mgr->CurrentTS() + 1;
        std::vector<std::shared_ptr<NewTxn>> check_txn_ptrs = new_txn_mg...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `get`

```

    auto get_check_txns = [&](NewTxn *txn) {
        //        TxnTimeStamp fake_commit_ts = new_txn_mgr->CurrentTS() + 1;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `get_check_txns`

```

    auto get_check_txns = [&](NewTxn *txn) {
        //        TxnTimeStamp fake_commit_ts = new_txn_mgr->CurrentTS() + 1;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `InfinityContext`

```
TEST_F(TestTxnManagerTest, test_ts) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::sh...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Initialize`

```
        {
            // Initialize input block
            {
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `InsertVector`

```
                col1->AppendValue(Value::MakeInt(2));
                input_block->InsertVector(col1, 0);
            }
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.new_txn_mgr;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.new_txn_mgr;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `input`

```

        auto input_block = std::make_shared<DataBlock>();
        {
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `input_block`

```

        auto input_block = std::make_shared<DataBlock>();
        {
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `insert`

```

TEST_F(TestTxnManagerTest, test_parallel_insert_table) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_ma...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `instance`

```
TEST_F(TestTxnManagerTest, test_ts) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::sh...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## J

### `join`

```
    for (size_t thread_i = 0; thread_i < thread_num; ++thread_i) {
        worker_threads[thread_i].join();
    }
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `LOG_ERROR`

```
                    } else {
                        LOG_ERROR(fmt::format("std::thread: {}, DropDatabase failed: {}", thread_i, status.message()));
 ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `LOG_INFO`

```
                EXPECT_TRUE(status.ok());
                //                LOG_INFO("std::thread: create table success");
            }
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `LOG_TRACE`

```
                    TransactionID txn_id = txn->TxnID();
                    LOG_TRACE(fmt::format("std::thread: {}, txn_id: {} CreateDatabase", threa...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `LOG_WARN`

```
                        if (!status.ok()) {
                            LOG_WARN(
                                fmt::format("std::thread: {}, txn_id...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `LogicalType`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :table_def;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `loop_i`

```
            std::cout << "std::thread " << thread_i << " start" << std::endl;
            for (size_t loop_i = 0; loop_i < loop_num; ++loop_i) {
     ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `loop_num`

```
    size_t thread_num = 2;
    size_t loop_num = 1280;
    std::vector<std::thread> worker_threads;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## M

### `Make`

```

        auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `MakeInt`

```
                col1->Initialize();
                col1->AppendValue(Value::MakeInt(1));
                col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `MakeVarchar`

```
                col2->Initialize();
                col2->AppendValue(Value::MakeVarchar("abc"));
                col2->AppendValue(Value::MakeVarchar...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `make_shared`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<std::string> db_name = std::m...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `make_unique`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `message`

```
                            LOG_WARN(
                                fmt::format("std::thread: {}, txn_id: {}, CreateDatabase CommitTxn failed: {}", ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `move`

```
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
                Statu...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## N

### `NewBaseTestNoParam`

```

class TestTxnManagerTest : public NewBaseTestNoParam {
public:
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `NewTxn`

```
TEST_F(TestTxnManagerTest, test_ts) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::sh...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `NewTxnManager`

```
TEST_F(TestTxnManagerTest, test_ts) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::sh...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `new_txn`

```

module infinity_core:ut.new_txn_mgr;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `new_txn_manager`

```
import :status;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `new_txn_mgr`

```

module infinity_core:ut.new_txn_mgr;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## P

### `PrepareCommitTS`

```

    EXPECT_EQ(new_txn_mgr->CurrentTS(), new_txn_mgr->PrepareCommitTS());
}
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `public`

```

class TestTxnManagerTest : public NewBaseTestNoParam {
public:
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `push_back`

```

        begin_tss.push_back(txn1_begin_ts);
        commit_tss.push_back(txn1_commit_ts);
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## R

### `RollBackTxn`

```
        txn3_begin_ts = txn->BeginTS();
        status = new_txn_mgr->RollBackTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `read`

```
        TxnTimeStamp txn2_commit_ts = 0;
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("read txn"), TransactionType::kRead);...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `return`

```
        }
        return check_txns;
    };
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `rollback`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rollback txn"), TransactionType::kDropDB);
        Status status = txn->Drop...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `rolled`

```
                EXPECT_TRUE(status.ok());
                // LOG_INFO(fmt::format("std::thread 1: insert rolled back"));
            }
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Status`

```

        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `set`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `shared_ptr`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<std::string> db_name = std::m...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `size`

```

    size_t thread_num = 2;
    size_t loop_num = 1280;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `size_t`

```

    size_t thread_num = 2;
    size_t loop_num = 1280;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `start`

```
        worker_threads.push_back(std::thread([&, thread_i] {
            std::cout << "std::thread " << thread_i << " start" << std::endl;
           ...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `status`

```

import :status;
import :new_txn_manager;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `status1`

```
    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
    Status status1 = txn->CreateDatabas...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `std`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<std::string> db_name = std::m...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `storage`

```
TEST_F(TestTxnManagerTest, test_ts) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::sh...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `string`

```
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
    std::shared_ptr<std::string> db_name = std::m...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `success`

```
                        } else {
                            LOG_TRACE(fmt::format("std::thread: {}, txn_id: {}, CreateDatabase CommitTxn success", th...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(TestTxnManagerTest, test_ts) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `TableDef`

```

        auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `TestTxnManagerTest`

```

class TestTxnManagerTest : public NewBaseTestNoParam {
public:
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `TransactionID`

```
                    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
                    Tra...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `TransactionType`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `TxnID`

```
                    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
                    Tra...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `TxnTimeStamp`

```

    std::vector<TxnTimeStamp> begin_tss;
    std::vector<TxnTimeStamp> commit_tss;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `table`

```
import :logger;
import :table_def;
import :data_block;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `table_def`

```
import :logger;
import :table_def;
import :data_block;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `test_check_txns`

```

TEST_F(TestTxnManagerTest, test_check_txns) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `test_parallel_insert_table`

```

TEST_F(TestTxnManagerTest, test_parallel_insert_table) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_ma...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `test_parallel_ts`

```

TEST_F(TestTxnManagerTest, test_parallel_ts) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `test_ts`

```

TEST_F(TestTxnManagerTest, test_ts) {
    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `third_party`

```
import :txn_state;
import third_party;
import :logger;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `thread`

```

    size_t thread_num = 2;
    size_t loop_num = 1280;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `thread_i`

```

    for (size_t thread_i = 0; thread_i < thread_num; ++thread_i) {
        worker_threads.push_back(std::thread([&, thread_i] {
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `thread_num`

```

    size_t thread_num = 2;
    size_t loop_num = 1280;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn`

```

module infinity_core:ut.new_txn_mgr;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn1`

```
    {
        TxnTimeStamp txn1_begin_ts = 0;
        TxnTimeStamp txn1_commit_ts = 0;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn1_begin_ts`

```
    {
        TxnTimeStamp txn1_begin_ts = 0;
        TxnTimeStamp txn1_commit_ts = 0;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn1_commit_ts`

```
        TxnTimeStamp txn1_begin_ts = 0;
        TxnTimeStamp txn1_commit_ts = 0;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn2`

```
    {
        TxnTimeStamp txn2_begin_ts = 0;
        TxnTimeStamp txn2_commit_ts = 0;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn2_begin_ts`

```
    {
        TxnTimeStamp txn2_begin_ts = 0;
        TxnTimeStamp txn2_commit_ts = 0;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn2_commit_ts`

```
        TxnTimeStamp txn2_begin_ts = 0;
        TxnTimeStamp txn2_commit_ts = 0;
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::strin...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn3`

```
    {
        TxnTimeStamp txn3_begin_ts = 0;
        // TxnTimeStamp txn3_commit_ts = 0;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn3_begin_ts`

```
    {
        TxnTimeStamp txn3_begin_ts = 0;
        // TxnTimeStamp txn3_commit_ts = 0;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn3_commit_ts`

```
        TxnTimeStamp txn3_begin_ts = 0;
        // TxnTimeStamp txn3_commit_ts = 0;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn4_begin_ts`

```
    {
        TxnTimeStamp txn4_begin_ts = 0;
        TxnTimeStamp txn4_commit_ts = 0;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn4_commit_ts`

```
        TxnTimeStamp txn4_begin_ts = 0;
        TxnTimeStamp txn4_commit_ts = 0;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn_id`

```
                    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
                    Tra...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `txn_state`

```
import :new_txn;
import :txn_state;
import third_party;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## V

### `Value`

```
                col1->Initialize();
                col1->AppendValue(Value::MakeInt(1));
                col1->AppendValue(Value::MakeInt(2));
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `worker_threads`

```
    size_t loop_num = 1280;
    std::vector<std::thread> worker_threads;

```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_mgr_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
