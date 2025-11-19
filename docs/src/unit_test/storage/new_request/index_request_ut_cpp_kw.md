# Keywords Index: index_request_ut.cpp

**Source:** `src/unit_test/storage/new_request/index_request_ut.cpp`
**Total Keywords:** 178

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `abc`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
        std::unique_ptr<QueryContext> query_context = MakeQu...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `alter`

```
    {
        std::string optimize_index_sql = "alter idx1 on t1 with(lvq_avg)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContex...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `append_req_sql`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
        std::unique_ptr<QueryContext> query_context = MakeQu...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `auto`

```
    }
    auto search_vec = [this](const std::string &index_name = "") {
        std::string search_req_sql;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `BaseTestParamStr`

```
                         TestIndexRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `block_size`

```
    {
        std::string create_index_sql = "create index idx2 on t1(c2) using bmp with (block_size=8, compress_type=compress)";
        std::unique_...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `bmp`

```
    {
        std::string create_index_sql = "create index idx2 on t1(c2) using bmp with (block_size=8, compress_type=compress)";
        std::unique_...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `bool`

```
        QueryResult query_result = query_context->Query(create_table_sql);
        bool ok = HandleQueryResult(query_result);
        EXPECT_TRUE(ok);
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `ColumnVector`

```
        {
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeI...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `class`

```

class TestIndexRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `col0`

```
        {
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeI...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `col1`

```
        {
            std::shared_ptr<ColumnVector> col1 = data_block->column_vectors[1];
            EXPECT_EQ(col1->GetValueByIndex(0), Value::MakeV...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `column_vectors`

```
        {
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeI...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `compress`

```
    {
        std::string create_index_sql = "create index idx2 on t1(c2) using bmp with (block_size=8, compress_type=compress)";
        std::unique_...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `compress_type`

```
    {
        std::string create_index_sql = "create index idx2 on t1(c2) using bmp with (block_size=8, compress_type=compress)";
        std::unique_...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `const`

```
    }
    auto search_vec = [this](const std::string &index_name = "") {
        std::string search_req_sql;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `create`

```
    {
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryCon...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `create_index_sql`

```
    {
        std::string create_index_sql = "create index idx1 on t1(c1)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `create_table_sql`

```
    {
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryCon...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## D

### `DataBlock`

```
        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `DataTable`

```

        DataTable *result_table = nullptr;
        bool ok = HandleQueryResult(query_result, &result_table);
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `data_block`

```
import :data_table;
import :data_block;
import :column_vector;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `data_blocks_`

```

        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `data_table`

```
import :query_result;
import :data_table;
import :data_block;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `def`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
        std::unique_ptr<QueryContext> query_context = MakeQu...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `drop`

```
        {
            std::string create_table_sql = "drop table t1";
            std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        bool ok = HandleQueryResult(query_result);
        EXPECT_TRUE(ok);
    }
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `ef_construction`

```
    {
        std::string create_index_sql = "create index idx1 on t1(c2) using hnsw with (M=16, ef_construction=200, metric=l2)";
        std::unique...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `else`

```
            search_req_sql = "select c1 from t1 search match vector (c2, [0.3, 0.3, 0.2, 0.2], 'float', 'l2', 1)";
        } else {
            search...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `embedding`

```
    {
        std::string create_table_sql = "create table t1(c1 int, c2 embedding(float, 4))";
        std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `empty`

```
        std::string search_req_sql;
        if (index_name.empty()) {
            search_req_sql = "select c1 from t1 search match vector (c2, [0.3, 0...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `emvb`

```
        if (use_index) {
            std::string create_index_sql = "create index idx1 on t1(c2) using emvb with(pq_subspace_num=4, pq_subspace_bits=8...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `encode`

```
    {
        std::string create_index_sql = "create index idx1 on t1(c2) using hnsw with (M=16, ef_construction=200, metric=l2,encode=lvq)";
        ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## F

### `false`

```
    };
    test(false);
    test(true);
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `float`

```
    {
        std::string create_table_sql = "create table t1(c1 int, c2 embedding(float, 4))";
        std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `from`

```
    {
        std::string search_req_sql = "select * from t1 where c1 > 1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `fulltext`

```

TEST_P(TestIndexRequest, fulltext_index_scan) {
    {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `fulltext_index_scan`

```

TEST_P(TestIndexRequest, fulltext_index_scan) {
    {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## G

### `GetValueByIndex`

```
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeInt(2));
  ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## H

### `HandleQueryResult`

```
        QueryResult query_result = query_context->Query(create_table_sql);
        bool ok = HandleQueryResult(query_result);
        EXPECT_TRUE(ok);
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `hnsw`

```
    {
        std::string create_index_sql = "create index idx1 on t1(c2) using hnsw with (M=16, ef_construction=200, metric=l2)";
        std::unique...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestIndexRequest,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `idx1`

```
    {
        std::string create_index_sql = "create index idx1 on t1(c1)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `idx2`

```
    {
        std::string create_index_sql = "create index idx2 on t1(c2) using fulltext";
        std::unique_ptr<QueryContext> query_context = MakeQ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `index`

```

module infinity_core:ut.index_request;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `index_name`

```
    }
    auto search_vec = [this](const std::string &index_name = "") {
        std::string search_req_sql;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `index_request`

```

module infinity_core:ut.index_request;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `index_scan`

```

TEST_P(TestIndexRequest, index_scan) {
    {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.index_request;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :query_context;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.index_request;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `insert`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
        std::unique_ptr<QueryContext> query_context = MakeQu...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `int`

```
    {
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryCon...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `into`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
        std::unique_ptr<QueryContext> query_context = MakeQu...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `ivf`

```
    {
        std::string create_index_sql = "create index idx2 on t1(c2) using ivf with (metric=l2)";
        std::unique_ptr<QueryContext> query_con...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `logger`

```
import :value;
import :logger;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `lvq`

```
    {
        std::string create_index_sql = "create index idx1 on t1(c2) using hnsw with (M=16, ef_construction=200, metric=l2,encode=lvq)";
        ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `lvq_avg`

```
    {
        std::string optimize_index_sql = "alter idx1 on t1 with(lvq_avg)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContex...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## M

### `MakeInt`

```
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeInt(2));
  ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `MakeQueryContext`

```
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext()...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `MakeVarchar`

```
            std::shared_ptr<ColumnVector> col1 = data_block->column_vectors[1];
            EXPECT_EQ(col1->GetValueByIndex(0), Value::MakeVarchar("de...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `match`

```
    {
        std::string search_req_sql = "select * from t1 search match text ('c2', 'def', 'topn=1')";
        std::unique_ptr<QueryContext> query_c...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `maxsim`

```
    auto search_tensor = [this] {
        std::string search_req_sql = "select c1 from t1 search match tensor(c2, [0.4,0.5,0.6,0.7], 'float', 'maxsim'...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `metric`

```
    {
        std::string create_index_sql = "create index idx1 on t1(c2) using hnsw with (M=16, ef_construction=200, metric=l2)";
        std::unique...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestIndexRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestIndexRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `NewRequestTest`

```

class TestIndexRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `nullptr`

```

        DataTable *result_table = nullptr;
        bool ok = HandleQueryResult(query_result, &result_table);
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `optimize_index_sql`

```
    {
        std::string optimize_index_sql = "alter idx1 on t1 with(lvq_avg)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContex...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `pq_subspace_bits`

```
        if (use_index) {
            std::string create_index_sql = "create index idx1 on t1(c2) using emvb with(pq_subspace_num=4, pq_subspace_bits=8...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `pq_subspace_num`

```
        if (use_index) {
            std::string create_index_sql = "create index idx1 on t1(c2) using emvb with(pq_subspace_num=4, pq_subspace_bits=8...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `protected`

```
class TestIndexRequest : public NewRequestTest {
protected:
};
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `public`

```

class TestIndexRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## Q

### `Query`

```
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext()...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `QueryContext`

```
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext()...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `QueryResult`

```
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
        QueryResult query_result = query_context->Query(create_table_sql);
 ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `query_context`

```
import :infinity_context;
import :query_context;
import :query_result;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `query_result`

```
import :query_context;
import :query_result;
import :data_table;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## R

### `request_test`

```
import :ut.base_test;
import :ut.request_test;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `result_table`

```

        DataTable *result_table = nullptr;
        bool ok = HandleQueryResult(query_result, &result_table);
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `search`

```
    {
        std::string search_req_sql = "select * from t1 where c1 > 1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `search_req_sql`

```
    {
        std::string search_req_sql = "select * from t1 where c1 > 1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `search_tensor`

```
TEST_P(TestIndexRequest, tensor_index_scan) {
    auto search_tensor = [this] {
        std::string search_req_sql = "select c1 from t1 search match t...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `search_vec`

```
    }
    auto search_vec = [this](const std::string &index_name = "") {
        std::string search_req_sql;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `select`

```
    {
        std::string search_req_sql = "select * from t1 where c1 > 1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `shared_ptr`

```
        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `size`

```

        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `sparse`

```

TEST_P(TestIndexRequest, sparse_index_scan) {
    {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `sparse_index_scan`

```

TEST_P(TestIndexRequest, sparse_index_scan) {
    {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `std`

```
    {
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryCon...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `string`

```
    {
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryCon...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestIndexRequest, index_scan) {
    {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `TestIndexRequest`

```

class TestIndexRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestIndexRequest,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `table`

```
import :query_result;
import :data_table;
import :data_block;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `tensor`

```

TEST_P(TestIndexRequest, tensor_index_scan) {
    auto search_tensor = [this] {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `tensor_index_scan`

```

TEST_P(TestIndexRequest, tensor_index_scan) {
    auto search_tensor = [this] {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `test_optimize_index`

```

TEST_P(TestIndexRequest, test_optimize_index) {
    {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `testing`

```
                         TestIndexRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `text`

```

import :infinity_context;
import :query_context;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `topn`

```
    {
        std::string search_req_sql = "select * from t1 search match text ('c2', 'def', 'topn=1')";
        std::unique_ptr<QueryContext> query_c...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `true`

```
    test(false);
    test(true);
}
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `unique_ptr`

```
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext()...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `use_index`

```
    };
    auto test = [&](bool use_index) {
        {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## V

### `Value`

```
                         TestIndexRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `Values`

```
                         TestIndexRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :logger;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `values`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc'), (2, 'def')";
        std::unique_ptr<QueryContext> query_context = MakeQu...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `varchar`

```
    {
        std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
        std::unique_ptr<QueryContext> query_context = MakeQueryCon...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `vector_index_scan`

```

TEST_P(TestIndexRequest, vector_index_scan) {
    {
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `where`

```
    {
        std::string search_req_sql = "select * from t1 where c1 > 1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_request_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_request_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
