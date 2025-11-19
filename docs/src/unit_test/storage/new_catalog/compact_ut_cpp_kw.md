# Keywords Index: compact_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/compact_ut.cpp`
**Total Keywords:** 330

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `AddColumns`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        status = txn2->AddColumn...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            std::vector<std::shared_ptr<DataBlock>> input_blocks = {
                MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijk...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnCompact, compact_and_add_columns) {
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kSt...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `auto`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnCompact : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `BeginTS`

```
                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS(...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `BeginTxn`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `BlockID`

```

            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `BlockMeta`

```
            for (const auto &block_id : *block_ids_ptr) {
                BlockMeta block_meta(block_id, segment_meta);
                std::tie(block...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `BlockOffset`

```
                {
                    std::pair<BlockOffset, BlockOffset> range;
                    BlockOffset offset = 0;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `BufferObj`

```
        auto check_column = [&](ColumnMeta &column_meta) {
            BufferObj *column_buffer = nullptr;
            BufferObj *outline_buffer = nul...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `base_row_id_`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `block_id`

```

            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `block_ids_ptr`

```

            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `block_row_cnt`

```

            size_t block_row_cnt = 0;
            for (const auto &block_id : *block_ids_ptr) {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `bool`

```
                    BlockOffset offset = 0;
                    bool has_next = state.Next(offset, range);
                    EXPECT_TRUE(has_next);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CheckDataAfterFailedCompact`

```

    void CheckDataAfterFailedCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CheckDataAfterSuccesfulCompact`

```

    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead)...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CheckIndexAfterFailedCompact`

```

    void CheckIndexAfterFailedCompact(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CheckIndexAfterSuccessfulCompact`

```

    void CheckIndexAfterSuccessfulCompact(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("c...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CheckTable`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
    au...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CheckTable1`

```

    auto CheckTable1 = [&](std::vector<ColumnID> column_idxes) {
        auto check_column = [&](ColumnMeta &column_meta) {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CheckWithNoCompact`

```

    auto CheckWithNoCompact = [&] { return CheckTable(std::vector<SegmentID>({0, 1})); };

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CheckWithNoIndex`

```

    auto CheckWithNoIndex = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check table"), TransactionType::kRead);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ChunkID`

```
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
        {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
        }
        ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
        {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
        {
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ColumnDef`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ColumnID`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
    au...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ColumnMeta`

```
    auto CheckTable = [&](std::vector<ColumnID> column_idxes) {
        auto check_column = [&](ColumnMeta &column_meta) {
            BufferObj *colu...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CommitTS`

```
                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS(...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CommitTxn`

```
            EXPECT_TRUE(status.ok());
            status = new_txn_mgr->CommitTxn(txn);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Compact`

```

class TestTxnCompact : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ConstantExpr`

```
TEST_P(TestTxnCompact, compact_and_add_columns) {
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStr...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `ConstraintType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CreateDatabase`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CreateIndex`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("create index {}", *index_base->index_name_)),
                   ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `CreateTable`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            Sta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `check`

```
    void CheckDataAfterSuccesfulCompact() {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `check_block`

```

        auto check_block = [&](BlockMeta &block_meta) {
            auto [row_cnt, status] = block_meta.GetRowCnt1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `check_column`

```
    auto CheckTable = [&](std::vector<ColumnID> column_idxes) {
        auto check_column = [&](ColumnMeta &column_meta) {
            BufferObj *colu...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `check_segment`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            auto [block_ids_ptr, status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `chunk_id`

```
        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
        {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
        {
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `chunk_info_ptr`

```
        {
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `class`

```

class TestTxnCompact : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `col1`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `col2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `col3`

```
    auto column_def3 =
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), d...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_buffer`

```
        auto check_column = [&](ColumnMeta &column_meta) {
            BufferObj *column_buffer = nullptr;
            BufferObj *outline_buffer = nul...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_def1`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_def2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_def3`

```
    default_varchar->str_value_ = strdup("");
    auto column_def3 =
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kV...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_id`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
    au...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_idx`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
    au...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_idxes`

```
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
    au...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `commit`

```

TEST_P(TestTxnCompact, compact_with_index_commit) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact`

```

module infinity_core:ut.compact;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact1`

```

        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("compact1"), TransactionType::kCompact);
        status = txn->Compact(*db_na...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact2`

```

        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("compact2"), TransactionType::kCompact);
        status = txn2->Compact(*db_...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_and_add_columns`

```

TEST_P(TestTxnCompact, compact_and_add_columns) {
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kSt...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_and_compact`

```

TEST_P(TestTxnCompact, compact_and_compact) {
    auto CheckTable = [&] {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_and_create_index`

```

TEST_P(TestTxnCompact, compact_and_create_index) {
    auto index_name1 = std::make_shared<std::string>("index1");
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_and_drop_columns`

```

TEST_P(TestTxnCompact, compact_and_drop_columns) {
    auto CheckTable = [&](const std::vector<ColumnID> &column_idxes, const std::vector<SegmentID> ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_and_drop_db`

```

TEST_P(TestTxnCompact, compact_and_drop_db) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_and_drop_index`

```

TEST_P(TestTxnCompact, compact_and_drop_index) {
    auto index_name1 = std::make_shared<std::string>("index1");
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_and_drop_table`

```

TEST_P(TestTxnCompact, compact_and_drop_table) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_and_rename_table`

```

TEST_P(TestTxnCompact, compact_and_rename_table) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_with_index_commit`

```

TEST_P(TestTxnCompact, compact_with_index_commit) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compact_with_index_rollback`

```

TEST_P(TestTxnCompact, compact_with_index_rollback) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `create`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `create_index`

```
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
    auto create_index...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `DataBlock`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), TransactionType::kImport);
            std::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `DataType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `DropColumns`

```
    auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
    status = txn2->DropColumns(*db...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `DropDB`

```

    void DropDB() {
        // drop database
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Status status = txn5->DropData...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        status = txn->DropIndexBy...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `DropTable`

```

        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        status = txn2->DropTabl...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `database`

```
    void DropDB() {
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDr...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `db1`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `db_name`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `default_varchar`

```
TEST_P(TestTxnCompact, compact_and_add_columns) {
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStr...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `drop`

```
    void DropDB() {
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDr...
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
        EXPECT_EQ(table_row_cnt, 8192 * 2);

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
                    has_next = state.Next(offset, range);
                    EXPECT_FALSE(has_next);
                }
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `EXPECT_NE`

```
            EXPECT_TRUE(status.ok());
            EXPECT_NE(column_buffer, nullptr);
            if (column_meta.column_idx() != 0) {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
            EXPECT_TRUE(status.ok())...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## F

### `fail`

```

    //  t1            compact     commit (fail)
    //  |--------------|---------------|
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `file_name`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `first`

```
                    EXPECT_TRUE(has_next);
                    EXPECT_EQ(range.first, 0);
                    EXPECT_EQ(range.second, 8192);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `fmt`

```
        for (int i = 0; i < 2; ++i) {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), Transa...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `format`

```
        for (int i = 0; i < 2; ++i) {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), Transa...
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
            EXPE...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS(...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetChunkIDs1`

```
            std::vector<ChunkID> *chunk_ids_ptr = nullptr;
            std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
          ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetChunkInfo`

```
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            Status status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
            EXPEC...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetColumnBuffer`

```
            BufferObj *outline_buffer = nullptr;
            Status status = column_meta.GetColumnBuffer(column_buffer, outline_buffer);
            E...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetIndexBase`

```
        std::shared_ptr<IndexBase> index_base;
        std::tie(index_base, status) = table_index_meta.GetIndexBase();
        EXPECT_TRUE(status.ok()...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetIndexIDs`

```
        std::vector<std::string> *index_names_ptr = nullptr;
        status = table_meta->GetIndexIDs(index_ids_strs_ptr, &index_names_ptr);
        E...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetRowCnt1`

```
            size_t segment_row_cnt = 0;
            std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
            EXPECT_EQ(segment_row_c...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        {
            auto [segment_ids_ptr, status] = table_index_meta->GetSegmentIndexIDs1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_meta, table_meta, table_index_meta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `GetTableRowCount`

```
        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
        EXPECT_EQ(table_row_cnt, 8192 * 2);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](compact_ut_cpp_docs.md)


## H

### `has_next`

```
                    BlockOffset offset = 0;
                    bool has_next = state.Next(offset, range);
                    EXPECT_TRUE(has_next);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCompact,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Import`

```
        for (int i = 0; i < 2; ++i) {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), Transa...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `IndexBase`

```
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>(), "file_name", {column_def2->name()}, {});
    auto create_index...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `IndexFullText`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `IndexSecondary`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `InfinityContext`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index1`

```
    PrepareForCompact();
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_def`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_def1`

```
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_def2`

```
    auto index_name2 = std::make_shared<std::string>("index2");
    auto index_def2 = IndexFullText::Make(index_name2, std::make_shared<std::string>()...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_ids_strs_ptr`

```

        std::vector<std::string> *index_ids_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        Status status = txn->GetTableIndexMeta(*db_name, *table_name, index_name, db_met...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_name`

```

    void CheckIndexAfterSuccessfulCompact(const std::string &index_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("c...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_name1`

```
    PrepareForCompact();
    auto index_name1 = std::make_shared<std::string>("index1");
    auto index_def1 = IndexSecondary::Make(index_name1, std::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_name2`

```
    auto index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(), "file_name", {column_def1->name()});
    auto index_name2 = s...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_name_`

```
    auto create_index = [&](const std::shared_ptr<IndexBase> &index_base) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fm...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_names_ptr`

```
        std::vector<std::string> *index_ids_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
        status = table_me...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `index_segment_ids_ptr`

```

        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta.GetSegmentIndexID...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.compact;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.compact;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `input_blocks`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), TransactionType::kImport);
            std::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `instance`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `int`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `LiteralType`

```
TEST_P(TestTxnCompact, compact_and_add_columns) {
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kStr...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `LogicalType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## M

### `Make`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {c...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `MakeInputBlock`

```
            std::vector<std::shared_ptr<DataBlock>> input_blocks = {
                MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijk...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `MakeInt`

```
            std::vector<std::shared_ptr<DataBlock>> input_blocks = {
                MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijk...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `MakeVarchar`

```
            std::vector<std::shared_ptr<DataBlock>> input_blocks = {
                MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijk...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `make_shared`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `make_unique`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `maybe_unused`

```

    [[maybe_unused]] auto CheckTable = [&](const std::vector<SegmentID> &segment_ids = {2}) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_uni...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `move`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            Status status...
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnCompact,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnCompact,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `NewCatalog`

```
                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS(...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```

                NewTxnGetVisibleRangeState state;
                status = NewCatalog::GetBlockVisibleRange(block_meta, txn->BeginTS(), txn->CommitTS...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `NewTxnManager`

```
protected:
    NewTxnManager *new_txn_mgr = nullptr;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Next`

```
                    BlockOffset offset = 0;
                    bool has_next = state.Next(offset, range);
                    EXPECT_TRUE(has_next);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `new_table_name`

```
    Status status;
    auto new_table_name = std::make_shared<std::string>("tb2");

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `new_txn_mgr`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `nullptr`

```
    void TearDown() override {
        new_txn_mgr = nullptr;
        BaseTestParamStr::TearDown();
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `offset`

```
                    std::pair<BlockOffset, BlockOffset> range;
                    BlockOffset offset = 0;
                    bool has_next = state.N...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `outline_buffer`

```
            BufferObj *column_buffer = nullptr;
            BufferObj *outline_buffer = nullptr;
            Status status = column_meta.GetColumnBuff...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## P

### `PrepareForCompact`

```

    void PrepareForCompact() {
        {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `PrintAllKeyValue`

```

        //        new_txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `pair`

```
                {
                    std::pair<BlockOffset, BlockOffset> range;
                    BlockOffset offset = 0;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `protected`

```
class TestTxnCompact : public BaseTestParamStr {
protected:
    void SetUp() override {
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `public`

```

class TestTxnCompact : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## R

### `RenameTable`

```

        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename"), TransactionType::kRenameTable);
        status = txn2->RenameTabl...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `RollBackTxn`

```
        EXPECT_FALSE(status.ok());
        status = new_txn_mgr->RollBackTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `RowID`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr-...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `range`

```
                {
                    std::pair<BlockOffset, BlockOffset> range;
                    BlockOffset offset = 0;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnCompact, compact_and_rename_table) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `return`

```

    auto CheckWithNoCompact = [&] { return CheckTable(std::vector<SegmentID>({0, 1})); };

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `rollback`

```

TEST_P(TestTxnCompact, compact_with_index_rollback) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `row_cnt`

```

        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `row_cnt_`

```
            EXPECT_EQ(chunk_info_ptr->base_row_id_, RowID(segment_id, 0));
            EXPECT_EQ(chunk_info_ptr->row_cnt_, 8192 * 2);
        }
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `SegmentID`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `SegmentIndexMeta`

```

        SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);
        ChunkID chunk_id = 0;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `SegmentMeta`

```
        for (auto segment_id : *segment_ids_ptr) {
            SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Status`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `second`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `segment_id`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `segment_ids`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `segment_row_cnt`

```

            size_t segment_row_cnt = 0;
            std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `set`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `shared_ptr`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), TransactionType::kImport);
            std::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `size`

```

        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `size_t`

```

        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `std`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `storage`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `string`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `success`

```

        //  t1            compact     commit (success)
        //  |--------------|---------------|
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnCompact, compact_with_index_commit) {
    Status status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `TableDef`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {c...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `TableIndexMeta`

```
        std::shared_ptr<TableMeta> table_meta;
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        new_txn_mgr = nullptr;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `TestTxnCompact`

```

class TestTxnCompact : public BaseTestParamStr {
protected:
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCompact,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `TransactionType`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name, *table_name,...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `table_name`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `table_row_cnt`

```

        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `tb1`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `tb2`

```
    Status status;
    auto new_table_name = std::make_shared<std::string>("tb2");

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `testing`

```
                         TestTxnCompact,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `tie`

```
        size_t table_row_cnt;
        std::tie(table_row_cnt, status) = table_meta->GetTableRowCount();
        EXPECT_EQ(table_row_cnt, 8192 * 2);
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `txn2`

```

    auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
    status = txn2->DropColumns(*d...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `txn5`

```
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Statu...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](compact_ut_cpp_docs.md)


## V

### `Value`

```
            std::vector<std::shared_ptr<DataBlock>> input_blocks = {
                MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijk...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Values`

```
                         TestTxnCompact,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
