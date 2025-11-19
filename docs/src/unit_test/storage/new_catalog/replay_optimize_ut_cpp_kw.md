# Keywords Index: replay_optimize_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/replay_optimize_ut.cpp`
**Total Keywords:** 400

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `API`

```

        // Convert to raw pointers for the API call
        for (auto &param : index_param_list) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Add`

```

        // Add required parameters for HNSW index
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `After`

```

    void CheckIndexAfterSuccessfulOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Append`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col1->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `AppendValue`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col1->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Attempting`

```
        try {
            LOG_INFO("Attempting to create HNSW index with column: " + column_def3->name());
            index_def3 = IndexHnsw::Make(in...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `after`

```

        // Insert data into 1 segment with 4 blocks, dump indexes after each append
        for (int block_id = 0; block_id < 4; ++block_id) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `all`

```

        // Convert to raw pointers for the API call
        for (auto &param : index_param_list) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `append`

```

        // Insert data into 1 segment with 4 blocks, dump indexes after each append
        for (int block_id = 0; block_id < 4; ++block_id) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `auto`

```
        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Before`

```

    void CheckIndexBeforeOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check ind...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `BeginTxn`

```
    void CheckIndexBeforeOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check inde...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `back`

```
        // Add required parameters for HNSW index
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `base_row_id_`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `before`

```
    void CheckIndexBeforeOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check inde...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `block_id`

```
        // Insert data into 1 segment with 4 blocks, dump indexes after each append
        for (int block_id = 0; block_id < 4; ++block_id) {
       ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `block_row_cnt`

```

        block_row_cnt = 8192;
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `blocks`

```

        // Before optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegmentIndexID...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `CheckIndexAfterFailedOptimize`

```

    void CheckIndexAfterFailedOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("chec...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `CheckIndexAfterSuccessfulOptimize`

```

    void CheckIndexAfterSuccessfulOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `CheckIndexBeforeOptimize`

```

    void CheckIndexBeforeOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check ind...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `ChunkID`

```

            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
            for (auto chunk_id : *chunk_ids_ptr) {
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

                ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
                status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Column`

```
        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInte...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `ColumnDef`

```
        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInte...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `ColumnVector`

```
        {
            auto col1 = ColumnVector::Make(column_def1->type());
            col1->Initialize();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `CommitTxn`

```

        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create secondary index"), TransactionType::kCreateIndex);
            Sta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `ConstraintType`

```
        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInte...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Convert`

```

        // Convert to raw pointers for the API call
        for (auto &param : index_param_list) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Create`

```

        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInt...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `CreateIndex`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create secondary index"), TransactionType::kCreateIndex);
     ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Creating`

```

        LOG_INFO("Creating HNSW index with parameters: metric=l2, encode=plain");
        LOG_INFO("HNSW params size: " + std::to_string(index_param_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `call`

```

        // Convert to raw pointers for the API call
        for (auto &param : index_param_list) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `catch`

```
            LOG_INFO("Successfully created HNSW index: " + *index_name3);
        } catch (const std::exception &e) {
            FAIL() << "Failed to...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `check`

```
    void CheckIndexBeforeOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check inde...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `chunk`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `chunk_id`

```

            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `chunk_ids_ptr`

```

            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `chunk_info_ptr`

```

                ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
                status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `chunks`

```
            EXPECT_TRUE(status.ok());
            // Before optimization, each segment should have multiple chunks (due to Append)
            EXPECT_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `class`

```

class TestTxnReplayOptimize : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `cleanup`

```
    ~TestTxnReplayOptimize() override {
        // No manual cleanup needed - using RAII with unique_ptr
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `col1`

```
        {
            auto col1 = ColumnVector::Make(column_def1->type());
            col1->Initialize();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `col2`

```
        {
            auto col2 = ColumnVector::Make(column_def2->type());
            col2->Initialize();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `col3`

```
        {
            auto col3 = ColumnVector::Make(column_def3->type());
            col3->Initialize();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `col4`

```
        {
            auto col4 = ColumnVector::Make(column_def4->type());
            col4->Initialize();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `column_def1`

```
        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInte...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `column_def2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "id", std::set<ConstraintType>());
        col...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `column_def3`

```
        auto embedding_type_info = EmbeddingInfo::Make(EmbeddingDataType::kElemFloat, 4);
        column_def3 = std::make_shared<ColumnDef>(2,
       ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `column_def4`

```

        column_def4 = std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kFloat), "float_col", std::set<ConstraintType>());

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `columns`

```

        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInt...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `commit`

```

TEST_P(TestTxnReplayOptimize, DISABLED_SLOW_test_optimize_commit) {
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `conflict`

```

    // Try to optimize but it will be rolled back due to conflict
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `consolidation`

```
            EXPECT_TRUE(status.ok());
            // After failed optimization, each segment should still have multiple chunks (no consolidation)
    ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `const`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `count`

```

            // Verify each chunk has the expected row count
            for (auto chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `create`

```
        try {
            LOG_INFO("Attempting to create HNSW index with column: " + column_def3->name());
            index_def3 = IndexHnsw::Make(in...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `created`

```
            EXPECT_TRUE(index_def3 != nullptr);
            LOG_INFO("Successfully created HNSW index: " + *index_name3);
        } catch (const std::...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `DISABLED_SLOW_test_optimize_commit`

```

TEST_P(TestTxnReplayOptimize, DISABLED_SLOW_test_optimize_commit) {
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `DISABLED_SLOW_test_optimize_interrupt`

```

TEST_P(TestTxnReplayOptimize, DISABLED_SLOW_test_optimize_interrupt) {
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `DISABLED_SLOW_test_optimize_rollback`

```

TEST_P(TestTxnReplayOptimize, DISABLED_SLOW_test_optimize_rollback) {
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `DataBlock`

```

    std::shared_ptr<DataBlock> make_input_block() {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `DataType`

```
        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInte...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Don`

```
        EXPECT_TRUE(status.ok());
        // Don't commit - simulate interruption
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `DropTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = txn...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Dump`

```

            // Dump all indexes for segment 0 after each append (each block)
            auto *dump_txn = new_txn_mgr->BeginTxn(std::make_unique<std:...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `DumpMemIndex`

```
            auto *dump_txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump mem indexes block {}", block_id)),
                ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `data`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :default_values;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `db_name`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `default_db`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `default_values`

```
import :db_meta;
import :default_values;
import :index_secondary;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `different`

```

        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInt...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `dimensional`

```

        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddi...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `drop`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = txn...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `due`

```
            EXPECT_TRUE(status.ok());
            // Before optimization, each segment should have multiple chunks (due to Append)
            EXPECT_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `dump`

```

    // Helper function to prepare table with indexes, data, and dumped indexes
    void PrepareTableWithIndexesAndData() {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `dump_status`

```

            Status dump_status = dump_txn->DumpMemIndex(*db_name, *table_name, *index_name1, 0);
            EXPECT_TRUE(dump_status.ok());
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `dump_txn`

```
            // Dump all indexes for segment 0 after each append (each block)
            auto *dump_txn = new_txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `dumped`

```

    // Helper function to prepare table with indexes, data, and dumped indexes
    void PrepareTableWithIndexesAndData() {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status2.ok());
        EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({0})); // 1 segment

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_FALSE(status.ok());
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `EXPECT_GT`

```
            // Before optimization, each segment should have multiple chunks (due to Append)
            EXPECT_GT(chunk_ids_ptr->size(), 1); // More ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `EXPECT_NE`

```
                    for (auto original_chunk_id : original_chunk_ids) {
                        EXPECT_NE(chunk_id, original_chunk_id); // Should be d...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            index_def3 = IndexHnsw::Make(index_name3, std::make_shared<std::string>(), "idx_file3.idx", {column_def3->name()}, index_param_list_ptr);
...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Each`

```
                EXPECT_TRUE(status.ok());
                EXPECT_GT(chunk_info_ptr->row_cnt_, 0); // Each chunk should have some rows
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `EmbeddingDataType`

```
        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `EmbeddingInfo`

```
        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Embeddings`

```

        // Column 3: Embeddings for HNSW index
        {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `each`

```
            EXPECT_TRUE(status.ok());
            // Before optimization, each segment should have multiple chunks (due to Append)
            EXPECT_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `embedding`

```
import statement_common;
import embedding_info;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `embedding_col`

```
                                                  std::make_shared<DataType>(LogicalType::kEmbedding, embedding_type_info),
                          ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `embedding_info`

```
import statement_common;
import embedding_info;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `embedding_type_info`

```
        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `encode`

```
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
        index_param_list.push_back(std::make_uniqu...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `end`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col1->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `exactly`

```
            EXPECT_TRUE(status.ok());
            // After successful optimization, each segment should have exactly ONE chunk
            EXPECT_EQ(c...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `exception`

```
            LOG_INFO("Successfully created HNSW index: " + *index_name3);
        } catch (const std::exception &e) {
            FAIL() << "Failed to...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `expected`

```

            // Verify each chunk has the expected row count
            for (auto chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## F

### `FAIL`

```
        } catch (const std::exception &e) {
            FAIL() << "Failed to create HNSW index: " << e.what();
        }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Failed`

```
        } catch (const std::exception &e) {
            FAIL() << "Failed to create HNSW index: " << e.what();
        }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Finalize`

```

        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Float`

```
        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Four`

```
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr->row_cnt_, block_row_cnt * 4); // Four...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `f32`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                std::vector<f32> embedding = {static_cast<f32>(i), static_cast<f32>(i + 1), stat...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `failed`

```

        // After failed optimization, should still have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSe...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `find`

```
            // Verify that the new chunk ID is the last one (highest ID)
            auto original_chunks_it = original_chunk_ids_.find(index_name);
 ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `float`

```

        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddi...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `float_col`

```

        column_def4 = std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kFloat), "float_col", std::set<ConstraintType>());

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `fmt`

```
            // Dump all indexes for segment 0 after each append (each block)
            auto *dump_txn = new_txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `following`

```

        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `format`

```
            // Dump all indexes for segment 0 after each append (each block)
            auto *dump_txn = new_txn_mgr->BeginTxn(std::make_unique<std::...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `from`

```

        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `fulltext`

```

        index_name2 = std::make_shared<std::string>("idx_fulltext");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::stri...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `function`

```

    // Helper function to prepare table with indexes, data, and dumped indexes
    void PrepareTableWithIndexesAndData() {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## G

### `GetChunkIDs1`

```
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `GetChunkInfo`

```
                ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
                status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
                ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        // Before optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegmentIndexIDs...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_index_meta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `get`

```
        for (auto &param : index_param_list) {
            index_param_list_ptr.push_back(param.get());
        }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `greater`

```
                    const std::vector<ChunkID> &original_chunk_ids = segment_chunks_it->second;
                    // The new chunk ID should be grea...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## H

### `HNSW`

```

        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Helper`

```

    // Helper function to prepare table with indexes, data, and dumped indexes
    void PrepareTableWithIndexesAndData() {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `has`

```

            // Verify each chunk has the expected row count
            for (auto chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `have`

```

        // Before optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegmentIndexID...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `highest`

```

            // Verify that the new chunk ID is the last one (highest ID)
            auto original_chunks_it = original_chunk_ids_.find(index_name);
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## I

### `IDs`

```

        // Column 1: Integer IDs
        {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayOptimize,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `IndexBase`

```
    std::shared_ptr<std::string> index_name1{};
    std::shared_ptr<IndexBase> index_def1{};
    std::shared_ptr<std::string> index_name2{};
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `IndexFullText`

```
        index_name2 = std::make_shared<std::string>("idx_fulltext");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::strin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `IndexHnsw`

```
            LOG_INFO("Attempting to create HNSW index with column: " + column_def3->name());
            index_def3 = IndexHnsw::Make(index_name3, std...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `IndexSecondary`

```
        index_name1 = std::make_shared<std::string>("idx_secondary");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::str...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `InitParameter`

```
        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_p...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Initialize`

```
            auto col1 = ColumnVector::Make(column_def1->type());
            col1->Initialize();
            for (u32 i = 0; i < block_row_cnt; ++i) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Insert`

```
            }
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `InsertVector`

```
            }
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Integer`

```
        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInte...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx`

```
        // Create different types of indexes
        index_name1 = std::make_shared<std::string>("idx_secondary");
        index_def1 = IndexSecondary...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx_file1`

```
        index_name1 = std::make_shared<std::string>("idx_secondary");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::str...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx_file2`

```
        index_name2 = std::make_shared<std::string>("idx_fulltext");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::strin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx_file3`

```
            LOG_INFO("Attempting to create HNSW index with column: " + column_def3->name());
            index_def3 = IndexHnsw::Make(index_name3, std...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx_file4`

```
        index_name4 = std::make_shared<std::string>("idx_secondary2");
        index_def4 = IndexSecondary::Make(index_name4, std::make_shared<std::st...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx_fulltext`

```

        index_name2 = std::make_shared<std::string>("idx_fulltext");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::stri...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx_hnsw`

```

        index_name3 = std::make_shared<std::string>("idx_hnsw");

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx_secondary`

```
        // Create different types of indexes
        index_name1 = std::make_shared<std::string>("idx_secondary");
        index_def1 = IndexSecondary...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `idx_secondary2`

```

        index_name4 = std::make_shared<std::string>("idx_secondary2");
        index_def4 = IndexSecondary::Make(index_name4, std::make_shared<std::s...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_base`

```
import :mem_index;
import :index_base;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_def1`

```
        index_name1 = std::make_shared<std::string>("idx_secondary");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::str...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_def2`

```
        index_name2 = std::make_shared<std::string>("idx_fulltext");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::strin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_def3`

```
            LOG_INFO("Attempting to create HNSW index with column: " + column_def3->name());
            index_def3 = IndexHnsw::Make(index_name3, std...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_def4`

```
        index_name4 = std::make_shared<std::string>("idx_secondary2");
        index_def4 = IndexSecondary::Make(index_name4, std::make_shared<std::st...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_full_text`

```
import :index_secondary;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :mem_index;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_met...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_name`

```
        // Create different types of indexes
        index_name1 = std::make_shared<std::string>("idx_secondary");
        index_def1 = IndexSecondary...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_name1`

```
        // Create different types of indexes
        index_name1 = std::make_shared<std::string>("idx_secondary");
        index_def1 = IndexSecondary...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_name2`

```

        index_name2 = std::make_shared<std::string>("idx_fulltext");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::stri...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_name3`

```

        index_name3 = std::make_shared<std::string>("idx_hnsw");

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_name4`

```

        index_name4 = std::make_shared<std::string>("idx_secondary2");
        index_def4 = IndexSecondary::Make(index_name4, std::make_shared<std::s...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_param_list`

```
        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_p...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_param_list_ptr`

```
        std::vector<std::unique_ptr<InitParameter>> index_param_list;
        std::vector<InitParameter *> index_param_list_ptr;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `index_secondary`

```
import :default_values;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `indexes`

```

        // Create different types of indexes
        index_name1 = std::make_shared<std::string>("idx_secondary");
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.replay_optimize;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.replay_optimize;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `input_block`

```

    std::shared_ptr<DataBlock> make_input_block() {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `int`

```
import constant_expr;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `internal_types`

```
import constant_expr;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `interrupt`

```

TEST_P(TestTxnReplayOptimize, DISABLED_SLOW_test_optimize_interrupt) {
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `interruption`

```
        EXPECT_TRUE(status.ok());
        // Don't commit - simulate interruption
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `into`

```

        // Insert data into 1 segment with 4 blocks, dump indexes after each append
        for (int block_id = 0; block_id < 4; ++block_id) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `LOG_INFO`

```

        LOG_INFO("Creating HNSW index with parameters: metric=l2, encode=plain");
        LOG_INFO("HNSW params size: " + std::to_string(index_param_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `LogicalType`

```
        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInte...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `last`

```

            // Verify that the new chunk ID is the last one (highest ID)
            auto original_chunks_it = original_chunk_ids_.find(index_name);
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import constant_expr;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## M

### `Make`

```
        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `MakeEmbedding`

```
                std::vector<f32> embedding = {static_cast<f32>(i), static_cast<f32>(i + 1), static_cast<f32>(i + 2), static_cast<f32>(i + 3)};
       ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `MakeFloat`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col4->AppendValue(Value::MakeFloat(static_cast<f32>(i) * 1.5f));
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `MakeInt`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col1->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `MakeVarchar`

```
                std::string text_value = "text_" + std::to_string(i);
                col2->AppendValue(Value::MakeVarchar(text_value));
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `More`

```
            // Before optimization, each segment should have multiple chunks (due to Append)
            EXPECT_GT(chunk_ids_ptr->size(), 1); // More ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `make_input_block`

```

    std::shared_ptr<DataBlock> make_input_block() {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `make_shared`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `make_unique`

```
        // Add required parameters for HNSW index
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `manual`

```
    ~TestTxnReplayOptimize() override {
        // No manual cleanup needed - using RAII with unique_ptr
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `map`

```
    // Store original chunk IDs for verification
    std::map<std::string, std::map<SegmentID, std::vector<ChunkID>>> original_chunk_ids_{};
};
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `max`

```
                    // The new chunk ID should be greater than all original chunk IDs
                    ChunkID max_original_chunk_id = 0;
         ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `max_original_chunk_id`

```
                    // The new chunk ID should be greater than all original chunk IDs
                    ChunkID max_original_chunk_id = 0;
         ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `mem`

```
import :index_hnsw;
import :mem_index;
import :index_base;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `mem_index`

```
import :index_hnsw;
import :mem_index;
import :index_base;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `metric`

```
        // Add required parameters for HNSW index
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `multiple`

```
            EXPECT_TRUE(status.ok());
            // Before optimization, each segment should have multiple chunks (due to Append)
            EXPECT_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnReplayOptimize,
                         ::testing::Values(TestTxnReplayOptimize::NEW_CONFIG_PATH, TestTxnReplayOptimi...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnReplayOptimize,
                         ::testing::Values(TestTxnReplayOptimize::NEW_CONFIG_PATH, TestTxnReplayOptimi...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnReplayOptimize : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `needed`

```
    ~TestTxnReplayOptimize() override {
        // No manual cleanup needed - using RAII with unique_ptr
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `new`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `new_txn_mgr`

```
    void CheckIndexBeforeOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check inde...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `nullptr`

```
            index_def3 = IndexHnsw::Make(index_name3, std::make_shared<std::string>(), "idx_file3.idx", {column_def3->name()}, index_param_list_ptr);
...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## O

### `ONE`

```
            EXPECT_TRUE(status.ok());
            // After successful optimization, each segment should have exactly ONE chunk
            EXPECT_EQ(c...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Optimize`

```

class TestTxnReplayOptimize : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `OptimizeTableIndexes`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize"), TransactionType::kOptimizeIndex);
        Status status = txn->Op...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `one`

```
            // Before optimization, each segment should have multiple chunks (due to Append)
            EXPECT_GT(chunk_ids_ptr->size(), 1); // More ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `optimization`

```

        // Before optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegmentIndexID...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `optimize`

```

module infinity_core:ut.replay_optimize;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `optimize_test_table`

```

        table_name = std::make_shared<std::string>("optimize_test_table");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<s...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `original`

```

            // Store original chunk IDs for verification
            original_chunk_ids_[index_name][segment_id] = *chunk_ids_ptr;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `original_chunk_id`

```
            // Store original chunk IDs for verification
            original_chunk_ids_[index_name][segment_id] = *chunk_ids_ptr;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `original_chunk_ids`

```
            // Store original chunk IDs for verification
            original_chunk_ids_[index_name][segment_id] = *chunk_ids_ptr;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `original_chunk_ids_`

```
            // Store original chunk IDs for verification
            original_chunk_ids_[index_name][segment_id] = *chunk_ids_ptr;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `original_chunks_it`

```
            // Verify that the new chunk ID is the last one (highest ID)
            auto original_chunks_it = original_chunk_ids_.find(index_name);
 ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `other`

```

        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## P

### `Prepare`

```
    // Helper function to prepare table with indexes, data, and dumped indexes
    void PrepareTableWithIndexesAndData() {
        // Create all index...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `PrepareTableWithIndexesAndData`

```
    // Helper function to prepare table with indexes, data, and dumped indexes
    void PrepareTableWithIndexesAndData() {
        // Create all index...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `param`

```

        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `parameters`

```

        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `params`

```
        LOG_INFO("Creating HNSW index with parameters: metric=l2, encode=plain");
        LOG_INFO("HNSW params size: " + std::to_string(index_param_l...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `pattern`

```

        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `plain`

```
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
        index_param_list.push_back(std::make_uniqu...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `pointers`

```

        // Convert to raw pointers for the API call
        for (auto &param : index_param_list) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `prepare`

```

    // Helper function to prepare table with indexes, data, and dumped indexes
    void PrepareTableWithIndexesAndData() {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `proper`

```

        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddi...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `protected`

```
class TestTxnReplayOptimize : public NewReplayTest {
protected:
    void SetUp() override {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `public`

```

class TestTxnReplayOptimize : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `push_back`

```
        // Add required parameters for HNSW index
        index_param_list.push_back(std::make_unique<InitParameter>(InitParameter{"metric", "l2"}));
...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## R

### `RAII`

```
    ~TestTxnReplayOptimize() override {
        // No manual cleanup needed - using RAII with unique_ptr
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `RestartTxnMgr`

```

    RestartTxnMgr();

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `RowID`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `raw`

```

        // Convert to raw pointers for the API call
        for (auto &param : index_param_list) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `replay_optimize`

```

module infinity_core:ut.replay_optimize;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `replay_test`

```
import :ut.base_test;
import :ut.replay_test;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `return`

```
        input_block->Finalize();
        return input_block;
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `rolled`

```

    // Try to optimize but it will be rolled back due to conflict
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `row`

```

        block_row_cnt = 8192;
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `row_cnt_`

```
                EXPECT_TRUE(status.ok());
                EXPECT_GT(chunk_info_ptr->row_cnt_, 0); // Each chunk should have some rows
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `rows`

```
                EXPECT_TRUE(status.ok());
                EXPECT_GT(chunk_info_ptr->row_cnt_, 0); // Each chunk should have some rows
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `SegmentID`

```
        EXPECT_TRUE(status2.ok());
        EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({0})); // 1 segment

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
        for (auto segment_id : *segment_ids_ptr) {
            SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Should`

```
                    for (auto original_chunk_id : original_chunk_ids) {
                        EXPECT_NE(chunk_id, original_chunk_id); // Should be d...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Start`

```

    // Start optimize but interrupt before commit
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Status`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_index_meta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Store`

```

            // Store original chunk IDs for verification
            original_chunk_ids_[index_name][segment_id] = *chunk_ids_ptr;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Successfully`

```
            EXPECT_TRUE(index_def3 != nullptr);
            LOG_INFO("Successfully created HNSW index: " + *index_name3);
        } catch (const std::...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `second`

```
import :default_values;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `secondary`

```
import :default_values;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `segment`

```
import :new_txn;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `segment_chunks_it`

```
            if (original_chunks_it != original_chunk_ids_.end()) {
                auto segment_chunks_it = original_chunks_it->second.find(segment_id...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `segment_id`

```
        // Before optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegmentIndexIDs...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `segment_ids_ptr`

```
        // Before optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegmentIndexIDs...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `segment_meta`

```
import :new_txn;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `set`

```
        // Create columns for different index types
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInte...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<DataBlock> make_input_block() {
        auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `should`

```

        // Before optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegmentIndexID...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `simulate`

```
        EXPECT_TRUE(status.ok());
        // Don't commit - simulate interruption
    }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `size`

```
        LOG_INFO("Creating HNSW index with parameters: metric=l2, encode=plain");
        LOG_INFO("HNSW params size: " + std::to_string(index_param_l...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `some`

```
                EXPECT_TRUE(status.ok());
                EXPECT_GT(chunk_info_ptr->row_cnt_, 0); // Each chunk should have some rows
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import embedding_info;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `static_cast`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                std::vector<f32> embedding = {static_cast<f32>(i), static_cast<f32>(i + 1), stat...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `status2`

```
        // Before optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegmentIndexIDs...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `std`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `still`

```

        // After failed optimization, should still have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSe...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `string`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `successful`

```

        // After successful optimization, should have 1 segment (0) with 4 blocks
        auto [segment_ids_ptr, status2] = table_index_meta->GetSegm...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnReplayOptimize, DISABLED_SLOW_test_optimize_commit) {
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `TableDef`

```
        table_name = std::make_shared<std::string>("optimize_test_table");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<st...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `TestTxnReplayOptimize`

```

class TestTxnReplayOptimize : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayOptimize,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Text`

```
        index_name2 = std::make_shared<std::string>("idx_fulltext");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::strin...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `The`

```
                    const std::vector<ChunkID> &original_chunk_ids = segment_chunks_it->second;
                    // The new chunk ID should be grea...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `TransactionType`

```
    void CheckIndexBeforeOptimize(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check inde...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Try`

```

    // Try to optimize but it will be rolled back due to conflict
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `table_name`

```

        table_name = std::make_shared<std::string>("optimize_test_table");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<s...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `testing`

```
                         TestTxnReplayOptimize,
                         ::testing::Values(TestTxnReplayOptimize::NEW_CONFIG_PATH, TestTxnReplayOptimi...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `tests`

```

        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `text_`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "id", std::set<ConstraintType>());
        col...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `text_col`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "id", std::set<ConstraintType>());
        col...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `text_value`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                std::string text_value = "text_" + std::to_string(i);
                col2->Appe...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `than`

```
            // Before optimization, each segment should have multiple chunks (due to Append)
            EXPECT_GT(chunk_ids_ptr->size(), 1); // More ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `that`

```

            // Verify that the new chunk ID is the last one (highest ID)
            auto original_chunks_it = original_chunk_ids_.find(index_name);
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `tie`

```
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `to`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `to_string`

```
        LOG_INFO("Creating HNSW index with parameters: metric=l2, encode=plain");
        LOG_INFO("HNSW params size: " + std::to_string(index_param_l...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `try`

```

        try {
            LOG_INFO("Attempting to create HNSW index with column: " + column_def3->name());
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `txn2`

```
    {
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        std::shared_ptr<DataBlock...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `types`

```
import constant_expr;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `u32`

```
            col1->Initialize();
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col1->AppendValue(Value::MakeInt(i));
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `unique_ptr`

```
        // Create HNSW index with proper parameters following the pattern from other tests
        std::vector<std::unique_ptr<InitParameter>> index_p...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## V

### `Value`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col1->AppendValue(Value::MakeInt(i));
            }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Values`

```
                         TestTxnReplayOptimize,
                         ::testing::Values(TestTxnReplayOptimize::NEW_CONFIG_PATH, TestTxnReplayOptimi...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Verify`

```

            // Verify each chunk has the expected row count
            for (auto chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `values`

```
import :db_meta;
import :default_values;
import :index_secondary;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `vectors`

```

        // Create embedding column with proper type info (4-dimensional float vectors)
        auto embedding_type_info = EmbeddingInfo::Make(Embeddi...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `verification`

```

            // Store original chunk IDs for verification
            original_chunk_ids_[index_name][segment_id] = *chunk_ids_ptr;
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `what`

```
        } catch (const std::exception &e) {
            FAIL() << "Failed to create HNSW index: " << e.what();
        }
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `will`

```

    // Try to optimize but it will be rolled back due to conflict
    {
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_optimize_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
