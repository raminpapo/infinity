# Keywords Index: query_profiler_ut.cpp

**Source:** `src/unit_test/main/query_profiler_ut.cpp`
**Total Keywords:** 156

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `auto`

```
        std::string result(e.what());
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Invalid query phase in query profiler"...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :profiler;
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `before`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Can't start new query phase before current phase(Parser) is ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Can`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Can't start new query phase before current phase(Parser) is ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `CleanupDbDirs`

```
        infinity::InfinityContext::instance().UnInit();
        CleanupDbDirs();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `cases`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `catch`

```
        infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kInvalid);
    } catch (std::exception &e) {
        std::string result(e.wh...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `config_path`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `cout`

```

    //    std::cout << profiler.ToString() << std::endl;
}
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `current`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Can't start new query phase before current phase(Parser) is ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## D

### `Destroy`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `dirty`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Earlier`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Error`

```
        std::string result(e.what());
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Invalid query phase in query profiler"...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Execution`

```
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kTaskBuild), "TaskBuild");
    EXPECT_EQ(infinity::QueryProfiler::Quer...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Executor`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Query phase isn't started, yet");
    }
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `endif`

```
        infinity::GlobalResourceUsage::Init();
#endif
        std::shared_ptr<std::string> config_path = nullptr;
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `endl`

```

    //    std::cout << profiler.ToString() << std::endl;
}
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `exception`

```
import :infinity_context;
import :infinity_exception;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## F

### `false`

```
        infinity::InfinityContext::instance().InitPhase2();
        SetPrintStacktrace(false);
    }
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `finished`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Can't start new query phase before current phase(Parser) is ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `first`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## G

### `GetErrorMsg`

```
        std::string result(e.what());
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Invalid query phase in query profiler"...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `GetObjectCount`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `GetRawMemoryCount`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
     ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
        RemoveDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `InfinityContext`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Remove...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Init`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Remove...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `InitPhase1`

```
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::I...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `InitPhase2`

```
        infinity::InfinityContext::instance().InitPhase1(config_path);
        infinity::InfinityContext::instance().InitPhase2();
        SetPrintSta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Invalid`

```
    try {
        infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kInvalid);
    } catch (std::exception &e) {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `ifdef`

```
        RemoveDbDirs();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :profiler;
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.query_profiler;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `infinity_context`

```
import :profiler;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.query_profiler;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `instance`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `isn`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Query phase isn't started, yet");
    }
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `LogicalPlan`

```
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kParser), "Parser");
    EXPECT_EQ(infinity::QueryProfiler::QueryPhase...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `leave`

```
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instanc...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class QueryProfilerTest : public BaseTest {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `new`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Can't start new query phase before current phase(Parser) is ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `nullptr`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## O

### `Optimizer`

```
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kLogicalPlan), "LogicalPlan");
    EXPECT_EQ(infinity::QueryProfiler::...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `OptimizerRule1`

```
    profiler.StartPhase(infinity::QueryPhase::kOptimizer);
    profiler.optimizer().StartRule("OptimizerRule1");
    profiler.optimizer().StopRule();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `OptimizerRule2`

```
    profiler.optimizer().StopRule();
    profiler.optimizer().StartRule("OptimizerRule2");
    profiler.optimizer().StopRule();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `OptimizerRule3`

```
    profiler.optimizer().StopRule();
    profiler.optimizer().StartRule("OptimizerRule3");
    profiler.optimizer().StopRule();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `OptimizerRule4`

```
    profiler.optimizer().StopRule();
    profiler.optimizer().StartRule("OptimizerRule4");
    profiler.optimizer().StopRule();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `optimizer`

```
    profiler.StartPhase(infinity::QueryPhase::kOptimizer);
    profiler.optimizer().StartRule("OptimizerRule1");
    profiler.optimizer().StopRule();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `override`

```
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## P

### `Parser`

```
TEST_F(QueryProfilerTest, test1) {
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kParser), "Parser");
    EXPECT_EQ(...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `PhysicalPlan`

```
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kOptimizer), "Optimizer");
    EXPECT_EQ(infinity::QueryProfiler::Quer...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `PipelineBuild`

```
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kPhysicalPlan), "PhysicalPlan");
    EXPECT_EQ(infinity::QueryProfiler...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `phase`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Invalid query phase in query profiler");
    }
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `profiler`

```

module infinity_core:ut.query_profiler;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## Q

### `Query`

```
using namespace infinity;
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `QueryPhase`

```
TEST_F(QueryProfilerTest, test1) {
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kParser), "Parser");
    EXPECT_EQ(...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `QueryPhaseToString`

```
TEST_F(QueryProfilerTest, test1) {
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kParser), "Parser");
    EXPECT_EQ(...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `QueryProfiler`

```
using namespace infinity;
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `QueryProfilerTest`

```
using namespace infinity;
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `query`

```

module infinity_core:ut.query_profiler;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `query_profiler`

```

module infinity_core:ut.query_profiler;

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## R

### `RemoveDbDirs`

```
        infinity::InfinityContext::instance().UnInit();
        RemoveDbDirs();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `result`

```
    } catch (std::exception &e) {
        std::string result(e.what());
        auto sub = infinity::GetErrorMsg(result);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `SetPrintStacktrace`

```
        infinity::InfinityContext::instance().InitPhase2();
        SetPrintStacktrace(false);
    }
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `SetUp`

```
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `StartPhase`

```
    try {
        profiler.StartPhase(infinity::QueryPhase::kParser);
        profiler.StartPhase(infinity::QueryPhase::kLogicalPlan);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `StartRule`

```
    profiler.StartPhase(infinity::QueryPhase::kOptimizer);
    profiler.optimizer().StartRule("OptimizerRule1");
    profiler.optimizer().StopRule();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `StopPhase`

```
    try {
        profiler.StopPhase(infinity::QueryPhase::kParser);
    } catch (std::exception &e) {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `StopRule`

```
    profiler.optimizer().StartRule("OptimizerRule1");
    profiler.optimizer().StopRule();
    profiler.optimizer().StartRule("OptimizerRule2");
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `shared_ptr`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `start`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Query phase isn't started, yet");
    }
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `started`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Query phase isn't started, yet");
    }
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `std`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `string`

```
#endif
        std::shared_ptr<std::string> config_path = nullptr;
        infinity::InfinityContext::instance().InitPhase1(config_path);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `sub`

```
        std::string result(e.what());
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Invalid query phase in query profiler"...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(QueryProfilerTest, test1) {
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kParser), "Parser");
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `TaskBuild`

```
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kPipelineBuild), "PipelineBuild");
    EXPECT_EQ(infinity::QueryProfil...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
        infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `ToString`

```
TEST_F(QueryProfilerTest, test1) {
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kParser), "Parser");
    EXPECT_EQ(...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `test1`

```

TEST_F(QueryProfilerTest, test1) {
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kParser), "Parser");
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `test2`

```

TEST_F(QueryProfilerTest, test2) {
    infinity::QueryProfiler profiler;
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `test3`

```

TEST_F(QueryProfilerTest, test3) {
    infinity::QueryProfiler profiler;
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `try`

```
    EXPECT_EQ(infinity::QueryProfiler::QueryPhaseToString(infinity::QueryPhase::kExecution), "Execution");
    try {
        infinity::QueryProfiler::...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## U

### `UnInit`

```
        // Earlier cases may leave a dirty infinity instance. Destroy it first.
        infinity::InfinityContext::instance().UnInit();
        Remove...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class QueryProfilerTest : public BaseTest {
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `usleep`

```
    profiler.StartPhase(infinity::QueryPhase::kParser);
    usleep(1000);
    profiler.StopPhase(infinity::QueryPhase::kParser);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `void`

```
class QueryProfilerTest : public BaseTest {
    void SetUp() override {
        // Earlier cases may leave a dirty infinity instance. Destroy it first...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `what`

```
    } catch (std::exception &e) {
        std::string result(e.what());
        auto sub = infinity::GetErrorMsg(result);
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `yet`

```
        auto sub = infinity::GetErrorMsg(result);
        EXPECT_EQ(sub, "Executor Error: Query phase isn't started, yet");
    }
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_profiler_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
