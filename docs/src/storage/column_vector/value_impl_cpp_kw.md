# Keywords Index: value_impl.cpp

**Source:** `src/storage/column_vector/value_impl.cpp`
**Total Keywords:** 454

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Append`

```
                    const bool bit = (byte & (1u << j)) ? true : false;
                    auto status = builder->Append(bit);
                }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `AppendTensor`

```
    auto &tensor_array_info = value_info_->Get<TensorArrayValueInfo>();
    tensor_array_info.AppendTensor(ptr, bytes);
}
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `AppendToArrowArray`

```

void Value::AppendToArrowArray(const DataType &data_type, arrow::ArrayBuilder *array_builder) const {
    switch (data_type.type()) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `AppendToJson`

```

void Value::AppendToJson(const std::string &name, nlohmann::json &json) const {
    switch (type_.type()) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `AppendToTensorArray`

```

void Value::AppendToTensorArray(const char *ptr, size_t bytes) {
    if (type_.type() != LogicalType::kTensorArray) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ArrayBuilder`

```

void Embedding2Arrow(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, arrow::ArrayBuilder *value_builder) {
    switch (type...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ArrayInfo`

```
            auto *val_builder = list_builder->value_builder();
            const auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ArrayValueInfo`

```
    Value value(LogicalType::kTensorArray, std::move(type_info_ptr));
    value.value_info_ = std::make_shared<TensorArrayValueInfo>();
    return val...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Attempt`

```
        default: {
            UnrecoverableError(fmt::format("Attempt to output {} as integer", type_.ToString()));
        }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array`

```
import type_info;
import array_info;
import internal_types;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array1`

```
        case LogicalType::kTensorArray: {
            const auto &tensor_array1 = this->GetTensorArray();
            const auto &tensor_array2 = othe...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array2`

```
            const auto &tensor_array1 = this->GetTensorArray();
            const auto &tensor_array2 = other.GetTensorArray();
            return std...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array_builder`

```
void TensorArray2Arrow(const std::vector<std::span<char>> &tensor_array, const EmbeddingInfo *embedding_info, arrow::ArrayBuilder *value_builder) {
  ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array_element_type`

```
            const auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            const auto &array_element_type = array_i...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array_elements`

```

Value Value::MakeArray(std::vector<Value> array_elements, std::shared_ptr<TypeInfo> type_info_ptr) {
    if (type_info_ptr->type() != TypeInfoType::k...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array_elements_`

```

const std::vector<Value> &Value::GetArray() const { return this->value_info_->Get<ArrayValueInfo>().array_elements_; }

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array_info`

```
import type_info;
import array_info;
import internal_types;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `array_json`

```
                      const size_t embedding_dimension,
                      nlohmann::json &tensorarray_json) {
    for (const auto tensor_span : te...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `arrow`

```

void Embedding2Arrow(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, arrow::ArrayBuilder *value_builder) {
    switch (type...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `auto`

```
    for (size_t i = 0; i < dimension; ++i) {
        auto data = ((T *)(embedding.ptr))[i];
        if constexpr (std::is_same_v<decltype(data), Float...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `BFloat16T`

```
        auto data = ((T *)(embedding.ptr))[i];
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `BigIntT`

```

Value Value::MakeBigInt(BigIntT input) {
    Value value(LogicalType::kBigInt);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Binary`

```
    if (dimension % 8 != 0) {
        Status status = Status::SyntaxError("Binary embedding dimension should be the times of 8.");
        Recoverable...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Bit`

```

void BitmapEmbedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    if (dimension % 8 != 0) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `BitmapEmbedding2JsonInternal`

```

void BitmapEmbedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    if (dimension % 8 != 0) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `BooleanBuilder`

```
            }
            auto builder = dynamic_cast<arrow::BooleanBuilder *>(value_builder);
            const size_t byte_cnt = dimension / 8;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `BooleanT`

```

Value Value::MakeBool(BooleanT input) {
    Value value(LogicalType::kBoolean);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `BoxT`

```

Value Value::MakeBox(BoxT input) {
    Value value(LogicalType::kBox);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `basic_embedding_bytes`

```
    const size_t data_bytes = data_span.size();
    const size_t basic_embedding_bytes = EmbeddingT::EmbeddingSize(type, embedding_dimension);
    if ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `bfloat16`

```
    Value value(LogicalType::kBFloat16);
    value.value_.bfloat16 = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `big_int`

```
    Value value(LogicalType::kBigInt);
    value.value_.big_int = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `bit`

```
                for (size_t j = 0; j < 8; ++j) {
                    const bool bit = (byte & (1u << j)) ? true : false;
                    auto stat...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `bool`

```
                for (size_t j = 0; j < 8; ++j) {
                    const bool bit = (byte & (1u << j)) ? true : false;
                    auto stat...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `boolean`

```
    Value value(LogicalType::kBoolean);
    value.value_.boolean = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `bound_cast_func`

```
import :infinity_exception;
import :bound_cast_func;
import :cast_function;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `box`

```
    Value value(LogicalType::kBox);
    value.value_.box = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `break`

```
            BitmapEmbedding2JsonInternal(embedding, dimension, embedding_json);
            break;
        }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `buffer`

```
        case LogicalType::kFloat: {
            char buffer[20];
            auto [ptr, ec] = std::to_chars(buffer, buffer + sizeof(buffer), value_.fl...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `builder`

```

void Embedding2Arrow(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, arrow::ArrayBuilder *value_builder) {
    switch (type...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `byte`

```
    for (size_t i = 0; i < dimension / 8; ++i) {
        const u8 byte = array[i];
        for (size_t j = 0; j < 8; ++j) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `byte_cnt`

```
            auto builder = dynamic_cast<arrow::BooleanBuilder *>(value_builder);
            const size_t byte_cnt = dimension / 8;
            for (s...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `bytes`

```
void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const s...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `CircleT`

```

Value Value::MakeCircle(CircleT input) {
    Value value(LogicalType::kCircle);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `CopyUnionValue`

```
#endif
    CopyUnionValue(other);
}
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `case`

```
    switch (type) {
        case EmbeddingDataType::kElemBit: {
            BitmapEmbedding2JsonInternal(embedding, dimension, embedding_json);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `cases`

```
        case LogicalType::kInvalid: {
            UnrecoverableError("Unhandled cases.");
            return false;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `cast_function`

```
import :bound_cast_func;
import :cast_function;
import :column_vector;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `char`

```

void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `child`

```

            auto *index_builder = struct_builder->child(0);
            auto *value_builder = struct_builder->child(1);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `circle`

```
    Value value(LogicalType::kCircle);
    value.value_.circle = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `code`

```
    }
    UnrecoverableError("Unreachable code.");
    return -1;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `column_vector`

```
import :cast_function;
import :column_vector;
import :default_values;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `const`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `const_cast`

```
            }
            const EmbeddingT embedding(const_cast<char *>(data_span.data()), false);

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `constexpr`

```
        auto data = ((T *)(embedding.ptr))[i];
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `conversion`

```
            if (ec != std::errc()) {
                UnrecoverableError("Float to string conversion failed.");
            }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_impl_cpp_docs.md)


## D

### `DataSize`

```
    size_t raw_indice_len = sparse_info->IndiceSize(nnz);
    size_t raw_data_len = sparse_info->DataSize(nnz);
    Value value(LogicalType::kSparse, ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `DataType`

```

void Embedding2Json(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, nlohmann::json &embedding_json) {
    switch (type) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Date32Builder`

```
        case LogicalType::kDate: {
            auto *builder = dynamic_cast<::arrow::Date32Builder *>(array_builder);
            auto status = builde...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `DateT`

```

Value Value::MakeDate(DateT input) {
    Value value(LogicalType::kDate);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `DateTimeT`

```

Value Value::MakeDateTime(DateTimeT input) {
    Value value(LogicalType::kDateTime);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `DecimalT`

```

Value Value::MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr) {
    Value value(LogicalType::kDecimal, type_info_ptr);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("Value");
#endif
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Dimension`

```
    const auto type = embedding_info->Type();
    const auto dimension = embedding_info->Dimension();
    auto *tensor_builder = dynamic_cast<arrow::F...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Double`

```
        }
        case EmbeddingDataType::kElemDouble: {
            Embedding2JsonInternal<double>(embedding, dimension, embedding_json);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `DoubleBuilder`

```
        case EmbeddingDataType::kElemDouble: {
            auto builder = dynamic_cast<arrow::DoubleBuilder *>(value_builder);
            for (size_t...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `DoubleT`

```

Value Value::MakeDouble(DoubleT input) {
    Value value(LogicalType::kDouble);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data`

```
import embedding_type;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data1`

```
        case LogicalType::kTensor: {
            const std::span<char> data1 = this->GetEmbedding();
            const std::span<char> data2 = other.G...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data2`

```
            const std::span<char> data1 = this->GetEmbedding();
            const std::span<char> data2 = other.GetEmbedding();
            return std...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data_`

```
import embedding_type;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data_bytes`

```
void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const s...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data_embedding`

```
            EmbeddingT index_embedding(index.data(), false);
            EmbeddingT data_embedding(data.data(), false);
            auto *list_index_b...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data_len`

```
    size_t raw_indice_len = sparse_info->IndiceSize(nnz);
    size_t raw_data_len = sparse_info->DataSize(nnz);
    Value value(LogicalType::kSparse, ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data_ptr`

```

Value Value::MakeSparse(const char *raw_data_ptr, const char *raw_idx_ptr, size_t nnz, const std::shared_ptr<TypeInfo> type_info) {
    const auto *s...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data_span`

```

void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `data_type`

```
import embedding_type;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `date`

```
    Value value(LogicalType::kDate);
    value.value_.date = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `datetime`

```
    Value value(LogicalType::kDateTime);
    value.value_.datetime = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `decimal`

```
    Value value(LogicalType::kDecimal, type_info_ptr);
    value.value_.decimal = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `decltype`

```
        auto data = ((T *)(embedding.ptr))[i];
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `default`

```
import :column_vector;
import :default_values;
import :status;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `default_values`

```
import :column_vector;
import :default_values;
import :status;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `dimension`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `double`

```
        case EmbeddingDataType::kElemDouble: {
            Embedding2JsonInternal<double>(embedding, dimension, embedding_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `dynamic_cast`

```
            }
            auto builder = dynamic_cast<arrow::BooleanBuilder *>(value_builder);
            const size_t byte_cnt = dimension / 8;
```

[↑ Back to docs](value_impl_cpp_docs.md)


## E

### `EMBEDDING_VALUE_INFO`

```
EmbeddingValueInfo::EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes)
    : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VAL...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ElemType`

```
            const auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            const auto &array_element_type = array_i...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Embedding`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Embedding2Arrow`

```

void Embedding2Arrow(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, arrow::ArrayBuilder *value_builder) {
    switch (type...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Embedding2Json`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Embedding2JsonInternal`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Embedding2String`

```
            const EmbeddingT embedding(data_span.data(), false);
            return EmbeddingT::Embedding2String(embedding, embedding_info->Type(), em...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `EmbeddingDataType`

```

void Embedding2Json(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, nlohmann::json &embedding_json) {
    switch (type) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `EmbeddingInfo`

```

void Tensor2Arrow(std::span<char> tensor, const EmbeddingInfo *embedding_info, arrow::ArrayBuilder *value_builder) {
    const size_t data_bytes = te...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `EmbeddingSize`

```
    const size_t data_bytes = data_span.size();
    const size_t basic_embedding_bytes = EmbeddingT::EmbeddingSize(type, embedding_dimension);
    if ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `EmbeddingT`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `EmbeddingType`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `EmbeddingValueInfo`

```

EmbeddingValueInfo::EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes)
    : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VA...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ExtraValueInfo`

```
EmbeddingValueInfo::EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes)
    : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VAL...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ExtraValueInfoType`

```
EmbeddingValueInfo::EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes)
    : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VAL...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `elem`

```
        for (size_t j = 0; j < 8; ++j) {
            int8_t elem = (byte & (1 << j)) ? 1 : 0;
            embedding_json.push_back(elem);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `else`

```
            embedding_json.push_back(static_cast<f32>(data));
        } else {
            embedding_json.push_back(data);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `embedding`

```
import sparse_info;
import embedding_info;
import logical_type;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `embedding_dimension`

```

void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `embedding_info`

```
import sparse_info;
import embedding_info;
import logical_type;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `embedding_json`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `embedding_num`

```
    }
    const size_t embedding_num = data_bytes / basic_embedding_bytes;
    EmbeddingT embedding(nullptr, false);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `embedding_type`

```
import logical_type;
import embedding_type;
import data_type;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `embedding_value_info`

```
            const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_.type_info().get());
            const auto &embedding_value_infos = ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `embedding_value_infos`

```
            const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_.type_info().get());
            const auto &embedding_value_infos = ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `emplace_back`

```
        Embedding2Json(embedding, type, embedding_dimension, embedding_json);
        tensor_json.emplace_back(std::move(embedding_json));
    }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::DecrObjectCount("Value");
#endif
}
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `equal`

```
            const std::span<char> data2 = other.GetEmbedding();
            return std::ranges::equal(data1, data2);
        }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `errc`

```
            auto [ptr, ec] = std::to_chars(buffer, buffer + sizeof(buffer), value_.float32);
            if (ec != std::errc()) {
                Unre...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## F

### `FixedSizeListBuilder`

```
    const auto dimension = embedding_info->Dimension();
    auto *tensor_builder = dynamic_cast<arrow::FixedSizeListBuilder *>(value_builder);
    Emb...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Float`

```
        auto data = ((T *)(embedding.ptr))[i];
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Float16T`

```
        auto data = ((T *)(embedding.ptr))[i];
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `FloatBuilder`

```
        case EmbeddingDataType::kElemFloat: {
            auto builder = dynamic_cast<arrow::FloatBuilder *>(value_builder);
            for (size_t i...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `FloatT`

```

Value Value::MakeFloat(FloatT input) {
    Value value(LogicalType::kFloat);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `f32`

```
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat16T>) {
            embedding_json.push_back(st...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `f64`

```
        case EmbeddingDataType::kElemDouble: {
            Sparse2JsonInternal1<IndexT, f64>(sparse_value_info, sparse_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `failed`

```
            if (ec != std::errc()) {
                UnrecoverableError("Float to string conversion failed.");
            }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `fallthrough`

```
        case EmbeddingDataType::kElemBit:
            [[fallthrough]];
        case EmbeddingDataType::kElemInvalid: {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `false`

```
    const size_t embedding_num = data_bytes / basic_embedding_bytes;
    EmbeddingT embedding(nullptr, false);
    for (size_t i = 0; i < embedding_nu...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `fixedlist_builder`

```

            auto *fixedlist_builder = dynamic_cast<arrow::FixedSizeListBuilder *>(array_builder);
            auto status = fixedlist_builder->Append...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `float`

```
        case EmbeddingDataType::kElemFloat: {
            Embedding2JsonInternal<float>(embedding, dimension, embedding_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `float16`

```
    Value value(LogicalType::kFloat16);
    value.value_.float16 = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `float32`

```
    Value value(LogicalType::kFloat);
    value.value_.float32 = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `float64`

```
    Value value(LogicalType::kDouble);
    value.value_.float64 = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `fmt`

```
    if (type_info_ptr->type() != TypeInfoType::kEmbedding) {
        UnrecoverableError(fmt::format("Value::MakeEmbedding(type_info_ptr={}) is not sup...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `format`

```
    if (type_info_ptr->type() != TypeInfoType::kEmbedding) {
        UnrecoverableError(fmt::format("Value::MakeEmbedding(type_info_ptr={}) is not sup...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `forward`

```
#endif
    MoveUnionValue(std::forward<Value>(other));
}
```

[↑ Back to docs](value_impl_cpp_docs.md)


## G

### `Get`

```
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    auto [nnz, indice_span, data_span] = sparse_val...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GetArray`

```
        case LogicalType::kArray: {
            const auto &array1 = this->GetArray();
            const auto &array2 = other.GetArray();
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GetData`

```
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    auto [nnz, indice_span, data_span] = sparse_val...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GetEmbedding`

```
        case LogicalType::kTensor: {
            const std::span<char> data1 = this->GetEmbedding();
            const std::span<char> data2 = other.G...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GetEpochTime`

```
            auto *builder = dynamic_cast<::arrow::TimestampBuilder *>(array_builder);
            auto status = builder->Append(value_.datetime.GetEpo...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GetSparse`

```
        case LogicalType::kSparse: {
            const auto &sparse1 = GetSparse();
            const auto &sparse2 = other.GetSparse();
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GetString`

```
        case LogicalType::kVarchar: {
            const std::string &s1 = this->value_info_->Get<StringValueInfo>().GetString();
            const std...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GetTensorArray`

```
        case LogicalType::kTensorArray: {
            const auto &tensor_array1 = this->GetTensorArray();
            const auto &tensor_array2 = othe...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GetValue`

```
template <>
BooleanT Value::GetValue() const {
    if (type_.type() != LogicalType::kBoolean) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("Value");
#endif
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `get`

```
    for (const auto &[ptr, bytes] : ptr_bytes) {
        std::memcpy(data_.get() + offset, ptr, bytes);
        offset += bytes;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `getter`

```

// Value getter
template <>
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `global_resource_usage`

```
import data_type;
import global_resource_usage;

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## H

### `HalfFloatBuilder`

```
        case EmbeddingDataType::kElemFloat16: {
            auto builder = dynamic_cast<arrow::HalfFloatBuilder *>(value_builder);
            for (si...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `HugeIntT`

```

Value Value::MakeHugeInt(HugeIntT input) {
    Value value(LogicalType::kHugeInt);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `huge_int`

```
    Value value(LogicalType::kHugeInt);
    value.value_.huge_int = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
Value::~Value() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("Value");
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Value");
#endif
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `IndexT`

```

template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `IndexType`

```
void Sparse2Json(const SparseValueInfo &sparse_value_info, const SparseInfo *sparse_info, nlohmann::json &sparse_json) {
    switch (sparse_info->Inde...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `IndiceSize`

```

    size_t raw_indice_len = sparse_info->IndiceSize(nnz);
    size_t raw_data_len = sparse_info->DataSize(nnz);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Int16Builder`

```
        case EmbeddingDataType::kElemInt16: {
            auto builder = dynamic_cast<arrow::Int16Builder *>(value_builder);
            for (size_t i...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Int32Builder`

```
        case EmbeddingDataType::kElemInt32: {
            auto builder = dynamic_cast<arrow::Int32Builder *>(value_builder);
            for (size_t i...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Int64Builder`

```
        case EmbeddingDataType::kElemInt64: {
            auto builder = dynamic_cast<arrow::Int64Builder *>(value_builder);
            for (size_t i...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Int8Builder`

```
        case EmbeddingDataType::kElemInt8: {
            auto builder = dynamic_cast<arrow::Int8Builder *>(value_builder);
            for (size_t i =...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `IntegerT`

```

Value Value::MakeInt(IntegerT input) {
    Value value(LogicalType::kInteger);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `IntervalT`

```

Value Value::MakeInterval(IntervalT input) {
    Value value(LogicalType::kInterval);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Invalid`

```
        }
        case EmbeddingDataType::kElemInvalid: {
            Status status = Status::SyntaxError("Unexpected embedding type");
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `IsInlined`

```
    Value value(LogicalType::kVarchar);
    if (input.IsInlined()) {
        value.value_info_ = std::make_shared<StringValueInfo>(std::string_view{in...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `i16`

```
        case EmbeddingDataType::kElemInt16: {
            Sparse2JsonInternal1<IndexT, i16>(sparse_value_info, sparse_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `i32`

```
        case EmbeddingDataType::kElemInt32: {
            Sparse2JsonInternal1<IndexT, i32>(sparse_value_info, sparse_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `i64`

```
        case EmbeddingDataType::kElemInt64: {
            Sparse2JsonInternal1<IndexT, i64>(sparse_value_info, sparse_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ifdef`

```
Value::~Value() {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("Value");
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `implemented`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Not implemented.");
        }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `import`

```

import :value;
import :logger;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `index`

```
    for (size_t i = 0; i < nnz; ++i) {
        auto index = reinterpret_cast<IndexT *>(indice_span.data())[i];
        auto data = reinterpret_cast<Da...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `index_builder`

```

            auto *index_builder = struct_builder->child(0);
            auto *value_builder = struct_builder->child(1);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `index_embedding`

```

            EmbeddingT index_embedding(index.data(), false);
            EmbeddingT data_embedding(data.data(), false);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `indice_len`

```

    size_t raw_indice_len = sparse_info->IndiceSize(nnz);
    size_t raw_data_len = sparse_info->DataSize(nnz);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `indice_ptr`

```

Value Value::MakeSparse(size_t nnz, std::unique_ptr<char[]> indice_ptr, std::unique_ptr<char[]> data_ptr, const std::shared_ptr<TypeInfo> type_info) ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `indice_span`

```
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    auto [nnz, indice_span, data_span] = sparse_val...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:value.impl;

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:value.impl;

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :bound_cast_func;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `input`

```

Value Value::MakeBool(BooleanT input) {
    Value value(LogicalType::kBoolean);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `int16_t`

```
        case EmbeddingDataType::kElemInt16: {
            Embedding2JsonInternal<int16_t>(embedding, dimension, embedding_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `int32_t`

```
        case EmbeddingDataType::kElemInt32: {
            Embedding2JsonInternal<int32_t>(embedding, dimension, embedding_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `int64_t`

```
        case EmbeddingDataType::kElemInt64: {
            Embedding2JsonInternal<int64_t>(embedding, dimension, embedding_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `int8_t`

```
        for (size_t j = 0; j < 8; ++j) {
            int8_t elem = (byte & (1 << j)) ? 1 : 0;
            embedding_json.push_back(elem);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `integer`

```
    Value value(LogicalType::kInteger);
    value.value_.integer = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `internal_types`

```
import array_info;
import internal_types;
import sparse_info;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `interval`

```
    Value value(LogicalType::kInterval);
    value.value_.interval = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `invalid`

```
    if (const size_t len = embedding_info->Size(); len == 0) {
        auto status = Status::SyntaxError(fmt::format("Value::MakeTensorArray(unit embe...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `is_same_v`

```
        auto data = ((T *)(embedding.ptr))[i];
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## J

### `json`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `LOG_ERROR`

```
                Status status = Status::SyntaxError("Bit embedding dimension should be the times of 8.");
                LOG_ERROR(status.message());...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `LineSegT`

```

Value Value::MakeLineSegment(LineSegT input) {
    Value value(LogicalType::kLineSeg);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `LineT`

```

Value Value::MakeLine(LineT input) {
    Value value(LogicalType::kLine);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ListBuilder`

```
    const auto dimension = embedding_info->Dimension();
    auto *tensor_builder = dynamic_cast<arrow::FixedSizeListBuilder *>(value_builder);
    Emb...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `LogicalType`

```
Value Value::MakeNull() {
    Value value(LogicalType::kNull);
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `len`

```
    : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
    len_ = 0;
    for (const auto &[ptr, bytes] : ptr_bytes) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `len_`

```
    : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
    len_ = 0;
    for (const auto &[ptr, bytes] : ptr_bytes) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `length_`

```
    if (input.IsInlined()) {
        value.value_info_ = std::make_shared<StringValueInfo>(std::string_view{input.short_.data_, input.length_});
    }...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `line`

```
    Value value(LogicalType::kLine);
    value.value_.line = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `line_segment`

```
    Value value(LogicalType::kLineSeg);
    value.value_.line_segment = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `list_builder`

```

            auto *fixedlist_builder = dynamic_cast<arrow::FixedSizeListBuilder *>(array_builder);
            auto status = fixedlist_builder->Append...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `list_index_builder`

```
            EmbeddingT data_embedding(data.data(), false);
            auto *list_index_builder = dynamic_cast<arrow::ListBuilder *>(index_builder);
 ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `list_value_builder`

```
            if (value_builder) {
                auto *list_value_builder = dynamic_cast<arrow::ListBuilder *>(value_builder);
                status ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `logger`

```
import :value;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;
import embedding_type;
```

[↑ Back to docs](value_impl_cpp_docs.md)


## M

### `MakeArray`

```

Value Value::MakeArray(std::vector<Value> array_elements, std::shared_ptr<TypeInfo> type_info_ptr) {
    if (type_info_ptr->type() != TypeInfoType::k...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeBFloat16`

```

Value Value::MakeBFloat16(BFloat16T input) {
    Value value(LogicalType::kBFloat16);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeBigInt`

```

Value Value::MakeBigInt(BigIntT input) {
    Value value(LogicalType::kBigInt);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeBool`

```

Value Value::MakeBool(BooleanT input) {
    Value value(LogicalType::kBoolean);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeBox`

```

Value Value::MakeBox(BoxT input) {
    Value value(LogicalType::kBox);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeCircle`

```

Value Value::MakeCircle(CircleT input) {
    Value value(LogicalType::kCircle);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeDate`

```

Value Value::MakeDate(DateT input) {
    Value value(LogicalType::kDate);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeDateTime`

```

Value Value::MakeDateTime(DateTimeT input) {
    Value value(LogicalType::kDateTime);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeDecimal`

```

Value Value::MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr) {
    Value value(LogicalType::kDecimal, type_info_ptr);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeDouble`

```

Value Value::MakeDouble(DoubleT input) {
    Value value(LogicalType::kDouble);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeEmbedding`

```

Value Value::MakeEmbedding(const char *ptr, std::shared_ptr<TypeInfo> type_info_ptr) {
    if (type_info_ptr->type() != TypeInfoType::kEmbedding) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeEmptyArray`

```

Value Value::MakeEmptyArray() {
    Value value(LogicalType::kEmptyArray);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeFloat`

```

Value Value::MakeFloat(FloatT input) {
    Value value(LogicalType::kFloat);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeFloat16`

```

Value Value::MakeFloat16(Float16T input) {
    Value value(LogicalType::kFloat16);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeHugeInt`

```

Value Value::MakeHugeInt(HugeIntT input) {
    Value value(LogicalType::kHugeInt);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeInt`

```

Value Value::MakeInt(IntegerT input) {
    Value value(LogicalType::kInteger);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeInterval`

```

Value Value::MakeInterval(IntervalT input) {
    Value value(LogicalType::kInterval);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeInvalid`

```

Value Value::MakeInvalid() {
    Value value(LogicalType::kInvalid);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeLine`

```

Value Value::MakeLine(LineT input) {
    Value value(LogicalType::kLine);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeLineSegment`

```

Value Value::MakeLineSegment(LineSegT input) {
    Value value(LogicalType::kLineSeg);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeMultiVector`

```

Value Value::MakeMultiVector(const char *ptr, size_t bytes, std::shared_ptr<TypeInfo> type_info_ptr) {
    if (type_info_ptr->type() != TypeInfoType:...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeMultiVectorValueInfo`

```
    Value value(LogicalType::kMultiVector, std::move(type_info_ptr));
    value.value_info_ = EmbeddingValueInfo::MakeMultiVectorValueInfo(ptr, bytes)...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeNull`

```

Value Value::MakeNull() {
    Value value(LogicalType::kNull);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakePoint`

```

Value Value::MakePoint(PointT input) {
    Value value(LogicalType::kPoint);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeRow`

```

Value Value::MakeRow(RowID input) {
    Value value(LogicalType::kRowID);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeSmallInt`

```

Value Value::MakeSmallInt(SmallIntT input) {
    Value value(LogicalType::kSmallInt);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeSparse`

```

Value Value::MakeSparse(const char *raw_data_ptr, const char *raw_idx_ptr, size_t nnz, const std::shared_ptr<TypeInfo> type_info) {
    const auto *s...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeTensor`

```

Value Value::MakeTensor(const char *ptr, size_t bytes, std::shared_ptr<TypeInfo> type_info_ptr) {
    if (type_info_ptr->type() != TypeInfoType::kEmb...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeTensorArray`

```

Value Value::MakeTensorArray(std::shared_ptr<TypeInfo> type_info_ptr) {
    if (type_info_ptr->type() != TypeInfoType::kEmbedding) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeTensorValueInfo`

```
    Value value(LogicalType::kTensor, std::move(type_info_ptr));
    value.value_info_ = EmbeddingValueInfo::MakeTensorValueInfo(ptr, bytes);
    retu...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeTime`

```

Value Value::MakeTime(TimeT input) {
    Value value(LogicalType::kTime);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeTimestamp`

```

Value Value::MakeTimestamp(TimestampT input) {
    Value value(LogicalType::kTimestamp);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeTinyInt`

```

Value Value::MakeTinyInt(TinyIntT input) {
    Value value(LogicalType::kTinyInt);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeUuid`

```

Value Value::MakeUuid(UuidT input) {
    Value value(LogicalType::kUuid);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeValue`

```
// Value maker
Value Value::MakeValue(DataType type) {
    Value value(type.type(), type.type_info());
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MakeVarchar`

```

Value Value::MakeVarchar(std::string str) {
    Value value(LogicalType::kVarchar);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `MoveUnionValue`

```
#endif
    MoveUnionValue(std::forward<Value>(other));
}
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `make_shared`

```
    Value value(LogicalType::kVarchar);
    value.value_info_ = std::make_shared<StringValueInfo>(std::move(str));
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `make_unique`

```
    }
    data_ = std::make_unique<char[]>(len_);
    size_t offset = 0;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `maker`

```

// Value maker
Value Value::MakeValue(DataType type) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `matched`

```
    if (type_.type() != LogicalType::kBoolean) {
        UnrecoverableError(fmt::format("Not matched type: {}", type_.ToString()));
    }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `memcpy`

```
    for (const auto &[ptr, bytes] : ptr_bytes) {
        std::memcpy(data_.get() + offset, ptr, bytes);
        offset += bytes;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `message`

```
                Status status = Status::SyntaxError("Bit embedding dimension should be the times of 8.");
                LOG_ERROR(status.message());...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `mismatch`

```
    if (data_bytes == 0 or data_bytes % basic_embedding_bytes != 0) {
        UnrecoverableError("Tensor data size mismatch.");
    }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `module`

```

module infinity_core:value.impl;

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `move`

```
        Embedding2Json(embedding, type, embedding_dimension, embedding_json);
        tensor_json.emplace_back(std::move(embedding_json));
    }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `multiple`

```
    if (const size_t len = embedding_info->Size(); len == 0 or bytes % len != 0) {
        auto status = Status::SyntaxError(fmt::format("Value::MakeM...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## N

### `Not`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Not implemented.");
        }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `nlohmann`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `nnz`

```
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    auto [nnz, indice_span, data_span] = sparse_val...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `nnz1`

```
            const auto &sparse2 = other.GetSparse();
            const auto &[nnz1, raw_idx1, raw_data1] = sparse1;
            const auto &[nnz2, raw...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `nnz2`

```
            const auto &[nnz1, raw_idx1, raw_data1] = sparse1;
            const auto &[nnz2, raw_idx2, raw_data2] = sparse2;
            return nnz1 ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `noexcept`

```

Value::Value(Value &&other) noexcept : type_(other.type_) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `null`

```
    const size_t embedding_num = data_bytes / basic_embedding_bytes;
    EmbeddingT embedding(nullptr, false);
    for (size_t i = 0; i < embedding_nu...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `nullptr`

```
    const size_t embedding_num = data_bytes / basic_embedding_bytes;
    EmbeddingT embedding(nullptr, false);
    for (size_t i = 0; i < embedding_nu...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `numeric_limits`

```
    UnrecoverableError(fmt::format("Attempt to output {} as float", type_.ToString()));
    return std::numeric_limits<f32>::quiet_NaN();
}
```

[↑ Back to docs](value_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `offset`

```
    data_ = std::make_unique<char[]>(len_);
    size_t offset = 0;
    for (const auto &[ptr, bytes] : ptr_bytes) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `operator`

```

Value &Value::operator=(const Value &other) {
    if (this == &other)
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `oss`

```
            const size_t basic_embedding_bytes = embedding_info->Size();
            std::ostringstream oss;
            oss << '[';
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ostringstream`

```
            const size_t basic_embedding_bytes = embedding_info->Size();
            std::ostringstream oss;
            oss << '[';
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `other`

```

Value::Value(const Value &other) : type_(other.type_) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `output`

```
        default: {
            UnrecoverableError(fmt::format("Attempt to output {} as integer", type_.ToString()));
        }
```

[↑ Back to docs](value_impl_cpp_docs.md)


## P

### `PointT`

```

Value Value::MakePoint(PointT input) {
    Value value(LogicalType::kPoint);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `pair`

```

EmbeddingValueInfo::EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes)
    : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VA...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `point`

```
    Value value(LogicalType::kPoint);
    value.value_.point = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ptr`

```
    for (size_t i = 0; i < dimension; ++i) {
        auto data = ((T *)(embedding.ptr))[i];
        if constexpr (std::is_same_v<decltype(data), Float...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ptr_bytes`

```

EmbeddingValueInfo::EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes)
    : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VA...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `push_back`

```
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat16T>) {
            embedding_json.push_back(st...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::SyntaxError("Binary embedding dimension should be the times of 8.");
        RecoverableError(status);
    }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Reset`

```
        return *this;
    this->Reset();
    CopyUnionValue(other);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `RowID`

```

Value Value::MakeRow(RowID input) {
    Value value(LogicalType::kRowID);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ranges`

```
            const std::span<char> data2 = other.GetEmbedding();
            return std::ranges::equal(data1, data2);
        }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw`

```
                const auto data = ((Float16T *)(embedding.ptr))[i];
                auto status = builder->Append(data.raw);
            }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw_data1`

```
            const auto &sparse2 = other.GetSparse();
            const auto &[nnz1, raw_idx1, raw_data1] = sparse1;
            const auto &[nnz2, raw...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw_data2`

```
            const auto &[nnz1, raw_idx1, raw_data1] = sparse1;
            const auto &[nnz2, raw_idx2, raw_data2] = sparse2;
            return nnz1 ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw_data_len`

```
    size_t raw_indice_len = sparse_info->IndiceSize(nnz);
    size_t raw_data_len = sparse_info->DataSize(nnz);
    Value value(LogicalType::kSparse, ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw_data_ptr`

```

Value Value::MakeSparse(const char *raw_data_ptr, const char *raw_idx_ptr, size_t nnz, const std::shared_ptr<TypeInfo> type_info) {
    const auto *s...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw_idx1`

```
            const auto &sparse2 = other.GetSparse();
            const auto &[nnz1, raw_idx1, raw_data1] = sparse1;
            const auto &[nnz2, raw...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw_idx2`

```
            const auto &[nnz1, raw_idx1, raw_data1] = sparse1;
            const auto &[nnz2, raw_idx2, raw_data2] = sparse2;
            return nnz1 ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw_idx_ptr`

```

Value Value::MakeSparse(const char *raw_data_ptr, const char *raw_idx_ptr, size_t nnz, const std::shared_ptr<TypeInfo> type_info) {
    const auto *s...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `raw_indice_len`

```

    size_t raw_indice_len = sparse_info->IndiceSize(nnz);
    size_t raw_data_len = sparse_info->DataSize(nnz);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `reinterpret_cast`

```

    auto *array = reinterpret_cast<const u8 *>(embedding.ptr);
    for (size_t i = 0; i < dimension / 8; ++i) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `reset`

```
void Value::Reset() {
    this->value_info_.reset();
    this->type_.Reset();
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `result`

```
            }
            std::string result(buffer, ptr);
            return result;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `return`

```
    Value value(type.type(), type.type_info());
    return value;
}
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `row`

```

void Embedding2Arrow(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, arrow::ArrayBuilder *value_builder) {
    switch (type...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Size`

```
    const size_t data_bytes = data_span.size();
    const size_t basic_embedding_bytes = EmbeddingT::EmbeddingSize(type, embedding_dimension);
    if ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `SmallIntT`

```

Value Value::MakeSmallInt(SmallIntT input) {
    Value value(LogicalType::kSmallInt);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Sparse2Json`

```
template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    a...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Sparse2JsonInternal`

```
template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    a...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Sparse2JsonInternal1`

```
template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    a...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Sparse2String`

```
            auto [nnz, indice_span, data_span] = this->GetSparse();
            return SparseT::Sparse2String(data_span.data(), indice_span.data(), sp...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `SparseInfo`

```
template <typename IndexT>
void Sparse2JsonInternal(const SparseValueInfo &sparse_value_info, const SparseInfo *sparse_info, nlohmann::json &sparse_js...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `SparseT`

```
            auto [nnz, indice_span, data_span] = this->GetSparse();
            return SparseT::Sparse2String(data_span.data(), indice_span.data(), sp...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `SparseValueInfo`

```
template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    a...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Status`

```
    if (dimension % 8 != 0) {
        Status status = Status::SyntaxError("Binary embedding dimension should be the times of 8.");
        Recoverable...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `StringBuilder`

```
        case LogicalType::kVarchar: {
            auto *builder = dynamic_cast<::arrow::StringBuilder *>(array_builder);
            auto status = bui...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `StringValueInfo`

```
    Value value(LogicalType::kVarchar);
    value.value_info_ = std::make_shared<StringValueInfo>(std::move(str));
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `StructBuilder`

```
            const auto *sparse_info = static_cast<const SparseInfo *>(data_type.type_info().get());
            auto *struct_builder = dynamic_cast<ar...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `SyntaxError`

```
    if (dimension % 8 != 0) {
        Status status = Status::SyntaxError("Binary embedding dimension should be the times of 8.");
        Recoverable...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `shared_ptr`

```

Value Value::MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr) {
    Value value(LogicalType::kDecimal, type_info_ptr);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `short_`

```
    if (input.IsInlined()) {
        value.value_info_ = std::make_shared<StringValueInfo>(std::string_view{input.short_.data_, input.length_});
    }...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `should`

```
    if (dimension % 8 != 0) {
        Status status = Status::SyntaxError("Binary embedding dimension should be the times of 8.");
        Recoverable...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `size`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `size_t`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `sizeof`

```
            char buffer[20];
            auto [ptr, ec] = std::to_chars(buffer, buffer + sizeof(buffer), value_.float32);
            if (ec != std::e...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `small_int`

```
    Value value(LogicalType::kSmallInt);
    value.value_.small_int = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `span`

```

void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `sparse1`

```
        case LogicalType::kSparse: {
            const auto &sparse1 = GetSparse();
            const auto &sparse2 = other.GetSparse();
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `sparse2`

```
            const auto &sparse1 = GetSparse();
            const auto &sparse2 = other.GetSparse();
            const auto &[nnz1, raw_idx1, raw_data1...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `sparse_info`

```
import internal_types;
import sparse_info;
import embedding_info;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `sparse_json`

```
template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    a...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `sparse_value_info`

```
template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    a...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `static_cast`

```
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat16T>) {
            embedding_json.push_back(st...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `status`

```
import :default_values;
import :status;

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `str_view`

```

Value Value::MakeVarchar(std::string_view str_view) {
    Value value(LogicalType::kVarchar);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `string`

```
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat16T>) {
            sparse_json[std::to_string(...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `string_view`

```

Value Value::MakeVarchar(std::string_view str_view) {
    Value value(LogicalType::kVarchar);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `struct_builder`

```
            const auto *sparse_info = static_cast<const SparseInfo *>(data_type.type_info().get());
            auto *struct_builder = dynamic_cast<ar...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `supported`

```
    } else {
        UnrecoverableError("Value::MakeVarchar(VectorVarchar) is not supported!");
    }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `switch`

```
void Embedding2Json(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, nlohmann::json &embedding_json) {
    switch (type) {
  ...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## T

### `Tensor`

```

void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Tensor2Arrow`

```

void Tensor2Arrow(std::span<char> tensor, const EmbeddingInfo *embedding_info, arrow::ArrayBuilder *value_builder) {
    const size_t data_bytes = te...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Tensor2Json`

```

void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Tensor2String`

```
            const auto embedding_num = data_bytes / basic_embedding_bytes;
            return TensorT::Tensor2String(data_span.data(), embedding_info-...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TensorArray`

```

void TensorArray2Json(const std::vector<std::span<char>> &tensor_array,
                      const EmbeddingDataType type,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TensorArray2Arrow`

```

void TensorArray2Arrow(const std::vector<std::span<char>> &tensor_array, const EmbeddingInfo *embedding_info, arrow::ArrayBuilder *value_builder) {
 ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TensorArray2Json`

```

void TensorArray2Json(const std::vector<std::span<char>> &tensor_array,
                      const EmbeddingDataType type,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TensorArrayValueInfo`

```
    Value value(LogicalType::kTensorArray, std::move(type_info_ptr));
    value.value_info_ = std::make_shared<TensorArrayValueInfo>();
    return val...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TensorT`

```
            const auto embedding_num = data_bytes / basic_embedding_bytes;
            return TensorT::Tensor2String(data_span.data(), embedding_info-...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Time32Builder`

```
        case LogicalType::kTime: {
            auto *builder = dynamic_cast<::arrow::Time32Builder *>(array_builder);
            auto status = builde...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TimeT`

```

Value Value::MakeTime(TimeT input) {
    Value value(LogicalType::kTime);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TimestampBuilder`

```
        case LogicalType::kDateTime: {
            auto *builder = dynamic_cast<::arrow::TimestampBuilder *>(array_builder);
            auto status =...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TimestampT`

```

Value Value::MakeTimestamp(TimestampT input) {
    Value value(LogicalType::kTimestamp);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TinyIntT`

```

Value Value::MakeTinyInt(TinyIntT input) {
    Value value(LogicalType::kTinyInt);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ToDouble`

```

f64 Value::ToDouble() const {
    if (type_.type() == LogicalType::kDouble) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ToFloat`

```

f32 Value::ToFloat() const {
    if (type_.type() == LogicalType::kFloat) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ToInteger`

```

i64 Value::ToInteger() const {
    switch (type_.type()) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `ToString`

```
    if (type_info_ptr->type() != TypeInfoType::kEmbedding) {
        UnrecoverableError(fmt::format("Value::MakeEmbedding(type_info_ptr={}) is not sup...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Type`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TypeInfo`

```

Value Value::MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr) {
    Value value(LogicalType::kDecimal, type_info_ptr);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `TypeInfoType`

```
Value Value::MakeEmbedding(const char *ptr, std::shared_ptr<TypeInfo> type_info_ptr) {
    if (type_info_ptr->type() != TypeInfoType::kEmbedding) {
  ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `template`

```
namespace {
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor`

```

void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor_array`

```

void TensorArray2Json(const std::vector<std::span<char>> &tensor_array,
                      const EmbeddingDataType type,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor_array1`

```
        case LogicalType::kTensorArray: {
            const auto &tensor_array1 = this->GetTensorArray();
            const auto &tensor_array2 = othe...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor_array2`

```
            const auto &tensor_array1 = this->GetTensorArray();
            const auto &tensor_array2 = other.GetTensorArray();
            return std...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor_array_builder`

```
void TensorArray2Arrow(const std::vector<std::span<char>> &tensor_array, const EmbeddingInfo *embedding_info, arrow::ArrayBuilder *value_builder) {
  ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor_array_info`

```
    }
    auto &tensor_array_info = value_info_->Get<TensorArrayValueInfo>();
    tensor_array_info.AppendTensor(ptr, bytes);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor_builder`

```
    const auto dimension = embedding_info->Dimension();
    auto *tensor_builder = dynamic_cast<arrow::FixedSizeListBuilder *>(value_builder);
    Emb...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor_json`

```

void Tensor2Json(std::span<char> data_span, const EmbeddingDataType type, const size_t embedding_dimension, nlohmann::json &tensor_json) {
    const ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensor_span`

```
                      nlohmann::json &tensorarray_json) {
    for (const auto tensor_span : tensor_array) {
        nlohmann::json tensor_json;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tensorarray_json`

```
                      const size_t embedding_dimension,
                      nlohmann::json &tensorarray_json) {
    for (const auto tensor_span : te...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `time`

```
    if (dimension % 8 != 0) {
        Status status = Status::SyntaxError("Binary embedding dimension should be the times of 8.");
        Recoverable...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `times`

```
    if (dimension % 8 != 0) {
        Status status = Status::SyntaxError("Binary embedding dimension should be the times of 8.");
        Recoverable...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `timestamp`

```
    Value value(LogicalType::kTimestamp);
    value.value_.timestamp = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `tiny_int`

```
    Value value(LogicalType::kTinyInt);
    value.value_.tiny_int = input;
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `to_chars`

```
            char buffer[20];
            auto [ptr, ec] = std::to_chars(buffer, buffer + sizeof(buffer), value_.float32);
            if (ec != std::e...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `to_string`

```
        if constexpr (std::is_same_v<decltype(data), Float16T> || std::is_same_v<decltype(data), BFloat16T>) {
            sparse_json[std::to_string(...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `true`

```
                for (size_t j = 0; j < 8; ++j) {
                    const bool bit = (byte & (1u << j)) ? true : false;
                    auto stat...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `type`

```

import type_info;
import array_info;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `type_`

```

import type_info;
import array_info;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `type_info`

```

import type_info;
import array_info;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `type_info_ptr`

```

Value Value::MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr) {
    Value value(LogicalType::kDecimal, type_info_ptr);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `typeinfo_ptr`

```

Value::Value(LogicalType type, std::shared_ptr<TypeInfo> typeinfo_ptr) : type_(type, std::move(typeinfo_ptr)) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `typename`

```
namespace {
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
```

[↑ Back to docs](value_impl_cpp_docs.md)


## U

### `UInt8Builder`

```
        case EmbeddingDataType::kElemUInt8: {
            auto builder = dynamic_cast<arrow::UInt8Builder *>(value_builder);
            for (size_t i...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Unexpected`

```
        case EmbeddingDataType::kElemInvalid: {
            Status status = Status::SyntaxError("Unexpected embedding type");
            RecoverableE...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Unhandled`

```
        case LogicalType::kInvalid: {
            UnrecoverableError("Unhandled cases.");
            return false;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Unreachable`

```
    }
    UnrecoverableError("Unreachable code.");
    return -1;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_bytes == 0 or data_bytes % basic_embedding_bytes != 0) {
        UnrecoverableError("Tensor data size mismatch.");
    }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `UuidT`

```

Value Value::MakeUuid(UuidT input) {
    Value value(LogicalType::kUuid);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `u8`

```

    auto *array = reinterpret_cast<const u8 *>(embedding.ptr);
    for (size_t i = 0; i < dimension / 8; ++i) {
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `uint8_t`

```
        case EmbeddingDataType::kElemUInt8: {
            Embedding2JsonInternal<uint8_t>(embedding, dimension, embedding_json);
            break;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `unique_ptr`

```

Value Value::MakeSparse(size_t nnz, std::unique_ptr<char[]> indice_ptr, std::unique_ptr<char[]> data_ptr, const std::shared_ptr<TypeInfo> type_info) ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `unit`

```
    if (const size_t len = embedding_info->Size(); len == 0) {
        auto status = Status::SyntaxError(fmt::format("Value::MakeTensorArray(unit embe...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `uuid`

```
    Value value(LogicalType::kUuid);
    value.value_.uuid = std::move(input);
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)


## V

### `Value`

```
template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    a...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `VarcharT`

```

Value Value::MakeVarchar(const VarcharT &input) {
    Value value(LogicalType::kVarchar);
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `VectorVarchar`

```
    } else {
        UnrecoverableError("Value::MakeVarchar(VectorVarchar) is not supported!");
    }
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `v_json`

```
            for (const auto &array_elements = this->GetArray(); const auto &v : array_elements) {
                nlohmann::json v_json;
             ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `val_builder`

```
            auto status = list_builder->Append();
            auto *val_builder = list_builder->value_builder();
            const auto *array_info = ...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `value`

```

module infinity_core:value.impl;

```

[↑ Back to docs](value_impl_cpp_docs.md)

### `value_`

```
template <typename IndexT, typename DataType>
void Sparse2JsonInternal1(const SparseValueInfo &sparse_value_info, nlohmann::json &sparse_json) {
    a...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `value_builder`

```

void Embedding2Arrow(const EmbeddingType &embedding, EmbeddingDataType type, size_t dimension, arrow::ArrayBuilder *value_builder) {
    switch (type...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `value_info_`

```
    Value value(LogicalType::kVarchar);
    value.value_info_ = std::make_shared<StringValueInfo>(std::move(str));
    return value;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `vector`

```
import :cast_function;
import :column_vector;
import :default_values;
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `void`

```
template <typename T>
void Embedding2JsonInternal(const EmbeddingType &embedding, size_t dimension, nlohmann::json &embedding_json) {
    for (size_t ...
```

[↑ Back to docs](value_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
