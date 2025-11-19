# Keywords Index: query_parser_and_optimizer_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/search/query_parser_and_optimizer_ut.cpp`
**Total Keywords:** 206

---


## A

### `AND`

```
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static constexpr c...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `accepted`

```
        } else {
            oss << "---parser accepted" << std::endl;
            oss << "---parser output tree:" << std::endl;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `author`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `auto`

```
        LogHelper log_helper;
        auto &oss = log_helper.oss;
        line = line.substr(firstNonBlank);
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `BaseTest`

```

class QueryParserAndOptimizerTest : public BaseTest {
public:
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `bar`

```
foo AND name:duna^1.2
foo +bar
duna^2 AND foo
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :ut.log_helper;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `basic_filter`

```
    std::string row_quires = R"##(
#basic_filter with implicit field
dune
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `basic_filter_boost`

```

#basic_filter_boost with implicit field
dune^1.2
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `because`

```
        } catch (RecoverableException &e) {
            // catch because dict resource file does not exist in CI environment
            std::cerr << ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `body`

```
    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    std::string default_field("body");
    SearchDriver driver(std::mov...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `bool`

```
            std::unique_ptr<QueryNode> optimizer_result;
            bool recoverable_exception = false;
            try {
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `cards`

```
吉祥物nanjing"DS-K3AJ303/Dm140"头部
graphic cards
    )##";
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `catch`

```
                optimizer_result = QueryNode::GetOptimizedQueryTree(std::move(parser_result));
            } catch (const RecoverableException &e) {
 ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `cerr`

```
            // catch because dict resource file does not exist in CI environment
            std::cerr << fmt::format("RecoverableException: {}\n", e....
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `char`

```
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static constexpr c...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `chinese`

```

TEST_F(QueryParserAndOptimizerTest, operator_option_test_chinese) {
    using namespace infinity;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `class`

```

class QueryParserAndOptimizerTest : public BaseTest {
public:
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `clause`

```

#clause
foo AND name:duna^1.2
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `column2analyzer`

```

    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    std::string default_field("body");
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `column2analyzer_clone`

```
        LOG_DEBUG(fmt::format("Test With Operator Option: {}", ops_chars[i]));
        auto column2analyzer_clone = column2analyzer;
        SearchDri...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `comments`

```
int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `const`

```
public:
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static con...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `constexpr`

```
public:
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static con...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `continue`

```
        if (firstNonBlank == std::string::npos || line[firstNonBlank] == '#') {
            continue;
        }
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## D

### `Dm140`

```
吉祥物“羽宝”头部
nanjing吉祥物"羽宝"头部head "DS-K3AJ303/Dm140"
吉祥物nanjing"DS-K3AJ303/Dm140"头部
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `default_field`

```
    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    std::string default_field("body");
    SearchDriver driver(std::mov...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `dict`

```
        } catch (RecoverableException &e) {
            // catch because dict resource file does not exist in CI environment
            std::cerr << ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `does`

```
        } catch (RecoverableException &e) {
            // catch because dict resource file does not exist in CI environment
            std::cerr << ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `driver`

```

import :search_driver;
import :query_node;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `duna`

```
!name:microsoft^1.2
(name:star OR name:duna)
(dune god)
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `dune`

```
#basic_filter with implicit field
dune

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    int rc = ParseAndOptimizeFromStream(driver, iss);
    EXPECT_EQ(rc, 0);
}
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `else`

```
            return -1;
        } else {
            oss << "---parser accepted" << std::endl;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `empty`

```
int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `endl`

```
        line = line.substr(firstNonBlank);
        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_res...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `environment`

```
        } catch (RecoverableException &e) {
            // catch because dict resource file does not exist in CI environment
            std::cerr << ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `exception`

```
import :query_node;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `exist`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `explicit`

```

#basic_filter with explicit field
name:dune
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## F

### `FulltextQueryOperatorOption`

```
public:
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static con...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `failed`

```
        if (!parser_result) {
            oss << "---parser failed\n";
            return -1;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `false`

```
            std::unique_ptr<QueryNode> optimizer_result;
            bool recoverable_exception = false;
            try {
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `field`

```
    std::string row_quires = R"##(
#basic_filter with implicit field
dune
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `find_first_not_of`

```
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
        if (firstNonBlank == std::string::npos || ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `fmt`

```
        const auto op = ops[i];
        LOG_DEBUG(fmt::format("Test With Operator Option: {}", ops_chars[i]));
        auto column2analyzer_clone = co...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `foo`

```
#clause
foo AND name:duna^1.2
foo +bar
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `format`

```
        const auto op = ops[i];
        LOG_DEBUG(fmt::format("Test With Operator Option: {}", ops_chars[i]));
        auto column2analyzer_clone = co...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `ft_index`

```
    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    column2analyzer["body"] = std::map<std::string, std::string>{{"ft_i...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## G

### `GetOptimizedQueryTree`

```
            try {
                optimizer_result = QueryNode::GetOptimizedQueryTree(std::move(parser_result));
            } catch (const Recoverabl...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `getline`

```
    std::string line;
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `god`

```
(name:star OR name:duna)
(dune god)
(dune god)^1.3
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `google`

```
NOT name:microsoft^1.2
-name:google^1.2
!name:microsoft^1.2
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `graphic`

```
吉祥物nanjing"DS-K3AJ303/Dm140"头部
graphic cards
    )##";
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## H

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `ignoring`

```
int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `implicit`

```
    std::string row_quires = R"##(
#basic_filter with implicit field
dune
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :ut.log_helper;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.query_parser_and_optimizer;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `infinity_context`

```
import :infinity_exception;
import :infinity_context;
import third_party;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.query_parser_and_optimizer;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `infinity_exception`

```
import :query_node;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `int`

```

int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `invalid`

```

#test invalid not query
NOT (name:god^2 || kddd:ss^4) OR ee:ff^1.2
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `iss`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `ist`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `istream`

```

int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `istringstream`

```
    SearchDriver driver(std::move(column2analyzer), default_field);
    std::istringstream iss(row_quires);
    int rc = ParseAndOptimizeFromStream(dr...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## K

### `K3AJ303`

```
吉祥物“羽宝”头部
nanjing吉祥物"羽宝"头部head "DS-K3AJ303/Dm140"
吉祥物nanjing"DS-K3AJ303/Dm140"头部
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `kddd`

```
#test invalid not query
NOT (name:god^2 || kddd:ss^4) OR ee:ff^1.2
(NOT name:god^2 OR NOT kddd:ss^4) OR ee:ff^1.2
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `LOG_DEBUG`

```
        const auto op = ops[i];
        LOG_DEBUG(fmt::format("Test With Operator Option: {}", ops_chars[i]));
        auto column2analyzer_clone = co...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `LogHelper`

```
        }
        LogHelper log_helper;
        auto &oss = log_helper.oss;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `line`

```
int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `lines`

```
int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `log_helper`

```
import :ut.base_test;
import :ut.log_helper;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## M

### `map`

```

    std::map<std::string, std::map<std::string, std::string>> column2analyzer;
    std::string default_field("body");
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `microsoft`

```
#term
NOT name:microsoft^1.2
-name:google^1.2
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `move`

```
            try {
                optimizer_result = QueryNode::GetOptimizedQueryTree(std::move(parser_result));
            } catch (const Recoverabl...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## N

### `NOT`

```
#term
NOT name:microsoft^1.2
-name:google^1.2
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `npos`

```
        size_t firstNonBlank = line.find_first_not_of(" \t");
        if (firstNonBlank == std::string::npos || line[firstNonBlank] == '#') {
        ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `num`

```
name:dune^1.2
num:123.456^7.8

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## O

### `Operator`

```
public:
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static con...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `Option`

```
public:
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static con...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `operator_option_test_chinese`

```

TEST_F(QueryParserAndOptimizerTest, operator_option_test_chinese) {
    using namespace infinity;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `operator_option_test_standard`

```

TEST_F(QueryParserAndOptimizerTest, operator_option_test_standard) {
    using namespace infinity;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `ops`

```
public:
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static con...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `ops_chars`

```
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static constexpr c...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `optimization`

```

#test optimization rules
(dune^1.2 AND NOT name:god^2 AND NOT kddd:ss^4 OR ee:ff^1.2)^1.3
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `optimizer`

```

module infinity_core:ut.query_parser_and_optimizer;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `optimizer_result`

```
            log_helper.Reset();
            std::unique_ptr<QueryNode> optimizer_result;
            bool recoverable_exception = false;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `oss`

```
        LogHelper log_helper;
        auto &oss = log_helper.oss;
        line = line.substr(firstNonBlank);
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `output`

```
            oss << "---parser accepted" << std::endl;
            oss << "---parser output tree:" << std::endl;
            parser_result->PrintTree(o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## P

### `ParseAndOptimizeFromStream`

```

int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `ParseSingle`

```
        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
        if ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `PrintTree`

```
            oss << "---parser output tree:" << std::endl;
            parser_result->PrintTree(oss);
            log_helper.Reset();
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `page_count`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `parse`

```

module infinity_core:ut.query_parser_and_optimizer;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `parser`

```

module infinity_core:ut.query_parser_and_optimizer;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `parser_result`

```
        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
        if ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `public`

```

class QueryParserAndOptimizerTest : public BaseTest {
public:
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## Q

### `QueryNode`

```
        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
        if ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `QueryParserAndOptimizerTest`

```

class QueryParserAndOptimizerTest : public BaseTest {
public:
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `query`

```

module infinity_core:ut.query_parser_and_optimizer;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `query_node`

```
import :search_driver;
import :query_node;
import :infinity_exception;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `query_parser_and_optimizer`

```

module infinity_core:ut.query_parser_and_optimizer;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `quote`

```

#quote
TO BE OR NOT TO BE
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## R

### `RecoverableException`

```
                optimizer_result = QueryNode::GetOptimizedQueryTree(std::move(parser_result));
            } catch (const RecoverableException &e) {
 ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `Reset`

```
            parser_result->PrintTree(oss);
            log_helper.Reset();
            std::unique_ptr<QueryNode> optimizer_result;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `read`

```
int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `recoverable`

```
            std::unique_ptr<QueryNode> optimizer_result;
            bool recoverable_exception = false;
            try {
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `recoverable_exception`

```
            std::unique_ptr<QueryNode> optimizer_result;
            bool recoverable_exception = false;
            try {
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `resource`

```

import global_resource_usage;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `return`

```
            oss << "---parser failed\n";
            return -1;
        } else {
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `row_quires`

```

    std::string row_quires = R"##(
#basic_filter with implicit field
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `rtw`

```
(dune^1.2 AND (NOT name:god^2 || NOT kddd:ss^4) AND ee:ff^1.2)^1.3
sda:rtw AND ((NOT name:god^2 AND NOT kddd:ss^4) OR NOT ee:ff^1.2)
sda:rtw AND ((NOT...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `rules`

```

#test optimization rules
(dune^1.2 AND NOT name:god^2 AND NOT kddd:ss^4 OR ee:ff^1.2)^1.3
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## S

### `SearchDriver`

```

int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `sda`

```
(dune^1.2 AND (NOT name:god^2 || NOT kddd:ss^4) AND ee:ff^1.2)^1.3
sda:rtw AND ((NOT name:god^2 AND NOT kddd:ss^4) OR NOT ee:ff^1.2)
sda:rtw AND ((NOT...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `search_driver`

```

import :search_driver;
import :query_node;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `size`

```
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
        if (firstNonBlank == std::string::npos || ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `size_t`

```
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
        if (firstNonBlank == std::string::npos || ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `star`

```
!name:microsoft^1.2
(name:star OR name:duna)
(dune god)
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `static`

```
public:
    static constexpr FulltextQueryOperatorOption ops[] = {FulltextQueryOperatorOption::kOr, FulltextQueryOperatorOption::kAnd};
    static con...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `std`

```

int ParseAndOptimizeFromStream(const SearchDriver &driver, std::istream &ist) {
    // read and parse line by line, ignoring empty lines and comments
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `string`

```
    // read and parse line by line, ignoring empty lines and comments
    std::string line;
    while (std::getline(ist, line)) {
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `substr`

```
        auto &oss = log_helper.oss;
        line = line.substr(firstNonBlank);
        oss << "---query: ###" << line << "###" << std::endl;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(QueryParserAndOptimizerTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `Test`

```

class QueryParserAndOptimizerTest : public BaseTest {
public:
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `term`

```

#term
NOT name:microsoft^1.2
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `test1`

```

TEST_F(QueryParserAndOptimizerTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `third_party`

```
import :infinity_context;
import third_party;
import :logger;
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `tree`

```
            oss << "---parser accepted" << std::endl;
            oss << "---parser output tree:" << std::endl;
            parser_result->PrintTree(o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `true`

```
            } catch (const RecoverableException &e) {
                recoverable_exception = true;
                oss << "---optimizer failed with r...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `try`

```
            bool recoverable_exception = false;
            try {
                optimizer_result = QueryNode::GetOptimizedQueryTree(std::move(parser...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `unique_ptr`

```
        oss << "---query: ###" << line << "###" << std::endl;
        std::unique_ptr<QueryNode> parser_result = driver.ParseSingle(line);
        if ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `With`

```
        const auto op = ops[i];
        LOG_DEBUG(fmt::format("Test With Operator Option: {}", ops_chars[i]));
        auto column2analyzer_clone = co...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `what`

```
                recoverable_exception = true;
                oss << "---optimizer failed with recoverable exception:\n---" << e.what() << '\n' << std...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `while`

```
    std::string line;
    while (std::getline(ist, line)) {
        size_t firstNonBlank = line.find_first_not_of(" \t");
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## X

### `xxx`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)

### `yyy`

```
name:star OR name:duna
_exists_:"author" AND page_count:yyy AND (name:star OR name:duna)
_exists_:"author" AND page_count:zzz^1.3 AND (name:star^0.1 O...
```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## Z

### `zzz`

```
_exists_:"author" AND page_count:yyy AND (name:star OR name:duna)
_exists_:"author" AND page_count:zzz^1.3 AND (name:star^0.1 OR name:duna^1.2)^1.2

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


## _

### `_exists_`

```
(dune god) AND (foo bar)
_exists_:"author" AND page_count:xxx AND name:star^1.3

```

[↑ Back to docs](query_parser_and_optimizer_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
