# Keywords Index: repeat_replay_ut.cpp

**Source:** `src/unit_test/storage/wal/repeat_replay_ut.cpp`
**Total Keywords:** 263

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Append`

```

    auto TestAppend = [&]() {
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `AppendByPtr`

```
            int v1 = 1;
            column_vectors[0]->AppendByPtr(reinterpret_cast<const char *>(&v1));
        }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `AppendByStringView`

```
            std::string v2 = "v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2";
            column_vectors[1]->AppendByStringView(v2);
        }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `AppendValue`

```
                for (size_t i = 0; i < block_row_cnt; ++i) {
                    col->AppendValue(v);
                }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            *table_name,
            std::vector<std::shared_ptr<DataBlock>>{make_input_block(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopq...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `add`

```
        {
            //  manually add checkpoint
            std::shared_ptr<TxnTimeStamp> ckp_commit_ts = std::make_shared<TxnTimeStamp>(0);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `append`

```

TEST_P(RepeatReplayTest, append) {
    std::shared_ptr<std::string> config_path = RepeatReplayTest::close_ckp_config();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `auto`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class RepeatReplayTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `BeginTxn`

```
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `BlockMeta`

```
        for (BlockID block_id : *block_ids_ptr) {
            BlockMeta block_meta(block_id, segment_meta);

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `BufferManager`

```
    size_t block_row_cnt = 8192;
    auto TestImport = [&](NewTxnManager *new_txn_mgr, BufferManager *buffer_mgr) {
        auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `back`

```
import :bg_task;
import :background_process;
import :default_values;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `background_process`

```
import :bg_task;
import :background_process;
import :default_values;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `bg_task`

```
import :config;
import :bg_task;
import :background_process;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `block_id`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `block_row_cnt`

```
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {column_def1, column_def2});
    size_t block_row_cnt = 8192...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `buffer_manager`

```
import :value;
import :buffer_manager;
import :physical_import;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `buffer_mgr`

```
    size_t block_row_cnt = 8192;
    auto TestImport = [&](NewTxnManager *new_txn_mgr, BufferManager *buffer_mgr) {
        auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `CheckTable`

```

    auto CheckTable = [&](NewTxnManager *new_txn_mgr, size_t row_cnt) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Checkpoint`

```
            wal_manager_ = infinity::InfinityContext::instance().storage()->wal_manager();
            auto *txn = new_txn_mgr->BeginTxn(std::make_uni...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `CleanupDbDirs`

```

    void SetUp() override { CleanupDbDirs(); }

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `ColumnDef`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `ColumnID`

```

            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `ColumnMeta`

```
            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
             ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `ColumnVector`

```

        std::vector<std::shared_ptr<ColumnVector>> column_vectors;
        for (size_t i = 0; i < table_def->columns().size(); ++i) {
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `ColumnVectorMode`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `ConflictType`

```

            txn->CreateTable(*db_name, table_def, ConflictType::kError);

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `ConstraintType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `CreateTable`

```
            NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
            auto *txn = new_txn_mgr->Begi...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `cases`

```
    {
        // Earlier cases may leave dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `char`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `check`

```

            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `check_column`

```

            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `checkpoint`

```
    }
    { // replay with no checkpoint, only replay wal
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `ckp_commit_ts`

```
            //  manually add checkpoint
            std::shared_ptr<TxnTimeStamp> ckp_commit_ts = std::make_shared<TxnTimeStamp>(0);
            NewTx...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `class`

```

class RepeatReplayTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `close_ckp_config`

```
protected:
    static std::shared_ptr<std::string> close_ckp_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `col`

```
import :logger;
import :column_vector;
import :table_def;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `col1`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `column_def1`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `column_id`

```

            auto check_column = [&](ColumnID column_id, const Value &v) {
                ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `column_vector`

```
import :logger;
import :column_vector;
import :table_def;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `column_vectors`

```

        std::vector<std::shared_ptr<ColumnVector>> column_vectors;
        for (size_t i = 0; i < table_def->columns().size(); ++i) {
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `columns`

```
        std::vector<std::shared_ptr<ColumnVector>> column_vectors;
        for (size_t i = 0; i < table_def->columns().size(); ++i) {
            std:...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `compilation_config`

```
import global_resource_usage;
import compilation_config;
import extra_ddl_info;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `config`

```
import :log_file;
import :config;
import :bg_task;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `config_path`

```
TEST_P(RepeatReplayTest, append) {
    std::shared_ptr<std::string> config_path = RepeatReplayTest::close_ckp_config();

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `const`

```
            int v1 = 1;
            column_vectors[0]->AppendByPtr(reinterpret_cast<const char *>(&v1));
        }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `create`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        status = txn->GetTableMeta(*db_name, *table_name, db_met...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        status = txn->GetTableMeta(*db_name, *table_name, db_met...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `DataBlock`

```
        }
        auto data_block = DataBlock::Make();
        data_block->Init(column_vectors);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `DataType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Destroy`

```
    {
        // Ealier test may leave dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :value;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `db_meta`

```
import :table_meta;
import :db_meta;
import :new_catalog;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `db_name`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `default_db`

```

    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logi...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `default_values`

```
import :background_process;
import :default_values;
import :status;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `dirty`

```
    {
        // Ealier test may leave dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

        EXPECT_EQ(*segment_ids_ptr, std::vector<SegmentID>({0}));
        SegmentID segment_id = (*segment_ids_ptr)[0];
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        auto [table_entry, status] = txn->GetTableInfo(*db_name, *table_name);
        EXPECT_TRUE(status.ok());

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Ealier`

```
    {
        // Ealier test may leave dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Earlier`

```
    {
        // Earlier cases may leave dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `extra_ddl_info`

```
import compilation_config;
import extra_ddl_info;
import column_def;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## F

### `Finalize`

```
            }
            input_block->Finalize();
            return input_block;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `false`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check point"), TransactionType::kNewCheckpoint);
            Status statu...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `first`

```
    {
        // Ealier test may leave dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        EXPECT_TRUE(stat...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `GetColumnVector`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `GetParam`

```
    static std::shared_ptr<std::string> close_ckp_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std:...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `GetRowCnt1`

```
            size_t row_count = 0;
            std::tie(row_count, status) = block_meta.GetRowCnt1();
            EXPECT_TRUE(status.ok());
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `GetTableInfo`

```

        auto [table_entry, status] = txn->GetTableInfo(*db_name, *table_name);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        status = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
        EXPEC...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `GetValueByIndex`

```
                for (u32 i = 0; i < row_count; ++i) {
                    EXPECT_EQ(col1.GetValueByIndex(i), v);
                }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `get`

```
    auto CheckTable = [&](NewTxnManager *new_txn_mgr, size_t row_cnt) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get t...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `get_column_def`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import compilation_config;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         RepeatReplayTest,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Import`

```
    size_t block_row_cnt = 8192;
    auto TestImport = [&](NewTxnManager *new_txn_mgr, BufferManager *buffer_mgr) {
        auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `InfinityContext`

```
    auto TestAppend = [&]() {
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *t...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Init`

```
            column_vectors.push_back(std::make_shared<ColumnVector>(data_type));
            column_vectors.back()->Initialize();
        }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `InitPhase1`

```
        CleanupDbDirs();
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhas...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Initialize`

```
            column_vectors.push_back(std::make_shared<ColumnVector>(data_type));
            column_vectors.back()->Initialize();
        }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `InsertVector`

```
                auto col1 = make_column(v1);
                input_block->InsertVector(col1, 0);
            }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `index`

```
            wal_manager_ = infinity::InfinityContext::instance().storage()->wal_manager();
            auto *txn = new_txn_mgr->BeginTxn(std::make_uni...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.repeat_replay;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `infinity_context`

```
import :storage;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.repeat_replay;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;
import :log_file;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `initialize`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2(); // auto checkpoint ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `input_block`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import table"), TransactionType::kImport);
        auto make_input_block = [&...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `insert`

```
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `instance`

```
    auto TestAppend = [&]() {
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *t...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `LastCheckpointTS`

```
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("check point"), TransactionType::kNewCheckpoint);
            Status statu...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `LogicalType`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `leave`

```
    {
        // Ealier test may leave dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `log_file`

```
import :infinity_exception;
import :log_file;
import :config;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :column_vector;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `MakeInt`

```

            Value v1 = Value::MakeInt(1);
            Value v2 = Value::MakeVarchar("v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2");
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `MakeVarchar`

```
            Value v1 = Value::MakeInt(1);
            Value v2 = Value::MakeVarchar("v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2");

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `make_column`

```
            auto input_block = std::make_shared<DataBlock>();
            auto make_column = [&](const Value &v) {
                auto col = ColumnVe...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `make_input_block`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("import table"), TransactionType::kImport);
        auto make_input_block = [&...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `make_shared`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `make_unique`

```
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `manually`

```
        {
            //  manually add checkpoint
            std::shared_ptr<TxnTimeStamp> ckp_commit_ts = std::make_shared<TxnTimeStamp>(0);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
    static std::shared_ptr<std::string> close_ckp_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std:...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `NewCatalog`

```
                ColumnVector col1;
                status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVe...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `NewTxnManager`

```
    auto TestAppend = [&]() {
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *t...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `new_catalog`

```
import :db_meta;
import :new_catalog;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `new_txn`

```
import :txn_state;
import :new_txn;
import :new_txn_manager;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_txn;
import :new_txn_manager;
import :wal_manager;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `new_txn_mgr`

```
    auto TestAppend = [&]() {
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *t...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `only`

```
    }
    { // replay with no checkpoint, only replay wal
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `override`

```

    void SetUp() override { CleanupDbDirs(); }

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `physical_import`

```
import :buffer_manager;
import :physical_import;
import :txn_state;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `point`

```
    }
    { // replay with no checkpoint, only replay wal
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `protected`

```
class RepeatReplayTest : public BaseTestParamStr {
protected:
    static std::shared_ptr<std::string> close_ckp_config() {
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `public`

```

class RepeatReplayTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `push_back`

```
            std::shared_ptr<DataType> data_type = table_def->columns()[i]->type();
            column_vectors.push_back(std::make_shared<ColumnVector>...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## R

### `RepeatReplayTest`

```

class RepeatReplayTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `reinterpret_cast`

```
            int v1 = 1;
            column_vectors[0]->AppendByPtr(reinterpret_cast<const char *>(&v1));
        }
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `repeat_replay`

```

module infinity_core:ut.repeat_replay;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `replay`

```

module infinity_core:ut.repeat_replay;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `return`

```
    static std::shared_ptr<std::string> close_ckp_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std:...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `row_cnt`

```

    auto CheckTable = [&](NewTxnManager *new_txn_mgr, size_t row_cnt) {
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `row_count`

```

            size_t row_count = 0;
            std::tie(row_count, status) = block_meta.GetRowCnt1();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `SegmentID`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `SegmentMeta`

```
        SegmentID segment_id = (*segment_ids_ptr)[0];
        SegmentMeta segment_meta(segment_id, *table_meta);

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override { CleanupDbDirs(); }

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Status`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
        Status status;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Storage`

```
        infinity::InfinityContext::instance().InitPhase2();
        Storage *storage = InfinityContext::instance().storage();

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `segment_id`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `segment_ids_ptr`

```

        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `segment_meta`

```
import :wal_manager;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `set`

```
    auto db_name = std::make_shared<std::string>("default_db");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(Logic...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    static std::shared_ptr<std::string> close_ckp_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `size`

```
        std::vector<std::shared_ptr<ColumnVector>> column_vectors;
        for (size_t i = 0; i < table_def->columns().size(); ++i) {
            std:...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `size_t`

```
        std::vector<std::shared_ptr<ColumnVector>> column_vectors;
        for (size_t i = 0; i < table_def->columns().size(); ++i) {
            std:...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `static`

```
protected:
    static std::shared_ptr<std::string> close_ckp_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `status`

```
import :default_values;
import :status;
import :logger;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `std`

```
protected:
    static std::shared_ptr<std::string> close_ckp_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `storage`

```

import :storage;
import :infinity_context;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `string`

```
protected:
    static std::shared_ptr<std::string> close_ckp_config() {
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(RepeatReplayTest, append) {
    std::shared_ptr<std::string> config_path = RepeatReplayTest::close_ckp_config();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {}
};
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `TestAppend`

```

    auto TestAppend = [&]() {
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `TestImport`

```
    size_t block_row_cnt = 8192;
    auto TestImport = [&](NewTxnManager *new_txn_mgr, BufferManager *buffer_mgr) {
        auto *txn = new_txn_mgr->B...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         RepeatReplayTest,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `TransactionType`

```
        NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        status = txn->GetTableMeta(*db_name, *table_name, db_met...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `table`

```
import :column_vector;
import :table_def;
import :data_block;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `table_def`

```
import :column_vector;
import :table_def;
import :data_block;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `table_entry`

```

        auto [table_entry, status] = txn->GetTableInfo(*db_name, *table_name);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :db_meta;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `test_close_ckp`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `test_close_ckp_vfs_off`

```
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/config/test_close_ckp.toml")
                   : std::make_share...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `test_data_path`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `testing`

```
                         RepeatReplayTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `tie`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta->GetSegmentIDs1();
        EXPECT_TR...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `toml`

```
        return GetParam() == BaseTestParamStr::NULL_CONFIG_PATH
                   ? std::make_shared<std::string>(std::string(test_data_path()) + "/c...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `txn`

```
import :physical_import;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `txn_state`

```
import :physical_import;
import :txn_state;
import :new_txn;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## U

### `UnInit`

```
        // Ealier test may leave dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        CleanupDbD...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `u32`

```

                for (u32 i = 0; i < row_count; ++i) {
                    EXPECT_EQ(col1.GetValueByIndex(i), v);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```
                         RepeatReplayTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Value`

```
                         RepeatReplayTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Values`

```
                         RepeatReplayTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2`

```
        {
            std::string v2 = "v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2v2";
            column_vectors[1]->AppendByStringView(v2);
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `value`

```
import :background_process;
import :default_values;
import :status;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `vector`

```
import :logger;
import :column_vector;
import :table_def;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `void`

```

    void SetUp() override { CleanupDbDirs(); }

```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `WalManager`

```
            NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
            WalManager *wal_manager_{};
 ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `wal`

```
import :new_txn_manager;
import :wal_manager;
import :segment_meta;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `wal_manager`

```
import :new_txn_manager;
import :wal_manager;
import :segment_meta;
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `wal_manager_`

```
            NewTxnManager *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
            WalManager *wal_manager_{};
 ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `when`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2(); // auto checkpoint ...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](repeat_replay_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
