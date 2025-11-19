# Keywords Index: logical_planner_ut_nimpl.cpp

**Source:** `src/unit_test/planner/logical_planner_ut_nimpl.cpp`
**Total Keywords:** 104

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `abs`

```
    {
        const String sql_text = "select abs(b) from t1;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `BaseTest`

```
#if 0
class LogicalPlannerTest : public BaseTest {};

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.sql_runner;
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `bigint`

```

    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `class`

```
#if 0
class LogicalPlannerTest : public BaseTest {};

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `const`

```
    {
        const String sql_text = "select * from t1;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `count`

```
    {
        const String sql_text = "select sum(b), count(a) from t1;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `create`

```

    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## E

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
        const String sql_text = "select sum(b), b from t1 group by a;";
        EXPECT_THROW_WITHOUT_STACKTRACE(SQLRunner::Run(sql_text, true), Unreco...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `endif`

```
    }
#endif
    {
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## F

### `false`

```

    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `from`

```
    {
        const String sql_text = "select * from t1;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## G

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `group`

```
    {
        const String sql_text = "select a, b from t1 group by a, b;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.sql_runner;
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.logical_planner;

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.logical_planner;

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `infinity_exception`

```
import :ut.sql_runner;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `insert`

```
    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
    SQLRunner::Run("inse...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `into`

```
    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
    SQLRunner::Run("inse...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `LogicalPlannerTest`

```
#if 0
class LogicalPlannerTest : public BaseTest {};

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `logical_planner`

```

module infinity_core:ut.logical_planner;

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## N

### `namespace`

```
TEST_F(LogicalPlannerTest, test1) {
    using namespace infinity;

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `order`

```
    {
        const String sql_text = "select a+1 from t1 order by b;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `public`

```
#if 0
class LogicalPlannerTest : public BaseTest {};

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## R

### `Run`

```

    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## S

### `SQLRunner`

```

    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `String`

```
    {
        const String sql_text = "select * from t1;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `select`

```
    {
        const String sql_text = "select * from t1;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `show`

```
    SQLRunner::Run("insert into t3 values(15, 35);", false);
    SQLRunner::Run("show tables;", false);
#if 1
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `sql_runner`

```
import :ut.base_test;
import :ut.sql_runner;
import :infinity_exception;
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `sql_text`

```
    {
        const String sql_text = "select * from t1;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `sum`

```
    {
        const String sql_text = "select sum(b), b from t1 group by a;";
        EXPECT_THROW_WITHOUT_STACKTRACE(SQLRunner::Run(sql_text, true), ...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(LogicalPlannerTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `table`

```

    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `tables`

```
    SQLRunner::Run("insert into t3 values(15, 35);", false);
    SQLRunner::Run("show tables;", false);
#if 1
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `test1`

```

TEST_F(LogicalPlannerTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `true`

```
        const String sql_text = "select * from t1;";
        SQLRunner::Run(sql_text, true);
    }
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `UnrecoverableException`

```
        const String sql_text = "select sum(b), b from t1 group by a;";
        EXPECT_THROW_WITHOUT_STACKTRACE(SQLRunner::Run(sql_text, true), Unreco...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `using`

```
TEST_F(LogicalPlannerTest, test1) {
    using namespace infinity;

```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `values`

```
    SQLRunner::Run("create table t1(a bigint, b bigint);", false);
    SQLRunner::Run("insert into t1 values(1, 2);", false);
    SQLRunner::Run("inse...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `where`

```
    {
        const String sql_text = "select * from t1, t2, t3 where t1.a < 3;";
        SQLRunner::Run(sql_text, true);
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_planner_ut_nimpl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
