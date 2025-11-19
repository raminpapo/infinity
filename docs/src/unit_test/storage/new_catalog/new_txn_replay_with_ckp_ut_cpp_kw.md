# Keywords Index: new_txn_replay_with_ckp_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/new_txn_replay_with_ckp_ut.cpp`
**Total Keywords:** 321

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def3);
        Status status = txn->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Append`

```
                for (u32 i = 0; i < block_row_cnt; i += 2) {
                    col.AppendValue(v1);
                    col.AppendValue(v2);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `AppendValue`

```
                for (u32 i = 0; i < block_row_cnt; i += 2) {
                    col.AppendValue(v1);
                    col.AppendValue(v2);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `abc`

```
                col2->Initialize();
                append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
                col2->Initialize();
                append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `add`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `append`

```
            auto input_block = std::make_shared<DataBlock>();
            auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
          ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `append_to_col`

```
            auto input_block = std::make_shared<DataBlock>();
            auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
          ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `BlockID`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `BlockMeta`

```

        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `BlockOffset`

```

            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `base_row_id_`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `begin`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"default_db"}));
 ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `block`

```
import :txn_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `block_id`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `block_ids`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `block_offset_end`

```

            size_t row_count = state.block_offset_end();
            {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `block_status`

```
        SegmentMeta segment_meta((*segment_ids)[0], *table_meta);
        auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
        EXPECT...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `bool`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :logger;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `buffer_obj`

```
import :mem_index;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ChunkID`

```
        auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta) {
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunkI...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ChunkIndexMeta`

```

        auto check_chunk_index = [&](ChunkIndexMeta &chunk_index_meta) {
            SegmentID segment_id = chunk_index_meta.segment_index_meta().seg...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```

            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ColumnMeta`

```
                size_t column_idx = 0;
                ColumnMeta column_meta(column_idx, block_meta);
                ColumnVector col;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ColumnVector`

```
            auto input_block = std::make_shared<DataBlock>();
            auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
          ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ColumnVectorMode`

```

                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
       ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `CommitTS`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn1);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Compact`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
        Status status = txn->Com...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ConstantExpr`

```

        auto default_value1 = std::make_shared<ConstantExpr>(LiteralType::kInteger);
        {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `CreateIndex`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        ConflictType co...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `catalog_meta`

```
import :chunk_index_meta;
import :catalog_meta;
import :index_secondary;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `check`

```
    {
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        std::vector<std::string> ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `check_block`

```

        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `check_chunk_index`

```

        auto check_chunk_index = [&](ChunkIndexMeta &chunk_index_meta) {
            SegmentID segment_id = chunk_index_meta.segment_index_meta().seg...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `check_index`

```

        auto check_index = [&](const std::string &index_name) {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check in...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `check_segment`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `check_segment_index`

```

        auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta) {
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunk...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `chunk_id`

```
        auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta) {
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunkI...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
        auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta) {
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunkI...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :catalog_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `chunk_info_ptr`

```

            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `class`

```

class TxnReplayExceptionTest : public NewReplayTest {};

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `col3`

```
        auto column_def3 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col3", std::set<ConstraintTy...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column_def`

```

import column_def;
import data_type;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column_def3`

```
        }
        auto column_def3 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col3", std::set<Co...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column_idx`

```
            {
                size_t column_idx = 0;
                ColumnMeta column_meta(column_idx, block_meta);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_index_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column_names`

```
        const std::string file_name = "";
        std::vector<std::string> column_names{"col2"};
        std::shared_ptr<IndexBase> index_base = Index...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `columns`

```
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col3", std::set<ConstraintType>(), "", default_value1);...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `commit_ts`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `compact`

```

TEST_P(TxnReplayExceptionTest, test_replay_compact) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `conflict_type_`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        ConflictType conflict...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `create`

```

TEST_P(TxnReplayExceptionTest, test_replay_create_db) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `DataBlock`

```
        auto make_input_block = [&] {
            auto input_block = std::make_shared<DataBlock>();
            auto append_to_col = [&](ColumnVector ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Delete`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `DropColumns`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop columns"), TransactionType::kDropColumn);
        Status status = txn->D...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Status status = txn1->DropData...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        Status status = txn->Drop...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `DropTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = txn...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `data_block`

```
import :txn_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `db_meta`

```
import :new_catalog;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `db_names`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        std::vector<std::string> db_nam...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `default_db`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"default_db"}));
 ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `default_value1`

```

        auto default_value1 = std::make_shared<ConstantExpr>(LiteralType::kInteger);
        {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :mem_index;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `delete`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `drop`

```
        column_names.push_back(column_def1->name());
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop columns"), Transact...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"default_db"}));
 ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            next = state.Next(offset, range);
            EXPECT_FALSE(next);

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn1->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
     ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def3);
        Status status = txn->AddColumns(*db_name, ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `end`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(std::set<std::string>(db_names.begin(), db_names.end()), std::set<std::string>({"default_db"}));
 ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `extra_ddl_info`

```
import logical_type;
import extra_ddl_info;
import internal_types;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## F

### `Finalize`

```
            }
            input_block->Finalize();
            return input_block;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Flush`

```

    new_txn_mgr->kv_store()->Flush();
    RestartTxnMgr();
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `file_name`

```
        ConflictType conflict_type_{ConflictType::kError};
        const std::string file_name = "";
        std::vector<std::string> column_names{"co...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `first`

```
            EXPECT_TRUE(next);
            EXPECT_EQ(range.first, 0);
            EXPECT_EQ(range.second, block_row_cnt);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `fmt`

```
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
        auto *txn = ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `format`

```
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
        auto *txn = ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
            EXPECT_T...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
            NewTxnGetVisibleRangeState state;
            Status status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
  ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetChunkIDs1`

```
        auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta) {
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunkI...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetChunkInfo`

```
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
            EXPEC...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetColumnVector`

```

                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
       ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetSegmentIDs1`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1()...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
            std::string index_key;
            Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_in...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `GetValueByIndex`

```

                EXPECT_EQ(col.GetValueByIndex(0), Value::MakeInt(1));
                EXPECT_EQ(col.GetValueByIndex(1), Value::MakeInt(2));
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `get_column_def`

```

                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadOnly, col);
       ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## H

### `has_next`

```
                BlockOffset offset = 0;
                bool has_next = state.Next(offset, range);
                EXPECT_TRUE(has_next);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TxnReplayExceptionTest,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Import`

```
        for (int i = 0; i < 2; ++i) {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport)...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `IndexBase`

```
        std::vector<std::string> column_names{"col2"};
        std::shared_ptr<IndexBase> index_base = IndexSecondary::Make(index_name, index_comment_...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `IndexFullText`

```
    {
        auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
        aut...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `IndexSecondary`

```
        std::vector<std::string> column_names{"col2"};
        std::shared_ptr<IndexBase> index_base = IndexSecondary::Make(index_name, index_comment_...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Initialize`

```
            };
            // Initialize input block
            {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `InsertVector`

```
                append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
                input_block->InsertVector(col1, 0);
            }
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :infinity_context;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_name2 = std::make_shared<std::string>("index2");
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index2`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_name2 = std::make_shared<std::string>("index2");
    {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :infinity_context;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_bmp`

```
import :index_emvb;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_comment`

```
    std::shared_ptr<std::string> index_name = std::make_shared<std::string>("index_name");
    std::shared_ptr<std::string> index_comment_ptr = std::m...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_comment_ptr`

```
    std::shared_ptr<std::string> index_name = std::make_shared<std::string>("index_name");
    std::shared_ptr<std::string> index_comment_ptr = std::m...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_def1`

```
    {
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
        auto *...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_def2`

```
    {
        auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
        aut...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_emvb`

```
import :index_hnsw;
import :index_emvb;
import :index_bmp;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_emvb;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_key`

```
            std::string table_key;
            std::string index_key;
            Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_name`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    std::shared_ptr<std::string...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_name1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_name2 = std::make_shared<std::string>("index2");
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_name2`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_name2 = std::make_shared<std::string>("index2");
    {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_name_`

```
        auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
        auto *txn = ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `index_secondary`

```
import :catalog_meta;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.new_txn_replay_with_ckp;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `infinity_context`

```
import :index_base;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.new_txn_replay_with_ckp;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `input`

```
    {
        auto make_input_block = [&] {
            auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `input_block`

```
    {
        auto make_input_block = [&] {
            auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `input_blocks`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            std::vector<std::shared_...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `int`

```
import extra_ddl_info;
import internal_types;
import embedding_info;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `int64_t`

```
        {
            int64_t num = 1;
            default_value1->integer_value_ = num;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `integer_value_`

```
            int64_t num = 1;
            default_value1->integer_value_ = num;
        }
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `internal_types`

```
import extra_ddl_info;
import internal_types;
import embedding_info;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `kv_store`

```
import :logger;
import :kv_store;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `ListDatabase`

```
        std::vector<std::string> db_names;
        Status status = txn2->ListDatabase(db_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `LiteralType`

```

        auto default_value1 = std::make_shared<ConstantExpr>(LiteralType::kInteger);
        {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `logger`

```
import :buffer_handle;
import :logger;
import :kv_store;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import extra_ddl_info;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## M

### `Make`

```
    auto new_table_name = std::make_shared<std::string>("tb2");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `MakeInt`

```
                col1->Initialize();
                append_to_col(*col1, Value::MakeInt(1), Value::MakeInt(2));
                input_block->InsertVec...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `MakeVarchar`

```
                col2->Initialize();
                append_to_col(*col2, Value::MakeVarchar("abc"), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"));...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `make_column`

```
    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `make_input_block`

```
    {
        auto make_input_block = [&] {
            auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `mem_index`

```
import :defer_op;
import :mem_index;
import :buffer_obj;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TxnReplayExceptionTest,
                         ::testing::Values(TxnReplayExceptionTest::NEW_CONFIG_PATH, TxnReplayExceptio...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TxnReplayExceptionTest,
                         ::testing::Values(TxnReplayExceptionTest::NEW_CONFIG_PATH, TxnReplayExceptio...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `NewCatalog`

```
            NewTxnGetVisibleRangeState state;
            Status status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
  ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `NewReplayTest`

```

class TxnReplayExceptionTest : public NewReplayTest {};

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
        auto check_block = [&](BlockMeta &block_meta) {
            NewTxnGetVisibleRangeState state;
            Status status = NewCatalog::GetBlock...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Next`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `new_catalog`

```
import :value;
import :new_catalog;
import :db_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `new_table_name`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto new_table_name = std::make_shared<std::string>("tb2");
    auto table_def = Table...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `new_txn`

```

module infinity_core:ut.new_txn_replay_with_ckp;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `new_txn_manager`

```
import :status;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `new_txn_mgr`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `new_txn_replay_with_ckp`

```

module infinity_core:ut.new_txn_replay_with_ckp;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `next`

```
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
            EXPECT_TRUE(next);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `nullptr`

```

            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `num`

```
        {
            int64_t num = 1;
            default_value1->integer_value_ = num;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `offset`

```

            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```

    new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `pair`

```
            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `public`

```

class TxnReplayExceptionTest : public NewReplayTest {};

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> column_names;
        column_names.push_back(column_def1->name());
        auto *txn = new_txn_mgr->BeginTxn(std::mak...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## R

### `RenameTable`

```
    {
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        Status status ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `RestartTxnMgr`

```
    new_txn_mgr->kv_store()->Flush();
    RestartTxnMgr();

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `RowID`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `range`

```
            BlockOffset offset = 0;
            std::pair<BlockOffset, BlockOffset> range;
            bool next = state.Next(offset, range);
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `rename`

```
    {
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        Status status ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `replay_test`

```
import :ut.base_test;
import :ut.replay_test;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `return`

```
            input_block->Finalize();
            return input_block;
        };
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `row_cnt`

```

    u32 block_row_cnt = 8192;
    {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `row_cnt_`

```
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr->row_cnt_, block_row_cnt * 2);
       ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `row_count`

```

            size_t row_count = state.block_offset_end();
            {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `row_ids`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `SegmentID`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `SegmentIndexMeta`

```

        auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta) {
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunk...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `SegmentMeta`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids, status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Status`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `scan`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->B...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `second`

```
import :catalog_meta;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `seg_status`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `segment_id`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `segment_ids`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `segment_ids_ptr`

```

            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1(...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `size`

```

            size_t row_count = state.block_offset_end();
            {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `size_t`

```

            size_t row_count = state.block_offset_end();
            {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import statement_common;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :data_block;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `statement_common`

```
import sparse_info;
import statement_common;
import constant_expr;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_txn_manager;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TxnReplayExceptionTest, test_replay_create_db) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `TableDef`

```
    auto new_table_name = std::make_shared<std::string>("tb2");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `TableIndexMeta`

```
            std::shared_ptr<TableMeta> table_meta;
            std::shared_ptr<TableIndexMeta> table_index_meta;
            std::string table_key;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TxnReplayExceptionTest,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `TxnReplayExceptionTest`

```

class TxnReplayExceptionTest : public NewReplayTest {};

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `table`

```
import :new_txn;
import :table_def;
import :index_base;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `table_def`

```
import :new_txn;
import :table_def;
import :index_base;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `table_index_meta`

```
import :column_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `table_key`

```
            std::shared_ptr<TableIndexMeta> table_index_meta;
            std::string table_key;
            std::string index_key;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `tb2`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto new_table_name = std::make_shared<std::string>("tb2");
    auto table_def = Table...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `test_replay_compact`

```

TEST_P(TxnReplayExceptionTest, test_replay_compact) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `test_replay_create_db`

```

TEST_P(TxnReplayExceptionTest, test_replay_create_db) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `test_replay_import`

```

TEST_P(TxnReplayExceptionTest, test_replay_import) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `test_replay_insert`

```

TEST_P(TxnReplayExceptionTest, test_replay_insert) {
    using namespace infinity;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `testing`

```
                         TxnReplayExceptionTest,
                         ::testing::Values(TxnReplayExceptionTest::NEW_CONFIG_PATH, TxnReplayExceptio...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `tie`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1()...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `txn`

```

module infinity_core:ut.new_txn_replay_with_ckp;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `txn1`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `txn2`

```
    {
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check db"), TransactionType::kRead);
        std::vector<std::string> ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `txn4`

```
    {
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        Status status ...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :data_block;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    {
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## V

### `Value`

```
                         TxnReplayExceptionTest,
                         ::testing::Values(TxnReplayExceptionTest::NEW_CONFIG_PATH, TxnReplayExceptio...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Values`

```
                         TxnReplayExceptionTest,
                         ::testing::Values(TxnReplayExceptionTest::NEW_CONFIG_PATH, TxnReplayExceptio...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_catalog;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_replay_with_ckp_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
