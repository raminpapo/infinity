# Keywords Index: probabilistic_data_filter.cppm

**Source:** `src/storage/fast_rough_filter/probabilistic_data_filter.cppm`
**Total Keywords:** 167

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `add`

```
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filter for unsealed segments
export class Prob...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `after`

```
// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filte...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `always`

```
private:
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `auto`

```
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
   ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `BigIntT`

```
template <>
u64 ConvertValueToU64<BigIntT>(const BigIntT &value) {
    return value;
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `BinaryFuse`

```
// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filte...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `BooleanT`

```
template <>
u64 ConvertValueToU64<BooleanT>(const BooleanT &value) {
    return value ? 1 : 0;
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `Build`

```
    // finish build in one function
    void Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `begin_ts`

```
    // finish build in one function
    void Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `binary_fuse_filter`

```
import :value;
import :binary_fuse_filter;
import :infinity_exception;
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `binary_fuse_filters_`

```
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `block_entry`

```

// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `bloom`

```
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filter for unsealed segments
export class Prob...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `bool`

```

    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `build`

```

    // finish build in one function
    void Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `built`

```
private:
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `ColumnID`

```

    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `Contain`

```

    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `ConvertValueToU64`

```

export u64 ConvertValueToU64(const Value &value);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `cannot`

```
// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filte...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `class`

```
// TODO: add a real-time bloom filter for unsealed segments
export class ProbabilisticDataFilter {
private:
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `column_count`

```

    explicit ProbabilisticDataFilter(u32 column_count) : binary_fuse_filters_(column_count) {
        // fill the vector with valid objects
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `column_id`

```

    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `const`

```

export u64 ConvertValueToU64(const Value &value);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `constexpr`

```
public:
    constexpr static std::string_view JsonTag = "probabilistic_data_filter";

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `count`

```

    explicit ProbabilisticDataFilter(u32 column_count) : binary_fuse_filters_(column_count) {
        // fill the vector with valid objects
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `creation`

```
// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filte...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## D

### `DateT`

```
template <>
u64 ConvertValueToU64<DateT>(const DateT &value) {
    return value.GetValue();
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `DateTimeT`

```
template <>
u64 ConvertValueToU64<DateTimeT>(const DateTimeT &value) {
    return value.GetEpochTime();
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `DecimalT`

```
template <>
u64 ConvertValueToU64<DecimalT>(const DecimalT &value) {
    return value.GetHash();
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `DeserializeFromStringStream`

```

    void DeserializeFromStringStream(std::istringstream &is);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `data`

```

export module infinity_core:probabilistic_data_filter;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `default`

```

    ProbabilisticDataFilter() = default;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `entry_json`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `explicit`

```

    explicit ProbabilisticDataFilter(u32 column_count) : binary_fuse_filters_(column_count) {
        // fill the vector with valid objects
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `export`

```

export module infinity_core:probabilistic_data_filter;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## F

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `fill`

```
    explicit ProbabilisticDataFilter(u32 column_count) : binary_fuse_filters_(column_count) {
        // fill the vector with valid objects
        fo...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `filter`

```

export module infinity_core:probabilistic_data_filter;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `finish`

```

    // finish build in one function
    void Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `function`

```

    // finish build in one function
    void Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## G

### `GetEpochTime`

```
u64 ConvertValueToU64<DateTimeT>(const DateTimeT &value) {
    return value.GetEpochTime();
}
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `GetHash`

```
u64 ConvertValueToU64<HugeIntT>(const HugeIntT &value) {
    return value.GetHash();
}
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `GetSerializeSizeInBytes`

```

    u32 GetSerializeSizeInBytes() const;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `GetValue`

```
u64 ConvertValueToU64<DateT>(const DateT &value) {
    return value.GetValue();
}
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## H

### `HugeIntT`

```
template <>
u64 ConvertValueToU64<HugeIntT>(const HugeIntT &value) {
    return value.GetHash();
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `hash`

```
u64 ConvertValueToU64<std::string>(const std::string &value) {
    return std::hash<std::string>{}(value);
}
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `IntegerT`

```
template <>
u64 ConvertValueToU64<IntegerT>(const IntegerT &value) {
    return value;
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `import`

```

import :value;
import :binary_fuse_filter;
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `infinity`

```

export module infinity_core:probabilistic_data_filter;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:probabilistic_data_filter;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `infinity_exception`

```
import :binary_fuse_filter;
import :infinity_exception;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `initialized`

```
private:
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `inline`

```

    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `istringstream`

```

    void DeserializeFromStringStream(std::istringstream &is);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## J

### `JsonTag`

```
public:
    constexpr static std::string_view JsonTag = "probabilistic_data_filter";

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `json`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `json_sv`

```

    bool LoadFromJsonFile(std::string_view json_sv);
};
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `key_val`

```
    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
   ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `LoadFromJsonFile`

```

    bool LoadFromJsonFile(std::string_view json_sv);
};
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## M

### `MayContain`

```

    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `make_unique`

```
        for (u32 i = 0; i < binary_fuse_filters_.size(); ++i) {
            binary_fuse_filters_[i] = std::make_unique<BinaryFuse>();
        }
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `minmax`

```
private:
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `module`

```

export module infinity_core:probabilistic_data_filter;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `nlohmann`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## O

### `objects`

```
    explicit ProbabilisticDataFilter(u32 column_count) : binary_fuse_filters_(column_count) {
        // fill the vector with valid objects
        fo...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `one`

```

    // finish build in one function
    void Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `ostringstream`

```

    void SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes = 0) const;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## P

### `ProbabilisticDataFilter`

```
// TODO: add a real-time bloom filter for unsealed segments
export class ProbabilisticDataFilter {
private:
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `private`

```
export class ProbabilisticDataFilter {
private:
    // should always be resized and initialized when minmax filter is built
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `probabilistic_data_filter`

```

export module infinity_core:probabilistic_data_filter;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `public`

```

public:
    constexpr static std::string_view JsonTag = "probabilistic_data_filter";
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## Q

### `query_ts`

```

    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## R

### `real`

```
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filter for unsealed segments
export class Prob...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `resized`

```
private:
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `return`

```
        auto key_val = ConvertValueToU64(value);
        return binary_fuse_filters_[column_id]->Contain(query_ts, key_val);
    }
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## S

### `SaveToJsonFile`

```

    void SaveToJsonFile(nlohmann::json &entry_json) const;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `SerializeToStringStream`

```

    void SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes = 0) const;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `SmallIntT`

```
template <>
u64 ConvertValueToU64<SmallIntT>(const SmallIntT &value) {
    return value;
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `sealed`

```
// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filte...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `segment_entry`

```

// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `segments`

```
// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filte...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `should`

```
private:
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `size`

```
private:
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `static`

```
public:
    constexpr static std::string_view JsonTag = "probabilistic_data_filter";

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `std`

```
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `string`

```
public:
    constexpr static std::string_view JsonTag = "probabilistic_data_filter";

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `string_view`

```
public:
    constexpr static std::string_view JsonTag = "probabilistic_data_filter";

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## T

### `TODO`

```
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filter for unsealed segments
export class Prob...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `TimeT`

```
template <>
u64 ConvertValueToU64<TimeT>(const TimeT &value) {
    return value.GetValue();
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `TimestampT`

```
template <>
u64 ConvertValueToU64<TimestampT>(const TimestampT &value) {
    return value.GetEpochTime();
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `TinyIntT`

```
template <>
u64 ConvertValueToU64<TinyIntT>(const TinyIntT &value) {
    return value;
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `TxnTimeStamp`

```

    inline bool MayContain(TxnTimeStamp query_ts, ColumnID column_id, const Value &value) const {
        auto key_val = ConvertValueToU64(value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `template`

```

export template <typename ValueType>
u64 ConvertValueToU64(const ValueType &value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `time`

```
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filter for unsealed segments
export class Prob...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `total_binary_bytes`

```

    void SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes = 0) const;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `typename`

```

export template <typename ValueType>
u64 ConvertValueToU64(const ValueType &value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `u32`

```

    explicit ProbabilisticDataFilter(u32 column_count) : binary_fuse_filters_(column_count) {
        // fill the vector with valid objects
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `u64`

```

export u64 ConvertValueToU64(const Value &value);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `unique_ptr`

```
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `unsealed`

```
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filter for unsealed segments
export class Prob...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `updated`

```
// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
// TODO: add a real-time bloom filte...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `used`

```

// used in block_entry and segment_entry
// BinaryFuse: cannot be updated after creation, used in sealed segments
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## V

### `Value`

```

export u64 ConvertValueToU64(const Value &value);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `ValueType`

```

export template <typename ValueType>
u64 ConvertValueToU64(const ValueType &value);
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `valid`

```
    explicit ProbabilisticDataFilter(u32 column_count) : binary_fuse_filters_(column_count) {
        // fill the vector with valid objects
        fo...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `value`

```

import :value;
import :binary_fuse_filter;
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `vector`

```
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_;

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `void`

```
    // finish build in one function
    void Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count);

```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `when`

```
private:
    // should always be resized and initialized when minmax filter is built
    std::vector<std::unique_ptr<BinaryFuse>> binary_fuse_filters_...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
