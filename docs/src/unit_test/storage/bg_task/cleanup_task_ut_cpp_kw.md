# Keywords Index: cleanup_task_ut.cpp

**Source:** `src/unit_test/storage/bg_task/cleanup_task_ut.cpp`
**Total Keywords:** 174

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Append`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_blo...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeI...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `append`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_blo...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `auto`

```
TEST_P(CleanupTaskTest, test_delete_db_simple) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto *wal_manag...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class CleanupTaskTest : public BaseTestParamStr {};

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `BeginTxn`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            aut...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `base_table_ref`

```
import third_party;
import :base_table_ref;
import :index_secondary;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :logger;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `bg_task`

```
import :status;
import :bg_task;
import :index_base;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `buffer_manager`

```
import :value;
import :buffer_manager;
import :physical_import;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `CheckFilePaths`

```

        CheckFilePaths(delete_file_paths, exist_file_paths);
    }
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Checkpoint`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            aut...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `CleanupInterval`

```
    auto *wal_manager = infinity::InfinityContext::instance().storage()->wal_manager();
    i64 cleanup_interval = InfinityContext::instance().storage...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `CleanupTaskTest`

```

class CleanupTaskTest : public BaseTestParamStr {};

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `ColumnDef`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `CommitTxn`

```
            EXPECT_TRUE(status.ok());
            status = new_txn_mgr->CommitTxn(txn);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto status =...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `ConstraintType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `CreateTable`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            aut...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `check`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            aut...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `checkpoint`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            aut...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `class`

```

class CleanupTaskTest : public BaseTestParamStr {};

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `cleanup`

```

module infinity_core:ut.cleanup_task;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `cleanup_interval`

```
    auto *wal_manager = infinity::InfinityContext::instance().storage()->wal_manager();
    i64 cleanup_interval = InfinityContext::instance().storage...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `cleanup_task`

```

module infinity_core:ut.cleanup_task;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `col1`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `column_def`

```

import column_def;
import logical_type;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `column_def1`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `column_vector`

```
import :table_def;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `compaction_process`

```
import :wal_manager;
import :compaction_process;
import :txn_state;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `config`

```
    auto *wal_manager = infinity::InfinityContext::instance().storage()->wal_manager();
    i64 cleanup_interval = InfinityContext::instance().storage...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `create`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            aut...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## D

### `DataType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `DropTable`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table 2"), TransactionType::kDropTable);
            auto ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `data_block`

```
import :new_txn;
import :data_block;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import extra_ddl_info;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `db_name`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `default_db`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `delete_file_paths`

```

        std::vector<std::string> delete_file_paths;
        {
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `drop`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table 2"), TransactionType::kDropTable);
            auto ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## E

### `EXPECT_TRUE`

```
            auto status = txn->CreateTable(*db_name, std::move(table_def1), ConflictType::kIgnore);
            EXPECT_TRUE(status.ok());
            ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `exist_file_paths`

```

        std::vector<std::string> exist_file_paths;
        {
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `extra_ddl_info`

```
import data_type;
import extra_ddl_info;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## F

### `false`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            auto status =...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `fmt`

```
        // Wait for the cleanup task to run
        LOG_INFO(fmt::format("cleanup_interval: {} seconds, wait for cleanup task to run", cleanup_interva...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `format`

```
        // Wait for the cleanup task to run
        LOG_INFO(fmt::format("cleanup_interval: {} seconds, wait for cleanup task to run", cleanup_interva...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## G

### `GetTableFilePaths`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check table 1"), TransactionType::kRead);
            auto status = txn->...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         CleanupTaskTest,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `InfinityContext`

```
TEST_P(CleanupTaskTest, test_delete_db_simple) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto *wal_manag...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `i64`

```
    auto *wal_manager = infinity::InfinityContext::instance().storage()->wal_manager();
    i64 cleanup_interval = InfinityContext::instance().storage...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :logger;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `index_base`

```
import :bg_task;
import :index_base;
import third_party;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `index_secondary`

```
import :base_table_ref;
import :index_secondary;
import :infinity_exception;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.cleanup_task;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :storage;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.cleanup_task;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `infinity_exception`

```
import :index_secondary;
import :infinity_exception;
import :wal_manager;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `input_block`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeI...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `instance`

```
TEST_P(CleanupTaskTest, test_delete_db_simple) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto *wal_manag...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `LOG_INFO`

```
        // Wait for the cleanup task to run
        LOG_INFO(fmt::format("cleanup_interval: {} seconds, wait for cleanup task to run", cleanup_interva...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `LastCheckpointTS`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            auto status =...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `LogicalType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `logger`

```
import :ut.base_test;
import :logger;
import :infinity_context;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `logical_type`

```
import column_def;
import logical_type;
import data_type;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name2 = std::make_shared<std::string>("tb2");
    auto table_def1 = TableDef::Make(db_name, table_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `MakeInputBlock`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeI...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `MakeInt`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeI...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `MakeVarchar`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
            auto input_block = MakeI...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `make_shared`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `make_unique`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            aut...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `move`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            auto status =...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## N

### `NEW_BG_ON_CONFIG_PATH`

```
                         CleanupTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `NEW_VFS_OFF_BG_ON_CONFIG_PATH`

```
                         CleanupTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `new_txn_manager`

```
import :txn_state;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `new_txn_mgr`

```
TEST_P(CleanupTaskTest, test_delete_db_simple) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
    auto *wal_manag...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `physical_import`

```
import :buffer_manager;
import :physical_import;
import :status;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `public`

```

class CleanupTaskTest : public BaseTestParamStr {};

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `run`

```

        // Wait for the cleanup task to run
        LOG_INFO(fmt::format("cleanup_interval: {} seconds, wait for cleanup task to run", cleanup_interv...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `seconds`

```
        // Wait for the cleanup task to run
        LOG_INFO(fmt::format("cleanup_interval: {} seconds, wait for cleanup task to run", cleanup_interva...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `set`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `sleep`

```
        LOG_INFO(fmt::format("cleanup_interval: {} seconds, wait for cleanup task to run", cleanup_interval));
        sleep(cleanup_interval + 1);

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `status`

```
import :physical_import;
import :status;
import :bg_task;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `std`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `storage`

```
import :infinity_context;
import :storage;
import :table_def;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `string`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(CleanupTaskTest, test_delete_db_simple) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name2 = std::make_shared<std::string>("tb2");
    auto table_def1 = TableDef::Make(db_name, table_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         CleanupTaskTest,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `TransactionType`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            aut...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `table`

```
import :storage;
import :table_def;
import :column_vector;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `table_def`

```
import :storage;
import :table_def;
import :column_vector;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `table_def1`

```
    auto table_name2 = std::make_shared<std::string>("tb2");
    auto table_def1 = TableDef::Make(db_name, table_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `table_def2`

```
    auto table_def1 = TableDef::Make(db_name, table_name1, std::make_shared<std::string>(), {column_def1, column_def2});
    auto table_def2 = TableDe...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `table_name1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `table_name2`

```
    auto table_name1 = std::make_shared<std::string>("tb1");
    auto table_name2 = std::make_shared<std::string>("tb2");
    auto table_def1 = TableD...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `task`

```

module infinity_core:ut.cleanup_task;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `tb2`

```
    auto table_name1 = std::make_shared<std::string>("tb1");
    auto table_name2 = std::make_shared<std::string>("tb2");
    auto table_def1 = TableD...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `test_delete_db_simple`

```

TEST_P(CleanupTaskTest, test_delete_db_simple) {
    auto *new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `testing`

```
                         CleanupTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `third_party`

```
import :index_base;
import third_party;
import :base_table_ref;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `txn`

```
import :compaction_process;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `txn_state`

```
import :compaction_process;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## V

### `Value`

```
                         CleanupTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Values`

```
                         CleanupTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :buffer_manager;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `vector`

```
import :table_def;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `Wait`

```

        // Wait for the cleanup task to run
        LOG_INFO(fmt::format("cleanup_interval: {} seconds, wait for cleanup task to run", cleanup_interv...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `wait`

```
        // Wait for the cleanup task to run
        LOG_INFO(fmt::format("cleanup_interval: {} seconds, wait for cleanup task to run", cleanup_interva...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `wal_manager`

```
import :infinity_exception;
import :wal_manager;
import :compaction_process;
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_task_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
