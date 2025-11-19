# Keywords Index: database_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/database_ut.cpp`
**Total Keywords:** 149

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `auto`

```
        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        // s...
```

[↑ Back to docs](database_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnDatabase : public BaseTestParamStr {};

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `BeginTxn`

```
        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        // s...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](database_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `Check`

```

        // Check if db1 exists
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `CommitTxn`

```

        status = new_txn_mgr->CommitTxn(txn1);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `ConflictType`

```

        Status status = txn1->CreateDatabase("db1", ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `Create`

```

    // Create db conflict

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `CreateDatabase`

```

        Status status = txn1->CreateDatabase("db1", ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `c_str`

```
        EXPECT_TRUE(db_status.ok());
        EXPECT_STREQ(db_info->db_name_->c_str(), "db1");
        status = new_txn_mgr->CommitTxn(txn3);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `check`

```
        // Check if db1 exists
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `class`

```

class TestTxnDatabase : public BaseTestParamStr {};

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `commit`

```
    {
        //    t1      create      commit (success)
        //    |----------|---------|
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `conflict`

```

    // Create db conflict

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `create`

```

TEST_P(TestTxnDatabase, createdb_createdb_test) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `createdb_createdb_test`

```

TEST_P(TestTxnDatabase, createdb_createdb_test) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `createdb_dropdb_test`

```

TEST_P(TestTxnDatabase, createdb_dropdb_test) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `createdb_wrong_conflicttype`

```

TEST_P(TestTxnDatabase, createdb_wrong_conflicttype) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)


## D

### `Drop`

```
        // drop db1
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = t...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn4->DropDatabase("d...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `data_block`

```
import :txn_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `database`

```

module infinity_core:ut.database;

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db1`

```

        Status status = txn1->CreateDatabase("db1", ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db2`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        // drop db2
        auto *txn3...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db_info`

```
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        auto [db_info, db_status] = txn...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db_info2`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        auto [db_info2, db_status1] = t...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db_name_`

```
        EXPECT_TRUE(db_status.ok());
        EXPECT_STREQ(db_info->db_name_->c_str(), "db1");
        status = new_txn_mgr->CommitTxn(txn3);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db_status`

```
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        auto [db_info, db_status] = txn...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db_status1`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        auto [db_info2, db_status1] = t...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db_test2`

```

TEST_P(TestTxnDatabase, db_test2) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `db_test3`

```

TEST_P(TestTxnDatabase, db_test3) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `drop`

```

        // drop db1
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `dropdb_dropdb_test`

```

TEST_P(TestTxnDatabase, dropdb_dropdb_test) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `dropdb_wrong_conflicttype`

```

TEST_P(TestTxnDatabase, dropdb_wrong_conflicttype) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `duplicated`

```

        // create duplicated db1 with error
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::k...
```

[↑ Back to docs](database_ut_cpp_docs.md)


## E

### `EXPECT_FALSE`

```
        status = txn2->CreateDatabase("db1", ConflictType::kError, std::make_shared<std::string>());
        EXPECT_FALSE(status.ok());

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        EXPECT_TRUE(db_status.ok());
        EXPECT_STREQ(db_info->db_name_->c_str(), "db1");
        status = new_txn_mgr->CommitTxn(txn3);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn1->CreateDatabase("db1", ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `error`

```
    {
        // drop with error
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `exists`

```

        // Check if db1 exists
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;

```

[↑ Back to docs](database_ut_cpp_docs.md)


## F

### `fail`

```
        //       |----------------------|
        //       t2                  create(fail)

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_ut_cpp_docs.md)


## G

### `GetDatabaseInfo`

```
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        auto [db_info, db_status] = txn...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](database_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnDatabase,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `InfinityContext`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `ignore`

```

        // drop with ignore
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.database;

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.database;

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `instance`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](database_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](database_ut_cpp_docs.md)


## M

### `make_shared`

```

        Status status = txn1->CreateDatabase("db1", ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `make_unique`

```
        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        // s...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](database_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnDatabase,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnDatabase,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `NewTxnManager`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `new_txn_mgr`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `nullptr`

```
        auto [db_info2, db_status1] = txn5->GetDatabaseInfo("db1");
        EXPECT_TRUE(db_info2 == nullptr);
        EXPECT_FALSE(db_status1.ok());
```

[↑ Back to docs](database_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```
    }
    new_txn_mgr->PrintAllKeyValue();
}
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `public`

```

class TestTxnDatabase : public BaseTestParamStr {};

```

[↑ Back to docs](database_ut_cpp_docs.md)


## R

### `RollBackTxn`

```

        status = new_txn_mgr->RollBackTxn(txn2);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `rollback`

```
        //       |-------------------|----------|
        //       t2               drop(fail)  rollback
        // start txn1
```

[↑ Back to docs](database_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `Status`

```

        Status status = txn1->CreateDatabase("db1", ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `start`

```

        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `std`

```
        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        // s...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `storage`

```

    NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `string`

```
        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        // s...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `success`

```
    {
        //    t1      create      commit (success)
        //    |----------|---------|
```

[↑ Back to docs](database_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnDatabase, createdb_createdb_test) {
    using namespace infinity;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `TestTxnDatabase`

```

class TestTxnDatabase : public BaseTestParamStr {};

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnDatabase,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `TransactionType`

```
        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        // s...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `testing`

```
                         TestTxnDatabase,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `txn1`

```

        // start txn1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `txn2`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        // start txn2
        auto...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `txn3`

```
        // Check if db1 exists
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `txn4`

```
        // drop db1
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = t...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `txn5`

```
        // Check if db1 exists
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        ...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :data_block;
```

[↑ Back to docs](database_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](database_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](database_ut_cpp_docs.md)


## V

### `Values`

```
                         TestTxnDatabase,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](database_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](database_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](database_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](database_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
