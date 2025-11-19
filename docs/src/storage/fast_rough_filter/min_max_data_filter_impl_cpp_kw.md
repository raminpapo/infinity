# Keywords Index: min_max_data_filter_impl.cpp

**Source:** `src/storage/fast_rough_filter/min_max_data_filter_impl.cpp`
**Total Keywords:** 187

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `array`

```
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof...(I)>{VariantEmplaceFunc<I>...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `auto`

```
template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof....
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `base64`

```

#include "base64.hpp"

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `begin`

```
    // step 2. encode to binary
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `begin_pos`

```
    // step 2. encode to binary
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `binary`

```
    u32 column_count;
    // step 1. prepare space for binary_fuse_filters_
    u32 extra_binary_bytes = 0;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `binary_fuse_filters_`

```
    u32 column_count;
    // step 1. prepare space for binary_fuse_filters_
    u32 extra_binary_bytes = 0;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `bool`

```

bool MinMaxDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `char`

```
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary_bytes));
    os.write(reinterpr...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `check`

```
    }
    // check position
    auto end_pos = os.tellp();
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `column_count`

```
u32 MinMaxDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
    u32 column_count;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `column_vector`

```
import :filter_expression_push_down_helper;
import :column_vector;
import :filter_value_type_classification;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `const`

```
template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof....
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `consteval`

```
template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof....
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `constexpr`

```

static constexpr auto VariantEmplaceFuncs = GetVariantEmplaceFuncs(std::make_index_sequence<std::variant_size_v<InnerMinMaxDataFilter>>{});

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `continue`

```
        if (var_id == 0) {
            continue;
        }
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## D

### `DeserializeFromStringStream`

```

void MinMaxDataFilter::DeserializeFromStringStream(std::istringstream &is) {
    auto begin_pos = is.tellg();
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `data`

```

module infinity_core:min_max_data_filter.impl;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    std::string filter_base64;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    std::string filter_base64;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `else`

```
        LOG_TRACE("MinMaxDataFilter::DeserializeFromStringStream(): begin with empty filter array");
    } else if (min_max_filters_.size() == column_...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `emplace`

```
void VariantEmplaceFunc(InnerMinMaxDataFilter *ptr) {
    (*ptr).emplace<i>();
}
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `empty`

```
        extra_binary_bytes += sizeof(u8);
        std::visit(Overload{[](const std::monostate &empty) -> void {},
                            [&extra_...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `encode`

```
    }
    // step 2. encode to binary
    auto begin_pos = os.tellp();
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `end_pos`

```
    // check position
    auto end_pos = os.tellp();
    if (end_pos - begin_pos != total_binary_bytes) {
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `entry_json`

```

void MinMaxDataFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    // step 1. prepare space for binary_fuse_filters_
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `error`

```
    if (end_pos - begin_pos != total_binary_bytes) {
        UnrecoverableError("MinMaxDataFilter::SerializeToStringStream(): save size error");
    }
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `existing`

```
    } else if (min_max_filters_.size() == column_count) {
        LOG_TRACE("MinMaxDataFilter::DeserializeFromStringStream(): begin with existing filt...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `expected_total_binary_bytes`

```
    auto begin_pos = is.tellg();
    // step 0. load expected_total_binary_bytes and column_count
    u32 expected_total_binary_bytes;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `extra_binary_bytes`

```
    // step 1. prepare space for binary_fuse_filters_
    u32 extra_binary_bytes = 0;
    for (auto &filter : min_max_filters_) {
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## F

### `false`

```
        LOG_ERROR("MinMaxDataFilter::LoadFromJsonFile(): found no data.");
        return false;
    }
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `filter`

```

module infinity_core:min_max_data_filter.impl;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `filter_base64`

```
    simdjson::document doc = parser.iterate(json_pad);
    std::string filter_base64;
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `filter_binary`

```
    }
    auto filter_binary = base64::from_base64(filter_base64);
    std::istringstream is(filter_binary);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `filter_expression_push_down_helper`

```
import :infinity_exception;
import :filter_expression_push_down_helper;
import :column_vector;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `filter_value_type_classification`

```
import :column_vector;
import :filter_value_type_classification;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `found`

```
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson::SUCCESS) {
        LOG_ERROR("MinMaxDataFilter::LoadFromJsonFile(): found no data.")...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `from_base64`

```
    }
    auto filter_binary = base64::from_base64(filter_base64);
    std::istringstream is(filter_binary);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## G

### `GetSerializeSizeInBytes`

```

u32 MinMaxDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `GetVariantEmplaceFuncs`

```
template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof....
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `get`

```
    std::string filter_base64;
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson::SUCCESS) {
        LOG_ERROR("MinMaxDataFilter::LoadF...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## H

### `have`

```
        }
        // have data to load
        // check if filter is empty
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `hpp`

```

#include "base64.hpp"

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `InnerMinMaxDataFilter`

```

using VariantEmplaceFuncType = void(InnerMinMaxDataFilter *ptr);

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `InnerMinMaxDataFilterT`

```
        std::visit(Overload{[](const std::monostate &empty) -> void {},
                            [&extra_binary_bytes]<typename T>(const InnerMinMa...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `import`

```

import :min_max_data_filter;
import :value;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `include`

```

#include "base64.hpp"

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `index`

```
template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof....
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `index_sequence`

```
template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof....
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:min_max_data_filter.impl;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:min_max_data_filter.impl;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `int`

```

import internal_types;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `invalid`

```
        if (var_id >= std::variant_size_v<InnerMinMaxDataFilter>) {
            UnrecoverableError("MinMaxDataFilter::DeserializeFromStringStream(): i...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `istringstream`

```

void MinMaxDataFilter::DeserializeFromStringStream(std::istringstream &is) {
    auto begin_pos = is.tellg();
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    std::string filter_base64;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## J

### `JsonTag`

```
    }
    entry_json[JsonTag] = base64::to_base64(result_view);
}
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `json`

```

void MinMaxDataFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    // step 1. prepare space for binary_fuse_filters_
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `json_pad`

```
bool MinMaxDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `json_sv`

```

bool MinMaxDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson::SUCCESS) {
        LOG_ERROR("MinMaxDataFilter::LoadFromJsonFile(): found no data.")...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `LOG_TRACE`

```
        min_max_filters_.resize(column_count);
        LOG_TRACE("MinMaxDataFilter::DeserializeFromStringStream(): begin with empty filter array");
  ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `LoadFromIStringStream`

```
                            },
                            [&is]<typename T>(InnerMinMaxDataFilterT<T> &filter) -> void { filter.LoadFromIStringStream...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `LoadFromJsonFile`

```

bool MinMaxDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `load`

```
        extra_binary_bytes += sizeof(u8);
        std::visit(Overload{[](const std::monostate &empty) -> void {},
                            [&extra_...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `logger`

```
import :value;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## M

### `MinMaxDataFilter`

```

using VariantEmplaceFuncType = void(InnerMinMaxDataFilter *ptr);

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `make_index_sequence`

```

static constexpr auto VariantEmplaceFuncs = GetVariantEmplaceFuncs(std::make_index_sequence<std::variant_size_v<InnerMinMaxDataFilter>>{});

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `min_max_data_filter`

```

module infinity_core:min_max_data_filter.impl;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `min_max_filters_`

```
    u32 extra_binary_bytes = 0;
    for (auto &filter : min_max_filters_) {
        extra_binary_bytes += sizeof(u8);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `mismatch`

```
    } else {
        UnrecoverableError("MinMaxDataFilter::DeserializeFromStringStream(): column_count mismatch");
    }
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `monostate`

```
        extra_binary_bytes += sizeof(u8);
        std::visit(Overload{[](const std::monostate &empty) -> void {},
                            [&extra_...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `move`

```
    save_to_binary.reserve(total_binary_bytes);
    std::ostringstream os(std::move(save_to_binary));
    SerializeToStringStream(os, total_binary_byt...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `new`

```
        } else {
            LOG_TRACE("MinMaxDataFilter::DeserializeFromStringStream(): load new filter");
        }
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `nlohmann`

```

void MinMaxDataFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    // step 1. prepare space for binary_fuse_filters_
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## O

### `Overload`

```
        extra_binary_bytes += sizeof(u8);
        std::visit(Overload{[](const std::monostate &empty) -> void {},
                            [&extra_...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `ostringstream`

```

void MinMaxDataFilter::SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes) const {
    // step 0. prepare column_count
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `overwrite`

```
        } else if (filter.index() != 0) {
            LOG_TRACE("MinMaxDataFilter::DeserializeFromStringStream(): overwrite existing filter");
       ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## P

### `padded_string`

```
bool MinMaxDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `position`

```
    }
    // check position
    auto end_pos = os.tellp();
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `prepare`

```
u32 MinMaxDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
    u32 column_count;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `ptr`

```

using VariantEmplaceFuncType = void(InnerMinMaxDataFilter *ptr);

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## R

### `read`

```
    u32 expected_total_binary_bytes;
    is.read(reinterpret_cast<char *>(&expected_total_binary_bytes), sizeof(expected_total_binary_bytes));
    u32...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `reinterpret_cast`

```
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary_bytes));
    os.write(reinterpr...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `reserve`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `resize`

```
    if (min_max_filters_.empty()) {
        min_max_filters_.resize(column_count);
        LOG_TRACE("MinMaxDataFilter::DeserializeFromStringStream():...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `result_view`

```
    // step 3. encode to base64, and save to json
    auto result_view = os.view();
    if (result_view.size() != total_binary_bytes) {
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `return`

```
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof...(I)>{VariantEmplaceFunc<I>...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## S

### `SUCCESS`

```
    std::string filter_base64;
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson::SUCCESS) {
        LOG_ERROR("MinMaxDataFilter::LoadF...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `SaveToJsonFile`

```

void MinMaxDataFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    // step 1. prepare space for binary_fuse_filters_
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `SaveToOStringStream`

```
        std::visit(Overload{[](const std::monostate &empty) -> void {},
                            [&os]<typename T>(const InnerMinMaxDataFilterT<T> ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `SerializeToStringStream`

```

void MinMaxDataFilter::SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes) const {
    // step 0. prepare column_count
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `SizeInBytes`

```

u32 MinMaxDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `save`

```
    if (end_pos - begin_pos != total_binary_bytes) {
        UnrecoverableError("MinMaxDataFilter::SerializeToStringStream(): save size error");
    }
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `save_to_binary`

```
    // step 2. encode to binary
    std::string save_to_binary;
    save_to_binary.reserve(total_binary_bytes);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `simdjson`

```
bool MinMaxDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `size`

```

template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `size_t`

```

template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `sizeof`

```
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof...(I)>{VariantEmplaceFunc<I>...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `static`

```

static constexpr auto VariantEmplaceFuncs = GetVariantEmplaceFuncs(std::make_index_sequence<std::variant_size_v<InnerMinMaxDataFilter>>{});

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `std`

```

template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `step`

```
u32 MinMaxDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
    u32 column_count;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `string`

```

void MinMaxDataFilter::SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes) const {
    // step 0. prepare column_count
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `string_view`

```

bool MinMaxDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## T

### `tellg`

```
void MinMaxDataFilter::DeserializeFromStringStream(std::istringstream &is) {
    auto begin_pos = is.tellg();
    // step 0. load expected_total_binar...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `tellp`

```
    // step 2. encode to binary
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `template`

```

template <int i>
void VariantEmplaceFunc(InnerMinMaxDataFilter *ptr) {
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `to_base64`

```
    }
    entry_json[JsonTag] = base64::to_base64(result_view);
}
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `total_binary_bytes`

```
    }
    u32 total_binary_bytes = sizeof(total_binary_bytes) + sizeof(column_count) + extra_binary_bytes;
    return total_binary_bytes;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `typename`

```
        std::visit(Overload{[](const std::monostate &empty) -> void {},
                            [&extra_binary_bytes]<typename T>(const InnerMinMa...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (end_pos - begin_pos != total_binary_bytes) {
        UnrecoverableError("MinMaxDataFilter::SerializeToStringStream(): save size error");
    }
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `u32`

```

u32 MinMaxDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `using`

```

using VariantEmplaceFuncType = void(InnerMinMaxDataFilter *ptr);

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## V

### `VariantEmplaceFunc`

```

using VariantEmplaceFuncType = void(InnerMinMaxDataFilter *ptr);

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `VariantEmplaceFuncType`

```

using VariantEmplaceFuncType = void(InnerMinMaxDataFilter *ptr);

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `VariantEmplaceFuncs`

```
template <std::size_t... I>
consteval auto GetVariantEmplaceFuncs(std::index_sequence<I...>) {
    return std::array<VariantEmplaceFuncType *, sizeof....
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `value`

```
import :min_max_data_filter;
import :value;
import :logger;
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `var_id`

```
    for (auto &filter : min_max_filters_) {
        u8 var_id = filter.index();
        os.write(reinterpret_cast<const char *>(&var_id), sizeof(var_i...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `variant_size_v`

```

static constexpr auto VariantEmplaceFuncs = GetVariantEmplaceFuncs(std::make_index_sequence<std::variant_size_v<InnerMinMaxDataFilter>>{});

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `view`

```
    // step 3. encode to base64, and save to json
    auto result_view = os.view();
    if (result_view.size() != total_binary_bytes) {
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `visit`

```
        extra_binary_bytes += sizeof(u8);
        std::visit(Overload{[](const std::monostate &empty) -> void {},
                            [&extra_...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `void`

```

using VariantEmplaceFuncType = void(InnerMinMaxDataFilter *ptr);

```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `write`

```
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary_bytes));
    os.write(reinterpr...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


## Z

### `zero`

```
        std::visit(Overload{[](const std::monostate &empty) -> void {
                                UnrecoverableError("MinMaxDataFilter::Deserializ...
```

[↑ Back to docs](min_max_data_filter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
