# Keywords Index: table_meta_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/table_meta_ut.cpp`
**Total Keywords:** 201

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `AddBlockID1`

```
                BlockID block_id = 0;
                std::tie(block_id, status) = segment_meta.AddBlockID1(commit_ts);
                EXPECT_TRUE(st...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `AddSegmentWithID`

```
        SegmentID segment_id = 1;
        Status status = table_meta.AddSegmentWithID(commit_ts, segment_id);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Append`

```
        auto append = [&] {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
        ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz`

```
            Status status =
                txn->Append(*db_name, *table_name, MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopq...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `append`

```

        auto append = [&] {
            auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("append"), TransactionType::kAppend);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnTableMeta : public BaseTestParamStr {};

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `BeginTS`

```
                         kv_instance.get(),
                         txn2->BeginTS(),
                         txn2->CommitTS(),
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `BeginTxn`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `BlockID`

```
            {
                auto [blocks, block_status] = segment_meta.GetBlockIDs1();
                EXPECT_TRUE(block_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `BlockMeta`

```
            {
                BlockMeta block_meta1(1, segment_meta);
                block_meta1.InitSet();
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `block_id`

```

                BlockID block_id = 0;
                std::tie(block_id, status) = segment_meta.AddBlockID1(commit_ts);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `block_meta`

```
import :table_meta;
import :block_meta;
import :meta_cache;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `block_meta1`

```
            {
                BlockMeta block_meta1(1, segment_meta);
                block_meta1.InitSet();
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `block_meta2`

```

                BlockMeta block_meta2(2, segment_meta);
                block_meta2.InitSet();
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `block_status`

```
            {
                auto [blocks, block_status] = segment_meta.GetBlockIDs1();
                EXPECT_TRUE(block_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `blocks`

```
            {
                auto [blocks, block_status] = segment_meta.GetBlockIDs1();
                EXPECT_TRUE(block_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `ColumnDef`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Commit`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn1);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `CommitTS`

```
                         txn2->BeginTS(),
                         txn2->CommitTS(),
                         meta_cache);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `CommitTxn`

```
        EXPECT_TRUE(status.ok());
        status = new_txn_mgr->CommitTxn(txn1);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `ConflictType`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `ConstraintType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `CreateDatabase`

```
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Status status = txn1->Crea...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `CreateTable`

```
        // create table
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `c_str`

```
        auto dir_ptr = table_meta.GetTableDir();
        EXPECT_STREQ(dir_ptr->c_str(), "0");
    }
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `class`

```

class TestTxnTableMeta : public BaseTestParamStr {};

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `col1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `column_def`

```

import column_def;
import data_type;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `column_def1`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `column_id1`

```
    {
        auto [column_id1, column_status1] = table_meta.GetColumnIDByColumnName("col1");
        EXPECT_TRUE(column_status1.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `column_id2`

```

        auto [column_id2, column_status2] = table_meta.GetColumnIDByColumnName("col2");
        EXPECT_TRUE(column_status2.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `column_status1`

```
    {
        auto [column_id1, column_status1] = table_meta.GetColumnIDByColumnName("col1");
        EXPECT_TRUE(column_status1.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `column_status2`

```

        auto [column_id2, column_status2] = table_meta.GetColumnIDByColumnName("col2");
        EXPECT_TRUE(column_status2.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `commit_ts`

```
            {
                TxnTimeStamp commit_ts = 1;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `create`

```
    {
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## D

### `DataType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `DropDatabase`

```
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Status status = txn4->DropData...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `DropTable`

```
    {
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = tx...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `database`

```
    {
        // drop database
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `db1`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_de...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `db_id_`

```
    std::unique_ptr<KVInstance> kv_instance = infinity::InfinityContext::instance().storage()->KVInstance();
    TableMeta table_meta(table_info->db_i...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `db_name`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_de...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `def_status`

```
    {
        auto [def_vectors, def_status] = table_meta.GetColumnDefs();
        EXPECT_TRUE(def_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `def_vectors`

```
    {
        auto [def_vectors, def_status] = table_meta.GetColumnDefs();
        EXPECT_TRUE(def_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `dir_ptr`

```
    {
        auto dir_ptr = table_meta.GetTableDir();
        EXPECT_STREQ(dir_ptr->c_str(), "0");
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `drop`

```
    {
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = tx...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
                EXPECT_TRUE(block_status.ok());
                EXPECT_EQ(blocks->size(), 1);
            }
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
        auto dir_ptr = table_meta.GetTableDir();
        EXPECT_STREQ(dir_ptr->c_str(), "0");
    }
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn1->CreateDatabase(*db_name, ConflictType::kError, std::make_shared<std::string>());
        EXPECT_TRUE(status.ok());
     ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `extra_ddl_info`

```
import logical_type;
import extra_ddl_info;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
            {
                auto [blocks, block_status] = segment_meta.GetBlockIDs1();
                EXPECT_TRUE(block_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `GetColumnDefs`

```
    {
        auto [def_vectors, def_status] = table_meta.GetColumnDefs();
        EXPECT_TRUE(def_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `GetColumnIDByColumnName`

```
    {
        auto [column_id1, column_status1] = table_meta.GetColumnIDByColumnName("col1");
        EXPECT_TRUE(column_status1.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `GetRowCnt1`

```
            {
                auto [row_count, block_status] = segment_meta.GetRowCnt1();
                EXPECT_EQ(row_count, 8192);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `GetSegmentIDs1`

```
    {
        auto [segments_ptr, segments_status] = table_meta.GetSegmentIDs1();
        EXPECT_TRUE(segments_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `GetTableDir`

```
    {
        auto dir_ptr = table_meta.GetTableDir();
        EXPECT_STREQ(dir_ptr->c_str(), "0");
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `GetTableInfo`

```
    auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
    auto [table_info, get_status] = txn2->...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `get`

```

    // get table
    auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `get_status`

```
    auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
    auto [table_info, get_status] = txn2->...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnTableMeta,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `InfinityContext`

```

    Storage *storage = infinity::InfinityContext::instance().storage();
    NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Init`

```
            SegmentMeta segment_meta(0, table_meta);
            segment_meta.Init();
            {
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `InitSet`

```
                BlockMeta block_meta1(1, segment_meta);
                block_meta1.InitSet();

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.table_meta;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn;
import :infinity_context;
import :table_def;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.table_meta;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `instance`

```

    Storage *storage = infinity::InfinityContext::instance().storage();
    NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `KVInstance`

```

    std::unique_ptr<KVInstance> kv_instance = infinity::InfinityContext::instance().storage()->KVInstance();
    TableMeta table_meta(table_info->db_...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `kv_instance`

```

    std::unique_ptr<KVInstance> kv_instance = infinity::InfinityContext::instance().storage()->KVInstance();
    TableMeta table_meta(table_info->db_...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `kv_store`

```
import third_party;
import :kv_store;
import :status;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import extra_ddl_info;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## M

### `Make`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `MakeInputBlock`

```
            Status status =
                txn->Append(*db_name, *table_name, MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopq...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `MakeInt`

```
            Status status =
                txn->Append(*db_name, *table_name, MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopq...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `MakeVarchar`

```
            Status status =
                txn->Append(*db_name, *table_name, MakeInputBlock(Value::MakeInt(1), Value::MakeVarchar("abcdefghijklmnopq...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `MetaCache`

```
    NewTxnManager *new_txn_mgr = storage->new_txn_manager();
    MetaCache *meta_cache = storage->meta_cache();
    std::shared_ptr<std::string> db_na...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `make_shared`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_de...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `make_unique`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `meta_cache`

```
import :block_meta;
import :meta_cache;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `move`

```
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
        status = txn2->Creat...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnTableMeta,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnTableMeta,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `NewTxnManager`

```
    Storage *storage = infinity::InfinityContext::instance().storage();
    NewTxnManager *new_txn_mgr = storage->new_txn_manager();
    MetaCache *me...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `new_txn`

```
import :status;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `new_txn_manager`

```
import :status;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `new_txn_mgr`

```
    Storage *storage = infinity::InfinityContext::instance().storage();
    NewTxnManager *new_txn_mgr = storage->new_txn_manager();
    MetaCache *me...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## P

### `PrintAllKeyValue`

```

        new_txn_mgr->PrintAllKeyValue();
    }
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `public`

```

class TestTxnTableMeta : public BaseTestParamStr {};

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `reset`

```
    kv_instance->Commit();
    kv_instance.reset();

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `row_count`

```
            {
                auto [row_count, block_status] = segment_meta.GetRowCnt1();
                EXPECT_EQ(row_count, 8192);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `SegmentID`

```

        SegmentID segment_id = 1;
        Status status = table_meta.AddSegmentWithID(commit_ts, segment_id);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `SegmentMeta`

```
        {
            SegmentMeta segment_meta(0, table_meta);
            segment_meta.Init();
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Status`

```

    Status status;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Storage`

```

    Storage *storage = infinity::InfinityContext::instance().storage();
    NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `segment_id`

```

        SegmentID segment_id = 1;
        Status status = table_meta.AddSegmentWithID(commit_ts, segment_id);
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `segment_meta`

```
import :txn_state;
import :segment_meta;
import :table_meta;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `segments_ptr`

```
    {
        auto [segments_ptr, segments_status] = table_meta.GetSegmentIDs1();
        EXPECT_TRUE(segments_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `segments_status`

```
    {
        auto [segments_ptr, segments_status] = table_meta.GetSegmentIDs1();
        EXPECT_TRUE(segments_status.ok());
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `set`

```
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_share...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `shared_ptr`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_de...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `size`

```
                EXPECT_TRUE(block_status.ok());
                EXPECT_EQ(blocks->size(), 1);
            }
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `status`

```
import :kv_store;
import :status;
import :new_txn_manager;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `std`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_de...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `storage`

```

    Storage *storage = infinity::InfinityContext::instance().storage();
    NewTxnManager *new_txn_mgr = storage->new_txn_manager();
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `string`

```
    MetaCache *meta_cache = storage->meta_cache();
    std::shared_ptr<std::string> db_name = std::make_shared<std::string>("db1");
    auto column_de...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnTableMeta, table_meta) {
    using namespace infinity;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `TableDef`

```
    auto table_name = std::make_shared<std::string>("tb1");
    auto table_def = TableDef::Make(db_name, table_name, std::make_shared<std::string>(), ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `TableMeta`

```

class TestTxnTableMeta : public BaseTestParamStr {};

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `TestTxnTableMeta`

```

class TestTxnTableMeta : public BaseTestParamStr {};

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnTableMeta,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `TransactionType`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `TxnTimeStamp`

```
            {
                TxnTimeStamp commit_ts = 1;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `table`

```

module infinity_core:ut.table_meta;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `table_def`

```
import :infinity_context;
import :table_def;
import :txn_state;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `table_id_`

```
    TableMeta table_meta(table_info->db_id_,
                         table_info->table_id_,
                         *table_info->table_name_,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `table_info`

```
    auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("get table"), TransactionType::kRead);
    auto [table_info, get_status] = txn2->...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `table_meta`

```

module infinity_core:ut.table_meta;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `table_name`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `table_name_`

```
                         table_info->table_id_,
                         *table_info->table_name_,
                         kv_instance.get(),
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `tb1`

```
    auto column_def2 = std::make_shared<ColumnDef>(1, std::make_shared<DataType>(LogicalType::kVarchar), "col2", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `testing`

```
                         TestTxnTableMeta,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :kv_store;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `tie`

```
                BlockID block_id = 0;
                std::tie(block_id, status) = segment_meta.AddBlockID1(commit_ts);
                EXPECT_TRUE(st...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `txn`

```
import :status;
import :new_txn_manager;
import :new_txn;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `txn1`

```
        // create db1
        auto *txn1 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create db"), TransactionType::kCreateDB);
        Stat...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `txn2`

```
        // create table
        auto *txn2 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("create table"), TransactionType::kCreateTable);
    ...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `txn3`

```
    {
        auto *txn3 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop table"), TransactionType::kDropTable);
        Status status = tx...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `txn4`

```
        // drop database
        auto *txn4 = new_txn_mgr->BeginTxn(std::make_unique<std::string>("drop db"), TransactionType::kDropDB);
        Statu...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `txn_state`

```
import :table_def;
import :txn_state;
import :segment_meta;
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<KVInstance> kv_instance = infinity::InfinityContext::instance().storage()->KVInstance();
    TableMeta table_meta(table_info->db_...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## V

### `Value`

```
                         TestTxnTableMeta,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Values`

```
                         TestTxnTableMeta,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `vector`

```
                EXPECT_TRUE(block_status.ok());
                EXPECT_EQ(*blocks, std::vector<BlockID>({0, 1, 2}));
            }
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_meta_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
