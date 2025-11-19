# Keywords Index: compact_segments_task_ut.cpp

**Source:** `src/unit_test/storage/bg_task/compact_segments_task_ut.cpp`
**Total Keywords:** 195

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `AddSegments`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
                auto input_block = M...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `accumulate`

```
    std::vector<size_t> segment_sizes{1, 10};
    size_t segment_count = std::accumulate(segment_sizes.begin(), segment_sizes.end(), 0);
    this->Add...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `auto`

```
            for (size_t i = 0; i < segment_size; ++i) {
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), Transac...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class CompactTaskTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `BeginTxn`

```
            for (size_t i = 0; i < segment_size; ++i) {
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), Transac...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `base_table_ref`

```
import :infinity_exception;
import :base_table_ref;
import :compaction_process;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :storage;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `been`

```

    // Check if the segment count has been reduced
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `begin`

```
    std::vector<size_t> segment_sizes{1, 10};
    size_t segment_count = std::accumulate(segment_sizes.begin(), segment_sizes.end(), 0);
    this->Add...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `bg_compact`

```

TEST_P(CompactTaskTest, bg_compact) {
    auto *storage = infinity::InfinityContext::instance().storage();
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `buffer_manager`

```
import :status;
import :buffer_manager;
import :column_vector;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Check`

```

    // Check if the segment count has been reduced
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `ColumnDef`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `CommitTxn`

```
                EXPECT_TRUE(status.ok());
                status = txn_mgr->CommitTxn(txn);
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `CompactInterval`

```

    i64 compact_interval = InfinityContext::instance().storage()->config()->CompactInterval();
    LOG_INFO(fmt::format("compact_interval: {} seconds...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `CompactTaskTest`

```

class CompactTaskTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        auto status = txn->Create...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `ConstraintType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `CreateTable`

```
        // create table
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        a...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `check`

```
    // Check if the segment count has been reduced
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `class`

```

class CompactTaskTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `col1`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `column_def1`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `column_vector`

```
import :buffer_manager;
import :column_vector;
import :table_def;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `compact`

```

module infinity_core:ut.compact_segments_task;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `compact_interval`

```

    i64 compact_interval = InfinityContext::instance().storage()->config()->CompactInterval();
    LOG_INFO(fmt::format("compact_interval: {} seconds...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `compact_segments_task`

```

module infinity_core:ut.compact_segments_task;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `compaction_process`

```
import :base_table_ref;
import :compaction_process;
import :logger;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `compilation_config`

```
import data_type;
import compilation_config;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `config`

```
import data_type;
import compilation_config;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `const`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `count`

```
    std::vector<size_t> segment_sizes{1, 10};
    size_t segment_count = std::accumulate(segment_sizes.begin(), segment_sizes.end(), 0);
    this->Add...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `create`

```
    {
        // create table
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `create_timestamp`

```
    std::shared_ptr<TableMeta> table_meta;
    TxnTimeStamp create_timestamp;
    auto status = txn->GetTableMeta(*db_name, *table_name, db_meta, tabl...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## D

### `DBMeta`

```
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
    std::shared_ptr<DBMeta> db_meta;
    std::share...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `DataBlock`

```
                auto input_block = MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), 8192);
                std::vec...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `DataType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `data_block`

```
import :txn_state;
import :data_block;
import :new_txn_manager;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import compilation_config;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `db_name`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `default_db`

```
                std::vector<std::shared_ptr<DataBlock>> input_blocks = {input_block};
                Status status = txn->Import("default_db", table_...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `default_values`

```
import :physical_import;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## E

### `EXPECT_LT`

```
    EXPECT_TRUE(status.ok());
    EXPECT_LT(segment_ids_ptr->size(), last_seg_count);
    last_seg_count = segment_ids_ptr->size();
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
                Status status = txn->Import("default_db", table_name, input_blocks);
                EXPECT_TRUE(status.ok());
                status ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `end`

```
    std::vector<size_t> segment_sizes{1, 10};
    size_t segment_count = std::accumulate(segment_sizes.begin(), segment_sizes.end(), 0);
    this->Add...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `extra_ddl_info`

```
import internal_types;
import extra_ddl_info;
import column_def;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `fmt`

```
    i64 compact_interval = InfinityContext::instance().storage()->config()->CompactInterval();
    LOG_INFO(fmt::format("compact_interval: {} seconds"...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `format`

```
    i64 compact_interval = InfinityContext::instance().storage()->config()->CompactInterval();
    LOG_INFO(fmt::format("compact_interval: {} seconds"...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## G

### `GetSegmentIDs1`

```
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `GetTableMeta`

```
    TxnTimeStamp create_timestamp;
    auto status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
    EXPECT_TRUE(...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import logical_type;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## H

### `has`

```

    // Check if the segment count has been reduced
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         CompactTaskTest,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Import`

```
            for (size_t i = 0; i < segment_size; ++i) {
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), Transac...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `InfinityContext`

```
TEST_P(CompactTaskTest, bg_compact) {
    auto *storage = infinity::InfinityContext::instance().storage();
    auto *txn_mgr = storage->new_txn_manage...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `i64`

```

    i64 compact_interval = InfinityContext::instance().storage()->config()->CompactInterval();
    LOG_INFO(fmt::format("compact_interval: {} seconds...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :storage;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.compact_segments_task;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `infinity_context`

```
import :storage;
import :infinity_context;
import :status;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.compact_segments_task;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :base_table_ref;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `input_block`

```
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
                auto input_block = M...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `input_blocks`

```
                auto input_block = MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), 8192);
                std::vec...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `instance`

```
TEST_P(CompactTaskTest, bg_compact) {
    auto *storage = infinity::InfinityContext::instance().storage();
    auto *txn_mgr = storage->new_txn_manage...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import extra_ddl_info;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `LOG_INFO`

```
    i64 compact_interval = InfinityContext::instance().storage()->config()->CompactInterval();
    LOG_INFO(fmt::format("compact_interval: {} seconds"...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `LogicalType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `last_seg_count`

```
    LOG_INFO(fmt::format("compact_interval: {} seconds", compact_interval));
    size_t last_seg_count = segment_count;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `logger`

```
import :compaction_process;
import :logger;
import third_party;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `logical_type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## M

### `Make`

```
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
                auto input_block = M...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `MakeInputBlock`

```
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
                auto input_block = M...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `MakeInt`

```
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
                auto input_block = M...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `MakeVarchar`

```
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
                auto input_block = M...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `make_shared`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `make_unique`

```
            for (size_t i = 0; i < segment_size; ++i) {
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), Transac...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `move`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        auto status = txn->Create...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## N

### `NEW_BG_ON_CONFIG_PATH`

```
                         CompactTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `NEW_VFS_OFF_BG_ON_CONFIG_PATH`

```
                         CompactTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `NewTxnManager`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `new_txn`

```
import :data_block;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `new_txn_manager`

```
import :data_block;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `nullptr`

```

    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `physical_import`

```
import :value;
import :physical_import;
import :default_values;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `protected`

```
class CompactTaskTest : public BaseTestParamStr {
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::ve...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `public`

```

class CompactTaskTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## R

### `reduced`

```

    // Check if the segment count has been reduced
    auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `run`

```

    // Wait for the compact task to run
    LOG_INFO("Wait for compact task to run");
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `SegmentID`

```

    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Status`

```
                std::vector<std::shared_ptr<DataBlock>> input_blocks = {input_block};
                Status status = txn->Import("default_db", table_...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `seconds`

```
    i64 compact_interval = InfinityContext::instance().storage()->config()->CompactInterval();
    LOG_INFO(fmt::format("compact_interval: {} seconds"...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `segment`

```

module infinity_core:ut.compact_segments_task;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `segment_count`

```
    std::vector<size_t> segment_sizes{1, 10};
    size_t segment_count = std::accumulate(segment_sizes.begin(), segment_sizes.end(), 0);
    this->Add...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `segment_ids_ptr`

```

    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `segment_size`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `segment_sizes`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `set`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `shared_ptr`

```
                auto input_block = MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), 8192);
                std::vec...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `size`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `size_t`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `sleep`

```
    LOG_INFO("Wait for compact task to run");
    sleep(compact_interval + 1);

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;
import :buffer_manager;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `std`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `storage`

```
import :ut.base_test;
import :storage;
import :infinity_context;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `string`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(CompactTaskTest, bg_compact) {
    auto *storage = infinity::InfinityContext::instance().storage();
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `TableMeta`

```
    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
    TxnTimeStamp create_timestamp;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         CompactTaskTest,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `TransactionType`

```
            for (size_t i = 0; i < segment_size; ++i) {
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), Transac...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `TxnTimeStamp`

```
    std::shared_ptr<TableMeta> table_meta;
    TxnTimeStamp create_timestamp;
    auto status = txn->GetTableMeta(*db_name, *table_name, db_meta, tabl...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `table`

```
import :column_vector;
import :table_def;
import :value;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `table_def`

```
import :column_vector;
import :table_def;
import :value;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `table_name`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `task`

```

module infinity_core:ut.compact_segments_task;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `testing`

```
                         CompactTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `third_party`

```
import :logger;
import third_party;
import :txn_state;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `tie`

```
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
    EXPECT_TRUE(status.ok...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `txn`

```
import third_party;
import :txn_state;
import :data_block;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `txn_mgr`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `txn_state`

```
import third_party;
import :txn_state;
import :data_block;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## V

### `Value`

```
                auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
                auto input_block = M...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Values`

```
                         CompactTaskTest,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH, BaseTestParamStr::NEW_VF...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `value`

```
import :table_def;
import :value;
import :physical_import;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `vector`

```
import :buffer_manager;
import :column_vector;
import :table_def;
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `void`

```
protected:
    void AddSegments(NewTxnManager *txn_mgr, const std::string &table_name, const std::vector<size_t> &segment_sizes) {
        for (size_t...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `Wait`

```

    // Wait for the compact task to run
    LOG_INFO("Wait for compact task to run");
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_segments_task_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
