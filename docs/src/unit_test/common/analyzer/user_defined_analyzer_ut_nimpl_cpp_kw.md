# Keywords Index: user_defined_analyzer_ut_nimpl.cpp

**Source:** `src/unit_test/common/analyzer/user_defined_analyzer_ut_nimpl.cpp`
**Total Keywords:** 110

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `Analyze`

```

class UserDefinedAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `analyzer`

```

module infinity_core:ut.user_defined_analyzer;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `auto`

```
    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 t...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `BaseTest`

```

class UserDefinedAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :status;
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `c_str`

```
    EXPECT_TRUE(status.ok());
    EXPECT_STREQ(term_vector[0].c_str(), "text1");
    EXPECT_STREQ(term_vector[1].c_str(), "text2");
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `class`

```

class UserDefinedAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `code`

```
    auto [term_vector, status] = analyzer.Analyze("");
    EXPECT_EQ(status.code(), ErrorCode::kFailToRunPython);
    PythonInstance::UnInit();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    auto [term_vector, status] = analyzer.Analyze("");
    EXPECT_EQ(status.code(), ErrorCode::kFailToRunPython);
    PythonInstance::UnInit();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `EXPECT_STREQ`

```
    EXPECT_TRUE(status.ok());
    EXPECT_STREQ(term_vector[0].c_str(), "text1");
    EXPECT_STREQ(term_vector[1].c_str(), "text2");
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `EXPECT_TRUE`

```
    auto [term_vector, status] = analyzer.Analyze("text1 text2 text3");
    EXPECT_TRUE(status.ok());
    EXPECT_STREQ(term_vector[0].c_str(), "text1"...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `ErrorCode`

```
    auto [term_vector, status] = analyzer.Analyze("");
    EXPECT_EQ(status.code(), ErrorCode::kFailToRunPython);
    PythonInstance::UnInit();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `Init`

```
TEST_F(UserDefinedAnalyzerTest, test1) {
    PythonInstance::Init();

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :status;
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.user_defined_analyzer;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.user_defined_analyzer;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## J

### `join`

```
    for (size_t i = 0; i < thread_count; ++i) {
        threads[i].join();
    }
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## N

### `namespace`

```
#if 0
using namespace infinity;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## P

### `PythonInstance`

```
TEST_F(UserDefinedAnalyzerTest, test1) {
    PythonInstance::Init();

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `public`

```

class UserDefinedAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `push_back`

```
    for (size_t i = 0; i < thread_count; ++i) {
        threads.push_back(std::thread([&] {
            UserDefinedAnalyzer analyzer(std::string(test_...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `python_instance`

```
import :user_defined_analyzer;
import :python_instance;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `scripts`

```

    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `size_t`

```

    size_t thread_count = 1;
    std::vector<std::thread> threads;
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `status`

```
import :ut.base_test;
import :status;
import :user_defined_analyzer;
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `std`

```

    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `string`

```

    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(UserDefinedAnalyzerTest, test1) {
    PythonInstance::Init();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `term_vector`

```
    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 t...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `test1`

```

TEST_F(UserDefinedAnalyzerTest, test1) {
    PythonInstance::Init();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `test2`

```

TEST_F(UserDefinedAnalyzerTest, test2) {
    PythonInstance::Init();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `test3`

```

TEST_F(UserDefinedAnalyzerTest, test3) {
    PythonInstance::Init();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `test4`

```

TEST_F(UserDefinedAnalyzerTest, test4) {
    PythonInstance::Init();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `test5`

```

TEST_F(UserDefinedAnalyzerTest, test5) {
    PythonInstance::Init();
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `test_data_path`

```

    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `text1`

```
    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 t...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `text2`

```
    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 t...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `text3`

```
    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 t...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `thread`

```

    size_t thread_count = 1;
    std::vector<std::thread> threads;
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `thread_count`

```

    size_t thread_count = 1;
    std::vector<std::thread> threads;
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `threads`

```
    size_t thread_count = 1;
    std::vector<std::thread> threads;
    threads.reserve(thread_count);
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## U

### `UnInit`

```

    PythonInstance::UnInit();
}
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `UserDefinedAnalyzer`

```

class UserDefinedAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `UserDefinedAnalyzerTest`

```

class UserDefinedAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `uda1`

```

    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 ...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `uda2`

```
    PythonInstance::Init();
    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda2.py");
    auto [term_vector, status] = ana...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `uda3`

```
    PythonInstance::Init();
    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda3.py");
    auto [term_vector, status] = ana...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `uda4`

```

    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda4.py");

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `user_defined_analyzer`

```

module infinity_core:ut.user_defined_analyzer;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `using`

```
#if 0
using namespace infinity;

```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `vector`

```
    UserDefinedAnalyzer analyzer(std::string(test_data_path()) + "/scripts/uda1.py");
    auto [term_vector, status] = analyzer.Analyze("text1 text2 t...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](user_defined_analyzer_ut_nimpl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
