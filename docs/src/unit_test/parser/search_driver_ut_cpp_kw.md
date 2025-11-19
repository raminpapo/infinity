# Keywords Index: search_driver_ut.cpp

**Source:** `src/unit_test/parser/search_driver_ut.cpp`
**Total Keywords:** 224

---


## A

### `AND`

```
#clause
foo AND name:duna^1.2
foo +bar
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Alice`

```
#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
bo...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `accepted`

```
        } else {
            //            oss << "---accepted" << std::endl;
            //            oss << "---parser output tree:" << std::endl;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `analyzer`

```
import :term;
import :analyzer;
import :infinity_exception;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `array`

```
    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    for (auto v : std::array{"name", "num", "label", "date", "_exists_"...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `author`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `auto`

```
    LogHelper log_helper;
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `BaseTest`

```

class SearchDriverTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `bar`

```
foo AND name:duna^1.2
foo +bar
duna^2 AND foo
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.log_helper;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `basic_filter`

```
    std::string row_quires = R"##(
#basic_filter with implicit field
dune
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `basic_filter_boost`

```

#basic_filter_boost with implicit field
dune^1.2
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `because`

```
    } catch (RecoverableException &e) {
        // catch because dict resource file does not exist in CI environment
        //        std::cerr << fm...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `body`

```
    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    std::string default_field("body");
    SearchDriver driver(std::mov...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `book`

```
first\ name:Alice
book\*:quick
DS\-K3AJ303/Dm140
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `cards`

```
吉祥物nanjing"DS-K3AJ303/Dm140"头部
graphic cards

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `catch`

```
        EXPECT_EQ(rc, 0);
    } catch (RecoverableException &e) {
        // catch because dict resource file does not exist in CI environment
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `cerr`

```
        // catch because dict resource file does not exist in CI environment
        //        std::cerr << fmt::format("RecoverableException: {}\n", ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `char`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `characters`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `chinese`

```
    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    column2analyzer["body"] = std::map<std::string, std::string>{{"ft_i...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `class`

```

class SearchDriverTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `clause`

```

#clause
foo AND name:duna^1.2
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `column2analyzer`

```

    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    std::string default_field("body");
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `column2analyzer_clone`

```
        //        LOG_INFO(fmt::format("Test With Operator Option: {}", ops_chars[i]));
        auto column2analyzer_clone = column2analyzer;
        ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `comments`

```
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `complex`

```

#complex query
((互联网 OR "联网" OR ("联网"~2)^0.5)^0.37996928602305424 (服务)^0.37996928602305424 (文章)^0.13455624904801738 (系统)^0.10443628332697895 (\+)^0.0...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `const`

```

int ParseStream(const SearchDriver &driver, std::istream &ist) {
    LogHelper log_helper;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `constexpr`

```

    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    //    static cons...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `continue`

```
        if (firstNonBlank == std::string::npos || line[firstNonBlank] == '#') {
            continue;
        }
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `current`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## D

### `Dm140`

```
book\*:quick
DS\-K3AJ303/Dm140
DS\-K3AJ303\/Dm140
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `date`

```
label:DS-K3AJ303/Dm140^1.2
date:2025-01-01^1.2

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `default_field`

```
    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    std::string default_field("body");
    SearchDriver driver(std::mov...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `dict`

```
    } catch (RecoverableException &e) {
        // catch because dict resource file does not exist in CI environment
        //        std::cerr << fm...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `does`

```
    } catch (RecoverableException &e) {
        // catch because dict resource file does not exist in CI environment
        //        std::cerr << fm...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `driver`

```

module infinity_core:ut.search_driver;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `dsl`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `duna`

```
!name:microsoft^1.2
(name:star OR name:duna)
(dune god)
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `dune`

```
#basic_filter with implicit field
dune
123.456
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `elastic`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `elasticsearch`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `else`

```
            return -1;
        } else {
            //            oss << "---accepted" << std::endl;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `empty`

```
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `endif`

```
        infinity::GlobalResourceUsage::Init();
#endif
    }
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `endl`

```
        line = line.substr(firstNonBlank);
        //        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `environment`

```
    } catch (RecoverableException &e) {
        // catch because dict resource file does not exist in CI environment
        //        std::cerr << fm...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `escape`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `exist`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `explicit`

```

#basic_filter with explicit field
name:dune
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## F

### `FulltextQueryOperatorOption`

```

    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    //    static cons...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `failed`

```
        if (!parser_result) {
            //            oss << "---failed" << std::endl;
            return -1;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `field`

```
    std::string row_quires = R"##(
#basic_filter with implicit field
dune
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `find_first_not_of`

```
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
        if (firstNonBlank == std::string::npos || ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `first`

```
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
        if (firstNonBlank == std::string::npos || ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `fmt`

```
        // catch because dict resource file does not exist in CI environment
        //        std::cerr << fmt::format("RecoverableException: {}\n", ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `foo`

```
#clause
foo AND name:duna^1.2
foo +bar
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `format`

```
        // catch because dict resource file does not exist in CI environment
        //        std::cerr << fmt::format("RecoverableException: {}\n", ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `ft_index`

```
    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    column2analyzer["body"] = std::map<std::string, std::string>{{"ft_i...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## G

### `GetObjectCount`

```
#ifdef INFINITY_DEBUG
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMe...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `GetRawMemoryCount`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetObjectCount(), 0);
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
     ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `getline`

```
    std::string line;
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `god`

```
(name:star OR name:duna)
(dune god)
(dune god)^1.3
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `good_test1`

```

TEST_F(SearchDriverTest, good_test1) {
    using namespace infinity;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `good_test2`

```

TEST_F(SearchDriverTest, good_test2) {
    using namespace infinity;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `google`

```
NOT name:microsoft^1.2
-name:google^1.2
!name:microsoft^1.2
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `graphic`

```
吉祥物nanjing"DS-K3AJ303/Dm140"头部
graphic cards

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `guide`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## H

### `html`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
        BaseTest::SetUp();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Init`

```
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
#endif
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `ifdef`

```
        BaseTest::SetUp();
#ifdef INFINITY_DEBUG
        infinity::GlobalResourceUsage::Init();
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `ignoring`

```
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `implicit`

```
    std::string row_quires = R"##(
#basic_filter with implicit field
dune
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.log_helper;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.search_driver;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `infinity_context`

```
import :infinity_exception;
import :infinity_context;
import :logger;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.search_driver;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `infinity_exception`

```
import :analyzer;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `int`

```

int ParseStream(const SearchDriver &driver, std::istream &ist) {
    LogHelper log_helper;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `iss`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `ist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `istream`

```

int ParseStream(const SearchDriver &driver, std::istream &ist) {
    LogHelper log_helper;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `istringstream`

```
    SearchDriver driver(std::move(column2analyzer), default_field);
    std::istringstream iss(row_quires);
    int rc = ParseStream(driver, iss);
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## K

### `K3AJ303`

```
book\*:quick
DS\-K3AJ303/Dm140
DS\-K3AJ303\/Dm140
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `kddd`

```
#query
(dune^1.2 AND NOT name:god^2 AND NOT kddd:ss^4 OR ee:ff^1.2)^1.3
(dune^1.2 AND NOT (name:god^2 || kddd:ss^4) OR ee:ff^1.2)^1.3
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `LOG_INFO`

```
        const auto op = ops[i];
        //        LOG_INFO(fmt::format("Test With Operator Option: {}", ops_chars[i]));
        auto column2analyzer_c...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `LogHelper`

```
int ParseStream(const SearchDriver &driver, std::istream &ist) {
    LogHelper log_helper;
    auto &oss = log_helper.oss;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `label`

```
num:123.456^7.8
label:DS-K3AJ303/Dm140^1.2
date:2025-01-01^1.2
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `line`

```
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `lines`

```
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `log_helper`

```
import :ut.base_test;
import :ut.log_helper;
import :search_driver;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `logger`

```
import :infinity_context;
import :logger;
import third_party;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## M

### `map`

```

    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    std::string default_field("body");
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `microsoft`

```
#term
NOT name:microsoft^1.2
-name:google^1.2
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `move`

```
    std::string default_field("body");
    SearchDriver driver(std::move(column2analyzer), default_field);
    std::istringstream iss(row_quires);
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## N

### `NOT`

```
#term
NOT name:microsoft^1.2
-name:google^1.2
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `npos`

```
        size_t firstNonBlank = line.find_first_not_of(" \t");
        if (firstNonBlank == std::string::npos || line[firstNonBlank] == '#') {
        ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `num`

```
name:dune
num:123.456

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## O

### `Operator`

```

    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    //    static cons...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Option`

```

    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    //    static cons...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `operator_option_test`

```

TEST_F(SearchDriverTest, operator_option_test) {
    using namespace infinity;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `ops`

```

    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    //    static cons...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `ops_chars`

```
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    //    static const...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `oss`

```
    LogHelper log_helper;
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `output`

```
            //            oss << "---accepted" << std::endl;
            //            oss << "---parser output tree:" << std::endl;
            parse...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `override`

```
class SearchDriverTest : public BaseTest {
    void SetUp() override {
        BaseTest::SetUp();
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## P

### `ParseSingle`

```
        //        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
 ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `ParseStream`

```

int ParseStream(const SearchDriver &driver, std::istream &ist) {
    LogHelper log_helper;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `PrintTree`

```
            //            oss << "---parser output tree:" << std::endl;
            parser_result->PrintTree(oss);
            //            oss << st...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `page_count`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `parse`

```
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `parser`

```
        //        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
 ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `parser_result`

```
        //        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
 ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `phrase`

```

#sloppy phrase
"a b"
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `public`

```

class SearchDriverTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## Q

### `QueryNode`

```
        //        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
 ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `query`

```
import :search_driver;
import :query_node;
import :term;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `query_node`

```
import :search_driver;
import :query_node;
import :term;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `quick`

```
first\ name:Alice
book\*:quick
DS\-K3AJ303/Dm140
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `quote`

```

#quote
"first name":Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## R

### `RecoverableException`

```
        EXPECT_EQ(rc, 0);
    } catch (RecoverableException &e) {
        // catch because dict resource file does not exist in CI environment
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `read`

```
    auto &oss = log_helper.oss;
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `reference`

```

#escape reserved characters per https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html
first\ name:Alice
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `resource`

```

import global_resource_usage;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `return`

```
            //            oss << "---failed" << std::endl;
            return -1;
        } else {
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `row_quires`

```

    std::string row_quires = R"##(
#basic_filter with implicit field
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## S

### `SearchDriver`

```

class SearchDriverTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `SearchDriverTest`

```

class SearchDriverTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `SetUp`

```
class SearchDriverTest : public BaseTest {
    void SetUp() override {
        BaseTest::SetUp();
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `search_driver`

```

module infinity_core:ut.search_driver;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `size_t`

```
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
        if (firstNonBlank == std::string::npos || ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `sizeof`

```
    std::string default_field("body");
    for (size_t i = 0; i < sizeof(ops) / sizeof(ops[0]); ++i) {
        const auto op = ops[i];
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `sloppy`

```

#sloppy phrase
"a b"
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `star`

```
!name:microsoft^1.2
(name:star OR name:duna)
(dune god)
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `static`

```

    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    //    static cons...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `std`

```

int ParseStream(const SearchDriver &driver, std::istream &ist) {
    LogHelper log_helper;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `string`

```
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
    while (std::getline(ist, line)) {
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `substr`

```
        }
        line = line.substr(firstNonBlank);
        //        oss << "---query: ###" << line << "###" << std::endl;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SearchDriverTest, good_test1) {
    using namespace infinity;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Test`

```

class SearchDriverTest : public BaseTest {
    void SetUp() override {
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `term`

```
import :query_node;
import :term;
import :analyzer;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `third_party`

```
import :logger;
import third_party;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `tree`

```
            //            oss << "---accepted" << std::endl;
            //            oss << "---parser output tree:" << std::endl;
            parse...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `try`

```
    std::istringstream iss(row_quires);
    try {
        int rc = ParseStream(driver, iss);
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## U

### `UnInit`

```
        EXPECT_EQ(infinity::GlobalResourceUsage::GetRawMemoryCount(), 0);
        infinity::GlobalResourceUsage::UnInit();
#endif
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `unique_ptr`

```
        //        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
 ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `void`

```
class SearchDriverTest : public BaseTest {
    void SetUp() override {
        BaseTest::SetUp();
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `With`

```
        const auto op = ops[i];
        //        LOG_INFO(fmt::format("Test With Operator Option: {}", ops_chars[i]));
        auto column2analyzer_c...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `what`

```
        // catch because dict resource file does not exist in CI environment
        //        std::cerr << fmt::format("RecoverableException: {}\n", ...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `while`

```
    std::string line;
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `whitespace`

```

TEST_F(SearchDriverTest, whitespace_analyzer_test) {
    using namespace infinity;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `whitespace_analyzer_test`

```

TEST_F(SearchDriverTest, whitespace_analyzer_test) {
    using namespace infinity;
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## X

### `xxx`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)

### `yyy`

```
name:star OR name:duna
_exists_:"author" AND page_count:yyy AND (name:star OR name:duna)
_exists_:"author" AND page_count:zzz^1.3 AND (name:star^0.1 O...
```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## Z

### `zzz`

```
_exists_:"author" AND page_count:yyy AND (name:star OR name:duna)
_exists_:"author" AND page_count:zzz^1.3 AND (name:star^0.1 OR name:duna^1.2)^1.2

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


## _

### `_exists_`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](search_driver_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
