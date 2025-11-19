# Keywords Index: buffer_obj_ut.cpp

**Source:** `src/unit_test/storage/buffer/buffer_obj_ut.cpp`
**Total Keywords:** 373

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
            auto append_status = txn->Append(*db_name, *table_name, data_block);
            ASSERT_TRUE(append_status.ok());

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `AllocateBufferObject`

```
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1, test_fname1, test_size1, persistence_manager);
    auto buf1 =...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Append`

```
        for (size_t i = 0; i < kInsertN; ++i) {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionTy...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `AppendValue`

```
                Value v = Value::MakeEmbedding(vec);
                column_vector->AppendValue(v);
            }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `append_status`

```

            auto append_status = txn->Append(*db_name, *table_name, data_block);
            ASSERT_TRUE(append_status.ok());
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `auto`

```
    void WaitCleanup(Storage *storage) {
        auto cleanup_task = std::make_shared<CleanupTask>();
        TxnTimeStamp cur_cleanup_ts;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BaseTest`

```

class BufferObjTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        auto begin_ts = txn->BeginTS();
        ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BeginTxn`

```
        do {
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (n...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BlockMeta`

```
            EXPECT_EQ(block_id, idx);
            BlockMeta block_meta(block_id, segment_meta);
            NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BlockOffset`

```

            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BufferManager`

```
    auto *persistence_manager = storage->persistence_manager();
    BufferManager buffer_manager(memory_limit, base_dir, temp_dir, persistence_manager...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BufferObj`

```

class BufferObjTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BufferObjTest`

```

class BufferObjTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BufferStatus`

```
    // kNew, kEphemeral
    EXPECT_EQ(buf1->status(), BufferStatus::kNew);
    EXPECT_EQ(buf1->type(), BufferType::kEphemeral);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `BufferType`

```
    EXPECT_EQ(buf1->status(), BufferStatus::kNew);
    EXPECT_EQ(buf1->type(), BufferType::kEphemeral);

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `base_dir`

```
    auto temp_dir = std::make_shared<std::string>(data_dir + "/spill");
    auto base_dir = std::make_shared<std::string>(GetFullDataDir());

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `base_table_ref`

```
import :status;
import :base_table_ref;
import :index_hnsw;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        auto begin_ts = txn->BeginTS();
        ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `bg_task`

```
import :index_hnsw;
import :bg_task;
import :physical_import;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `block_id`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `block_offset_end`

```

            size_t row_count = state.block_offset_end();
            EXPECT_EQ(row_count, DEFAULT_BLOCK_CAPACITY);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `bool`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `buf1`

```
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1, test_fname1, test_size1, persistence_manager);
    auto buf1 =...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `buf2`

```
    auto file_worker2 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir2, test_fname2, test_size2, persistence_manager);
    auto buf2 =...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_manager;
import :buffer_handle;
import :buffer_obj;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `buffer_manager`

```
import :logger;
import :buffer_manager;
import :buffer_handle;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `buffer_mgr`

```
    auto *txn_mgr = storage->new_txn_manager();
    //    BufferManager *buffer_mgr = storage->buffer_manager();

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `buffer_obj`

```

module infinity_core:ut.buffer_obj;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `CREATE`

```

    // CREATE TABLE test_hnsw (col1 embedding(float,128));
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `CheckState`

```
        EXPECT_EQ(buf1->status(), BufferStatus::kLoaded);
        buf1->CheckState();
    }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Checkpoint`

```
        do {
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (n...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `CleanupTask`

```
    void WaitCleanup(Storage *storage) {
        auto cleanup_task = std::make_shared<CleanupTask>();
        TxnTimeStamp cur_cleanup_ts;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ColumnDef`

```
    // CREATE TABLE test_hnsw (col1 embedding(float,128));
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
    {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ColumnID`

```
        std::set<ConstraintType> constraints;
        ColumnID column_id = 0;
        column_defs.push_back(
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ColumnMeta`

```
                size_t column_idx = 0;
                ColumnMeta column_meta(column_idx, block_meta);
                ColumnVector col;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ColumnVector`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
            std::vector<std::share...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ColumnVectorMode`

```

                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
       ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `CommitTS`

```
        auto begin_ts = txn->BeginTS();
        auto commit_ts = txn->CommitTS();

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `CommitTxn`

```
        if (status.ok()) {
            status = txn_mgr->CommitTxn(new_txn);
        }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        auto status = txn->Create...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ConstraintType`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kNotNull);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `CreateIndex`

```
    }
    // CreateIndex
    {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `CreateTable`

```
                                                   column_defs);
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `cases`

```
TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `check`

```
        do {
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (n...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `checkpoint`

```
        do {
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (n...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :mem_index;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `class`

```

class BufferObjTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `cleanup_task`

```
    void WaitCleanup(Storage *storage) {
        auto cleanup_task = std::make_shared<CleanupTask>();
        TxnTimeStamp cur_cleanup_ts;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `col`

```
import :table_def;
import :column_vector;
import :value;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `col1`

```
    auto index_name = std::make_shared<std::string>("hnsw_index");
    auto column_name = std::make_shared<std::string>("col1");

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_def`

```
import global_resource_usage;
import column_def;
import logical_type;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_def_ptr`

```
            auto embedding_info = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128);
            auto column_def_ptr =
             ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_defs`

```
    // CREATE TABLE test_hnsw (col1 embedding(float,128));
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
    {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_id`

```
            constraints.insert(ConstraintType::kNotNull);
            i64 column_id = 0;
            auto embedding_info = std::make_shared<EmbeddingI...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_idx`

```
            {
                size_t column_idx = 0;
                ColumnMeta column_meta(column_idx, block_meta);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :new_catalog;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_name`

```
    auto index_name = std::make_shared<std::string>("hnsw_index");
    auto column_name = std::make_shared<std::string>("col1");

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_vector`

```
import :table_def;
import :column_vector;
import :value;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `column_vectors`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
            std::vector<std::share...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `columns1`

```
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        std::vector<std::string> ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `commit_ts`

```
        } while (new_txn == nullptr); // wait until we get a new transaction, which means no other checkpoint is running
        TxnTimeStamp max_comm...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `compilation_config`

```
import extra_ddl_info;
import compilation_config;
import knn_expr;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `config`

```
import extra_ddl_info;
import compilation_config;
import knn_expr;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `config_path`

```
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_obj.toml");
    //    Re...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `conflict_type`

```
        const std::string &table_name = "test_hnsw";
        auto conflict_type = ConflictType::kError;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `const`

```

    constexpr u64 kInsertN = 2;
    constexpr u64 kImportSize = 8192;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `constexpr`

```

    constexpr u64 kInsertN = 2;
    constexpr u64 kImportSize = 8192;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `constraints`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kNotNull);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `create`

```
                                                   column_defs);
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        auto status = txn->GetTableMeta(*db_name, *table_name, d...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `cur_cleanup_ts`

```
        auto cleanup_task = std::make_shared<CleanupTask>();
        TxnTimeStamp cur_cleanup_ts;
        cleanup_task->Execute(0, cur_cleanup_ts);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `DEFAULT_BLOCK_CAPACITY`

```

            EXPECT_EQ(range.second, DEFAULT_BLOCK_CAPACITY);

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `DISABLED_SLOW_test_multiple_threads_read`

```

TEST_F(BufferObjTest, DISABLED_SLOW_test_multiple_threads_read) {
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `DataBlock`

```
            column_vectors.push_back(column_vector);
            auto data_block = DataBlock::Make();
            data_block->Init(column_vectors);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `DataFileWorker`

```
    auto test_fname1 = std::make_shared<std::string>("test1");
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1,...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `DataType`

```
            i64 column_id = 0;
            auto embedding_info = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128);
            auto...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Destroy`

```
TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Drop`

```
    }
    // Drop Table
    {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `DropTable`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        auto status = txn->Drop...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `data`

```
import :buffer_obj;
import :data_file_worker;
import :infinity_context;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `data1`

```
        auto handle1 = buf1->Load();
        [[maybe_unused]] auto data1 = handle1.GetDataMut();
        // kFreed, kEphemeral -> kLoaded, kEphemeral
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `data_block`

```
import :storage;
import :data_block;
import :new_txn_manager;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `data_dir`

```
    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(data_dir + "/spill");
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `data_file_worker`

```
import :buffer_obj;
import :data_file_worker;
import :infinity_context;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import extra_ddl_info;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `db_name`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto table_name = std::make_shared<std::string>("test_hnsw");
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `default_db`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto table_name = std::make_shared<std::string>("test_hnsw");
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `default_values`

```
import :persistence_manager;
import :default_values;
import :txn_state;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `delete`

```
        for (auto *init_parameter : parameters1) {
            delete init_parameter;
        }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `dir1`

```
    size_t test_size1 = 1024;
    auto file_dir1 = std::make_shared<std::string>("dir1");
    auto test_fname1 = std::make_shared<std::string>("test1"...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `dir2`

```
    size_t test_size2 = 1024;
    auto file_dir2 = std::make_shared<std::string>("dir2");
    auto test_fname2 = std::make_shared<std::string>("test2"...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `dirty`

```
TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `drop`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        auto status = txn->Drop...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    // kNew, kEphemeral
    EXPECT_EQ(buf1->status(), BufferStatus::kNew);
    EXPECT_EQ(buf1->type(), BufferType::kEphemeral);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            has_next = state.Next(offset, range);
            EXPECT_FALSE(has_next);

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `EXPECT_NE`

```
    auto *storage = InfinityContext::instance().storage();
    EXPECT_NE(storage, nullptr);
    EXPECT_EQ(storage->buffer_manager()->memory_limit(), (...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        auto status = txn->CreateTable("default_db", std::move(tbl1_def), ConflictType::kError);
        EXPECT_TRUE(status.ok());
        txn_mgr->Co...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Earlier`

```
TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `EmbeddingDataType`

```
            i64 column_id = 0;
            auto embedding_info = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128);
            auto...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `EmbeddingInfo`

```
            i64 column_id = 0;
            auto embedding_info = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128);
            auto...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Execute`

```
        TxnTimeStamp cur_cleanup_ts;
        cleanup_task->Execute(0, cur_cleanup_ts);
    }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ef_construction`

```
        parameters1.emplace_back(new InitParameter("m", "16"));
        parameters1.emplace_back(new InitParameter("ef_construction", "200"));

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `embedding`

```
import statement_common;
import embedding_info;
import internal_types;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `embedding_info`

```
import statement_common;
import embedding_info;
import internal_types;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `emplace_back`

```
                std::make_shared<ColumnDef>(column_id, std::make_shared<DataType>(LogicalType::kEmbedding, embedding_info), "col1", constraints);
    ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `encode`

```
        parameters1.emplace_back(new InitParameter("metric", "l2"));
        parameters1.emplace_back(new InitParameter("encode", "plain"));
        p...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `endif`

```
    infinity::GlobalResourceUsage::Init();
#endif
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_b...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `extra_ddl_info`

```
import data_type;
import extra_ddl_info;
import compilation_config;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## F

### `false`

```
        auto last_checkpoint_ts = wal_manager->LastCheckpointTS();
        auto status = new_txn->Checkpoint(last_checkpoint_ts, false);
        if (s...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `file_dir1`

```
    size_t test_size1 = 1024;
    auto file_dir1 = std::make_shared<std::string>("dir1");
    auto test_fname1 = std::make_shared<std::string>("test1"...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `file_dir2`

```
    size_t test_size2 = 1024;
    auto file_dir2 = std::make_shared<std::string>("dir2");
    auto test_fname2 = std::make_shared<std::string>("test2"...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `file_worker1`

```
    auto test_fname1 = std::make_shared<std::string>("test1");
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1,...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `file_worker2`

```
    auto test_fname2 = std::make_shared<std::string>("test2");
    auto file_worker2 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir2,...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `first`

```
TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `float`

```

    // CREATE TABLE test_hnsw (col1 embedding(float,128));
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## G

### `Get`

```
        i64 wal_size{};
        std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
         ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetColumnVector`

```

                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
       ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetCommitState`

```
        i64 wal_size{};
        std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetDataMut`

```
        auto handle1 = buf1->Load();
        [[maybe_unused]] auto data1 = handle1.GetDataMut();
        // kFreed, kEphemeral -> kLoaded, kEphemeral
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetFullDataDir`

```
    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(data_dir + "/spill");
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetMemIndex`

```

            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            EXPECT_NE(mem_index, nullptr);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetObjectCount`

```
#ifdef INFINITY_DEBUG
    EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
    EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCoun...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetRawMemoryCount`

```
    EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
    EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
    infinity:...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
            {
                auto [segment_ids, status] = table_meta->GetSegmentIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        for (const std::string &index_name : index_names) {
            status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, ta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        auto status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GetValueByIndex`

```
                for (size_t row_id = 0; row_id < kImportSize; ++row_id) {
                    Value v1 = col.GetValueByIndex(row_id);
                ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
    EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCoun...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `get`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `get_column_def`

```

                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
       ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import column_def;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## H

### `handle1`

```
    {
        auto handle1 = buf1->Load();
        // kNew, kEphemeral -> kLoaded, kEphemeral
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `handle2`

```
    {
        auto handle2 = buf2->Load();
    }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `has_next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `hnsw_index`

```

TEST_F(BufferObjTest, test_hnsw_index_buffer_obj_shutdown) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `hnsw_index_test_hnsw`

```
        auto index_base_hnsw =
            IndexHnsw::Make(index_name, std::make_shared<std::string>("test_comment"), "hnsw_index_test_hnsw", columns1...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    RemoveDbDirs();
#ifdef INFINITY_DEBUG
    EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Index`

```
    }
    // CreateIndex
    {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `IndexHnsw`

```
        auto index_base_hnsw =
            IndexHnsw::Make(index_name, std::make_shared<std::string>("test_comment"), "hnsw_index_test_hnsw", columns1...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Infinity`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
    RemoveDbDirs();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `InfinityContext`

```
    //    RemoveDbDirs();
    infinity::InfinityContext::instance().InitPhase1(config_path);
    infinity::InfinityContext::instance().InitPhase2();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Init`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
    RemoveDbDirs();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `InitParameter`

```
        std::vector<std::string> columns1{"col1"};
        std::vector<InitParameter *> parameters1;
        parameters1.emplace_back(new InitParamete...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `InitPhase1`

```
    //    RemoveDbDirs();
    infinity::InfinityContext::instance().InitPhase1(config_path);
    infinity::InfinityContext::instance().InitPhase2();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `InitPhase2`

```
    infinity::InfinityContext::instance().InitPhase1(config_path);
    infinity::InfinityContext::instance().InitPhase2();

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Initialize`

```
            auto column_vector = ColumnVector::Make(column_defs[0]->type());
            column_vector->Initialize();
            for (size_t j = 0; j...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Insert`

```

    constexpr u64 kInsertN = 2;
    constexpr u64 kImportSize = 8192;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `i64`

```
        TxnTimeStamp max_commit_ts{};
        i64 wal_size{};
        std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `idx`

```

        // create index idx1
        auto status = txn->CreateIndex(db_name, table_name, index_base_hnsw, conflict_type);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `idx1`

```

        // create index idx1
        auto status = txn->CreateIndex(db_name, table_name, index_base_hnsw, conflict_type);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ifdef`

```
    RemoveDbDirs();
#ifdef INFINITY_DEBUG
    EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `index`

```
import :base_table_ref;
import :index_hnsw;
import :bg_task;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `index1`

```

        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("check index1"), TransactionType::kRead);

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `index_base_hnsw`

```

        auto index_base_hnsw =
            IndexHnsw::Make(index_name, std::make_shared<std::string>("test_comment"), "hnsw_index_test_hnsw", columns...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `index_hnsw`

```
import :base_table_ref;
import :index_hnsw;
import :bg_task;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        std::vector<std::string> index_names;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `index_name`

```
    auto table_name = std::make_shared<std::string>("test_hnsw");
    auto index_name = std::make_shared<std::string>("hnsw_index");
    auto column_n...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `index_names`

```
        std::string index_key;
        std::vector<std::string> index_names;
        Status status = txn->ListIndex(*db_name, *table_name, index_names...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.buffer_obj;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `infinity_context`

```
import :data_file_worker;
import :infinity_context;
import :storage;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.buffer_obj;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `infinity_exception`

```
import :infinity;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `init_parameter`

```
            IndexHnsw::Make(index_name, std::make_shared<std::string>("test_comment"), "hnsw_index_test_hnsw", columns1, parameters1);
        for (au...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `insert`

```
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kNotNull);
            i64 column_id = 0;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `instance`

```
TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `internal_types`

```
import embedding_info;
import internal_types;
import third_party;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## J

### `join`

```
    for (size_t i = 0; i < kThreadN; ++i) {
        ths[i].join();
    }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `knn_expr`

```
import compilation_config;
import knn_expr;
import statement_common;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `LastCheckpointTS`

```
        new_txn->SetWalSize(wal_size);
        auto last_checkpoint_ts = wal_manager->LastCheckpointTS();
        auto status = new_txn->Checkpoint(la...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ListIndex`

```
        std::vector<std::string> index_names;
        Status status = txn->ListIndex(*db_name, *table_name, index_names);
        EXPECT_TRUE(status.o...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Load`

```
    {
        auto handle1 = buf1->Load();
        // kNew, kEphemeral -> kLoaded, kEphemeral
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `LocalUnInit`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
    RemoveDbDirs();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `LogicalType`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id, std::make_shared<DataType>(LogicalType::kEmbedding, embedding...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `last_checkpoint_ts`

```
        new_txn->SetWalSize(wal_size);
        auto last_checkpoint_ts = wal_manager->LastCheckpointTS();
        auto status = new_txn->Checkpoint(la...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `leave`

```
TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :buffer_manager;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `logical_type`

```
import column_def;
import logical_type;
import data_type;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## M

### `Make`

```
        auto index_base_hnsw =
            IndexHnsw::Make(index_name, std::make_shared<std::string>("test_comment"), "hnsw_index_test_hnsw", columns1...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `MakeBigInt`

```
            for (u64 j = 0; j < kImportSize; ++j) {
                Value v = Value::MakeBigInt(i * 1000 + j);
                column_vector->AppendVa...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `MakeEmbedding`

```
                }
                Value v = Value::MakeEmbedding(vec);
                column_vector->AppendValue(v);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `MemIndex`

```

            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            EXPECT_NE(mem_index, nullptr);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `make_shared`

```
    void WaitCleanup(Storage *storage) {
        auto cleanup_task = std::make_shared<CleanupTask>();
        TxnTimeStamp cur_cleanup_ts;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `make_unique`

```
        do {
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (n...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `max_commit_ts`

```
        } while (new_txn == nullptr); // wait until we get a new transaction, which means no other checkpoint is running
        TxnTimeStamp max_comm...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `maybe_unused`

```
        auto handle1 = buf1->Load();
        [[maybe_unused]] auto data1 = handle1.GetDataMut();
        // kFreed, kEphemeral -> kLoaded, kEphemeral
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `means`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `mem_index`

```
import :chunk_index_meta;
import :mem_index;
import :segment_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `memory_indexer`

```
import :physical_import;
import :memory_indexer;
import :wal_manager;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `memory_limit`

```

    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `metric`

```
        std::vector<InitParameter *> parameters1;
        parameters1.emplace_back(new InitParameter("metric", "l2"));
        parameters1.emplace_bac...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `move`

```
    infinity::Infinity::LocalUnInit();
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/conf...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## N

### `NewCatalog`

```
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
         ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `NewTxn`

```
        auto *wal_manager = storage->wal_manager();
        NewTxn *new_txn = nullptr;
        do {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
            BlockMeta block_meta(block_id, segment_meta);
            NewTxnGetVisibleRangeState state;
            status = NewCatalog::GetBlockVisib...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `new`

```
import :data_block;
import :new_txn_manager;
import :table_def;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `new_catalog`

```
import :column_meta;
import :new_catalog;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `new_txn`

```
import :data_block;
import :new_txn_manager;
import :table_def;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `new_txn_manager`

```
import :data_block;
import :new_txn_manager;
import :table_def;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `nullptr`

```
        auto *wal_manager = storage->wal_manager();
        NewTxn *new_txn = nullptr;
        do {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `offset`

```
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `other`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `override`

```
class BufferObjTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## P

### `pair`

```

            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `parameters1`

```
        std::vector<std::string> columns1{"col1"};
        std::vector<InitParameter *> parameters1;
        parameters1.emplace_back(new InitParamete...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `persistence_manager`

```
import :wal_manager;
import :persistence_manager;
import :default_values;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `physical_import`

```
import :bg_task;
import :physical_import;
import :memory_indexer;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `plain`

```
        parameters1.emplace_back(new InitParameter("metric", "l2"));
        parameters1.emplace_back(new InitParameter("encode", "plain"));
        p...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `public`

```

class BufferObjTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `push_back`

```
                for (size_t k = 0; k < 128; ++k) {
                    vec.push_back(j * 1000 + k);
                }
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## R

### `RemoveDbDirs`

```
    infinity::Infinity::LocalUnInit();
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/conf...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `range`

```

            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `row_count`

```

            size_t row_count = state.block_offset_end();
            EXPECT_EQ(row_count, DEFAULT_BLOCK_CAPACITY);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `row_id`

```

                for (size_t row_id = 0; row_id < kImportSize; ++row_id) {
                    Value v1 = col.GetValueByIndex(row_id);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `running`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## S

### `Save`

```
public:
    void SaveBufferObj(BufferObj *buffer_obj) { buffer_obj->Save(); };

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `SaveBufferObj`

```
public:
    void SaveBufferObj(BufferObj *buffer_obj) { buffer_obj->Save(); };

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `SegmentID`

```
            {
                auto [segment_ids, status] = table_meta->GetSegmentIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
            SegmentID segment_id = 0;
            SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `SegmentMeta`

```
        EXPECT_EQ(segment_id, 0);
        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `SetUp`

```
class BufferObjTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `SetWalSize`

```

        new_txn->SetWalSize(wal_size);
        auto last_checkpoint_ts = wal_manager->LastCheckpointTS();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Status`

```
    // kNew, kEphemeral
    EXPECT_EQ(buf1->status(), BufferStatus::kNew);
    EXPECT_EQ(buf1->type(), BufferType::kEphemeral);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Storage`

```

    void WaitCleanup(Storage *storage) {
        auto cleanup_task = std::make_shared<CleanupTask>();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `scan`

```
    {
        auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        auto begin_ts = txn->BeginTS();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `second`

```

            EXPECT_EQ(range.second, DEFAULT_BLOCK_CAPACITY);

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `seg_status`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `segment_id`

```
            {
                auto [segment_ids, status] = table_meta->GetSegmentIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `segment_ids`

```
            {
                auto [segment_ids, status] = table_meta->GetSegmentIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `segment_meta`

```
import :mem_index;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `set`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kNotNull);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `shared_ptr`

```
    // CREATE TABLE test_hnsw (col1 embedding(float,128));
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
    {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `size`

```
        TxnTimeStamp max_commit_ts{};
        i64 wal_size{};
        std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `size_t`

```

    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `spill`

```
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(data_dir + "/spill");
    auto base_dir = std::make_shar...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `state`

```
import :default_values;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `statement_common`

```
import knn_expr;
import statement_common;
import embedding_info;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `status`

```
import :value;
import :status;
import :base_table_ref;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `std`

```
    void WaitCleanup(Storage *storage) {
        auto cleanup_task = std::make_shared<CleanupTask>();
        TxnTimeStamp cur_cleanup_ts;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `storage`

```
import :infinity_context;
import :storage;
import :data_block;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `string`

```
        do {
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (n...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## T

### `TABLE`

```

    // CREATE TABLE test_hnsw (col1 embedding(float,128));
    std::vector<std::shared_ptr<ColumnDef>> column_defs;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `TEST_F`

```

TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Table`

```
        }
        auto tbl1_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                            ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `TableDef`

```
        }
        auto tbl1_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                            ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override { BaseTest::TearDown(); }

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `TransactionType`

```
        do {
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (n...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        auto cleanup_task = std::make_shared<CleanupTask>();
        TxnTimeStamp cur_cleanup_ts;
        cleanup_task->Execute(0, cur_cleanup_ts);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table`

```
import :new_txn_manager;
import :table_def;
import :column_vector;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table1`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto table_name = std::make_shared<std::string>("table1");
    auto table_comment ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table1_commment`

```
    auto table_name = std::make_shared<std::string>("table1");
    auto table_comment = std::make_shared<std::string>("table1_commment");
    auto ind...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table_comment`

```
    auto table_name = std::make_shared<std::string>("table1");
    auto table_comment = std::make_shared<std::string>("table1_commment");
    auto ind...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table_def`

```
import :new_txn_manager;
import :table_def;
import :column_vector;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `table_name`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto table_name = std::make_shared<std::string>("test_hnsw");
    auto index_name ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `tbl1_def`

```
        }
        auto tbl1_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                            ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `temp_dir`

```
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(data_dir + "/spill");
    auto base_dir = std::make_shar...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test1`

```

TEST_F(BufferObjTest, test1) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test2`

```
    auto file_dir2 = std::make_shared<std::string>("dir2");
    auto test_fname2 = std::make_shared<std::string>("test2");
    auto file_worker2 = std...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_big_with_gc_and_cleanup`

```

TEST_F(BufferObjTest, test_big_with_gc_and_cleanup) {
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/t...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_buffer_obj`

```
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_obj.toml");
    //    Re...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_buffer_obj_2`

```
#endif
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_obj_2.toml");
    //    RemoveDbDirs(...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_comment`

```
                                                   std::make_shared<std::string>("test_hnsw"),
                                                   std:...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_data_path`

```
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_obj.toml");
    //    Re...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_fname1`

```
    auto file_dir1 = std::make_shared<std::string>("dir1");
    auto test_fname1 = std::make_shared<std::string>("test1");
    auto file_worker1 = std...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_fname2`

```
    auto file_dir2 = std::make_shared<std::string>("dir2");
    auto test_fname2 = std::make_shared<std::string>("test2");
    auto file_worker2 = std...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_hnsw`

```

TEST_F(BufferObjTest, test_hnsw_index_buffer_obj_shutdown) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_hnsw_index_buffer_obj_shutdown`

```

TEST_F(BufferObjTest, test_hnsw_index_buffer_obj_shutdown) {
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_size1`

```

    size_t test_size1 = 1024;
    auto file_dir1 = std::make_shared<std::string>("dir1");
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `test_size2`

```

    size_t test_size2 = 1024;
    auto file_dir2 = std::make_shared<std::string>("dir2");
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `third_party`

```
import internal_types;
import third_party;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `thread`

```

TEST_F(BufferObjTest, DISABLED_SLOW_test_multiple_threads_read) {
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) ...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `ths`

```
    }
    std::vector<std::thread> ths;
    for (size_t i = 0; i < kThreadN; ++i) {
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `tie`

```
        i64 wal_size{};
        std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `toml`

```
    RemoveDbDirs();
    auto config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_buffer_obj.toml");
    //    Re...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `transaction`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `txn`

```
import :data_block;
import :new_txn_manager;
import :table_def;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `txn_mgr`

```
    void WaitFlushOp(Storage *storage) {
        auto *txn_mgr = storage->new_txn_manager();
        auto *wal_manager = storage->wal_manager();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `txn_state`

```
import :default_values;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `type`

```
import column_def;
import logical_type;
import data_type;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## U

### `UnInit`

```
    // Earlier cases may leave a dirty infinity instance. Destroy it first.
    infinity::Infinity::LocalUnInit();
    RemoveDbDirs();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `u64`

```

    constexpr u64 kInsertN = 2;
    constexpr u64 kImportSize = 8192;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `until`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## V

### `Value`

```
                }
                Value v = Value::MakeEmbedding(vec);
                column_vector->AppendValue(v);
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :status;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `vec`

```
import :table_def;
import :column_vector;
import :value;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `vector`

```
import :table_def;
import :column_vector;
import :value;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `void`

```
class BufferObjTest : public BaseTest {
    void SetUp() override { BaseTest::SetUp(); }

```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `WaitCleanup`

```

    void WaitCleanup(Storage *storage) {
        auto cleanup_task = std::make_shared<CleanupTask>();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `WaitFlushOp`

```

    void WaitFlushOp(Storage *storage) {
        auto *txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `wait`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `wal_manager`

```
import :memory_indexer;
import :wal_manager;
import :persistence_manager;
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `wal_size`

```
        TxnTimeStamp max_commit_ts{};
        i64 wal_size{};
        std::tie(max_commit_ts, wal_size) = wal_manager->GetCommitState();
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `which`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `while`

```
            new_txn = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        } while (new_txn == nul...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
