# Keywords Index: fast_rough_filter_impl.cpp

**Source:** `src/storage/fast_rough_filter/fast_rough_filter_impl.cpp`
**Total Keywords:** 180

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `Already`

```
    if (HaveMinMaxFilter()) [[unlikely]] {
        UnrecoverableError("FastRoughFilter::LoadFromJsonFile(): Already have data.");
    }
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `auto`

```
        // load ProbabilisticDataFilter
        auto load_probabilistic_data_filter = std::make_unique<ProbabilisticDataFilter>();
        if (load_pr...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `bool`

```

bool FastRoughFilter::IsValid() const { return min_max_data_filter_ != nullptr; }

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `build_time_`

```
        u32 total_binary_bytes =
            sizeof(total_binary_bytes) + sizeof(build_time_) + probabilistic_data_filter_binary_bytes + min_max_data_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `Cannot`

```
            load_success = false;
            LOG_TRACE("FastRoughFilter::LoadFromJsonFile(): Cannot load ProbabilisticDataFilter data from json.");
 ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `called`

```
// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
bool FastRoughFilter::LoadFromJsonFile(std::string_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `caller`

```

// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `can`

```
    }
    // can load from json
    bool load_success = true;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `char`

```
        std::ostringstream os(std::move(save_to_binary));
        os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary_by...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `check`

```
    min_max_data_filter_->DeserializeFromStringStream(is);
    // check position
    if (!is or u32(is.tellg()) != is.view().size()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `const`

```

bool FastRoughFilter::IsValid() const { return min_max_data_filter_ != nullptr; }

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## D

### `DeserializeFromString`

```

void FastRoughFilter::DeserializeFromString(const std::string &str) {
    // load necessary parts
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `DeserializeFromStringStream`

```
    }
    probabilistic_data_filter_->DeserializeFromStringStream(is);
    if (!min_max_data_filter_) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `DeserializeToString`

```
    if (total_binary_bytes != is.view().size()) {
        UnrecoverableError("FastRoughFilter::DeserializeToString(): load size error");
    }
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `data`

```
import :default_values;
import :probabilistic_data_filter;
import :min_max_data_filter;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `default_values`

```
import :value;
import :default_values;
import :probabilistic_data_filter;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `deserialize`

```
// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
bool FastRoughFilter::LoadFromJsonFile(std::string_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    if (HaveMinMaxFilter()) [[unlikely]] {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    if (HaveMinMaxFilter()) [[unlikely]] {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `else`

```
        min_max_data_filter_->SaveToJsonFile(entry_json);
    } else {
        LOG_TRACE("FastRoughFilter::SaveToJsonFile(): No MinMax data.");
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `empty`

```
    u32 total_binary_bytes{};
    if (str.empty()) {
        LOG_ERROR(fmt::format("FastRoughFilter: empty fast rough filter"));
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `entry_json`

```

void FastRoughFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    if (HaveMinMaxFilter()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `error`

```
        if (os.view().size() != total_binary_bytes) {
            UnrecoverableError("FastRoughFilter::SerializeToString(): save size error");
       ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## F

### `FastRoughFilter`

```

bool FastRoughFilter::IsValid() const { return min_max_data_filter_ != nullptr; }

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `Finish`

```
    }
    FinishBuildMinMaxFilterTask();
}
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `FinishBuildMinMaxFilterTask`

```
    }
    FinishBuildMinMaxFilterTask();
}
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `failed`

```
    } else {
        UnrecoverableError("FastRoughFilter::LoadFromJsonFile(): partially failed to load FastRoughFilter data from json.");
    }
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `false`

```

// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `fast`

```

module infinity_core:fast_rough_filter.impl;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `fast_rough_filter`

```

module infinity_core:fast_rough_filter.impl;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `filter`

```

module infinity_core:fast_rough_filter.impl;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `filter_expression_push_down_helper`

```
import :infinity_exception;
import :filter_expression_push_down_helper;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `first`

```
    // LOG_TRACE("FastRoughFilter::LoadFromJsonFile(): try to load filter data from json.");
    // try load JsonTagBuildTime first
    if (doc[JsonTa...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `fmt`

```
    if (str.empty()) {
        LOG_ERROR(fmt::format("FastRoughFilter: empty fast rough filter"));
        return;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `format`

```
    if (str.empty()) {
        LOG_ERROR(fmt::format("FastRoughFilter: empty fast rough filter"));
        return;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `found`

```
    if (doc[JsonTagBuildTime].get<TxnTimeStamp>(build_time_) != simdjson::SUCCESS) {
        LOG_TRACE("FastRoughFilter::LoadFromJsonFile(): found no ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `from`

```
    }
    // LOG_TRACE("FastRoughFilter::LoadFromJsonFile(): try to load filter data from json.");
    // try load JsonTagBuildTime first
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `function`

```

// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## G

### `GetSerializeSizeInBytes`

```
    if (HaveMinMaxFilter()) {
        u32 probabilistic_data_filter_binary_bytes = probabilistic_data_filter_->GetSerializeSizeInBytes();
        u32 ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `get`

```
    // try load JsonTagBuildTime first
    if (doc[JsonTagBuildTime].get<TxnTimeStamp>(build_time_) != simdjson::SUCCESS) {
        LOG_TRACE("FastRou...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## H

### `HaveMinMaxFilter`

```
std::string FastRoughFilter::SerializeToString() const {
    if (HaveMinMaxFilter()) {
        u32 probabilistic_data_filter_binary_bytes = probabilis...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `have`

```
    if (HaveMinMaxFilter()) {
        //  LOG_TRACE("FastRoughFilter::SaveToJsonFile(): have FastRoughFilter, save now.");
        entry_json[JsonTagB...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `IsValid`

```

bool FastRoughFilter::IsValid() const { return min_max_data_filter_ != nullptr; }

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `if`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `import`

```

import :fast_rough_filter;
import :value;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:fast_rough_filter.impl;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:fast_rough_filter.impl;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `istringstream`

```
    // load necessary parts
    std::istringstream is(str);
    u32 total_binary_bytes{};
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    if (HaveMinMaxFilter()) [[unlikely]] {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## J

### `JsonTagBuildTime`

```
        //  LOG_TRACE("FastRoughFilter::SaveToJsonFile(): have FastRoughFilter, save now.");
        entry_json[JsonTagBuildTime] = build_time_;
     ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `json`

```

void FastRoughFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    if (HaveMinMaxFilter()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `json_pad`

```
bool FastRoughFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `json_sv`

```
// called in deserialize, remove unnecessary lock
bool FastRoughFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (str.empty()) {
        LOG_ERROR(fmt::format("FastRoughFilter: empty fast rough filter"));
        return;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (HaveMinMaxFilter()) {
        //  LOG_TRACE("FastRoughFilter::SaveToJsonFile(): have FastRoughFilter, save now.");
        entry_json[JsonTagB...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `LoadFromJsonFile`

```
// called in deserialize, remove unnecessary lock
bool FastRoughFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `load`

```
void FastRoughFilter::DeserializeFromString(const std::string &str) {
    // load necessary parts
    std::istringstream is(str);
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `load_min_max_data_filter`

```
        // load MinMaxDataFilter
        auto load_min_max_data_filter = std::make_unique<MinMaxDataFilter>();
        if (load_min_max_data_filter->L...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `load_probabilistic_data_filter`

```
        // load ProbabilisticDataFilter
        auto load_probabilistic_data_filter = std::make_unique<ProbabilisticDataFilter>();
        if (load_pr...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `load_success`

```
    // can load from json
    bool load_success = true;
    {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `loading`

```
    if (doc[JsonTagBuildTime].get<TxnTimeStamp>(build_time_) != simdjson::SUCCESS) {
        LOG_TRACE("FastRoughFilter::LoadFromJsonFile(): found no ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `lock`

```
// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
bool FastRoughFilter::LoadFromJsonFile(std::string_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `logger`

```
import :min_max_data_filter;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## M

### `MinMax`

```
std::string FastRoughFilter::SerializeToString() const {
    if (HaveMinMaxFilter()) {
        u32 probabilistic_data_filter_binary_bytes = probabilis...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `MinMaxDataFilter`

```
    if (!min_max_data_filter_) {
        min_max_data_filter_ = std::make_unique<MinMaxDataFilter>();
    }
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `make_unique`

```
    if (!probabilistic_data_filter_) {
        probabilistic_data_filter_ = std::make_unique<ProbabilisticDataFilter>();
    }
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `min_max_data_filter`

```
import :probabilistic_data_filter;
import :min_max_data_filter;
import :logger;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `min_max_data_filter_`

```

bool FastRoughFilter::IsValid() const { return min_max_data_filter_ != nullptr; }

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `min_max_data_filter_binary_bytes`

```
        u32 probabilistic_data_filter_binary_bytes = probabilistic_data_filter_->GetSerializeSizeInBytes();
        u32 min_max_data_filter_binary_byt...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `module`

```

module infinity_core:fast_rough_filter.impl;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `move`

```
        save_to_binary.reserve(total_binary_bytes);
        std::ostringstream os(std::move(save_to_binary));
        os.write(reinterpret_cast<const ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `necessary`

```
void FastRoughFilter::DeserializeFromString(const std::string &str) {
    // load necessary parts
    std::istringstream is(str);
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `nlohmann`

```

void FastRoughFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    if (HaveMinMaxFilter()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `now`

```
    if (HaveMinMaxFilter()) {
        //  LOG_TRACE("FastRoughFilter::SaveToJsonFile(): have FastRoughFilter, save now.");
        entry_json[JsonTagB...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `nullptr`

```

bool FastRoughFilter::IsValid() const { return min_max_data_filter_ != nullptr; }

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `ostringstream`

```
        save_to_binary.reserve(total_binary_bytes);
        std::ostringstream os(std::move(save_to_binary));
        os.write(reinterpret_cast<const ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## P

### `ProbabilisticDataFilter`

```
    if (!probabilistic_data_filter_) {
        probabilistic_data_filter_ = std::make_unique<ProbabilisticDataFilter>();
    }
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `padded_string`

```
bool FastRoughFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `partially`

```
    } else {
        UnrecoverableError("FastRoughFilter::LoadFromJsonFile(): partially failed to load FastRoughFilter data from json.");
    }
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `parts`

```
void FastRoughFilter::DeserializeFromString(const std::string &str) {
    // load necessary parts
    std::istringstream is(str);
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `position`

```
    min_max_data_filter_->DeserializeFromStringStream(is);
    // check position
    if (!is or u32(is.tellg()) != is.view().size()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `probabilistic_data_filter`

```
import :default_values;
import :probabilistic_data_filter;
import :min_max_data_filter;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `probabilistic_data_filter_`

```
    if (HaveMinMaxFilter()) {
        u32 probabilistic_data_filter_binary_bytes = probabilistic_data_filter_->GetSerializeSizeInBytes();
        u32 ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `probabilistic_data_filter_binary_bytes`

```
    if (HaveMinMaxFilter()) {
        u32 probabilistic_data_filter_binary_bytes = probabilistic_data_filter_->GetSerializeSizeInBytes();
        u32 ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## R

### `read`

```

    is.read(reinterpret_cast<char *>(&total_binary_bytes), sizeof(total_binary_bytes));
    if (total_binary_bytes != is.view().size()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `reinterpret_cast`

```
        std::ostringstream os(std::move(save_to_binary));
        os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary_by...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `remove`

```
// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
bool FastRoughFilter::LoadFromJsonFile(std::string_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `reserve`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `return`

```

bool FastRoughFilter::IsValid() const { return min_max_data_filter_ != nullptr; }

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `rough`

```

module infinity_core:fast_rough_filter.impl;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## S

### `SUCCESS`

```
    // try load JsonTagBuildTime first
    if (doc[JsonTagBuildTime].get<TxnTimeStamp>(build_time_) != simdjson::SUCCESS) {
        LOG_TRACE("FastRou...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `SaveToJsonFile`

```

void FastRoughFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    if (HaveMinMaxFilter()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `SerializeToString`

```

std::string FastRoughFilter::SerializeToString() const {
    if (HaveMinMaxFilter()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `SerializeToStringStream`

```
        os.write(reinterpret_cast<const char *>(&build_time_), sizeof(build_time_));
        probabilistic_data_filter_->SerializeToStringStream(os, p...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `save`

```
            sizeof(total_binary_bytes) + sizeof(build_time_) + probabilistic_data_filter_binary_bytes + min_max_data_filter_binary_bytes;
        std:...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `save_to_binary`

```
            sizeof(total_binary_bytes) + sizeof(build_time_) + probabilistic_data_filter_binary_bytes + min_max_data_filter_binary_bytes;
        std:...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `simdjson`

```
bool FastRoughFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `size`

```
        u32 total_binary_bytes =
            sizeof(total_binary_bytes) + sizeof(build_time_) + probabilistic_data_filter_binary_bytes + min_max_data_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `sizeof`

```
        u32 total_binary_bytes =
            sizeof(total_binary_bytes) + sizeof(build_time_) + probabilistic_data_filter_binary_bytes + min_max_data_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `stop`

```
    if (doc[JsonTagBuildTime].get<TxnTimeStamp>(build_time_) != simdjson::SUCCESS) {
        LOG_TRACE("FastRoughFilter::LoadFromJsonFile(): found no ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `str`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `string`

```

std::string FastRoughFilter::SerializeToString() const {
    if (HaveMinMaxFilter()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `string_view`

```
// called in deserialize, remove unnecessary lock
bool FastRoughFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `successfully`

```
        FinishBuildMinMaxFilterTask();
        // LOG_TRACE("FastRoughFilter::LoadFromJsonFile(): successfully load FastRoughFilter data from json.");...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## T

### `TxnTimeStamp`

```
    // try load JsonTagBuildTime first
    if (doc[JsonTagBuildTime].get<TxnTimeStamp>(build_time_) != simdjson::SUCCESS) {
        LOG_TRACE("FastRou...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `tellg`

```
    // check position
    if (!is or u32(is.tellg()) != is.view().size()) {
        UnrecoverableError("FastRoughFilter::DeserializeToString(): load s...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `throw`

```

// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `total_binary_bytes`

```
        u32 min_max_data_filter_binary_bytes = min_max_data_filter_->GetSerializeSizeInBytes();
        u32 total_binary_bytes =
            sizeof(to...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `true`

```
    // can load from json
    bool load_success = true;
    {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `try`

```

void FastRoughFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    if (HaveMinMaxFilter()) {
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (os.view().size() != total_binary_bytes) {
            UnrecoverableError("FastRoughFilter::SerializeToString(): save size error");
       ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `u32`

```
    if (HaveMinMaxFilter()) {
        u32 probabilistic_data_filter_binary_bytes = probabilistic_data_filter_->GetSerializeSizeInBytes();
        u32 ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `unlikely`

```
    simdjson::document doc = parser.iterate(json_pad);
    if (HaveMinMaxFilter()) [[unlikely]] {
        UnrecoverableError("FastRoughFilter::LoadFro...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `unnecessary`

```
// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
bool FastRoughFilter::LoadFromJsonFile(std::string_...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `value`

```
import :fast_rough_filter;
import :value;
import :default_values;
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `view`

```
        min_max_data_filter_->SerializeToStringStream(os, min_max_data_filter_binary_bytes);
        if (os.view().size() != total_binary_bytes) {
   ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `void`

```

void FastRoughFilter::DeserializeFromString(const std::string &str) {
    // load necessary parts
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `will`

```

// will throw in caller function if return false
// called in deserialize, remove unnecessary lock
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `write`

```
        std::ostringstream os(std::move(save_to_binary));
        os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary_by...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](fast_rough_filter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
