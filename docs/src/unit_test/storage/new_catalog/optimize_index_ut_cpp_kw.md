# Keywords Index: optimize_index_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/optimize_index_ut.cpp`
**Total Keywords:** 300

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `AddColumns`

```
        columns3.emplace_back(column_def3);
        status = txn4->AddColumns(*db_name_, *table_name, columns3);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Append`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col.AppendValue(v);
            }
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `AppendValue`

```
            for (u32 i = 0; i < block_row_cnt; ++i) {
                col.AppendValue(v);
            }
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("append {}", i)), TransactionType::kAppend);
             ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_add_column) {
    auto PrepareForOptimizeAndDumpIndex = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `append`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const Value &v) {
            for (u32 i...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `append_to_col`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const Value &v) {
            for (u32 i...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `auto`

```

    auto MakeInputBlock(const Value &v1, const Value &v2) -> std::shared_ptr<DataBlock> {
        u32 block_row_cnt = 8192;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnOptimizeIndex : public BaseTestParamStr {
protected:
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `BeginTxn`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `BufferObj`

```
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
                BufferObj *buffer_obj = nullptr;
                status...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `block_row_cnt`

```
    auto MakeInputBlock(const Value &v1, const Value &v2) -> std::shared_ptr<DataBlock> {
        u32 block_row_cnt = 8192;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `CheckTable`

```
TEST_P(TestTxnOptimizeIndex, DISABLED_SLOW_optimize_index_and_optimize_index) {
    auto CheckTable = [&] {
        auto *txn = new_txn_mgr->BeginTxn(...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `ChunkID`

```
    {
        auto check_opt_index = [this](const std::vector<ChunkID> &my_chunk_ids) { // check optimize index
            auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
            for (const auto chunk_id : my_chunk_ids) {
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
                ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `ColumnDef`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `ColumnID`

```

    auto CheckTable = [&](std::vector<ColumnID> column_idxes) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check table"...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `ColumnVector`

```
        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const Value &v) {
            for (u32 i...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `CommitTxn`

```
            EXPECT_TRUE(status.ok());
            status = new_txn_mgr->CommitTxn(txn);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Compact`

```
TEST_P(TestTxnOptimizeIndex, optimize_index_and_compact_table) {
    auto PrepareForCompactAndOptimize = [&] {
        {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `ConstantExpr`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `ConstraintType`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `CreateDatabase`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `CreateIndex`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
            Sta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `CreateTable`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            Sta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `check`

```
    {
        auto check_opt_index = [this](const std::vector<ChunkID> &my_chunk_ids) { // check optimize index
            auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `check_opt_index`

```
    {
        auto check_opt_index = [this](const std::vector<ChunkID> &my_chunk_ids) { // check optimize index
            auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `chunk_id`

```
    {
        auto check_opt_index = [this](const std::vector<ChunkID> &my_chunk_ids) { // check optimize index
            auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `chunk_ids`

```
    {
        auto check_opt_index = [this](const std::vector<ChunkID> &my_chunk_ids) { // check optimize index
            auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `chunk_ids_ptr`

```
        SegmentIndexMeta segment_index_meta((*index_segment_ids_ptr)[0], *table_index_meta);
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
  ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `class`

```

class TestTxnOptimizeIndex : public BaseTestParamStr {
protected:
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `col1`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `col2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `col3`

```
        auto column_def3 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintTy...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column_def1`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column_def2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column_def3`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto column_def3 =
     ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column_idxes`

```

    auto CheckTable = [&](std::vector<ColumnID> column_idxes) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check table"...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column_names`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        std::vector<std::strin...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `columns3`

```
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), default_varchar);
  ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `commit`

```

        //  t1        optimize index     commit (success)
        //  |--------------|---------------|
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_compact_table) {
    auto PrepareForCompactAndOptimize = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `create`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name_, *table_name...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## D

### `DBMeta`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
            std::shared_ptr<DBMeta> db_...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DISABLED_SLOW_optimize_index_and_dump_index`

```

TEST_P(TestTxnOptimizeIndex, DISABLED_SLOW_optimize_index_and_dump_index) {
    auto PrepareForOptimizeAndDumpIndex = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DISABLED_SLOW_optimize_index_and_optimize_index`

```

TEST_P(TestTxnOptimizeIndex, DISABLED_SLOW_optimize_index_and_optimize_index) {
    auto CheckTable = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DataBlock`

```

    auto MakeInputBlock(const Value &v1, const Value &v2) -> std::shared_ptr<DataBlock> {
        u32 block_row_cnt = 8192;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DataType`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DropColumns`

```
        column_names.push_back("col2");
        status = txn4->DropColumns(*db_name_, *table_name, column_names);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DropDB`

```

    void DropDB() {
        // drop database
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Status status = txn5->DropData...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        status = txn2->DropIndex...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DropTable`

```

        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        status = txn2->DropTabl...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `DumpMemIndex`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDump...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `database`

```
    void DropDB() {
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDr...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `db1`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `db_name_`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `default_varchar`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `drop`

```
    void DropDB() {
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDr...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `dump`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDump...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
                EXPECT_TRUE(status.ok());
                EXPECT_EQ(*segment_ids, std::vector<SegmentID>({0}));
            }
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_FALSE(status.ok());
    }
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            Status status = txn->CreateDatabase(*db_name_, ConflictType::kError, std::make_shared<std::string>());
            EXPECT_TRUE(status.ok()...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns3;
        columns3.emplace_back(column_def3);
        status = txn4->AddColumns(*db_name_, *ta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `expected_segments`

```

        std::vector<SegmentID> expected_segments{2, 3};
        EXPECT_EQ(*segment_ids_ptr, expected_segments); // 0, 1, and 2 -> 2 (unsealed) and 3
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `For`

```

    void PrepareForOptimizeIndex() {
        {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `fail`

```

        //  t1        optimize index    commit (fail)
        //  |--------------|---------------|
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `file_name`

```
        index_name1 = std::make_shared<std::string>("index1");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `fmt`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("append {}", i)), TransactionType::kAppend);...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `format`

```
            {
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("append {}", i)), TransactionType::kAppend);...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## G

### `GetChunkIDs1`

```
            {
                auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `GetIndexBase`

```
        std::shared_ptr<IndexBase> index_base;
        std::tie(index_base, status) = table_index_meta->GetIndexBase();
        EXPECT_TRUE(status.ok(...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `GetIndexBuffer`

```
                BufferObj *buffer_obj = nullptr;
                status = chunk_index_meta.GetIndexBuffer(buffer_obj);
                EXPECT_TRUE(sta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
            {
                auto [segment_ids, status] = table_meta->GetSegmentIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta->GetSegmentIndexID...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
            Status status =
                txn->GetTableIndexMeta(*db_name_, *table_name, *index_name1, db_meta, table_meta, table_index_meta, &table...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name_, *table_name, db_meta, table_meta, create_timestamp);
     ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnOptimizeIndex,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Import`

```
        for (int i = 0; i < 2; ++i) {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), Transa...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `IndexBase`

```
    std::shared_ptr<std::string> index_name1;
    std::shared_ptr<IndexBase> index_def1;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `IndexSecondary`

```
        index_name1 = std::make_shared<std::string>("index1");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `InfinityContext`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Initialize`

```
        };
        // Initialize input block
        {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `InsertVector`

```
            append_to_col(*col1, v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index`

```

module infinity_core:ut.optimize_index;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index1`

```

        index_name1 = std::make_shared<std::string>("index1");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>()...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_def1`

```
        index_name1 = std::make_shared<std::string>("index1");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>(),...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_key`

```
            std::string table_key;
            std::string index_key;
            Status status =
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_name1`

```

        index_name1 = std::make_shared<std::string>("index1");
        index_def1 = IndexSecondary::Make(index_name1, std::make_shared<std::string>()...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_name_`

```
        EXPECT_TRUE(status.ok());
        EXPECT_EQ(*index_base->index_name_, *index_name1);

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `index_segment_ids_ptr`

```

        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta->GetSegmentIndexI...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.optimize_index;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.optimize_index;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `input`

```

        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const Value &v) {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `input_block`

```

        auto input_block = std::make_shared<DataBlock>();
        auto append_to_col = [&](ColumnVector &col, const Value &v) {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `input_blocks`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("import {}", i)), TransactionType::kImport);
            std::...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `instance`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `int`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `LiteralType`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `LogicalType`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## M

### `Make`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name_, table_name, std::make_shared<std::string>(), {...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `MakeInputBlock`

```

    auto MakeInputBlock(const Value &v1, const Value &v2) -> std::shared_ptr<DataBlock> {
        u32 block_row_cnt = 8192;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `MakeInt`

```
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("append {}", i)), TransactionType::kAppend);
             ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `MakeVarchar`

```
                auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>(fmt::format("append {}", i)), TransactionType::kAppend);
             ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `make_input_block`

```
        u32 block_row_cnt = 8192;
        auto make_input_block = [&](const Value &v1, const Value &v2) {
            auto input_block = std::make_sha...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `make_shared`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `make_unique`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `move`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            Status status...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `my_chunk_ids`

```
    {
        auto check_opt_index = [this](const std::vector<ChunkID> &my_chunk_ids) { // check optimize index
            auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnOptimizeIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnOptimizeIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `NewTxnManager`

```
protected:
    NewTxnManager *new_txn_mgr = nullptr;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `new_txn_mgr`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `nullptr`

```
    void TearDown() override {
        new_txn_mgr = nullptr;
        BaseTestParamStr::TearDown();
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```

class TestTxnOptimizeIndex : public BaseTestParamStr {
protected:
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize`

```

module infinity_core:ut.optimize_index;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index`

```

module infinity_core:ut.optimize_index;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index_and_add_column`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_add_column) {
    auto PrepareForOptimizeAndDumpIndex = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index_and_compact_table`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_compact_table) {
    auto PrepareForCompactAndOptimize = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index_and_drop_column`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_drop_column) {
    auto PrepareForOptimizeAndDumpIndex = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index_and_drop_db`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_drop_db) {
    Status status;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index_and_drop_index`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_drop_index) {
    Status status;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index_and_drop_table`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_drop_table) {
    Status status;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index_and_rename_table`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_rename_table) {
    auto PrepareForOptimizeAndDumpIndex = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `optimize_index_rollback`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_rollback) {
    Status status;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## P

### `PrepareForCompactAndOptimize`

```
TEST_P(TestTxnOptimizeIndex, optimize_index_and_compact_table) {
    auto PrepareForCompactAndOptimize = [&] {
        {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `PrepareForOptimizeAndDumpIndex`

```
TEST_P(TestTxnOptimizeIndex, DISABLED_SLOW_optimize_index_and_dump_index) {
    auto PrepareForOptimizeAndDumpIndex = [&] {
        PrepareForOptimize...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `PrepareForOptimizeIndex`

```

    void PrepareForOptimizeIndex() {
        {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `PrintAllKeyValue`

```

        //        new_txn_mgr->PrintAllKeyValue();
        // For optimize
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `protected`

```
class TestTxnOptimizeIndex : public BaseTestParamStr {
protected:
    void SetUp() override {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `public`

```

class TestTxnOptimizeIndex : public BaseTestParamStr {
protected:
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `push_back`

```
        std::vector<std::string> column_names;
        column_names.push_back("col2");
        status = txn4->DropColumns(*db_name_, *table_name, colu...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## R

### `RenameTable`

```
        // rename
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        st...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `RollBackTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->RollBackTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_and_rename_table) {
    auto PrepareForOptimizeAndDumpIndex = [&] {
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `return`

```
        input_block->Finalize();
        return input_block;
    };
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `rollback`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_rollback) {
    Status status;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `SegmentID`

```

    SegmentID segment_id = 0;
};
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
            SegmentID segment_id = 0;
            SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Status`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status status = txn...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `segment_id`

```

        segment_id = 0;
    }
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `segment_ids`

```
            {
                auto [segment_ids, status] = table_meta->GetSegmentIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *index_segment_ids_ptr = nullptr;
        std::tie(index_segment_ids_ptr, status) = table_index_meta->GetSegmentIndexI...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `set`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `shared_ptr`

```

    auto MakeInputBlock(const Value &v1, const Value &v2) -> std::shared_ptr<DataBlock> {
        u32 block_row_cnt = 8192;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `std`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `storage`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `string`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `success`

```

        //  t1        optimize index     commit (success)
        //  |--------------|---------------|
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnOptimizeIndex, optimize_index_rollback) {
    Status status;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `TableDef`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name_, table_name, std::make_shared<std::string>(), {...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `TableIndexMeta`

```
            std::shared_ptr<TableMeta> table_meta;
            std::shared_ptr<TableIndexMeta> table_index_meta;
            std::string table_key;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `TableMeta`

```
            std::shared_ptr<DBMeta> db_meta;
            std::shared_ptr<TableMeta> table_meta;
            std::shared_ptr<TableIndexMeta> table_inde...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        new_txn_mgr = nullptr;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `TestTxnOptimizeIndex`

```

class TestTxnOptimizeIndex : public BaseTestParamStr {
protected:
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnOptimizeIndex,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `TransactionType`

```
        {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            Status st...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta(*db_name_, *table_name...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `table2`

```
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable);
        status = txn5->Renam...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `table_key`

```
            std::shared_ptr<TableIndexMeta> table_index_meta;
            std::string table_key;
            std::string index_key;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `table_name`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `tb1`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `testing`

```
                         TestTxnOptimizeIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `tie`

```
        std::shared_ptr<IndexBase> index_base;
        std::tie(index_base, status) = table_index_meta->GetIndexBase();
        EXPECT_TRUE(status.ok(...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `txn1`

```

        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize index"), TransactionType::kOptimizeIndex);
        status = txn1->...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `txn2`

```

        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        status = txn2->DropDatabase(*...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `txn4`

```
        // add column
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        au...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `txn5`

```
        // drop database
        auto *txn5 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Statu...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `u32`

```
    auto MakeInputBlock(const Value &v1, const Value &v2) -> std::shared_ptr<DataBlock> {
        u32 block_row_cnt = 8192;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `unsealed`

```
        std::vector<SegmentID> expected_segments{2, 3};
        EXPECT_EQ(*segment_ids_ptr, expected_segments); // 0, 1, and 2 -> 2 (unsealed) and 3

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## V

### `Value`

```

    auto MakeInputBlock(const Value &v1, const Value &v2) -> std::shared_ptr<DataBlock> {
        u32 block_row_cnt = 8192;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Values`

```
                         TestTxnOptimizeIndex,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimize_index_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
