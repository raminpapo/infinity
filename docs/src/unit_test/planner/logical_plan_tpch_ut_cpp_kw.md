# Keywords Index: logical_plan_tpch_ut.cpp

**Source:** `src/unit_test/planner/logical_plan_tpch_ut.cpp`
**Total Keywords:** 112

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class LogicalPlannerTpchTest : public BaseTest {};

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `CUSTOMER`

```

    // Insert CUSTOMER table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `Create`

```

    // Create tables;
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `c_str`

```
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/create.sql";
        std::ifstream t(ddl_sql.c_str());
        std::string input_sq...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `char`

```
        std::ifstream t(ddl_sql.c_str());
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
      ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class LogicalPlannerTpchTest : public BaseTest {};

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `create`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/create.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## D

### `DROP`

```

    // DROP tables;
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `ddl_sql`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/create.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `drop`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/drop.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## F

### `false`

```
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
        SQLRunner::Run(input_sql, false);
    }
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `Insert`

```

    // Insert CUSTOMER table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `ifstream`

```
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/create.sql";
        std::ifstream t(ddl_sql.c_str());
        std::string input_sq...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.logical_plan_tpch;

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.logical_plan_tpch;

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `input_sql`

```
        std::ifstream t(ddl_sql.c_str());
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
      ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `insert_customer`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/insert_customer.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `insert_lineitem`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/insert_lineitem.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `insert_nation`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/insert_nation.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `insert_orders`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/insert_orders.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `insert_parts`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/insert_parts.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `insert_partsupp`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/insert_partsupp.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `insert_region`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/insert_region.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `insert_supplier`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/insert_supplier.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `istreambuf_iterator`

```
        std::ifstream t(ddl_sql.c_str());
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
      ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `LINEITEM`

```
    }
    // Insert LINEITEM table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `LogicalPlannerTpchTest`

```
using namespace infinity;
class LogicalPlannerTpchTest : public BaseTest {};

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `logical_plan_tpch`

```

module infinity_core:ut.logical_plan_tpch;

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## N

### `NATION`

```
    }
    // Insert NATION table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `namespace`

```
#if 0
using namespace infinity;
class LogicalPlannerTpchTest : public BaseTest {};
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## O

### `ORDERS`

```

    // Insert ORDERS table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## P

### `PARTS`

```

    // Insert PARTS table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `PARTSUPP`

```

    // Insert PARTSUPP table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class LogicalPlannerTpchTest : public BaseTest {};

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## Q

### `q01`

```
        // Q1
        std::string sql_text = std::string(TEST_DATA_PATH) + "/tpch/q01.sql";
        std::ifstream t(sql_text.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `q06`

```
        // Q6
        std::string sql_text = std::string(TEST_DATA_PATH) + "/tpch/q06.sql";
        std::ifstream t(sql_text.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## R

### `REGION`

```

    // Insert REGION table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `Run`

```
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
        SQLRunner::Run(input_sql, false);
    }
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## S

### `SQLRunner`

```
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
        SQLRunner::Run(input_sql, false);
    }
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `SUPPLIER`

```

    // Insert SUPPLIER table
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `Show`

```

    // Show tables
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `show`

```
    {
        SQLRunner::Run("show tables;", false);
    }
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `sql`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/create.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `sql_text`

```
        // Q1
        std::string sql_text = std::string(TEST_DATA_PATH) + "/tpch/q01.sql";
        std::ifstream t(sql_text.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `std`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/create.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `string`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/create.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## T

### `TEST_DATA_PATH`

```
    {
        std::string ddl_sql = std::string(TEST_DATA_PATH) + "/tpch/create.sql";
        std::ifstream t(ddl_sql.c_str());
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `TEST_F`

```

TEST_F(LogicalPlannerTpchTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `table`

```

    // Create tables;
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `tables`

```

    // Create tables;
    {
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `test1`

```

TEST_F(LogicalPlannerTpchTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `tpch`

```

module infinity_core:ut.logical_plan_tpch;

```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `using`

```
#if 0
using namespace infinity;
class LogicalPlannerTpchTest : public BaseTest {};
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_plan_tpch_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
