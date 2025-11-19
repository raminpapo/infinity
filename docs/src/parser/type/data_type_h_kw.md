# Keywords Index: data_type.h

**Source:** `src/parser/type/data_type.h`
**Total Keywords:** 221

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_h_docs.md)

### `ArrayT`

```
template <>
std::string DataType::TypeToString<ArrayT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_h_docs.md)

### `allowed`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_h_docs.md)

### `arrow`

```

namespace arrow {

```

[↑ Back to docs](data_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_type_h_docs.md)

### `BFloat16T`

```
template <>
std::string DataType::TypeToString<BFloat16T>();

```

[↑ Back to docs](data_type_h_docs.md)

### `BigIntT`

```
template <>
std::string DataType::TypeToString<BigIntT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `BinaryFuse`

```
        // 2. remove duplicate
        // 3. build BinaryFuse filter
        switch (type_) {
```

[↑ Back to docs](data_type_h_docs.md)

### `BitmapT`

```
// template <>
// std::string DataType::TypeToString<BitmapT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `BlobT`

```
// template <>
// std::string DataType::TypeToString<BlobT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `BooleanT`

```
template <>
std::string DataType::TypeToString<BooleanT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `BoxT`

```
template <>
std::string DataType::TypeToString<BoxT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `bool`

```

    bool operator==(const DataType &other) const;

```

[↑ Back to docs](data_type_h_docs.md)

### `buffer`

```

    // Write to a char buffer
    void WriteAdv(char *&ptr) const;
```

[↑ Back to docs](data_type_h_docs.md)

### `build`

```
        // 2. remove duplicate
        // 3. build BinaryFuse filter
        switch (type_) {
```

[↑ Back to docs](data_type_h_docs.md)

### `bytes`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_h_docs.md)

### `CanBuildSecondaryIndex`

```

    [[nodiscard]] inline bool CanBuildSecondaryIndex() const {
        switch (type_) {
```

[↑ Back to docs](data_type_h_docs.md)

### `CircleT`

```
template <>
std::string DataType::TypeToString<CircleT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_h_docs.md)

### `case`

```
        switch (type_) {
            case LogicalType::kTinyInt:
            case LogicalType::kSmallInt:
```

[↑ Back to docs](data_type_h_docs.md)

### `char`

```
            case LogicalType::kTimestamp: // need to be converted to int64 and keep order
            case LogicalType::kVarchar:   // need to be conv...
```

[↑ Back to docs](data_type_h_docs.md)

### `class`

```

class DataType;

```

[↑ Back to docs](data_type_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](data_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)

### `const`

```

    DataType(const DataType &other) : type_(other.type_), plain_type_(other.plain_type_), type_info_(other.type_info_) {}

```

[↑ Back to docs](data_type_h_docs.md)

### `convert`

```
            case LogicalType::kDouble:
            case LogicalType::kFloat16:  // need to be converted to float and keep order
            case Logic...
```

[↑ Back to docs](data_type_h_docs.md)

### `converted`

```
            case LogicalType::kDouble:
            case LogicalType::kFloat16:  // need to be converted to float and keep order
            case Logic...
```

[↑ Back to docs](data_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_h_docs.md)


## D

### `DataType`

```

class DataType;

```

[↑ Back to docs](data_type_h_docs.md)

### `DateT`

```
            case LogicalType::kTime:
            case LogicalType::kDateTime:  // need to be converted to int64 and keep order
            case Logica...
```

[↑ Back to docs](data_type_h_docs.md)

### `DateTimeT`

```
template <>
std::string DataType::TypeToString<DateTimeT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `DecimalT`

```
template <>
std::string DataType::TypeToString<DecimalT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `Deserialize`

```

    static std::shared_ptr<DataType> Deserialize(std::string_view data_type_str);
    static std::shared_ptr<DataType> StringDeserialize(const std::s...
```

[↑ Back to docs](data_type_h_docs.md)

### `DoubleT`

```
template <>
std::string DataType::TypeToString<DoubleT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `data`

```

    static std::shared_ptr<DataType> Deserialize(std::string_view data_type_str);
    static std::shared_ptr<DataType> StringDeserialize(const std::s...
```

[↑ Back to docs](data_type_h_docs.md)

### `data_type_str`

```

    static std::shared_ptr<DataType> Deserialize(std::string_view data_type_str);
    static std::shared_ptr<DataType> StringDeserialize(const std::s...
```

[↑ Back to docs](data_type_h_docs.md)

### `data_type_string`

```
    static std::shared_ptr<DataType> Deserialize(std::string_view data_type_str);
    static std::shared_ptr<DataType> StringDeserialize(const std::st...
```

[↑ Back to docs](data_type_h_docs.md)

### `date`

```
std::string DataType::TypeToString() {
    ParserError("Unexpected date type.");
    return std::string();
```

[↑ Back to docs](data_type_h_docs.md)

### `default`

```

    ~DataType() = default;

```

[↑ Back to docs](data_type_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](data_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_type_h_docs.md)

### `duplicate`

```
        // 1. convert to u64
        // 2. remove duplicate
        // 3. build BinaryFuse filter
```

[↑ Back to docs](data_type_h_docs.md)


## E

### `EmbeddingT`

```
template <>
std::string DataType::TypeToString<EmbeddingT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `Estimated`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](data_type_h_docs.md)

### `ensured`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)

### `explicit`

```
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);

```

[↑ Back to docs](data_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_h_docs.md)


## F

### `Float16T`

```
template <>
std::string DataType::TypeToString<Float16T>();

```

[↑ Back to docs](data_type_h_docs.md)

### `FloatT`

```
template <>
std::string DataType::TypeToString<FloatT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `false`

```
            default: {
                return false;
            }
```

[↑ Back to docs](data_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)

### `filter`

```
        // 2. remove duplicate
        // 3. build BinaryFuse filter
        switch (type_) {
```

[↑ Back to docs](data_type_h_docs.md)

### `find`

```
std::pair<IdxT, T> DataType::StringToSparseValue(const std::string_view &sv) {
    size_t i = sv.find(':');
    if (i == std::string::npos) {
```

[↑ Back to docs](data_type_h_docs.md)

### `float`

```
            case LogicalType::kDouble:
            case LogicalType::kFloat16:  // need to be converted to float and keep order
            case Logic...
```

[↑ Back to docs](data_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_h_docs.md)

### `format`

```
    if (i == std::string::npos) {
        ParserError("Sparse value format: index:value");
    }
```

[↑ Back to docs](data_type_h_docs.md)

### `from`

```
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
    static std::shared_ptr<DataType> ReadAdv(const char *&ptr, int32_t maxb...
```

[↑ Back to docs](data_type_h_docs.md)


## G

### `GetSizeInBytes`

```
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() const...
```

[↑ Back to docs](data_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_h_docs.md)


## H

### `HugeIntT`

```
template <>
std::string DataType::TypeToString<HugeIntT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `hash`

```
            case LogicalType::kTimestamp: // need to be converted to int64 and keep order
            case LogicalType::kVarchar:   // need to be conv...
```

[↑ Back to docs](data_type_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_h_docs.md)


## I

### `IdxT`

```

    template <typename T, typename IdxT>
    static std::pair<IdxT, T> StringToSparseValue(const std::string_view &sv);
```

[↑ Back to docs](data_type_h_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_h_docs.md)

### `IntegerT`

```
template <>
std::string DataType::TypeToString<IntegerT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `IntervalT`

```
template <>
std::string DataType::TypeToString<IntervalT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `IsNumeric`

```

    inline bool IsNumeric() const {
        switch (type_) {
```

[↑ Back to docs](data_type_h_docs.md)

### `idx`

```
    }
    std::string_view idx_str = sv.substr(0, i);
    std::string_view val_str = sv.substr(i + 1);
```

[↑ Back to docs](data_type_h_docs.md)

### `idx_str`

```
    }
    std::string_view idx_str = sv.substr(0, i);
    std::string_view val_str = sv.substr(i + 1);
```

[↑ Back to docs](data_type_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](data_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](data_type_h_docs.md)

### `include`

```

#include "internal_types.h"
#include "type/logical_type.h"
```

[↑ Back to docs](data_type_h_docs.md)

### `index`

```
    if (i == std::string::npos) {
        ParserError("Sparse value format: index:value");
    }
```

[↑ Back to docs](data_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](data_type_h_docs.md)

### `inline`

```

    [[nodiscard]] inline LogicalType type() const { return type_; }

```

[↑ Back to docs](data_type_h_docs.md)

### `int32_t`

```
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() const...
```

[↑ Back to docs](data_type_h_docs.md)

### `int64`

```
            case LogicalType::kTime:
            case LogicalType::kDateTime:  // need to be converted to int64 and keep order
            case Logica...
```

[↑ Back to docs](data_type_h_docs.md)

### `internal_types`

```

#include "internal_types.h"
#include "type/logical_type.h"
```

[↑ Back to docs](data_type_h_docs.md)


## J

### `json`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](data_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_h_docs.md)

### `keep`

```
            case LogicalType::kDouble:
            case LogicalType::kFloat16:  // need to be converted to float and keep order
            case Logic...
```

[↑ Back to docs](data_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_h_docs.md)

### `LineSegT`

```
template <>
std::string DataType::TypeToString<LineSegT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `LineT`

```
template <>
std::string DataType::TypeToString<LineT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `LogicalType`

```
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);

```

[↑ Back to docs](data_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_h_docs.md)

### `larger`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_h_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_type_h_docs.md)

### `logical_type`

```
#include "internal_types.h"
#include "type/logical_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](data_type_h_docs.md)


## M

### `MaxDataType`

```

    void MaxDataType(const DataType &right);
};
```

[↑ Back to docs](data_type_h_docs.md)

### `MixedT`

```
template <>
std::string DataType::TypeToString<MixedT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `MultiVectorT`

```
template <>
std::string DataType::TypeToString<MultiVectorT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `make_pair`

```
    T val = StringToValue<T>(val_str);
    return std::make_pair(idx, val);
}
```

[↑ Back to docs](data_type_h_docs.md)

### `maxbytes`

```
    // Read from a serialized version
    static std::shared_ptr<DataType> ReadAdv(const char *&ptr, int32_t maxbytes);

```

[↑ Back to docs](data_type_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)

### `method`

```
    std::shared_ptr<TypeInfo> type_info_{nullptr};
    // Static method
public:
```

[↑ Back to docs](data_type_h_docs.md)

### `move`

```

    DataType(DataType &&other) noexcept : type_(other.type_), plain_type_(other.plain_type_), type_info_(std::move(other.type_info_)) {}

```

[↑ Back to docs](data_type_h_docs.md)


## N

### `namespace`

```

namespace arrow {

```

[↑ Back to docs](data_type_h_docs.md)

### `need`

```
            case LogicalType::kDouble:
            case LogicalType::kFloat16:  // need to be converted to float and keep order
            case Logic...
```

[↑ Back to docs](data_type_h_docs.md)

### `nlohmann`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](data_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](data_type_h_docs.md)

### `noexcept`

```

    DataType(DataType &&other) noexcept : type_(other.type_), plain_type_(other.plain_type_), type_info_(std::move(other.type_info_)) {}

```

[↑ Back to docs](data_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)

### `npos`

```
    size_t i = sv.find(':');
    if (i == std::string::npos) {
        ParserError("Sparse value format: index:value");
```

[↑ Back to docs](data_type_h_docs.md)

### `nullptr`

```
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);

```

[↑ Back to docs](data_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](data_type_h_docs.md)

### `operator`

```

    DataType &operator=(const DataType &other) {
        if (this == &other)
```

[↑ Back to docs](data_type_h_docs.md)

### `order`

```
            case LogicalType::kDouble:
            case LogicalType::kFloat16:  // need to be converted to float and keep order
            case Logic...
```

[↑ Back to docs](data_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_h_docs.md)

### `other`

```

    DataType(const DataType &other) : type_(other.type_), plain_type_(other.plain_type_), type_info_(other.type_info_) {}

```

[↑ Back to docs](data_type_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](data_type_h_docs.md)

### `ParserError`

```
std::string DataType::TypeToString() {
    ParserError("Unexpected date type.");
    return std::string();
```

[↑ Back to docs](data_type_h_docs.md)

### `PathT`

```
// template <>
// std::string DataType::TypeToString<PathT>();
//
```

[↑ Back to docs](data_type_h_docs.md)

### `Plain`

```

    [[nodiscard]] inline bool Plain() const { return plain_type_; }

```

[↑ Back to docs](data_type_h_docs.md)

### `PointT`

```
template <>
std::string DataType::TypeToString<PointT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `PolygonT`

```
// template <>
// std::string DataType::TypeToString<PolygonT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `pair`

```
    template <typename T, typename IdxT>
    static std::pair<IdxT, T> StringToSparseValue(const std::string_view &sv);

```

[↑ Back to docs](data_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_h_docs.md)

### `plain_type_`

```

    DataType(const DataType &other) : type_(other.type_), plain_type_(other.plain_type_), type_info_(other.type_info_) {}

```

[↑ Back to docs](data_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](data_type_h_docs.md)

### `private`

```

private:
    LogicalType type_{LogicalType::kInvalid};
```

[↑ Back to docs](data_type_h_docs.md)

### `ptr`

```
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);

```

[↑ Back to docs](data_type_h_docs.md)

### `public`

```
class DataType {
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);
```

[↑ Back to docs](data_type_h_docs.md)


## R

### `Read`

```
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
    static std::shared_ptr<DataType> ReadAdv(const char *&ptr, int32_t maxb...
```

[↑ Back to docs](data_type_h_docs.md)

### `ReadAdv`

```
    // Read from a serialized version
    static std::shared_ptr<DataType> ReadAdv(const char *&ptr, int32_t maxbytes);

```

[↑ Back to docs](data_type_h_docs.md)

### `Reset`

```

    inline void Reset() {
        type_ = LogicalType::kInvalid;
```

[↑ Back to docs](data_type_h_docs.md)

### `RowID`

```
template <>
std::string DataType::TypeToString<RowID>();

```

[↑ Back to docs](data_type_h_docs.md)

### `remove`

```
        // 1. convert to u64
        // 2. remove duplicate
        // 3. build BinaryFuse filter
```

[↑ Back to docs](data_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_h_docs.md)

### `requires`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_h_docs.md)

### `reset`

```
        type_ = LogicalType::kInvalid;
        type_info_.reset();
        plain_type_ = false;
```

[↑ Back to docs](data_type_h_docs.md)

### `return`

```
        if (this == &other)
            return *this;
        type_ = other.type_;
```

[↑ Back to docs](data_type_h_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_h_docs.md)

### `Serialize`

```

    nlohmann::json Serialize() const;

```

[↑ Back to docs](data_type_h_docs.md)

### `Size`

```

    [[nodiscard]] size_t Size() const;

```

[↑ Back to docs](data_type_h_docs.md)

### `SmallIntT`

```
template <>
std::string DataType::TypeToString<SmallIntT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `Sparse`

```
    template <typename T, typename IdxT>
    static std::pair<IdxT, T> StringToSparseValue(const std::string_view &sv);

```

[↑ Back to docs](data_type_h_docs.md)

### `Static`

```
    std::shared_ptr<TypeInfo> type_info_{nullptr};
    // Static method
public:
```

[↑ Back to docs](data_type_h_docs.md)

### `StringDeserialize`

```
    static std::shared_ptr<DataType> Deserialize(std::string_view data_type_str);
    static std::shared_ptr<DataType> StringDeserialize(const std::st...
```

[↑ Back to docs](data_type_h_docs.md)

### `StringToSparseValue`

```
    template <typename T, typename IdxT>
    static std::pair<IdxT, T> StringToSparseValue(const std::string_view &sv);

```

[↑ Back to docs](data_type_h_docs.md)

### `StringToValue`

```
    template <typename T>
    static T StringToValue(const std::string_view &str_view);

```

[↑ Back to docs](data_type_h_docs.md)

### `SupportBloomFilter`

```

    [[nodiscard]] inline bool SupportBloomFilter() const {
        // 1. convert to u64
```

[↑ Back to docs](data_type_h_docs.md)

### `SupportMinMaxFilter`

```

    [[nodiscard]] inline bool SupportMinMaxFilter() const {
        switch (type_) {
```

[↑ Back to docs](data_type_h_docs.md)

### `serialized`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)

### `shared_ptr`

```
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);

```

[↑ Back to docs](data_type_h_docs.md)

### `size`

```

    [[nodiscard]] size_t Size() const;

```

[↑ Back to docs](data_type_h_docs.md)

### `size_t`

```

    [[nodiscard]] size_t Size() const;

```

[↑ Back to docs](data_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_h_docs.md)

### `static`

```

    static std::shared_ptr<DataType> Deserialize(std::string_view data_type_str);
    static std::shared_ptr<DataType> StringDeserialize(const std::s...
```

[↑ Back to docs](data_type_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](data_type_h_docs.md)

### `str_view`

```
    template <typename T>
    static T StringToValue(const std::string_view &str_view);

```

[↑ Back to docs](data_type_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](data_type_h_docs.md)

### `string_view`

```

    static std::shared_ptr<DataType> Deserialize(std::string_view data_type_str);
    static std::shared_ptr<DataType> StringDeserialize(const std::s...
```

[↑ Back to docs](data_type_h_docs.md)

### `substr`

```
    }
    std::string_view idx_str = sv.substr(0, i);
    std::string_view val_str = sv.substr(i + 1);
```

[↑ Back to docs](data_type_h_docs.md)

### `switch`

```
    inline bool IsNumeric() const {
        switch (type_) {
            case LogicalType::kTinyInt:
```

[↑ Back to docs](data_type_h_docs.md)


## T

### `TensorArrayT`

```
template <>
std::string DataType::TypeToString<TensorArrayT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `TensorT`

```
template <>
std::string DataType::TypeToString<TensorT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `TimeT`

```
template <>
std::string DataType::TypeToString<TimeT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `TimestampT`

```
template <>
std::string DataType::TypeToString<TimestampT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `TinyIntT`

```
template <>
std::string DataType::TypeToString<TinyIntT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](data_type_h_docs.md)

### `Tuple`

```

// template <> std::string DataType::TypeToString<TupleT>() { return "Tuple"; }
template <>
```

[↑ Back to docs](data_type_h_docs.md)

### `TupleT`

```

// template <> std::string DataType::TypeToString<TupleT>() { return "Tuple"; }
template <>
```

[↑ Back to docs](data_type_h_docs.md)

### `TypeInfo`

```
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);

```

[↑ Back to docs](data_type_h_docs.md)

### `TypeToString`

```
    template <typename T>
    static std::string TypeToString();

```

[↑ Back to docs](data_type_h_docs.md)

### `template`

```
public:
    template <typename T>
    static std::string TypeToString();
```

[↑ Back to docs](data_type_h_docs.md)

### `than`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)

### `true`

```
            case LogicalType::kDecimal: {
                return true;
            }
```

[↑ Back to docs](data_type_h_docs.md)

### `type`

```

#include "internal_types.h"
#include "type/logical_type.h"
```

[↑ Back to docs](data_type_h_docs.md)

### `type_`

```
#include "type/logical_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](data_type_h_docs.md)

### `type_info`

```
#include "type/logical_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](data_type_h_docs.md)

### `type_info_`

```
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);

```

[↑ Back to docs](data_type_h_docs.md)

### `type_info_ptr`

```
public:
    explicit DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr = nullptr);

```

[↑ Back to docs](data_type_h_docs.md)

### `typename`

```
public:
    template <typename T>
    static std::string TypeToString();
```

[↑ Back to docs](data_type_h_docs.md)


## U

### `Unexpected`

```
std::string DataType::TypeToString() {
    ParserError("Unexpected date type.");
    return std::string();
```

[↑ Back to docs](data_type_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_h_docs.md)

### `UuidT`

```
template <>
std::string DataType::TypeToString<UuidT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `u64`

```
    [[nodiscard]] inline bool SupportBloomFilter() const {
        // 1. convert to u64
        // 2. remove duplicate
```

[↑ Back to docs](data_type_h_docs.md)

### `uint8_t`

```
template <>
uint8_t DataType::StringToValue<uint8_t>(const std::string_view &str_view);

```

[↑ Back to docs](data_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)


## V

### `VarcharT`

```
template <>
std::string DataType::TypeToString<VarcharT>();

```

[↑ Back to docs](data_type_h_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_h_docs.md)

### `val`

```
    inline void Reset() {
        type_ = LogicalType::kInvalid;
        type_info_.reset();
```

[↑ Back to docs](data_type_h_docs.md)

### `val_str`

```
    std::string_view idx_str = sv.substr(0, i);
    std::string_view val_str = sv.substr(i + 1);
    IdxT idx = StringToValue<IdxT>(idx_str);
```

[↑ Back to docs](data_type_h_docs.md)

### `value`

```
    if (i == std::string::npos) {
        ParserError("Sparse value format: index:value");
    }
```

[↑ Back to docs](data_type_h_docs.md)

### `version`

```
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
    static std::shared_ptr<DataType> ReadAdv(const char *&ptr, int32_t maxb...
```

[↑ Back to docs](data_type_h_docs.md)

### `void`

```

    inline void Reset() {
        type_ = LogicalType::kInvalid;
```

[↑ Back to docs](data_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_h_docs.md)

### `Write`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    [[nodiscard]] int32_t GetSizeInBytes() cons...
```

[↑ Back to docs](data_type_h_docs.md)

### `WriteAdv`

```
    // Write to a char buffer
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
```

[↑ Back to docs](data_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
