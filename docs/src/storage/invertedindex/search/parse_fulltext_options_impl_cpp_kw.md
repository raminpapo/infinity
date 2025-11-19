# Keywords Index: parse_fulltext_options_impl.cpp

**Source:** `src/storage/invertedindex/search/parse_fulltext_options_impl.cpp`
**Total Keywords:** 195

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `after`

```
    if (start_val_pos >= len) {
        RecoverableError(Status::SyntaxError(std::format("Invalid minimum_should_match parameter format: No value afte...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `auto`

```
    const bool is_percentage = input_str.back() == '%';
    auto len = input_str.size();
    if (is_percentage) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `back`

```
    const char *input_chars = input_str.data();
    const bool is_percentage = input_str.back() == '%';
    auto len = input_str.size();
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `before`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Failed to parse positive...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `begin`

```
    }
    std::sort(result.begin(), result.end(), [](const auto &left, const auto &right) { return left.first < right.first; });
    for (u32 i = 1; i...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `bool`

```
    const char *input_chars = input_str.data();
    const bool is_percentage = input_str.back() == '%';
    auto len = input_str.size();
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `boost_`

```
        feature_option.feature_ = feature_strs[1];
        feature_option.boost_ = 1.0f;
    } else if (feature_strs.size() == 3) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `boost_str`

```
        feature_option.feature_ = feature_strs[1];
        const auto boost_str = feature_strs[2];
        try {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `case`

```
                                   if (perc.value_ < 0 && cnt >= 0) {
                                       // special case
                         ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `catch`

```
            feature_option.boost_ = std::stof(boost_str);
        } catch (const std::exception &e) {
            RecoverableError(
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `char`

```
    SingleMinimumShouldMatchOption result{};
    const char *input_chars = input_str.data();
    const bool is_percentage = input_str.back() == '%';
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `cnt`

```
    }
    auto pos = std::lower_bound(option_vec.begin(), option_vec.end(), leaf_count, [](const auto &val, const u32 cnt) { return val.first < cnt; }...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `const`

```
// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimum...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## D

### `Duplicate`

```
        if (result[i].first == result[i - 1].first) {
            RecoverableError(Status::SyntaxError(std::format("Invalid minimum_should_match param...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `data`

```
    SingleMinimumShouldMatchOption result{};
    const char *input_chars = input_str.data();
    const bool is_percentage = input_str.back() == '%';
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## E

### `Expect`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Expect positive integer ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `else`

```
            result.second.emplace<MinimumShouldMatchPercentage>(static_cast<i8>(parse_int_result));
        } else {
            result.second.emplace...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `emplace`

```
            }
            result.second.emplace<MinimumShouldMatchPercentage>(static_cast<i8>(parse_int_result));
        } else {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `empty`

```
u32 GetMinimumShouldMatchParameter(const MinimumShouldMatchOption &option_vec, const u32 leaf_count) {
    if (option_vec.empty()) {
        return 0;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `end`

```
    }
    std::sort(result.begin(), result.end(), [](const auto &left, const auto &right) { return left.first < right.first; });
    for (u32 i = 1; i...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `errc`

```
        const auto [ptr, ec] = std::from_chars(input_chars, last_ptr, parse_int_result);
        if (ec != std::errc{} || ptr != last_ptr) {
         ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `exception`

```
import :parse_fulltext_options;
import :infinity_exception;
import :status;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `extracted_delim_token`

```
    std::string_view last_end = leftover;
    std::string_view extracted_delim_token;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## F

### `Failed`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Failed to parse positive...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `FindAndConsume`

```

    while (re2::RE2::FindAndConsume(&leftover, pattern, &extracted_delim_token)) {
        std::string_view token(last_end.data(), extracted_delim_to...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `Fulltext`

```
                                   if (perc.value_ > 100 || perc.value_ < -100) {
                                       UnrecoverableError("Fulltext ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `false`

```

void Split(const std::string_view &input, const RE2 &pattern, std::vector<std::string> &result, bool keep_delim = false) {
    std::string_view lefto...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `feature_`

```

void ParseRankFeatureOption(std::string_view input_str, RankFeatureOption &feature_option) {
    std::vector<std::string> feature_strs;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `feature_option`

```

void ParseRankFeatureOption(std::string_view input_str, RankFeatureOption &feature_option) {
    std::vector<std::string> feature_strs;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `feature_str`

```
void ParseRankFeatureOption(std::string_view input_str, RankFeatureOption &feature_option) {
    std::vector<std::string> feature_strs;
    RE2 split_...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `feature_strs`

```
void ParseRankFeatureOption(std::string_view input_str, RankFeatureOption &feature_option) {
    std::vector<std::string> feature_strs;
    RE2 split_...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `field_`

```
    if (feature_strs.size() == 2) {
        feature_option.field_ = feature_strs[0];
        feature_option.feature_ = feature_strs[1];
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `filter_value_type_classification`

```
import :status;
import :filter_value_type_classification;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `find`

```
    u32 start_val_pos = 0;
    if (const auto separate_pos = input_str.find('<'); separate_pos != std::string_view::npos) {
        start_val_pos = se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `first`

```
        }
        result.first = parse_int_result;
    }
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `float`

```
            RecoverableError(
                Status::SyntaxError(std::format("Invalid rank_features parameter format: Failed to parse float value in ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `format`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Failed to parse positive...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `from_chars`

```
        const auto last_ptr = input_chars + separate_pos;
        const auto [ptr, ec] = std::from_chars(input_chars, last_ptr, parse_int_result);
   ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## G

### `GetMinimumShouldMatchParameter`

```

u32 GetMinimumShouldMatchParameter(const MinimumShouldMatchOption &option_vec, const u32 leaf_count) {
    if (option_vec.empty()) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `get`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Expect positive integer ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `get_result_from_i64`

```
    auto [_, match_option] = *(--pos);
    auto get_result_from_i64 = [leaf_count](const i64 x) -> u32 {
        if (x >= 0) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `Invalid`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Failed to parse positive...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `i64`

```
    auto [_, match_option] = *(--pos);
    auto get_result_from_i64 = [leaf_count](const i64 x) -> u32 {
        if (x >= 0) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `import`

```

import :parse_fulltext_options;
import :infinity_exception;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `include`

```

#include <re2/re2.h>

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:parse_fulltext_options.impl;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:parse_fulltext_options.impl;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `infinity_exception`

```
import :parse_fulltext_options;
import :infinity_exception;
import :status;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `input`

```
// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimum...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `input_chars`

```
    SingleMinimumShouldMatchOption result{};
    const char *input_chars = input_str.data();
    const bool is_percentage = input_str.back() == '%';
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `input_str`

```
// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimum...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `int`

```
        start_val_pos = separate_pos + 1;
        int parse_int_result = 0;
        const auto last_ptr = input_chars + separate_pos;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `integer`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Failed to parse positive...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `is_percentage`

```
    const char *input_chars = input_str.data();
    const bool is_percentage = input_str.back() == '%';
    auto len = input_str.size();
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `isspace`

```

    while (start != end && std::isspace(static_cast<unsigned char>(*start))) {
        ++start;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `keep_delim`

```

void Split(const std::string_view &input, const RE2 &pattern, std::vector<std::string> &result, bool keep_delim = false) {
    std::string_view lefto...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `last_end`

```
    std::string_view leftover(input.data());
    std::string_view last_end = leftover;
    std::string_view extracted_delim_token;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `last_ptr`

```
        int parse_int_result = 0;
        const auto last_ptr = input_chars + separate_pos;
        const auto [ptr, ec] = std::from_chars(input_chars...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `leaf_count`

```

u32 GetMinimumShouldMatchParameter(const MinimumShouldMatchOption &option_vec, const u32 leaf_count) {
    if (option_vec.empty()) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `left`

```
    }
    std::sort(result.begin(), result.end(), [](const auto &left, const auto &right) { return left.first < right.first; });
    for (u32 i = 1; i...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `leftover`

```
void Split(const std::string_view &input, const RE2 &pattern, std::vector<std::string> &result, bool keep_delim = false) {
    std::string_view leftov...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `len`

```
    const bool is_percentage = input_str.back() == '%';
    auto len = input_str.size();
    if (is_percentage) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `lower_bound`

```
    }
    auto pos = std::lower_bound(option_vec.begin(), option_vec.end(), leaf_count, [](const auto &val, const u32 cnt) { return val.first < cnt; }...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## M

### `MinimumShouldMatchCount`

```
        } else {
            result.second.emplace<MinimumShouldMatchCount>(parse_int_result);
        }
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `MinimumShouldMatchOption`

```
// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimum...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `MinimumShouldMatchPercentage`

```
            }
            result.second.emplace<MinimumShouldMatchPercentage>(static_cast<i8>(parse_int_result));
        } else {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `match_option`

```
    }
    auto [_, match_option] = *(--pos);
    auto get_result_from_i64 = [leaf_count](const i64 x) -> u32 {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `max`

```
        } else {
            return std::max(x + static_cast<i64>(leaf_count), static_cast<i64>(0));
        }
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `min`

```

// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `minimum_should_match`

```

// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `npos`

```
    u32 start_val_pos = 0;
    if (const auto separate_pos = input_str.find('<'); separate_pos != std::string_view::npos) {
        start_val_pos = se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## O

### `Overload`

```
    };
    return std::visit(Overload{[&](const MinimumShouldMatchCount cnt) -> u32 { return get_result_from_i64(cnt.value_); },
                     ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `option`

```

module infinity_core:parse_fulltext_options.impl;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `option_vec`

```

u32 GetMinimumShouldMatchParameter(const MinimumShouldMatchOption &option_vec, const u32 leaf_count) {
    if (option_vec.empty()) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `out`

```
                RecoverableError(Status::SyntaxError(
                    std::format("Invalid minimum_should_match parameter format: Percentage value...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## P

### `ParseMinimumShouldMatchOption`

```

MinimumShouldMatchOption ParseMinimumShouldMatchOption(const std::string_view input_str) {
    MinimumShouldMatchOption result;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `ParseRankFeatureOption`

```

void ParseRankFeatureOption(std::string_view input_str, RankFeatureOption &feature_option) {
    std::vector<std::string> feature_strs;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `ParseRankFeaturesOption`

```

RankFeaturesOption ParseRankFeaturesOption(std::string_view input_str) {
    RankFeaturesOption result;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `ParseSingleMinimumShouldMatchOption`

```
// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimum...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `Percentage`

```
                RecoverableError(Status::SyntaxError(
                    std::format("Invalid minimum_should_match parameter format: Percentage value...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `parameter`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Failed to parse positive...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `parse`

```

module infinity_core:parse_fulltext_options.impl;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `parse_fulltext_options`

```

module infinity_core:parse_fulltext_options.impl;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `parse_int_result`

```
        start_val_pos = separate_pos + 1;
        int parse_int_result = 0;
        const auto last_ptr = input_chars + separate_pos;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `parts`

```
        RecoverableError(
            Status::SyntaxError(std::format("Invalid rank_features parameter format: Expect 3 parts separated by '^', but ge...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `pattern`

```

void Split(const std::string_view &input, const RE2 &pattern, std::vector<std::string> &result, bool keep_delim = false) {
    std::string_view lefto...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `perc`

```
    const char *input_chars = input_str.data();
    const bool is_percentage = input_str.back() == '%';
    auto len = input_str.size();
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `percentage`

```
    const char *input_chars = input_str.data();
    const bool is_percentage = input_str.back() == '%';
    auto len = input_str.size();
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `pos`

```
    }
    u32 start_val_pos = 0;
    if (const auto separate_pos = input_str.find('<'); separate_pos != std::string_view::npos) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `positive`

```
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_should_match parameter format: Failed to parse positive...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `ptr`

```
        int parse_int_result = 0;
        const auto last_ptr = input_chars + separate_pos;
        const auto [ptr, ec] = std::from_chars(input_chars...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `push_back`

```
            }
            result.push_back(ParseSingleMinimumShouldMatchOption(input_str.substr(i, j - i)));
            i = j;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## R

### `RE2`

```

void Split(const std::string_view &input, const RE2 &pattern, std::vector<std::string> &result, bool keep_delim = false) {
    std::string_view lefto...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `RankFeatureOption`

```

void ParseRankFeatureOption(std::string_view input_str, RankFeatureOption &feature_option) {
    std::vector<std::string> feature_strs;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `RankFeaturesOption`

```

RankFeaturesOption ParseRankFeaturesOption(std::string_view input_str) {
    RankFeaturesOption result;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `RecoverableError`

```
        if (ec != std::errc{} || ptr != last_ptr) {
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_sho...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `range`

```
                RecoverableError(Status::SyntaxError(
                    std::format("Invalid minimum_should_match parameter format: Percentage value...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `rank_features`

```
            RecoverableError(
                Status::SyntaxError(std::format("Invalid rank_features parameter format: Failed to parse float value in ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `re2`

```

#include <re2/re2.h>

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `result`

```
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimumShouldMatchOption result{};
  ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `SingleMinimumShouldMatchOption`

```
// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimum...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `Split`

```

void Split(const std::string_view &input, const RE2 &pattern, std::vector<std::string> &result, bool keep_delim = false) {
    std::string_view lefto...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `Status`

```
        if (ec != std::errc{} || ptr != last_ptr) {
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_sho...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `SyntaxError`

```
        if (ec != std::errc{} || ptr != last_ptr) {
            RecoverableError(Status::SyntaxError(
                std::format("Invalid minimum_sho...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `second`

```
            }
            result.second.emplace<MinimumShouldMatchPercentage>(static_cast<i8>(parse_int_result));
        } else {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `separate_pos`

```
    u32 start_val_pos = 0;
    if (const auto separate_pos = input_str.find('<'); separate_pos != std::string_view::npos) {
        start_val_pos = se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `separated`

```
        RecoverableError(
            Status::SyntaxError(std::format("Invalid rank_features parameter format: Expect 3 parts separated by '^', but ge...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `size`

```
    const bool is_percentage = input_str.back() == '%';
    auto len = input_str.size();
    if (is_percentage) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `sort`

```
    }
    std::sort(result.begin(), result.end(), [](const auto &left, const auto &right) { return left.first < right.first; });
    for (u32 i = 1; i...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `special`

```
                                   if (perc.value_ < 0 && cnt >= 0) {
                                       // special case
                         ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `split_pattern`

```
    std::vector<std::string> feature_strs;
    RE2 split_pattern{"(\\^)"};
    Split(input_str, split_pattern, feature_strs);
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `start`

```
    }
    u32 start_val_pos = 0;
    if (const auto separate_pos = input_str.find('<'); separate_pos != std::string_view::npos) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `start_val_pos`

```
    }
    u32 start_val_pos = 0;
    if (const auto separate_pos = input_str.find('<'); separate_pos != std::string_view::npos) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `static_cast`

```
            }
            result.second.emplace<MinimumShouldMatchPercentage>(static_cast<i8>(parse_int_result));
        } else {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :filter_value_type_classification;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `stof`

```
        try {
            feature_option.boost_ = std::stof(boost_str);
        } catch (const std::exception &e) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `string`

```
// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimum...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `string_view`

```
// parse minimum_should_match
SingleMinimumShouldMatchOption ParseSingleMinimumShouldMatchOption(const std::string_view input_str) {
    SingleMinimum...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `substr`

```
            }
            result.push_back(ParseSingleMinimumShouldMatchOption(input_str.substr(i, j - i)));
            i = j;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## T

### `Trim`

```

std::string Trim(const std::string &str) {
    auto start = str.begin();
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `token`

```
    std::string_view last_end = leftover;
    std::string_view extracted_delim_token;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `try`

```
        const auto boost_str = feature_strs[2];
        try {
            feature_option.boost_ = std::stof(boost_str);
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `UnrecoverableError`

```
                                   if (perc.value_ > 100 || perc.value_ < -100) {
                                       UnrecoverableError("Fulltext ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `u32`

```
    }
    u32 start_val_pos = 0;
    if (const auto separate_pos = input_str.find('<'); separate_pos != std::string_view::npos) {
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `unsigned`

```

    while (start != end && std::isspace(static_cast<unsigned char>(*start))) {
        ++start;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `val`

```
import :status;
import :filter_value_type_classification;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `value`

```
import :status;
import :filter_value_type_classification;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `value_`

```
import :status;
import :filter_value_type_classification;

```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `vector`

```

void Split(const std::string_view &input, const RE2 &pattern, std::vector<std::string> &result, bool keep_delim = false) {
    std::string_view lefto...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `visit`

```
    };
    return std::visit(Overload{[&](const MinimumShouldMatchCount cnt) -> u32 { return get_result_from_i64(cnt.value_); },
                     ...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `void`

```

void Split(const std::string_view &input, const RE2 &pattern, std::vector<std::string> &result, bool keep_delim = false) {
    std::string_view lefto...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `while`

```
            u32 j = i + 1;
            while (j < len && input_str[j] != ' ') {
                ++j;
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parse_fulltext_options_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
