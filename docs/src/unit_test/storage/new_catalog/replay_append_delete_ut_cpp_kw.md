# Keywords Index: replay_append_delete_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/replay_append_delete_ut.cpp`
**Total Keywords:** 268

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `ASSERT_NE`

```
        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Append`

```

class TestTxnReplayAppend : public NewReplayTest {
public:
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `abc`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = make_input_bl...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = make_input_bl...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `append`

```

module infinity_core:ut.replay_append_delete;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `append_to_col`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, Value v1, Value v2) {
            for (u...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `BlockMeta`

```
        BlockID block_id = (*block_ids_ptr)[0];
        BlockMeta block_meta(block_id, segment_meta);

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `BlockOffset`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `begin_id`

```
    check_index(*index_name1, [&](const std::shared_ptr<MemIndex> &mem_index) {
        RowID begin_id = mem_index->GetSecondaryIndex()->GetBeginRowID...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `block_id`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `block_row_cnt`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `bool`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `buffer_obj`

```
import :index_base;
import :buffer_obj;
import :secondary_index_in_mem;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `ChunkID`

```
                                   const std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> &check_mem_index) {
        auto [chu...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `ColumnVector`

```
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const Value &v) {
            auto col = ColumnVector::Make(column_def->type())...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `CommitTS`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `CreateIndex`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("create index {}", *index_base->index_name_)),
                   ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `check`

```

    auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta,
                                   const std::function<std::pair<RowID, u32>...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `check_index`

```

    auto check_index = [&](const std::string &index_name,
                           const std::function<std::pair<RowID, u32>(const std::shared_ptr<...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `check_mem_index`

```
    auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta,
                                   const std::function<std::pair<RowID, u32>(...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `check_segment_index`

```

    auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta,
                                   const std::function<std::pair<RowID, u32>...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
                                   const std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> &check_mem_index) {
        auto [chu...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `class`

```

class TestTxnReplayAppend : public NewReplayTest {
public:
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `commit_ts`

```
        TxnTimeStamp begin_ts = txn->BeginTS();
        TxnTimeStamp commit_ts = txn->CommitTS();

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `const`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `constant_expr`

```
import logical_type;
import constant_expr;
import internal_types;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `create_index`

```
    }
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `DataBlock`

```
        };
        auto input_block = std::make_shared<DataBlock>();
        {
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Delete`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `db1`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :default_values;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `default_db`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::ma...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `default_values`

```
import :db_meta;
import :default_values;
import :index_secondary;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `delete`

```

module infinity_core:ut.replay_append_delete;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({0}));
        SegmentID segment_id = (*segment_ids_ptr)[...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            has_next = state.Next(offset, range);
            EXPECT_FALSE(has_next);
        }
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
      ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `file_name`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `first`

```
            EXPECT_TRUE(has_next);
            EXPECT_EQ(range.first, 0);
            EXPECT_EQ(range.second, 8);
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `fmt`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `format`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `function`

```
    auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta,
                                   const std::function<std::pair<RowID, u32>(...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## G

### `GetBeginRowID`

```
    check_index(*index_name1, [&](const std::shared_ptr<MemIndex> &mem_index) {
        RowID begin_id = mem_index->GetSecondaryIndex()->GetBeginRowID...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
        NewTxnGetVisibleRangeState state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
        EXPECT_TR...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetChunkIDs1`

```
                                   const std::function<std::pair<RowID, u32>(const std::shared_ptr<MemIndex> &)> &check_mem_index) {
        auto [chu...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetDocCount`

```
        RowID begin_id = mem_index->GetFulltextIndex()->GetBeginRowID();
        u32 row_cnt = mem_index->GetFulltextIndex()->GetDocCount();
        r...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetFulltextIndex`

```
    check_index(*index_name2, [&](const std::shared_ptr<MemIndex> &mem_index) {
        RowID begin_id = mem_index->GetFulltextIndex()->GetBeginRowID(...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetMemIndex`

```

        std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
        ASSERT_NE(mem_index, nullptr);
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetRowCnt1`

```
        size_t segment_row_cnt = 0;
        std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
        EXPECT_EQ(segment_row_cnt, 8);
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetRowCount`

```
        RowID begin_id = mem_index->GetSecondaryIndex()->GetBeginRowID();
        u32 row_cnt = mem_index->GetSecondaryIndex()->GetRowCount();
       ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetSecondaryIndex`

```
    check_index(*index_name1, [&](const std::shared_ptr<MemIndex> &mem_index) {
        RowID begin_id = mem_index->GetSecondaryIndex()->GetBeginRowID...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_index_meta->GetSegmentIndexIDs1();
      ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_index_meta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## H

### `has_next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayAppend,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `IndexBase`

```
    }
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::stri...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `IndexFullText`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Initialize`

```
            auto col = ColumnVector::Make(column_def->type());
            col->Initialize();
            for (size_t i = 0; i < row_cnt; ++i) {
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `InsertVector`

```
            auto col1 = make_column(column_def1, v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.replay_test;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_base`

```
import :mem_index;
import :index_base;
import :buffer_obj;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_def1`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_def2`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_full_text`

```
import :index_secondary;
import :index_full_text;
import :mem_index;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_met...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_name`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_name1`

```

    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_name2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_name_`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `index_secondary`

```
import :default_values;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.replay_append_delete;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.replay_append_delete;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `input`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `input_block`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `int`

```
import constant_expr;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `internal_types`

```
import constant_expr;
import internal_types;
import statement_common;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import constant_expr;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `MakeInt`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = make_input_bl...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `MakeVarchar`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        auto input_block = make_input_bl...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `MemIndex`

```
    auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta,
                                   const std::function<std::pair<RowID, u32>(...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `make_column`

```
    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `make_input_block`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `make_pair`

```
        u32 row_cnt = mem_index->GetSecondaryIndex()->GetRowCount();
        return std::make_pair(begin_id, row_cnt);
    });
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `mem_index`

```
import :index_full_text;
import :mem_index;
import :index_base;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `memory_indexer`

```
import :secondary_index_in_mem;
import :memory_indexer;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnReplayAppend,
                         ::testing::Values(TestTxnReplayAppend::NEW_CONFIG_PATH, TestTxnReplayAppend::NE...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnReplayAppend,
                         ::testing::Values(TestTxnReplayAppend::NEW_CONFIG_PATH, TestTxnReplayAppend::NE...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `NewCatalog`

```
        NewTxnGetVisibleRangeState state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
        EXPECT_TR...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnReplayAppend : public NewReplayTest {
public:
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```

        NewTxnGetVisibleRangeState state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `name`

```
TEST_P(TestTxnReplayAppend, test_append0) {
    using namespace infinity;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `namespace`

```
TEST_P(TestTxnReplayAppend, test_append0) {
    using namespace infinity;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `new_txn_mgr`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `offset`

```
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```

    new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `pair`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `public`

```

class TestTxnReplayAppend : public NewReplayTest {
public:
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `push_back`

```
        std::vector<RowID> row_ids;
        row_ids.push_back(RowID(0, 1));
        row_ids.push_back(RowID(0, 3));
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## R

### `RestartTxnMgr`

```

    RestartTxnMgr();

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `RowID`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `range`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `replay_append_delete`

```

module infinity_core:ut.replay_append_delete;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `replay_test`

```
import :ut.base_test;
import :ut.replay_test;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `row_cnt`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `row_id`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `row_ids`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("delete"), TransactionType::kDelete);
        std::vector<RowID> row_ids;
    ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `SegmentID`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `SegmentIndexMeta`

```

    auto check_segment_index = [&](SegmentIndexMeta &segment_index_meta,
                                   const std::function<std::pair<RowID, u32>...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `SegmentMeta`

```

        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `scan`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->B...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `second`

```
import :default_values;
import :index_secondary;
import :index_full_text;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_obj;
import :secondary_index_in_mem;
import :memory_indexer;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `segment_id`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `segment_meta`

```
import :new_txn;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `segment_row_cnt`

```

        size_t segment_row_cnt = 0;
        std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `size_t`

```

    auto make_input_block = [&](const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<ColumnDef> &column...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `string`

```

    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shar...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnReplayAppend, test_append0) {
    using namespace infinity;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `TestTxnReplayAppend`

```

class TestTxnReplayAppend : public NewReplayTest {
public:
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnReplayAppend,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        TxnTimeStamp begin_ts = txn->BeginTS...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `test_append0`

```

TEST_P(TestTxnReplayAppend, test_append0) {
    using namespace infinity;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `test_replay_append_delete`

```

TEST_P(TestTxnReplayAppend, test_replay_append_delete) {
    using namespace infinity;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `test_replay_append_with_index0`

```

TEST_P(TestTxnReplayAppend, test_replay_append_with_index0) {
    using namespace infinity;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `testing`

```
                         TestTxnReplayAppend,
                         ::testing::Values(TestTxnReplayAppend::NEW_CONFIG_PATH, TestTxnReplayAppend::NE...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `tie`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `u32`

```

    u32 block_row_cnt = 8192;
    auto make_input_block = [&] {
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `using`

```
TEST_P(TestTxnReplayAppend, test_append0) {
    using namespace infinity;

```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnReplayAppend,
                         ::testing::Values(TestTxnReplayAppend::NEW_CONFIG_PATH, TestTxnReplayAppend::NE...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Values`

```
                         TestTxnReplayAppend,
                         ::testing::Values(TestTxnReplayAppend::NEW_CONFIG_PATH, TestTxnReplayAppend::NE...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](replay_append_delete_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
