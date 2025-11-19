# Keywords Index: wal_replay_ut.cpp

**Source:** `src/unit_test/storage/wal/wal_replay_ut.cpp`
**Total Keywords:** 357

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Append`

```
        {
            auto *txn5 = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
            std::shared...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < row_count; ++i) {
                input_block->AppendValue(0, Value::MakeTinyInt(5));
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `add`

```

        for (u64 i = 0; i < test_segment_n; ++i) { // add 2 segments
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `append_to_col`

```
            auto input_block = std::make_shared<DataBlock>();
            auto append_to_col = [&](ColumnVector &col, Value v1) {
                for ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `auto`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDa...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class WalReplayTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `BeginTxn`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDa...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `BlockID`

```
            auto check_segment = [&](SegmentMeta &segment_meta) {
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `BlockMeta`

```

            auto check_block = [&](BlockMeta &block_meta) {
                Value v1 = Value::MakeTinyInt(5);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `BufferManager`

```
        NewTxnManager *txn_mgr = storage->new_txn_manager();
        // BufferManager *buffer_manager = storage->buffer_manager();

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `background_process`

```
import :bg_task;
import :background_process;
import :default_values;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `base_table_ref`

```
import :default_values;
import :base_table_ref;
import :compaction_process;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :storage;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `bg_task`

```
import :index_full_text;
import :bg_task;
import :background_process;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `big_int_col`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kBigInt)),...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `block`

```
import :table_def;
import :data_block;
import :value;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `block_id`

```
            auto check_segment = [&](SegmentMeta &segment_meta) {
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `block_ids_ptr`

```
            auto check_segment = [&](SegmentMeta &segment_meta) {
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `block_info`

```
            {
                auto [block_info, status] = txn->GetBlockInfo("default_db", "tbl1", 2, 0);
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `block_row_cnt`

```

        u32 block_row_cnt = 8192;
        auto make_input_block = [&] {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `block_row_count`

```

                size_t block_row_count = 0;
                std::tie(block_row_count, status) = block_meta.GetRowCnt1();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `buffer_manager`

```
import :value;
import :buffer_manager;
import :wal_entry;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `CREATE`

```

        // CREATE TABLE test_annivfflat (col1 embedding(float,128));
        {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Checkpoint`

```
        {
            auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `CleanupDbDirs`

```
    void SetUp() override {
        CleanupDbDirs();
        tree_cmd = "tree ";
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ColumnDef`

```

    std::vector<std::shared_ptr<ColumnDef>> columns;
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ColumnID`

```

                auto check_column = [&](ColumnID column_id, const Value &v) {
                    ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ColumnMeta`

```
                auto check_column = [&](ColumnID column_id, const Value &v) {
                    ColumnMeta column_meta(column_id, block_meta);
     ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ColumnVector`

```
                    ColumnMeta column_meta(column_id, block_meta);
                    ColumnVector col1;
                    status =
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ColumnVectorMode`

```
                    status =
                        NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVec...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `CommitTxn`

```
            txn->CreateDatabase("db1", ConflictType::kIgnore, std::make_shared<std::string>());
            txn_mgr->CommitTxn(txn);
        }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Compact`

```
            // add compact
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
           ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDatabase("db...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ConstraintType`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `CreateDatabase`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDatabase("db...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `CreateIndex`

```
        }
        // CreateIndex
        {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `CreateTable`

```
                                                       columns);
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create table...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `c_str`

```
    void TearDown() override {
        // system(tree_cmd.c_str());
        //        RemoveDbDirs();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `cases`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `check`

```
        {
            auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `check_block`

```

            auto check_block = [&](BlockMeta &block_meta) {
                Value v1 = Value::MakeTinyInt(5);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `check_column`

```

                auto check_column = [&](ColumnID column_id, const Value &v) {
                    ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `check_segment`

```

            auto check_segment = [&](SegmentMeta &segment_meta) {
                std::vector<BlockID> *block_ids_ptr = nullptr;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `check_table`

```

        auto check_table = [&] {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `checkpoint`

```
        {
            auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `class`

```

class WalReplayTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `col`

```
import :status;
import :column_vector;
import :physical_import;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `col1`

```
                    ColumnMeta column_meta(column_id, block_meta);
                    ColumnVector col1;
                    status =
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `col2`

```
            {
                auto col2 = ColumnVector::Make(std::make_shared<DataType>(DataType(LogicalType::kBigInt)));
                col2->Initia...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `col3`

```
            {
                auto col3 = ColumnVector::Make(std::make_shared<DataType>(DataType(LogicalType::kDouble)));
                col3->Initia...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `column_def`

```
import knn_expr;
import column_def;
import statement_common;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `column_def_ptr`

```
            constraints.insert(ConstraintType::kNotNull);
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, s...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `column_id`

```
    {
        i64 column_id = 0;
        {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `column_types`

```
            // Prepare the input data block
            std::vector<std::shared_ptr<DataType>> column_types;
            column_types.emplace_back(std...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `column_vector`

```
import :status;
import :column_vector;
import :physical_import;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `columns`

```

    std::vector<std::shared_ptr<ColumnDef>> columns;
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `columns1`

```
        {
            std::vector<std::string> columns1{"col1"};
            std::vector<InitParameter *> parameters1;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `comment`

```
            std::shared_ptr<std::string> index_name = std::make_shared<std::string>("idx1");
            auto index_base_ivf = IndexIVF::Make(index_na...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `compact`

```
import :base_table_ref;
import :compaction_process;
import :txn_state;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `compaction_process`

```
import :base_table_ref;
import :compaction_process;
import :txn_state;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `compilation_config`

```
import data_type;
import compilation_config;
import embedding_type;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `config`

```
import data_type;
import compilation_config;
import embedding_type;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `config_path`

```
protected:
    static std::shared_ptr<std::string> config_path() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `conflict_type`

```
            const std::string &table_name = "test_annivfflat";
            ConflictType conflict_type = ConflictType::kError;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `const`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `constraints`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `create`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDa...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `create_timestamp`

```
            std::shared_ptr<TableMeta> table_meta;
            TxnTimeStamp create_timestamp;
            status = txn->GetTableMeta("default_db", "tb...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## D

### `DBMeta`

```

            std::shared_ptr<DBMeta> db_meta;
            std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `DataBlock`

```
            auto *txn5 = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
            std::shared_ptr<DataB...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `DataType`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt))...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Destroy`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `DropDatabase`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
            txn->DropDatabase("db1", Co...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `DropTable`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
            Status stat...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `data`

```
import :table_def;
import :data_block;
import :value;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :value;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import compilation_config;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `db1`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDatabase("db...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `db2`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDatabase("db...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `db3`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDatabase("db...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `db4`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDatabase("db...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `db5`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDatabase("db...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `db_meta`

```
import :table_meta;
import :db_meta;
import :new_catalog;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `db_name`

```

            const std::string &db_name = "default_db";
            const std::string &table_name = "test_annivfflat";
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `default_db`

```
        {
            auto tbl1_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `default_values`

```
import :background_process;
import :default_values;
import :base_table_ref;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `delete`

```
            for (auto *init_parameter : parameters1) {
                delete init_parameter;
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `dirty`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `double_col`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kDouble)),...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `drop`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
            txn->DropDatabase...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `EXPECT_NE`

```
                auto [table_info, status] = txn->GetTableInfo("default_db", "tbl1");
                EXPECT_NE(table_info, nullptr);
                E...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            Status status = txn2->Checkpoint(wal_manager->LastCheckpointTS(), false);
            EXPECT_TRUE(status.ok());
            status = txn_m...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Earlier`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `EmbeddingDataType`

```
                i64 column_id = 0;
                auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128);
         ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `EmbeddingInfo`

```
                i64 column_id = 0;
                auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, 128);
         ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ef_construction`

```
            parameters1.emplace_back(new InitParameter("m", "16"));
            parameters1.emplace_back(new InitParameter("ef_construction", "200"));...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `embedding`

```
import logical_type;
import embedding_info;
import extra_ddl_info;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import extra_ddl_info;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `embedding_type`

```
import compilation_config;
import embedding_type;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `emplace_back`

```
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt)), "tiny_int_col", constraints);
  ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `encode`

```
            parameters1.emplace_back(new InitParameter("metric", "l2"));
            parameters1.emplace_back(new InitParameter("encode", "plain"));
 ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `endif`

```
        infinity::GlobalResourceUsage::Init();
#endif
        std::shared_ptr<std::string> config_path = WalReplayTest::config_path();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `extra_ddl_info`

```
import embedding_info;
import extra_ddl_info;
import knn_expr;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## F

### `Finalize`

```
            }
            input_block->Finalize();
            EXPECT_EQ(input_block->Finalized(), true);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Finalized`

```
            input_block->Finalize();
            EXPECT_EQ(input_block->Finalized(), true);
            txn5->Append("default_db", "tbl4", input_block...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `f32`

```
            parameters1.emplace_back(new InitParameter("metric", "l2"));
            parameters1.emplace_back(new InitParameter("plain_storage_data_ty...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `false`

```
            auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status status = ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `first`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `float`

```

        // CREATE TABLE test_annivfflat (col1 embedding(float,128));
        {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetBlockInfo`

```
            {
                auto [block_info, status] = txn->GetBlockInfo("default_db", "tbl1", 2, 0);
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetColumnVector`

```
                    status =
                        NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVec...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetFullDataDir`

```
        tree_cmd = "tree ";
        tree_cmd += GetFullDataDir();
    }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetObjectCount`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetParam`

```
    static std::shared_ptr<std::string> config_path() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetRawMemoryCount`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
     ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetRowCnt1`

```
                size_t block_row_count = 0;
                std::tie(block_row_count, status) = block_meta.GetRowCnt1();
                EXPECT_TRUE(s...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
                std::vector<SegmentID> *segment_ids_ptr = nullptr;
                std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
 ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetSegmentInfo`

```
            {
                auto [segment_info, status] = txn->GetSegmentInfo("default_db", "tbl1", 2);
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetTableIndexInfo`

```
            auto txn = txn_mgr->BeginTxn(std::make_unique<std::string>("get index info"), TransactionType::kRead);
            auto [table_index_info,...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetTableInfo`

```
            {
                auto [table_info, status] = txn->GetTableInfo("default_db", "tbl1");
                EXPECT_NE(table_info, nullptr);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetTableMeta`

```
            TxnTimeStamp create_timestamp;
            status = txn->GetTableMeta("default_db", "tbl4", db_meta, table_meta, create_timestamp);
      ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GetValueByIndex`

```
                    for (u32 i = 0; i < block_row_count; ++i) {
                        EXPECT_EQ(col1.GetValueByIndex(i), v);
                    }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `get`

```
                    status =
                        NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVec...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `get_column_def`

```
                    status =
                        NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVec...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import internal_types;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## H

### `hnsw_index`

```

            std::shared_ptr<std::string> index_name = std::make_shared<std::string>("hnsw_index");
            auto index_base_hnsw =
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `hnsw_index_test_hnsw`

```
            auto index_base_hnsw =
                IndexHnsw::Make(index_name, std::make_shared<std::string>("test comment"), "hnsw_index_test_hnsw", ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
        CleanupDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         WalReplayTest,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Import`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            std::vector<std::s...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `IndexHnsw`

```
            auto index_base_hnsw =
                IndexHnsw::Make(index_name, std::make_shared<std::string>("test comment"), "hnsw_index_test_hnsw", ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `IndexIVF`

```
            std::shared_ptr<std::string> index_name = std::make_shared<std::string>("idx1");
            auto index_base_ivf = IndexIVF::Make(index_na...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `InfinityContext`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Init`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `InitParameter`

```
            std::vector<std::string> columns1{"col1"};
            std::vector<InitParameter *> parameters1;
            parameters1.emplace_back(new ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `InitPhase1`

```
        std::shared_ptr<std::string> config_path = WalReplayTest::config_path();
        infinity::InfinityContext::instance().InitPhase1(config_path)...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Initialize`

```
            };
            // Initialize input block
            {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `InsertVector`

```
                append_to_col(*col1, Value::MakeTinyInt(100));
                input_block->InsertVector(col1, 0);
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `i64`

```
    {
        i64 column_id = 0;
        {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `idx1`

```

            std::shared_ptr<std::string> index_name = std::make_shared<std::string>("idx1");
            auto index_base_ivf = IndexIVF::Make(index_n...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `idx1_tbl1`

```
            std::shared_ptr<std::string> index_name = std::make_shared<std::string>("idx1");
            auto index_base_ivf = IndexIVF::Make(index_na...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `ifdef`

```
        CleanupDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :storage;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `index`

```
import :physical_import;
import :index_base;
import :index_ivf;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `index_base`

```
import :physical_import;
import :index_base;
import :index_ivf;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `index_base_hnsw`

```
            std::shared_ptr<std::string> index_name = std::make_shared<std::string>("hnsw_index");
            auto index_base_hnsw =
                ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `index_base_ivf`

```
            std::shared_ptr<std::string> index_name = std::make_shared<std::string>("idx1");
            auto index_base_ivf = IndexIVF::Make(index_na...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `index_full_text`

```
import :index_hnsw;
import :index_full_text;
import :bg_task;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_ivf;
import :index_hnsw;
import :index_full_text;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `index_ivf`

```
import :index_base;
import :index_ivf;
import :index_hnsw;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `index_name`

```

            std::shared_ptr<std::string> index_name = std::make_shared<std::string>("idx1");
            auto index_base_ivf = IndexIVF::Make(index_n...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.wal_replay;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `infinity_context`

```
import :storage;
import :infinity_context;
import :table_def;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.wal_replay;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `infinity_exception`

```
import :wal_entry;
import :infinity_exception;
import :status;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `info`

```
import logical_type;
import embedding_info;
import extra_ddl_info;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `init_parameter`

```
            auto index_base_ivf = IndexIVF::Make(index_name, std::make_shared<std::string>("test comment"), "idx1_tbl1", columns1, parameters1);
     ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `input`

```
            auto *txn5 = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
            std::shared_ptr<DataB...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `input_block`

```
            auto *txn5 = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
            std::shared_ptr<DataB...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `input_blocks`

```
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            std::vector<std::shared_ptr<...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `insert`

```
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
            constraints.insert(ConstraintTy...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `instance`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `internal_types`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `knn_expr`

```
import extra_ddl_info;
import knn_expr;
import column_def;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `LastCheckpointTS`

```
            auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status status = ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `LogicalType`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt))...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `leave`

```
    {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import embedding_info;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## M

### `Make`

```
            for (size_t i = 0; i < row_count; ++i) {
                input_block->AppendValue(0, Value::MakeTinyInt(5));
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `MakeBigInt`

```
            for (size_t i = 0; i < row_count; ++i) {
                input_block->AppendValue(1, Value::MakeBigInt(1000));
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `MakeDouble`

```
            for (size_t i = 0; i < row_count; ++i) {
                input_block->AppendValue(2, Value::MakeDouble(0.1));
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `MakeTinyInt`

```
            for (size_t i = 0; i < row_count; ++i) {
                input_block->AppendValue(0, Value::MakeTinyInt(5));
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `make_input_block`

```
        u32 block_row_cnt = 8192;
        auto make_input_block = [&] {
            auto input_block = std::make_shared<DataBlock>();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `make_shared`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `make_unique`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDa...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `metric`

```
            std::vector<InitParameter *> parameters1;
            parameters1.emplace_back(new InitParameter("metric", "l2"));
            parameters1...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `move`

```
        // system(tree_cmd.c_str());
        //        RemoveDbDirs();
    }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
    static std::shared_ptr<std::string> config_path() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `NewCatalog`

```
                    status =
                        NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVec...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `NewTxnManager`

```
        Storage *storage = infinity::InfinityContext::instance().storage();
        NewTxnManager *txn_mgr = storage->new_txn_manager();
        WalMa...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `new`

```
import :txn_state;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `new_catalog`

```
import :db_meta;
import :new_catalog;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_txn;
import :new_txn_manager;
import :wal_manager;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `nullptr`

```
            auto check_segment = [&](SegmentMeta &segment_meta) {
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `override`

```

    void SetUp() override {
        CleanupDbDirs();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## P

### `Prepare`

```

            // Prepare the input data block
            std::vector<std::shared_ptr<DataType>> column_types;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `PrintAllKeyValue`

```

        txn_mgr->PrintAllKeyValue();

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `parameters1`

```
            std::vector<std::string> columns1{"col1"};
            std::vector<InitParameter *> parameters1;
            parameters1.emplace_back(new ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `physical_import`

```
import :column_vector;
import :physical_import;
import :index_base;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `plain`

```
            parameters1.emplace_back(new InitParameter("metric", "l2"));
            parameters1.emplace_back(new InitParameter("plain_storage_data_ty...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `plain_storage_data_type`

```
            parameters1.emplace_back(new InitParameter("metric", "l2"));
            parameters1.emplace_back(new InitParameter("plain_storage_data_ty...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `protected`

```
class WalReplayTest : public BaseTestParamStr {
protected:
    static std::shared_ptr<std::string> config_path() {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `public`

```

class WalReplayTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## R

### `RemoveDbDirs`

```
        // system(tree_cmd.c_str());
        //        RemoveDbDirs();
    }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Restart`

```
    }
    // Restart the db instance
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `return`

```
    static std::shared_ptr<std::string> config_path() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `row_count`

```
TEST_P(WalReplayTest, wal_replay_append) {
    size_t row_count = 2;
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `row_count_`

```
                EXPECT_TRUE(status.ok());
                EXPECT_EQ(segment_info->row_count_, 16384);
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `SegmentID`

```
            {
                std::vector<SegmentID> *segment_ids_ptr = nullptr;
                std::tie(segment_ids_ptr, status) = table_meta->GetSe...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `SegmentMeta`

```

            auto check_segment = [&](SegmentMeta &segment_meta) {
                std::vector<BlockID> *block_ids_ptr = nullptr;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override {
        CleanupDbDirs();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Status`

```
            auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status status = ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Storage`

```

        Storage *storage = infinity::InfinityContext::instance().storage();
        NewTxnManager *txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `scan`

```
        auto check_table = [&] {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
           ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `segment_count_`

```
                EXPECT_NE(table_info, nullptr);
                EXPECT_EQ(table_info->segment_count_, 1);
            }
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `segment_id`

```
            {
                std::vector<SegmentID> *segment_ids_ptr = nullptr;
                std::tie(segment_ids_ptr, status) = table_meta->GetSe...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `segment_ids_ptr`

```
            {
                std::vector<SegmentID> *segment_ids_ptr = nullptr;
                std::tie(segment_ids_ptr, status) = table_meta->GetSe...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `segment_info`

```
            {
                auto [segment_info, status] = txn->GetSegmentInfo("default_db", "tbl1", 2);
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `segment_meta`

```
import :wal_manager;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `segments`

```

        for (u64 i = 0; i < test_segment_n; ++i) { // add 2 segments
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("import"...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `set`

```
        {
            std::set<ConstraintType> constraints;
            constraints.insert(ConstraintType::kUnique);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    static std::shared_ptr<std::string> config_path() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `size_t`

```
TEST_P(WalReplayTest, wal_replay_append) {
    size_t row_count = 2;
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `statement_common`

```
import column_def;
import statement_common;
import data_type;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `static`

```
protected:
    static std::shared_ptr<std::string> config_path() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :column_vector;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `status1`

```
            auto txn = txn_mgr->BeginTxn(std::make_unique<std::string>("get index info"), TransactionType::kRead);
            auto [table_index_info,...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `status2`

```
            auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
            Status status2 =...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `std`

```
protected:
    static std::shared_ptr<std::string> config_path() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `storage`

```
import :ut.base_test;
import :storage;
import :infinity_context;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `string`

```
protected:
    static std::shared_ptr<std::string> config_path() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `system`

```
    void TearDown() override {
        // system(tree_cmd.c_str());
        //        RemoveDbDirs();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## T

### `TABLE`

```

        // CREATE TABLE test_annivfflat (col1 embedding(float,128));
        {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `TEST_F`

```

TEST_F(WalReplayTest, wal_replay_compact) {
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(std::string(test_data_path()...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `TEST_P`

```

TEST_P(WalReplayTest, wal_replay_database) {
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `TableDef`

```
        {
            auto tbl1_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `TableMeta`

```
            std::shared_ptr<DBMeta> db_meta;
            std::shared_ptr<TableMeta> table_meta;
            TxnTimeStamp create_timestamp;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        // system(tree_cmd.c_str());
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         WalReplayTest,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `TransactionType`

```
        {
            auto *txn = txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
            txn->CreateDa...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `TxnTimeStamp`

```
            std::shared_ptr<TableMeta> table_meta;
            TxnTimeStamp create_timestamp;
            status = txn->GetTableMeta("default_db", "tb...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `table`

```
import :infinity_context;
import :table_def;
import :data_block;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `table_def`

```
import :infinity_context;
import :table_def;
import :data_block;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `table_index_info`

```
            auto txn = txn_mgr->BeginTxn(std::make_unique<std::string>("get index info"), TransactionType::kRead);
            auto [table_index_info,...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `table_info`

```
            {
                auto [table_info, status] = txn->GetTableInfo("default_db", "tbl1");
                EXPECT_NE(table_info, nullptr);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :db_meta;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `table_name`

```
            const std::string &db_name = "default_db";
            const std::string &table_name = "test_annivfflat";
            ConflictType conflic...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl1`

```
        {
            auto tbl1_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl1_def`

```
        {
            auto tbl1_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl2`

```
        {
            auto tbl2_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl2_def`

```
        {
            auto tbl2_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl3`

```
        {
            auto tbl3_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl3_def`

```
        {
            auto tbl3_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl4`

```
        {
            auto tbl4_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl4_def`

```
        {
            auto tbl4_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl5`

```
        {
            auto tbl5_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tbl5_def`

```
        {
            auto tbl5_def = std::make_unique<TableDef>(std::make_shared<std::string>("default_db"),
                                        ...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `test_annivfflat`

```

        // CREATE TABLE test_annivfflat (col1 embedding(float,128));
        {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `test_close_ckp`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `test_close_ckp_vfs_off`

```
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_ckp.toml")
                   : std::make_share...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `test_data_path`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `test_hnsw`

```

        // CREATE TABLE test_hnsw (col1 embedding(float,128));
        {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `test_segment_n`

```
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_ckp.toml");
    u64 t...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `testing`

```
                         WalReplayTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tie`

```
                size_t block_row_count = 0;
                std::tie(block_row_count, status) = block_meta.GetRowCnt1();
                EXPECT_TRUE(s...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tiny_int_col`

```
            auto column_def_ptr =
                std::make_shared<ColumnDef>(column_id++, std::make_shared<DataType>(DataType(LogicalType::kTinyInt))...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `toml`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tree`

```
        CleanupDbDirs();
        tree_cmd = "tree ";
        tree_cmd += GetFullDataDir();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `tree_cmd`

```
        CleanupDbDirs();
        tree_cmd = "tree ";
        tree_cmd += GetFullDataDir();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `true`

```
            Status status = txn->DropDatabase("db4", ConflictType::kError);
            EXPECT_EQ(status.ok(), true);
            txn_mgr->CommitTxn(t...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `txn`

```
import :compaction_process;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `txn2`

```
        {
            auto *txn2 = txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
            Status...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `txn3`

```
                                                       columns);
            auto *txn3 = txn_mgr->BeginTxn(std::make_unique<std::string>("create tabl...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `txn4`

```
                                                       columns);
            auto *txn4 = txn_mgr->BeginTxn(std::make_unique<std::string>("create tabl...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `txn5`

```
        {
            auto *txn5 = txn_mgr->BeginTxn(std::make_unique<std::string>("insert table"), TransactionType::kAppend);
            std::shared...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `txn_mgr`

```
        Storage *storage = infinity::InfinityContext::instance().storage();
        NewTxnManager *txn_mgr = storage->new_txn_manager();
        WalMa...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `txn_state`

```
import :compaction_process;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `type`

```
import global_resource_usage;
import internal_types;
import logical_type;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## U

### `UnInit`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Cleanu...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `u32`

```

                    for (u32 i = 0; i < block_row_count; ++i) {
                        EXPECT_EQ(col1.GetValueByIndex(i), v);
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `u64`

```
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_ckp.toml");
    u64 t...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```
                         WalReplayTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Value`

```
                         WalReplayTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Values`

```
                         WalReplayTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CONFI...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `value`

```
import :data_block;
import :value;
import :buffer_manager;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `vector`

```
import :status;
import :column_vector;
import :physical_import;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `void`

```

    void SetUp() override {
        CleanupDbDirs();
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `WalManager`

```
        NewTxnManager *txn_mgr = storage->new_txn_manager();
        WalManager *wal_manager = storage->wal_manager();

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `WalReplayTest`

```

class WalReplayTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_entry`

```
import :buffer_manager;
import :wal_entry;
import :infinity_exception;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_manager`

```
import :new_txn_manager;
import :wal_manager;
import :segment_meta;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_replay`

```

module infinity_core:ut.wal_replay;

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_replay_append`

```

TEST_P(WalReplayTest, wal_replay_append) {
    size_t row_count = 2;
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_replay_compact`

```

TEST_F(WalReplayTest, wal_replay_compact) {
    std::shared_ptr<std::string> config_path = std::make_shared<std::string>(std::string(test_data_path()...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_replay_create_index_hnsw`

```

TEST_P(WalReplayTest, wal_replay_create_index_hnsw) {
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_replay_database`

```

TEST_P(WalReplayTest, wal_replay_database) {
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_replay_import`

```

TEST_P(WalReplayTest, wal_replay_import) {
    {
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `wal_replay_tables`

```

TEST_P(WalReplayTest, wal_replay_tables) {

```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](wal_replay_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
