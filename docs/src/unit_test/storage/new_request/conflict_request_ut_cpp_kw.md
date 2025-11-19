# Keywords Index: conflict_request_ut.cpp

**Source:** `src/unit_test/storage/new_request/conflict_request_ut.cpp`
**Total Keywords:** 259

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `abc`

```
        {
            std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
            std::unique_ptr<QueryContext> query_cont...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `add`

```

TEST_P(TestConflictRequestTest, add_column_append) {
    LOG_INFO("--add_column_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `add_column_add_column`

```

TEST_P(TestConflictRequestTest, add_column_add_column) {
    LOG_INFO("--add_column_add_column--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `add_column_append`

```

TEST_P(TestConflictRequestTest, add_column_append) {
    LOG_INFO("--add_column_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `add_column_compact`

```

TEST_P(TestConflictRequestTest, add_column_compact) {
    LOG_INFO("--add_column_compact--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `add_column_import`

```

TEST_P(TestConflictRequestTest, add_column_import) {
    LOG_INFO("--add_column_import--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `add_column_sql`

```
        {
            std::string add_column_sql = "alter table t1 add column (c3 varchar default 'default')";
            std::unique_ptr<QueryContex...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `alter`

```
        {
            std::string add_column_sql = "alter table t1 add column (c3 varchar default 'default')";
            std::unique_ptr<QueryContex...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `append`

```

TEST_P(TestConflictRequestTest, create_index_append) {
    LOG_INFO("--create_index_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `append_ok`

```

    bool append_ok = false;
    std::thread worker(thread_add_column);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `append_req_sql`

```
        {
            std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
            std::unique_ptr<QueryContext> query_cont...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `auto`

```
    size_t GetRowCount() {
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `BaseTestParamStr`

```
                         TestConflictRequestTest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `BeginTS`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        auto begin_ts = txn->BeginTS();
    ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `BeginTxn`

```
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_un...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `BlockMeta`

```
        EXPECT_EQ(*block_ids_ptr, std::vector<BlockID>({0}));
        BlockMeta block_meta((*block_ids_ptr)[0], segment_meta);

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `BlockOffset`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `begin_ts`

```
        auto *txn = new_txn_mgr->BeginTxn(std::make_unique<std::string>("scan"), TransactionType::kRead);
        auto begin_ts = txn->BeginTS();
    ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `block_offset_end`

```
        }
        return state.block_offset_end();
    }
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `bool`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `COPY`

```
        {
            std::string import_sql = "COPY t1 FROM 'test/data/csv/pysdk_test_import_default.csv' WITH ( DELIMITER "
                        ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `CREATE`

```
            std::string create_table_sql =
                "CREATE TABLE t1 (c1 integer default 1, c2 integer default 4, c3 embedding(float, 3) defaul...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `CSV`

```
            std::string import_sql = "COPY t1 FROM 'test/data/csv/pysdk_test_import_default.csv' WITH ( DELIMITER "
                                  ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `CommitTS`

```
        auto begin_ts = txn->BeginTS();
        auto commit_ts = txn->CommitTS();

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `class`

```

class TestConflictRequestTest : public NewRequestTest {

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :query_result;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :query_result;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `commit_ts`

```
        auto begin_ts = txn->BeginTS();
        auto commit_ts = txn->CommitTS();

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `compact`

```

TEST_P(TestConflictRequestTest, add_column_compact) {
    LOG_INFO("--add_column_compact--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `compact_sql`

```
        {
            std::string compact_sql = "compact table t1;";
            std::unique_ptr<QueryContext> query_context = MakeQueryContext2();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `condition_variable`

```
    std::mutex mtx_{};
    std::condition_variable cv_{};
    bool ready_{false};
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `create`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta("default_db", "t1", db...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `create_index_append`

```

TEST_P(TestConflictRequestTest, create_index_append) {
    LOG_INFO("--create_index_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `create_index_pass`

```
    bool drop_column_pass = false;
    bool create_index_pass = false;
    std::thread worker{thread_drop_column, std::ref(drop_column_pass)};
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `create_index_sql`

```
        {
            std::string create_index_sql = "create index idx1 on t1(c1)";
            std::unique_ptr<QueryContext> query_context = MakeQuer...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `create_table_sql`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `create_timestamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta("default_db", "t1", db...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `csv`

```
        {
            std::string import_sql = "COPY t1 FROM 'test/data/csv/pysdk_test_import_default.csv' WITH ( DELIMITER "
                        ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `cv_`

```
    std::mutex mtx_{};
    std::condition_variable cv_{};
    bool ready_{false};
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## D

### `DBMeta`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `DELIMITER`

```
        {
            std::string import_sql = "COPY t1 FROM 'test/data/csv/pysdk_test_import_default.csv' WITH ( DELIMITER "
                        ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `data`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `data_block`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `data_table`

```
import :query_context;
import :data_table;
import :value;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `db_meta`

```
import :table_meta;
import :db_meta;
import :new_catalog;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `default`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta("default_db", "t1", db_meta, table_meta, create_timestamp);
        E...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `default_db`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta("default_db", "t1", db_meta, table_meta, create_timestamp);
        E...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `delete`

```

TEST_P(TestConflictRequestTest, delete_append) {
    LOG_INFO("--delete_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `delete_append`

```

TEST_P(TestConflictRequestTest, delete_append) {
    LOG_INFO("--delete_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestConflictRequestTest, drop_column_append) {
    LOG_INFO("--drop_column_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `drop_column_append`

```

TEST_P(TestConflictRequestTest, drop_column_append) {
    LOG_INFO("--drop_column_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `drop_column_compact`

```

TEST_P(TestConflictRequestTest, drop_column_compact) {
    LOG_INFO("--drop_column_compact--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `drop_column_create_index`

```

TEST_P(TestConflictRequestTest, drop_column_create_index) {
    LOG_INFO("--drop_column_create_index--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `drop_column_import`

```

TEST_P(TestConflictRequestTest, drop_column_import) {
    LOG_INFO("--drop_column_import--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `drop_column_pass`

```

    bool drop_column_pass = false;
    bool create_index_pass = false;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `drop_column_sql`

```
        {
            std::string drop_column_sql = "alter table t1 drop column (c2)";
            std::unique_ptr<QueryContext> query_context = MakeQ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        EXPECT_TRUE(seg_status.ok());
        EXPECT_EQ(*segment_ids, std::vector<SegmentID>{0});
        SegmentMeta segment_meta((*segment_ids)[0], ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
            has_next = state.Next(offset, range);
            EXPECT_FALSE(has_next);
        }
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        Status status = txn->GetTableMeta("default_db", "t1", db_meta, table_meta, create_timestamp);
        EXPECT_TRUE(status.ok());

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `else`

```
        LOG_INFO(query_result.ToString());
    } else {
        std::string select_sql = "select * from t1";
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `embedding`

```
            std::string create_table_sql =
                "CREATE TABLE t1 (c1 integer default 1, c2 integer default 4, c3 embedding(float, 3) defaul...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## F

### `FORMAT`

```
            std::string import_sql = "COPY t1 FROM 'test/data/csv/pysdk_test_import_default.csv' WITH ( DELIMITER "
                                  ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `FROM`

```
        {
            std::string import_sql = "COPY t1 FROM 'test/data/csv/pysdk_test_import_default.csv' WITH ( DELIMITER "
                        ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `false`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `first`

```
            EXPECT_TRUE(has_next);
            EXPECT_EQ(range.first, 0);
            offset = range.second;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `float`

```
            std::string create_table_sql =
                "CREATE TABLE t1 (c1 integer default 1, c2 integer default 4, c3 embedding(float, 3) defaul...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `fmt`

```
    size_t row_count = GetRowCount();
    LOG_INFO(fmt::format("row_count {}", row_count));
    LOG_INFO(fmt::format("append ok {}", append_ok));
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `format`

```
    size_t row_count = GetRowCount();
    LOG_INFO(fmt::format("row_count {}", row_count));
    LOG_INFO(fmt::format("append ok {}", append_ok));
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `from`

```
    {
        std::string select_sql = "select * from t1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## G

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `GetBlockVisibleRange`

```
        NewTxnGetVisibleRangeState state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
        EXPECT_TR...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `GetRowCount`

```

    size_t GetRowCount() {
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `GetSegmentIDs1`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `GetTableMeta`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta("default_db", "t1", db_meta, table_meta, create_timestamp);
        E...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## H

### `HandleQueryResult`

```
            QueryResult query_result = query_context->Query(create_table_sql);
            bool ok = HandleQueryResult(query_result);
            EXPE...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `has_next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `hij`

```
        {
            std::string append_req_sql = "insert into t1 values(1, 'hij'), (3, 'klm')";
            std::unique_ptr<QueryContext> query_cont...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestConflictRequestTest,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `InfinityContext`

```
    size_t GetRowCount() {
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `idx1`

```
        {
            std::string create_index_sql = "create index idx1 on t1(c1)";
            std::unique_ptr<QueryContext> query_context = MakeQuer...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `import_ok`

```

    bool import_ok = false;
    std::thread worker(thread_add_column);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `import_sql`

```
        {
            std::string import_sql = "COPY t1 FROM 'test/data/csv/pysdk_test_import_default.csv' WITH ( DELIMITER "
                        ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `index`

```

TEST_P(TestConflictRequestTest, create_index_append) {
    LOG_INFO("--create_index_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.txns_conflict;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.txns_conflict;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `insert`

```
        {
            std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
            std::unique_ptr<QueryContext> query_cont...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `instance`

```
    size_t GetRowCount() {
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `int`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `integer`

```
            std::string create_table_sql =
                "CREATE TABLE t1 (c1 integer default 1, c2 integer default 4, c3 embedding(float, 3) defaul...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `into`

```
        {
            std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
            std::unique_ptr<QueryContext> query_cont...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## J

### `join`

```

    if (worker.joinable()) {
        worker.join();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `joinable`

```

    if (worker.joinable()) {
        worker.join();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `klm`

```
        {
            std::string append_req_sql = "insert into t1 values(1, 'hij'), (3, 'klm')";
            std::unique_ptr<QueryContext> query_cont...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `LOG_INFO`

```
TEST_P(TestConflictRequestTest, create_index_append) {
    LOG_INFO("--create_index_append--");

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `lock`

```
import :table_def;
import :data_block;
import :column_vector;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `lock_guard`

```
        {
            std::lock_guard<std::mutex> lock(mtx_);
            ready_ = true;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `logger`

```
import :value;
import :logger;
import third_party;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## M

### `MakeQueryContext`

```
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `MakeQueryContext2`

```
            std::string append_req_sql = "insert into t1 values(3, 'abc'), (4, 'def')";
            std::unique_ptr<QueryContext> query_context = Make...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `make_unique`

```
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_un...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `maybe_unused`

```
    EXPECT_TRUE(drop_column_pass || create_index_pass);
    if ([[maybe_unused]] bool no_conflict = drop_column_pass || create_index_pass) {
        s...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `mtx_`

```
public:
    std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `mutex`

```
public:
    std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestConflictRequestTest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestConflictRequestTest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `NewCatalog`

```
        NewTxnGetVisibleRangeState state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
        EXPECT_TR...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `NewRequestTest`

```

class TestConflictRequestTest : public NewRequestTest {

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```

        NewTxnGetVisibleRangeState state;
        status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, state);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `Next`

```
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
            EXPECT_TRUE(has_next);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `new_catalog`

```
import :db_meta;
import :new_catalog;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `new_txn`

```
import :status;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `new_txn_manager`

```
import :status;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `new_txn_mgr`

```
    size_t GetRowCount() {
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `no_conflict`

```
    EXPECT_TRUE(drop_column_pass || create_index_pass);
    if ([[maybe_unused]] bool no_conflict = drop_column_pass || create_index_pass) {
        s...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `notify_one`

```
            ready_ = true;
            cv_.notify_one();
        }
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `nullptr`

```

        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `offset`

```
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
            bool has_next = state.Next(offset, range);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## P

### `pair`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `public`

```

class TestConflictRequestTest : public NewRequestTest {

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `pysdk_test_import_default`

```
        {
            std::string import_sql = "COPY t1 FROM 'test/data/csv/pysdk_test_import_default.csv' WITH ( DELIMITER "
                        ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## Q

### `Query`

```
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `QueryContext`

```
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `QueryResult`

```
            std::unique_ptr<QueryContext> query_context = MakeQueryContext();
            QueryResult query_result = query_context->Query(create_table...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `query_context`

```
import :query_result;
import :query_context;
import :data_table;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `query_result`

```
import :column_vector;
import :query_result;
import :query_context;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## R

### `range`

```
        {
            std::pair<BlockOffset, BlockOffset> range;
            BlockOffset offset = 0;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `ready_`

```
    std::condition_variable cv_{};
    bool ready_{false};

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `ref`

```
    std::thread worker(thread_add_column);
    std::thread waiter(thread_append, std::ref(append_ok));

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `request_test`

```
import :ut.base_test;
import :ut.request_test;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `return`

```
        }
        return state.block_offset_end();
    }
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `row_count`

```

    size_t row_count = GetRowCount();
    EXPECT_EQ(row_count, 4);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `SegmentID`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `SegmentMeta`

```
        EXPECT_EQ(*segment_ids, std::vector<SegmentID>{0});
        SegmentMeta segment_meta((*segment_ids)[0], *table_meta);

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `Status`

```
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta("default_db", "t1", db_meta, table_meta, create_timestamp);
        E...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `scan`

```
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_un...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `second`

```
            EXPECT_EQ(range.first, 0);
            offset = range.second;
            has_next = state.Next(offset, range);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `seg_status`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `segment_ids`

```

        auto [segment_ids, seg_status] = table_meta->GetSegmentIDs1();
        EXPECT_TRUE(seg_status.ok());
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `segment_meta`

```
import third_party;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `select`

```
    {
        std::string select_sql = "select * from t1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `select_sql`

```
    {
        std::string select_sql = "select * from t1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `shared_ptr`

```

        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `size_t`

```

    size_t GetRowCount() {
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `state`

```
import :new_txn;
import :txn_state;
import :table_def;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `status`

```

import :status;
import :new_txn_manager;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `std`

```
public:
    std::mutex mtx_{};
    std::condition_variable cv_{};
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `storage`

```
    size_t GetRowCount() {
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `string`

```
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_un...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## T

### `TABLE`

```
            std::string create_table_sql =
                "CREATE TABLE t1 (c1 integer default 1, c2 integer default 4, c3 embedding(float, 3) defaul...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `TEST_P`

```

TEST_P(TestConflictRequestTest, create_index_append) {
    LOG_INFO("--create_index_append--");
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `TableMeta`

```
        std::shared_ptr<DBMeta> db_meta;
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `TensorArray`

```
                "CREATE TABLE t1 (c1 integer default 1, c2 integer default 4, c3 embedding(float, 3) default [1,2,3], c4 "
                "TensorArra...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `TestConflictRequestTest`

```

class TestConflictRequestTest : public NewRequestTest {

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestConflictRequestTest,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `ToString`

```
        EXPECT_TRUE(ok);
        LOG_INFO(query_result.ToString());
    }
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `TransactionType`

```
        auto *new_txn_mgr = infinity::InfinityContext::instance().storage()->new_txn_manager();
        auto *txn = new_txn_mgr->BeginTxn(std::make_un...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `TxnTimeStamp`

```
        std::shared_ptr<TableMeta> table_meta;
        TxnTimeStamp create_timestamp;
        Status status = txn->GetTableMeta("default_db", "t1", db...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `table`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `table_def`

```
import :txn_state;
import :table_def;
import :data_block;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :db_meta;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `testing`

```
                         TestConflictRequestTest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `third_party`

```
import :logger;
import third_party;
import :segment_meta;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `thread`

```

    auto thread_create_index = [this]() {
        {
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `thread_add_column`

```

    auto thread_add_column = [this]() {
        {
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `thread_add_column2`

```

    auto thread_add_column2 = [this]() {
        {
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `thread_append`

```

    auto thread_append = [this]() {
        {
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `thread_compact`

```

    auto thread_compact = [this]() {
        {
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `thread_create_index`

```

    auto thread_create_index = [this]() {
        {
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `thread_drop_column`

```

    auto thread_drop_column = [this]() {
        {
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `thread_import`

```

    auto thread_import = [this](bool &ok) {
        {
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `tie`

```
        std::vector<BlockID> *block_ids_ptr = nullptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `true`

```
            std::lock_guard<std::mutex> lock(mtx_);
            ready_ = true;
            cv_.notify_one();
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `txn`

```

module infinity_core:ut.txns_conflict;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `txn_state`

```
import :new_txn;
import :txn_state;
import :table_def;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `txns_conflict`

```

module infinity_core:ut.txns_conflict;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `unique_lock`

```
        {
            std::unique_lock<std::mutex> lock(mtx_);
            cv_.wait(lock, [this] { return ready_; });
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `unique_ptr`

```
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## V

### `Values`

```
                         TestConflictRequestTest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `value`

```
import :data_table;
import :value;
import :logger;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `values`

```
        {
            std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
            std::unique_ptr<QueryContext> query_cont...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `varchar`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :query_result;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `wait`

```
            std::unique_lock<std::mutex> lock(mtx_);
            cv_.wait(lock, [this] { return ready_; });
            ready_ = false;
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `waiter`

```
    std::thread worker(thread_create_index);
    std::thread waiter(thread_append);

```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `where`

```
        {
            std::string add_column_sql = "delete from t1 where c1 = 1";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `worker`

```

    std::thread worker(thread_create_index);
    std::thread waiter(thread_append);
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](conflict_request_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
