# Keywords Index: test_optimize_ut.cpp

**Source:** `src/unit_test/storage/knnindex/merge_optimize/test_optimize_ut.cpp`
**Total Keywords:** 256

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `ASSERT_NE`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);
        EXPECT_EQ(mem_index->Ge...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Append`

```

    auto DoAppend = [&]() {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `AppendByPtr`

```
        for (size_t i = 0; i < row_cnt; ++i) {
            column_vectors[0]->AppendByPtr(reinterpret_cast<const char *>(&col1[i]));
            colum...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `auto`

```
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), T...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class OptimizeKnnTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `BeginTxn`

```
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), T...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `BufferObj`

```

        BufferObj *buffer_obj = nullptr;
        status = chunk_index_meta.GetIndexBuffer(buffer_obj);
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `back`

```
import :buffer_manager;
import :background_process;
import :txn_state;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `background_process`

```
import :buffer_manager;
import :background_process;
import :txn_state;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `base_row_id_`

```
            EXPECT_EQ(chunk_info->row_cnt_, 24);
            EXPECT_EQ(chunk_info->base_row_id_, RowID(0, 0));
        }
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :logger;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `bg_task`

```
import :infinity_exception;
import :bg_task;
import :wal_manager;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `buffer_manager`

```
import :wal_manager;
import :buffer_manager;
import :background_process;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `buffer_obj`

```
import :hnsw_handler;
import :buffer_obj;
import :storage;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Checkpoint`

```

    void WaitCheckpoint(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `ChunkID`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
        ChunkID chunk_id = 3;
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        {
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
        {
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Cleanup`

```
protected:
    void WaitCleanup(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `ColumnDef`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `ColumnVector`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
        std::vector<std::shared_ptr<Co...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        txn->CreateTable(*db_name...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `ConstraintType`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `CreateIndex`

```
        // create index idx1
        auto *txn3 = txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
   ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        txn->CreateTable(*d...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `c_str`

```
                         OptimizeKnnTest,
                         ::testing::Values((std::string(test_data_path()) + "/config/test_optimize.toml").c_...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `char`

```
        for (size_t i = 0; i < row_cnt; ++i) {
            column_vectors[0]->AppendByPtr(reinterpret_cast<const char *>(&col1[i]));
            colum...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `check`

```
        WalManager *wal_manager = storage->wal_manager();
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), Tran...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `checkpoint`

```
        WalManager *wal_manager = storage->wal_manager();
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), Tran...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `chunk_id`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `chunk_ids`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `chunk_info`

```
        {
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `class`

```

class OptimizeKnnTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `cleanup`

```
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), T...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `col1`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `col2`

```
                                    std::make_shared<DataType>(LogicalType::kEmbedding, EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 4)),
      ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `column_def1`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `column_names`

```
    {
        std::vector<std::string> column_names{"col2"};
        const std::string &file_name = "idx_file.idx";
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `column_vector`

```
import :table_def;
import :column_vector;
import :data_block;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `column_vectors`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
        std::vector<std::shared_ptr<Co...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `columns`

```
        std::vector<std::shared_ptr<ColumnVector>> column_vectors;
        for (size_t i = 0; i < table_def->columns().size(); ++i) {
            std:...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `comment`

```

        auto index_hnsw = IndexHnsw::Make(index_name, std::make_shared<std::string>("test comment"), file_name, column_names, index_param_list_ptr);
...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;
import global_resource_usage;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `config`

```

import compilation_config;
import global_resource_usage;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `const`

```
        std::vector<std::string> column_names{"col2"};
        const std::string &file_name = "idx_file.idx";
        std::vector<std::unique_ptr<Init...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        txn->CreateTable(*d...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `DataBlock`

```
        }
        auto data_block = DataBlock::Make();
        data_block->Init(column_vectors);
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `DataType`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `DoAppend`

```

    auto DoAppend = [&]() {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `DumpMemIndex`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("dump mem index"), TransactionType::kDumpMemIndex);

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `data`

```
import :column_vector;
import :data_block;
import :index_hnsw;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `data_block`

```
import :column_vector;
import :data_block;
import :index_hnsw;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `db_name`

```

    auto db_name = std::make_shared<std::string>("default_db");

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `default_db`

```

    auto db_name = std::make_shared<std::string>("default_db");

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `dump`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("dump mem index"), TransactionType::kDumpMemIndex);

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(*segment_ids, std::vector<SegmentID>({0}));
        }
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->Cleanup();
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `EmbeddingDataType`

```
        std::make_shared<ColumnDef>(1,
                                    std::make_shared<DataType>(LogicalType::kEmbedding, EmbeddingInfo::Make(Emb...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `EmbeddingInfo`

```
        std::make_shared<ColumnDef>(1,
                                    std::make_shared<DataType>(LogicalType::kEmbedding, EmbeddingInfo::Make(Emb...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `embedding_info`

```
import statement_common;
import embedding_info;
import knn_expr;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `encode`

```
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
        index_param_list.push_back(std::make_uniqu...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `extra_ddl_info`

```
import global_resource_usage;
import extra_ddl_info;
import column_def;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## F

### `false`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn2...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `file_name`

```
        std::vector<std::string> column_names{"col2"};
        const std::string &file_name = "idx_file.idx";
        std::vector<std::unique_ptr<Init...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `float`

```
        std::vector<int> col1{2, 4, 6, 8};
        std::vector<std::vector<float>> col2{{0.1, 0.2, 0.3, -0.2}, {0.2, 0.1, 0.3, 0.4}, {0.3, 0.2, 0.1, 0...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `fmt`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("merge index {}", *index_name)), TransactionType::kOptimizeIndex...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `format`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("merge index {}", *index_name)), TransactionType::kOptimizeIndex...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## G

### `GetChunkIDs1`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `GetChunkInfo`

```
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
            EXPECT_TRUE(s...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `GetIndexBuffer`

```
        BufferObj *buffer_obj = nullptr;
        status = chunk_index_meta.GetIndexBuffer(buffer_obj);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `GetMemIndex`

```

        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `GetSecondaryIndex`

```
        ASSERT_NE(mem_index, nullptr);
        EXPECT_EQ(mem_index->GetSecondaryIndex(), nullptr);
        txn_mgr->PrintAllKeyValue();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        {
            auto [segment_ids, status] = table_meta->GetSegmentIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, *index_name, db_meta, table_meta, table_index_met...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `get`

```
        for (auto &param : index_param_list) {
            index_param_list_ptr.push_back(param.get());
        }
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `global_resource_usage`

```
import compilation_config;
import global_resource_usage;
import extra_ddl_info;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## H

### `hnsw_handler`

```
import :new_txn;
import :hnsw_handler;
import :buffer_obj;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         OptimizeKnnTest,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `IndexHnsw`

```

        auto index_hnsw = IndexHnsw::Make(index_name, std::make_shared<std::string>("test comment"), file_name, column_names, index_param_list_ptr);
...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `InfinityContext`

```
TEST_P(OptimizeKnnTest, test_hnsw_optimize) {
    Storage *storage = InfinityContext::instance().storage();
    NewTxnManager *txn_mgr = storage->new_...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Init`

```
        const std::string &file_name = "idx_file.idx";
        std::vector<std::unique_ptr<InitParameter>> index_param_list; //
        std::vector<In...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `InitParameter`

```
        const std::string &file_name = "idx_file.idx";
        std::vector<std::unique_ptr<InitParameter>> index_param_list; //
        std::vector<In...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Initialize`

```
            column_vectors.push_back(std::make_shared<ColumnVector>(data_type));
            column_vectors.back()->Initialize();
        }
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `idx`

```

    auto index_name = std::make_shared<std::string>("idx1");

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `idx1`

```

    auto index_name = std::make_shared<std::string>("idx1");

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `idx_file`

```
        std::vector<std::string> column_names{"col2"};
        const std::string &file_name = "idx_file.idx";
        std::vector<std::unique_ptr<Init...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :logger;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `index`

```
import :data_block;
import :index_hnsw;
import :index_secondary;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `index1`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("check index1"), TransactionType::kRead);

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `index_hnsw`

```
import :data_block;
import :index_hnsw;
import :index_secondary;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, *index_name, db_me...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `index_name`

```

    auto index_name = std::make_shared<std::string>("idx1");

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `index_param_list`

```
        const std::string &file_name = "idx_file.idx";
        std::vector<std::unique_ptr<InitParameter>> index_param_list; //
        std::vector<In...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `index_param_list_ptr`

```
        std::vector<std::unique_ptr<InitParameter>> index_param_list; //
        std::vector<InitParameter *> index_param_list_ptr;
        index_para...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `index_secondary`

```
import :index_hnsw;
import :index_secondary;
import :infinity_exception;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_optimize;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `infinity_context`

```
import third_party;
import :infinity_context;
import :table_def;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_optimize;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `infinity_exception`

```
import :index_secondary;
import :infinity_exception;
import :bg_task;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `insert`

```
    auto DoAppend = [&]() {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
        st...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `instance`

```
TEST_P(OptimizeKnnTest, test_hnsw_optimize) {
    Storage *storage = InfinityContext::instance().storage();
    NewTxnManager *txn_mgr = storage->new_...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `int`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `knn_expr`

```
import embedding_info;
import knn_expr;
import internal_types;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `LastCheckpointTS`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn2...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `LogicalType`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `logger`

```
import :ut.base_test;
import :logger;
import third_party;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import statement_common;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## M

### `Make`

```
        std::make_shared<ColumnDef>(1,
                                    std::make_shared<DataType>(LogicalType::kEmbedding, EmbeddingInfo::Make(Emb...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `MemIndex`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("dump mem index"), TransactionType::kDumpMemIndex);

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `make_shared`

```

    auto db_name = std::make_shared<std::string>("default_db");

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `make_unique`

```
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), T...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `mem`

```
import :catalog_meta;
import :mem_index;
import :status;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :status;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `merge`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("merge index {}", *index_name)), TransactionType::kOptimizeIndex...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `metric`

```
        std::vector<InitParameter *> index_param_list_ptr;
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## N

### `NewTxnManager`

```
    void WaitCleanup(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(st...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn_manager;
import :segment_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `new_txn_manager`

```
import :txn_state;
import :new_txn_manager;
import :segment_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `new_txn_mgr`

```
    void WaitCleanup(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(st...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `nullptr`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);
        EXPECT_EQ(mem_index->Ge...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("merge index {}", *index_name)), TransactionType::kOptimizeIndex...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `OptimizeKnnTest`

```

class OptimizeKnnTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```
        EXPECT_EQ(mem_index->GetSecondaryIndex(), nullptr);
        txn_mgr->PrintAllKeyValue();
        {
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `param`

```
        const std::string &file_name = "idx_file.idx";
        std::vector<std::unique_ptr<InitParameter>> index_param_list; //
        std::vector<In...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `plain`

```
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
        index_param_list.push_back(std::make_uniqu...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `protected`

```
class OptimizeKnnTest : public BaseTestParamStr {
protected:
    void WaitCleanup(Storage *storage) {
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `public`

```

class OptimizeKnnTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `push_back`

```
        std::vector<InitParameter *> index_param_list_ptr;
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## R

### `RowID`

```
            EXPECT_EQ(chunk_info->row_cnt_, 24);
            EXPECT_EQ(chunk_info->base_row_id_, RowID(0, 0));
        }
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `reinterpret_cast`

```
        for (size_t i = 0; i < row_cnt; ++i) {
            column_vectors[0]->AppendByPtr(reinterpret_cast<const char *>(&col1[i]));
            colum...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `row_cnt`

```
        std::vector<std::vector<float>> col2{{0.1, 0.2, 0.3, -0.2}, {0.2, 0.1, 0.3, 0.4}, {0.3, 0.2, 0.1, 0.4}, {0.4, 0.3, 0.2, 0.1}};
        size_t ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `row_cnt_`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info->row_cnt_, 24);
            EXPECT_EQ(chunk_info->base_row_id_, RowID(0, 0));
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `SegmentID`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("merge index {}", *index_name)), TransactionType::kOptimizeIndex);
   ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
        SegmentID segment_id = 0;
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status status = txn->Cleanup()...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Storage`

```
protected:
    void WaitCleanup(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `segment_id`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("merge index {}", *index_name)), TransactionType::kOptimizeIndex);
   ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `segment_ids`

```
        {
            auto [segment_ids, status] = table_meta->GetSegmentIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `segment_meta`

```
import :new_txn_manager;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `set`

```

    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    aut...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `shared_ptr`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
        std::vector<std::shared_ptr<Co...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `size`

```
        std::vector<std::shared_ptr<ColumnVector>> column_vectors;
        for (size_t i = 0; i < table_def->columns().size(); ++i) {
            std:...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `size_t`

```
        std::vector<std::shared_ptr<ColumnVector>> column_vectors;
        for (size_t i = 0; i < table_def->columns().size(); ++i) {
            std:...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `statement_common`

```
import logical_type;
import statement_common;
import embedding_info;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `status`

```
import :mem_index;
import :status;
import :new_txn;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `std`

```
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), T...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `storage`

```
import :buffer_obj;
import :storage;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `string`

```
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), T...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(OptimizeKnnTest, test_hnsw_optimize) {
    Storage *storage = InfinityContext::instance().storage();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         OptimizeKnnTest,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `TransactionType`

```
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), T...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `table`

```
import :infinity_context;
import :table_def;
import :column_vector;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `table_def`

```
import :infinity_context;
import :table_def;
import :column_vector;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `table_name`

```

    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(),...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `tb1`

```

    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(),...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `test_data_path`

```
                         OptimizeKnnTest,
                         ::testing::Values((std::string(test_data_path()) + "/config/test_optimize.toml").c_...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `test_hnsw_optimize`

```

TEST_P(OptimizeKnnTest, test_hnsw_optimize) {
    Storage *storage = InfinityContext::instance().storage();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `test_optimize`

```

module infinity_core:ut.test_optimize;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `test_optimize_vfs_off`

```
                         ::testing::Values((std::string(test_data_path()) + "/config/test_optimize.toml").c_str(),
                                   ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `testing`

```
                         OptimizeKnnTest,
                         ::testing::Values((std::string(test_data_path()) + "/config/test_optimize.toml").c_...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `third_party`

```
import :logger;
import third_party;
import :infinity_context;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `toml`

```
                         OptimizeKnnTest,
                         ::testing::Values((std::string(test_data_path()) + "/config/test_optimize.toml").c_...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `txn`

```
import :background_process;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `txn2`

```
        WalManager *wal_manager = storage->wal_manager();
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), Tran...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `txn3`

```
        // create index idx1
        auto *txn3 = txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
   ...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `txn_mgr`

```
    void WaitCleanup(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(st...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `txn_state`

```
import :background_process;
import :txn_state;
import :new_txn_manager;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `unique_ptr`

```
        const std::string &file_name = "idx_file.idx";
        std::vector<std::unique_ptr<InitParameter>> index_param_list; //
        std::vector<In...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## V

### `Values`

```
                         OptimizeKnnTest,
                         ::testing::Values((std::string(test_data_path()) + "/config/test_optimize.toml").c_...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `vector`

```
import :table_def;
import :column_vector;
import :data_block;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `void`

```
protected:
    void WaitCleanup(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `WaitCheckpoint`

```

    void WaitCheckpoint(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `WaitCleanup`

```
protected:
    void WaitCleanup(Storage *storage) {
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `WalManager`

```
        NewTxnManager *new_txn_mgr = storage->new_txn_manager();
        WalManager *wal_manager = storage->wal_manager();
        auto *txn2 = new_tx...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `wal_manager`

```
import :bg_task;
import :wal_manager;
import :buffer_manager;
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_optimize_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
