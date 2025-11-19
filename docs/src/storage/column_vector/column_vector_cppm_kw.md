# Keywords Index: column_vector.cppm

**Source:** `src/storage/column_vector/column_vector.cppm`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Append`

```

    void AppendWith(const ColumnVector &other);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendByConstantExpr`

```

    void AppendByConstantExpr(const ConstantExpr *const_expr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendByPtr`

```

    void AppendByPtr(const char *value_ptr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendByStringView`

```

    void AppendByStringView(std::string_view sv);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendEmbedding`

```
    template <typename T>
    void AppendEmbedding(const std::vector<std::string_view> &ele_str_views, size_t dst_off);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendMultiVector`

```
    template <typename T>
    void AppendMultiVector(const std::vector<std::string_view> &ele_str_views, size_t dst_off, const EmbeddingInfo *embeddin...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendSparse`

```
    template <typename T>
    void AppendSparse(const std::vector<std::string_view> &ele_str_views, size_t dst_off);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendSparseInner`

```
    template <typename DataT, typename IdxT>
    void AppendSparseInner(size_t nnz, const DataT *data, const IdxT *index, SparseT &sparse);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendSparseRaw`

```

    void AppendSparseRaw(const char *raw_data_ptr, const char *raw_index_ptr, size_t nnz, size_t dst_off);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendTensor`

```
    template <typename T>
    void AppendTensor(const std::vector<std::string_view> &ele_str_views, size_t dst_off, const EmbeddingInfo *embedding_inf...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendTensorArray`

```
    template <typename T>
    void AppendTensorArray(const std::vector<std::vector<std::string_view>> &ele_str_views, size_t dst_off, const EmbeddingI...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendUnnestArray`

```

    bool AppendUnnestArray(const ColumnVector &other, size_t offset, size_t &array_offset);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendValue`

```

    void AppendValue(const Value &value);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendVarchar`

```
public:
    void AppendVarcharInner(std::span<const char> data, VarcharT &varchar);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendVarcharInner`

```
public:
    void AppendVarcharInner(std::span<const char> data, VarcharT &varchar);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `AppendWith`

```

    void AppendWith(const ColumnVector &other);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ArrayInfo`

```

    static std::pair<std::span<const char>, size_t> GetArray(const ArrayT &src_array, const VectorBuffer *src_buffer, const ArrayInfo *array_info);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ArrayT`

```

    static void SetTensorArrayMeta(TensorArrayT &dest_tensor_array, VectorBuffer *dest_buffer, std::span<const TensorT> tensors);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `actually`

```
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows actually
    size_t Append...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `all`

```
    // false: row is null
    // initial state: all true
    std::shared_ptr<Bitmask> nulls_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `any`

```
    kInvalid,
    kFlat,          // Stand without any encode
    kConstant,      // All vector has same type and value
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `appended`

```
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows actually
    size_t Append...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `array_info`

```
import sparse_info;
import array_info;
import constant_expr;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `array_offset`

```

    bool AppendUnnestArray(const ColumnVector &other, size_t offset, size_t &array_offset);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `atomic`

```

    std::atomic<size_t> tail_index_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `auto`

```
    void AppendSparseInner(size_t nnz, const DataT *data, const IdxT *index, size_t dst_off) {
        auto &sparse = reinterpret_cast<SparseT *>(data...
```

[↑ Back to docs](column_vector_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BFloat16T`

```
                               Float16T,
                               BFloat16T,
                               FloatT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Basic`

```

// Basic unit of column data vector
export struct ColumnVector {
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BatchInvertTask`

```

    // used in BatchInvertTask::BatchInvertTask, keep ObjectCount correct
    ColumnVector(const ColumnVector &right);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BigIntT`

```
        case EmbeddingDataType::kElemInt64: {
            AppendSparse<T, BigIntT>(ele_str_views, dst_off);
            break;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BinaryGenerateBoolean`

```
export template <typename ValueType>
concept BinaryGenerateBoolean = PODValueType<ValueType> or IsAnyOf<ValueType, BooleanT>;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Bitmask`

```
    // initial state: all true
    std::shared_ptr<Bitmask> nulls_ptr_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BlockColumnIter`

```

    // used in BlockColumnIter, keep ObjectCount correct
    ColumnVector(ColumnVector &&right) noexcept;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BlockEntry`

```
    // from - start RowID
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BooleanColumnWriter`

```

// BooleanColumnWriter does not check null, range and type.
export using BooleanColumnWriter = ColumnVectorPtrAndIdx<BooleanT>;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BooleanT`

```
template <>
void ColumnVector::AppendEmbedding<BooleanT>(const std::vector<std::string_view> &ele_str_views, size_t dst_off) {
    const auto bit_byte...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BufferManager`

```

class BufferManager;
class BufferObj;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `BufferObj`

```
class BufferManager;
class BufferObj;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `begin`

```
            }
            std::sort(index_value_pairs.begin(), index_value_pairs.end(), [](const auto &lhs, const auto &rhs) { return lhs.first < rhs....
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `bit`

```
import :vector_buffer;
import :roaring_bitmap;
import :selection;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `bit_bytes`

```
void ColumnVector::AppendEmbedding<BooleanT>(const std::vector<std::string_view> &ele_str_views, size_t dst_off) {
    const auto bit_bytes = (ele_str...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `bitmap`

```
import :vector_buffer;
import :roaring_bitmap;
import :selection;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `bool`

```

    bool initialized{false};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `break`

```
            AppendSparse<T, TinyIntT>(ele_str_views, dst_off);
            break;
        }
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `buffer`

```

import :vector_buffer;
import :roaring_bitmap;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `buffer_`

```
    // this buffer is holding the data
    std::shared_ptr<VectorBuffer> buffer_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `buffer_obj`

```

    void Initialize(BufferObj *buffer_obj,
                    BufferObj *outline_buffer_obj,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `byte_count`

```
        size_t src_byte_offset = from / 8;
        size_t byte_count = (count + 7) / 8; // copy to tail
        std::memcpy(dst_buffer->GetDataMut() +...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `bytes`

```

    // Estimated serialized size in bytes
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](column_vector_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CheckReaderValueEquality`

```
    }
    friend bool CheckReaderValueEquality(const IteratorType &left, const IteratorType &right) {
        std::span<const char> left_v = left.col_...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ColumnValueReader`

```

// ColumnValueReader does not check null, range and type.
export template <BinaryGenerateBoolean ColumnValueType>
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ColumnValueType`

```
// ColumnValueReader does not check null, range and type.
export template <BinaryGenerateBoolean ColumnValueType>
using ColumnValueReader = ColumnVect...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ColumnVector`

```

export enum class ColumnVectorMode : i8 {
    kReadWrite,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ColumnVectorMode`

```

export enum class ColumnVectorMode : i8 {
    kReadWrite,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ColumnVectorPtrAndIdx`

```
template <typename Unsupported>
class ColumnVectorPtrAndIdx {
    static_assert(false, "Unsupported type");
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ColumnVectorType`

```

export enum class ColumnVectorType : i8 {
    kInvalid,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Compact`

```
    kConstant,      // All vector has same type and value
    kCompactBit,    // Compact bit encoding
                    //    kDictionary, // There ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CompareCharArray`

```
        std::span<const char> right_v = right.col_->GetVarchar(right.idx_);
        return CompareCharArray(left_v.data(), left_v.size(), right_v.data...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ConstantExpr`

```

    void AppendByConstantExpr(const ConstantExpr *const_expr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Construct`

```

    // Construct a column vector without initialization;
    explicit ColumnVector(std::shared_ptr<DataType> data_type);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyArray`

```

void CopyArray(ArrayT &dst_array,
               VectorBuffer *dst_vec_buffer,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyCompactBits`

```
                                             size_t count) {
    VectorBuffer::CopyCompactBits(reinterpret_cast<u8 *>(dst_buf->GetDataMut()),
        ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyFrom`

```
    template <typename DataT>
    inline void CopyFrom(const VectorBuffer *__restrict src_buf, VectorBuffer *__restrict dst_buf, size_t count, const S...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyMultiVector`

```

void CopyMultiVector(MultiVectorT &dst_ref,
                     VectorBuffer *dst_vec_buffer,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyRow`

```

    void CopyRow(const ColumnVector &other, size_t dst_idx, size_t src_idx);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyRowFrom`

```
    template <typename DataT>
    inline void CopyRowFrom(const VectorBuffer *__restrict src_buf, size_t src_idx, VectorBuffer *__restrict dst_buf, si...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopySparse`

```

void CopySparse(SparseT &dst_sparse,
                VectorBuffer *dst_vec_buffer,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyTensor`

```

void CopyTensor(TensorT &dst_ref,
                VectorBuffer *dst_vec_buffer,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyTensorArray`

```

void CopyTensorArray(TensorArrayT &dst_ref,
                     VectorBuffer *dst_buffer,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyValue`

```
    template <typename T>
    static void CopyValue(ColumnVector &dst, const ColumnVector &src, size_t from, size_t count);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `CopyVarchar`

```

void CopyVarchar(VarcharT &dst_ref, VectorBuffer *dst_vec_buffer, const VarcharT &src_ref, const VectorBuffer *src_vec_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `capacity`

```

    size_t capacity_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `capacity_`

```

    size_t capacity_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `case`

```
    switch (sparse_info->IndexType()) {
        case EmbeddingDataType::kElemInt8: {
            AppendSparse<T, TinyIntT>(ele_str_views, dst_off);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `cases`

```
// Now only support reading values from ColumnVector
// used in cases like "where x > y" ( (int > int) -> bool )
template <PODValueType FlatType>
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `char`

```
    // Only a pointer to the real data in vector buffer
    char *data_ptr_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `check`

```
    inline bool GetValue() const { return buffer_->GetCompactBit(idx_); }
    // Does not check type.
    friend std::strong_ordering ThreeWayCompareR...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `class`

```

class BufferManager;
class BufferObj;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `col`

```

export module infinity_core:column_vector;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `col_`

```
    explicit ColumnVectorPtrAndIdx(const std::shared_ptr<ColumnVector> &col)
        : data_ptr_(reinterpret_cast<const VarcharT *>(col->data())), col...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `column`

```

export module infinity_core:column_vector;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `column_vector`

```

export module infinity_core:column_vector;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `comparing`

```
// Return Iterator for BooleanT ColumnVector
// Now support writing BooleanT results to ColumnVector and comparing BooleanT values
// used in cases li...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `compatibility`

```
    // Don't return reference
    // keep compatibility with "Run(TA left, TB right, TC &result)"
    FlatType operator[](u32 index) { return data_ptr...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `computation`

```
    // Return the <index> of the vector
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `concept`

```
export template <typename T, typename... U>
concept IsAnyOf = (std::same_as<T, U> || ...);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `const`

```
import array_info;
import constant_expr;
import logical_type;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `const_expr`

```

    void AppendByConstantExpr(const ConstantExpr *const_expr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `constant_expr`

```
import array_info;
import constant_expr;
import logical_type;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `constexpr`

```
    index_vec.reserve(total_element_count);
    if constexpr (std::is_same_v<DataT, BooleanT>) {
        for (u32 i = 0; i < total_element_count; ++i)...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `construct`

```
    // Return the <index> of the vector
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `copied`

```
    // from - start RowID
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `correct`

```

    // used in BatchInvertTask::BatchInvertTask, keep ObjectCount correct
    ColumnVector(const ColumnVector &right);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `count`

```
                    BufferObj *outline_buffer_obj,
                    size_t current_row_count,
                    ColumnVectorMode vector_tipe = Co...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `current_row_count`

```
                    BufferObj *outline_buffer_obj,
                    size_t current_row_count,
                    ColumnVectorMode vector_tipe = Co...
```

[↑ Back to docs](column_vector_cppm_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
public:
    void Initialize(ColumnVectorType vector_type = ColumnVectorType::kFlat, size_t capacity = DEFAULT_VECTOR_SIZE);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `DataT`

```
public:
    static std::shared_ptr<ColumnVector> Make(std::shared_ptr<DataType> data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `DataType`

```
public:
    static std::shared_ptr<ColumnVector> Make(std::shared_ptr<DataType> data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `DateT`

```
                               DecimalT,
                               DateT,
                               TimeT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `DateTimeT`

```
                               TimeT,
                               DateTimeT,
                               TimestampT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `DecimalT`

```
                               DoubleT,
                               DecimalT,
                               DateT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Directly`

```
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
    // Directly uses data_ptr in vectori...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Does`

```
    inline bool GetValue() const { return buffer_->GetCompactBit(idx_); }
    // Does not check type.
    friend std::strong_ordering ThreeWayCompareR...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Don`

```
    explicit ColumnVectorPtrAndIdx(const std::shared_ptr<ColumnVector> &col) : data_ptr_(reinterpret_cast<const FlatType *>(col->data())) {}
    // Do...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `DoubleT`

```
                               FloatT,
                               DoubleT,
                               DecimalT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data`

```
import internal_types;
import data_type;
import embedding_info;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data_bytes`

```
    MultiVectorT &target_multivector = reinterpret_cast<MultiVectorT *>(data_ptr_)[dst_off];
    auto [data, data_bytes] = StrToTensor<T>(ele_str_view...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data_ptr`

```
    // Only a pointer to the real data in vector buffer
    char *data_ptr_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data_ptr_`

```
    // Only a pointer to the real data in vector buffer
    char *data_ptr_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data_span`

```
    auto [data, data_bytes] = StrToTensor<T>(ele_str_views, embedding_info);
    std::span<const char> data_span(data.get(), data_bytes);
    ColumnVe...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import embedding_info;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data_type_`

```
public:
    size_t data_type_size_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data_type_size_`

```
public:
    size_t data_type_size_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `data_vec`

```
    } else {
        std::vector<DataT> data_vec;
        data_vec.reserve(total_element_count);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `default`

```
import :selection;
import :default_values;
import :value;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `default_values`

```
import :selection;
import :default_values;
import :value;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dest_buffer`

```
    static void
    SetMultiVector(MultiVectorT &dest_multi_vec, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dest_idx`

```
    for (size_t idx = 0; idx < count; ++idx) {
        size_t dest_idx = input_select[idx];

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dest_multi_vec`

```
    static void
    SetMultiVector(MultiVectorT &dest_multi_vec, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dest_start_idx`

```
    inline void
    CopyFrom(const VectorBuffer *__restrict src_buf, VectorBuffer *__restrict dst_buf, size_t source_start_idx, size_t dest_start_idx,...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dest_tensor`

```

    static void SetTensor(TensorT &dest_tensor, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding_info);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dest_tensor_array`

```

    static void SetTensorArrayMeta(TensorArrayT &dest_tensor_array, VectorBuffer *dest_buffer, std::span<const TensorT> tensors);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dictionary`

```
    kCompactBit,    // Compact bit encoding
                    //    kDictionary, // There is a dictionary zone
                    //    kRLE, // Ru...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `does`

```

// BooleanColumnWriter does not check null, range and type.
export using BooleanColumnWriter = ColumnVectorPtrAndIdx<BooleanT>;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst`

```

    void SetArrayValueRecursively(const Value &value, char *dst_ptr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_array`

```

void CopyArray(ArrayT &dst_array,
               VectorBuffer *dst_vec_buffer,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_buf`

```
    template <typename DataT>
    inline void CopyFrom(const VectorBuffer *__restrict src_buf, VectorBuffer *__restrict dst_buf, size_t count, const S...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_buffer`

```
void CopyTensorArray(TensorArrayT &dst_ref,
                     VectorBuffer *dst_buffer,
                     const TensorArrayT &src_ref,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_byte_offset`

```
    if (dst_tail % 8 == 0 && from % 8 == 0) {
        size_t dst_byte_offset = dst_tail / 8;
        size_t src_byte_offset = from / 8;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_idx`

```

    void CopyRow(const ColumnVector &other, size_t dst_idx, size_t src_idx);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_len`

```

    friend void GetReaderValue(const IteratorType &left, const char *&dst, size_t &dst_len) {
        std::span<const char> left_v = left.col_->GetVa...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_multivector`

```
        const MultiVectorT &src_multivector = ((const MultiVectorT *)src)[idx];
        MultiVectorT &dst_multivector = ((MultiVectorT *)dst)[dest_sta...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_off`

```
    template <typename T>
    void AppendEmbedding(const std::vector<std::string_view> &ele_str_views, size_t dst_off);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_ptr`

```

    void SetArrayValueRecursively(const Value &value, char *dst_ptr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_ref`

```

void CopyVarchar(VarcharT &dst_ref, VectorBuffer *dst_vec_buffer, const VarcharT &src_ref, const VectorBuffer *src_vec_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_sparse`

```

void CopySparse(SparseT &dst_sparse,
                VectorBuffer *dst_vec_buffer,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_tail`

```
void ColumnVector::CopyValue<BooleanT>(ColumnVector &dst, const ColumnVector &src, size_t from, size_t count) {
    auto dst_tail = dst.tail_index_.lo...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_tensor`

```
        const TensorT &src_tensor = ((const TensorT *)src)[idx];
        TensorT &dst_tensor = ((TensorT *)dst)[dest_start_idx];
        CopyTensor(ds...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `dst_vec_buffer`

```

void CopyVarchar(VarcharT &dst_ref, VectorBuffer *dst_vec_buffer, const VarcharT &src_ref, const VectorBuffer *src_vec_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)


## E

### `EmbeddingDataType`

```
    switch (sparse_info->IndexType()) {
        case EmbeddingDataType::kElemInt8: {
            AppendSparse<T, TinyIntT>(ele_str_views, dst_off);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `EmbeddingInfo`

```
    static void
    SetMultiVector(MultiVectorT &dest_multi_vec, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `EmbeddingT`

```
template <>
inline void ColumnVector::CopyFrom<EmbeddingT>(const VectorBuffer *__restrict src_buf,
                                               Vect...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Estimated`

```

    // Estimated serialized size in bytes
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ele_str_view`

```
    template <typename T>
    void AppendEmbedding(const std::vector<std::string_view> &ele_str_views, size_t dst_off);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ele_str_views`

```
    template <typename T>
    void AppendEmbedding(const std::vector<std::string_view> &ele_str_views, size_t dst_off);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `element`

```

    // Set the <index> element of the vector to the specified value.
    void SetValueByIndex(size_t index, const Value &value);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `else`

```
        }
    } else {
        for (size_t idx = 0; idx < count; ++idx) {
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `embedding_info`

```
import data_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `encode`

```
    kInvalid,
    kFlat,          // Stand without any encode
    kConstant,      // All vector has same type and value
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `encoding`

```
    kConstant,      // All vector has same type and value
    kCompactBit,    // Compact bit encoding
                    //    kDictionary, // There ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `end`

```

    void AppendWith(const ColumnVector &other);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `end_idx`

```

    void Initialize(ColumnVectorType vector_type, const ColumnVector &other, size_t start_idx, size_t end_idx);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `enum`

```

export enum class ColumnVectorMode : i8 {
    kReadWrite,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `explicit`

```
    // Construct a column vector without initialization;
    explicit ColumnVector(std::shared_ptr<DataType> data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `export`

```

export module infinity_core:column_vector;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cppm_docs.md)


## F

### `Finalize`

```

    void Finalize(size_t index);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `FlatType`

```
// used in cases like "where x > y" ( (int > int) -> bool )
template <PODValueType FlatType>
class ColumnVectorPtrAndIdx<FlatType> {
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Float16T`

```
                               HugeIntT,
                               Float16T,
                               BFloat16T,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `FloatT`

```
                               BFloat16T,
                               FloatT,
                               DoubleT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `false`

```
    // true: row is not null
    // false: row is null
    // initial state: all true
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `fetch_add`

```
    void AppendSparse(size_t nnz, const DataT *data, const IdxT *index) {
        size_t dst_off = tail_index_.fetch_add(1);
        AppendSparseInner...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `file_offset_`

```
    if (nnz == 0) {
        target_sparse.file_offset_ = -1;
        return;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `fill_n`

```
    auto data_ptr = reinterpret_cast<u8 *>(data_ptr_ + dst_off);
    std::fill_n(data_ptr, bit_bytes, 0);
    for (size_t i = 0; auto &ele_str_view : ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `first`

```
            }
            std::sort(index_value_pairs.begin(), index_value_pairs.end(), [](const auto &lhs, const auto &rhs) { return lhs.first < rhs....
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `float`

```
    for (size_t i = 0; auto &ele_str_view : ele_str_views) {
        if (const auto value = DataType::StringToValue<float>(ele_str_view); value) {
   ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `friend`

```
    // Does not check type.
    friend std::strong_ordering ThreeWayCompareReaderValue(const IteratorType &left, const IteratorType &right) {
        ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `from`

```
    // input parameter:
    // from - start RowID
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `function`

```
    // Return the <index> of the vector
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
...
```

[↑ Back to docs](column_vector_cppm_docs.md)


## G

### `GetArray`

```

    static std::pair<std::span<const char>, size_t> GetArray(const ArrayT &src_array, const VectorBuffer *src_buffer, const ArrayInfo *array_info);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetArrayValue`

```

    Value GetArrayValue(const ArrayT &source) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetArrayValueRecursively`

```
private:
    Value GetArrayValueRecursively(const DataType &data_type, const char *data_ptr) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetCompactBit`

```
        for (size_t idx = 0; idx < count; ++idx) {
            dst_buffer->SetCompactBit(dst_tail + idx, src_buffer->GetCompactBit(from + idx));
     ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetData`

```
        size_t byte_count = (count + 7) / 8; // copy to tail
        std::memcpy(dst_buffer->GetDataMut() + dst_byte_offset, src_buffer->GetData() + s...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetDataMut`

```
        size_t byte_count = (count + 7) / 8; // copy to tail
        std::memcpy(dst_buffer->GetDataMut() + dst_byte_offset, src_buffer->GetData() + s...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetMultiVector`

```
    static std::pair<std::span<const char>, size_t>
    GetMultiVector(const MultiVectorT &multi_vec, const VectorBuffer *buffer, const EmbeddingInfo ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetMultiVectorRaw`

```

    std::pair<std::span<const char>, size_t> GetMultiVectorRaw(size_t idx) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetRawPtr`

```

    char *GetRawPtr(size_t index);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetReaderValue`

```

    friend void GetReaderValue(const IteratorType &left, const char *&dst, size_t &dst_len) {
        std::span<const char> left_v = left.col_->GetVa...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetSizeInBytes`

```
    // Estimated serialized size in bytes
    i32 GetSizeInBytes() const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetSparseRaw`

```

    std::tuple<std::span<const char>, std::span<const char>, size_t> GetSparseRaw(size_t index) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetTensor`

```

    static std::pair<std::span<const char>, size_t> GetTensor(const TensorT &tensor, const VectorBuffer *buffer, const EmbeddingInfo *embedding_info)...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetTensorArray`

```

    static std::vector<TensorT> GetTensorArrayMeta(const TensorArrayT &src_tensor_array, const VectorBuffer *src_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetTensorArrayMeta`

```

    static std::vector<TensorT> GetTensorArrayMeta(const TensorArrayT &src_tensor_array, const VectorBuffer *src_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetTensorArrayRaw`

```

    std::vector<std::pair<std::span<const char>, size_t>> GetTensorArrayRaw(size_t idx) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetTensorRaw`

```

    std::pair<std::span<const char>, size_t> GetTensorRaw(size_t idx) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetValue`

```
    // Directly uses data_ptr in vectorized computation.
    Value GetValueByIndex(size_t index) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetValueByIndex`

```
    // Directly uses data_ptr in vectorized computation.
    Value GetValueByIndex(size_t index) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetVarchar`

```

    std::span<const char> GetVarcharInner(const VarcharT &varchar) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetVarcharInner`

```

    std::span<const char> GetVarcharInner(const VarcharT &varchar) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `GetVectorBufferType`

```

    static VectorBufferType GetVectorBufferType(const DataType &data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `get`

```

    void SetArrayValue(ArrayT &target, const Value &value);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `global_resource_usage`

```
import logical_type;
import global_resource_usage;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `greater`

```
        } else if (res > 0) {
            return std::strong_ordering::greater;
        }
```

[↑ Back to docs](column_vector_cppm_docs.md)


## H

### `HugeIntT`

```
                               BigIntT,
                               HugeIntT,
                               Float16T,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `has`

```
    kFlat,          // Stand without any encode
    kConstant,      // All vector has same type and value
    kCompactBit,    // Compact bit encoding
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `have`

```
                    //
                    //    kCollectionFlat, // May have missing
                    //    kCollectionDictionary, // May have mis...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `holding`

```

    // this buffer is holding the data
    std::shared_ptr<VectorBuffer> buffer_{nullptr};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cppm_docs.md)


## I

### `IdxT`

```

    template <typename DataT, typename IdxT>
    void AppendSparse(const std::vector<std::string_view> &ele_str_views, size_t dst_off);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `IndexType`

```
    const auto *sparse_info = static_cast<const SparseInfo *>(data_type_->type_info().get());
    switch (sparse_info->IndexType()) {
        case Emb...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Initialize`

```
private:
    VectorBufferType InitializeHelper(ColumnVectorType vector_type, size_t capacity);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `InitializeHelper`

```
private:
    VectorBufferType InitializeHelper(ColumnVectorType vector_type, size_t capacity);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `IntegerT`

```
        case EmbeddingDataType::kElemInt32: {
            AppendSparse<T, IntegerT>(ele_str_views, dst_off);
            break;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `IntervalT`

```
                               TimestampT,
                               IntervalT,
                               RowID,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `InvalidDataType`

```
            if (index < 0) {
                RecoverableError(Status::InvalidDataType());
            }
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `IsAnyOf`

```
export template <typename T, typename... U>
concept IsAnyOf = (std::same_as<T, U> || ...);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Iterator`

```

// Return Iterator for POD ColumnVector
// Now only support reading values from ColumnVector
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `IteratorType`

```
class ColumnVectorPtrAndIdx<BooleanT> {
    using IteratorType = ColumnVectorPtrAndIdx<BooleanT>;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `i32`

```
    // Estimated serialized size in bytes
    i32 GetSizeInBytes() const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `idx`

```

    void Initialize(ColumnVectorType vector_type, const ColumnVector &other, size_t start_idx, size_t end_idx);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `idx_`

```
    auto &SetIndex(u32 index) {
        idx_ = index;
        return *this;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `import`

```

import :vector_buffer;
import :roaring_bitmap;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `index`

```

    std::atomic<size_t> tail_index_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `index_end`

```
            std::sort(tmp_index.get(), tmp_index.get() + nnz);
            auto *index_end = std::unique(tmp_index.get(), tmp_index.get() + nnz);
    ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `index_value_pairs`

```
            tmp_data = std::make_unique_for_overwrite<DataT[]>(nnz);
            std::vector<std::pair<IdxT, DataT>> index_value_pairs(nnz);
         ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `index_vec`

```
    size_t total_element_count = ele_str_views.size();
    std::vector<IdxT> index_vec;
    index_vec.reserve(total_element_count);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `indicate`

```

    // A bitmap to indicate the null information
    // true: row is not null
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `infinity`

```

export module infinity_core:column_vector;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:column_vector;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :var_buffer;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `information`

```

    // A bitmap to indicate the null information
    // true: row is not null
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `initial`

```
    // false: row is null
    // initial state: all true
    std::shared_ptr<Bitmask> nulls_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `initialization`

```

    // Construct a column vector without initialization;
    explicit ColumnVector(std::shared_ptr<DataType> data_type);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `initialized`

```

    bool initialized{false};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `inline`

```
    template <typename DataT>
    inline void CopyFrom(const VectorBuffer *__restrict src_buf, VectorBuffer *__restrict dst_buf, size_t count, const S...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `input`

```

    void Initialize(const ColumnVector &other, const Selection &input_select);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `input_select`

```

    void Initialize(const ColumnVector &other, const Selection &input_select);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `int`

```

import internal_types;
import data_type;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `is_same_v`

```
    index_vec.reserve(total_element_count);
    if constexpr (std::is_same_v<DataT, BooleanT>) {
        for (u32 i = 0; i < total_element_count; ++i)...
```

[↑ Back to docs](column_vector_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `keep`

```

    // used in BatchInvertTask::BatchInvertTask, keep ObjectCount correct
    ColumnVector(const ColumnVector &right);
```

[↑ Back to docs](column_vector_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `left`

```
    // Don't return reference
    // keep compatibility with "Run(TA left, TB right, TC &result)"
    FlatType operator[](u32 index) { return data_ptr...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `left_data`

```

    static std::strong_ordering CompareCharArray(const char *left_data, u32 left_len, const char *right_data, u32 right_len) {
        int res = std:...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `left_len`

```

    static std::strong_ordering CompareCharArray(const char *left_data, u32 left_len, const char *right_data, u32 right_len) {
        int res = std:...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `left_v`

```
    friend std::strong_ordering ThreeWayCompareReaderValue(const IteratorType &left, const IteratorType &right) {
        bool left_value = left.GetVa...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `left_value`

```
    friend std::strong_ordering ThreeWayCompareReaderValue(const IteratorType &left, const IteratorType &right) {
        bool left_value = left.GetVa...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `length`

```
                    //    kDictionary, // There is a dictionary zone
                    //    kRLE, // Run length encoding
                    //    ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `lhs`

```
            }
            std::sort(index_value_pairs.begin(), index_value_pairs.end(), [](const auto &lhs, const auto &rhs) { return lhs.first < rhs....
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `like`

```
// Now only support reading values from ColumnVector
// used in cases like "where x > y" ( (int > int) -> bool )
template <PODValueType FlatType>
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `load`

```

    [[nodiscard]] inline size_t Size() const { return tail_index_.load(); }
};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `logical_type`

```
import constant_expr;
import logical_type;
import global_resource_usage;
```

[↑ Back to docs](column_vector_cppm_docs.md)


## M

### `Make`

```
public:
    static std::shared_ptr<ColumnVector> Make(std::shared_ptr<DataType> data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `May`

```
                    //
                    //    kCollectionFlat, // May have missing
                    //    kCollectionDictionary, // May have mis...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `MultiVectorT`

```
    static void
    SetMultiVector(MultiVectorT &dest_multi_vec, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `make_unique`

```
    size_t total_element_count = ele_str_views.size();
    auto tmp_data = std::make_unique_for_overwrite<char[]>(total_element_count * sizeof(T));
  ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `make_unique_for_overwrite`

```
    size_t total_element_count = ele_str_views.size();
    auto tmp_data = std::make_unique_for_overwrite<char[]>(total_element_count * sizeof(T));
  ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `maxbytes`

```
    // Read from a serialized version
    static std::shared_ptr<ColumnVector> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `memcpy`

```
        size_t byte_count = (count + 7) / 8; // copy to tail
        std::memcpy(dst_buffer->GetDataMut() + dst_byte_offset, src_buffer->GetData() + s...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `min`

```
    static std::strong_ordering CompareCharArray(const char *left_data, u32 left_len, const char *right_data, u32 right_len) {
        int res = std::...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `missing`

```
                    //
                    //    kCollectionFlat, // May have missing
                    //    kCollectionDictionary, // May have mis...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `module`

```

export module infinity_core:column_vector;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `move`

```
    }
    return {std::move(tmp_data), total_element_count * sizeof(T)};
}
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `multi_vec`

```
    static void
    SetMultiVector(MultiVectorT &dest_multi_vec, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding...
```

[↑ Back to docs](column_vector_cppm_docs.md)


## N

### `Now`

```
// Return Iterator for POD ColumnVector
// Now only support reading values from ColumnVector
// used in cases like "where x > y" ( (int > int) -> bool...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `new`

```
    // Return the <index> of the vector
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `nnz`

```
    template <typename DataT, typename IdxT>
    void AppendSparseInner(size_t nnz, const DataT *data, const IdxT *index, SparseT &sparse);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `nnz_`

```
void ColumnVector::AppendSparseInner(size_t nnz, const DataT *data, const IdxT *index, SparseT &target_sparse) {
    target_sparse.nnz_ = nnz;
    if ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `nodiscard`

```
public:
    [[nodiscard]] const inline ColumnVectorType &vector_type() const { return vector_type_; }

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `noexcept`

```
    // used in BlockColumnIter, keep ObjectCount correct
    ColumnVector(ColumnVector &&right) noexcept;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `null`

```
    // this buffer is holding the data
    std::shared_ptr<VectorBuffer> buffer_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `nullptr`

```
    // this buffer is holding the data
    std::shared_ptr<VectorBuffer> buffer_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `nulls_ptr_`

```
    // initial state: all true
    std::shared_ptr<Bitmask> nulls_ptr_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)


## O

### `ObjectCount`

```

    // used in BatchInvertTask::BatchInvertTask, keep ObjectCount correct
    ColumnVector(const ColumnVector &right);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Only`

```
    kReadWrite,
    kReadOnly,
};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `object`

```
    // Return the <index> of the vector
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `offset`

```

    bool AppendUnnestArray(const ColumnVector &other, size_t offset, size_t &array_offset);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `only`

```
// Return Iterator for POD ColumnVector
// Now only support reading values from ColumnVector
// used in cases like "where x > y" ( (int > int) -> bool...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `operator`

```

    ColumnVector &operator=(ColumnVector &&right) noexcept;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `other`

```

    void AppendWith(const ColumnVector &other);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `outline_buffer_obj`

```
    void Initialize(BufferObj *buffer_obj,
                    BufferObj *outline_buffer_obj,
                    size_t current_row_count,
```

[↑ Back to docs](column_vector_cppm_docs.md)


## P

### `POD`

```
export template <typename ValueType>
concept PODValueType = IsAnyOf<ValueType,
                               TinyIntT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `PODValueType`

```
export template <typename ValueType>
concept PODValueType = IsAnyOf<ValueType,
                               TinyIntT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Ptr`

```

    void AppendByPtr(const char *value_ptr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `pair`

```

    static std::pair<std::span<const char>, size_t>
    GetMultiVector(const MultiVectorT &multi_vec, const VectorBuffer *buffer, const EmbeddingInfo...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `parameter`

```

    // input parameter:
    // from - start RowID
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `pointer`

```

    // Only a pointer to the real data in vector buffer
    char *data_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `private`

```

private:
    ColumnVectorType vector_type_{ColumnVectorType::kInvalid};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ptr`

```
public:
    static std::shared_ptr<ColumnVector> Make(std::shared_ptr<DataType> data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `public`

```
export struct ColumnVector {
public:
    static std::shared_ptr<ColumnVector> Make(std::shared_ptr<DataType> data_type);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `push_back`

```
            }
            index_vec.push_back(index);
        }
```

[↑ Back to docs](column_vector_cppm_docs.md)


## R

### `Read`

```
export enum class ColumnVectorMode : i8 {
    kReadWrite,
    kReadOnly,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ReadAdv`

```
    // Read from a serialized version
    static std::shared_ptr<ColumnVector> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `RecoverableError`

```
            if (index < 0) {
                RecoverableError(Status::InvalidDataType());
            }
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Reset`

```

    void Reset();

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Return`

```

    // Return the <index> of the vector
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `RowID`

```
    // input parameter:
    // from - start RowID
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Run`

```
                    //    kDictionary, // There is a dictionary zone
                    //    kRLE, // Run length encoding
                    //    ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `range`

```

// BooleanColumnWriter does not check null, range and type.
export using BooleanColumnWriter = ColumnVectorPtrAndIdx<BooleanT>;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `raw_data_ptr`

```

    void AppendSparseRaw(const char *raw_data_ptr, const char *raw_index_ptr, size_t nnz, size_t dst_off);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `raw_index_ptr`

```

    void AppendSparseRaw(const char *raw_data_ptr, const char *raw_index_ptr, size_t nnz, size_t dst_off);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `raw_ptr`

```
    // Used by Append by Ptr
    void SetByRawPtr(size_t index, const char *raw_ptr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `reading`

```
// Return Iterator for POD ColumnVector
// Now only support reading values from ColumnVector
// used in cases like "where x > y" ( (int > int) -> bool...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `real`

```

    // Only a pointer to the real data in vector buffer
    char *data_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `reference`

```
    explicit ColumnVectorPtrAndIdx(const std::shared_ptr<ColumnVector> &col) : data_ptr_(reinterpret_cast<const FlatType *>(col->data())) {}
    // Do...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `reinterpret_cast`

```
    void AppendSparseInner(size_t nnz, const DataT *data, const IdxT *index, size_t dst_off) {
        auto &sparse = reinterpret_cast<SparseT *>(data...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `result`

```
    // Don't return reference
    // keep compatibility with "Run(TA left, TB right, TC &result)"
    FlatType operator[](u32 index) { return data_ptr...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `results`

```
// Return Iterator for BooleanT ColumnVector
// Now support writing BooleanT results to ColumnVector and comparing BooleanT values
// used in cases li...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `return`

```
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows actually
    size_t Append...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `rhs`

```
            }
            std::sort(index_value_pairs.begin(), index_value_pairs.end(), [](const auto &lhs, const auto &rhs) { return lhs.first < rhs....
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `right_data`

```

    static std::strong_ordering CompareCharArray(const char *left_data, u32 left_len, const char *right_data, u32 right_len) {
        int res = std:...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `right_len`

```

    static std::strong_ordering CompareCharArray(const char *left_data, u32 left_len, const char *right_data, u32 right_len) {
        int res = std:...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `right_v`

```
        bool left_value = left.GetValue();
        bool right_value = right.GetValue();
        return left_value <=> right_value;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `right_value`

```
        bool left_value = left.GetValue();
        bool right_value = right.GetValue();
        return left_value <=> right_value;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `roaring_bitmap`

```
import :vector_buffer;
import :roaring_bitmap;
import :selection;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `row`

```
    // A bitmap to indicate the null information
    // true: row is not null
    // false: row is null
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `row_id`

```
    for (size_t idx = 0; idx < count; ++idx) {
        size_t row_id = input_select[idx];
        ((DataT *)(dst))[idx] = ((const DataT *)(src))[row_i...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `row_index`

```

    std::string ToString(size_t row_index) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `rows`

```
    // from - start RowID
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows ...
```

[↑ Back to docs](column_vector_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Selection`

```

    void Initialize(const ColumnVector &other, const Selection &input_select);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Set`

```

    void SetVectorType(ColumnVectorType vector_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetArrayValue`

```

    void SetArrayValue(ArrayT &target, const Value &value);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetArrayValueRecursively`

```

    void SetArrayValueRecursively(const Value &value, char *dst_ptr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetByRawPtr`

```
    // Used by Append by Ptr
    void SetByRawPtr(size_t index, const char *raw_ptr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetCompactBit`

```
        for (size_t idx = 0; idx < count; ++idx) {
            dst_buffer->SetCompactBit(dst_tail + idx, src_buffer->GetCompactBit(from + idx));
     ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetIndex`

```
    explicit ColumnVectorPtrAndIdx(const std::shared_ptr<ColumnVector> &col) : buffer_(col->buffer_.get()) {}
    auto &SetIndex(u32 index) {
        ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetMultiVector`

```
    static void
    SetMultiVector(MultiVectorT &dest_multi_vec, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetReaderValue`

```

    friend void SetReaderValue(IteratorType &left, const char *dst, int dst_len) {
        std::span<const char> span(dst, dst_len);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetTensor`

```

    static void SetTensor(TensorT &dest_tensor, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding_info);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetTensorArray`

```

    static void SetTensorArrayMeta(TensorArrayT &dest_tensor_array, VectorBuffer *dest_buffer, std::span<const TensorT> tensors);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetTensorArrayMeta`

```

    static void SetTensorArrayMeta(TensorArrayT &dest_tensor_array, VectorBuffer *dest_buffer, std::span<const TensorT> tensors);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetToCatalog`

```

    void SetToCatalog(BufferObj *buffer_obj, BufferObj *outline_buffer_obj, ColumnVectorMode vector_tipe);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetValue`

```
    // Set the <index> element of the vector to the specified value.
    void SetValueByIndex(size_t index, const Value &value);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetValueByIndex`

```
    // Set the <index> element of the vector to the specified value.
    void SetValueByIndex(size_t index, const Value &value);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SetVectorType`

```

    void SetVectorType(ColumnVectorType vector_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ShallowCopy`

```

    void ShallowCopy(const ColumnVector &other);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Since`

```
    // Return the <index> of the vector
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Size`

```
    // Estimated serialized size in bytes
    i32 GetSizeInBytes() const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SmallIntT`

```
        case EmbeddingDataType::kElemInt16: {
            AppendSparse<T, SmallIntT>(ele_str_views, dst_off);
            break;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SparseInfo`

```
void ColumnVector::AppendSparse(const std::vector<std::string_view> &ele_str_views, size_t dst_off) {
    const auto *sparse_info = static_cast<const ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SparseStoreType`

```
    auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
    if (sparse_info->StoreType() == SparseStoreType::kSorted) {
    ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SparseT`

```
    template <typename DataT, typename IdxT>
    void AppendSparseInner(size_t nnz, const DataT *data, const IdxT *index, SparseT &sparse);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `SparseVecRef`

```
        }
        SparseVecRef<DataT, IdxT> sparse_vec_ref(nnz, index, nullptr);
        target_sparse.file_offset_ = buffer_->AppendSparse(sparse_vec...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Stand`

```
    kInvalid,
    kFlat,          // Stand without any encode
    kConstant,      // All vector has same type and value
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Status`

```
            if (index < 0) {
                RecoverableError(Status::InvalidDataType());
            }
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `StoreType`

```
    auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
    if (sparse_info->StoreType() == SparseStoreType::kSorted) {
    ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `StrToTensor`

```
template <typename T>
std::pair<std::unique_ptr<char[]>, size_t> StrToTensor(const std::vector<std::string_view> &ele_str_views, const EmbeddingInfo *...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `StringToSparseValue`

```
        for (u32 i = 0; i < total_element_count; ++i) {
            auto [index, value] = DataType::StringToSparseValue<DataT, IdxT>(ele_str_views[i])...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `StringToValue`

```
    for (size_t i = 0; auto &ele_str_view : ele_str_views) {
        T value = DataType::StringToValue<T>(ele_str_view);
        ((T *)(data_ptr_ + ds...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `same`

```
    kFlat,          // Stand without any encode
    kConstant,      // All vector has same type and value
    kCompactBit,    // Compact bit encoding
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `same_as`

```
export template <typename T, typename... U>
concept IsAnyOf = (std::same_as<T, U> || ...);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `second`

```
                tmp_index[i] = index_value_pairs[i].first;
                tmp_data[i] = index_value_pairs[i].second;
            }
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `selection`

```
import :roaring_bitmap;
import :selection;
import :default_values;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `serialized`

```

    // Estimated serialized size in bytes
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `shall`

```
    // from - start RowID
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<ColumnVector> Make(std::shared_ptr<DataType> data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `shouldn`

```
    // Return the <index> of the vector
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `size`

```
public:
    size_t data_type_size_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `size_t`

```
public:
    size_t data_type_size_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `sizeof`

```
    size_t total_element_count = ele_str_views.size();
    auto tmp_data = std::make_unique_for_overwrite<char[]>(total_element_count * sizeof(T));
  ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `sort`

```
    }
    bool to_sort = true;
    auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `source`

```
import logical_type;
import global_resource_usage;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `source_end_idx`

```

    size_t source_end_idx = source_start_idx + count;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `source_start_idx`

```
    inline void
    CopyFrom(const VectorBuffer *__restrict src_buf, VectorBuffer *__restrict dst_buf, size_t source_start_idx, size_t dest_start_idx,...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `span`

```
    static void
    SetMultiVector(MultiVectorT &dest_multi_vec, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `sparse`

```
import :var_buffer;
import :sparse_util;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import array_info;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `sparse_util`

```
import :var_buffer;
import :sparse_util;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `sparse_vec_ref`

```
        }
        SparseVecRef<DataT, IdxT> sparse_vec_ref(nnz, index, nullptr);
        target_sparse.file_offset_ = buffer_->AppendSparse(sparse_vec...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `specified`

```

    // Set the <index> element of the vector to the specified value.
    void SetValueByIndex(size_t index, const Value &value);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src`

```

    static std::vector<TensorT> GetTensorArrayMeta(const TensorArrayT &src_tensor_array, const VectorBuffer *src_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_array`

```

    static std::pair<std::span<const char>, size_t> GetArray(const ArrayT &src_array, const VectorBuffer *src_buffer, const ArrayInfo *array_info);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_buf`

```

    static std::vector<TensorT> GetTensorArrayMeta(const TensorArrayT &src_tensor_array, const VectorBuffer *src_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_buffer`

```

    static std::vector<TensorT> GetTensorArrayMeta(const TensorArrayT &src_tensor_array, const VectorBuffer *src_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_byte_offset`

```
        size_t dst_byte_offset = dst_tail / 8;
        size_t src_byte_offset = from / 8;
        size_t byte_count = (count + 7) / 8; // copy to tail
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_idx`

```

    void CopyRow(const ColumnVector &other, size_t dst_idx, size_t src_idx);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_multivector`

```
    for (size_t idx = source_start_idx; idx < source_end_idx; ++idx) {
        const MultiVectorT &src_multivector = ((const MultiVectorT *)src)[idx];...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_ptr`

```
void ColumnVector::CopyValue(ColumnVector &dst, const ColumnVector &src, size_t from, size_t count) {
    auto *src_ptr = (T *)(src.data_ptr_);
    T ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_ref`

```

void CopyVarchar(VarcharT &dst_ref, VectorBuffer *dst_vec_buffer, const VarcharT &src_ref, const VectorBuffer *src_vec_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_sparse`

```
                VectorBuffer *dst_vec_buffer,
                const SparseT &src_sparse,
                const VectorBuffer *src_vec_buffer,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_tensor`

```

    static std::vector<TensorT> GetTensorArrayMeta(const TensorArrayT &src_tensor_array, const VectorBuffer *src_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_tensor_array`

```

    static std::vector<TensorT> GetTensorArrayMeta(const TensorArrayT &src_tensor_array, const VectorBuffer *src_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `src_vec_buffer`

```

void CopyVarchar(VarcharT &dst_ref, VectorBuffer *dst_vec_buffer, const VarcharT &src_ref, const VectorBuffer *src_vec_buffer);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `start`

```

    void Initialize(ColumnVectorType vector_type, const ColumnVector &other, size_t start_idx, size_t end_idx);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `start_idx`

```

    void Initialize(ColumnVectorType vector_type, const ColumnVector &other, size_t start_idx, size_t end_idx);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `start_row`

```

    void AppendWith(const ColumnVector &other, size_t start_row, size_t count);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `state`

```
    // false: row is null
    // initial state: all true
    std::shared_ptr<Bitmask> nulls_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `static`

```
public:
    static std::shared_ptr<ColumnVector> Make(std::shared_ptr<DataType> data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `static_assert`

```
class ColumnVectorPtrAndIdx {
    static_assert(false, "Unsupported type");
};
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `static_cast`

```
void ColumnVector::AppendSparse(const std::vector<std::string_view> &ele_str_views, size_t dst_off) {
    const auto *sparse_info = static_cast<const ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `status`

```
import :value;
import :status;
import :infinity_exception;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `string`

```

    std::string ToString() const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `string_view`

```

    void AppendByStringView(std::string_view sv);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `strncmp`

```
        std::span<const char> right_v = right.col_->GetVarchar(right.idx_);
        return left_v.size() == right_v.size() && std::strncmp(left_v.data...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `strong_ordering`

```
    // Does not check type.
    friend std::strong_ordering ThreeWayCompareReaderValue(const IteratorType &left, const IteratorType &right) {
        ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `struct`

```
// Basic unit of column data vector
export struct ColumnVector {
public:
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `support`

```
        default: {
            UnrecoverableError("Unsupported sparse index type.");
        }
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `switch`

```
    const auto *sparse_info = static_cast<const SparseInfo *>(data_type_->type_info().get());
    switch (sparse_info->IndexType()) {
        case Emb...
```

[↑ Back to docs](column_vector_cppm_docs.md)


## T

### `TensorArrayT`

```

    static void SetTensorArrayMeta(TensorArrayT &dest_tensor_array, VectorBuffer *dest_buffer, std::span<const TensorT> tensors);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `TensorT`

```

    static void SetTensor(TensorT &dest_tensor, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding_info);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `There`

```
    kCompactBit,    // Compact bit encoding
                    //    kDictionary, // There is a dictionary zone
                    //    kRLE, // Ru...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `These`

```
    // from - start RowID
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ThreeWayCompareReaderValue`

```
    // Does not check type.
    friend std::strong_ordering ThreeWayCompareReaderValue(const IteratorType &left, const IteratorType &right) {
        ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `TimeT`

```
                               DateT,
                               TimeT,
                               DateTimeT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `TimestampT`

```
                               DateTimeT,
                               TimestampT,
                               IntervalT,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `TinyIntT`

```
        case EmbeddingDataType::kElemInt8: {
            AppendSparse<T, TinyIntT>(ele_str_views, dst_off);
            break;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ToString`

```

    std::string ToString() const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `tail`

```

    std::atomic<size_t> tail_index_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `tail_index_`

```

    std::atomic<size_t> tail_index_{0};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `target`

```

    void SetArrayValue(ArrayT &target, const Value &value);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `target_multivector`

```
void ColumnVector::AppendMultiVector(const std::vector<std::string_view> &ele_str_views, size_t dst_off, const EmbeddingInfo *embedding_info) {
    Mu...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `target_sparse`

```
template <typename DataT, typename IdxT>
void ColumnVector::AppendSparseInner(size_t nnz, const DataT *data, const IdxT *index, SparseT &target_sparse...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `target_tensor`

```
void ColumnVector::AppendTensor(const std::vector<std::string_view> &ele_str_views, size_t dst_off, const EmbeddingInfo *embedding_info) {
    TensorT...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `target_tensor_array`

```
                                     const EmbeddingInfo *embedding_info) {
    TensorArrayT &target_tensor_array = reinterpret_cast<TensorArrayT *>(d...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `template`

```

    template <typename T>
    static void CopyValue(ColumnVector &dst, const ColumnVector &src, size_t from, size_t count);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `tensor`

```

    static void SetTensor(TensorT &dest_tensor, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding_info);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `tensor_spans`

```
    std::vector<std::unique_ptr<char[]>> tensors(total_tensor_count);
    std::vector<std::span<const char>> tensor_spans(total_tensor_count);
    for...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `tensors`

```

    static void SetTensorArrayMeta(TensorArrayT &dest_tensor_array, VectorBuffer *dest_buffer, std::span<const TensorT> tensors);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `tmp_data`

```
    size_t total_element_count = ele_str_views.size();
    auto tmp_data = std::make_unique_for_overwrite<char[]>(total_element_count * sizeof(T));
  ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `tmp_index`

```
        }
        std::unique_ptr<IdxT[]> tmp_index;
        if (to_sort) {
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `to_sort`

```
    }
    bool to_sort = true;
    auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `total`

```
    // from - start RowID
    // count - total row count to be copied. These rows shall be in the same BlockEntry.
    // return value: appended rows ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `total_element_count`

```
std::pair<std::unique_ptr<char[]>, size_t> StrToTensor(const std::vector<std::string_view> &ele_str_views, const EmbeddingInfo *embedding_info) {
    ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `total_tensor_count`

```
    TensorArrayT &target_tensor_array = reinterpret_cast<TensorArrayT *>(data_ptr_)[dst_off];
    size_t total_tensor_count = ele_str_views.size();
  ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `true`

```
    // A bitmap to indicate the null information
    // true: row is not null
    // false: row is null
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `tuple`

```

    std::tuple<std::span<const char>, std::span<const char>, size_t> GetSparseRaw(size_t index) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `type`

```

import internal_types;
import data_type;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `type_info`

```
void ColumnVector::AppendSparse(const std::vector<std::string_view> &ele_str_views, size_t dst_off) {
    const auto *sparse_info = static_cast<const ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `typename`

```

    template <typename T>
    static void CopyValue(ColumnVector &dst, const ColumnVector &src, size_t from, size_t count);
```

[↑ Back to docs](column_vector_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Unsupported sparse index type.");
        }
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError("Unsupported sparse index type.");
        }
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Used`

```
private:
    // Used by Append by Ptr
    void SetByRawPtr(size_t index, const char *raw_ptr);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `UuidT`

```
                               RowID,
                               UuidT,
                               VarcharT>;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `u32`

```
    if constexpr (std::is_same_v<DataT, BooleanT>) {
        for (u32 i = 0; i < total_element_count; ++i) {
            auto index = DataType::String...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `u8`

```
    const auto bit_bytes = (ele_str_views.size() + 7) / 8;
    auto data_ptr = reinterpret_cast<u8 *>(data_ptr_ + dst_off);
    std::fill_n(data_ptr, ...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `unique`

```
template <typename T>
std::pair<std::unique_ptr<char[]>, size_t> StrToTensor(const std::vector<std::string_view> &ele_str_views, const EmbeddingInfo *...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `unique_ptr`

```
template <typename T>
std::pair<std::unique_ptr<char[]>, size_t> StrToTensor(const std::vector<std::string_view> &ele_str_views, const EmbeddingInfo *...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `unit`

```

// Basic unit of column data vector
export struct ColumnVector {
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `used`

```

    // used in BatchInvertTask::BatchInvertTask, keep ObjectCount correct
    ColumnVector(const ColumnVector &right);
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `uses`

```
    // Since it will construct a new Value object, this function shouldn't be used in vectorized computation.
    // Directly uses data_ptr in vectori...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `using`

```
class ColumnVectorPtrAndIdx<BooleanT> {
    using IteratorType = ColumnVectorPtrAndIdx<BooleanT>;

```

[↑ Back to docs](column_vector_cppm_docs.md)


## V

### `Value`

```

    void AppendValue(const Value &value);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `ValueType`

```

export template <typename ValueType>
concept PODValueType = IsAnyOf<ValueType,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Varchar`

```
public:
    void AppendVarcharInner(std::span<const char> data, VarcharT &varchar);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `VarcharT`

```
public:
    void AppendVarcharInner(std::span<const char> data, VarcharT &varchar);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `VectorBuffer`

```
    // this buffer is holding the data
    std::shared_ptr<VectorBuffer> buffer_{nullptr};

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `VectorBufferType`

```

    static VectorBufferType GetVectorBufferType(const DataType &data_type);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `value`

```
import :selection;
import :default_values;
import :value;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `value_ptr`

```

    void AppendByPtr(const char *value_ptr);

```

[↑ Back to docs](column_vector_cppm_docs.md)

### `values`

```
import :selection;
import :default_values;
import :value;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `var_buffer`

```
import :infinity_exception;
import :var_buffer;
import :sparse_util;
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `varchar`

```
public:
    void AppendVarcharInner(std::span<const char> data, VarcharT &varchar);

```

[↑ Back to docs](column_vector_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `Write`

```
export enum class ColumnVectorMode : i8 {
    kReadWrite,
    kReadOnly,
```

[↑ Back to docs](column_vector_cppm_docs.md)

### `WriteAdv`

```
    // Write to a char buffer
    void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](column_vector_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
