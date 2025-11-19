# Keywords Index: probabilistic_data_filter_impl.cpp

**Source:** `src/storage/fast_rough_filter/probabilistic_data_filter_impl.cpp`
**Total Keywords:** 199

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `array`

```
        binary_fuse_filters_.resize(column_count);
        LOG_TRACE("ProbabilisticDataFilter::DeserializeFromStringStream(): begin with empty filter ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `auto`

```
void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_filt...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `BUG`

```
    if (!binary_fuse_filter) {
        UnrecoverableError(fmt::format("BUG: ProbabilisticDataFilter for column_id: {} is nullptr.", column_id));
    }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `BigIntT`

```
        case LogicalType::kBigInt: {
            return ConvertValueToU64T<BigIntT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `BinaryFuse`

```
            }
            filter = std::make_unique<BinaryFuse>();
            filter->LoadFromIStringStream(is);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `BooleanT`

```
        case LogicalType::kBoolean: {
            return ConvertValueToU64T<BooleanT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `Build`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `base64`

```

#include "base64.hpp"

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `begin`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `begin_pos`

```
    // step 2. encode to binary
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `begin_ts`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `binary`

```
import :probabilistic_data_filter;
import :binary_fuse_filter;
import :infinity_exception;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `binary_fuse_filter`

```
import :probabilistic_data_filter;
import :binary_fuse_filter;
import :infinity_exception;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `binary_fuse_filter_exist`

```
    }
    for (char binary_fuse_filter_exist; auto &filter : binary_fuse_filters_) {
        is.read(reinterpret_cast<char *>(&binary_fuse_filter_exis...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `binary_fuse_filters_`

```
void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_filt...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `bool`

```

bool ProbabilisticDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `ColumnID`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `ConvertValueToU64`

```
template <typename ValueType>
u64 ConvertValueToU64T(const Value &value) {
    return ConvertValueToU64(value.GetValue<ValueType>());
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `ConvertValueToU64T`

```
template <typename ValueType>
u64 ConvertValueToU64T(const Value &value) {
    return ConvertValueToU64(value.GetValue<ValueType>());
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `case`

```
    switch (value.type_.type()) {
        case LogicalType::kBoolean: {
            return ConvertValueToU64T<BooleanT>(value);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `char`

```
    for (auto &filter : binary_fuse_filters_) {
        extra_binary_bytes += sizeof(char);
        if (filter) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `check`

```
    }
    // check position
    auto end_pos = os.tellp();
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `column_count`

```
u32 ProbabilisticDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
    u32 column_count;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `column_id`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `const`

```

u32 ProbabilisticDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `count`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## D

### `DateT`

```
        case LogicalType::kDate: {
            return ConvertValueToU64T<DateT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `DateTimeT`

```
        case LogicalType::kDateTime: {
            return ConvertValueToU64T<DateTimeT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `DecimalT`

```
        case LogicalType::kDecimal: {
            return ConvertValueToU64T<DecimalT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `DeserializeFromStringStream`

```

void ProbabilisticDataFilter::DeserializeFromStringStream(std::istringstream &is) {
    auto begin_pos = is.tellg();
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `data`

```

module infinity_core:probabilistic_data_filter.impl;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError(fmt::format("ConvertValueToU64() not implemented for type {}", value.type_.ToString()));
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `doc`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    std::string filter_base64;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `document`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    std::string filter_base64;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `else`

```
        LOG_TRACE("ProbabilisticDataFilter::DeserializeFromStringStream(): begin with empty filter array");
    } else if (binary_fuse_filters_.size()...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `empty`

```
    // step 1. load binary_fuse_filters_
    if (binary_fuse_filters_.empty()) {
        binary_fuse_filters_.resize(column_count);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `encode`

```
    }
    // step 2. encode to binary
    auto begin_pos = os.tellp();
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `end_pos`

```
    // check position
    auto end_pos = os.tellp();
    if (end_pos - begin_pos != total_binary_bytes) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `entry_json`

```

void ProbabilisticDataFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    // step 1. prepare space for binary_fuse_filters_
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `error`

```
    if (end_pos - begin_pos != total_binary_bytes) {
        UnrecoverableError("ProbabilisticDataFilter::SerializeToStringStream(): save size error")...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `exist`

```
    for (auto &filter : binary_fuse_filters_) {
        char exist = filter ? 1 : 0;
        os.write(reinterpret_cast<const char *>(&exist), sizeof(e...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `existing`

```
    } else if (binary_fuse_filters_.size() == column_count) {
        LOG_TRACE("ProbabilisticDataFilter::DeserializeFromStringStream(): begin with ex...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `expected_total_binary_bytes`

```
    auto begin_pos = is.tellg();
    // step 0. load expected_total_binary_bytes and column_count
    u32 expected_total_binary_bytes;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `extra_binary_bytes`

```
    // step 1. prepare space for binary_fuse_filters_
    u32 extra_binary_bytes = 0;
    for (auto &filter : binary_fuse_filters_) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## F

### `false`

```
        LOG_ERROR("ProbabilisticDataFilter::LoadFromJsonFile(): found no data.");
        return false;
    }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `filter`

```

module infinity_core:probabilistic_data_filter.impl;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `filter_base64`

```
    simdjson::document doc = parser.iterate(json_pad);
    std::string filter_base64;
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `filter_binary`

```
    }
    auto filter_binary = base64::from_base64(filter_base64);
    std::istringstream is(filter_binary);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `fmt`

```
    if (!binary_fuse_filter) {
        UnrecoverableError(fmt::format("BUG: ProbabilisticDataFilter for column_id: {} is nullptr.", column_id));
    }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `format`

```
    if (!binary_fuse_filter) {
        UnrecoverableError(fmt::format("BUG: ProbabilisticDataFilter for column_id: {} is nullptr.", column_id));
    }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `found`

```
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson::SUCCESS) {
        LOG_ERROR("ProbabilisticDataFilter::LoadFromJsonFile(): found no ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `from_base64`

```
    }
    auto filter_binary = base64::from_base64(filter_base64);
    std::istringstream is(filter_binary);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## G

### `GetSerializeSizeInBytes`

```

u32 ProbabilisticDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `GetValue`

```
u64 ConvertValueToU64T(const Value &value) {
    return ConvertValueToU64(value.GetValue<ValueType>());
}
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `GetVarchar`

```
u64 ConvertValueToU64T<VarcharT>(const Value &value) {
    return ConvertValueToU64(value.GetVarchar());
}
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `get`

```
    std::string filter_base64;
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson::SUCCESS) {
        LOG_ERROR("ProbabilisticDataFilter...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## H

### `HugeIntT`

```
        case LogicalType::kHugeInt: {
            return ConvertValueToU64T<HugeIntT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `hpp`

```

#include "base64.hpp"

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `IntegerT`

```
        case LogicalType::kInteger: {
            return ConvertValueToU64T<IntegerT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `implemented`

```
        default: {
            UnrecoverableError(fmt::format("ConvertValueToU64() not implemented for type {}", value.type_.ToString()));
           ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `import`

```

import :probabilistic_data_filter;
import :binary_fuse_filter;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `include`

```

#include "base64.hpp"

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:probabilistic_data_filter.impl;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:probabilistic_data_filter.impl;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `infinity_exception`

```
import :binary_fuse_filter;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `istringstream`

```

void ProbabilisticDataFilter::DeserializeFromStringStream(std::istringstream &is) {
    auto begin_pos = is.tellg();
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `iterate`

```
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
    std::string filter_base64;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## J

### `JsonTag`

```
    }
    entry_json[JsonTag] = base64::to_base64(result_view);
}
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `json`

```

void ProbabilisticDataFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    // step 1. prepare space for binary_fuse_filters_
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `json_pad`

```
bool ProbabilisticDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `json_sv`

```

bool ProbabilisticDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson::SUCCESS) {
        LOG_ERROR("ProbabilisticDataFilter::LoadFromJsonFile(): found no ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `LOG_TRACE`

```
        binary_fuse_filters_.resize(column_count);
        LOG_TRACE("ProbabilisticDataFilter::DeserializeFromStringStream(): begin with empty filter ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `LoadFromIStringStream`

```
            filter = std::make_unique<BinaryFuse>();
            filter->LoadFromIStringStream(is);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `LoadFromJsonFile`

```

bool ProbabilisticDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `LogicalType`

```
    switch (value.type_.type()) {
        case LogicalType::kBoolean: {
            return ConvertValueToU64T<BooleanT>(value);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `load`

```
    auto begin_pos = is.tellg();
    // step 0. load expected_total_binary_bytes and column_count
    u32 expected_total_binary_bytes;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## M

### `make_unique`

```
            }
            filter = std::make_unique<BinaryFuse>();
            filter->LoadFromIStringStream(is);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `mismatch`

```
    } else {
        UnrecoverableError("ProbabilisticDataFilter::DeserializeFromStringStream(): column_count mismatch");
    }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `move`

```
    save_to_binary.reserve(total_binary_bytes);
    std::ostringstream os(std::move(save_to_binary));
    SerializeToStringStream(os, total_binary_byt...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `new`

```
            } else {
                LOG_TRACE("ProbabilisticDataFilter::DeserializeFromStringStream(): load new filter");
            }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `nlohmann`

```

void ProbabilisticDataFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    // step 1. prepare space for binary_fuse_filters_
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `nullptr`

```
    if (!binary_fuse_filter) {
        UnrecoverableError(fmt::format("BUG: ProbabilisticDataFilter for column_id: {} is nullptr.", column_id));
    }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `ostringstream`

```

void ProbabilisticDataFilter::SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes) const {
    // step 0. prepare column_count
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `overwrite`

```
            if (filter) {
                LOG_TRACE("ProbabilisticDataFilter::DeserializeFromStringStream(): overwrite existing filter");
            ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## P

### `ProbabilisticDataFilter`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `padded_string`

```
bool ProbabilisticDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `parser`

```
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
    simdjson::document doc = parser.iterate(json_pad);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `position`

```
    }
    // check position
    auto end_pos = os.tellp();
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `prepare`

```
u32 ProbabilisticDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
    u32 column_count;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `probabilistic_data_filter`

```

module infinity_core:probabilistic_data_filter.impl;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## R

### `read`

```
    u32 expected_total_binary_bytes;
    is.read(reinterpret_cast<char *>(&expected_total_binary_bytes), sizeof(expected_total_binary_bytes));
    u32...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `reinterpret_cast`

```
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary_bytes));
    os.write(reinterpr...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `reserve`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `resize`

```
    if (binary_fuse_filters_.empty()) {
        binary_fuse_filters_.resize(column_count);
        LOG_TRACE("ProbabilisticDataFilter::DeserializeFrom...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `result_view`

```
    // step 3. encode to base64, and save to json
    auto result_view = os.view();
    if (result_view.size() != total_binary_bytes) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `return`

```
    u32 total_binary_bytes = sizeof(total_binary_bytes) + sizeof(column_count) + extra_binary_bytes;
    return total_binary_bytes;
}
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## S

### `SUCCESS`

```
    std::string filter_base64;
    if (doc[JsonTag].get<std::string>(filter_base64) != simdjson::SUCCESS) {
        LOG_ERROR("ProbabilisticDataFilter...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `SaveBytes`

```
        if (filter) {
            extra_binary_bytes += filter->SaveBytes();
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `SaveToJsonFile`

```

void ProbabilisticDataFilter::SaveToJsonFile(nlohmann::json &entry_json) const {
    // step 1. prepare space for binary_fuse_filters_
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `SaveToOStringStream`

```
        if (filter) {
            filter->SaveToOStringStream(os);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `SerializeToStringStream`

```

void ProbabilisticDataFilter::SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes) const {
    // step 0. prepare column_count
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `SmallIntT`

```
        case LogicalType::kSmallInt: {
            return ConvertValueToU64T<SmallIntT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `save`

```
    if (end_pos - begin_pos != total_binary_bytes) {
        UnrecoverableError("ProbabilisticDataFilter::SerializeToStringStream(): save size error")...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `save_to_binary`

```
    // step 2. encode to binary
    std::string save_to_binary;
    save_to_binary.reserve(total_binary_bytes);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `simdjson`

```
bool ProbabilisticDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
    simdjson::parser parser;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `size`

```
    for (auto &filter : binary_fuse_filters_) {
        extra_binary_bytes += sizeof(char);
        if (filter) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `sizeof`

```
    for (auto &filter : binary_fuse_filters_) {
        extra_binary_bytes += sizeof(char);
        if (filter) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `step`

```
u32 ProbabilisticDataFilter::GetSerializeSizeInBytes() const {
    // step 0. prepare column_count
    u32 column_count;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `string`

```

void ProbabilisticDataFilter::SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes) const {
    // step 0. prepare column_count
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `string_view`

```

bool ProbabilisticDataFilter::LoadFromJsonFile(std::string_view json_sv) {
    simdjson::padded_string json_pad(json_sv);
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `switch`

```
u64 ConvertValueToU64(const Value &value) {
    switch (value.type_.type()) {
        case LogicalType::kBoolean: {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## T

### `TimeT`

```
        case LogicalType::kTime: {
            return ConvertValueToU64T<TimeT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `TimestampT`

```
        case LogicalType::kTimestamp: {
            return ConvertValueToU64T<TimestampT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `TinyIntT`

```
        case LogicalType::kTinyInt: {
            return ConvertValueToU64T<TinyIntT>(value);
        }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `ToString`

```

void ProbabilisticDataFilter::SerializeToStringStream(std::ostringstream &os, u32 total_binary_bytes) const {
    // step 0. prepare column_count
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `TxnTimeStamp`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `tellg`

```
void ProbabilisticDataFilter::DeserializeFromStringStream(std::istringstream &is) {
    auto begin_pos = is.tellg();
    // step 0. load expected_tota...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `tellp`

```
    // step 2. encode to binary
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `template`

```

template <typename ValueType>
u64 ConvertValueToU64T(const Value &value) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `to_base64`

```
    }
    entry_json[JsonTag] = base64::to_base64(result_view);
}
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `total_binary_bytes`

```
    }
    u32 total_binary_bytes = sizeof(total_binary_bytes) + sizeof(column_count) + extra_binary_bytes;
    return total_binary_bytes;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `type_`

```
u64 ConvertValueToU64(const Value &value) {
    switch (value.type_.type()) {
        case LogicalType::kBoolean: {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `typename`

```

template <typename ValueType>
u64 ConvertValueToU64T(const Value &value) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!binary_fuse_filter) {
        UnrecoverableError(fmt::format("BUG: ProbabilisticDataFilter for column_id: {} is nullptr.", column_id));
    }
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `u32`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `u64`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## V

### `Value`

```

template <typename ValueType>
u64 ConvertValueToU64T(const Value &value) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `ValueType`

```

template <typename ValueType>
u64 ConvertValueToU64T(const Value &value) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `VarcharT`

```
template <>
u64 ConvertValueToU64T<VarcharT>(const Value &value) {
    return ConvertValueToU64(value.GetVarchar());
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `value`

```
template <typename ValueType>
u64 ConvertValueToU64T(const Value &value) {
    return ConvertValueToU64(value.GetValue<ValueType>());
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `view`

```
    // step 3. encode to base64, and save to json
    auto result_view = os.view();
    if (result_view.size() != total_binary_bytes) {
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `void`

```

void ProbabilisticDataFilter::Build(TxnTimeStamp begin_ts, ColumnID column_id, u64 *data, u32 count) {
    auto &binary_fuse_filter = binary_fuse_fil...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `write`

```
    auto begin_pos = os.tellp();
    os.write(reinterpret_cast<const char *>(&total_binary_bytes), sizeof(total_binary_bytes));
    os.write(reinterpr...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](probabilistic_data_filter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
