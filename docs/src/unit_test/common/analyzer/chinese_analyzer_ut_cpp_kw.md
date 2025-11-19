# Keywords Index: chinese_analyzer_ut.cpp

**Source:** `src/unit_test/common/analyzer/chinese_analyzer_ut.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `Analyze`

```

class ChineseAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `actual`

```
    std::error_code ec;
    // Resolve the symlink to get the actual path
    executablePath = fs::canonical(executablePath, ec);
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `analyzer`

```

module infinity_core:ut.chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `analyzer2`

```

    ChineseAnalyzer analyzer2(analyzer);
    analyzer2.SetCutGrain(CutGrain::kFine);
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `auto`

```

    for (auto &query : queries) {
        TermList term_list;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `awesome`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `BaseTest`

```

class ChineseAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :term;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `ChineseAnalyzer`

```

class ChineseAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `ChineseAnalyzerTest`

```

class ChineseAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `CutGrain`

```
    ChineseAnalyzer analyzer2(analyzer);
    analyzer2.SetCutGrain(CutGrain::kFine);

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `canonical`

```
    // Resolve the symlink to get the actual path
    executablePath = fs::canonical(executablePath, ec);
    if (ec) {
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `card`

```
    std::vector<std::string> queries = {
        R"#(graphic card)#",
        R"#(graphics card)#",
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `cerr`

```
    if (ec) {
        std::cerr << "Error resolving the path: " << executablePath << " " << ec.message() << std::endl;
        return;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `chinese_analyzer`

```

module infinity_core:ut.chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `class`

```

class ChineseAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `cout`

```
        analyzer.Analyze(query, term_list);
        //        std::cout << "Text #" << query << "# parsed as:" << std::endl;
        //        for (un...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## D

### `devices`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `directory`

```
    if (!fs::exists(ROOT_PATH)) {
        std::cerr << "Resource directory doesn't exist: " << ROOT_PATH << std::endl;
        return;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `doesn`

```
    if (!fs::exists(ROOT_PATH)) {
        std::cerr << "Resource directory doesn't exist: " << ROOT_PATH << std::endl;
        return;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## E

### `Error`

```
    if (ec) {
        std::cerr << "Error resolving the path: " << executablePath << " " << ec.message() << std::endl;
        return;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `endl`

```
    if (ec) {
        std::cerr << "Error resolving the path: " << executablePath << " " << ec.message() << std::endl;
        return;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `error_code`

```
    fs::path executablePath = "/proc/self/exe";
    std::error_code ec;
    // Resolve the symlink to get the actual path
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `exe`

```
TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
    fs::path executablePath = "/proc/self/...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `executable`

```
TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
    fs::path executablePath = "/proc/self/...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `exist`

```

    if (!fs::exists(ROOT_PATH)) {
        std::cerr << "Resource directory doesn't exist: " << ROOT_PATH << std::endl;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `exists`

```

    if (!fs::exists(ROOT_PATH)) {
        std::cerr << "Resource directory doesn't exist: " << ROOT_PATH << std::endl;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## G

### `Get`

```
TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
    fs::path executablePath = "/proc/self/...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `get`

```
    std::error_code ec;
    // Resolve the symlink to get the actual path
    executablePath = fs::canonical(executablePath, ec);
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `graphic`

```
    std::vector<std::string> queries = {
        R"#(graphic card)#",
        R"#(graphics card)#",
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `graphics`

```
        R"#(graphic card)#",
        R"#(graphics card)#",
        R"#(南京市长江大桥)#",
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## H

### `happily`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `hardware`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `high`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :term;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `keyboard`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `Load`

```
    ChineseAnalyzer analyzer(ROOT_PATH.string());
    analyzer.Load();
    std::vector<std::string> queries = {
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `message`

```
    if (ec) {
        std::cerr << "Error resolving the path: " << executablePath << " " << ec.message() << std::endl;
        return;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `motherboard`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `mouse`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## P

### `parent_path`

```

    fs::path ROOT_PATH = executablePath.parent_path().parent_path().parent_path().parent_path() / "resource";
    //    std::cerr << "ROOT_PATH: " <<...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `parsed`

```
        analyzer.Analyze(query, term_list);
        //        std::cout << "Text #" << query << "# parsed as:" << std::endl;
        //        for (un...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `path`

```
TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
    fs::path executablePath = "/proc/self/...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `peripheral`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `power`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `proc`

```
TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
    fs::path executablePath = "/proc/self/...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `public`

```

class ChineseAnalyzerTest : public BaseTest {};

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## Q

### `queries`

```
    analyzer.Load();
    std::vector<std::string> queries = {
        R"#(graphic card)#",
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `query`

```

    for (auto &query : queries) {
        TermList term_list;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## R

### `ROOT_PATH`

```

    fs::path ROOT_PATH = executablePath.parent_path().parent_path().parent_path().parent_path() / "resource";
    //    std::cerr << "ROOT_PATH: " <<...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `Resolve`

```
    std::error_code ec;
    // Resolve the symlink to get the actual path
    executablePath = fs::canonical(executablePath, ec);
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `Resource`

```
    if (!fs::exists(ROOT_PATH)) {
        std::cerr << "Resource directory doesn't exist: " << ROOT_PATH << std::endl;
        return;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `resolving`

```
    if (ec) {
        std::cerr << "Error resolving the path: " << executablePath << " " << ec.message() << std::endl;
        return;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `resource`

```

    fs::path ROOT_PATH = executablePath.parent_path().parent_path().parent_path().parent_path() / "resource";
    //    std::cerr << "ROOT_PATH: " <<...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `return`

```
        std::cerr << "Error resolving the path: " << executablePath << " " << ec.message() << std::endl;
        return;
    }
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `SetCutGrain`

```
    ChineseAnalyzer analyzer2(analyzer);
    analyzer2.SetCutGrain(CutGrain::kFine);

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `self`

```
TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
    fs::path executablePath = "/proc/self/...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `size`

```
        //        std::cout << "Text #" << query << "# parsed as:" << std::endl;
        //        for (unsigned i = 0; i < term_list.size(); ++i) {
 ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `std`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `storage`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `string`

```

    ChineseAnalyzer analyzer(ROOT_PATH.string());
    analyzer.Load();
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `supply`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `symlink`

```
TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
    fs::path executablePath = "/proc/self/...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `TermList`

```
    for (auto &query : queries) {
        TermList term_list;
        analyzer.Analyze(query, term_list);
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `Text`

```
        analyzer.Analyze(query, term_list);
        //        std::cout << "Text #" << query << "# parsed as:" << std::endl;
        //        for (un...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `tech`

```
        R"#(会徽整体形似运动中的羽毛球，球头绑带部分演化为“城墙”的图形元素，极具南京的地域特征，凸显出举办地的历史底蕴和人文气息。尾羽部分图形则巧妙融入了举办年份“2018”和南京的首字母“NJ”，结合中国传统书法笔触的表现形式，传递出羽毛球运动的速度感。会徽红黑配色鲜艳明快，契合了体...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `term`

```
import :ut.base_test;
import :term;
import :analyzer;
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `term_list`

```
    for (auto &query : queries) {
        TermList term_list;
        analyzer.Analyze(query, term_list);
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `term_list2`

```
        //        std::cout << std::endl;
        TermList term_list2;
        analyzer2.Analyze(query, term_list2);
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `test1`

```

TEST_F(ChineseAnalyzerTest, test1) {
    // Get the path to the executable using the /proc/self/exe symlink
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `text_`

```
        //        for (unsigned i = 0; i < term_list.size(); ++i) {
        //            std::cout << "\t" << i << "#" << term_list[i].text_ << "@" <...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `unsigned`

```
        //        std::cout << "Text #" << query << "# parsed as:" << std::endl;
        //        for (unsigned i = 0; i < term_list.size(); ++i) {
 ...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `vector`

```
    analyzer.Load();
    std::vector<std::string> queries = {
        R"#(graphic card)#",
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `word_offset_`

```
        //        for (unsigned i = 0; i < term_list.size(); ++i) {
        //            std::cout << "\t" << i << "#" << term_list[i].text_ << "@" <...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
