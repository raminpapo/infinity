# Keywords Index: sql_file_parsing_test_ut.cpp

**Source:** `src/unit_test/parser/sql_file_parsing_test_ut.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `all`

```

    // Get all tpch sql text;
    std::string path = std::string(test_data_path()) + "/tpch";
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `auto`

```

    auto GetFilesFromDir = [](const std::string &path) {
        std::vector<std::string> result;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class SQLFileParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `bad`

```
    std::string good_sql = std::string(test_data_path()) + "/hyrise/good.sql";
    std::string bad_sql = std::string(test_data_path()) + "/hyrise/bad....
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `bad_sql`

```
    std::string good_sql = std::string(test_data_path()) + "/hyrise/good.sql";
    std::string bad_sql = std::string(test_data_path()) + "/hyrise/bad....
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `bad_sql_path`

```
    std::filesystem::path good_sql_path(good_sql);
    std::filesystem::path bad_sql_path(bad_sql);

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_context;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `char`

```
        std::ifstream t(filename);
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
        parse...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class SQLFileParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `comments`

```
        std::istringstream iss(line);
        // Skip comments.
        if (line[0] == '#' || (line[0] == '-' && line[1] == '-')) {
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `compilation_config`

```
import third_party;
import compilation_config;
import global_resource_usage;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `const`

```

    auto GetFilesFromDir = [](const std::string &path) {
        std::vector<std::string> result;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `continue`

```
        if (filename == "README.md") {
            continue;
        }
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `cout`

```
    for (auto &input_sql : sqls) {
        //        std::cout << input_sql << std::endl;
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## D

### `directory_iterator`

```
        std::vector<std::string> result;
        for (auto &i : std::filesystem::directory_iterator(path)) {
            result.emplace_back(i.path()....
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `emplace_back`

```
        for (auto &i : std::filesystem::directory_iterator(path)) {
            result.emplace_back(i.path().string());
        }
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `endl`

```
    for (auto &input_sql : sqls) {
        //        std::cout << input_sql << std::endl;
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `file_count`

```
    std::vector<std::string> files = GetFilesFromDir(path);
    size_t file_count = files.size();
    for (size_t idx = 0; idx < file_count; ++idx) {
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `file_path`

```

void ReadSQLs(const std::string &file_path, std::vector<std::string> &sqls) {
    std::ifstream infile(file_path);
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `filename`

```
    for (size_t idx = 0; idx < file_count; ++idx) {
        const std::string &filename = files[idx];
        if (filename == "README.md") {
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `files`

```
        std::vector<std::string> result;
        for (auto &i : std::filesystem::directory_iterator(path)) {
            result.emplace_back(i.path()....
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `filesystem`

```
        std::vector<std::string> result;
        for (auto &i : std::filesystem::directory_iterator(path)) {
            result.emplace_back(i.path()....
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## G

### `Get`

```

    auto GetFilesFromDir = [](const std::string &path) {
        std::vector<std::string> result;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `GetFilesFromDir`

```

    auto GetFilesFromDir = [](const std::string &path) {
        std::vector<std::string> result;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `get`

```
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
        parser->Parse(input_sql, result.get());
...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `getline`

```
    std::string line;
    while (std::getline(infile, line)) {
        std::istringstream iss(line);
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `global_resource_usage`

```
import compilation_config;
import global_resource_usage;
import sql_parser;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `good`

```
    // Get all tpch sql text;
    std::string good_sql = std::string(test_data_path()) + "/hyrise/good.sql";
    std::string bad_sql = std::string(tes...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `good_sql`

```
    // Get all tpch sql text;
    std::string good_sql = std::string(test_data_path()) + "/hyrise/good.sql";
    std::string bad_sql = std::string(tes...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `good_sql_path`

```
    std::string bad_sql = std::string(test_data_path()) + "/hyrise/bad.sql";
    std::filesystem::path good_sql_path(good_sql);
    std::filesystem::p...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `hyrise`

```

TEST_F(SQLFileParsingTest, hyrise) {
    using namespace infinity;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `idx`

```
    size_t file_count = files.size();
    for (size_t idx = 0; idx < file_count; ++idx) {
        const std::string &filename = files[idx];
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `ifstream`

```
        }
        std::ifstream t(filename);
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_context;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `infile`

```
void ReadSQLs(const std::string &file_path, std::vector<std::string> &sqls) {
    std::ifstream infile(file_path);
    std::string line;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.sql_file_parsing_test;

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `infinity_context`

```
import :ut.base_test;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.sql_file_parsing_test;

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `input_sql`

```
        std::ifstream t(filename);
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
        parse...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `iss`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `istreambuf_iterator`

```
        std::ifstream t(filename);
        std::string input_sql((std::istreambuf_iterator<char>(t)), std::istreambuf_iterator<char>());
        parse...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `istringstream`

```
    while (std::getline(infile, line)) {
        std::istringstream iss(line);
        // Skip comments.
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `line`

```
    std::ifstream infile(file_path);
    std::string line;
    while (std::getline(infile, line)) {
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :null_value;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class SQLFileParsingTest : public BaseTest {};
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `null_value`

```
import :logger;
import :null_value;

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## P

### `Parse`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `ParserResult`

```
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `parser`

```
import global_resource_usage;
import sql_parser;
import parser_result;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `parser_result`

```
import sql_parser;
import parser_result;

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `path`

```

    auto GetFilesFromDir = [](const std::string &path) {
        std::vector<std::string> result;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class SQLFileParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## R

### `README`

```
        const std::string &filename = files[idx];
        if (filename == "README.md") {
            continue;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `ReadSQLs`

```

void ReadSQLs(const std::string &file_path, std::vector<std::string> &sqls) {
    std::ifstream infile(file_path);
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `Reset`

```
        parser->Parse(input_sql, result.get());
        result->Reset();
    }
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `result`

```
import sql_parser;
import parser_result;

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `return`

```
        }
        return result;
    };
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## S

### `SQLFileParsingTest`

```
using namespace infinity;
class SQLFileParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `SQLParser`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `Skip`

```
        std::istringstream iss(line);
        // Skip comments.
        if (line[0] == '#' || (line[0] == '-' && line[1] == '-')) {
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `size`

```
    std::vector<std::string> files = GetFilesFromDir(path);
    size_t file_count = files.size();
    for (size_t idx = 0; idx < file_count; ++idx) {
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `size_t`

```
    std::vector<std::string> files = GetFilesFromDir(path);
    size_t file_count = files.size();
    for (size_t idx = 0; idx < file_count; ++idx) {
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `sql`

```

module infinity_core:ut.sql_file_parsing_test;

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `sql_file_parsing_test`

```

module infinity_core:ut.sql_file_parsing_test;

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `sql_parser`

```
import global_resource_usage;
import sql_parser;
import parser_result;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `sqls`

```

void ReadSQLs(const std::string &file_path, std::vector<std::string> &sqls) {
    std::ifstream infile(file_path);
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `std`

```

    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `string`

```

    auto GetFilesFromDir = [](const std::string &path) {
        std::vector<std::string> result;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `substr`

```
        if (line[0] == '!') {
            line = line.substr(1);
        }
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SQLFileParsingTest, tpch) {
    using namespace infinity;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `test_data_path`

```
    // Get all tpch sql text;
    std::string path = std::string(test_data_path()) + "/tpch";
    std::vector<std::string> files = GetFilesFromDir(pat...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `text`

```
import :ut.base_test;
import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import compilation_config;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `tpch`

```

TEST_F(SQLFileParsingTest, tpch) {
    using namespace infinity;
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class SQLFileParsingTest : public BaseTest {};
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `vector`

```
    auto GetFilesFromDir = [](const std::string &path) {
        std::vector<std::string> result;
        for (auto &i : std::filesystem::directory_it...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `void`

```

void ReadSQLs(const std::string &file_path, std::vector<std::string> &sqls) {
    std::ifstream infile(file_path);
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `while`

```
    std::string line;
    while (std::getline(infile, line)) {
        std::istringstream iss(line);
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_file_parsing_test_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
