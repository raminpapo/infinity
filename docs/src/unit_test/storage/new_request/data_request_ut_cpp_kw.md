# Keywords Index: data_request_ut.cpp

**Source:** `src/unit_test/storage/new_request/data_request_ut.cpp`
**Total Keywords:** 185

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `abc`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc')";

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `age`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `append_err_req_sql`

```
    {
        std::string append_err_req_sql = "insert into t2 values(1, 'abc')";

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `append_req_sql`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc')";

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `BaseTestParamStr`

```
                         TestDataRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `bool`

```
            QueryResult query_result = query_context->Query(create_table_sql);
            bool ok = HandleQueryResult(query_result);
            EXPE...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `bvecs`

```
//
// TEST_P(TestDataRequest, test_import_bvecs) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `ColumnVector`

```
        {
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeI...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `class`

```

class TestDataRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `col0`

```
        {
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeI...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `col1`

```
        {
            std::shared_ptr<ColumnVector> col1 = data_block->column_vectors[1];
            EXPECT_EQ(col1->GetValueByIndex(0), Value::MakeV...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `column_vectors`

```
        {
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeI...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `count`

```
//     {
//         std::string select_req_sql = "select count(*) from t1";
//         std::unique_ptr<QueryContext> query_context = MakeQueryContext(...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `create`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `create_table_sql`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `csr`

```
//
// TEST_P(TestDataRequest, test_import_csr) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `csv`

```
//
// TEST_P(TestDataRequest, test_import_csv) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## D

### `DataBlock`

```
        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `DataTable`

```

        DataTable *result_table = nullptr;
        bool ok = HandleQueryResult(query_result, &result_table);
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `data`

```

module infinity_core:ut.data_request;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `data_block`

```
import :data_table;
import :data_block;
import :column_vector;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `data_blocks_`

```

        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `data_request`

```

module infinity_core:ut.data_request;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `data_table`

```
import :query_result;
import :data_table;
import :data_block;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `def`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc'),(2, 'def')";
        std::unique_ptr<QueryContext> query_context = MakeQue...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `delete`

```

TEST_P(TestDataRequest, test_delete) {
    PrepareCreateTable();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `delete_req_sql`

```
    {
        std::string delete_req_sql = "delete from t1 where c1 = 1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `delimiter`

```
//     {
//         std::string import_table_sql = "copy t1 from 'test/data/csv/embedding_int_dim3.csv' with(delimiter ',', format csv)";
//         s...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        bool ok = HandleQueryResult(query_result);
        EXPECT_FALSE(ok);
    }
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            bool ok = HandleQueryResult(query_result);
            EXPECT_TRUE(ok);
        }
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `embedding`

```
//     {
//         std::string create_table_sql = "create table t1(c1 int, c2 embedding(int,3))";
//         std::unique_ptr<QueryContext> query_cont...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `embedding_column`

```
//     {
//         std::string create_table_sql = "create table t1(name varchar, age int, embedding_column embedding(int,5))";
//         std::unique...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `embedding_int_dim3`

```
//     {
//         std::string import_table_sql = "copy t1 from 'test/data/csv/embedding_int_dim3.csv' with(delimiter ',', format csv)";
//         s...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `export_csv_test`

```
//     {
//         std::string export_path = std::string(GetFullTmpDir()) + "/export_csv_test.csv";
//         std::string import_table_sql = fmt::fo...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `export_path`

```
//     {
//         std::string export_path = std::string(GetFullTmpDir()) + "/export_csv_test.csv";
//         std::string import_table_sql = fmt::fo...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `float`

```
//     {
//         std::string create_table_sql = "create table t1(c1 embedding(float,128))";
//         std::unique_ptr<QueryContext> query_context ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `fmt`

```
//         std::string export_path = std::string(GetFullTmpDir()) + "/export_csv_test.csv";
//         std::string import_table_sql = fmt::format("cop...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `format`

```
//     {
//         std::string import_table_sql = "copy t1 from 'test/data/csv/embedding_int_dim3.csv' with(delimiter ',', format csv)";
//         s...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `from`

```
    {
        std::string select_req_sql = "select * from t1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `fvecs`

```
//
// TEST_P(TestDataRequest, test_import_fvecs) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## G

### `GetFullTmpDir`

```
//     {
//         std::string export_path = std::string(GetFullTmpDir()) + "/export_csv_test.csv";
//         std::string import_table_sql = fmt::fo...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `GetValue`

```
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeInt(1));
  ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `GetValueByIndex`

```
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeInt(1));
  ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `gen_embedding`

```
//     {
//         std::string import_table_sql = "copy t1 from 'test/data/parquet/gen_embedding.parquet' with(format parquet)";
//         std::uniq...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## H

### `HandleQueryResult`

```
            QueryResult query_result = query_context->Query(create_table_sql);
            bool ok = HandleQueryResult(query_result);
            EXPE...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestDataRequest,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `import_table_sql`

```
//     {
//         std::string import_table_sql = "copy t1 from 'test/data/csv/embedding_int_dim3.csv' with(delimiter ',', format csv)";
//         s...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.data_request;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :query_context;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.data_request;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `insert`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc')";

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `int`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `into`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc')";

```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## J

### `json`

```
//
// TEST_P(TestDataRequest, test_import_json) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `jsonl`

```
//
// TEST_P(TestDataRequest, test_import_jsonl) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## M

### `MakeBigInt`

```
//         Value row_count = result_table->data_blocks_[0]->GetValue(0, 0);
//         EXPECT_EQ(row_count, Value::MakeBigInt(3));
//     }
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `MakeInt`

```
            std::shared_ptr<ColumnVector> col0 = data_block->column_vectors[0];
            EXPECT_EQ(col0->GetValueByIndex(0), Value::MakeInt(1));
  ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `MakeQueryContext`

```
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `MakeVarchar`

```
            std::shared_ptr<ColumnVector> col1 = data_block->column_vectors[1];
            EXPECT_EQ(col1->GetValueByIndex(0), Value::MakeVarchar("ab...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestDataRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestDataRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `NewRequestTest`

```

class TestDataRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `nullptr`

```

        DataTable *result_table = nullptr;
        bool ok = HandleQueryResult(query_result, &result_table);
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## P

### `PrepareCreateTable`

```
protected:
    void PrepareCreateTable() {
        {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `parquet`

```
//
// TEST_P(TestDataRequest, test_import_parquet) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `protected`

```
class TestDataRequest : public NewRequestTest {
protected:
    void PrepareCreateTable() {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `public`

```

class TestDataRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `pysdk_test`

```
//     {
//         std::string import_table_sql = "copy t1 from 'test/data/json/pysdk_test.json' with(format json)";
//         std::unique_ptr<Query...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## Q

### `Query`

```
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `QueryContext`

```
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `QueryResult`

```
            std::unique_ptr<QueryContext> query_context = MakeQueryContext();
            QueryResult query_result = query_context->Query(create_table...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `query_context`

```
import :infinity_context;
import :query_context;
import :query_result;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `query_result`

```
import :query_context;
import :query_result;
import :data_table;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## R

### `request_test`

```
import :ut.base_test;
import :ut.request_test;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `result_table`

```

        DataTable *result_table = nullptr;
        bool ok = HandleQueryResult(query_result, &result_table);
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `row_count`

```
//
//         Value row_count = result_table->data_blocks_[0]->GetValue(0, 0);
//         EXPECT_EQ(row_count, Value::MakeBigInt(3));
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `select`

```

TEST_P(TestDataRequest, test_select) {
    PrepareCreateTable();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `select_req_sql`

```
    {
        std::string select_req_sql = "select * from t1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `set`

```
//     {
//         std::string update_req_sql = "update t1 set c2 = 'xyz' where c1 = 1";
//         std::unique_ptr<QueryContext> query_context = Mak...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `shared_ptr`

```
        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `size`

```

        EXPECT_EQ(result_table->data_blocks_.size(), 1);
        std::shared_ptr<DataBlock> data_block = result_table->data_blocks_[0];
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `sparse`

```
//     {
//         std::string create_table_sql = "create table t1(c1 sparse(float,30000))";
//         std::unique_ptr<QueryContext> query_context =...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `std`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `string`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestDataRequest, test_append) {
    PrepareCreateTable();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `TestDataRequest`

```

class TestDataRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestDataRequest,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `table`

```
import :query_result;
import :data_table;
import :data_block;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_append`

```

TEST_P(TestDataRequest, test_append) {
    PrepareCreateTable();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_delete`

```

TEST_P(TestDataRequest, test_delete) {
    PrepareCreateTable();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_export_csv`

```
//
// TEST_P(TestDataRequest, test_export_csv) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_export_jsonl`

```
//
// TEST_P(TestDataRequest, test_export_jsonl) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_export_parquet`

```
//
// TEST_P(TestDataRequest, test_export_parquet) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_import_bvecs`

```
//
// TEST_P(TestDataRequest, test_import_bvecs) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_import_csr`

```
//
// TEST_P(TestDataRequest, test_import_csr) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_import_csv`

```
//
// TEST_P(TestDataRequest, test_import_csv) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_import_fvecs`

```
//
// TEST_P(TestDataRequest, test_import_fvecs) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_import_json`

```
//
// TEST_P(TestDataRequest, test_import_json) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_import_jsonl`

```
//
// TEST_P(TestDataRequest, test_import_jsonl) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_import_parquet`

```
//
// TEST_P(TestDataRequest, test_import_parquet) {
//     {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_jsonl`

```
//     {
//         std::string import_table_sql = "copy t1 from 'test/data/jsonl/test_jsonl.jsonl' with(format jsonl)";
//         std::unique_ptr<Qu...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_select`

```

TEST_P(TestDataRequest, test_select) {
    PrepareCreateTable();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `test_update`

```

// TEST_P(TestDataRequest, test_update) {
//     PrepareCreateTable();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `testing`

```
                         TestDataRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `third_party`

```
import :value;
import third_party;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `tinyint`

```
//     {
//         std::string create_table_sql = "create table t1(c1 embedding(unsigned tinyint,128))";
//         std::unique_ptr<QueryContext> que...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `unique_ptr`

```
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = MakeQueryC...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `unsigned`

```
//     {
//         std::string create_table_sql = "create table t1(c1 embedding(unsigned tinyint,128))";
//         std::unique_ptr<QueryContext> que...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `update`

```

// TEST_P(TestDataRequest, test_update) {
//     PrepareCreateTable();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `update_req_sql`

```
//     {
//         std::string update_req_sql = "update t1 set c2 = 'xyz' where c1 = 1";
//         std::unique_ptr<QueryContext> query_context = Mak...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## V

### `Value`

```
                         TestDataRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `Values`

```
                         TestDataRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import third_party;
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `values`

```
    {
        std::string append_req_sql = "insert into t1 values(1, 'abc')";

```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `varchar`

```
        {
            std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
            std::unique_ptr<QueryContext> query_context = ...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `void`

```
protected:
    void PrepareCreateTable() {
        {
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `where`

```
    {
        std::string delete_req_sql = "delete from t1 where c1 = 1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## X

### `xyz`

```
//     {
//         std::string update_req_sql = "update t1 set c2 = 'xyz' where c1 = 1";
//         std::unique_ptr<QueryContext> query_context = Mak...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_request_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_request_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
