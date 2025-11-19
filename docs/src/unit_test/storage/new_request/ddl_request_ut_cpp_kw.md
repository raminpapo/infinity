# Keywords Index: ddl_request_ut.cpp

**Source:** `src/unit_test/storage/new_request/ddl_request_ut.cpp`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `add`

```

TEST_P(TestDDLRequest, test_add_column) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `add_column_sql`

```
    }
    std::string add_column_sql = "alter table t1 add column (c3 int default 0)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `alter`

```
    }
    std::string add_column_sql = "alter table t1 add column (c3 int default 0)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `BaseTestParamStr`

```
                         TestDDLRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `bool`

```
        QueryResult query_result = query_context->Query(create_db_sql);
        bool ok = HandleQueryResult(query_result);
        EXPECT_TRUE(ok);
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `class`

```

class TestDDLRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `column`

```

TEST_P(TestDDLRequest, test_add_column) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `create`

```

TEST_P(TestDDLRequest, test_create_db) {
    std::string create_db_sql = "create database db1";
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `create_db_sql`

```
TEST_P(TestDDLRequest, test_create_db) {
    std::string create_db_sql = "create database db1";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `create_index_sql`

```
    }
    std::string create_index_sql = "create index idx1 on t1 (c1)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `create_table_sql`

```
TEST_P(TestDDLRequest, test_create_table) {
    std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## D

### `database`

```
TEST_P(TestDDLRequest, test_create_db) {
    std::string create_db_sql = "create database db1";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `db1`

```
TEST_P(TestDDLRequest, test_create_db) {
    std::string create_db_sql = "create database db1";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `db2`

```
    {
        std::string use_db_sql = "use db2";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `ddl_request`

```

module infinity_core:ut.ddl_request;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `default`

```
    }
    std::string add_column_sql = "alter table t1 add column (c3 int default 0)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `drop`

```

TEST_P(TestDDLRequest, test_drop_db) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `drop_column_sql`

```
    }
    std::string drop_column_sql = "alter table t1 drop column (c1)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `drop_db_sql`

```
    }
    std::string drop_db_sql = "drop database db1";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `drop_index_sql`

```
    }
    std::string drop_index_sql = "drop index idx1 on t1";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `drop_table_sql`

```
    }
    std::string drop_table_sql = "drop table t1";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## E

### `EXPECT_FALSE`

```
        bool ok = HandleQueryResult(query_result);
        EXPECT_FALSE(ok);
    }
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        bool ok = HandleQueryResult(query_result);
        EXPECT_TRUE(ok);
    }
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## H

### `HandleQueryResult`

```
        QueryResult query_result = query_context->Query(create_db_sql);
        bool ok = HandleQueryResult(query_result);
        EXPECT_TRUE(ok);
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestDDLRequest,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `idx1`

```
    }
    std::string create_index_sql = "create index idx1 on t1 (c1)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.request_test;
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `index`

```

TEST_P(TestDDLRequest, test_create_index) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.ddl_request;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :query_context;
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.ddl_request;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `int`

```
TEST_P(TestDDLRequest, test_create_table) {
    std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## M

### `MakeQueryContext`

```
    {
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
        QueryResult query_result = query_context->Query(create_db_sql)...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestDDLRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestDDLRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `NewRequestTest`

```

class TestDDLRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `protected`

```
class TestDDLRequest : public NewRequestTest {
protected:
};
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `public`

```

class TestDDLRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## Q

### `Query`

```
    {
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
        QueryResult query_result = query_context->Query(create_db_sql)...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `QueryContext`

```
    {
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
        QueryResult query_result = query_context->Query(create_db_sql)...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `QueryResult`

```
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
        QueryResult query_result = query_context->Query(create_db_sql);
    ...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `query_context`

```
import :infinity_context;
import :query_context;
import :query_result;
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `query_result`

```
import :query_context;
import :query_result;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## R

### `request_test`

```
import :ut.base_test;
import :ut.request_test;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `same`

```
    }
    { // create table with same name
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `std`

```
TEST_P(TestDDLRequest, test_create_db) {
    std::string create_db_sql = "create database db1";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `string`

```
TEST_P(TestDDLRequest, test_create_db) {
    std::string create_db_sql = "create database db1";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestDDLRequest, test_create_db) {
    std::string create_db_sql = "create database db1";
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `TestDDLRequest`

```

class TestDDLRequest : public NewRequestTest {
protected:
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestDDLRequest,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `table`

```

TEST_P(TestDDLRequest, test_create_table) {
    std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_add_column`

```

TEST_P(TestDDLRequest, test_add_column) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_create_db`

```

TEST_P(TestDDLRequest, test_create_db) {
    std::string create_db_sql = "create database db1";
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_create_index`

```

TEST_P(TestDDLRequest, test_create_index) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_create_table`

```

TEST_P(TestDDLRequest, test_create_table) {
    std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_drop_column`

```

TEST_P(TestDDLRequest, test_drop_column) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_drop_db`

```

TEST_P(TestDDLRequest, test_drop_db) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_drop_index`

```

TEST_P(TestDDLRequest, test_drop_index) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_drop_table`

```

TEST_P(TestDDLRequest, test_drop_table) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `test_use_schema`

```

TEST_P(TestDDLRequest, test_use_schema) {
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `testing`

```
                         TestDDLRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `unique_ptr`

```
    {
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
        QueryResult query_result = query_context->Query(create_db_sql)...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `use_db_sql`

```
    {
        std::string use_db_sql = "use db1";
        std::unique_ptr<QueryContext> query_context = MakeQueryContext();
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## V

### `Values`

```
                         TestDDLRequest,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `varchar`

```
TEST_P(TestDDLRequest, test_create_table) {
    std::string create_table_sql = "create table t1(c1 int, c2 varchar)";
    {
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ddl_request_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
