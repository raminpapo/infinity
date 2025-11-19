# Keywords Index: cleanup_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/cleanup_ut.cpp`
**Total Keywords:** 346

---


## A

### `ABCabc`

```
                                                        "ABaCbc"
                                                        /*,"ABCabc"*/};
    std::unor...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ABaCbc`

```
                                                        "ABabCc",
                                                        "ABaCbc"
                   ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ABabCc`

```
                                                        "ABabcC",
                                                        "ABabCc",
                  ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ABabcC`

```
                                                        // "AaBCbc",
                                                        "ABabcC",
               ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ASSERT_EQ`

```
            ASSERT_NE(mem_index, nullptr);
            ASSERT_EQ(mem_index->GetSecondaryIndex(), nullptr);

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ASSERT_NE`

```
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            ASSERT_NE(mem_index, nullptr);
            ASSERT_EQ(m...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `AaBCbc`

```
                                                        // "AaBbCc",
                                                        // "AaBCbc",
            ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `AaBbCc`

```
                                                        // "AaBbcC",
                                                        // "AaBbCc",
            ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `AaBbcC`

```
                                                        // "AabBCc",
                                                        // "AaBbcC",
            ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `AabBCc`

```
                                                        // "AabBcC",
                                                        // "AabBCc",
            ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `AabBcC`

```
                                                        // "AabcBC",
                                                        // "AabBcC",
            ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `AabcBC`

```
                                                        "aABCbc",
                                                        // "AabcBC",
               ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `AddColumns`

```
    auto other = [&, this] {
        status = txn_other_->AddColumns(*db_name_, *table_name_, std::vector<std::shared_ptr<ColumnDef>>{column_def3});
 ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Append`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            auto input_block_ptr = ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `add`

```

TEST_P(TestTxnCleanup, cleanup_and_add_columns) {
    LOG_INFO("Checking cleanup & add columns...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `append`

```
            {
                auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(fmt::format("append {}", i)), TransactionType::kAppend)...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `array`

```
    NewTxn *txn_other_{};
    static constexpr std::array<std::string, 12> plans_{/*"abcABC",*/
                                                      ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `auto`

```

        auto cleanup_begin = [this] {
            {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnCleanup : public BaseTestParamStr {
protected:
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `BeginTxn`

```
                auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
                auto *txn = new_txn_mgr_->BeginTxn(std::make...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `BlockID`

```
            {
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::tie(block_ids_ptr, status) = segment_meta.GetBlockID...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `BlockMeta`

```
                BlockID block_id = block_ids_ptr->back();
                BlockMeta block_meta(block_id, segment_meta);
                size_t block_r...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `BufferObj`

```

            BufferObj *buffer_obj = nullptr;
            status = chunk_index_meta.GetIndexBuffer(buffer_obj);
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `back`

```

            SegmentID segment_id = segment_ids_ptr->back();

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `base_row_id_`

```
                EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt);
                EXPECT_EQ(chunk_info->base_row_id_, RowID(0, 0));
            }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :status;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `block_id`

```
            {
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::tie(block_ids_ptr, status) = segment_meta.GetBlockID...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `block_ids_ptr`

```
            {
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::tie(block_ids_ptr, status) = segment_meta.GetBlockID...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :mem_index;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `block_row_cnt`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("check"), TransactionType::kRead);
            size_t block_row_cnt = 2;
...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `bool`

```
    void PreTest() {
        if (static_cast<bool>(pre_fucntion_)) {
            pre_fucntion_();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `buffer_obj`

```
import :chunk_index_meta;
import :buffer_obj;
import :secondary_index_in_mem;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Checking`

```
TEST_P(TestTxnCleanup, cleanup_with_drop_db) {
    LOG_INFO("Checking cleanup & drop db...");
    Status status;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Checkpoint`

```
                auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
                auto *txn = new_txn_mgr_->BeginTxn(std::make...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ChunkID`

```
            {
                auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ChunkIndexMeta`

```
            ChunkID chunk_id = 2;
            ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
            {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
            {
                ChunkIndexMetaInfo *chunk_info = nullptr;
                auto status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Cleanup`

```

class TestTxnCleanup : public BaseTestParamStr {
protected:
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ColumnDef`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ColumnVector`

```
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const Value &v) {
            auto col = ColumnVector::Make(column_def->type())...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `CommitTxn`

```
                EXPECT_TRUE(status.ok());
                status = new_txn_mgr_->CommitTxn(txn);
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Compact`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
            auto status...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Conflict`

```

    void TestNoConflict() {
        LOG_INFO("a = cleanup_begin, b = cleanup, c = cleanup_commit");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ConflictType`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
            auto status = txn->Dro...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ConstantExpr`

```
    Status status;
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ConstraintType`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `CreateDB`

```

        CreateDB();
        CreateTable();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn->Creat...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `CreateIndex`

```
        CreateTable();
        CreateIndex();

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `CreateTable`

```
        CreateDB();
        CreateTable();
        CreateIndex();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `char`

```
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `check`

```
                auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
                auto *txn = new_txn_mgr_->BeginTxn(std::make...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `checkpoint`

```
                auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
                auto *txn = new_txn_mgr_->BeginTxn(std::make...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `chunk_id`

```
            {
                auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `chunk_ids`

```
            {
                auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :buffer_obj;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `chunk_info`

```
            {
                ChunkIndexMetaInfo *chunk_info = nullptr;
                auto status = chunk_index_meta.GetChunkInfo(chunk_info);
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `class`

```

class TestTxnCleanup : public BaseTestParamStr {
protected:
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `clean`

```

module infinity_core:ut.cleanup;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup`

```

module infinity_core:ut.cleanup;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_add_columns`

```

TEST_P(TestTxnCleanup, cleanup_and_add_columns) {
    LOG_INFO("Checking cleanup & add columns...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_append`

```

TEST_P(TestTxnCleanup, cleanup_and_append) {
    LOG_INFO("Checking cleanup & append...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_compact`

```

TEST_P(TestTxnCleanup, cleanup_and_compact) {
    LOG_INFO("Checking cleanup & compact...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_delete`

```

TEST_P(TestTxnCleanup, cleanup_and_delete) {
    LOG_INFO("Checking cleanup & delete...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_drop_columns`

```

TEST_P(TestTxnCleanup, cleanup_and_drop_columns) {
    LOG_INFO("Checking cleanup & drop columns...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_drop_index`

```

TEST_P(TestTxnCleanup, cleanup_and_drop_index) {
    LOG_INFO("Checking cleanup & drop index...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_drop_table`

```

TEST_P(TestTxnCleanup, cleanup_and_drop_table) {
    LOG_INFO("Checking cleanup & drop table...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_dump_index`

```

TEST_P(TestTxnCleanup, cleanup_and_dump_index) {
    LOG_INFO("Checking cleanup & dump index...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_optimize_index`

```

TEST_P(TestTxnCleanup, cleanup_and_optimize_index) {
    LOG_INFO("Checking cleanup & optimize index...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_rename_table`

```

TEST_P(TestTxnCleanup, cleanup_and_rename_table) {
    LOG_INFO("Checking cleanup & rename table...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_and_update`

```

TEST_P(TestTxnCleanup, cleanup_and_update) {
    LOG_INFO("Checking cleanup & update...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_begin`

```

        auto cleanup_begin = [this] {
            {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_commit`

```
        };
        auto cleanup_commit = [this] {
            Status status = new_txn_mgr_->CommitTxn(txn_clean_);
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `cleanup_with_drop_db`

```

TEST_P(TestTxnCleanup, cleanup_with_drop_db) {
    LOG_INFO("Checking cleanup & drop db...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `col`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `col1`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `col2`

```
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `col3`

```
    auto column_def3 =
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::set<ConstraintType>(), d...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `column_def1_`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `column_def2_`

```
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `column_def3`

```
    default_varchar->str_value_ = strdup("");
    auto column_def3 =
        std::make_shared<ColumnDef>(2, std::make_shared<DataType>(LogicalType::kV...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `column_defs`

```

            std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs;
            std::tie(column_defs, status) = table_meta->GetColumnDe...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `columns`

```

TEST_P(TestTxnCleanup, cleanup_and_add_columns) {
    LOG_INFO("Checking cleanup & add columns...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `compact`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
            auto status...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `const`

```
import internal_types;
import constant_expr;
import embedding_info;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `constant_expr`

```
import internal_types;
import constant_expr;
import embedding_info;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `constexpr`

```
    NewTxn *txn_other_{};
    static constexpr std::array<std::string, 12> plans_{/*"abcABC",*/
                                                      ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `create`

```
    void CreateDB() {
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `create_index_ts`

```
            std::string index_id;
            TxnTimeStamp create_index_ts;
            status = table_meta->GetIndexID(*index_name1_, index_key, inde...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `create_timestamp`

```
            std::shared_ptr<TableMeta> table_meta;
            TxnTimeStamp create_timestamp;
            Status status = txn->GetTableMeta(*db_name_,...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## D

### `DBMeta`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
            std::shared_ptr<DBMeta> d...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `DataBlock`

```
            auto input_block_ptr = MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), 1);
            std::vector<std...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `DataType`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Delete`

```
    LOG_INFO("Checking cleanup & delete...");
    auto other_begin = [this] { txn_other_ = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("delet...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `DropColumns`

```
    auto other = [&, this] {
        status = txn_other_->DropColumns(*db_name_, *table_name_, std::vector<std::string>({column_def2_->name()}));
    ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `DropDatabase`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
            auto status = txn->Dro...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `DropIndexByName`

```
    auto other = [&, this] {
        status = txn_other_->DropIndexByName(*db_name_, *table_name_, *index_name1_, ConflictType::kError);
        EXPEC...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `DropTable`

```
    Status status;
    auto other_begin = [this] { txn_other_ = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::k...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `DumpMemIndex`

```
            {
                auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDum...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `data_block`

```
import :index_secondary;
import :data_block;
import :column_vector;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `db1`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `db_create_ts`

```
            std::shared_ptr<DBMeta> db_meta;
            TxnTimeStamp db_create_ts;
            auto status = txn->GetDBMeta(*db_name_, db_meta, db_cr...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `db_meta`

```
import :logger;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `db_name_`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `default_varchar`

```
    Status status;
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `delete`

```

TEST_P(TestTxnCleanup, cleanup_and_delete) {
    LOG_INFO("Checking cleanup & delete...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `drop`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
            auto status ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `dump`

```
            {
                auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDum...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
            EXPECT_TRUE(status.ok());
            EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({2}));

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            auto status = txn->GetDBMeta(*db_name_, db_meta, db_create_ts);
            EXPECT_FALSE(status.ok());
            status = new_txn_mgr_->...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `EXPECT_NE`

```
            for (const auto &column_def : *column_defs) {
                EXPECT_NE(column_def->id(), 1);
            }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
                auto status = txn->Checkpoint(wal_manager->LastCheckpointTS(), false);
                EXPECT_TRUE(status.ok());
                statu...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `else`

```
                LOG_WARN("Conflict checkpoint, ignore");
            } else {
                auto status = txn->Checkpoint(wal_manager->LastCheckpoin...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `embedding_info`

```
import constant_expr;
import embedding_info;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `false`

```
                auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
                auto...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `file_name`

```
        index_name1_ = std::make_shared<std::string>("index1");
        index_def1_ = IndexSecondary::Make(index_name1_, std::make_shared<std::string>...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `fmt`

```
        for (const auto &plan : plans_) {
            LOG_INFO(fmt::format("---{}", plan));
            PreTest();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `format`

```
        for (const auto &plan : plans_) {
            LOG_INFO(fmt::format("---{}", plan));
            PreTest();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `func_char`

```
            PreTest();
            for (auto func_char : plan) {
                LOG_INFO(fmt::format("now running: {}", func_char));
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `function`

```

    void MappingFunction(const std::function<void()> &other_begin, const std::function<void()> &other, const std::function<void()> &other_commit) {
 ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `function_dictionary_`

```
    void MappingFunction(const std::function<void()> &other_begin, const std::function<void()> &other, const std::function<void()> &other_commit) {
  ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
                std::vector<BlockID> *block_ids_ptr = nullptr;
                std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetChunkIDs1`

```
            {
                auto [chunk_ids, status] = segment_index_meta.GetChunkIDs1();
                EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetChunkInfo`

```
                ChunkIndexMetaInfo *chunk_info = nullptr;
                auto status = chunk_index_meta.GetChunkInfo(chunk_info);
                EXP...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetColumnDefs`

```
            std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs;
            std::tie(column_defs, status) = table_meta->GetColumnDef...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetDBMeta`

```
            TxnTimeStamp db_create_ts;
            auto status = txn->GetDBMeta(*db_name_, db_meta, db_create_ts);
            EXPECT_FALSE(status.ok(...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetIndexBuffer`

```
            BufferObj *buffer_obj = nullptr;
            status = chunk_index_meta.GetIndexBuffer(buffer_obj);
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetIndexID`

```
            TxnTimeStamp create_index_ts;
            status = table_meta->GetIndexID(*index_name1_, index_key, index_id, create_index_ts);
          ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetMemIndex`

```

            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            ASSERT_NE(mem_index, nullptr);
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetRowCnt1`

```
                size_t segment_row_cnt = 0;
                std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
                EXPECT_EQ(s...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetSecondaryIndex`

```
            ASSERT_NE(mem_index, nullptr);
            ASSERT_EQ(mem_index->GetSecondaryIndex(), nullptr);

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
         ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetTableIndexMeta`

```
            auto status =
                txn->GetTableIndexMeta(*db_name_, *table_name_, *index_name1_, db_meta, table_meta, table_index_meta, &table...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `GetTableMeta`

```
            TxnTimeStamp create_timestamp;
            Status status = txn->GetTableMeta(*db_name_, *table_name_, db_meta, table_meta, create_timestam...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `get`

```
        { // check drop db
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("get db"), TransactionType::kRead);
          ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## H

### `has_column`

```

            bool has_column = false;
            for (const auto &column_def : *column_defs) {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCleanup,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Import`

```
        {
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            auto input_bl...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `IndexBase`

```
    std::shared_ptr<std::string> index_name1_;
    std::shared_ptr<IndexBase> index_def1_;
    NewTxn *txn_clean_{};
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `IndexSecondary`

```
        index_name1_ = std::make_shared<std::string>("index1");
        index_def1_ = IndexSecondary::Make(index_name1_, std::make_shared<std::string>...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `InfinityContext`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr_ = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Initialize`

```
            auto col = ColumnVector::Make(column_def->type());
            col->Initialize();
            for (size_t i = 0; i < row_cnt; ++i) {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `InsertVector`

```
            auto col1 = make_column(column_def1_, v1);
            input_block->InsertVector(col1, 0);
        }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `ignore`

```
            if (txn == nullptr) {
                LOG_WARN("Conflict checkpoint, ignore");
            } else {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :status;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `index`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `index1`

```

        index_name1_ = std::make_shared<std::string>("index1");
        index_def1_ = IndexSecondary::Make(index_name1_, std::make_shared<std::string...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `index_def1_`

```
        index_name1_ = std::make_shared<std::string>("index1");
        index_def1_ = IndexSecondary::Make(index_name1_, std::make_shared<std::string>...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `index_id`

```
            std::string index_key;
            std::string index_id;
            TxnTimeStamp create_index_ts;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `index_key`

```

            std::string index_key;
            std::string index_id;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `index_name1_`

```

        index_name1_ = std::make_shared<std::string>("index1");
        index_def1_ = IndexSecondary::Make(index_name1_, std::make_shared<std::string...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :data_block;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.cleanup;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.cleanup;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `input_block`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            auto input_block_ptr = ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `input_block_ptr`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            auto input_block_ptr = ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `input_blocks`

```
            auto input_block_ptr = MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), 1);
            std::vector<std...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `instance`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr_ = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;
import constant_expr;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import constant_expr;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `LOG_INFO`

```
    void TestNoConflict() {
        LOG_INFO("a = cleanup_begin, b = cleanup, c = cleanup_commit");
        LOG_INFO("A = other_begin, B = other, C = ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `LOG_WARN`

```
            if (txn == nullptr) {
                LOG_WARN("Conflict checkpoint, ignore");
            } else {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `LastCheckpointTS`

```
                auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
                auto...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `LiteralType`

```
    Status status;
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `LogicalType`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `logger`

```
import :new_txn;
import :logger;
import :db_meta;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## M

### `Make`

```
        table_name_ = std::make_shared<std::string>("tb1");
        table_def_ = TableDef::Make(db_name_, table_name_, std::make_shared<std::string>()...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `MakeInputBlock`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            auto input_block_ptr = ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `MakeInt`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            auto input_block_ptr = ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `MakeVarchar`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            auto input_block_ptr = ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `MappingFunction`

```

    void MappingFunction(const std::function<void()> &other_begin, const std::function<void()> &other, const std::function<void()> &other_commit) {
 ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `MemIndex`

```
            {
                auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>(fmt::format("dump index {}", i)), TransactionType::kDum...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `make_column`

```
    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<Colum...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `make_shared`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `make_unique`

```
                auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
                auto *txn = new_txn_mgr_->BeginTxn(std::make...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `mem_index`

```
import :block_meta;
import :mem_index;
import :table_index_meta;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `move`

```
        auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        Status status = txn-...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnCleanup,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnCleanup,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `NewTxn`

```
protected:
    NewTxnManager *new_txn_mgr_{};

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `NewTxnManager`

```
protected:
    NewTxnManager *new_txn_mgr_{};

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `new_table_name`

```
    Status status;
    auto new_table_name = std::make_shared<std::string>("tb2");

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `new_txn_mgr_`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr_ = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `now`

```
            for (auto func_char : plan) {
                LOG_INFO(fmt::format("now running: {}", func_char));
                function_dictionary_[fu...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `nullptr`

```
    void TearDown() override {
        new_txn_mgr_ = nullptr;
        BaseTestParamStr::TearDown();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## O

### `OptimizeIndex`

```
    auto other_begin = [this] {
        txn_other_ = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("optimize index"), TransactionType::kOptimiz...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `optimize`

```

TEST_P(TestTxnCleanup, cleanup_and_optimize_index) {
    LOG_INFO("Checking cleanup & optimize index...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `other`

```

    void MappingFunction(const std::function<void()> &other_begin, const std::function<void()> &other, const std::function<void()> &other_commit) {
 ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `other_begin`

```

    void MappingFunction(const std::function<void()> &other_begin, const std::function<void()> &other, const std::function<void()> &other_commit) {
 ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `other_commit`

```

    void MappingFunction(const std::function<void()> &other_begin, const std::function<void()> &other, const std::function<void()> &other_commit) {
 ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## P

### `PostTest`

```
            }
            PostTest();
        }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `PreTest`

```
            LOG_INFO(fmt::format("---{}", plan));
            PreTest();
            for (auto func_char : plan) {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `plan`

```
        LOG_INFO("A = other_begin, B = other, C = other_commit");
        for (const auto &plan : plans_) {
            LOG_INFO(fmt::format("---{}", ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `plans_`

```
        LOG_INFO("A = other_begin, B = other, C = other_commit");
        for (const auto &plan : plans_) {
            LOG_INFO(fmt::format("---{}", ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `pre_fucntion_`

```
    void PreTest() {
        if (static_cast<bool>(pre_fucntion_)) {
            pre_fucntion_();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `protected`

```
class TestTxnCleanup : public BaseTestParamStr {
protected:
    void SetUp() override {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `public`

```

class TestTxnCleanup : public BaseTestParamStr {
protected:
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `push_back`

```
        std::vector<RowID> row_ids;
        row_ids.push_back(RowID(2, 0));
        auto status = txn_other_->Delete(*db_name_, *table_name_, row_ids)...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## R

### `RenameTable`

```

    auto other_begin = [this] { txn_other_ = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("rename table"), TransactionType::kRenameTable); };...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `RowID`

```
                EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt);
                EXPECT_EQ(chunk_info->base_row_id_, RowID(0, 0));
            }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `rename`

```

TEST_P(TestTxnCleanup, cleanup_and_rename_table) {
    LOG_INFO("Checking cleanup & rename table...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `return`

```
            pre_fucntion_();
            return;
        }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `row_cnt`

```

    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<Colu...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `row_cnt_`

```
                EXPECT_TRUE(status.ok());
                EXPECT_EQ(chunk_info->row_cnt_, block_row_cnt);
                EXPECT_EQ(chunk_info->base_r...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `row_ids`

```
    auto other = [&, this] {
        std::vector<RowID> row_ids;
        row_ids.push_back(RowID(2, 0));
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `running`

```
            for (auto func_char : plan) {
                LOG_INFO(fmt::format("now running: {}", func_char));
                function_dictionary_[fu...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `SegmentID`

```

            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `SegmentIndexMeta`

```
            SegmentID segment_id = 0;
            SegmentIndexMeta segment_index_meta(segment_id, *table_index_meta);

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `SegmentMeta`

```

            SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Status`

```
        auto cleanup = [this] {
            Status status = txn_clean_->Cleanup();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_obj;
import :secondary_index_in_mem;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `segment`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `segment_id`

```

            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `segment_ids`

```

            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `segment_ids_ptr`

```

            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `segment_row_cnt`

```
            {
                size_t segment_row_cnt = 0;
                std::tie(segment_row_cnt, status) = segment_meta.GetRowCnt1();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `set`

```
        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType:...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `shared_ptr`

```
            auto input_block_ptr = MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopqrstuvwxyz"), 1);
            std::vector<std...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `size_t`

```

    std::shared_ptr<DataBlock> MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
        auto make_column = [&](std::shared_ptr<Colu...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `static`

```
    void PreTest() {
        if (static_cast<bool>(pre_fucntion_)) {
            pre_fucntion_();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `static_cast`

```
    void PreTest() {
        if (static_cast<bool>(pre_fucntion_)) {
            pre_fucntion_();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `status`

```
import :ut.base_test;
import :status;
import :new_catalog;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `std`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `storage`

```
        BaseTestParamStr::SetUp();
        new_txn_mgr_ = InfinityContext::instance().storage()->new_txn_manager();

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `string`

```

        db_name_ = std::make_shared<std::string>("db1");
        column_def1_ = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnCleanup, cleanup_with_drop_db) {
    LOG_INFO("Checking cleanup & drop db...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TableDef`

```
        table_name_ = std::make_shared<std::string>("tb1");
        table_def_ = TableDef::Make(db_name_, table_name_, std::make_shared<std::string>()...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TableIndexMeta`

```
            std::shared_ptr<TableMeta> table_meta;
            std::shared_ptr<TableIndexMeta> table_index_meta;
            std::string table_key;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TableMeta`

```
            std::shared_ptr<DBMeta> db_meta;
            std::shared_ptr<TableMeta> table_meta;
            TxnTimeStamp create_timestamp;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        new_txn_mgr_ = nullptr;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TestNoConflict`

```

    void TestNoConflict() {
        LOG_INFO("a = cleanup_begin, b = cleanup, c = cleanup_commit");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TestTxnCleanup`

```

class TestTxnCleanup : public BaseTestParamStr {
protected:
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCleanup,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TransactionType`

```
                auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
                auto *txn = new_txn_mgr_->BeginTxn(std::make...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `TxnTimeStamp`

```
            std::shared_ptr<DBMeta> db_meta;
            TxnTimeStamp db_create_ts;
            auto status = txn->GetDBMeta(*db_name_, db_meta, db_cr...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :index_base;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `table_def_`

```
        table_name_ = std::make_shared<std::string>("tb1");
        table_def_ = TableDef::Make(db_name_, table_name_, std::make_shared<std::string>()...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `table_index_meta`

```
import :mem_index;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `table_key`

```
            std::shared_ptr<TableMeta> table_meta;
            std::string table_key;
            TxnTimeStamp create_timestamp;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `table_name_`

```
        column_def2_ = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `tb1`

```
        column_def2_ = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `tb2`

```
    Status status;
    auto new_table_name = std::make_shared<std::string>("tb2");

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `testing`

```
                         TestTxnCleanup,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `tie`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
         ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `true`

```
                if (column_def->id() == 2) {
                    has_column = true;
                }
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `txn_clean_`

```
            }
            txn_clean_ = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("cleanup"), TransactionType::kCleanup);
        };
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `txn_compact`

```
        {
            auto *txn_compact = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("compact"), TransactionType::kCompact);
            aut...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `txn_other_`

```
    NewTxn *txn_clean_{};
    NewTxn *txn_other_{};
    static constexpr std::array<std::string, 12> plans_{/*"abcABC",*/
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :table_def;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Update`

```
    LOG_INFO("Checking cleanup & update...");
    auto other_begin = [this] { txn_other_ = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("updat...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `unordered_map`

```
                                                        /*,"ABCabc"*/};
    std::unordered_map<char, std::function<void()>> function_dictionary_;
    ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `update`

```

TEST_P(TestTxnCleanup, cleanup_and_update) {
    LOG_INFO("Checking cleanup & update...");
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## V

### `Value`

```
            auto *txn = new_txn_mgr_->BeginTxn(std::make_unique<std::string>("import"), TransactionType::kImport);
            auto input_block_ptr = ...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Values`

```
                         TestTxnCleanup,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `validity_function_`

```
    void PostTest() {
        validity_function_();
        {
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :new_txn;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `wal_manager`

```
            {
                auto *wal_manager = InfinityContext::instance().storage()->wal_manager();
                auto *txn = new_txn_mgr_->Begi...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](cleanup_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
