# Keywords Index: checkpoint_internal_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/checkpoint_internal_ut.cpp`
**Total Keywords:** 300

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `AddColumns`

```
        columns.emplace_back(column_def22);
        Status status = txn->AddColumns(*db_name, *table_name, columns);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Append`

```
            for (size_t i = 0; i < block_row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < block_row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        Status status = txn->Append(*db_...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `add`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto default_value1...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `append`

```
    };
    auto append = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `BeginTxn`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `BlockID`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_id...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `BlockMeta`

```

        auto check_block = [&](BlockMeta &block_meta) {
            Value v1 = Value::MakeInt(1);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `base_test`

```
import :ut.replay_test;
import :ut.base_test;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `block_id`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_id...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `block_ids_ptr`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_id...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `block_row_cnt`

```
    }
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Checkpoint`

```

class TestTxnCheckpointInternalTest : public NewReplayTest {
public:
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Cleanup`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("clean"), TransactionType::kCleanup);
        Status status = txn->Clean...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `ColumnID`

```

            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `ColumnMeta`

```
            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
             ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `ColumnVector`

```
        auto make_column = [&](const Value &v) {
            auto col = ColumnVector::Make(std::make_shared<DataType>(v.type()));
            col->Ini...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `ColumnVectorMode`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Compact`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
        {
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `ConstantExpr`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto default_value1 = std...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `CreateIndex`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        ConflictType co...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `CreateTable`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status =...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `char`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `check_block`

```

        auto check_block = [&](BlockMeta &block_meta) {
            Value v1 = Value::MakeInt(1);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `check_column`

```

            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `check_db`

```

    auto check_db = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `check_segment`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            std::vector<BlockID> *block_ids_ptr = nullptr;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `check_table`

```

    auto check_table = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `checkpoint`

```

module infinity_core:ut.checkpoint_internal;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `checkpoint_internal`

```

module infinity_core:ut.checkpoint_internal;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `class`

```

class TestTxnCheckpointInternalTest : public NewReplayTest {
public:
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `clean`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("clean"), TransactionType::kCleanup);
        Status status = txn->Clean...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `col3`

```
        auto column_def22 =
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col3", std::set<ConstraintT...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_def11`

```
        }
        auto column_def11 =
            std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<C...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_def22`

```
            std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>(), "", default_value2);...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_def3`

```
    auto column_def2 = std::make_shared<ColumnDef>(9999, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    a...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_id`

```

            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_names`

```
        const std::string file_name = "";
        std::vector<std::string> column_names{"col1", "col2"};
        std::shared_ptr<IndexBase> index_base...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `columns`

```
            std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kInteger), "col3", std::set<ConstraintType>(), "", default_value1);...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `compact`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
        {
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `conflict_type_`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create index"), TransactionType::kCreateIndex);
        ConflictType conflict...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `create`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        status = txn->GetTableMeta(*db_name, *table_name, db_met...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DISABLED_SLOW_test_checkpoint1`

```

TEST_P(TestTxnCheckpointInternalTest, DISABLED_SLOW_test_checkpoint1) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DISABLED_SLOW_test_checkpoint3`

```

TEST_P(TestTxnCheckpointInternalTest, DISABLED_SLOW_test_checkpoint3) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DISABLED_SLOW_test_checkpoint4`

```

TEST_P(TestTxnCheckpointInternalTest, DISABLED_SLOW_test_checkpoint4) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DataBlock`

```
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataBlock>();
        auto make_column...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DropColumns`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        Status status = txn->Dr...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DropDatabase`

```

        Status status = txn1->DropDatabase(*db_name, ConflictType::kError);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DropIndexByName`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop index"), TransactionType::kDropIndex);
        Status status = txn->Drop...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `DumpMemIndex`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("dump index"), TransactionType::kDumpMemIndex);
        Status status = ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `db1`

```
TEST_P(TestTxnCheckpointInternalTest, test_checkpoint0) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto co...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `db_creat_ts`

```
        std::shared_ptr<DBMeta> db_meta;
        TxnTimeStamp db_creat_ts;
        Status status = txn->GetDBMeta(*db_name, db_meta, db_creat_ts);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `db_create_ts`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp db_create_ts;
        status = txn->GetDBMeta(*db_name, db_meta, db_create_ts);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `db_create_ts1`

```
        std::shared_ptr<TableMeta> table_meta1;
        TxnTimeStamp db_create_ts1;
        status = txn->GetDBMeta(*db_name, db_meta1, db_create_ts1)...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `db_meta1`

```
        txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        std::shared_ptr<DBMeta> db_meta1;
        ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `db_name`

```
TEST_P(TestTxnCheckpointInternalTest, test_checkpoint0) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto co...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `default_value1`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto default_value1 = std...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `default_value2`

```

        auto default_value2 = std::make_shared<ConstantExpr>(LiteralType::kString);
        {
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `drop`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop column"), TransactionType::kDropColumn);
        Status status = t...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `dump`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("dump index"), TransactionType::kDumpMemIndex);
        Status status = ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(row_count, block_row_cnt);

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        Status status = txn->GetDBMeta(*db_name, db_meta, db_creat_ts);
        EXPECT_FALSE(status.ok());
        status = new_txn_mgr->CommitTxn(txn...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
      ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<ColumnDef>> columns;
        columns.emplace_back(column_def11);
        columns.emplace_back(column_def22);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `false`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `file_name`

```
        std::shared_ptr<std::string> index_comment_ptr = std::make_shared<std::string>("index_comment");
        const std::string file_name = "";
   ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
            EXPE...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `GetColumnVector`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `GetDBMeta`

```
        TxnTimeStamp db_create_ts;
        status = txn->GetDBMeta(*db_name, db_meta, db_create_ts);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `GetRowCnt1`

```
            size_t row_count = 0;
            std::tie(row_count, status) = block_meta.GetRowCnt1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
         ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
        std::string index_key;
        txn->GetTableIndexMeta(*db_name, "renametable", "index_name", db_meta, table_meta, table_index_meta, &table_key...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        EXPEC...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `GetValueByIndex`

```
                for (u32 i = 0; i < row_count; ++i) {
                    EXPECT_EQ(col1.GetValueByIndex(i), v);
                }
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `get`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `get_column_def`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCheckpointInternalTest,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Import`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
        Status status = txn->Impor...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `IndexBase`

```
        std::vector<std::string> column_names{"col1", "col2"};
        std::shared_ptr<IndexBase> index_base = IndexSecondary::Make(index_name_ptr, in...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `IndexSecondary`

```
        std::vector<std::string> column_names{"col1", "col2"};
        std::shared_ptr<IndexBase> index_base = IndexSecondary::Make(index_name_ptr, in...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Infinity`

```
        RestartTxnMgr();
        auto infinity = Infinity::RemoteConnect();

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Initialize`

```
            auto col = ColumnVector::Make(std::make_shared<DataType>(v.type()));
            col->Initialize();
            for (size_t i = 0; i < blo...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `InsertVector`

```
            auto col1 = make_column(v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `import`

```

import :ut.replay_test;
import :ut.base_test;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_comment`

```
        std::shared_ptr<std::string> index_name_ptr = std::make_shared<std::string>("index_name");
        std::shared_ptr<std::string> index_comment_...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_comment_ptr`

```
        std::shared_ptr<std::string> index_name_ptr = std::make_shared<std::string>("index_name");
        std::shared_ptr<std::string> index_comment_...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;
import :infinity;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_key`

```
        std::string table_key;
        std::string index_key;
        txn->GetTableIndexMeta(*db_name, "renametable", "index_name", db_meta, table_met...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_key1`

```
        std::string table_key1;
        std::string index_key1;
        txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), Transaction...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_name`

```
        ConflictType conflict_type_{ConflictType::kError};
        std::shared_ptr<std::string> index_name_ptr = std::make_shared<std::string>("index_...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_name_ptr`

```
        ConflictType conflict_type_{ConflictType::kError};
        std::shared_ptr<std::string> index_name_ptr = std::make_shared<std::string>("index_...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `indexes`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize indexes"), TransactionType::kOptimizeIndex);
        Status st...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.checkpoint_internal;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.checkpoint_internal;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `input_block`

```
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataB...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `int64_t`

```
        {
            int64_t num = 1;
            default_value1->integer_value_ = num;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `integer_value_`

```
            int64_t num = 1;
            default_value1->integer_value_ = num;
        }
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `LastCheckpointTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `LiteralType`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
        auto default_value1 = std...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `MakeInt`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        Status status = txn->Append(*db_...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `MakeVarchar`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        Status status = txn->Append(*db_...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `make_column`

```
        auto input_block = std::make_shared<DataBlock>();
        auto make_column = [&](const Value &v) {
            auto col = ColumnVector::Make(s...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `make_input_block`

```
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
        auto input_block = std::make_shared<DataB...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `make_shared`

```
TEST_P(TestTxnCheckpointInternalTest, test_checkpoint0) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto co...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `make_unique`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `malloc`

```
            size_t str_len = strlen(str);
            default_value2->str_value_ = (char *)malloc(str_len + 1);
            strncpy(default_value2->st...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnCheckpointInternalTest,
                         ::testing::Values(TestTxnCheckpointInternalTest::NEW_CONFIG_PATH, Tes...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnCheckpointInternalTest,
                         ::testing::Values(TestTxnCheckpointInternalTest::NEW_CONFIG_PATH, Tes...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `NewCatalog`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnCheckpointInternalTest : public NewReplayTest {
public:
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `new_table_name`

```

    auto renametable = [&](const std::string &new_table_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("renametable"...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `new_txn_mgr`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `nullptr`

```
        auto check_segment = [&](SegmentMeta &segment_meta) {
            std::vector<BlockID> *block_ids_ptr = nullptr;
            std::tie(block_id...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `num`

```
        {
            int64_t num = 1;
            default_value1->integer_value_ = num;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## O

### `OptimizeAllIndexes`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize indexes"), TransactionType::kOptimizeIndex);
        Status status =...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `optimize`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("optimize indexes"), TransactionType::kOptimizeIndex);
        Status st...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `public`

```

class TestTxnCheckpointInternalTest : public NewReplayTest {
public:
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## R

### `RemoteConnect`

```
        RestartTxnMgr();
        auto infinity = Infinity::RemoteConnect();

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `RenameTable`

```
    auto renametable = [&](const std::string &new_table_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("renametable")...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `RestartTxnMgr`

```

    RestartTxnMgr();

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `renametable`

```

    auto renametable = [&](const std::string &new_table_name) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("renametable"...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `replay_test`

```

import :ut.replay_test;
import :ut.base_test;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `row_count`

```

            size_t row_count = 0;
            std::tie(row_count, status) = block_meta.GetRowCnt1();
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `SegmentID`

```
        {
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `SegmentMeta`

```

        auto check_segment = [&](SegmentMeta &segment_meta) {
            std::vector<BlockID> *block_ids_ptr = nullptr;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Create...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `scan`

```
    auto check_table = [&] {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        Status ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `segment_id`

```
        {
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `segment_ids`

```
        {
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `segment_ids_ptr`

```
        {
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `shared_ptr`

```
TEST_P(TestTxnCheckpointInternalTest, test_checkpoint0) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto co...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `size_t`

```
    }
    size_t block_row_cnt = 8192;
    auto make_input_block = [&](const Value &v1, const Value &v2) {
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `status1`

```
            status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
            auto [segment_ids, status1] = table_...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `std`

```
TEST_P(TestTxnCheckpointInternalTest, test_checkpoint0) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto co...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `str_len`

```
            const char *str = "abcdefghijklmnopqrstuvwxyz";
            size_t str_len = strlen(str);
            default_value2->str_value_ = (char *...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `str_value_`

```
            size_t str_len = strlen(str);
            default_value2->str_value_ = (char *)malloc(str_len + 1);
            strncpy(default_value2->st...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `string`

```
TEST_P(TestTxnCheckpointInternalTest, test_checkpoint0) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto co...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `strlen`

```
            const char *str = "abcdefghijklmnopqrstuvwxyz";
            size_t str_len = strlen(str);
            default_value2->str_value_ = (char *...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `strncpy`

```
            default_value2->str_value_ = (char *)malloc(str_len + 1);
            strncpy(default_value2->str_value_, str, str_len + 1);
        }
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnCheckpointInternalTest, test_checkpoint0) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `TableIndexMeta`

```
        status = txn->GetTableMeta(*db_name, "renametable", db_meta, table_meta, create_timestamp);
        std::shared_ptr<TableIndexMeta> table_inde...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `TestTxnCheckpointInternalTest`

```

class TestTxnCheckpointInternalTest : public NewReplayTest {
public:
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCheckpointInternalTest,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `TransactionType`

```
    {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        status = txn->GetTableMeta(*db_name, *table_name, db_met...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table_index_meta1`

```

        std::shared_ptr<TableIndexMeta> table_index_meta1;
        std::string table_key1;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table_key`

```
        std::shared_ptr<TableIndexMeta> table_index_meta;
        std::string table_key;
        std::string index_key;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table_key1`

```
        std::shared_ptr<TableIndexMeta> table_index_meta1;
        std::string table_key1;
        std::string index_key1;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table_meta1`

```
        std::shared_ptr<DBMeta> db_meta1;
        std::shared_ptr<TableMeta> table_meta1;
        TxnTimeStamp db_create_ts1;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `test_checkpoint0`

```

TEST_P(TestTxnCheckpointInternalTest, test_checkpoint0) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `test_checkpoint2`

```

TEST_P(TestTxnCheckpointInternalTest, test_checkpoint2) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `test_checkpoint5`

```

TEST_P(TestTxnCheckpointInternalTest, test_checkpoint5) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `testing`

```
                         TestTxnCheckpointInternalTest,
                         ::testing::Values(TestTxnCheckpointInternalTest::NEW_CONFIG_PATH, Tes...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `tie`

```
            size_t row_count = 0;
            std::tie(row_count, status) = block_meta.GetRowCnt1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `txn1`

```
    {
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        auto *txn = new_txn_mgr-...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `u32`

```

                for (u32 i = 0; i < row_count; ++i) {
                    EXPECT_EQ(col1.GetValueByIndex(i), v);
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnCheckpointInternalTest,
                         ::testing::Values(TestTxnCheckpointInternalTest::NEW_CONFIG_PATH, Tes...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Values`

```
                         TestTxnCheckpointInternalTest,
                         ::testing::Values(TestTxnCheckpointInternalTest::NEW_CONFIG_PATH, Tes...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `wal_manager_`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
        Status status = txn->...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_internal_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
