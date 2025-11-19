# Keywords Index: fragment_ut.cpp

**Source:** `src/unit_test/executor/pipeline/fragment_ut.cpp`
**Total Keywords:** 144

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `auto`

```
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class FragmentTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.sql_runner;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `bigint`

```
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `bit`

```
    EXPECT_EQ(result3->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result4 = SQLRunner::Run("create table t3(c1 embedding(bit,10))", t...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `CleanupDbDirs`

```
        infinity::InfinityContext::instance().UnInit();
        CleanupDbDirs();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `cases`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class FragmentTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `column_count`

```
    auto result7 = SQLRunner::Run("show tables", true);
    EXPECT_EQ(result7->definition_ptr_->column_count(), 8u);
    auto result8 = SQLRunner::Run...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `columns`

```
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "OK");
    au...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `config_path`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `create`

```
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## D

### `DDL`

```
    using namespace infinity;
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Destroy`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `database`

```
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result1 = SQLRunner::Run("create database db1", true);
    EXPECT_E...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `db1`

```
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result1 = SQLRunner::Run("create database db1", true);
    EXPECT_E...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `definition_ptr_`

```
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "OK");
    au...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `dirty`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `drop`

```
    EXPECT_EQ(result4->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result5 = SQLRunner::Run("drop database db1", true);
    EXPECT_EQ(...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Earlier`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `embedding`

```
    EXPECT_EQ(result3->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result4 = SQLRunner::Run("create table t3(c1 embedding(bit,10))", t...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `endif`

```
        infinity::GlobalResourceUsage::Init();
#endif
        std::shared_ptr<std::string> config_path = nullptr;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## F

### `FragmentTest`

```
using namespace infinity;
class FragmentTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `first`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `fragment`

```

module infinity_core:ut.fragment;

```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `from`

```
    /// SPJ
    //    SQLRunner::Run("select * from t1 where a = 1", true);
    //    SQLRunner::Run("select a+1 from t1", true);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## G

### `GetObjectCount`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `GetRawMemoryCount`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
     ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `get`

```
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "OK");
    au...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
        BaseTest::RemoveDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `InfinityContext`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        BaseTe...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Init`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        BaseTe...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `InitPhase1`

```
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::I...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();
    }
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `ifdef`

```
        BaseTest::RemoveDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.sql_runner;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.fragment;

```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.fragment;

```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.sql_runner;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `instance`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `leave`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## N

### `name_`

```
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "OK");
    au...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class FragmentTest : public BaseTest {
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `nullptr`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `override`

```
class FragmentTest : public BaseTest {
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class FragmentTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## R

### `RemoveDbDirs`

```
        BaseTest::SetUp();
        BaseTest::RemoveDbDirs();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Run`

```
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result0`

```
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result1`

```
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result1 = SQLRunner::Run("create database db1", true);
    EXPECT_E...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result10`

```
    EXPECT_EQ(result9->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result10 = SQLRunner::Run("drop table t2", true);
    EXPECT_EQ(res...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result2`

```
    EXPECT_EQ(result1->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result2 = SQLRunner::Run("create table db1.t1(a bigint)", true);
  ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result3`

```
    EXPECT_EQ(result2->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result3 = SQLRunner::Run("create table t2(a bigint)", true);
    EX...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result4`

```
    EXPECT_EQ(result3->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result4 = SQLRunner::Run("create table t3(c1 embedding(bit,10))", t...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result5`

```
    EXPECT_EQ(result4->definition_ptr_.get()->columns()[0]->name_, "OK");
    auto result5 = SQLRunner::Run("drop database db1", true);
    EXPECT_EQ(...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result6`

```
    /// DDL
    auto result6 = SQLRunner::Run("drop table t1", true);
    EXPECT_EQ(result6->definition_ptr_.get()->columns()[0]->name_, "OK");
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result7`

```
    /// Show
    auto result7 = SQLRunner::Run("show tables", true);
    EXPECT_EQ(result7->definition_ptr_->column_count(), 8u);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result8`

```
    EXPECT_EQ(result7->definition_ptr_->column_count(), 8u);
    auto result8 = SQLRunner::Run("show table t2", true);
    EXPECT_EQ(result8->definiti...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `result9`

```
    /// DDL
    auto result9 = SQLRunner::Run("drop table t3", true);
    EXPECT_EQ(result9->definition_ptr_.get()->columns()[0]->name_, "OK");
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## S

### `SPJ`

```

    /// SPJ
    //    SQLRunner::Run("select * from t1 where a = 1", true);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `SQLRunner`

```
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `SetUp`

```
class FragmentTest : public BaseTest {
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Show`

```

    /// Show
    auto result7 = SQLRunner::Run("show tables", true);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `select`

```
    /// SPJ
    //    SQLRunner::Run("select * from t1 where a = 1", true);
    //    SQLRunner::Run("select a+1 from t1", true);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `shared_ptr`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `show`

```
    /// Show
    auto result7 = SQLRunner::Run("show tables", true);
    EXPECT_EQ(result7->definition_ptr_->column_count(), 8u);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `sql_runner`

```
import :ut.base_test;
import :ut.sql_runner;
import :infinity_exception;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `std`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `string`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(FragmentTest, test_build_fragment) {
    using namespace infinity;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `table`

```
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `tables`

```
    /// Show
    auto result7 = SQLRunner::Run("show tables", true);
    EXPECT_EQ(result7->definition_ptr_->column_count(), 8u);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `test_build_fragment`

```

TEST_F(FragmentTest, test_build_fragment) {
    using namespace infinity;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `true`

```
    /// DDL
    auto result0 = SQLRunner::Run("create table t1(a bigint)", true);
    EXPECT_EQ(result0->definition_ptr_.get()->columns()[0]->name_, "...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## U

### `UnInit`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        BaseTe...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class FragmentTest : public BaseTest {
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `void`

```
class FragmentTest : public BaseTest {
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `where`

```
    /// SPJ
    //    SQLRunner::Run("select * from t1 where a = 1", true);
    //    SQLRunner::Run("select a+1 from t1", true);
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
