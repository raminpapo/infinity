# Keywords Index: replay_index_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/replay_index_ut.cpp`
**Total Keywords:** 368

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ASSERT_NE`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);
        {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
            ASSERT_TRUE(status.ok());
            EXPECT_EQ(chunk_info->row_cnt...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Append`

```
            for (u32 i = 0; i < block_row_cnt; i += 2) {
                col.AppendValue(v1);
                col.AppendValue(v2);
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `AppendValue`

```
            for (u32 i = 0; i < block_row_cnt; i += 2) {
                col.AppendValue(v1);
                col.AppendValue(v2);
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `abc`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `append`

```

TEST_P(TestTxnReplayIndex, DISABLED_SLOW_test_replay_append_with_index) {
    using namespace infinity;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `append_a_block`

```
    }
    auto append_a_block = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `append_to_col`

```
    {
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u32 i = 0; i < block_row_cnt; i += 2) {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `BufferHandle`

```
        // {
        //     BufferHandle buffer_handle = buffer_obj->Load();
        //     auto *index = static_cast<const SecondaryIndexData *>(buff...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `BufferObj`

```

        BufferObj *buffer_obj = nullptr;
        status = chunk_index_meta.GetIndexBuffer(buffer_obj);
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `base_row_id_`

```
            EXPECT_EQ(chunk_info->row_cnt_, 2 * block_row_cnt);
            EXPECT_EQ(chunk_info->base_row_id_, RowID(0, 0));
        }
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `base_test`

```
import :ut.replay_test;
import :ut.base_test;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `begin_approx_pos`

```

        //     [[maybe_unused]] const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        //     [[maybe_unused...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `begin_id`

```
    check_index(*index_name1, [&](const std::shared_ptr<MemIndex> &mem_index) {
        RowID begin_id = mem_index->GetSecondaryIndex()->GetBeginRowID...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `begin_lower`

```

        //     [[maybe_unused]] const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        //     [[maybe_unused...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `begin_upper`

```

        //     [[maybe_unused]] const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        //     [[maybe_unused...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `begin_val`

```

        // int32_t begin_val = 2;
        // int32_t end_val = 3;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `block_size`

```
    std::vector<InitParameter *> index5_parameters;
    index5_parameters.emplace_back(new InitParameter("block_size", "16"));
    index5_parameters.e...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `bmp_handler`

```
import :hnsw_handler;
import :bmp_handler;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `bmp_index`

```
    check_index(*index_name5, [&](const std::shared_ptr<MemIndex> &mem_index) {
        auto bmp_index = mem_index->GetBMPIndex();
        RowID begin...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_data;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Checkpoint`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status =...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ChunkID`

```
        {
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
        ChunkID chunk_id = 2;
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
        {
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ColumnVector`

```
    {
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u32 i = 0; i < block_row_cnt; i += 2) {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `CreateIndex`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("create index {}", *index_base->index_name_)),
                   ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `char`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `check`

```

    auto check_index = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `check_index`

```

    auto check_index = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `check_index2`

```

    auto check_index2 = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `check_mem_index`

```

    auto check_index = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `checkpoint`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status =...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `chunk_id`

```
        {
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `chunk_ids`

```
        {
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
        {
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `chunk_info`

```
        {
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `class`

```

class TestTxnReplayIndex : public NewReplayTest {
public:
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `col3`

```
    auto column_def3 =
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kEmbedding, column3_type_info), "col3", std::set...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `col4`

```
    auto column_def4 =
        std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kSparse, column4_typeinfo), "col4", std::set<Con...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `col5`

```
    auto column_def5 =
        std::make_shared<ColumnDef>(4, std::make_shared<DataType>(LogicalType::kTensor, column3_type_info), "col5", std::set<Co...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column3_type_info`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column4_typeinfo`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kEmbedding, column3_type_info), "col3", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column_def3`

```
    auto column3_type_info = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 4);
    auto column_def3 =
        std::make_shared<Column...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column_def4`

```
    auto column4_typeinfo = std::make_shared<SparseInfo>(EmbeddingDataType::kElemFloat, EmbeddingDataType::kElemInt32, 30000, SparseStoreType::kSort);...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column_def5`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto column_def5 =
        std::make_shared<ColumnDef>(4, std::make_shared<DataType>(L...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `compress`

```
    index5_parameters.emplace_back(new InitParameter("block_size", "16"));
    index5_parameters.emplace_back(new InitParameter("compress_type", "comp...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `compress_type`

```
    index5_parameters.emplace_back(new InitParameter("block_size", "16"));
    index5_parameters.emplace_back(new InitParameter("compress_type", "comp...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `create_index`

```
    }
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## D

### `DBMeta`

```
        Status status;
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `DISABLED_SLOW_test_populate_index`

```

TEST_P(TestTxnReplayIndex, DISABLED_SLOW_test_populate_index) {
    using namespace infinity;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `DISABLED_SLOW_test_replay_append_with_index`

```

TEST_P(TestTxnReplayIndex, DISABLED_SLOW_test_replay_append_with_index) {
    using namespace infinity;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `DataBlock`

```
    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `DeferFn`

```
        IndexEMVB::Make(index_name6, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def5->name()}, index6_parameters);
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        Status status = txn->Drop...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `DumpMemIndex`

```
        auto *txn =
            new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump mem index {}", index_name)), TransactionType::kD...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `data`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `defer_fn`

```
        IndexEMVB::Make(index_name6, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def5->name()}, index6_parameters);
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `delete`

```
        for (auto *parameter : index3_parameters) {
            delete parameter;
        }
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestTxnReplayIndex, drop_index) {
    using namespace infinity;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `drop_index`

```

TEST_P(TestTxnReplayIndex, drop_index) {
    using namespace infinity;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `dump`

```

    auto dump_index = [&](const std::string &index_name) {
        auto *txn =
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `dump_index`

```

    auto dump_index = [&](const std::string &index_name) {
        auto *txn =
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(*segment_ids, std::vector<SegmentID>({0}));
        }
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        status = txn->GetTableIndexMeta(*db_name, *table_name, *index_name, db_meta, table_meta, table_index_meta, &table_key, &index_key);
        EX...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateTable(*db_name, std::move(table_def), ConflictType::kIgnore);
        EXPECT_TRUE(status.ok());
        status = ne...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `EmbeddingDataType`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `EmbeddingInfo`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `embedding_data1`

```

            std::vector<std::pair<char *, size_t>> embedding_data1;
            embedding_data1.emplace_back(std::make_pair(reinterpret_cast<char *>(...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `embedding_data2`

```

            std::vector<std::pair<char *, size_t>> embedding_data2;
            embedding_data2.emplace_back(std::make_pair(reinterpret_cast<char *>(...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `emplace_back`

```
    std::vector<InitParameter *> index3_parameters;
    index3_parameters.emplace_back(new InitParameter("metric", "l2"));
    index3_parameters.empla...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `emvb_index`

```
import :ivf_index_data_in_mem;
import :emvb_index_in_mem;
import :memory_indexer;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `emvb_index_in_mem`

```
import :ivf_index_data_in_mem;
import :emvb_index_in_mem;
import :memory_indexer;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `end_approx_pos`

```
        //     [[maybe_unused]] const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        //     [[maybe_unused]...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `end_lower`

```
        //     [[maybe_unused]] const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        //     [[maybe_unused]...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `end_upper`

```
        //     [[maybe_unused]] const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        //     [[maybe_unused]...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `end_val`

```
        // int32_t begin_val = 2;
        // int32_t end_val = 3;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
    }
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `false`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `file_name`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `first`

```
                                                                     std::vector<int32_t>{100, 2000, 10000, 20000}};
            auto v1 = Value::Make...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `float`

```
    index3_parameters.emplace_back(new InitParameter("metric", "l2"));
    index3_parameters.emplace_back(new InitParameter("plain_storage_data_type",...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `fmt`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `format`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `fulltext_index`

```
    check_index(*index_name2, [&](const std::shared_ptr<MemIndex> &mem_index) {
        auto fulltext_index = mem_index->GetFulltextIndex();
        R...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `function`

```

    auto check_index = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## G

### `GetBMPIndex`

```
    check_index(*index_name5, [&](const std::shared_ptr<MemIndex> &mem_index) {
        auto bmp_index = mem_index->GetBMPIndex();
        RowID begin...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetBeginRowID`

```
    check_index(*index_name1, [&](const std::shared_ptr<MemIndex> &mem_index) {
        RowID begin_id = mem_index->GetSecondaryIndex()->GetBeginRowID...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetChunkIDs1`

```
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetChunkInfo`

```
            ChunkIndexMetaInfo *chunk_info = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info);
            ASSERT_TRUE(s...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetData`

```
        //     BufferHandle buffer_handle = buffer_obj->Load();
        //     auto *index = static_cast<const SecondaryIndexData *>(buffer_handle.Get...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetDocCount`

```
        RowID begin_id = fulltext_index->GetBeginRowID();
        u32 row_cnt = fulltext_index->GetDocCount();
        return std::make_pair(begin_id,...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetEMVBIndex`

```
    check_index(*index_name6, [&](const std::shared_ptr<MemIndex> &mem_index) {
        auto emvb_index = mem_index->GetEMVBIndex();
        RowID beg...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetFulltextIndex`

```
    check_index(*index_name2, [&](const std::shared_ptr<MemIndex> &mem_index) {
        auto fulltext_index = mem_index->GetFulltextIndex();
        R...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetHnswIndex`

```
    check_index(*index_name4, [&](const std::shared_ptr<MemIndex> &mem_index) {
        auto hnsw_index = mem_index->GetHnswIndex();
        RowID beg...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetIVFIndex`

```
    check_index(*index_name3, [&](const std::shared_ptr<MemIndex> &mem_index) {
        auto ivf_index = mem_index->GetIVFIndex();
        RowID begin...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetIndexBuffer`

```
        BufferObj *buffer_obj = nullptr;
        status = chunk_index_meta.GetIndexBuffer(buffer_obj);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetMemIndex`

```

        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetRowCount`

```
        RowID begin_id = mem_index->GetSecondaryIndex()->GetBeginRowID();
        u32 row_cnt = mem_index->GetSecondaryIndex()->GetRowCount();
       ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetSecondaryIndex`

```
    check_index(*index_name1, [&](const std::shared_ptr<MemIndex> &mem_index) {
        RowID begin_id = mem_index->GetSecondaryIndex()->GetBeginRowID...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        {
            auto [segment_ids, status] = table_meta->GetSegmentIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_index_meta, &tabl...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## H

### `hnsw_handler`

```
import :memory_indexer;
import :hnsw_handler;
import :bmp_handler;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `hnsw_index`

```
    check_index(*index_name4, [&](const std::shared_ptr<MemIndex> &mem_index) {
        auto hnsw_index = mem_index->GetHnswIndex();
        RowID beg...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayIndex,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `IndexBMP`

```
    auto index_def5 =
        IndexBMP::Make(index_name5, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def4->name()},...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `IndexBase`

```
    }
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `IndexEMVB`

```
    auto index_def6 =
        IndexEMVB::Make(index_name6, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def5->name()}...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `IndexFullText`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `IndexHnsw`

```
    auto index_def4 =
        IndexHnsw::Make(index_name4, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()}...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `IndexIVF`

```
    auto index_def3 =
        IndexIVF::Make(index_name3, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()},...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `InitParameter`

```
    auto index_name3 = std::make_shared<std::string>("index3");
    std::vector<InitParameter *> index3_parameters;
    index3_parameters.emplace_back...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Initialize`

```
        };
        // Initialize input block
        {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `InsertVector`

```
            append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `import`

```

import :ut.replay_test;
import :ut.base_test;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index`

```

module infinity_core:ut.replay_index;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index3`

```
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
    auto index_name3 ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index3_parameters`

```
    auto index_name3 = std::make_shared<std::string>("index3");
    std::vector<InitParameter *> index3_parameters;
    index3_parameters.emplace_back...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index4`

```
        IndexIVF::Make(index_name3, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()}, index3_parameters);
 ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index4_parameters`

```
    auto index_name4 = std::make_shared<std::string>("index4");
    std::vector<InitParameter *> index4_parameters;
    index4_parameters.emplace_back...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index5`

```
        IndexHnsw::Make(index_name4, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()}, index4_parameters);
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index5_parameters`

```
    auto index_name5 = std::make_shared<std::string>("index5");
    std::vector<InitParameter *> index5_parameters;
    index5_parameters.emplace_back...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index6`

```
        IndexBMP::Make(index_name5, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def4->name()}, index5_parameters);
 ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index6_parameters`

```
    auto index_name6 = std::make_shared<std::string>("index6");
    std::vector<InitParameter *> index6_parameters;
    index6_parameters.emplace_back...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_def`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_def1`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_def2`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_def3`

```
    index3_parameters.emplace_back(new InitParameter("plain_storage_data_type", "float"));
    auto index_def3 =
        IndexIVF::Make(index_name3, s...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_def4`

```
    index4_parameters.emplace_back(new InitParameter("metric", "l2"));
    auto index_def4 =
        IndexHnsw::Make(index_name4, std::make_shared<std...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_def5`

```
    index5_parameters.emplace_back(new InitParameter("compress_type", "compress"));
    auto index_def5 =
        IndexBMP::Make(index_name5, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_def6`

```
    index6_parameters.emplace_back(new InitParameter("pq_subspace_bits", "8"));
    auto index_def6 =
        IndexEMVB::Make(index_name6, std::make_s...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;
import :secondary_index_in_mem;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, tabl...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_name`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_name1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_name2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_name3`

```
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
    auto index_name3 ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_name4`

```
        IndexIVF::Make(index_name3, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()}, index3_parameters);
 ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_name5`

```
        IndexHnsw::Make(index_name4, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def3->name()}, index4_parameters);
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_name6`

```
        IndexBMP::Make(index_name5, std::make_shared<std::string>(), "file_name", std::vector<std::string>{column_def4->name()}, index5_parameters);
 ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_name_`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.replay_index;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.replay_index;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `input`

```
    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `input_block`

```
    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `int`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `int32_t`

```
            col4->Initialize();
            std::pair<std::vector<float>, std::vector<int32_t>> vec{std::vector<float>{1.0, 2.0, 3.0, 4.0},
          ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ivf_index`

```
import :secondary_index_in_mem;
import :ivf_index_data_in_mem;
import :emvb_index_in_mem;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `ivf_index_data_in_mem`

```
import :secondary_index_in_mem;
import :ivf_index_data_in_mem;
import :emvb_index_in_mem;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `LastCheckpointTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Load`

```
        // {
        //     BufferHandle buffer_handle = buffer_obj->Load();
        //     auto *index = static_cast<const SecondaryIndexData *>(buff...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_def =
        TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2, column_def3, column_def4,...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `MakeEmbedding`

```
            append_to_col(*col3,
                          Value::MakeEmbedding(std::vector<float>{1.0, 2.0, 3.0, 4.0}),
                          Val...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `MakeInputBlock`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = MakeInputBloc...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `MakeInt`

```
            col1->Initialize();
            append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
            input_block->InsertVector(col1, 0)...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `MakeSparse`

```
                                                                     std::vector<int32_t>{100, 2000, 10000, 20000}};
            auto v1 = Value::Make...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `MakeTensor`

```
            embedding_data1.emplace_back(std::make_pair(reinterpret_cast<char *>(vec2.data()), vec2.size() * sizeof(*vec2.data())));
            Value...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `MakeVarchar`

```
            col2->Initialize();
            append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));
       ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `MemIndex`

```

    auto check_index = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `make_pair`

```
            std::vector<std::pair<char *, size_t>> embedding_data1;
            embedding_data1.emplace_back(std::make_pair(reinterpret_cast<char *>(v...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `maybe_unused`

```

        //     [[maybe_unused]] const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        //     [[maybe_unused...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `mem`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `memory_indexer`

```
import :emvb_index_in_mem;
import :memory_indexer;
import :hnsw_handler;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `merge`

```
    };
    auto merge_index = [&](const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `merge_index`

```
    };
    auto merge_index = [&](const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `merged`

```
    auto check_index2 = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `metric`

```
    std::vector<InitParameter *> index3_parameters;
    index3_parameters.emplace_back(new InitParameter("metric", "l2"));
    index3_parameters.empla...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnReplayIndex,
                         ::testing::Values(TestTxnReplayIndex::NEW_CONFIG_PATH, TestTxnReplayIndex::NEW_V...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnReplayIndex,
                         ::testing::Values(TestTxnReplayIndex::NEW_CONFIG_PATH, TestTxnReplayIndex::NEW_V...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnReplayIndex : public NewReplayTest {
public:
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `name`

```
TEST_P(TestTxnReplayIndex, DISABLED_SLOW_test_replay_append_with_index) {
    using namespace infinity;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `namespace`

```
TEST_P(TestTxnReplayIndex, DISABLED_SLOW_test_replay_append_with_index) {
    using namespace infinity;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `new`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `new_txn_mgr`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `nullptr`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);
        {
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```
    auto merge_index = [&](const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("merge...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## P

### `pair`

```
            col4->Initialize();
            std::pair<std::vector<float>, std::vector<int32_t>> vec{std::vector<float>{1.0, 2.0, 3.0, 4.0},
          ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `parameter`

```
    auto index_name3 = std::make_shared<std::string>("index3");
    std::vector<InitParameter *> index3_parameters;
    index3_parameters.emplace_back...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `plain_storage_data_type`

```
    index3_parameters.emplace_back(new InitParameter("metric", "l2"));
    index3_parameters.emplace_back(new InitParameter("plain_storage_data_type",...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `pq_subspace_bits`

```
    index6_parameters.emplace_back(new InitParameter("pq_subspace_num", "4"));
    index6_parameters.emplace_back(new InitParameter("pq_subspace_bits"...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `pq_subspace_num`

```
    std::vector<InitParameter *> index6_parameters;
    index6_parameters.emplace_back(new InitParameter("pq_subspace_num", "4"));
    index6_paramete...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `public`

```

class TestTxnReplayIndex : public NewReplayTest {
public:
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## R

### `RestartTxnMgr`

```

    RestartTxnMgr();

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `RowID`

```

    auto check_index = [&](const std::string &index_name, std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> check_mem_index) {
...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `reinterpret_cast`

```
                                                                     std::vector<int32_t>{100, 2000, 10000, 20000}};
            auto v1 = Value::Make...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `replay_index`

```

module infinity_core:ut.replay_index;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `replay_test`

```

import :ut.replay_test;
import :ut.base_test;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `return`

```
        u32 row_cnt = mem_index->GetSecondaryIndex()->GetRowCount();
        return std::make_pair(begin_id, row_cnt);
    });
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `row_cnt`

```

    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `row_cnt_`

```
            ASSERT_TRUE(status.ok());
            EXPECT_EQ(chunk_info->row_cnt_, 2 * block_row_cnt);
            EXPECT_EQ(chunk_info->base_row_id_, ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `row_id`

```
        {
            auto [row_id, row_cnt] = check_mem_index(mem_index);
            EXPECT_EQ(row_id, RowID(0, 0));
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## S

### `SearchPGM`

```

        //     [[maybe_unused]] const auto [begin_approx_pos, begin_lower, begin_upper] = index->SearchPGM(&begin_val);
        //     [[maybe_unused...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `SecondaryIndexData`

```
        //     BufferHandle buffer_handle = buffer_obj->Load();
        //     auto *index = static_cast<const SecondaryIndexData *>(buffer_handle.Get...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `SegmentID`

```
        {
            auto [segment_ids, status] = table_meta->GetSegmentIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
        SegmentID segment_id = 0;
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `SparseInfo`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kEmbedding, column3_type_info), "col3", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `SparseStoreType`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kEmbedding, column3_type_info), "col3", std::set<ConstraintType>());
  ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `second`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `secondary_index_data`

```
import :buffer_handle;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :index_emvb;
import :secondary_index_in_mem;
import :ivf_index_data_in_mem;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `segment_id`

```
        {
            auto [segment_ids, status] = table_meta->GetSegmentIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `segment_ids`

```
        {
            auto [segment_ids, status] = table_meta->GetSegmentIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `size`

```
    std::vector<InitParameter *> index5_parameters;
    index5_parameters.emplace_back(new InitParameter("block_size", "16"));
    index5_parameters.e...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `size_t`

```

            std::vector<std::pair<char *, size_t>> embedding_data1;
            embedding_data1.emplace_back(std::make_pair(reinterpret_cast<char *>(...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `sizeof`

```
            std::vector<std::pair<char *, size_t>> embedding_data1;
            embedding_data1.emplace_back(std::make_pair(reinterpret_cast<char *>(v...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `static_cast`

```
        //     BufferHandle buffer_handle = buffer_obj->Load();
        //     auto *index = static_cast<const SecondaryIndexData *>(buffer_handle.Get...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnReplayIndex, DISABLED_SLOW_test_replay_append_with_index) {
    using namespace infinity;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `TableDef`

```
    auto table_def =
        TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2, column_def3, column_def4,...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `TestTxnReplayIndex`

```

class TestTxnReplayIndex : public NewReplayTest {
public:
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayIndex,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `table_name`

```
        std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kSparse, column4_typeinfo), "col4", std::set<ConstraintType>());
    au...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `tb1`

```
        std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kSparse, column4_typeinfo), "col4", std::set<ConstraintType>());
    au...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `testing`

```
                         TestTxnReplayIndex,
                         ::testing::Values(TestTxnReplayIndex::NEW_CONFIG_PATH, TestTxnReplayIndex::NEW_V...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `tie`

```
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `using`

```
TEST_P(TestTxnReplayIndex, DISABLED_SLOW_test_replay_append_with_index) {
    using namespace infinity;

```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnReplayIndex,
                         ::testing::Values(TestTxnReplayIndex::NEW_CONFIG_PATH, TestTxnReplayIndex::NEW_V...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Values`

```
                         TestTxnReplayIndex,
                         ::testing::Values(TestTxnReplayIndex::NEW_CONFIG_PATH, TestTxnReplayIndex::NEW_V...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `vec`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `vec1`

```
        {
            std::vector<float> vec1 = {1.0, 2.0, 3.0, 4.0};
            std::vector<float> vec2 = {5.0, 6.0, 7.0, 8.0};
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `vec2`

```
                                                                    std::vector<int32_t>{100, 1000, 10000, 20000}};
            std::pair<std::vector<...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `vec3`

```
            std::vector<float> vec2 = {5.0, 6.0, 7.0, 8.0};
            std::vector<float> vec3 = {9.0, 10.0, 11.0, 12.0};
            auto col5 = Col...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `wal_manager_`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_index_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
