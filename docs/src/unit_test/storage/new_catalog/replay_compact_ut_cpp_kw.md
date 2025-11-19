# Keywords Index: replay_compact_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/replay_compact_ut.cpp`
**Total Keywords:** 257

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `abc`

```
        std::vector<std::shared_ptr<DataBlock>> input_blocks = {
            MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abc"), block_row_cn...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abc"), block_row_cnt),
            MakeInputBlock(Value::MakeInt(2), Value::MakeVarc...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `auto`

```
    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `BeginTS`

```
                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS(...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `BeginTxn`

```
    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `BlockID`

```

            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `BlockMeta`

```
            for (const auto &block_id : *block_ids_ptr) {
                BlockMeta block_meta(block_id, segment_meta);
                std::tie(block...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `BlockOffset`

```
                {
                    std::pair<BlockOffset, BlockOffset> range;
                    BlockOffset offset = 0;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `base_row_id_`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `block_id`

```

            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `block_ids_ptr`

```

            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `block_row_cnt`

```
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
        block_row_cnt ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `bool`

```
                    BlockOffset offset = 0;
                    bool has_next = state.Next(offset, range);
                    EXPECT_TRUE(has_next);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `CheckDataAfterFailedCompact`

```

    void CheckDataAfterFailedCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `CheckDataAfterSuccesfulCompact`

```

    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead)...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `CheckIndexAfterFailedCompact`

```

    void CheckIndexAfterFailedCompact(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `CheckIndexAfterSuccessfulCompact`

```

    void CheckIndexAfterSuccessfulCompact(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("c...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Checkpoint`

```

    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `ChunkID`

```
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
        {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
        }
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
        {
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `ColumnDef`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `CommitTS`

```
                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS(...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `CommitTxn`

```
        }
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Compact`

```

class TestTxnReplayCompact : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `ConstraintType`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `CreateIndex`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        Status status =...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `check`

```
    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `checkpoint`

```

    auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `chunk_id`

```
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
        {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
        {
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `chunk_info_ptr`

```
        {
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `class`

```

class TestTxnReplayCompact : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `col1`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `col2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `column_def1`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `column_def2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `compact`

```

module infinity_core:ut.replay_compact;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `const`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `create`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `create_index`

```
    }
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `DISABLED_SLOW_test_compact_with_index`

```

TEST_P(TestTxnReplayCompact, DISABLED_SLOW_test_compact_with_index) {
    {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `DataBlock`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Data...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `DataType`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `DropColumns`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        Status status = txn2->...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `DropTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = txn...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :default_values;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `db_name`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, st...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `default_db`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, st...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `default_values`

```
import :db_meta;
import :default_values;
import :index_secondary;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `drop`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = txn...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
        EXPECT_EQ(table_row_cnt, 8192 * 4);

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
                    has_next = state.Next(offset, range);
                    EXPECT_FALSE(has_next);
                }
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        EXPECT_TRUE(status.ok());

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## F

### `false`

```

    Status status = txn->Checkpoint(wal_manager_->LastCheckpointTS(), false);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `file_name`

```
        index_name1 = std::make_shared<std::string>("index1");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `first`

```
                    EXPECT_TRUE(has_next);
                    EXPECT_EQ(range.first, 0);
                    EXPECT_EQ(range.second, 8192);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `fmt`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `format`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
            EXPE...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS(...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetChunkIDs1`

```
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetChunkInfo`

```
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
            EXPEC...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetRowCnt1`

```
            size_t segment_row_cnt = 0;
            std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
            EXPECT_EQ(segment_row_c...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        {
            auto [segment_ids_ptr, status] = table_index_meta->GetSegmentIndexIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_index_meta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `GetTableRowCount`

```
        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
        EXPECT_EQ(table_row_cnt, 8192 * 4);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## H

### `has_next`

```
                    BlockOffset offset = 0;
                    bool has_next = state.Next(offset, range);
                    EXPECT_TRUE(has_next);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayCompact,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Import`

```
    for (int i = 0; i < 2; ++i) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
      ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `IndexBase`

```
    std::shared_ptr<std::string> index_name1{};
    std::shared_ptr<IndexBase> index_def1{};
    std::shared_ptr<std::string> index_name2{};
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `IndexFullText`

```
        index_name2 = std::make_shared<std::string>("index2");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `IndexSecondary`

```
        index_name1 = std::make_shared<std::string>("index1");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index1`

```
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
        index_name1 = std::make_...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index2`

```
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
        index_name2 = std...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_base`

```
import :mem_index;
import :index_base;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_def1`

```
        index_name1 = std::make_shared<std::string>("index1");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_def2`

```
        index_name2 = std::make_shared<std::string>("index2");
        index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_full_text`

```
import :index_secondary;
import :index_full_text;
import :mem_index;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_met...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_name`

```
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
        index_name1 = std::make_...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_name1`

```
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
        index_name1 = std::make_...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_name2`

```
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
        index_name2 = std...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_name_`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `index_secondary`

```
import :default_values;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.replay_compact;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.replay_compact;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `input_blocks`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        std::vector<std::shared_ptr<Data...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `int`

```
import constant_expr;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `internal_types`

```
import constant_expr;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `LastCheckpointTS`

```

    Status status = txn->Checkpoint(wal_manager_->LastCheckpointTS(), false);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `LogicalType`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import constant_expr;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## M

### `Make`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {c...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `MakeInputBlock`

```
        std::vector<std::shared_ptr<DataBlock>> input_blocks = {
            MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abc"), block_row_cn...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `MakeInt`

```
        std::vector<std::shared_ptr<DataBlock>> input_blocks = {
            MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abc"), block_row_cn...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `MakeVarchar`

```
        std::vector<std::shared_ptr<DataBlock>> input_blocks = {
            MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abc"), block_row_cn...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `make_shared`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, st...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `make_unique`

```
    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `mem_index`

```
import :index_full_text;
import :mem_index;
import :index_base;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnReplayCompact,
                         ::testing::Values(TestTxnReplayCompact::NEW_CONFIG_PATH, TestTxnReplayCompact:...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnReplayCompact,
                         ::testing::Values(TestTxnReplayCompact::NEW_CONFIG_PATH, TestTxnReplayCompact:...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `NewCatalog`

```
                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS(...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnReplayCompact : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```

                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Next`

```
                    BlockOffset offset = 0;
                    bool has_next = state.Next(offset, range);
                    EXPECT_TRUE(has_next);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `new_txn_mgr`

```
    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `offset`

```
                    std::pair<BlockOffset, BlockOffset> range;
                    BlockOffset offset = 0;
                    bool has_next = state.N...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## P

### `pair`

```
                {
                    std::pair<BlockOffset, BlockOffset> range;
                    BlockOffset offset = 0;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `protected`

```
class TestTxnReplayCompact : public NewReplayTest {
protected:
    void SetUp() override {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `public`

```

class TestTxnReplayCompact : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## R

### `RestartTxnMgr`

```

    RestartTxnMgr();

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `RowID`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `range`

```
                {
                    std::pair<BlockOffset, BlockOffset> range;
                    BlockOffset offset = 0;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `replay_compact`

```

module infinity_core:ut.replay_compact;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `replay_test`

```
import :ut.base_test;
import :ut.replay_test;
import third_party;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `row_cnt_`

```
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr->row_cnt_, block_row_cnt * 4);
       ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `SegmentID`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `SegmentIndexMeta`

```

        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `SegmentMeta`

```
        for (auto segment_id : *segment_ids_ptr) {
            SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Status`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `second`

```
import :default_values;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `segment_id`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `segment_meta`

```
import :new_txn;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `segment_row_cnt`

```

            size_t segment_row_cnt = 0;
            std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `set`

```
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logical...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `shared_ptr`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `size_t`

```

        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `std`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, st...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `string`

```
        NewReplayTest::SetUp();
        db_name = std::make_shared<std::string>("default_db");
        column_def1 = std::make_shared<ColumnDef>(0, st...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnReplayCompact, test_compact_commit) {
    {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `TableDef`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {c...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `TestTxnReplayCompact`

```

class TestTxnReplayCompact : public NewReplayTest {
protected:
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayCompact,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `TransactionType`

```
    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `table_name`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `table_row_cnt`

```

        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `tb1`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `test_compact1_rollback`

```

TEST_P(TestTxnReplayCompact, test_compact1_rollback) {
    {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `test_compact_commit`

```

TEST_P(TestTxnReplayCompact, test_compact_commit) {
    {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `test_compact_interrupt`

```

TEST_P(TestTxnReplayCompact, test_compact_interrupt) {
    {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `test_compact_rollback`

```

TEST_P(TestTxnReplayCompact, test_compact_rollback) {
    {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `test_replay_compact_flush_gap`

```

TEST_P(TestTxnReplayCompact, test_replay_compact_flush_gap) {
    {
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `testing`

```
                         TestTxnReplayCompact,
                         ::testing::Values(TestTxnReplayCompact::NEW_CONFIG_PATH, TestTxnReplayCompact:...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `third_party`

```
import :ut.replay_test;
import third_party;
import :status;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `tie`

```
        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
        EXPECT_EQ(table_row_cnt, 8192 * 4);
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `txn2`

```
    {
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        Status status = ...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `u32`

```
    std::shared_ptr<IndexBase> index_def2{};
    u32 block_row_cnt{};
};
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnReplayCompact,
                         ::testing::Values(TestTxnReplayCompact::NEW_CONFIG_PATH, TestTxnReplayCompact:...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Values`

```
                         TestTxnReplayCompact,
                         ::testing::Values(TestTxnReplayCompact::NEW_CONFIG_PATH, TestTxnReplayCompact:...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `wal_manager_`

```

    Status status = txn->Checkpoint(wal_manager_->LastCheckpointTS(), false);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_compact_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
