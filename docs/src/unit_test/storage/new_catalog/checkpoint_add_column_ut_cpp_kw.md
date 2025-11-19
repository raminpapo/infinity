# Keywords Index: checkpoint_add_column_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/checkpoint_add_column_ut.cpp`
**Total Keywords:** 233

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `AddColumns`

```
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("add column"), TransactionType::kAddColumn);
    status = txn->AddColumns(*db_name, *tab...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Append`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `AppendValue`

```
            for (size_t i = 0; i < row_cnt; ++i) {
                col->AppendValue(v);
            }
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `abcde`

```
    std::shared_ptr<DataBlock> input_block = make_input_block(std::vector<std::shared_ptr<ColumnDef>>{column_def1, column_def2},
                     ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `add`

```

module infinity_core:ut.checkpoint_add_column;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `addcol_checkpoint_insert`

```

TEST_P(TestTxnCheckpointAddColumnTest, addcol_checkpoint_insert) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `append`

```
                                                              10);
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), Transactio...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `auto`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `BeginTxn`

```
    NewTxn *txn;
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    status = txn->Crea...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `BlockID`

```
            SegmentMeta segment_meta(segment_id, *table_meta);
            auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
            E...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `BlockMeta`

```
            for (BlockID block_id : *block_ids) {
                BlockMeta block_meta(block_id, segment_meta);
                auto [block_info, info...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `base_test`

```
import :ut.replay_test;
import :ut.base_test;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `block_id`

```
            SegmentMeta segment_meta(segment_id, *table_meta);
            auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
            E...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `block_ids`

```
            SegmentMeta segment_meta(segment_id, *table_meta);
            auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
            E...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `block_info`

```
                BlockMeta block_meta(block_id, segment_meta);
                auto [block_info, info_status] = block_meta.GetBlockInfo();
            ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `block_status`

```
            SegmentMeta segment_meta(segment_id, *table_meta);
            auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
            E...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Check`

```

class TestTxnCheckpointAddColumnTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Checkpoint`

```

class TestTxnCheckpointAddColumnTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `ColumnDef`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `ColumnVector`

```
        auto make_column = [&](std::shared_ptr<ColumnDef> &column_def, const Value &v) {
            auto col = ColumnVector::Make(column_def->type())...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `CommitTxn`

```
    EXPECT_TRUE(status.ok());
    status = new_txn_mgr->CommitTxn(txn);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `ConflictType`

```
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    status = txn->CreateTable(*db_name,...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `ConstantExpr`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `ConstraintType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `CreateTable`

```
    NewTxn *txn;
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    status = txn->Crea...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `check`

```

module infinity_core:ut.checkpoint_add_column;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `checkpoint`

```

module infinity_core:ut.checkpoint_add_column;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `checkpoint_add_column`

```

module infinity_core:ut.checkpoint_add_column;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `class`

```

class TestTxnCheckpointAddColumnTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `col`

```

module infinity_core:ut.checkpoint_add_column;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `col1`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `col2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `col3`

```
    std::shared_ptr<ColumnDef> column_def3 =
        std::make_shared<ColumnDef>(3, std::make_shared<DataType>(LogicalType::kVarchar), "col3", std::se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `column`

```

module infinity_core:ut.checkpoint_add_column;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `column_def1`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `column_def2`

```
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
        c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `column_def3`

```
    default_varchar->str_value_ = strdup("");
    std::shared_ptr<ColumnDef> column_def3 =
        std::make_shared<ColumnDef>(3, std::make_shared<Dat...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `column_defs`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `const`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `count`

```

        // Check table row count is 20
        std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `create`

```
    NewTxn *txn;
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    status = txn->Crea...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status1 = txn->GetTableMeta(*db_name, *table_name...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## D

### `DBMeta`

```
        // Check table row count is 20
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `DataBlock`

```
        };
        auto input_block = std::make_shared<DataBlock>();
        for (size_t i = 0; i < column_defs.size(); ++i) {
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `DataType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `db1`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `db_name`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `default_db`

```
TEST_P(TestTxnCheckpointAddColumnTest, addcol_checkpoint_insert) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_d...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `default_varchar`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        }
        EXPECT_EQ(row_count, 20);
    }
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    status = txn->CreateTable(*db_name, table_def, ConflictType::kError);
    EXPECT_TRUE(status.ok());
    status = new_txn_mgr->CommitTxn(txn);
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## F

### `Finalize`

```
        }
        input_block->Finalize();
        return input_block;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `false`

```
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
    status = txn->Checkpoint(wal_manage...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
            SegmentMeta segment_meta(segment_id, *table_meta);
            auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
            E...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `GetBlockInfo`

```
                BlockMeta block_meta(block_id, segment_meta);
                auto [block_info, info_status] = block_meta.GetBlockInfo();
            ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
        size_t row_count = 0;
        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status1 = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
     ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCheckpointAddColumnTest,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Initialize`

```
            auto col = ColumnVector::Make(column_def->type());
            col->Initialize();
            for (size_t i = 0; i < row_cnt; ++i) {
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `InsertVector`

```
            auto col = make_column(column_defs[i], values[i]);
            input_block->InsertVector(col, i);
        }
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `import`

```

import :ut.replay_test;
import :ut.base_test;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.checkpoint_add_column;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.checkpoint_add_column;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `info_status`

```
                BlockMeta block_meta(block_id, segment_meta);
                auto [block_info, info_status] = block_meta.GetBlockInfo();
            ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `input_block`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `LastCheckpointTS`

```
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
    status = txn->Checkpoint(wal_manage...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `LiteralType`

```

    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup(""...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `LogicalType`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## M

### `Make`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `MakeInt`

```
    std::shared_ptr<DataBlock> input_block = make_input_block(std::vector<std::shared_ptr<ColumnDef>>{column_def1, column_def2},
                     ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `MakeVarchar`

```
    std::shared_ptr<DataBlock> input_block = make_input_block(std::vector<std::shared_ptr<ColumnDef>>{column_def1, column_def2},
                     ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `make_column`

```
    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_co...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `make_input_block`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `make_shared`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `make_unique`

```
    NewTxn *txn;
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    status = txn->Crea...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## N

### `NEW_VFS_OFF_BG_OFF_PATH`

```
                         TestTxnCheckpointAddColumnTest,
                         ::testing::Values(TestTxnCheckpointAddColumnTest::NEW_VFS_OFF_BG_OFF...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `NewReplayTest`

```

class TestTxnCheckpointAddColumnTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `NewTxn`

```
    Status status;
    NewTxn *txn;
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn_manager;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `new_txn_mgr`

```
    NewTxn *txn;
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    status = txn->Crea...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `protected`

```
class TestTxnCheckpointAddColumnTest : public NewReplayTest {
protected:
    void SetUp() override {
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `public`

```

class TestTxnCheckpointAddColumnTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## R

### `RestartTxnMgr`

```

    RestartTxnMgr();
    {
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `replay_test`

```

import :ut.replay_test;
import :ut.base_test;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `return`

```
            }
            return col;
        };
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `row`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `row_cnt`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `row_count`

```

        size_t row_count = 0;
        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `row_count_`

```
                EXPECT_TRUE(info_status.ok());
                row_count += block_info->row_count_;
            }
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `SegmentID`

```
        size_t row_count = 0;
        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `SegmentMeta`

```
        for (SegmentID segment_id : *segment_ids) {
            SegmentMeta segment_meta(segment_id, *table_meta);
            auto [block_ids, block_...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Status`

```

    Status status;
    NewTxn *txn;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `seg_status`

```
        size_t row_count = 0;
        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `segment_id`

```
        size_t row_count = 0;
        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `segment_ids`

```
        size_t row_count = 0;
        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `set`

```
        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::k...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `shared_ptr`

```
protected:
    std::shared_ptr<std::string> db_name;
    std::shared_ptr<ColumnDef> column_def1;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `size`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `size_t`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `status1`

```
        TxnTimeStamp create_timestamp;
        Status status1 = txn->GetTableMeta(*db_name, *table_name, db_meta, table_meta, create_timestamp);
     ...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `std`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `str_value_`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `strdup`

```
    std::shared_ptr<ConstantExpr> default_varchar = std::make_shared<ConstantExpr>(LiteralType::kString);
    default_varchar->str_value_ = strdup("")...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `string`

```

        db_name = std::make_shared<std::string>("db1");
        column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnCheckpointAddColumnTest, addcol_checkpoint_insert) {
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("default_...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `TableDef`

```
        table_name = std::make_shared<std::string>("tb1");
        table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), {c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `TestTxnCheckpointAddColumnTest`

```

class TestTxnCheckpointAddColumnTest : public NewReplayTest {
protected:
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnCheckpointAddColumnTest,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `TransactionType`

```
    NewTxn *txn;
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    status = txn->Crea...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status1 = txn->GetTableMeta(*db_name, *table_name...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `table`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `table_name`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `tb1`

```
        column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
        t...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `testing`

```
                         TestTxnCheckpointAddColumnTest,
                         ::testing::Values(TestTxnCheckpointAddColumnTest::NEW_VFS_OFF_BG_OFF...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnCheckpointAddColumnTest,
                         ::testing::Values(TestTxnCheckpointAddColumnTest::NEW_VFS_OFF_BG_OFF...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Values`

```
                         TestTxnCheckpointAddColumnTest,
                         ::testing::Values(TestTxnCheckpointAddColumnTest::NEW_VFS_OFF_BG_OFF...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `values`

```

    auto make_input_block = [&](std::vector<std::shared_ptr<ColumnDef>> column_defs, std::vector<Value> values, size_t row_cnt) {
        auto make_c...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        NewReplayTest::SetUp();
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `wal_manager_`

```
    txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("checkpoint"), TransactionType::kNewCheckpoint);
    status = txn->Checkpoint(wal_manage...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](checkpoint_add_column_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
