# Keywords Index: value.cppm

**Source:** `src/storage/column_vector/value.cppm`
**Total Keywords:** 363

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)

### `ARRAY_VALUE_INFO`

```
    EMBEDDING_VALUE_INFO = 2,
    TENSORARRAY_VALUE_INFO = 3,
    SPARSE_VALUE_INFO = 4,
```

[↑ Back to docs](value_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_cppm_docs.md)

### `Also`

```

    // Also used for tensor info
    static std::shared_ptr<EmbeddingValueInfo> MakeTensorValueInfo(const char *ptr, size_t bytes);
```

[↑ Back to docs](value_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_cppm_docs.md)

### `AppendTensor`

```
    TensorArrayValueInfo() : ExtraValueInfo(ExtraValueInfoType::TENSORARRAY_VALUE_INFO) {}
    void AppendTensor(const char *ptr, size_t bytes) { memb...
```

[↑ Back to docs](value_cppm_docs.md)

### `AppendToArrowArray`

```

    void AppendToArrowArray(const DataType &data_type, arrow::ArrayBuilder *array_builder) const;

```

[↑ Back to docs](value_cppm_docs.md)

### `AppendToJson`

```

    void AppendToJson(const std::string &name, nlohmann::json &json) const;

```

[↑ Back to docs](value_cppm_docs.md)

### `AppendToTensorArray`

```

    void AppendToTensorArray(const char *ptr, size_t bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `AppendValue`

```
        : ExtraValueInfo(ExtraValueInfoType::ARRAY_VALUE_INFO), array_elements_(std::move(array_elements)) {}
    void AppendValue(Value v) { array_el...
```

[↑ Back to docs](value_cppm_docs.md)

### `Array`

```
//===--------------------------------------------------------------------===//
// TensorArray Value Info
//===----------------------------------------...
```

[↑ Back to docs](value_cppm_docs.md)

### `ArrayBuilder`

```

    void AppendToArrowArray(const DataType &data_type, arrow::ArrayBuilder *array_builder) const;

```

[↑ Back to docs](value_cppm_docs.md)

### `ArrayValueInfo`

```
//===--------------------------------------------------------------------===//
export struct TensorArrayValueInfo : public ExtraValueInfo {
    static...
```

[↑ Back to docs](value_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_cppm_docs.md)

### `all`

```

    static Value MakeSmallInt(SmallIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_cppm_docs.md)

### `any_of`

```
        if (!indice_vec.empty()) {
            if (std::any_of(indice_vec.begin(), indice_vec.end(), [](Idx idx) { return idx < 0; })) {
             ...
```

[↑ Back to docs](value_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_cppm_docs.md)

### `array_builder`

```

    void AppendToArrowArray(const DataType &data_type, arrow::ArrayBuilder *array_builder) const;

```

[↑ Back to docs](value_cppm_docs.md)

### `array_elements`

```

    static Value MakeArray(std::vector<Value> array_elements, std::shared_ptr<TypeInfo> type_info_ptr);

```

[↑ Back to docs](value_cppm_docs.md)

### `array_elements_`

```
    explicit ArrayValueInfo(std::vector<Value> array_elements)
        : ExtraValueInfo(ExtraValueInfoType::ARRAY_VALUE_INFO), array_elements_(std::mo...
```

[↑ Back to docs](value_cppm_docs.md)

### `arrow`

```

    void AppendToArrowArray(const DataType &data_type, arrow::ArrayBuilder *array_builder) const;

```

[↑ Back to docs](value_cppm_docs.md)

### `auto`

```
        data_ = std::make_unique<char[]>(len_);
        auto *data_ptr = reinterpret_cast<u8 *>(data_.get());
        for (size_t i = 0; i < values_p....
```

[↑ Back to docs](value_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](value_cppm_docs.md)

### `BFloat16T`

```

    static Value MakeBFloat16(BFloat16T input);

```

[↑ Back to docs](value_cppm_docs.md)

### `BigIntT`

```

    static Value MakeBigInt(BigIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `BitmapT`

```

    //    static Value MakeBitmap(BitmapT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `BlobT`

```

    //    static Value MakeBlob(BlobT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `BooleanT`

```

    static Value MakeBool(BooleanT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `BoxT`

```

    static Value MakeBox(BoxT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `begin`

```
        {
            std::unordered_set<Idx> indice_set(indice_vec.begin(), indice_vec.end());
            if (indice_set.size() != indice_vec.size()...
```

[↑ Back to docs](value_cppm_docs.md)

### `bfloat16`

```
        Float16T float16;
        BFloat16T bfloat16;
        DecimalT decimal;
```

[↑ Back to docs](value_cppm_docs.md)

### `big_int`

```
        IntegerT integer;
        BigIntT big_int;
        HugeIntT huge_int;
```

[↑ Back to docs](value_cppm_docs.md)

### `bool`

```
public:
    bool Equals(ExtraValueInfo *other_p) const {
        if (!other_p) {
```

[↑ Back to docs](value_cppm_docs.md)

### `boolean`

```
    union UnionValue {
        BooleanT boolean;
        TinyIntT tiny_int;
```

[↑ Back to docs](value_cppm_docs.md)

### `box`

```
        LineSegT line_segment;
        BoxT box;
        CircleT circle;
```

[↑ Back to docs](value_cppm_docs.md)

### `bytes`

```

    EmbeddingValueInfo(const char *data_ptr, size_t bytes) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = bytes;
```

[↑ Back to docs](value_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)

### `CircleT`

```

    static Value MakeCircle(CircleT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `CopyUnionValue`

```
private:
    void CopyUnionValue(const Value &other);
    void MoveUnionValue(Value &&other) noexcept;
```

[↑ Back to docs](value_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_cppm_docs.md)

### `char`

```

    EmbeddingValueInfo(const char *data_ptr, size_t bytes) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = bytes;
```

[↑ Back to docs](value_cppm_docs.md)

### `circle`

```
        BoxT box;
        CircleT circle;
        UuidT uuid;
```

[↑ Back to docs](value_cppm_docs.md)

### `class`

```

enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
```

[↑ Back to docs](value_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](value_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)

### `const`

```
public:
    bool Equals(ExtraValueInfo *other_p) const {
        if (!other_p) {
```

[↑ Back to docs](value_cppm_docs.md)

### `constexpr`

```
struct StringValueInfo : public ExtraValueInfo {
    static constexpr ExtraValueInfoType TYPE = ExtraValueInfoType::STRING_VALUE_INFO;

```

[↑ Back to docs](value_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_cppm_docs.md)

### `creator`

```
public:
    // Value creator from different type of input
    static Value MakeValue(DataType type);
```

[↑ Back to docs](value_cppm_docs.md)


## D

### `DataType`

```
    // Value creator from different type of input
    static Value MakeValue(DataType type);

```

[↑ Back to docs](value_cppm_docs.md)

### `DateT`

```

    static Value MakeDate(DateT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `DateTimeT`

```

    static Value MakeDateTime(DateTimeT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `DecimalT`

```

    static Value MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr);

```

[↑ Back to docs](value_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("ExtraValueInfo");
#endif
```

[↑ Back to docs](value_cppm_docs.md)

### `DoubleT`

```

    static Value MakeDouble(DoubleT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `data`

```
import sparse_info;
import data_type;
import knn_expr;
```

[↑ Back to docs](value_cppm_docs.md)

### `data_`

```
import sparse_info;
import data_type;
import knn_expr;
```

[↑ Back to docs](value_cppm_docs.md)

### `data_len`

```

    SparseValueInfo(size_t nnz, const char *raw_indice_ptr, size_t raw_indice_len, const char *raw_data_ptr, size_t raw_data_len)
        : ExtraValu...
```

[↑ Back to docs](value_cppm_docs.md)

### `data_ptr`

```

    EmbeddingValueInfo(const char *data_ptr, size_t bytes) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = bytes;
```

[↑ Back to docs](value_cppm_docs.md)

### `data_span`

```
        std::span<char> indice_span = indices_.GetData();
        std::span<char> data_span = data_.GetData();
        return {nnz_, indice_span, data...
```

[↑ Back to docs](value_cppm_docs.md)

### `data_type`

```
import sparse_info;
import data_type;
import knn_expr;
```

[↑ Back to docs](value_cppm_docs.md)

### `data_vec`

```
    template <typename Idx, typename T>
    SparseValueInfo(const std::vector<Idx> &indices_vec, const std::vector<T> &data_vec)
        : ExtraValueI...
```

[↑ Back to docs](value_cppm_docs.md)

### `date`

```
        DecimalT decimal;
        DateT date;
        TimeT time;
```

[↑ Back to docs](value_cppm_docs.md)

### `datetime`

```
        TimeT time;
        DateTimeT datetime;
        TimestampT timestamp;
```

[↑ Back to docs](value_cppm_docs.md)

### `decimal`

```
        BFloat16T bfloat16;
        DecimalT decimal;
        DateT date;
```

[↑ Back to docs](value_cppm_docs.md)

### `different`

```
public:
    // Value creator from different type of input
    static Value MakeValue(DataType type);
```

[↑ Back to docs](value_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](value_cppm_docs.md)


## E

### `EMBEDDING_VALUE_INFO`

```
    STRING_VALUE_INFO = 1,
    EMBEDDING_VALUE_INFO = 2,
    TENSORARRAY_VALUE_INFO = 3,
```

[↑ Back to docs](value_cppm_docs.md)

### `Embedding`

```
//===--------------------------------------------------------------------===//
// Embedding Value Info
//===------------------------------------------...
```

[↑ Back to docs](value_cppm_docs.md)

### `EmbeddingInfo`

```
    static Value MakeEmbedding(const std::vector<T> &vec) {
        auto embedding_info_ptr = EmbeddingInfo::Make(ToEmbeddingDataType<T>(), vec.size()...
```

[↑ Back to docs](value_cppm_docs.md)

### `EmbeddingValueInfo`

```
//===--------------------------------------------------------------------===//
export struct EmbeddingValueInfo : public ExtraValueInfo {
    static c...
```

[↑ Back to docs](value_cppm_docs.md)

### `Equals`

```
public:
    bool Equals(ExtraValueInfo *other_p) const {
        if (!other_p) {
```

[↑ Back to docs](value_cppm_docs.md)

### `EqualsInternal`

```
        }
        return EqualsInternal(other_p);
    }
```

[↑ Back to docs](value_cppm_docs.md)

### `Extra`

```

enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
```

[↑ Back to docs](value_cppm_docs.md)

### `ExtraValueInfo`

```

enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
```

[↑ Back to docs](value_cppm_docs.md)

### `ExtraValueInfoType`

```

enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
```

[↑ Back to docs](value_cppm_docs.md)

### `each`

```

    // Value getter for each type outside union
    const std::string &GetVarchar() const { return this->value_info_->Get<StringValueInfo>().GetStrin...
```

[↑ Back to docs](value_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](value_cppm_docs.md)

### `embedding_info_ptr`

```
    static Value MakeEmbedding(const std::vector<T> &vec) {
        auto embedding_info_ptr = EmbeddingInfo::Make(ToEmbeddingDataType<T>(), vec.size()...
```

[↑ Back to docs](value_cppm_docs.md)

### `emplace_back`

```
    TensorArrayValueInfo() : ExtraValueInfo(ExtraValueInfoType::TENSORARRAY_VALUE_INFO) {}
    void AppendTensor(const char *ptr, size_t bytes) { memb...
```

[↑ Back to docs](value_cppm_docs.md)

### `empty`

```
        }
        if (indice_vec.size() != data_vec.size() && !data_vec.empty()) {
            UnrecoverableError("Sparse data size mismatch.");
```

[↑ Back to docs](value_cppm_docs.md)

### `end`

```
        GlobalResourceUsage::IncrObjectCount("ExtraValueInfo");
#endif
    }
```

[↑ Back to docs](value_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("ExtraValueInfo");
#endif
    }
```

[↑ Back to docs](value_cppm_docs.md)

### `enum`

```

enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
```

[↑ Back to docs](value_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)

### `explicit`

```
struct ExtraValueInfo {
    explicit ExtraValueInfo(ExtraValueInfoType type) : type_(type) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](value_cppm_docs.md)

### `export`

```

export module infinity_core:value;

```

[↑ Back to docs](value_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)


## F

### `Float16T`

```

    static Value MakeFloat16(Float16T input);

```

[↑ Back to docs](value_cppm_docs.md)

### `FloatT`

```

    static Value MakeFloat(FloatT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `f32`

```

    [[nodiscard]] f32 ToFloat() const;

```

[↑ Back to docs](value_cppm_docs.md)

### `f64`

```

    [[nodiscard]] f64 ToDouble() const;

```

[↑ Back to docs](value_cppm_docs.md)

### `false`

```
        if (!other_p) {
            return false;
        }
```

[↑ Back to docs](value_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)

### `float16`

```
        DoubleT float64;
        Float16T float16;
        BFloat16T bfloat16;
```

[↑ Back to docs](value_cppm_docs.md)

### `float32`

```
        HugeIntT huge_int;
        FloatT float32;
        DoubleT float64;
```

[↑ Back to docs](value_cppm_docs.md)

### `float64`

```
        FloatT float32;
        DoubleT float64;
        Float16T float16;
```

[↑ Back to docs](value_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_cppm_docs.md)

### `friend`

```
    static constexpr ExtraValueInfoType TYPE = ExtraValueInfoType::TENSORARRAY_VALUE_INFO;
    friend struct Value;
    TensorArrayValueInfo() : Extra...
```

[↑ Back to docs](value_cppm_docs.md)

### `from`

```
public:
    // Value creator from different type of input
    static Value MakeValue(DataType type);
```

[↑ Back to docs](value_cppm_docs.md)


## G

### `Get`

```
    template <class T>
    T &Get() {
        if (type_ != T::TYPE) {
```

[↑ Back to docs](value_cppm_docs.md)

### `GetArray`

```

    const std::vector<Value> &GetArray() const;

```

[↑ Back to docs](value_cppm_docs.md)

### `GetData`

```

    std::span<char> GetData() const { return {data_.get(), len_}; }

```

[↑ Back to docs](value_cppm_docs.md)

### `GetEmbedding`

```

    std::span<char> GetEmbedding() const { return this->value_info_->Get<EmbeddingValueInfo>().GetData(); }

```

[↑ Back to docs](value_cppm_docs.md)

### `GetSparse`

```

    std::tuple<size_t, std::span<char>, std::span<char>> GetSparse() const { return this->value_info_->Get<SparseValueInfo>().GetData(); }

```

[↑ Back to docs](value_cppm_docs.md)

### `GetString`

```

    const std::string &GetString() { return str_; }

```

[↑ Back to docs](value_cppm_docs.md)

### `GetTensorArray`

```

    const std::vector<std::shared_ptr<EmbeddingValueInfo>> &GetTensorArray() const {
        return this->value_info_->Get<TensorArrayValueInfo>().me...
```

[↑ Back to docs](value_cppm_docs.md)

### `GetValue`

```
    template <class T>
    T GetValue() const {
        UnrecoverableError("Not implemented value getter.");
```

[↑ Back to docs](value_cppm_docs.md)

### `GetVarchar`

```
    // Value getter for each type outside union
    const std::string &GetVarchar() const { return this->value_info_->Get<StringValueInfo>().GetString...
```

[↑ Back to docs](value_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ExtraValueInfo");
#endif
```

[↑ Back to docs](value_cppm_docs.md)

### `get`

```
        data_ = std::make_unique<char[]>(bytes);
        std::memcpy(data_.get(), data_ptr, bytes);
    }
```

[↑ Back to docs](value_cppm_docs.md)

### `getter`

```
public:
    // Value getter template for all types in union
    template <class T>
```

[↑ Back to docs](value_cppm_docs.md)

### `global_resource_usage`

```
import knn_expr;
import global_resource_usage;
import type_info;
```

[↑ Back to docs](value_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_cppm_docs.md)


## H

### `HugeIntT`

```

    static Value MakeHugeInt(HugeIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_cppm_docs.md)

### `huge_int`

```
        BigIntT big_int;
        HugeIntT huge_int;
        FloatT float32;
```

[↑ Back to docs](value_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit ExtraValueInfo(ExtraValueInfoType type) : type_(type) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ExtraValueInf...
```

[↑ Back to docs](value_cppm_docs.md)

### `INVALID_TYPE_INFO`

```
enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
    STRING_VALUE_INFO = 1,
```

[↑ Back to docs](value_cppm_docs.md)

### `Idx`

```

    template <typename Idx, typename T>
    SparseValueInfo(const std::vector<Idx> &indices_vec, const std::vector<T> &data_vec)
```

[↑ Back to docs](value_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ExtraValueInfo");
#endif
```

[↑ Back to docs](value_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_cppm_docs.md)

### `Info`

```

enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
```

[↑ Back to docs](value_cppm_docs.md)

### `IntegerT`

```

    static Value MakeInt(IntegerT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `IntervalT`

```

    static Value MakeInterval(IntervalT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `InvalidDataType`

```
            if (indice_set.size() != indice_vec.size()) {
                RecoverableError(Status::InvalidDataType());
            }
```

[↑ Back to docs](value_cppm_docs.md)

### `i64`

```

    [[nodiscard]] i64 ToInteger() const;

```

[↑ Back to docs](value_cppm_docs.md)

### `idx`

```
        if (!indice_vec.empty()) {
            if (std::any_of(indice_vec.begin(), indice_vec.end(), [](Idx idx) { return idx < 0; })) {
             ...
```

[↑ Back to docs](value_cppm_docs.md)

### `ifdef`

```
    explicit ExtraValueInfo(ExtraValueInfoType type) : type_(type) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ExtraValueInf...
```

[↑ Back to docs](value_cppm_docs.md)

### `implemented`

```
    T GetValue() const {
        UnrecoverableError("Not implemented value getter.");
        return T();
```

[↑ Back to docs](value_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :status;
```

[↑ Back to docs](value_cppm_docs.md)

### `indice`

```
    template <typename Idx, typename T>
    SparseValueInfo(const std::vector<Idx> &indices_vec, const std::vector<T> &data_vec)
        : ExtraValueI...
```

[↑ Back to docs](value_cppm_docs.md)

### `indice_len`

```

    SparseValueInfo(size_t nnz, const char *raw_indice_ptr, size_t raw_indice_len, const char *raw_data_ptr, size_t raw_data_len)
        : ExtraValu...
```

[↑ Back to docs](value_cppm_docs.md)

### `indice_ptr`

```

    SparseValueInfo(size_t nnz, const char *raw_indice_ptr, size_t raw_indice_len, const char *raw_data_ptr, size_t raw_data_len)
        : ExtraValu...
```

[↑ Back to docs](value_cppm_docs.md)

### `indice_set`

```
        {
            std::unordered_set<Idx> indice_set(indice_vec.begin(), indice_vec.end());
            if (indice_set.size() != indice_vec.size()...
```

[↑ Back to docs](value_cppm_docs.md)

### `indice_span`

```
    std::tuple<size_t, std::span<char>, std::span<char>> GetData() const {
        std::span<char> indice_span = indices_.GetData();
        std::span...
```

[↑ Back to docs](value_cppm_docs.md)

### `indice_vec`

```
    static Value MakeSparse(const std::pair<std::vector<Idx>, std::vector<T>> &vec) {
        const auto &[indice_vec, data_vec] = vec;
        {
```

[↑ Back to docs](value_cppm_docs.md)

### `indices_`

```
    template <typename Idx, typename T>
    SparseValueInfo(const std::vector<Idx> &indices_vec, const std::vector<T> &data_vec)
        : ExtraValueI...
```

[↑ Back to docs](value_cppm_docs.md)

### `indices_vec`

```
    template <typename Idx, typename T>
    SparseValueInfo(const std::vector<Idx> &indices_vec, const std::vector<T> &data_vec)
        : ExtraValueI...
```

[↑ Back to docs](value_cppm_docs.md)

### `infinity`

```

export module infinity_core:value;

```

[↑ Back to docs](value_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:value;

```

[↑ Back to docs](value_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :status;
```

[↑ Back to docs](value_cppm_docs.md)

### `info`

```
import internal_types;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](value_cppm_docs.md)

### `input`

```
public:
    // Value creator from different type of input
    static Value MakeValue(DataType type);
```

[↑ Back to docs](value_cppm_docs.md)

### `input_ref`

```

    static Value MakeVarchar(const VarcharT &input_ref);

```

[↑ Back to docs](value_cppm_docs.md)

### `integer`

```
        SmallIntT small_int;
        IntegerT integer;
        BigIntT big_int;
```

[↑ Back to docs](value_cppm_docs.md)

### `internal_types`

```

import internal_types;
import embedding_info;
```

[↑ Back to docs](value_cppm_docs.md)

### `interval`

```
        TimestampT timestamp;
        IntervalT interval;
        PointT point;
```

[↑ Back to docs](value_cppm_docs.md)


## J

### `json`

```

    void AppendToJson(const std::string &name, nlohmann::json &json) const;

```

[↑ Back to docs](value_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)

### `knn_expr`

```
import data_type;
import knn_expr;
import global_resource_usage;
```

[↑ Back to docs](value_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_cppm_docs.md)

### `LineSegT`

```

    static Value MakeLineSegment(LineSegT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `LineT`

```

    static Value MakeLine(LineT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `LogicalType`

```
        auto embedding_info_ptr = EmbeddingInfo::Make(ToEmbeddingDataType<T>(), vec.size());
        Value value(LogicalType::kEmbedding, embedding_in...
```

[↑ Back to docs](value_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_cppm_docs.md)

### `len`

```
    EmbeddingValueInfo(const char *data_ptr, size_t bytes) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = bytes;
        ...
```

[↑ Back to docs](value_cppm_docs.md)

### `len_`

```
    EmbeddingValueInfo(const char *data_ptr, size_t bytes) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = bytes;
        ...
```

[↑ Back to docs](value_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](value_cppm_docs.md)

### `line`

```
        PointT point;
        LineT line;
        LineSegT line_segment;
```

[↑ Back to docs](value_cppm_docs.md)

### `line_segment`

```
        LineT line;
        LineSegT line_segment;
        BoxT box;
```

[↑ Back to docs](value_cppm_docs.md)

### `logical_type`

```
import type_info;
import logical_type;

```

[↑ Back to docs](value_cppm_docs.md)


## M

### `Make`

```
    // Also used for tensor info
    static std::shared_ptr<EmbeddingValueInfo> MakeTensorValueInfo(const char *ptr, size_t bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeArray`

```

    static Value MakeArray(std::vector<Value> array_elements, std::shared_ptr<TypeInfo> type_info_ptr);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeBFloat16`

```

    static Value MakeBFloat16(BFloat16T input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeBigInt`

```

    static Value MakeBigInt(BigIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeBitmap`

```

    //    static Value MakeBitmap(BitmapT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeBlob`

```

    //    static Value MakeBlob(BlobT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeBool`

```

    static Value MakeBool(BooleanT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeBox`

```

    static Value MakeBox(BoxT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeCircle`

```

    static Value MakeCircle(CircleT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeDate`

```

    static Value MakeDate(DateT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeDateTime`

```

    static Value MakeDateTime(DateTimeT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeDecimal`

```

    static Value MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeDouble`

```

    static Value MakeDouble(DoubleT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeEmbedding`

```
    template <class T>
    static Value MakeEmbedding(const std::vector<T> &vec) {
        auto embedding_info_ptr = EmbeddingInfo::Make(ToEmbeddingDa...
```

[↑ Back to docs](value_cppm_docs.md)

### `MakeEmptyArray`

```

    static Value MakeEmptyArray();

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeFloat`

```

    static Value MakeFloat(FloatT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeFloat16`

```

    static Value MakeFloat16(Float16T input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeHugeInt`

```

    static Value MakeHugeInt(HugeIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeInt`

```

    static Value MakeInt(IntegerT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeInterval`

```

    static Value MakeInterval(IntervalT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeInvalid`

```

    static Value MakeInvalid();

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeLine`

```

    static Value MakeLine(LineT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeLineSegment`

```

    static Value MakeLineSegment(LineSegT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeMultiVector`

```
    // Also used for multivector info
    static std::shared_ptr<EmbeddingValueInfo> MakeMultiVectorValueInfo(const char *ptr, size_t bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeMultiVectorValueInfo`

```
    // Also used for multivector info
    static std::shared_ptr<EmbeddingValueInfo> MakeMultiVectorValueInfo(const char *ptr, size_t bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeNull`

```

    static Value MakeNull();

```

[↑ Back to docs](value_cppm_docs.md)

### `MakePath`

```

    //    static Value MakePath(PathT input);
    //
```

[↑ Back to docs](value_cppm_docs.md)

### `MakePoint`

```

    static Value MakePoint(PointT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakePolygon`

```
    //
    //    static Value MakePolygon(PolygonT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeRow`

```

    static Value MakeRow(RowID input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeSmallInt`

```

    static Value MakeSmallInt(SmallIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeSparse`

```
    template <typename Idx, typename T>
    static Value MakeSparse(const std::pair<std::vector<Idx>, std::vector<T>> &vec) {
        const auto &[ind...
```

[↑ Back to docs](value_cppm_docs.md)

### `MakeTensor`

```
    // Also used for tensor info
    static std::shared_ptr<EmbeddingValueInfo> MakeTensorValueInfo(const char *ptr, size_t bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeTensorArray`

```

    static Value MakeTensorArray(std::shared_ptr<TypeInfo> type_info_ptr);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeTensorValueInfo`

```
    // Also used for tensor info
    static std::shared_ptr<EmbeddingValueInfo> MakeTensorValueInfo(const char *ptr, size_t bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeTime`

```

    static Value MakeTime(TimeT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeTimestamp`

```

    static Value MakeTimestamp(TimestampT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeTinyInt`

```

    static Value MakeTinyInt(TinyIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeUuid`

```

    static Value MakeUuid(UuidT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeValue`

```
    // Value creator from different type of input
    static Value MakeValue(DataType type);

```

[↑ Back to docs](value_cppm_docs.md)

### `MakeVarchar`

```

    static Value MakeVarchar(std::string str);

```

[↑ Back to docs](value_cppm_docs.md)

### `Member`

```

    // Member method
public:
```

[↑ Back to docs](value_cppm_docs.md)

### `MoveUnionValue`

```
    void CopyUnionValue(const Value &other);
    void MoveUnionValue(Value &&other) noexcept;

```

[↑ Back to docs](value_cppm_docs.md)

### `make_shared`

```
        Value value(LogicalType::kEmbedding, embedding_info_ptr);
        value.value_info_ = std::make_shared<EmbeddingValueInfo>(vec);
        retur...
```

[↑ Back to docs](value_cppm_docs.md)

### `make_unique`

```
        len_ = bytes;
        data_ = std::make_unique<char[]>(bytes);
        std::memcpy(data_.get(), data_ptr, bytes);
```

[↑ Back to docs](value_cppm_docs.md)

### `max_element`

```
            }
            sparse_dim = *std::max_element(indice_vec.begin(), indice_vec.end()) + 1;
        }
```

[↑ Back to docs](value_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)

### `member`

```
    TensorArrayValueInfo() : ExtraValueInfo(ExtraValueInfoType::TENSORARRAY_VALUE_INFO) {}
    void AppendTensor(const char *ptr, size_t bytes) { memb...
```

[↑ Back to docs](value_cppm_docs.md)

### `member_tensor_data_`

```
    TensorArrayValueInfo() : ExtraValueInfo(ExtraValueInfoType::TENSORARRAY_VALUE_INFO) {}
    void AppendTensor(const char *ptr, size_t bytes) { memb...
```

[↑ Back to docs](value_cppm_docs.md)

### `memcpy`

```
        data_ = std::make_unique<char[]>(bytes);
        std::memcpy(data_.get(), data_ptr, bytes);
    }
```

[↑ Back to docs](value_cppm_docs.md)

### `method`

```

    // Member method
public:
```

[↑ Back to docs](value_cppm_docs.md)

### `mismatch`

```
        if (type_ != T::TYPE) {
            UnrecoverableError("ExtraValueInfo type mismatch");
        }
```

[↑ Back to docs](value_cppm_docs.md)

### `module`

```

export module infinity_core:value;

```

[↑ Back to docs](value_cppm_docs.md)

### `move`

```
    explicit StringValueInfo(const std::string_view str_view) : ExtraValueInfo(ExtraValueInfoType::STRING_VALUE_INFO), str_(str_view) {}
    explicit ...
```

[↑ Back to docs](value_cppm_docs.md)

### `multivector`

```

    // Also used for multivector info
    static std::shared_ptr<EmbeddingValueInfo> MakeMultiVectorValueInfo(const char *ptr, size_t bytes);
```

[↑ Back to docs](value_cppm_docs.md)


## N

### `NOLINT`

```
    } value_ = {};
    std::shared_ptr<ExtraValueInfo> value_info_ = {}; // NOLINT
};
```

[↑ Back to docs](value_cppm_docs.md)

### `Not`

```
    T GetValue() const {
        UnrecoverableError("Not implemented value getter.");
        return T();
```

[↑ Back to docs](value_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](value_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](value_cppm_docs.md)

### `negative`

```
            if (std::any_of(indice_vec.begin(), indice_vec.end(), [](Idx idx) { return idx < 0; })) {
                RecoverableError(Status::ParserE...
```

[↑ Back to docs](value_cppm_docs.md)

### `nlohmann`

```

    void AppendToJson(const std::string &name, nlohmann::json &json) const;

```

[↑ Back to docs](value_cppm_docs.md)

### `nnz`

```
    SparseValueInfo(const std::vector<Idx> &indices_vec, const std::vector<T> &data_vec)
        : ExtraValueInfo(ExtraValueInfoType::SPARSE_VALUE_INF...
```

[↑ Back to docs](value_cppm_docs.md)

### `nnz_`

```
    SparseValueInfo(const std::vector<Idx> &indices_vec, const std::vector<T> &data_vec)
        : ExtraValueInfo(ExtraValueInfoType::SPARSE_VALUE_INF...
```

[↑ Back to docs](value_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] const DataType &type() const { return type_; }

```

[↑ Back to docs](value_cppm_docs.md)

### `noexcept`

```
    Value(const Value &other);
    Value(Value &&other) noexcept;
    ~Value();
```

[↑ Back to docs](value_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)

### `nullptr`

```
    explicit Value(const DataType &type);
    explicit Value(LogicalType type, std::shared_ptr<TypeInfo> typeinfo_ptr = nullptr);
    Value(const Valu...
```

[↑ Back to docs](value_cppm_docs.md)


## O

### `Object`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ExtraValueInfo");
#endif
```

[↑ Back to docs](value_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_cppm_docs.md)

### `operator`

```

    Value &operator=(const Value &other);
    Value &operator=(Value &&other) noexcept;
```

[↑ Back to docs](value_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_cppm_docs.md)

### `other`

```
public:
    bool Equals(ExtraValueInfo *other_p) const {
        if (!other_p) {
```

[↑ Back to docs](value_cppm_docs.md)

### `other_p`

```
public:
    bool Equals(ExtraValueInfo *other_p) const {
        if (!other_p) {
```

[↑ Back to docs](value_cppm_docs.md)

### `outside`

```

    // Value getter for each type outside union
    const std::string &GetVarchar() const { return this->value_info_->Get<StringValueInfo>().GetStrin...
```

[↑ Back to docs](value_cppm_docs.md)

### `override`

```
protected:
    bool EqualsInternal(ExtraValueInfo *other_p) const override { return str_ == other_p->Get<StringValueInfo>().str_; }

```

[↑ Back to docs](value_cppm_docs.md)


## P

### `ParserError`

```
            if (std::any_of(indice_vec.begin(), indice_vec.end(), [](Idx idx) { return idx < 0; })) {
                RecoverableError(Status::ParserE...
```

[↑ Back to docs](value_cppm_docs.md)

### `PathT`

```

    //    static Value MakePath(PathT input);
    //
```

[↑ Back to docs](value_cppm_docs.md)

### `PointT`

```

    static Value MakePoint(PointT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `PolygonT`

```
    //
    //    static Value MakePolygon(PolygonT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `pair`

```

    EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_cppm_docs.md)

### `point`

```
        IntervalT interval;
        PointT point;
        LineT line;
```

[↑ Back to docs](value_cppm_docs.md)

### `private`

```

private:
    std::unique_ptr<char[]> data_;
```

[↑ Back to docs](value_cppm_docs.md)

### `protected`

```

protected:
    virtual bool EqualsInternal(ExtraValueInfo *) const { return true; }
```

[↑ Back to docs](value_cppm_docs.md)

### `ptr`

```

    EmbeddingValueInfo(const char *data_ptr, size_t bytes) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = bytes;
```

[↑ Back to docs](value_cppm_docs.md)

### `ptr_bytes`

```

    EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `public`

```

public:
    bool Equals(ExtraValueInfo *other_p) const {
```

[↑ Back to docs](value_cppm_docs.md)


## R

### `RecoverableError`

```
            if (indice_set.size() != indice_vec.size()) {
                RecoverableError(Status::InvalidDataType());
            }
```

[↑ Back to docs](value_cppm_docs.md)

### `Reset`

```

    void Reset();

```

[↑ Back to docs](value_cppm_docs.md)

### `RowID`

```

    static Value MakeRow(RowID input);

```

[↑ Back to docs](value_cppm_docs.md)

### `raw_data_len`

```

    SparseValueInfo(size_t nnz, const char *raw_indice_ptr, size_t raw_indice_len, const char *raw_data_ptr, size_t raw_data_len)
        : ExtraValu...
```

[↑ Back to docs](value_cppm_docs.md)

### `raw_data_ptr`

```

    SparseValueInfo(size_t nnz, const char *raw_indice_ptr, size_t raw_indice_len, const char *raw_data_ptr, size_t raw_data_len)
        : ExtraValu...
```

[↑ Back to docs](value_cppm_docs.md)

### `raw_idx_ptr`

```

    static Value MakeSparse(const char *raw_data_ptr, const char *raw_idx_ptr, size_t nnz, const std::shared_ptr<TypeInfo> type_info);

```

[↑ Back to docs](value_cppm_docs.md)

### `raw_indice_len`

```

    SparseValueInfo(size_t nnz, const char *raw_indice_ptr, size_t raw_indice_len, const char *raw_data_ptr, size_t raw_data_len)
        : ExtraValu...
```

[↑ Back to docs](value_cppm_docs.md)

### `raw_indice_ptr`

```

    SparseValueInfo(size_t nnz, const char *raw_indice_ptr, size_t raw_indice_len, const char *raw_data_ptr, size_t raw_data_len)
        : ExtraValu...
```

[↑ Back to docs](value_cppm_docs.md)

### `reinterpret_cast`

```
        data_ = std::make_unique<char[]>(len_);
        auto *data_ptr = reinterpret_cast<u8 *>(data_.get());
        for (size_t i = 0; i < values_p....
```

[↑ Back to docs](value_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_cppm_docs.md)

### `return`

```
        if (!other_p) {
            return false;
        }
```

[↑ Back to docs](value_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](value_cppm_docs.md)

### `row`

```

    void AppendToArrowArray(const DataType &data_type, arrow::ArrayBuilder *array_builder) const;

```

[↑ Back to docs](value_cppm_docs.md)


## S

### `SPARSE_VALUE_INFO`

```
    TENSORARRAY_VALUE_INFO = 3,
    SPARSE_VALUE_INFO = 4,
    ARRAY_VALUE_INFO = 5,
```

[↑ Back to docs](value_cppm_docs.md)

### `STRING_VALUE_INFO`

```
    INVALID_TYPE_INFO = 0,
    STRING_VALUE_INFO = 1,
    EMBEDDING_VALUE_INFO = 2,
```

[↑ Back to docs](value_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_cppm_docs.md)

### `SmallIntT`

```

    static Value MakeSmallInt(SmallIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `Sparse`

```
//===--------------------------------------------------------------------===//
// Sparse Value Info
//===---------------------------------------------...
```

[↑ Back to docs](value_cppm_docs.md)

### `SparseInfo`

```
        }
        auto sparse_info_ptr = SparseInfo::Make(ToEmbeddingDataType<T>(), ToEmbeddingDataType<Idx>(), sparse_dim, SparseStoreType::kSorted);...
```

[↑ Back to docs](value_cppm_docs.md)

### `SparseStoreType`

```
        }
        auto sparse_info_ptr = SparseInfo::Make(ToEmbeddingDataType<T>(), ToEmbeddingDataType<Idx>(), sparse_dim, SparseStoreType::kSorted);...
```

[↑ Back to docs](value_cppm_docs.md)

### `SparseValueInfo`

```

export struct SparseValueInfo : public ExtraValueInfo {
    static constexpr ExtraValueInfoType TYPE = ExtraValueInfoType::SPARSE_VALUE_INFO;
```

[↑ Back to docs](value_cppm_docs.md)

### `Status`

```
            if (indice_set.size() != indice_vec.size()) {
                RecoverableError(Status::InvalidDataType());
            }
```

[↑ Back to docs](value_cppm_docs.md)

### `StringValueInfo`

```
//===--------------------------------------------------------------------===//
struct StringValueInfo : public ExtraValueInfo {
    static constexpr E...
```

[↑ Back to docs](value_cppm_docs.md)

### `shared_ptr`

```
    // Also used for tensor info
    static std::shared_ptr<EmbeddingValueInfo> MakeTensorValueInfo(const char *ptr, size_t bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `should`

```
            if (std::any_of(indice_vec.begin(), indice_vec.end(), [](Idx idx) { return idx < 0; })) {
                RecoverableError(Status::ParserE...
```

[↑ Back to docs](value_cppm_docs.md)

### `size`

```

    EmbeddingValueInfo(const char *data_ptr, size_t bytes) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = bytes;
```

[↑ Back to docs](value_cppm_docs.md)

### `size_t`

```

    EmbeddingValueInfo(const char *data_ptr, size_t bytes) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = bytes;
```

[↑ Back to docs](value_cppm_docs.md)

### `sizeof`

```
    explicit EmbeddingValueInfo(const std::vector<T> &values_p) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {
        len_ = values_p.s...
```

[↑ Back to docs](value_cppm_docs.md)

### `small_int`

```
        TinyIntT tiny_int;
        SmallIntT small_int;
        IntegerT integer;
```

[↑ Back to docs](value_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_cppm_docs.md)

### `span`

```

    std::span<char> GetData() const { return {data_.get(), len_}; }

```

[↑ Back to docs](value_cppm_docs.md)

### `sparse_dim`

```
        }
        size_t sparse_dim = 0;
        if (!indice_vec.empty()) {
```

[↑ Back to docs](value_cppm_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import data_type;
```

[↑ Back to docs](value_cppm_docs.md)

### `sparse_info_ptr`

```
        }
        auto sparse_info_ptr = SparseInfo::Make(ToEmbeddingDataType<T>(), ToEmbeddingDataType<Idx>(), sparse_dim, SparseStoreType::kSorted);...
```

[↑ Back to docs](value_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](value_cppm_docs.md)

### `static`

```
struct StringValueInfo : public ExtraValueInfo {
    static constexpr ExtraValueInfoType TYPE = ExtraValueInfoType::STRING_VALUE_INFO;

```

[↑ Back to docs](value_cppm_docs.md)

### `status`

```
import :infinity_exception;
import :status;

```

[↑ Back to docs](value_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](value_cppm_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](value_cppm_docs.md)

### `str_`

```
public:
    explicit StringValueInfo(const std::string_view str_view) : ExtraValueInfo(ExtraValueInfoType::STRING_VALUE_INFO), str_(str_view) {}
    e...
```

[↑ Back to docs](value_cppm_docs.md)

### `str_p`

```
    explicit StringValueInfo(const std::string_view str_view) : ExtraValueInfo(ExtraValueInfoType::STRING_VALUE_INFO), str_(str_view) {}
    explicit ...
```

[↑ Back to docs](value_cppm_docs.md)

### `str_view`

```
public:
    explicit StringValueInfo(const std::string_view str_view) : ExtraValueInfo(ExtraValueInfoType::STRING_VALUE_INFO), str_(str_view) {}
    e...
```

[↑ Back to docs](value_cppm_docs.md)

### `string`

```
//===--------------------------------------------------------------------===//
// std::string Value Info
//===----------------------------------------...
```

[↑ Back to docs](value_cppm_docs.md)

### `string_view`

```
public:
    explicit StringValueInfo(const std::string_view str_view) : ExtraValueInfo(ExtraValueInfoType::STRING_VALUE_INFO), str_(str_view) {}
    e...
```

[↑ Back to docs](value_cppm_docs.md)

### `struct`

```
//===--------------------------------------------------------------------===//
struct ExtraValueInfo {
    explicit ExtraValueInfo(ExtraValueInfoType ...
```

[↑ Back to docs](value_cppm_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)

### `TENSORARRAY_VALUE_INFO`

```
    EMBEDDING_VALUE_INFO = 2,
    TENSORARRAY_VALUE_INFO = 3,
    SPARSE_VALUE_INFO = 4,
```

[↑ Back to docs](value_cppm_docs.md)

### `TYPE`

```
enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
    STRING_VALUE_INFO = 1,
```

[↑ Back to docs](value_cppm_docs.md)

### `TensorArray`

```
//===--------------------------------------------------------------------===//
// TensorArray Value Info
//===----------------------------------------...
```

[↑ Back to docs](value_cppm_docs.md)

### `TensorArrayValueInfo`

```
//===--------------------------------------------------------------------===//
export struct TensorArrayValueInfo : public ExtraValueInfo {
    static...
```

[↑ Back to docs](value_cppm_docs.md)

### `TimeT`

```

    static Value MakeTime(TimeT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `TimestampT`

```

    static Value MakeTimestamp(TimestampT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `TinyIntT`

```

    static Value MakeTinyInt(TinyIntT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `ToDouble`

```

    [[nodiscard]] f64 ToDouble() const;

```

[↑ Back to docs](value_cppm_docs.md)

### `ToEmbeddingDataType`

```
    static Value MakeEmbedding(const std::vector<T> &vec) {
        auto embedding_info_ptr = EmbeddingInfo::Make(ToEmbeddingDataType<T>(), vec.size()...
```

[↑ Back to docs](value_cppm_docs.md)

### `ToFloat`

```

    [[nodiscard]] f32 ToFloat() const;

```

[↑ Back to docs](value_cppm_docs.md)

### `ToInteger`

```

    [[nodiscard]] i64 ToInteger() const;

```

[↑ Back to docs](value_cppm_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](value_cppm_docs.md)

### `TypeInfo`

```

    static Value MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr);

```

[↑ Back to docs](value_cppm_docs.md)

### `template`

```

    template <class T>
    T &Get() {
```

[↑ Back to docs](value_cppm_docs.md)

### `tensor`

```

    // Also used for tensor info
    static std::shared_ptr<EmbeddingValueInfo> MakeTensorValueInfo(const char *ptr, size_t bytes);
```

[↑ Back to docs](value_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)

### `time`

```
        DateT date;
        TimeT time;
        DateTimeT datetime;
```

[↑ Back to docs](value_cppm_docs.md)

### `timestamp`

```
        DateTimeT datetime;
        TimestampT timestamp;
        IntervalT interval;
```

[↑ Back to docs](value_cppm_docs.md)

### `tiny_int`

```
        BooleanT boolean;
        TinyIntT tiny_int;
        SmallIntT small_int;
```

[↑ Back to docs](value_cppm_docs.md)

### `true`

```
protected:
    virtual bool EqualsInternal(ExtraValueInfo *) const { return true; }
};
```

[↑ Back to docs](value_cppm_docs.md)

### `tuple`

```

    std::tuple<size_t, std::span<char>, std::span<char>> GetData() const {
        std::span<char> indice_span = indices_.GetData();
```

[↑ Back to docs](value_cppm_docs.md)

### `type`

```

import internal_types;
import embedding_info;
```

[↑ Back to docs](value_cppm_docs.md)

### `type_`

```
import global_resource_usage;
import type_info;
import logical_type;
```

[↑ Back to docs](value_cppm_docs.md)

### `type_info`

```
import global_resource_usage;
import type_info;
import logical_type;
```

[↑ Back to docs](value_cppm_docs.md)

### `type_info_ptr`

```

    static Value MakeDecimal(DecimalT input, std::shared_ptr<TypeInfo> type_info_ptr);

```

[↑ Back to docs](value_cppm_docs.md)

### `typeinfo_ptr`

```
    explicit Value(const DataType &type);
    explicit Value(LogicalType type, std::shared_ptr<TypeInfo> typeinfo_ptr = nullptr);
    Value(const Valu...
```

[↑ Back to docs](value_cppm_docs.md)

### `typename`

```

    template <typename T>
    explicit EmbeddingValueInfo(const std::vector<T> &values_p) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) ...
```

[↑ Back to docs](value_cppm_docs.md)

### `types`

```

import internal_types;
import embedding_info;
```

[↑ Back to docs](value_cppm_docs.md)


## U

### `UnionValue`

```
private:
    void CopyUnionValue(const Value &other);
    void MoveUnionValue(Value &&other) noexcept;
```

[↑ Back to docs](value_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_cppm_docs.md)

### `UnrecoverableError`

```
        if (type_ != T::TYPE) {
            UnrecoverableError("ExtraValueInfo type mismatch");
        }
```

[↑ Back to docs](value_cppm_docs.md)

### `UuidT`

```

    static Value MakeUuid(UuidT input);

```

[↑ Back to docs](value_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_cppm_docs.md)

### `union`

```
public:
    // Value getter template for all types in union
    template <class T>
```

[↑ Back to docs](value_cppm_docs.md)

### `unique_ptr`

```

    EmbeddingValueInfo(std::unique_ptr<char[]> data, size_t len)
        : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO), data_(std::move(...
```

[↑ Back to docs](value_cppm_docs.md)

### `unordered_set`

```
        {
            std::unordered_set<Idx> indice_set(indice_vec.begin(), indice_vec.end());
            if (indice_set.size() != indice_vec.size()...
```

[↑ Back to docs](value_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)

### `used`

```

    // Also used for tensor info
    static std::shared_ptr<EmbeddingValueInfo> MakeTensorValueInfo(const char *ptr, size_t bytes);
```

[↑ Back to docs](value_cppm_docs.md)

### `uuid`

```
        CircleT circle;
        UuidT uuid;
        RowID row;
```

[↑ Back to docs](value_cppm_docs.md)


## V

### `Value`

```

enum class ExtraValueInfoType : u8 {
    INVALID_TYPE_INFO = 0,
```

[↑ Back to docs](value_cppm_docs.md)

### `VarcharT`

```

    static Value MakeVarchar(const VarcharT &input_ref);

```

[↑ Back to docs](value_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](value_cppm_docs.md)

### `value`

```

export module infinity_core:value;

```

[↑ Back to docs](value_cppm_docs.md)

### `value_`

```
        Value value(LogicalType::kEmbedding, embedding_info_ptr);
        value.value_info_ = std::make_shared<EmbeddingValueInfo>(vec);
        retur...
```

[↑ Back to docs](value_cppm_docs.md)

### `value_info_`

```
        Value value(LogicalType::kEmbedding, embedding_info_ptr);
        value.value_info_ = std::make_shared<EmbeddingValueInfo>(vec);
        retur...
```

[↑ Back to docs](value_cppm_docs.md)

### `values_p`

```
    template <typename T>
    explicit EmbeddingValueInfo(const std::vector<T> &values_p) : ExtraValueInfo(ExtraValueInfoType::EMBEDDING_VALUE_INFO) {...
```

[↑ Back to docs](value_cppm_docs.md)

### `vec`

```

    EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `vector`

```

    EmbeddingValueInfo(const std::vector<std::pair<char *, size_t>> &ptr_bytes);

```

[↑ Back to docs](value_cppm_docs.md)

### `virtual`

```
    }
    virtual ~ExtraValueInfo() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](value_cppm_docs.md)

### `void`

```
    TensorArrayValueInfo() : ExtraValueInfo(ExtraValueInfoType::TENSORARRAY_VALUE_INFO) {}
    void AppendTensor(const char *ptr, size_t bytes) { memb...
```

[↑ Back to docs](value_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](value_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](value_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](value_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](value_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](value_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
