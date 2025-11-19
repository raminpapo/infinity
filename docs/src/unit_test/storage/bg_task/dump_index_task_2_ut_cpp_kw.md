# Keywords Index: dump_index_task_2_ut.cpp

**Source:** `src/unit_test/storage/bg_task/dump_index_task_2_ut.cpp`
**Total Keywords:** 216

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Append`

```
    auto append = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto inp...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `after`

```

    // Check chunk index after first mem index dump
    {
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `append`

```

    auto append = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `auto`

```
TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager(...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class DumpMemIndexTaskTest2 : public BaseTestParamStr {};

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->Cr...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `background`

```

    // Wait for the mem index dump in background to finish
    sleep(2);
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `base_row_id_`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `base_table_ref`

```
import :infinity_exception;
import :base_table_ref;
import :compaction_process;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :storage;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `buffer_manager`

```
import :status;
import :buffer_manager;
import :column_vector;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Check`

```

    // Check chunk index after first mem index dump
    {
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `ChunkID`

```
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
        {
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
        }
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        {
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
        {
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `ColumnDef`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->CreateDa...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `ConstraintType`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->CreateDa...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `CreateIndex`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        Status status =...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        auto status = t...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `check`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check index"), TransactionType::kRead);

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `chunk`

```
import :segment_index_meta;
import :chunk_index_meta;
import :index_secondary;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `chunk_id`

```
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
        {
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
        {
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :index_secondary;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `chunk_info_ptr`

```
        {
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `class`

```

class DumpMemIndexTaskTest2 : public BaseTestParamStr {};

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `col1`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `column_def1`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `column_vector`

```
import :buffer_manager;
import :column_vector;
import :table_def;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `compaction_process`

```
import :base_table_ref;
import :compaction_process;
import :logger;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `config`

```
    // Mem index memory quota is set to 1K in the toml
    i64 memindex_memory_quota = InfinityContext::instance().storage()->config()->MemIndexMemory...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->Cr...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `DataType`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Status status = txn6->DropData...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `DumpMemIndexTaskTest2`

```

class DumpMemIndexTaskTest2 : public BaseTestParamStr {};

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `data_block`

```
import :txn_state;
import :data_block;
import :new_txn_manager;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `database`

```
    {
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `db1`

```

    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `db_name`

```

    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `default_values`

```
import :physical_import;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `drop`

```
    {
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `dump`

```

module infinity_core:ut.dump_index_task_2;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `dump_index_task_2`

```

module infinity_core:ut.dump_index_task_2;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({0}));
            segment_id = (*segment_ids_ptr...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        auto status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
        ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `exceed`

```

TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `extra_ddl_info`

```
import internal_types;
import extra_ddl_info;
import column_def;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `file_name`

```
    auto index_name1 = std::make_shared<std::string>("idx1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `finish`

```

    // Wait for the mem index dump in background to finish
    sleep(2);
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `first`

```

    // Check chunk index after first mem index dump
    {
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `fmt`

```
    i64 memindex_memory_quota = InfinityContext::instance().storage()->config()->MemIndexMemoryQuota();
    LOG_INFO(fmt::format("memindex_memory_quot...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `format`

```
    i64 memindex_memory_quota = InfinityContext::instance().storage()->config()->MemIndexMemoryQuota();
    LOG_INFO(fmt::format("memindex_memory_quot...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## G

### `GetChunkIDs1`

```
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `GetChunkInfo`

```
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
            EXPECT_TRUE(...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        {
            auto [segment_ids_ptr, status] = table_index_meta->GetSegmentIndexIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        auto status = txn->GetTableIndexMeta(*db_name, *table_name, *index_name1, db_meta, table_meta, table_index_meta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `global_resource_usage`

```
import third_party;
import global_resource_usage;
import logical_type;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         DumpMemIndexTaskTest2,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name1 = std::make_shared<std::string>("idx1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `InfinityContext`

```
TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager(...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `i64`

```
    // Mem index memory quota is set to 1K in the toml
    i64 memindex_memory_quota = InfinityContext::instance().storage()->config()->MemIndexMemory...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `idx1`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto index_name1 = std::mak...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :storage;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `index`

```

module infinity_core:ut.dump_index_task_2;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `index_def1`

```
    auto index_name1 = std::make_shared<std::string>("idx1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        auto status = txn->GetTableIndexMeta(*db_name, *table_name, *index_name1, db_met...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `index_name1`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    auto index_name1 = std::mak...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `index_secondary`

```
import :chunk_index_meta;
import :index_secondary;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.dump_index_task_2;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `infinity_context`

```
import :storage;
import :infinity_context;
import :status;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.dump_index_task_2;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :base_table_ref;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `input_block`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `instance`

```
TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager(...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import extra_ddl_info;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `LOG_INFO`

```
    i64 memindex_memory_quota = InfinityContext::instance().storage()->config()->MemIndexMemoryQuota();
    LOG_INFO(fmt::format("memindex_memory_quot...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `LogicalType`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `logger`

```
import :compaction_process;
import :logger;
import :txn_state;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `logical_type`

```
import global_resource_usage;
import logical_type;
import internal_types;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `MakeInputBlock`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `MakeInt`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `MakeVarchar`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Mem`

```

class DumpMemIndexTaskTest2 : public BaseTestParamStr {};

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `MemIndexMemoryQuota`

```
    // Mem index memory quota is set to 1K in the toml
    i64 memindex_memory_quota = InfinityContext::instance().storage()->config()->MemIndexMemory...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `make_shared`

```

    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->Cr...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `mem`

```

TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `memindex_memory_quota`

```
    // Mem index memory quota is set to 1K in the toml
    i64 memindex_memory_quota = InfinityContext::instance().storage()->config()->MemIndexMemory...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `memory`

```

TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## N

### `NEW_BG_ON_CONFIG_PATH2`

```
                         DumpMemIndexTaskTest2,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH2, BaseTestParamStr:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `NEW_VFS_OFF_BG_ON_CONFIG_PATH2`

```
                         DumpMemIndexTaskTest2,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH2, BaseTestParamStr:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `new_txn`

```
import :data_block;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `new_txn_manager`

```
import :data_block;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `new_txn_mgr`

```
TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager(...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `nullptr`

```
        {
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `physical_import`

```
import :value;
import :physical_import;
import :default_values;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `public`

```

class DumpMemIndexTaskTest2 : public BaseTestParamStr {};

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## Q

### `quota`

```

TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## R

### `RowID`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `row_cnt_`

```

TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `row_cnt_exceed_memory_quota`

```

TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `rows`

```

    // Append 8192 * 2 rows to exceed the mem index memory quota

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## S

### `Second`

```
    auto index_name1 = std::make_shared<std::string>("idx1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `SegmentID`

```

        SegmentID segment_id = 0;
        {
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `SegmentIndexMeta`

```

        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        Status status = txn->...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `second`

```
import :chunk_index_meta;
import :index_secondary;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `segment_id`

```

        SegmentID segment_id = 0;
        {
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `segment_ids_ptr`

```
        {
            auto [segment_ids_ptr, status] = table_index_meta->GetSegmentIndexIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `set`

```
    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `shared_ptr`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `sleep`

```
    // Wait for the mem index dump in background to finish
    sleep(2);

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `status`

```
import :infinity_context;
import :status;
import :buffer_manager;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `std`

```

    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `storage`

```
import :ut.base_test;
import :storage;
import :infinity_context;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `string`

```

    auto db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(DumpMemIndexTaskTest2, row_cnt_exceed_memory_quota) {
    auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         DumpMemIndexTaskTest2,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        auto status = txn->Cr...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `table`

```
import :column_vector;
import :table_def;
import :value;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `table_def`

```
import :column_vector;
import :table_def;
import :value;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `testing`

```
                         DumpMemIndexTaskTest2,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH2, BaseTestParamStr:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import global_resource_usage;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `tie`

```
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `time`

```

    // Second time: append 8192 rows to exceed the mem index memory quota
    append();
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `toml`

```

    // Mem index memory quota is set to 1K in the toml
    i64 memindex_memory_quota = InfinityContext::instance().storage()->config()->MemIndexMemor...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `txn`

```
import :logger;
import :txn_state;
import :data_block;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `txn6`

```
        // drop database
        auto *txn6 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Statu...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `txn_state`

```
import :logger;
import :txn_state;
import :data_block;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## V

### `Value`

```
                         DumpMemIndexTaskTest2,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH2, BaseTestParamStr:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Values`

```
                         DumpMemIndexTaskTest2,
                         ::testing::Values(BaseTestParamStr::NEW_BG_ON_CONFIG_PATH2, BaseTestParamStr:...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `value`

```
import :table_def;
import :value;
import :physical_import;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `vector`

```
import :buffer_manager;
import :column_vector;
import :table_def;
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `Wait`

```

    // Wait for the mem index dump in background to finish
    sleep(2);
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dump_index_task_2_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
