# Keywords Index: min_max_data_filter.cppm

**Source:** `src/storage/fast_rough_filter/min_max_data_filter.cppm`
**Total Keywords:** 219

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Args`

```

template <typename... Args>
struct InnerMinMaxDataFilterVariant<TypeList<Args...>> {
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `added`

```
// used in block_entry and segment_entry
// can update when data is added
// can not update when data is deleted
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `already`

```
        } else {
            UnrecoverableError(fmt::format("In MinMaxDataFilter::Build(), InnerMinMaxDataFilter already exist for column_id: {}", col...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `always`

```

                                       // Should always have minmax filter for sealed segment
                                       return true;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `array`

```
private:
    std::array<char, INNER_STORED_LENGTH> str = {};
    u8 length = 0;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `auto`

```
    void Build(ColumnID column_id, MinMaxInnerValT &&min, MinMaxInnerValT &&max) {
        auto &filter = min_max_filters_[column_id];
        if (std...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Build`

```
    template <typename OriginalValueType, typename MinMaxInnerValT>
    void Build(ColumnID column_id, MinMaxInnerValT &&min, MinMaxInnerValT &&max) {...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `begin`

```
        result.length = INNER_STORED_LENGTH;
        std::fill(result.str.begin(), result.str.end(), std::numeric_limits<char>::max());
        return...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `block_entry`

```

// used in block_entry and segment_entry
// can update when data is added
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `bool`

```

    [[nodiscard]] inline bool MayInRange(const Value &value, FilterCompareType compare_type) const { return MayInRangeT(value, compare_type); }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `build_fast_rough_filter_task`

```

    // used in build_fast_rough_filter_task
    template <typename OriginalValueType, typename MinMaxInnerValT>
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `ColumnID`

```

    [[nodiscard]] inline bool MayInRange(ColumnID column_id, const Value &value, FilterCompareType compare_type) const {
        return std::visit(Ov...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `CreateInnerMinMaxDataFilter`

```
template <typename OriginalValueType, typename MinMaxInnerValT>
void CreateInnerMinMaxDataFilter(InnerMinMaxDataFilter &filter, MinMaxInnerValT &&min,...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `can`

```
                UnrecoverableError("InnerMinMaxDataFilterDerived::MayInRange(): Unexpected compare type!");
                // cannot decide, return t...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `cannot`

```
                UnrecoverableError("InnerMinMaxDataFilterDerived::MayInRange(): Unexpected compare type!");
                // cannot decide, return t...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `case`

```
        switch (compare_type) {
            case FilterCompareType::kLessEqual: {
                return original_value >= min_;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `char`

```
// min: empty string
// max: 16 * max char
// compare: out of range < negative char < char '\0' < positive char
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `class`

```
import :filter_expression_push_down_helper;
import :filter_value_type_classification;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `column_count`

```

    explicit MinMaxDataFilter(u32 column_count) : min_max_filters_(column_count) {}

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `column_id`

```

    [[nodiscard]] inline bool MayInRange(ColumnID column_id, const Value &value, FilterCompareType compare_type) const {
        return std::visit(Ov...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `compare`

```
// max: 16 * max char
// compare: out of range < negative char < char '\0' < positive char
// min and max may be truncated
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `compare_length`

```
        const std::string &str = value.GetVarchar();
        u32 compare_length = std::min<u32>(str.size(), InnerMinMaxDataFilterVarcharType::INNER_ST...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `compare_str`

```
        u32 compare_length = std::min<u32>(str.size(), InnerMinMaxDataFilterVarcharType::INNER_STORED_LENGTH);
        std::string_view compare_str(st...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `compare_type`

```

    [[nodiscard]] inline bool MayInRange(const Value &value, FilterCompareType compare_type) const { return MayInRangeT(value, compare_type); }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `const`

```
export struct InnerMinMaxDataFilterVarcharType {
    constexpr static u32 INNER_STORED_LENGTH = 16;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `constexpr`

```
export struct InnerMinMaxDataFilterVarcharType {
    constexpr static u32 INNER_STORED_LENGTH = 16;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## D

### `DerivedT`

```
void CreateInnerMinMaxDataFilter(InnerMinMaxDataFilter &filter, MinMaxInnerValT &&min, MinMaxInnerValT &&max) {
    using DerivedT = InnerMinMaxDataFi...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `DeserializeFromStringStream`

```

    void DeserializeFromStringStream(std::istringstream &is);

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `data`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `decay_t`

```
void CreateInnerMinMaxDataFilter(InnerMinMaxDataFilter &filter, MinMaxInnerValT &&min, MinMaxInnerValT &&max) {
    using DerivedT = InnerMinMaxDataFi...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `decide`

```
                UnrecoverableError("InnerMinMaxDataFilterDerived::MayInRange(): Unexpected compare type!");
                // cannot decide, return t...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `default`

```
public:
    InnerMinMaxDataFilterT() = default;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `deleted`

```
// can update when data is added
// can not update when data is deleted
export class MinMaxDataFilter {
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `determine`

```
// min and max may be truncated
// determine if a string is in range: step 1. truncate to at most 16 char; step 2. compare
export struct InnerMinMaxDa...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `else`

```
            CreateInnerMinMaxDataFilter<OriginalValueType>(filter, std::forward<MinMaxInnerValT>(min), std::forward<MinMaxInnerValT>(max));
        } ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `emplace`

```
    static_assert(std::is_same<std::decay_t<MinMaxInnerValT>, typename DerivedT::InnerValueType>::value, "Type mismatch");
    filter.emplace<DerivedT...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `empty`

```

// min: empty string
// max: 16 * max char
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `end`

```
        result.length = INNER_STORED_LENGTH;
        std::fill(result.str.begin(), result.str.end(), std::numeric_limits<char>::max());
        return...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `entry_json`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `exist`

```
        } else {
            UnrecoverableError(fmt::format("In MinMaxDataFilter::Build(), InnerMinMaxDataFilter already exist for column_id: {}", col...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `explicit`

```

    explicit InnerMinMaxDataFilterT(InnerValueType &&min, InnerValueType &&max) : min_(std::move(min)), max_(std::move(max)) {}

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `export`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## F

### `FilterCompareType`

```

    [[nodiscard]] inline bool MayInRange(const Value &value, FilterCompareType compare_type) const { return MayInRangeT(value, compare_type); }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `fill`

```
        result.length = INNER_STORED_LENGTH;
        std::fill(result.str.begin(), result.str.end(), std::numeric_limits<char>::max());
        return...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `filter`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `filter_expression_push_down_helper`

```
import :infinity_exception;
import :filter_expression_push_down_helper;
import :filter_value_type_classification;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `filter_value_type_classification`

```
import :filter_expression_push_down_helper;
import :filter_value_type_classification;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `fmt`

```
        return std::visit(Overload{[column_id](const std::monostate &empty) -> bool {
                                       UnrecoverableError(fmt::f...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `format`

```
        return std::visit(Overload{[column_id](const std::monostate &empty) -> bool {
                                       UnrecoverableError(fmt::f...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `forward`

```
    static_assert(std::is_same<std::decay_t<MinMaxInnerValT>, typename DerivedT::InnerValueType>::value, "Type mismatch");
    filter.emplace<DerivedT...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## G

### `GetSerializeSizeInBytes`

```

    u32 GetSerializeSizeInBytes() const;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `GetStringView`

```

    [[nodiscard]] std::string_view GetStringView() const { return {str.data(), length}; }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `GetValue`

```
        static_assert(std::is_same<InnerValueType, OriginalValueType>::value, "Type mismatch");
        OriginalValueType original_value = value.GetVa...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `GetVarchar`

```
    [[nodiscard]] inline bool MayInRangeT(const Value &value, FilterCompareType compare_type) const {
        const std::string &str = value.GetVarcha...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## H

### `have`

```

                                       // Should always have minmax filter for sealed segment
                                       return true;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `holds_alternative`

```
        auto &filter = min_max_filters_[column_id];
        if (std::holds_alternative<std::monostate>(filter)) {
            CreateInnerMinMaxDataFil...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## I

### `INNER_STORED_LENGTH`

```
export struct InnerMinMaxDataFilterVarcharType {
    constexpr static u32 INNER_STORED_LENGTH = 16;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `InnerMinMaxDataFilter`

```
// determine if a string is in range: step 1. truncate to at most 16 char; step 2. compare
export struct InnerMinMaxDataFilterVarcharType {
    conste...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `InnerMinMaxDataFilterDerived`

```
            default: {
                UnrecoverableError("InnerMinMaxDataFilterDerived::MayInRange(): Unexpected compare type!");
                // ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `InnerMinMaxDataFilterInfo`

```
export template <typename T>
struct InnerMinMaxDataFilterInfo;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `InnerMinMaxDataFilterT`

```
template <IsMinMaxFilterAcceptedTypes OriginalValueType>
class InnerMinMaxDataFilterT {
public:
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `InnerMinMaxDataFilterVarcharType`

```
// determine if a string is in range: step 1. truncate to at most 16 char; step 2. compare
export struct InnerMinMaxDataFilterVarcharType {
    conste...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `InnerMinMaxDataFilterVariant`

```
template <typename T>
struct InnerMinMaxDataFilterVariant;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `InnerValueType`

```
struct InnerMinMaxDataFilterInfo<ValType> {
    using InnerValueType = ValType;
};
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `IsMinMaxFilterAcceptedTypes`

```

template <IsMinMaxFilterAcceptedTypes OriginalValueType>
class InnerMinMaxDataFilterT {
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `IsMinMaxInnerValUnchanged`

```

template <IsMinMaxInnerValUnchanged ValType>
struct InnerMinMaxDataFilterInfo<ValType> {
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `IsVarchar`

```

template <IsVarchar ValType>
struct InnerMinMaxDataFilterInfo<ValType> {
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `import`

```

import :value;
import :logger;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `infinity`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline bool MayInRange(const Value &value, FilterCompareType compare_type) const { return MayInRangeT(value, compare_type); }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `input`

```

    void SetToTruncate(std::string_view &input) {
        length = std::min<u32>(input.size(), INNER_STORED_LENGTH);
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `is_same`

```
    [[nodiscard]] inline bool MayInRangeT(const Value &value, FilterCompareType compare_type) const {
        static_assert(std::is_same<InnerValueTyp...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `istringstream`

```

    void LoadFromIStringStream(std::istringstream &is) {
        is.read(reinterpret_cast<char *>(&min_), sizeof(min_));
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## J

### `JsonTag`

```
public:
    constexpr static std::string_view JsonTag = "min_max_data_filter";

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `json`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `json_sv`

```

    bool LoadFromJsonFile(std::string_view json_sv);
};
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `LoadFromIStringStream`

```

    void LoadFromIStringStream(std::istringstream &is) {
        is.read(reinterpret_cast<char *>(&min_), sizeof(min_));
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `LoadFromJsonFile`

```

    bool LoadFromJsonFile(std::string_view json_sv);
};
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `length`

```
        InnerMinMaxDataFilterVarcharType result;
        result.length = INNER_STORED_LENGTH;
        std::fill(result.str.begin(), result.str.end(), ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `logger`

```
import :value;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `lowest`

```

    constexpr static InnerMinMaxDataFilterVarcharType lowest() { return {}; }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## M

### `MayInRange`

```

    [[nodiscard]] inline bool MayInRange(const Value &value, FilterCompareType compare_type) const { return MayInRangeT(value, compare_type); }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `MayInRangeT`

```

    [[nodiscard]] inline bool MayInRange(const Value &value, FilterCompareType compare_type) const { return MayInRangeT(value, compare_type); }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `MinMaxDataFilter`

```
// determine if a string is in range: step 1. truncate to at most 16 char; step 2. compare
export struct InnerMinMaxDataFilterVarcharType {
    conste...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `MinMaxInnerValT`

```

template <typename OriginalValueType, typename MinMaxInnerValT>
void CreateInnerMinMaxDataFilter(InnerMinMaxDataFilter &filter, MinMaxInnerValT &&min...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `max`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `max_`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `min`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `min_`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `min_max_data_filter`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `min_max_filters_`

```
private:
    std::vector<InnerMinMaxDataFilter> min_max_filters_;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `minmax`

```

                                       // Should always have minmax filter for sealed segment
                                       return true;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `mismatch`

```
    [[nodiscard]] inline bool MayInRangeT(const Value &value, FilterCompareType compare_type) const {
        static_assert(std::is_same<InnerValueTyp...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `module`

```

export module infinity_core:min_max_data_filter;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `monostate`

```
struct InnerMinMaxDataFilterVariant<TypeList<Args...>> {
    using Type = std::variant<std::monostate, InnerMinMaxDataFilterT<Args>...>;
};
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `most`

```
// min and max may be truncated
// determine if a string is in range: step 1. truncate to at most 16 char; step 2. compare
export struct InnerMinMaxDa...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `move`

```

    explicit InnerMinMaxDataFilterT(InnerValueType &&min, InnerValueType &&max) : min_(std::move(min)), max_(std::move(max)) {}

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `negative`

```
// max: 16 * max char
// compare: out of range < negative char < char '\0' < positive char
// min and max may be truncated
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `nlohmann`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string_view GetStringView() const { return {str.data(), length}; }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `numeric_limits`

```
        result.length = INNER_STORED_LENGTH;
        std::fill(result.str.begin(), result.str.end(), std::numeric_limits<char>::max());
        return...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## O

### `OriginalValueType`

```

template <IsMinMaxFilterAcceptedTypes OriginalValueType>
class InnerMinMaxDataFilterT {
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Overload`

```
    [[nodiscard]] inline bool MayInRange(ColumnID column_id, const Value &value, FilterCompareType compare_type) const {
        return std::visit(Ove...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `original_value`

```
        static_assert(std::is_same<InnerValueType, OriginalValueType>::value, "Type mismatch");
        OriginalValueType original_value = value.GetVa...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `ostringstream`

```

    void SaveToOStringStream(std::ostringstream &os) const {
        os.write(reinterpret_cast<const char *>(&min_), sizeof(min_));
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `out`

```
// max: 16 * max char
// compare: out of range < negative char < char '\0' < positive char
// min and max may be truncated
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `positive`

```
// max: 16 * max char
// compare: out of range < negative char < char '\0' < positive char
// min and max may be truncated
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `private`

```

private:
    std::array<char, INNER_STORED_LENGTH> str = {};
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `public`

```
class InnerMinMaxDataFilterT {
public:
    using InnerValueType = typename InnerMinMaxDataFilterInfo<OriginalValueType>::InnerValueType;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## R

### `range`

```
// max: 16 * max char
// compare: out of range < negative char < char '\0' < positive char
// min and max may be truncated
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `read`

```
    void LoadFromIStringStream(std::istringstream &is) {
        is.read(reinterpret_cast<char *>(&min_), sizeof(min_));
        is.read(reinterpret_c...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `reinterpret_cast`

```
    void SaveToOStringStream(std::ostringstream &os) const {
        os.write(reinterpret_cast<const char *>(&min_), sizeof(min_));
        os.write(r...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `result`

```
    constexpr static InnerMinMaxDataFilterVarcharType max() {
        InnerMinMaxDataFilterVarcharType result;
        result.length = INNER_STORED_LE...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `return`

```

    constexpr static InnerMinMaxDataFilterVarcharType lowest() { return {}; }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## S

### `SaveToJsonFile`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `SaveToOStringStream`

```

    void SaveToOStringStream(std::ostringstream &os) const {
        os.write(reinterpret_cast<const char *>(&min_), sizeof(min_));
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `SerializeToStringStream`

```

    void SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes = 0) const;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `SetToTruncate`

```

    void SetToTruncate(std::string_view &input) {
        length = std::min<u32>(input.size(), INNER_STORED_LENGTH);
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Should`

```

                                       // Should always have minmax filter for sealed segment
                                       return true;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `SizeInBytes`

```

    [[nodiscard]] u32 SizeInBytes() const { return sizeof(min_) + sizeof(max_); }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `sealed`

```

                                       // Should always have minmax filter for sealed segment
                                       return true;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `segment`

```

// used in block_entry and segment_entry
// can update when data is added
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `segment_entry`

```

// used in block_entry and segment_entry
// can update when data is added
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `size`

```
    void SetToTruncate(std::string_view &input) {
        length = std::min<u32>(input.size(), INNER_STORED_LENGTH);
        std::copy(input.begin(), ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `sizeof`

```

    [[nodiscard]] u32 SizeInBytes() const { return sizeof(min_) + sizeof(max_); }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `static`

```
export struct InnerMinMaxDataFilterVarcharType {
    constexpr static u32 INNER_STORED_LENGTH = 16;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `static_assert`

```
    [[nodiscard]] inline bool MayInRangeT(const Value &value, FilterCompareType compare_type) const {
        static_assert(std::is_same<InnerValueTyp...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `std`

```
        result.length = INNER_STORED_LENGTH;
        std::fill(result.str.begin(), result.str.end(), std::numeric_limits<char>::max());
        return...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `step`

```
// min and max may be truncated
// determine if a string is in range: step 1. truncate to at most 16 char; step 2. compare
export struct InnerMinMaxDa...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `str`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `string`

```

// min: empty string
// max: 16 * max char
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `string_view`

```

    [[nodiscard]] std::string_view GetStringView() const { return {str.data(), length}; }

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `struct`

```
// determine if a string is in range: step 1. truncate to at most 16 char; step 2. compare
export struct InnerMinMaxDataFilterVarcharType {
    conste...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `switch`

```
        OriginalValueType original_value = value.GetValue<OriginalValueType>();
        switch (compare_type) {
            case FilterCompareType::kL...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## T

### `Type`

```
// determine if a string is in range: step 1. truncate to at most 16 char; step 2. compare
export struct InnerMinMaxDataFilterVarcharType {
    conste...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `TypeList`

```
template <typename... Args>
struct InnerMinMaxDataFilterVariant<TypeList<Args...>> {
    using Type = std::variant<std::monostate, InnerMinMaxDataFilt...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `TypeListMinMaxFilterAcceptedTypes`

```

using InnerMinMaxDataFilter = InnerMinMaxDataFilterVariant<TypeListMinMaxFilterAcceptedTypes>::Type;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `template`

```

export template <typename T>
struct InnerMinMaxDataFilterInfo;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `total_binary_bytes`

```

    void SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes = 0) const;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `true`

```
                UnrecoverableError("InnerMinMaxDataFilterDerived::MayInRange(): Unexpected compare type!");
                // cannot decide, return t...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `truncate`

```
// compare: out of range < negative char < char '\0' < positive char
// min and max may be truncated
// determine if a string is in range: step 1. tru...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `truncated`

```
// compare: out of range < negative char < char '\0' < positive char
// min and max may be truncated
// determine if a string is in range: step 1. tru...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `type`

```
import :filter_expression_push_down_helper;
import :filter_value_type_classification;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `typename`

```

export template <typename T>
struct InnerMinMaxDataFilterInfo;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## U

### `Unexpected`

```
            default: {
                UnrecoverableError("InnerMinMaxDataFilterDerived::MayInRange(): Unexpected compare type!");
                // ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `UnrecoverableError`

```
            default: {
                UnrecoverableError("InnerMinMaxDataFilterDerived::MayInRange(): Unexpected compare type!");
                // ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `u32`

```
export struct InnerMinMaxDataFilterVarcharType {
    constexpr static u32 INNER_STORED_LENGTH = 16;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `update`

```
// used in block_entry and segment_entry
// can update when data is added
// can not update when data is deleted
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `used`

```

// used in block_entry and segment_entry
// can update when data is added
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `using`

```
struct InnerMinMaxDataFilterInfo<ValType> {
    using InnerValueType = ValType;
};
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## V

### `ValType`

```

template <IsMinMaxInnerValUnchanged ValType>
struct InnerMinMaxDataFilterInfo<ValType> {
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Value`

```
struct InnerMinMaxDataFilterInfo<ValType> {
    using InnerValueType = ValType;
};
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `value`

```

import :value;
import :logger;
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `variant`

```
struct InnerMinMaxDataFilterVariant<TypeList<Args...>> {
    using Type = std::variant<std::monostate, InnerMinMaxDataFilterT<Args>...>;
};
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `vector`

```
private:
    std::vector<InnerMinMaxDataFilter> min_max_filters_;

```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `visit`

```
    [[nodiscard]] inline bool MayInRange(ColumnID column_id, const Value &value, FilterCompareType compare_type) const {
        return std::visit(Ove...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `void`

```

    void SetToTruncate(std::string_view &input) {
        length = std::min<u32>(input.size(), INNER_STORED_LENGTH);
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `when`

```
// used in block_entry and segment_entry
// can update when data is added
// can not update when data is deleted
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `write`

```
    void SaveToOStringStream(std::ostringstream &os) const {
        os.write(reinterpret_cast<const char *>(&min_), sizeof(min_));
        os.write(r...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](min_max_data_filter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
