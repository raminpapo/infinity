# Keywords Index: new_txn_replay_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/new_txn_replay_ut.cpp`
**Total Keywords:** 301

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def22);
        Status status = txn->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Append`

```
            for (size_t i = 0; i < block_row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < block_row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        Status status = txn->Append(*db_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `add`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto default_value1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `after`

```

    LOG_INFO("Checking KVs after restart.");
    new_txn_mgr->PrintAllKeyValue();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `append`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_drop) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `auto`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `BlockMeta`

```
        for (const auto &block_id : *block_ids_ptr) {
            BlockMeta block_meta(block_id, segment_meta);
            std::tie(block_row_cnt, st...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `BufferObj`

```

                BufferObj *buffer_obj = nullptr;
                status = chunk_index_meta.GetIndexBuffer(buffer_obj);
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `base_row_id_`

```
                EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt);
                EXPECT_EQ(chunk_info->base_row_id_, RowID(0, chunk_id * block_row_cnt)...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `before`

```

    LOG_INFO("Checking KVs before restart.");
    new_txn_mgr->PrintAllKeyValue();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `begin`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"db1", "default_db...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `block_id`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `block_row_cnt`

```

    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :logger;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `buffer_obj`

```
import :mem_index;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Checking`

```

    LOG_INFO("Checking KVs after restart.");
    new_txn_mgr->PrintAllKeyValue();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Checkpoint`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status =...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ChunkID`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
            for (const auto &chunk_id : *chunk_ids) {
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
                C...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
                ChunkIndexMetaInfo *chunk_info = nullptr;
             ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Cleanup`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status status = txn->Cle...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ColumnVector`

```
        auto make_column = [&](const Value &v) {
            auto col = ColumnVector::Make(std::make_shared<DataType>(v.type()));
            col->Ini...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn1);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Compact`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
        Status status = txn->Com...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ConstantExpr`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto default_value1 = std...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `CreateIndex`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        ConflictType co...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `catalog_meta`

```
import :chunk_index_meta;
import :catalog_meta;
import :index_secondary;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `check`

```
    {
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        std::vector<std::string> ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `checkpoint`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status =...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `chunk_id`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `chunk_ids`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :catalog_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `chunk_info`

```
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
                ChunkIndexMetaInfo *chunk_info = nullptr;
             ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `class`

```

class TestTxnReplayTest : public NewReplayTest {};

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `cleanup`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        Status status = txn->Cle...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `col3`

```
        auto column_def22 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col3", std::set<ConstraintT...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column_def`

```

import column_def;
import data_type;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column_def22`

```

        auto column_def22 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col3", std::set<Constraint...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column_def3`

```
        }
        auto column_def3 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<Co...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_index_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column_names`

```
        const std::string file_name = "";
        std::vector<std::string> column_names{"col2"};
        std::shared_ptr<IndexBase> index_base = Index...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `columns`

```
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col3", std::set<ConstraintType>(), "", default_value1);...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_compact) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `conflict_type_`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        ConflictType conflict...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `create`

```

TEST_P(TestTxnReplayTest, test_replay_create_db) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `DataBlock`

```
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataBlock>();
        auto make_column...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Delete`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `DropColumns`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop columns"), TransactionType::kDropColumn);
        Status status = txn->D...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Status status = txn->DropDataba...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        Status status = txn->Drop...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `DropTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = txn...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `DumpMemIndex`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("dump index"), TransactionType::kDumpMemIndex);
        Status status = ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `data_block`

```
import :txn_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `db1`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `db2`

```

TEST_P(TestTxnReplayTest, test_replay_create_db2) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `db_meta`

```
import :new_catalog;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `db_name`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        std::vector<std::string> db_nam...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `db_names`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        std::vector<std::string> db_nam...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `default_db`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"db1", "default_db...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `default_value1`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto default_value1 = std...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :mem_index;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `delete`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_delete_compact) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestTxnReplayTest, test_replay_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `dump`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_dump_optimize_index) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"db1", "default_db...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        auto [table_info, status] = txn->GetTableInfo(*db_name, *table_name);
        EXPECT_FALSE(status.ok());
        status = new_txn_mgr->CommitT...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn1->CreateDatabase("db1", ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
        ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def22);
        Status status = txn->AddColumns(*db_name,...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `end`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"db1", "default_db...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `extra_ddl_info`

```
import logical_type;
import extra_ddl_info;
import internal_types;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `false`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `file_name`

```
        std::shared_ptr<std::string> index_comment_ptr = std::make_shared<std::string>("index_comment");
        const std::string file_name = "";
   ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `GetChunkIDs1`

```
        {
            auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `GetChunkInfo`

```
                ChunkIndexMetaInfo *chunk_info = nullptr;
                status = chunk_index_meta.GetChunkInfo(chunk_info);
                EXPECT_T...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `GetIndexBuffer`

```
                BufferObj *buffer_obj = nullptr;
                status = chunk_index_meta.GetIndexBuffer(buffer_obj);
                EXPECT_TRUE(sta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `GetRowCnt1`

```
        size_t segment_row_cnt = 0;
        std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
        EXPECT_EQ(segment_row_cnt, 8192 * 2...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, "index_name", db_meta, table_meta, table_index_me...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `GetTableInfo`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), TransactionType::kRead);
        auto [table_info, status] = t...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayTest,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `IndexBase`

```
        std::vector<std::string> column_names{"col2"};
        std::shared_ptr<IndexBase> index_base = IndexSecondary::Make(index_name_ptr, index_comm...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `IndexSecondary`

```
        std::vector<std::string> column_names{"col2"};
        std::shared_ptr<IndexBase> index_base = IndexSecondary::Make(index_name_ptr, index_comm...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Initialize`

```
            auto col = ColumnVector::Make(std::make_shared<DataType>(v.type()));
            col->Initialize();
            for (size_t i = 0; i < blo...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `InsertVector`

```
            auto col1 = make_column(v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :infinity_context;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :infinity_context;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_bmp`

```
import :index_emvb;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_comment`

```
        std::shared_ptr<std::string> index_name_ptr = std::make_shared<std::string>("index_name");
        std::shared_ptr<std::string> index_comment_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_comment_ptr`

```
        std::shared_ptr<std::string> index_name_ptr = std::make_shared<std::string>("index_name");
        std::shared_ptr<std::string> index_comment_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_emvb`

```
import :index_hnsw;
import :index_emvb;
import :index_bmp;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_emvb;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, "index_name", db_m...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_name`

```
        ConflictType conflict_type_{ConflictType::kError};
        std::shared_ptr<std::string> index_name_ptr = std::make_shared<std::string>("index_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_name_ptr`

```
        ConflictType conflict_type_{ConflictType::kError};
        std::shared_ptr<std::string> index_name_ptr = std::make_shared<std::string>("index_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `index_secondary`

```
import :catalog_meta;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `indexes`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize indexes"), TransactionType::kOptimizeIndex);
        Status st...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.new_txn_replay;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `infinity_context`

```
import :index_base;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.new_txn_replay;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `input_block`

```
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataB...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `int64_t`

```
        {
            int64_t num = 1;
            default_value1->integer_value_ = num;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `integer_value_`

```
            int64_t num = 1;
            default_value1->integer_value_ = num;
        }
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `internal_types`

```
import extra_ddl_info;
import internal_types;
import embedding_info;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `KVs`

```

    LOG_INFO("Checking KVs after restart.");
    new_txn_mgr->PrintAllKeyValue();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `LOG_INFO`

```

    LOG_INFO("Checking KVs after restart.");
    new_txn_mgr->PrintAllKeyValue();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `LastCheckpointTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ListDatabase`

```
        std::vector<std::string> db_names;
        Status status = txn2->ListDatabase(db_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `ListTable`

```
        std::vector<std::string> table_names;
        Status status = txn->ListTable(*db_name, table_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `LiteralType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto default_value1 = std...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::mak...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `logger`

```
import :buffer_handle;
import :logger;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import extra_ddl_info;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `MakeInt`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        Status status = txn->Append(*db_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `MakeVarchar`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        Status status = txn->Append(*db_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `make_column`

```
        auto input_block = std::make_shared<DataBlock>();
        auto make_column = [&](const Value &v) {
            auto col = ColumnVector::Make(s...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `make_input_block`

```
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataB...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `make_shared`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `mem_index`

```
import :defer_op;
import :mem_index;
import :buffer_obj;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnReplayTest,
                         ::testing::Values(TestTxnReplayTest::NEW_CONFIG_PATH, TestTxnReplayTest::NEW_VFS_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnReplayTest,
                         ::testing::Values(TestTxnReplayTest::NEW_CONFIG_PATH, TestTxnReplayTest::NEW_VFS_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnReplayTest : public NewReplayTest {};

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `new_catalog`

```
import :value;
import :new_catalog;
import :db_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `new_txn`

```

module infinity_core:ut.new_txn_replay;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `new_txn_manager`

```
import :status;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `new_txn_mgr`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `new_txn_replay`

```

module infinity_core:ut.new_txn_replay;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `num`

```
        {
            int64_t num = 1;
            default_value1->integer_value_ = num;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## O

### `OptimizeAllIndexes`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize indexes"), TransactionType::kOptimizeIndex);
        Status status =...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `optimize`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_dump_optimize_index) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```
    LOG_INFO("Checking KVs after restart.");
    new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `public`

```

class TestTxnReplayTest : public NewReplayTest {};

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> column_names;
        column_names.push_back(column_def1->name());
        auto *txn = new_txn_mgr->BeginTxn(std::mak...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## R

### `RenameTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        Status status =...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `RestartTxnMgr`

```

    RestartTxnMgr();

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `RowID`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_rename) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `replay_test`

```
import :ut.base_test;
import :ut.replay_test;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `restart`

```

    LOG_INFO("Checking KVs after restart.");
    new_txn_mgr->PrintAllKeyValue();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `row_cnt_`

```
                EXPECT_TRUE(status.ok());
                EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt);
                EXPECT_EQ(chunk_info->base_r...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `row_ids`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `SegmentID`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
        Status status = txn->Compact(*...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
        SegmentID segment_id = 0;
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        {
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `SegmentMeta`

```

        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Status`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `segment_id`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `segment_ids`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `segment_row_cnt`

```

        size_t segment_row_cnt = 0;
        std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `set`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"db1", "default_db...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `size_t`

```

    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import statement_common;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `statement_common`

```
import sparse_info;
import statement_common;
import constant_expr;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_txn_manager;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `std`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `string`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnReplayTest, test_replay_create_db) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `TestTxnReplayTest`

```

class TestTxnReplayTest : public NewReplayTest {};

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayTest,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table`

```
import :new_txn;
import :table_def;
import :index_base;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table2`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        Status status = txn->...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table_def`

```
import :new_txn;
import :table_def;
import :index_base;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table_index_meta`

```
import :column_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table_info`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), TransactionType::kRead);
        auto [table_info, status] = t...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `table_names`

```

        std::vector<std::string> table_names;
        Status status = txn->ListTable(*db_name, table_names);
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_create_db`

```

TEST_P(TestTxnReplayTest, test_replay_create_db) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_create_db2`

```

TEST_P(TestTxnReplayTest, test_replay_create_db2) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_create_table`

```

TEST_P(TestTxnReplayTest, test_replay_create_table) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_drop_table`

```

TEST_P(TestTxnReplayTest, test_replay_drop_table) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_append_append`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_append) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_append_compact`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_compact) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_append_drop`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_drop) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_append_drop_column_add_column`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_drop_column_add_column) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::str...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_append_dump_optimize_index`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_dump_optimize_index) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_append_rename`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_append_rename) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_create`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_create) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_delete_compact`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_delete_compact) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_dump_index`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_dump_index) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `test_replay_flush_gap_optimize_index`

```

TEST_P(TestTxnReplayTest, test_replay_flush_gap_optimize_index) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `testing`

```
                         TestTxnReplayTest,
                         ::testing::Values(TestTxnReplayTest::NEW_CONFIG_PATH, TestTxnReplayTest::NEW_VFS_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `tie`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `txn`

```

module infinity_core:ut.new_txn_replay;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `txn1`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `txn2`

```
    {
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        std::vector<std::string> ...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :data_block;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnReplayTest,
                         ::testing::Values(TestTxnReplayTest::NEW_CONFIG_PATH, TestTxnReplayTest::NEW_VFS_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Values`

```
                         TestTxnReplayTest,
                         ::testing::Values(TestTxnReplayTest::NEW_CONFIG_PATH, TestTxnReplayTest::NEW_VFS_...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_catalog;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `wal_manager_`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
