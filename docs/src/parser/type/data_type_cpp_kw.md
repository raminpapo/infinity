# Keywords Index: data_type.cpp

**Source:** `src/parser/type/data_type.cpp`
**Total Keywords:** 337

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Array`

```
        case LogicalType::kTensor:
        case LogicalType::kTensorArray:
        case LogicalType::kMultiVector:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ArrayInfo`

```
            const auto &other_array_element_type = *other_array_type.value_type();
            auto *array_info = static_cast<const ArrayInfo *>(type_...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ArrayT`

```
template <>
std::string DataType::TypeToString<ArrayT>() {
    return "Array";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_cpp_docs.md)

### `array_element_type`

```
            const auto &other_array_type = static_cast<const arrow::ListType &>(other);
            const auto &other_array_element_type = *other_arra...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `array_info`

```
#include "serialize.h"
#include "type/info/array_info.h"
#include "type/info/decimal_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `arrow`

```

bool DataType::operator==(const arrow::DataType &other) const {
    switch (type_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `associated`

```
            const EmbeddingInfo *embedding_info = dynamic_cast<EmbeddingInfo *>(this->type_info_.get());
            ParserAssert(embedding_info != nu...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `auto`

```
        case LogicalType::kEmbedding: {
            auto *embedding_info = static_cast<EmbeddingInfo *>(type_info_.get());
            if (other.id() ...
```

[↑ Back to docs](data_type_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BFloat16`

```
        case LogicalType::kFloat16:
        case LogicalType::kBFloat16:
        case LogicalType::kDate:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BFloat16T`

```
template <>
std::string DataType::TypeToString<BFloat16T>() {
    return "BFloat16";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BOOL`

```
        case LogicalType::kBoolean:
            return other.id() == arrow::Type::BOOL;
        case LogicalType::kTinyInt:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BigInt`

```
        case LogicalType::kInteger:
        case LogicalType::kBigInt:
        case LogicalType::kHugeInt:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BigIntT`

```
template <>
std::string DataType::TypeToString<BigIntT>() {
    return "BigInt";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Bitmap`

```
        case LogicalType::kCircle:
            //        case kBitmap:
        case LogicalType::kUuid:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BitmapInfo`

```
            //            if (this->type_info_ != nullptr) {
            //                const BitmapInfo *bitmap_info = dynamic_cast<BitmapInfo *>(...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BitmapT`

```
// template <>
// std::string DataType::TypeToString<BitmapT>() {
//     return "Bitmap";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Blob`

```
            //        case kPolygon:
            //        case kBlob:
            plain_type_ = false;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BlobT`

```
// template <>
// std::string DataType::TypeToString<BlobT>() {
//     return "Blob";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Boolean`

```
    switch (logical_type) {
        case LogicalType::kBoolean: {
            plain_type_ = false;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BooleanT`

```
template <>
std::string DataType::TypeToString<BooleanT>() {
    return "Boolean";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Box`

```
        case LogicalType::kLineSeg:
        case LogicalType::kBox:
        case LogicalType::kCircle:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `BoxT`

```
template <>
std::string DataType::TypeToString<BoxT>() {
    return "Box";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `begin`

```
    uint8_t value{};
    auto res = std::from_chars(str.begin(), str.end(), value);
    if (res.ptr != str.data() + str.size()) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `big`

```
    if (res.ptr != str.data() + str.size()) {
        std::string error_msg = fmt::format("Error: parse big integer: {} to {}", str, value);
        s...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `bitmap_info`

```
#include "data_type.h"
#include "info/bitmap_info.h"
#include "serialize.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `bool`

```

bool DataType::operator==(const DataType &other) const {
    if (this == &other)
```

[↑ Back to docs](data_type_cpp_docs.md)

### `break`

```
            plain_type_ = false;
            break;
        }
```

[↑ Back to docs](data_type_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Circle`

```
        case LogicalType::kBox:
        case LogicalType::kCircle:
            //        case kBitmap:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `CircleT`

```
template <>
std::string DataType::TypeToString<CircleT>() {
    return "Circle";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `case`

```
    switch (logical_type) {
        case LogicalType::kBoolean: {
            plain_type_ = false;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `catch`

```
        value = std::stof(float_str);
    } catch (const std::exception &e) {
        std::string error_msg = fmt::format("Error: parse float: {} to {...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `cerr`

```
        std::string error_msg = fmt::format("Error: parse u8 integer: {} to {}", str, value);
        std::cerr << error_msg << std::endl;
        Par...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `char`

```
        case LogicalType::kMixed:
        case LogicalType::kVarchar:
        case LogicalType::kSparse:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](data_type_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `const`

```

std::string DataType::ToString() const {
    if (type_info_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_cpp_docs.md)


## D

### `DATE32`

```
        case LogicalType::kDate:
            return other.id() == arrow::Type::DATE32;
        case LogicalType::kTime:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `DOUBLE`

```
        case LogicalType::kDouble:
            return other.id() == arrow::Type::DOUBLE;
        case LogicalType::kDate:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `DataType`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Date`

```
        case LogicalType::kBFloat16:
        case LogicalType::kDate:
        case LogicalType::kTime:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `DateT`

```
        case LogicalType::kTime:
        case LogicalType::kDateTime:
        case LogicalType::kTimestamp:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `DateTime`

```
        case LogicalType::kTime:
        case LogicalType::kDateTime:
        case LogicalType::kTimestamp:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `DateTimeT`

```
template <>
std::string DataType::TypeToString<DateTimeT>() {
    return "DateTime";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Decimal`

```
        case LogicalType::kHugeInt:
        case LogicalType::kDecimal:
        case LogicalType::kFloat:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `DecimalInfo`

```
            if (this->type_info_ != nullptr) {
                const DecimalInfo *decimal_info = dynamic_cast<DecimalInfo *>(this->type_info_.get());
...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `DecimalT`

```
template <>
std::string DataType::TypeToString<DecimalT>() {
    return "Decimal";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Deserialize`

```

std::shared_ptr<DataType> DataType::Deserialize(std::string_view data_type_str) {
    simdjson::parser parser;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Dimension`

```
            WriteBufAdv<EmbeddingDataType>(ptr, embedding_info->Type());
            WriteBufAdv<int32_t>(ptr, int32_t(embedding_info->Dimension()));
...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Double`

```
        case LogicalType::kFloat:
        case LogicalType::kDouble:
        case LogicalType::kFloat16:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `DoubleT`

```
template <>
std::string DataType::TypeToString<DoubleT>() {
    return "Double";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `data`

```

#include "data_type.h"
#include "info/bitmap_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `data_type`

```

#include "data_type.h"
#include "info/bitmap_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `data_type_json`

```
    simdjson::parser parser;
    simdjson::padded_string data_type_json(data_type_str);
    simdjson::document doc = parser.iterate(data_type_json);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `data_type_str`

```

std::shared_ptr<DataType> DataType::Deserialize(std::string_view data_type_str) {
    simdjson::parser parser;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `data_type_string`

```

std::shared_ptr<DataType> DataType::StringDeserialize(const std::string &data_type_string) {
    const LogicalType logical_type = Str2LogicalType(dat...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `decimal_info`

```
#include "type/info/array_info.h"
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `default`

```
        }
        default: {
            return false;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `defined`

```
    FloatT value{};
#if defined(__APPLE__)
    auto ret = std::sscanf(str.data(), "%a", &value);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `dimension`

```
            EmbeddingDataType embedding_type = ReadBufAdv<EmbeddingDataType>(ptr);
            int32_t dimension = ReadBufAdv<int32_t>(ptr);
         ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `doc`

```
    simdjson::padded_string data_type_json(data_type_str);
    simdjson::document doc = parser.iterate(data_type_json);

```

[↑ Back to docs](data_type_cpp_docs.md)

### `document`

```
    simdjson::padded_string data_type_json(data_type_str);
    simdjson::document doc = parser.iterate(data_type_json);

```

[↑ Back to docs](data_type_cpp_docs.md)

### `double`

```
    auto ret = std::sscanf(str.data(), "%la", &value);
    ParserAssert((size_t)ret == str.size(), "Error: parse double error");
#else
```

[↑ Back to docs](data_type_cpp_docs.md)

### `double_str`

```
    try {
        const std::string double_str(str);
        value = std::stod(double_str);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `dynamic_cast`

```
            case LogicalType::kArray: {
                const auto *array_info = dynamic_cast<const ArrayInfo *>(this->type_info_.get());
            ...
```

[↑ Back to docs](data_type_cpp_docs.md)


## E

### `ElemType`

```
            auto *array_info = static_cast<const ArrayInfo *>(type_info_.get());
            return array_info->ElemType() == other_array_element_type...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Embedding`

```
        case LogicalType::kUuid:
        case LogicalType::kEmbedding:
        case LogicalType::kRowID: {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `EmbeddingDataType`

```
            case LogicalType::kEmbedding: {
                size += sizeof(EmbeddingDataType);
                size += sizeof(int32_t);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `EmbeddingInfo`

```
        case LogicalType::kEmbedding: {
            auto *embedding_info = static_cast<EmbeddingInfo *>(type_info_.get());
            if (other.id() ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `EmbeddingT`

```
template <>
std::string DataType::TypeToString<EmbeddingT>() {
    return "Embedding";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Error`

```

    ParserError(fmt::format("Max type of left: {} and right: {}", this->ToString(), right.ToString()));
}
```

[↑ Back to docs](data_type_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `element`

```
            const auto &other_array_type = static_cast<const arrow::ListType &>(other);
            const auto &other_array_element_type = *other_arra...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `element_type`

```
            const auto &other_array_type = static_cast<const arrow::ListType &>(other);
            const auto &other_array_element_type = *other_arra...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `else`

```
            return false;
        else
            return true;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `embedding`

```
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `embedding_info`

```
#include "type/info/decimal_info.h"
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `embedding_type`

```
        case LogicalType::kEmbedding: {
            EmbeddingDataType embedding_type = ReadBufAdv<EmbeddingDataType>(ptr);
            int32_t dimensi...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `empty`

```
BooleanT DataType::StringToValue<BooleanT>(const std::string_view &str) {
    if (str.empty()) {
        return BooleanT{};
```

[↑ Back to docs](data_type_cpp_docs.md)

### `end`

```
import std.compat;
#endif

```

[↑ Back to docs](data_type_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](data_type_cpp_docs.md)

### `endl`

```
        std::string error_msg = fmt::format("Error: parse u8 integer: {} to {}", str, value);
        std::cerr << error_msg << std::endl;
        Par...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `error`

```
    std::shared_ptr<TypeInfo> type_info{nullptr};
    if (auto type_info_json = doc["type_info"]; type_info_json.error() == simdjson::SUCCESS) {
     ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `error_msg`

```
    if (res.ptr != str.data() + str.size()) {
        std::string error_msg = fmt::format("Error: parse u8 integer: {} to {}", str, value);
        st...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `exception`

```
        value = std::stof(float_str);
    } catch (const std::exception &e) {
        std::string error_msg = fmt::format("Error: parse float: {} to {...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_cpp_docs.md)


## F

### `FIXED_SIZE_LIST`

```
            auto *embedding_info = static_cast<EmbeddingInfo *>(type_info_.get());
            if (other.id() == arrow::Type::FIXED_SIZE_LIST) {
     ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `FLOAT`

```
        case LogicalType::kFloat16:
            return other.id() == arrow::Type::HALF_FLOAT;
        case LogicalType::kBFloat16:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `False`

```
    }
    // TODO: should support True/False, maybe others
    std::string str_lower;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `FixedSizeListType`

```
            if (other.id() == arrow::Type::FIXED_SIZE_LIST) {
                const auto &list_type = static_cast<const arrow::FixedSizeListType &>(ot...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Float`

```
        case LogicalType::kDecimal:
        case LogicalType::kFloat:
        case LogicalType::kDouble:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Float16`

```
        case LogicalType::kDouble:
        case LogicalType::kFloat16:
        case LogicalType::kBFloat16:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Float16T`

```
template <>
std::string DataType::TypeToString<Float16T>() {
    return "Float16";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `FloatT`

```
template <>
std::string DataType::TypeToString<FloatT>() {
    return "Float";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `false`

```
        case LogicalType::kBoolean: {
            plain_type_ = false;
            break;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `float`

```
    auto ret = std::sscanf(str.data(), "%a", &value);
    ParserAssert((size_t)ret == str.size(), "Error: parse float error");
#else
```

[↑ Back to docs](data_type_cpp_docs.md)

### `float_str`

```
    try {
        const std::string float_str(str);
        value = std::stof(float_str);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `float_value`

```
Float16T DataType::StringToValue<Float16T>(const std::string_view &str) {
    FloatT float_value = StringToValue<FloatT>(str);
    return static_cast<...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `fmt`

```
    if (type_info_) {
        return fmt::format("{}({})", LogicalType2Str(type_), type_info_->ToString());
    }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `format`

```
    if (type_info_) {
        return fmt::format("{}({})", LogicalType2Str(type_), type_info_->ToString());
    }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `from`

```
        case LogicalType::kSparse: {
            // embedding type should get size from EmbeddingInfo
            return type_info_->Size();
```

[↑ Back to docs](data_type_cpp_docs.md)

### `from_chars`

```
    uint8_t value{};
    auto res = std::from_chars(str.begin(), str.end(), value);
    if (res.ptr != str.data() + str.size()) {
```

[↑ Back to docs](data_type_cpp_docs.md)


## G

### `GetSizeInBytes`

```

int32_t DataType::GetSizeInBytes() const {
    int32_t size = sizeof(LogicalType);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `get`

```
        case LogicalType::kEmbedding: {
            auto *embedding_info = static_cast<EmbeddingInfo *>(type_info_.get());
            if (other.id() ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `goes`

```
        case LogicalType::kArray: {
            ParserAssert(ptr_end > ptr, "ptr goes out of range when reading Array element DataType");
            ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_cpp_docs.md)


## H

### `HALF_FLOAT`

```
        case LogicalType::kFloat16:
            return other.id() == arrow::Type::HALF_FLOAT;
        case LogicalType::kBFloat16:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Heterogeneous`

```
std::string DataType::TypeToString<MixedT>() {
    return "Heterogeneous";
}
```

[↑ Back to docs](data_type_cpp_docs.md)

### `HugeInt`

```
        case LogicalType::kBigInt:
        case LogicalType::kHugeInt:
        case LogicalType::kDecimal:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `HugeIntT`

```
template <>
std::string DataType::TypeToString<HugeIntT>() {
    return "HugeInt";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `here`

```
            default:
                ParserError(fmt::format("Unexpected type {} here.", LogicalType2Str(this->type_)));
        }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_cpp_docs.md)


## I

### `INT16`

```
        case LogicalType::kSmallInt:
            return other.id() == arrow::Type::INT16;
        case LogicalType::kInteger:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `INT32`

```
        case LogicalType::kInteger:
            return other.id() == arrow::Type::INT32;
        case LogicalType::kBigInt:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `INT64`

```
        case LogicalType::kBigInt:
            return other.id() == arrow::Type::INT64;
        case LogicalType::kFloat16:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `INT8`

```
        case LogicalType::kTinyInt:
            return other.id() == arrow::Type::INT8;
        case LogicalType::kSmallInt:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `IndexType`

```
            WriteBufAdv<EmbeddingDataType>(ptr, sparse_info->DataType());
            WriteBufAdv<EmbeddingDataType>(ptr, sparse_info->IndexType());
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Integer`

```
        case LogicalType::kSmallInt:
        case LogicalType::kInteger:
        case LogicalType::kBigInt:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `IntegerT`

```
template <>
std::string DataType::TypeToString<IntegerT>() {
    return "Integer";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Interval`

```
        case LogicalType::kTimestamp:
        case LogicalType::kInterval:
        case LogicalType::kPoint:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `IntervalT`

```
template <>
std::string DataType::TypeToString<IntervalT>() {
    return "Interval";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Invalid`

```
        }
        case LogicalType::kInvalid:
            break;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `IsNumeric`

```

    if (this->IsNumeric() && right.IsNumeric()) {
        if (this->type_ > right.type_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](data_type_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](data_type_cpp_docs.md)

### `include`

```

#include "data_type.h"
#include "info/bitmap_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `index_type`

```
            EmbeddingDataType data_type = ReadBufAdv<EmbeddingDataType>(ptr);
            EmbeddingDataType index_type = ReadBufAdv<EmbeddingDataType>...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](data_type_cpp_docs.md)

### `info`

```
#include "data_type.h"
#include "info/bitmap_info.h"
#include "serialize.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `inner_type`

```
            if (tensor_type.value_type()->id() == arrow::Type::FIXED_SIZE_LIST) {
                const auto &inner_type = static_cast<const arrow::Fi...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `int32_t`

```

int32_t DataType::GetSizeInBytes() const {
    int32_t size = sizeof(LogicalType);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `int64_t`

```
                //            case LogicalType::kBitmap:
                //                size += sizeof(int64_t);
                //                ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `int8_t`

```

    const LogicalType logical_type = (LogicalType)(int8_t)doc["data_type"].get<int8_t>();

```

[↑ Back to docs](data_type_cpp_docs.md)

### `integer`

```
    if (res.ptr != str.data() + str.size()) {
        std::string error_msg = fmt::format("Error: parse u8 integer: {} to {}", str, value);
        st...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `iterate`

```
    simdjson::padded_string data_type_json(data_type_str);
    simdjson::document doc = parser.iterate(data_type_json);

```

[↑ Back to docs](data_type_cpp_docs.md)


## J

### `json`

```

nlohmann::json DataType::Serialize() const {
    nlohmann::json json_res;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `json_res`

```
nlohmann::json DataType::Serialize() const {
    nlohmann::json json_res;
    json_res["data_type"] = this->type_;
```

[↑ Back to docs](data_type_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `LIST`

```
            auto *embedding_info = static_cast<EmbeddingInfo *>(type_info_.get());
            if (other.id() == arrow::Type::FIXED_SIZE_LIST) {
     ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Line`

```
        case LogicalType::kPoint:
        case LogicalType::kLine:
        case LogicalType::kLineSeg:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `LineSegT`

```
template <>
std::string DataType::TypeToString<LineSegT>() {
    return "LineSegment";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `LineSegment`

```
std::string DataType::TypeToString<LineSegT>() {
    return "LineSegment";
}
```

[↑ Back to docs](data_type_cpp_docs.md)

### `LineT`

```
template <>
std::string DataType::TypeToString<LineT>() {
    return "Line";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ListType`

```
            if (other.id() == arrow::Type::FIXED_SIZE_LIST) {
                const auto &list_type = static_cast<const arrow::FixedSizeListType &>(ot...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `LogicalType`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `LogicalType2Str`

```
    if (type_info_) {
        return fmt::format("{}({})", LogicalType2Str(type_), type_info_->ToString());
    }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `LogicalTypeWidth`

```
        default: {
            return LogicalTypeWidth(type_);
        }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_cpp_docs.md)

### `left`

```

    ParserError(fmt::format("Max type of left: {} and right: {}", this->ToString(), right.ToString()));
}
```

[↑ Back to docs](data_type_cpp_docs.md)

### `length_limit`

```
            //                if (bitmap_info != nullptr)
            //                    limit = bitmap_info->length_limit();
            //       ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `libc`

```
#else
    // Used in libc++
    try {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_type_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_type_cpp_docs.md)

### `list_type`

```
            if (other.id() == arrow::Type::FIXED_SIZE_LIST) {
                const auto &list_type = static_cast<const arrow::FixedSizeListType &>(ot...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `logical_type`

```
#include "type/info/sparse_info.h"
#include "type/logical_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)


## M

### `MAX_BITMAP_SIZE_INTERNAL`

```
            //        case LogicalType::kBitmap: {
            //            int64_t limit = MAX_BITMAP_SIZE_INTERNAL;
            //            if (t...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Make`

```
            const auto array_element_type = DataType::ReadAdv(ptr, ptr_end - ptr);
            type_info = ArrayInfo::Make(std::move(*array_element_ty...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Max`

```

void DataType::MaxDataType(const DataType &right) {
    if (*this == right) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `MaxDataType`

```

void DataType::MaxDataType(const DataType &right) {
    if (*this == right) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `MixedT`

```
template <>
std::string DataType::TypeToString<MixedT>() {
    return "Heterogeneous";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `MultiVector`

```
        case LogicalType::kTensorArray:
        case LogicalType::kMultiVector:
        case LogicalType::kArray:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `MultiVectorT`

```
template <>
std::string DataType::TypeToString<MultiVectorT>() {
    return "MultiVector";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `make_shared`

```
    ParserAssert(maxbytes >= 0, "ptr goes out of range when reading DataType");
    std::shared_ptr<DataType> data_type = std::make_shared<DataType>(t...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `maxbytes`

```

std::shared_ptr<DataType> DataType::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `maybe`

```
    }
    // TODO: should support True/False, maybe others
    std::string str_lower;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `move`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](data_type_cpp_docs.md)

### `nlohmann`

```

nlohmann::json DataType::Serialize() const {
    nlohmann::json json_res;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `nullptr`

```
        return false;
    if (this->type_info_ == nullptr && other.type_info_ == nullptr) {
        return true;
```

[↑ Back to docs](data_type_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `operator`

```

bool DataType::operator==(const DataType &other) const {
    if (this == &other)
```

[↑ Back to docs](data_type_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `other`

```

bool DataType::operator==(const DataType &other) const {
    if (this == &other)
```

[↑ Back to docs](data_type_cpp_docs.md)

### `other_array_element_type`

```
            const auto &other_array_type = static_cast<const arrow::ListType &>(other);
            const auto &other_array_element_type = *other_arra...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `other_array_type`

```
            }
            const auto &other_array_type = static_cast<const arrow::ListType &>(other);
            const auto &other_array_element_type...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `others`

```
    }
    // TODO: should support True/False, maybe others
    std::string str_lower;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `out`

```
        case LogicalType::kArray: {
            ParserAssert(ptr_end > ptr, "ptr goes out of range when reading Array element DataType");
            ...
```

[↑ Back to docs](data_type_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](data_type_cpp_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ParserAssert`

```
            const EmbeddingInfo *embedding_info = dynamic_cast<EmbeddingInfo *>(this->type_info_.get());
            ParserAssert(embedding_info != nu...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ParserError`

```

    ParserError(fmt::format("Max type of left: {} and right: {}", this->ToString(), right.ToString()));
}
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Path`

```
        case LogicalType::kTuple: {
            //        case kPath:
            //        case kPolygon:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `PathT`

```
// template <>
// std::string DataType::TypeToString<PathT>() {
//     return "Path";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Point`

```
        case LogicalType::kInterval:
        case LogicalType::kPoint:
        case LogicalType::kLine:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `PointT`

```
template <>
std::string DataType::TypeToString<PointT>() {
    return "Point";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Polygon`

```
            //        case kPath:
            //        case kPolygon:
            //        case kBlob:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `PolygonT`

```
// template <>
// std::string DataType::TypeToString<PolygonT>() {
//     return "Polygon";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `padded_string`

```
    simdjson::parser parser;
    simdjson::padded_string data_type_json(data_type_str);
    simdjson::document doc = parser.iterate(data_type_json);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `parse`

```
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"
#include "type/logical_type.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `parser`

```
std::shared_ptr<DataType> DataType::Deserialize(std::string_view data_type_str) {
    simdjson::parser parser;
    simdjson::padded_string data_type_j...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `plain_type_`

```
        case LogicalType::kBoolean: {
            plain_type_ = false;
            break;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `precision`

```
        case LogicalType::kDecimal: {
            int64_t precision = 0;
            int64_t scale = 0;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ptr`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ptr_end`

```
std::shared_ptr<DataType> DataType::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
    LogicalType type...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `push_back`

```
    for (char ch : str) {
        str_lower.push_back(std::tolower(ch));
    }
```

[↑ Back to docs](data_type_cpp_docs.md)


## R

### `ReadAdv`

```

std::shared_ptr<DataType> DataType::ReadAdv(const char *&ptr, int32_t maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ReadBufAdv`

```
    const char *const ptr_end = ptr + maxbytes;
    LogicalType type = ReadBufAdv<LogicalType>(ptr);
    std::shared_ptr<TypeInfo> type_info{nullptr};
```

[↑ Back to docs](data_type_cpp_docs.md)

### `RowID`

```
        case LogicalType::kEmbedding:
        case LogicalType::kRowID: {
            plain_type_ = true;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `range`

```
        case LogicalType::kArray: {
            ParserAssert(ptr_end > ptr, "ptr goes out of range when reading Array element DataType");
            ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `raw_json`

```
            case LogicalType::kArray: {
                const auto element_type = DataType::Deserialize(type_info_json.raw_json());
                ty...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `reading`

```
        case LogicalType::kArray: {
            ParserAssert(ptr_end > ptr, "ptr goes out of range when reading Array element DataType");
            ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ret`

```
    if (type_info_) {
        return fmt::format("{}({})", LogicalType2Str(type_), type_info_->ToString());
    }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `return`

```
    if (type_info_) {
        return fmt::format("{}({})", LogicalType2Str(type_), type_info_->ToString());
    }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_type_cpp_docs.md)


## S

### `STRING`

```
        case LogicalType::kVarchar:
            return other.id() == arrow::Type::STRING;
        case LogicalType::kEmbedding: {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `STRUCT`

```
            const auto *sparse_info = static_cast<SparseInfo *>(type_info_.get());
            if (other.id() != arrow::Type::STRUCT) {
              ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `SUCCESS`

```
    std::shared_ptr<TypeInfo> type_info{nullptr};
    if (auto type_info_json = doc["type_info"]; type_info_json.error() == simdjson::SUCCESS) {
     ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Serialize`

```

nlohmann::json DataType::Serialize() const {
    nlohmann::json json_res;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Size`

```
            if (other.id() == arrow::Type::FIXED_SIZE_LIST) {
                const auto &list_type = static_cast<const arrow::FixedSizeListType &>(ot...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `SmallInt`

```
        case LogicalType::kTinyInt:
        case LogicalType::kSmallInt:
        case LogicalType::kInteger:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `SmallIntT`

```
template <>
std::string DataType::TypeToString<SmallIntT>() {
    return "SmallInt";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `SparseInfo`

```
        case LogicalType::kSparse: {
            const auto *sparse_info = static_cast<SparseInfo *>(type_info_.get());
            if (other.id() != ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `SparseStoreType`

```
                size += sizeof(int64_t);
                size += sizeof(SparseStoreType);
                break;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `StoreType`

```
                size += sizeof(int64_t);
                size += sizeof(SparseStoreType);
                break;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Str2LogicalType`

```
std::shared_ptr<DataType> DataType::StringDeserialize(const std::string &data_type_string) {
    const LogicalType logical_type = Str2LogicalType(data...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `StringDeserialize`

```

std::shared_ptr<DataType> DataType::StringDeserialize(const std::string &data_type_string) {
    const LogicalType logical_type = Str2LogicalType(dat...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `StringToValue`

```
template <>
BooleanT DataType::StringToValue<BooleanT>(const std::string_view &str) {
    if (str.empty()) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `StructType`

```
            }
            const auto &struct_type = static_cast<const arrow::StructType &>(other);
            return *sparse_info == struct_type;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `scale`

```
            int64_t precision = 0;
            int64_t scale = 0;
            if (this->type_info_ != nullptr) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `serialize`

```
#include "info/bitmap_info.h"
#include "serialize.h"
#include "type/info/array_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `shared_ptr`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `should`

```
        case LogicalType::kSparse: {
            // embedding type should get size from EmbeddingInfo
            return type_info_->Size();
```

[↑ Back to docs](data_type_cpp_docs.md)

### `simdjson`

```
std::shared_ptr<DataType> DataType::Deserialize(std::string_view data_type_str) {
    simdjson::parser parser;
    simdjson::padded_string data_type_j...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `size`

```

size_t DataType::Size() const {
    switch (type_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `size_t`

```

size_t DataType::Size() const {
    switch (type_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `sizeof`

```
int32_t DataType::GetSizeInBytes() const {
    int32_t size = sizeof(LogicalType);
    if (this->type_info_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `small`

```
    if (res.ptr != str.data() + str.size()) {
        std::string error_msg = fmt::format("Error: parse small integer: {} to {}", str, value);
       ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_cpp_docs.md)

### `sparse_info`

```
#include "type/info/embedding_info.h"
#include "type/info/sparse_info.h"
#include "type/logical_type.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `sscanf`

```
#if defined(__APPLE__)
    auto ret = std::sscanf(str.data(), "%a", &value);
    ParserAssert((size_t)ret == str.size(), "Error: parse float error");
```

[↑ Back to docs](data_type_cpp_docs.md)

### `static_cast`

```
        case LogicalType::kEmbedding: {
            auto *embedding_info = static_cast<EmbeddingInfo *>(type_info_.get());
            if (other.id() ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](data_type_cpp_docs.md)

### `stod`

```
        const std::string double_str(str);
        value = std::stod(double_str);
    } catch (const std::exception &e) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `stof`

```
        const std::string float_str(str);
        value = std::stof(float_str);
    } catch (const std::exception &e) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `store_type`

```
            int64_t dimension = ReadBufAdv<int64_t>(ptr);
            SparseStoreType store_type = ReadBufAdv<SparseStoreType>(ptr);
            auto ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `str_lower`

```
    // TODO: should support True/False, maybe others
    std::string str_lower;
    for (char ch : str) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `string`

```

std::string DataType::ToString() const {
    if (type_info_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `string_view`

```

std::shared_ptr<DataType> DataType::Deserialize(std::string_view data_type_str) {
    simdjson::parser parser;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `struct_type`

```
            }
            const auto &struct_type = static_cast<const arrow::StructType &>(other);
            return *sparse_info == struct_type;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `support`

```
    }
    // TODO: should support True/False, maybe others
    std::string str_lower;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `switch`

```
DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
  ...
```

[↑ Back to docs](data_type_cpp_docs.md)


## T

### `TIME32`

```
        case LogicalType::kTime:
            return other.id() == arrow::Type::TIME32;
        case LogicalType::kDateTime:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TIMESTAMP`

```
        case LogicalType::kDateTime:
            return other.id() == arrow::Type::TIMESTAMP;
        case LogicalType::kTimestamp:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TODO`

```
    }
    // TODO: should support True/False, maybe others
    std::string str_lower;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Tensor`

```
        case LogicalType::kSparse:
        case LogicalType::kTensor:
        case LogicalType::kTensorArray:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TensorArray`

```
        case LogicalType::kTensor:
        case LogicalType::kTensorArray:
        case LogicalType::kMultiVector:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TensorArrayT`

```
template <>
std::string DataType::TypeToString<TensorArrayT>() {
    return "TensorArray";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TensorT`

```
template <>
std::string DataType::TypeToString<TensorT>() {
    return "Tensor";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `There`

```
        default:
            // There's no type_info for other types
            break;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Time`

```
        case LogicalType::kDate:
        case LogicalType::kTime:
        case LogicalType::kDateTime:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TimeT`

```
template <>
std::string DataType::TypeToString<TimeT>() {
    return "Time";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Timestamp`

```
        case LogicalType::kDateTime:
        case LogicalType::kTimestamp:
        case LogicalType::kInterval:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TimestampT`

```
template <>
std::string DataType::TypeToString<TimestampT>() {
    return "Timestamp";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TinyInt`

```
        }
        case LogicalType::kTinyInt:
        case LogicalType::kSmallInt:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TinyIntT`

```
template <>
std::string DataType::TypeToString<TinyIntT>() {
    return "TinyInt";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `ToString`

```

std::string DataType::ToString() const {
    if (type_info_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `True`

```
    }
    // TODO: should support True/False, maybe others
    std::string str_lower;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Tuple`

```
        case LogicalType::kArray:
        case LogicalType::kTuple: {
            //        case kPath:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TupleT`

```

// template <> std::string DataType::TypeToString<TupleT>() { return "Tuple"; }
template <>
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Type`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TypeInfo`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `TypeToString`

```
template <>
std::string DataType::TypeToString<BooleanT>() {
    return "Boolean";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `template`

```

template <>
std::string DataType::TypeToString<BooleanT>() {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `tensor_array_type`

```
            }
            const auto &tensor_array_type = static_cast<const arrow::ListType &>(other);
            if (tensor_array_type.value_type()-...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `tensor_type`

```
            }
            const auto &tensor_type = static_cast<const arrow::ListType &>(other);
            if (tensor_type.value_type()->id() == arr...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](data_type_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `tiny`

```
    if (res.ptr != str.data() + str.size()) {
        std::string error_msg = fmt::format("Error: parse tiny integer: {} to {}", str, value);
        ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `tolower`

```
    for (char ch : str) {
        str_lower.push_back(std::tolower(ch));
    }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `true`

```
        case LogicalType::kRowID: {
            plain_type_ = true;
            break;
```

[↑ Back to docs](data_type_cpp_docs.md)

### `try`

```
    // Used in libc++
    try {
        const std::string float_str(str);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `type`

```

#include "data_type.h"
#include "info/bitmap_info.h"
```

[↑ Back to docs](data_type_cpp_docs.md)

### `type_`

```
#include "type/logical_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](data_type_cpp_docs.md)

### `type_info`

```
#include "type/logical_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](data_type_cpp_docs.md)

### `type_info_`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `type_info_json`

```
    std::shared_ptr<TypeInfo> type_info{nullptr};
    if (auto type_info_json = doc["type_info"]; type_info_json.error() == simdjson::SUCCESS) {
     ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `type_info_ptr`

```

DataType::DataType(LogicalType logical_type, std::shared_ptr<TypeInfo> type_info_ptr) : type_(logical_type), type_info_(std::move(type_info_ptr)) {
 ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `types`

```
        default:
            // There's no type_info for other types
            break;
```

[↑ Back to docs](data_type_cpp_docs.md)


## U

### `UUID`

```
std::string DataType::TypeToString<UuidT>() {
    return "UUID";
}
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Unexpected`

```
            default:
                ParserError(fmt::format("Unexpected type {} here.", LogicalType2Str(this->type_)));
        }
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Used`

```
#else
    // Used in libc++
    try {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `UuidT`

```
template <>
std::string DataType::TypeToString<UuidT>() {
    return "UUID";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `uint8_t`

```
template <>
uint8_t DataType::StringToValue<uint8_t>(const std::string_view &str) {
    if (str.empty()) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)


## V

### `Varchar`

```
        case LogicalType::kMixed:
        case LogicalType::kVarchar:
        case LogicalType::kSparse:
```

[↑ Back to docs](data_type_cpp_docs.md)

### `VarcharT`

```
template <>
std::string DataType::TypeToString<VarcharT>() {
    return "Varchar";
```

[↑ Back to docs](data_type_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_type_cpp_docs.md)

### `value`

```
            const auto &tensor_type = static_cast<const arrow::ListType &>(other);
            if (tensor_type.value_type()->id() == arrow::Type::FIXE...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `value_field`

```
            if (tensor_type.value_type()->id() == arrow::Type::FIXED_SIZE_LIST) {
                const auto &inner_type = static_cast<const arrow::Fi...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `value_type`

```
            const auto &tensor_type = static_cast<const arrow::ListType &>(other);
            if (tensor_type.value_type()->id() == arrow::Type::FIXE...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `void`

```

void DataType::MaxDataType(const DataType &right) {
    if (*this == right) {
```

[↑ Back to docs](data_type_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `WriteAdv`

```

void DataType::WriteAdv(char *&ptr) const {
    WriteBufAdv<LogicalType>(ptr, this->type_);
```

[↑ Back to docs](data_type_cpp_docs.md)

### `WriteBufAdv`

```
void DataType::WriteAdv(char *&ptr) const {
    WriteBufAdv<LogicalType>(ptr, this->type_);
    switch (this->type_) {
```

[↑ Back to docs](data_type_cpp_docs.md)

### `when`

```
        case LogicalType::kArray: {
            ParserAssert(ptr_end > ptr, "ptr goes out of range when reading Array element DataType");
            ...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_type_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_type_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_type_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_type_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
