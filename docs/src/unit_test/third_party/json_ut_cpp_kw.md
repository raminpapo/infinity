# Keywords Index: json_ut.cpp

**Source:** `src/unit_test/third_party/json_ut.cpp`
**Total Keywords:** 152

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `array`

```
                }
                case simdjson::json_type::array: {
                    std::cout << "[";
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `auto`

```
                    std::cout << "[";
                    for (int i = 0; auto item : doc.get_array()) {
                        if (i++)
```

[↑ Back to docs](json_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `BaseTest`

```

class JsonTest : public BaseTest {
    void SetUp() override {}
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `bool`

```
            switch (doc.type()) {
                case simdjson::json_type::boolean: {
                    bool res = doc.get<bool>();
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `boolean`

```
            switch (doc.type()) {
                case simdjson::json_type::boolean: {
                    bool res = doc.get<bool>();
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `break`

```
                    std::cout << res << std::endl;
                    break;
                }
```

[↑ Back to docs](json_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `case`

```
            switch (doc.type()) {
                case simdjson::json_type::boolean: {
                    bool res = doc.get<bool>();
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `class`

```

class JsonTest : public BaseTest {
    void SetUp() override {}
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `compilation_config`

```
import global_resource_usage;
import compilation_config;

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `count`

```
    nlohmann::json data = nlohmann::json::parse(f);
    EXPECT_EQ(data["search_metadata"]["count"], 100);
}
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `cout`

```
                    bool res = doc.get<bool>();
                    std::cout << res << std::endl;
                    break;
```

[↑ Back to docs](json_ut_cpp_docs.md)


## D

### `data`

```

    std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
    std::ifstream f(json_path);
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `default`

```
                        }
                        default: {
                            throw std::runtime_error("Unsupported json type");
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `doc`

```
        simdjson::padded_string json = simdjson::padded_string::load(json_path);
        simdjson::document tweets = parser.iterate(json);
        EXP...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `document`

```
        simdjson::padded_string json = simdjson::padded_string::load(json_path);
        simdjson::document tweets = parser.iterate(json);
        EXP...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `double`

```
                        case simdjson::number_type::floating_point_number: {
                            double res = doc.get<double>();
             ...
```

[↑ Back to docs](json_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    nlohmann::json data = nlohmann::json::parse(f);
    EXPECT_EQ(data["search_metadata"]["count"], 100);
}
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `endl`

```
                    bool res = doc.get<bool>();
                    std::cout << res << std::endl;
                    break;
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](json_ut_cpp_docs.md)


## F

### `false`

```

        std::string text = "{\"hello\":\"world\",\"t\":true,\"f\":false,\"n\":null,\"i\":123,\"pi\":3.1416,\"a\":[0,1,2],"
                          ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `field`

```
                case simdjson::json_type::object: {
                    for (auto field : doc.get_object()) {
                        std::string fiel...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `field_key`

```
                    for (auto field : doc.get_object()) {
                        std::string field_key = std::string(static_cast<std::string_view>(fi...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `floating_point_number`

```
                        }
                        case simdjson::number_type::floating_point_number: {
                            double res = doc.ge...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `function`

```
    {
        std::function<void(std::string_view)> PrintDocument = [&](std::string_view json_str) -> void {
            simdjson::padded_string json_...
```

[↑ Back to docs](json_ut_cpp_docs.md)


## G

### `get`

```
        simdjson::document tweets = parser.iterate(json);
        EXPECT_EQ((uint64_t)tweets["search_metadata"]["count"].get<uint64_t>(), 100);
    }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `get_array`

```
                    std::cout << "[";
                    for (int i = 0; auto item : doc.get_array()) {
                        if (i++)
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `get_number_type`

```
                case simdjson::json_type::number: {
                    switch (doc.get_number_type()) {
                        case simdjson::number...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `get_object`

```
                case simdjson::json_type::object: {
                    for (auto field : doc.get_object()) {
                        std::string fiel...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import compilation_config;
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `gtest`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](json_ut_cpp_docs.md)


## H

### `hello`

```

        std::string text = "{\"hello\":\"world\",\"t\":true,\"f\":false,\"n\":null,\"i\":123,\"pi\":3.1416,\"a\":[0,1,2],"
                          ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](json_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `i64`

```
                            std::cout << ",";
                        std::cout << (i64)item.get<i64>();
                    }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `ifstream`

```
    std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
    std::ifstream f(json_path);

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `import`

```

// import <gtest/gtest.h>;

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.json;

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.json;

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `int`

```
        simdjson::document tweets = parser.iterate(json);
        EXPECT_EQ((uint64_t)tweets["search_metadata"]["count"].get<uint64_t>(), 100);
    }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `int64_t`

```
        simdjson::document tweets = parser.iterate(json);
        EXPECT_EQ((uint64_t)tweets["search_metadata"]["count"].get<uint64_t>(), 100);
    }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `item`

```
                    std::cout << "[";
                    for (int i = 0; auto item : doc.get_array()) {
                        if (i++)
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `iterate`

```
        simdjson::padded_string json = simdjson::padded_string::load(json_path);
        simdjson::document tweets = parser.iterate(json);
        EXP...
```

[↑ Back to docs](json_ut_cpp_docs.md)


## J

### `JSON`

```
        std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
        //    LOG_TRACE("JSON Path: {}", json_path);
        sim...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `JsonTest`

```

class JsonTest : public BaseTest {
    void SetUp() override {}
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `json`

```

module infinity_core:ut.json;

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `json_pad`

```
        std::function<void(std::string_view)> PrintDocument = [&](std::string_view json_str) -> void {
            simdjson::padded_string json_pad(js...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `json_path`

```

    std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
    std::ifstream f(json_path);
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `json_str`

```
    {
        std::function<void(std::string_view)> PrintDocument = [&](std::string_view json_str) -> void {
            simdjson::padded_string json_...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `json_type`

```
            switch (doc.type()) {
                case simdjson::json_type::boolean: {
                    bool res = doc.get<bool>();
```

[↑ Back to docs](json_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](json_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `LOG_TRACE`

```
        std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
        //    LOG_TRACE("JSON Path: {}", json_path);
        sim...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `load`

```
        simdjson::parser parser;
        simdjson::padded_string json = simdjson::padded_string::load(json_path);
        simdjson::document tweets = ...
```

[↑ Back to docs](json_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](json_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `nlohmann`

```

TEST_F(JsonTest, nlohmann_test) {
    using namespace infinity;
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `nlohmann_test`

```

TEST_F(JsonTest, nlohmann_test) {
    using namespace infinity;
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `null`

```
                }
                case simdjson::json_type::null: {
                    std::cout << "null" << std::endl;
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `number`

```
                }
                case simdjson::json_type::number: {
                    switch (doc.get_number_type()) {
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `number_type`

```
                case simdjson::json_type::number: {
                    switch (doc.get_number_type()) {
                        case simdjson::number...
```

[↑ Back to docs](json_ut_cpp_docs.md)


## O

### `object`

```
                }
                case simdjson::json_type::object: {
                    for (auto field : doc.get_object()) {
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `override`

```
class JsonTest : public BaseTest {
    void SetUp() override {}

```

[↑ Back to docs](json_ut_cpp_docs.md)


## P

### `Path`

```
        std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
        //    LOG_TRACE("JSON Path: {}", json_path);
        sim...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `PrintDocument`

```
    {
        std::function<void(std::string_view)> PrintDocument = [&](std::string_view json_str) -> void {
            simdjson::padded_string json_...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `padded_string`

```
        simdjson::parser parser;
        simdjson::padded_string json = simdjson::padded_string::load(json_path);
        simdjson::document tweets = ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `parse`

```

    nlohmann::json data = nlohmann::json::parse(f);
    EXPECT_EQ(data["search_metadata"]["count"], 100);
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `parser`

```
        //    LOG_TRACE("JSON Path: {}", json_path);
        simdjson::parser parser;
        simdjson::padded_string json = simdjson::padded_string::...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `public`

```

class JsonTest : public BaseTest {
    void SetUp() override {}
```

[↑ Back to docs](json_ut_cpp_docs.md)


## R

### `raw_json`

```
                        std::cout << field_key << ": ";
                        PrintDocument(field.value().raw_json());
                    }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `runtime_error`

```
                        default: {
                            throw std::runtime_error("Unsupported json type");
                        }
```

[↑ Back to docs](json_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `SetUp`

```
class JsonTest : public BaseTest {
    void SetUp() override {}

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `search_metadata`

```
    nlohmann::json data = nlohmann::json::parse(f);
    EXPECT_EQ(data["search_metadata"]["count"], 100);
}
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `signed_integer`

```
                    switch (doc.get_number_type()) {
                        case simdjson::number_type::signed_integer:
                        case ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `simdjson`

```

TEST_F(JsonTest, simdjson_test) {
    using namespace infinity;
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `simdjson_test`

```

TEST_F(JsonTest, simdjson_test) {
    using namespace infinity;
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `static_cast`

```
                    for (auto field : doc.get_object()) {
                        std::string field_key = std::string(static_cast<std::string_view>(fi...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `std`

```

    std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
    std::ifstream f(json_path);
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `string`

```

    std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
    std::ifstream f(json_path);
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `string_view`

```
    {
        std::function<void(std::string_view)> PrintDocument = [&](std::string_view json_str) -> void {
            simdjson::padded_string json_...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `switch`

```
            simdjson::document doc = parser.iterate(json_pad);
            switch (doc.type()) {
                case simdjson::json_type::boolean: {
```

[↑ Back to docs](json_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(JsonTest, nlohmann_test) {
    using namespace infinity;
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {}
};
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `test_data_path`

```

    std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
    std::ifstream f(json_path);
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `text`

```

        std::string text = "{\"hello\":\"world\",\"t\":true,\"f\":false,\"n\":null,\"i\":123,\"pi\":3.1416,\"a\":[0,1,2],"
                          ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `throw`

```
                        default: {
                            throw std::runtime_error("Unsupported json type");
                        }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `true`

```

        std::string text = "{\"hello\":\"world\",\"t\":true,\"f\":false,\"n\":null,\"i\":123,\"pi\":3.1416,\"a\":[0,1,2],"
                          ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `tweets`

```
        simdjson::padded_string json = simdjson::padded_string::load(json_path);
        simdjson::document tweets = parser.iterate(json);
        EXP...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `twitter`

```

    std::string json_path = std::string(test_data_path()) + "/json/twitter.json";
    std::ifstream f(json_path);
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `type`

```
            simdjson::document doc = parser.iterate(json_pad);
            switch (doc.type()) {
                case simdjson::json_type::boolean: {
```

[↑ Back to docs](json_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `Unsupported`

```
                        default: {
                            throw std::runtime_error("Unsupported json type");
                        }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `uint64_t`

```
        simdjson::document tweets = parser.iterate(json);
        EXPECT_EQ((uint64_t)tweets["search_metadata"]["count"].get<uint64_t>(), 100);
    }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `unescaped_key`

```
                    for (auto field : doc.get_object()) {
                        std::string field_key = std::string(static_cast<std::string_view>(fi...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](json_ut_cpp_docs.md)

### `unsigned_integer`

```
                        case simdjson::number_type::signed_integer:
                        case simdjson::number_type::unsigned_integer: {
          ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](json_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `value`

```
                        std::cout << field_key << ": ";
                        PrintDocument(field.value().raw_json());
                    }
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `void`

```
class JsonTest : public BaseTest {
    void SetUp() override {}

```

[↑ Back to docs](json_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `world`

```

        std::string text = "{\"hello\":\"world\",\"t\":true,\"f\":false,\"n\":null,\"i\":123,\"pi\":3.1416,\"a\":[0,1,2],"
                          ...
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](json_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](json_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](json_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
