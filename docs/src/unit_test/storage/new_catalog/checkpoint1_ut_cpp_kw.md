# Keywords Index: checkpoint1_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/checkpoint1_ut.cpp`
**Total Keywords:** 192

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `after`

```
            EXPECT_TRUE(status.ok());
            // Checkpoint occurs after create db is committed, kv of the db is flushed during checkpoint.
      ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `auto`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            status = ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `BeginTxn`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            status = ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `base_test`

```
import :ut.replay_test;
import :ut.base_test;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `begin`

```
            EXPECT_TRUE(status.ok());
            std::sort(db_names.begin(), db_names.end());
            EXPECT_EQ(db_names, std::vector<std::string...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `Checkpoint`

```

class TestTxnCheckpointTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `CleanupDbDirs`

```
    UninitTxnMgr();
    CleanupDbDirs();
    InitTxnMgr();
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `ColumnDef`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `CommitTxn`

```
            EXPECT_TRUE(status.ok());
            status = new_txn_mgr->CommitTxn(txn);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            status = txn->Creat...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `ConstraintType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `CreateDatabase`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            status = txn->Creat...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `CreateTable`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            sta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `checkpoint`

```

module infinity_core:ut.checkpoint1;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `checkpoint1`

```

module infinity_core:ut.checkpoint1;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `checkpoint_and_create_db`

```

TEST_P(TestTxnCheckpointTest, checkpoint_and_create_db) {
    Status status;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `checkpoint_and_create_table`

```

TEST_P(TestTxnCheckpointTest, checkpoint_and_create_table) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `class`

```

class TestTxnCheckpointTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `col1`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `col2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `column_def1`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `column_def2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `committed`

```
            EXPECT_TRUE(status.ok());
            // Checkpoint occurs after create db is committed, kv of the db is flushed during checkpoint.
      ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `create`

```

TEST_P(TestTxnCheckpointTest, checkpoint_and_create_db) {
    Status status;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## D

### `DataType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `db1`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `db_name`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `db_names`

```

            std::vector<std::string> db_names;
            Status status = txn->ListDatabase(db_names);
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `default_db`

```
            std::sort(db_names.begin(), db_names.end());
            EXPECT_EQ(db_names, std::vector<std::string>({*db_name, "default_db"}));

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `during`

```
            EXPECT_TRUE(status.ok());
            // Checkpoint occurs after create db is committed, kv of the db is flushed during checkpoint.
      ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            std::sort(db_names.begin(), db_names.end());
            EXPECT_EQ(db_names, std::vector<std::string>({*db_name, "default_db"}));

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
            EXPECT_TRUE(status.ok());
     ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `end`

```
            EXPECT_TRUE(status.ok());
            std::sort(db_names.begin(), db_names.end());
            EXPECT_EQ(db_names, std::vector<std::string...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## F

### `false`

```
            auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status statu...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `flushed`

```
            EXPECT_TRUE(status.ok());
            // Checkpoint occurs after create db is committed, kv of the db is flushed during checkpoint.
      ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCheckpointTest,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `InitTxnMgr`

```
    CleanupDbDirs();
    InitTxnMgr();

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `import`

```

import :ut.replay_test;
import :ut.base_test;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.checkpoint1;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.checkpoint1;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `LastCheckpointTS`

```
            auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status statu...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `ListDatabase`

```
            std::vector<std::string> db_names;
            Status status = txn->ListDatabase(db_names);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `ListTable`

```
            std::vector<std::string> table_names;
            status = txn->ListTable(*db_name, table_names);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `LogicalType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## M

### `Make`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {c...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `make_shared`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `make_unique`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            status = ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## N

### `NEW_CONFIG_NOWAL_PATH`

```
                         TestTxnCheckpointTest,
                         ::testing::Values(TestTxnCheckpointTest::NEW_CONFIG_NOWAL_PATH, TestTxnCheckp...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_NOWAL_PATH`

```
                         TestTxnCheckpointTest,
                         ::testing::Values(TestTxnCheckpointTest::NEW_CONFIG_NOWAL_PATH, TestTxnCheckp...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnCheckpointTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `new_txn_mgr`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            status = ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `occurs`

```
            EXPECT_TRUE(status.ok());
            // Checkpoint occurs after create db is committed, kv of the db is flushed during checkpoint.
      ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```

            new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `protected`

```
class TestTxnCheckpointTest : public NewReplayTest {
protected:
    void SetUp() override {
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `public`

```

class TestTxnCheckpointTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## R

### `RestartTxnMgr`

```
        }
        RestartTxnMgr();
        {
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `replay_test`

```

import :ut.replay_test;
import :ut.base_test;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `Status`

```
TEST_P(TestTxnCheckpointTest, checkpoint_and_create_db) {
    Status status;
    {
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `set`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<ColumnDef> column_def1;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `show`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("show"), TransactionType::kRead);

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `sort`

```
            EXPECT_TRUE(status.ok());
            std::sort(db_names.begin(), db_names.end());
            EXPECT_EQ(db_names, std::vector<std::string...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `std`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `string`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnCheckpointTest, checkpoint_and_create_db) {
    Status status;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `TableDef`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {c...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `TestTxnCheckpointTest`

```

class TestTxnCheckpointTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCheckpointTest,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `TransactionType`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            status = ...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `table_name`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `table_names`

```

            std::vector<std::string> table_names;
            status = txn->ListTable(*db_name, table_names);
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `tb1`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `testing`

```
                         TestTxnCheckpointTest,
                         ::testing::Values(TestTxnCheckpointTest::NEW_CONFIG_NOWAL_PATH, TestTxnCheckp...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `txn2`

```

            auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status stat...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## U

### `UninitTxnMgr`

```

    UninitTxnMgr();
    CleanupDbDirs();
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## V

### `Values`

```
                         TestTxnCheckpointTest,
                         ::testing::Values(TestTxnCheckpointTest::NEW_CONFIG_NOWAL_PATH, TestTxnCheckp...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `wal_manager_`

```
            auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status statu...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint1_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
