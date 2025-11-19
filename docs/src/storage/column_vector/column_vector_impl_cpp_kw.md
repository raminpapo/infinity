# Keywords Index: column_vector_impl.cpp

**Source:** `src/storage/column_vector/column_vector_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendArrayRaw`

```
            array_val.element_num_ = element_num;
            array_val.file_offset_ = buffer_->AppendArrayRaw(element_dst_ptr.get(), element_num * el...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendByConstantExpr`

```

void ColumnVector::AppendByConstantExpr(const ConstantExpr *const_expr) {
    ExpressionBinder tmp_binder(nullptr);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendByPtr`

```

void ColumnVector::AppendByPtr(const char *value_ptr) {
    if (!initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendByStringView`

```

void ColumnVector::AppendByStringView(std::string_view sv) {
    size_t index = tail_index_.fetch_add(1);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendEmbedding`

```
                case EmbeddingDataType::kElemBit: {
                    AppendEmbedding<BooleanT>(ele_str_views, dst_off);
                    break;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendMultiVector`

```
                case EmbeddingDataType::kElemBit: {
                    AppendMultiVector<BooleanT>(ele_str_views, dst_off, embedding_info);
         ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendSparse`

```
                const auto *sparse_info = static_cast<const SparseInfo *>(data_type.type_info().get());
                sparse.file_offset_ = buffer_-...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendSparseRaw`

```
                const auto *sparse_info = static_cast<const SparseInfo *>(data_type.type_info().get());
                sparse.file_offset_ = buffer_-...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendTensor`

```
                case EmbeddingDataType::kElemBit: {
                    AppendTensor<BooleanT>(ele_str_views, dst_off, embedding_info);
              ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendTensorArray`

```
                case EmbeddingDataType::kElemBit: {
                    AppendTensorArray<BooleanT>(ele_str_views, dst_off, embedding_info);
         ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendTensorArrayMeta`

```
    dest_tensor_array.tensor_num_ = tensors.size();
    dest_tensor_array.file_offset_ = dest_buffer->AppendTensorArrayMeta(tensors);
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendTensorRaw`

```
    dest_multi_vec.embedding_num_ = embedding_num;
    dest_multi_vec.file_offset_ = dest_buffer->AppendTensorRaw(data.data(), data.size());
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendToTensorArray`

```
            for (const auto &[raw_data, embedding_num] : raw_datas) {
                value.AppendToTensorArray(raw_data.data(), raw_data.size());
   ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendUnnestArray`

```

bool ColumnVector::AppendUnnestArray(const ColumnVector &other, size_t offset, size_t &array_offset) {
    if (other.data_type_->type() != LogicalTyp...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendValue`

```

void ColumnVector::AppendValue(const Value &value) {
    if (!initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendVarchar`

```
            VarcharT varchar{};
            AppendVarcharInner(data, varchar);
            std::memcpy(dst_ptr, &varchar, sizeof(VarcharT));
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendVarcharInner`

```
            VarcharT varchar{};
            AppendVarcharInner(data, varchar);
            std::memcpy(dst_ptr, &varchar, sizeof(VarcharT));
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `AppendWith`

```

void ColumnVector::AppendWith(const ColumnVector &other) { return AppendWith(other, 0, other.Size()); }

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Array`

```
        }
        case LogicalType::kArray:
        case LogicalType::kSparse:
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ArrayInfo`

```
        case LogicalType::kArray: {
            const auto *array_info = static_cast<const ArrayInfo *>(data_type.type_info().get());
            cons...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ArrayT`

```
            case LogicalType::kTensorArray: {
                CopyFrom<TensorArrayT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_selec...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Attempt`

```
    if (data_type_->type() == LogicalType::kInvalid) {
        UnrecoverableError("Attempt to initialize column vector to invalid type.");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Attempting`

```
        if (dst_idx != 0) {
            UnrecoverableError("Attempting to access non-zero position of constant vector");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `access`

```
        if (dst_idx != 0) {
            UnrecoverableError("Attempting to access non-zero position of constant vector");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `according`

```

        // Copy data from other column vector to here according to the select
        switch (data_type_->type()) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `after`

```
    } else {
        // Initialize after reset will come to this branch
        buffer_->ResetToInit(vector_buffer_type);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `all`

```
            }
            case LogicalType::kSmallInt: {
                CopyFrom<SmallIntT>(other.buffer_.get(), this->buffer_.get(), tail_index, inp...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `already`

```
    if (initialized) {
        UnrecoverableError("Column vector is already initialized.");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `append`

```
        UnrecoverableError(
            fmt::format("Attempt to append column vector {} to column vector {}", other.data_type_->ToString(), data_type_...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `appended_rows`

```

    size_t appended_rows = row_count;
    size_t tail_index = tail_index_.load();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array`

```
import embedding_info;
import array_info;
import internal_types;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_data`

```
        case LogicalType::kTinyInt: {
            auto *array_data = reinterpret_cast<const TinyIntT *>(raw_data);
            for (size_t i = array_o...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_elements`

```
        case LogicalType::kArray: {
            const auto &array_elements = value.GetArray();
            const auto *array_info = static_cast<const ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_info`

```
import embedding_info;
import array_info;
import internal_types;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_meta`

```
    size_t tensor_num = data.size();
    std::vector<TensorT> tensor_array_meta(tensor_num);
    for (size_t i = 0; i < tensor_num; ++i) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_off`

```

bool ColumnVector::AppendUnnestArray(const ColumnVector &other, size_t offset, size_t &array_offset) {
    if (other.data_type_->type() != LogicalTyp...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_offset`

```

bool ColumnVector::AppendUnnestArray(const ColumnVector &other, size_t offset, size_t &array_offset) {
    if (other.data_type_->type() != LogicalTyp...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_size`

```
    ArrayT &array_val = reinterpret_cast<ArrayT *>(other.data_ptr_)[offset];
    const auto &[span_data, array_size] = other.GetArray(array_val, other...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_val`

```
        case LogicalType::kArray: {
            const auto array_value = GetValueByIndex(row_index);
            return array_value.ToString();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_value`

```
        case LogicalType::kArray: {
            const auto array_value = GetValueByIndex(row_index);
            return array_value.ToString();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `array_values`

```
            const auto elem_size = array_info->ElemSize();
            std::vector<Value> array_values;
            for (size_t i = 0; i < element_num...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `assigned`

```
    if (data_type_->type() == LogicalType::kInvalid) {
        UnrecoverableError("Data type isn't assigned.");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `assume`

```
    }
    // We assume the value_ptr point to the same type data.

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `attempt`

```
    if (tail_index + row_count > capacity_) {
        // attempt to append data rows more than the capacity;
        appended_rows = capacity_ - tail_...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `auto`

```
            }
            auto *embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            EmbeddingT embedding_element...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `available_space`

```
    size_t array_off = array_offset;
    size_t available_space = capacity_ - tail_index_.load();
    array_offset = std::min(array_size, available_sp...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BFloat16T`

```
            case LogicalType::kBFloat16: {
                CopyFrom<BFloat16T>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
  ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BUG1213_1`

```
            case LogicalType::kMixed: {
                // BUG1213_1: with no initialize of `this->buffer`, this will cause a segfault
               ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BaseExpression`

```
        BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *data_type());
        std::shared_ptr<BaseExpression> cast_expr = std::ma...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BatchInvertTask`

```

// used in BatchInvertTask::BatchInvertTask, keep ObjectCount correct
ColumnVector::ColumnVector(const ColumnVector &right)
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BigIntT`

```
            case LogicalType::kBigInt: {
                CopyFrom<BigIntT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
      ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Bitmask`

```
            buffer_ = VectorBuffer::Make(data_type_size_, 1, vector_buffer_type);
            nulls_ptr_ = Bitmask::MakeSharedAllTrue(1);
        } el...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BlockColumnIter`

```

// used in BlockColumnIter, keep ObjectCount correct
ColumnVector::ColumnVector(ColumnVector &&right) noexcept
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BooleanT`

```

    // require BooleanT vector to be initialized with ColumnVectorType::kConstant or ColumnVectorType::kCompactBit
    // if ColumnVectorType::kFlat ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BoundCastFunc`

```
        // try cast
        BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *data_type());
        std::shared_ptr<BaseExpression>...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BoxT`

```
            case LogicalType::kBox: {
                CopyFrom<BoxT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
            ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BufferObj`

```

void ColumnVector::Initialize(BufferObj *buffer_obj,
                              BufferObj *outline_buffer_obj,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `BuildValueExpr`

```
    ExpressionBinder tmp_binder(nullptr);
    auto expr = tmp_binder.BuildValueExpr(*const_expr, nullptr, 0, false);
    auto value_expr = std::dynami...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `But`

```
    // 4. For trivial data type, the VectorBuffer will not be reset.
    // But for non-trivial data type, the heap memory manage need to be reset
   ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `base_dst_ptr`

```
            auto *base_src_ptr = (VarcharT *)(other.data_ptr_);
            VarcharT *base_dst_ptr = &((VarcharT *)(data_ptr_))[tail_index_.load()];
 ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `base_expression`

```
import :status;
import :base_expression;
import :value_expression;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `base_src_ptr`

```
            // Copy string
            auto *base_src_ptr = (VarcharT *)(other.data_ptr_);
            VarcharT *base_dst_ptr = &((VarcharT *)(data_pt...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `begin`

```
            if (i > j) {
                ret.emplace_back(data.begin() + j, data.begin() + i);
            }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `bg_id`

```
    std::vector<std::string_view> ret;
    size_t bg_id = 0;
    while (true) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `bool`

```
    if (data_type_->type() == LogicalType::kBoolean) {
        // special case for boolean
        return Value::MakeBool(buffer_->GetCompactBit(index...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `boolean`

```
    if (data_type_->type() == LogicalType::kBoolean) {
        // special case for boolean
        return Value::MakeBool(buffer_->GetCompactBit(index...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `bound_cast_func`

```
import :cast_function;
import :bound_cast_func;
import :cast_expression;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `branch`

```
    } else {
        // Initialize after reset will come to this branch
        buffer_->ResetToInit(vector_buffer_type);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `break`

```
            vector_buffer_type = VectorBufferType::kCompactBit;
            break;
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `buffer`

```
import :roaring_bitmap;
import :vector_buffer;
import :logger;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `buffer_`

```
import :value;
import :buffer_manager;
import :status;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `buffer_manager`

```
import :value;
import :buffer_manager;
import :status;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `buffer_obj`

```

void ColumnVector::Initialize(BufferObj *buffer_obj,
                              BufferObj *outline_buffer_obj,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `byte_size`

```
    if (vector_type_ == ColumnVectorType::kCompactBit) {
        size_t byte_size = (this->tail_index_.load() + 7) / 8;
        std::memcpy(ptr, this-...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Cannot`

```
        case LogicalType::kVarchar: {
            UnrecoverableError("Cannot SetByRawPtr to Varchar.");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Capacity`

```

    // 6. Capacity is set to zero
    capacity_ = 0;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CastExpression`

```
        BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *data_type());
        std::shared_ptr<BaseExpression> cast_expr = std::ma...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CastFunction`

```
        // try cast
        BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *data_type());
        std::shared_ptr<BaseExpression>...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Check`

```

    // TODO: Check if the value type is same as column vector type
    // TODO: if not, try to cast
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CircleT`

```
            case LogicalType::kCircle: {
                CopyFrom<CircleT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
      ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Column`

```

std::shared_ptr<ColumnVector> ColumnVector::Make(std::shared_ptr<DataType> data_type) { return std::make_shared<ColumnVector>(std::move(data_type)); ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ColumnVector`

```

std::shared_ptr<ColumnVector> ColumnVector::Make(std::shared_ptr<DataType> data_type) { return std::make_shared<ColumnVector>(std::move(data_type)); ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ColumnVectorMode`

```
                              size_t current_row_count,
                              ColumnVectorMode vector_tipe,
                              Colu...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ColumnVectorType`

```

ColumnVector::ColumnVector() : vector_type_(ColumnVectorType::kInvalid) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CompactBitIsSame`

```
        return other.data_type_->type() == LogicalType::kBoolean &&
               VectorBuffer::CompactBitIsSame(this->buffer_, this->tail_index_.loa...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Constant`

```
    }
    if (vector_type_ == ColumnVectorType::kConstant) {
        if (tail_index_.load() >= 1) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ConstantExpr`

```

void ColumnVector::AppendByConstantExpr(const ConstantExpr *const_expr) {
    ExpressionBinder tmp_binder(nullptr);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Construct`

```

// Construct a column vector without initialization;
ColumnVector::ColumnVector(std::shared_ptr<DataType> data_type) : vector_type_(ColumnVectorType:...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyArray`

```
                ArrayT &dst_array = base_dst_ptr[idx];
                CopyArray(dst_array, buffer_.get(), src_array, other.buffer_.get(), array_info)...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyFrom`

```
            case LogicalType::kBoolean: {
                CopyFrom<BooleanT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyMultiVector`

```
                MultiVectorT &dst_ref = base_dst_ptr[idx];
                CopyMultiVector(dst_ref, buffer_.get(), src_ref, other.buffer_.get(), embed...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyRow`

```
            return;
        CopyRow(other, 0, 0);
    } else {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyRowFrom`

```
        case LogicalType::kBoolean: {
            CopyRowFrom<BooleanT>(other.buffer_.get(), src_idx, this->buffer_.get(), dst_idx);
            break...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopySparse`

```
                SparseT &dst_sparse = base_dst_ptr[idx];
                CopySparse(dst_sparse, buffer_.get(), src_sparse, other.buffer_.get(), sparse...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyTensor`

```
                TensorT &dst_ref = base_dst_ptr[idx];
                CopyTensor(dst_ref, buffer_.get(), src_ref, other.buffer_.get(), embedding_info)...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyTensorArray`

```
                TensorArrayT &dst_ref = base_dst_ptr[idx];
                CopyTensorArray(dst_ref, buffer_.get(), src_ref, other.buffer_.get(), embed...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyValue`

```
        case LogicalType::kBoolean: {
            CopyValue<BooleanT>(*this, other, from, count);
            break;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyVarBufferType`

```
template <typename T>
void CopyVarBufferType(T &dst_ref, VectorBuffer *dst_vec_buffer, const T &src_ref, const VectorBuffer *src_vec_buffer, const Typ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CopyVarchar`

```
                VarcharT &dst_ref = base_dst_ptr[idx];
                CopyVarchar(dst_ref, buffer_.get(), src_ref, other.buffer_.get());
            ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `CreateState`

```
        std::shared_ptr<BaseExpression> cast_expr = std::make_shared<CastExpression>(cast, expr, *data_type());
        std::shared_ptr<ExpressionStat...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Current`

```
    if (data_type_->type() == LogicalType::kMixed) {
        // Current solution:
        // std::tuple/Array/Long std::string will use heap memory wh...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `cannot`

```
    if (vector_type_ == ColumnVectorType::kConstant) {
        UnrecoverableError("Constant column vector cannot be set to catalog.");
    } else {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `capacity`

```
    : data_type_size_(right.data_type_size_), buffer_(right.buffer_), nulls_ptr_(right.nulls_ptr_), initialized(right.initialized),
      vector_type_...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `capacity_`

```
    : data_type_size_(right.data_type_size_), buffer_(right.buffer_), nulls_ptr_(right.nulls_ptr_), initialized(right.initialized),
      vector_type_...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `case`

```
    switch (data_type.type()) {
            //        case LogicalType::kBlob:
            //        case LogicalType::kBitmap:
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `cast`

```
import :expression_binder;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `cast_expr`

```
import :bound_cast_func;
import :cast_expression;
import :expression_evaluator;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `cast_expression`

```
import :bound_cast_func;
import :cast_expression;
import :expression_evaluator;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `cast_function`

```
import :expression_binder;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `catalog`

```
    if (vector_type_ == ColumnVectorType::kConstant) {
        UnrecoverableError("Constant column vector cannot be set to catalog.");
    } else {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `cause`

```
            case LogicalType::kMixed: {
                // BUG1213_1: with no initialize of `this->buffer`, this will cause a segfault
               ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `change`

```
        data_type_ = std::move(right.data_type_);
        data_ptr_ = std::exchange(right.data_ptr_, nullptr);
        capacity_ = right.capacity_;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `changed`

```

    // 2. Date type won't be changed.

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `char`

```
        case LogicalType::kSparse:
        case LogicalType::kVarchar:
        case LogicalType::kMultiVector:
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `check`

```

    // TODO: No check on capacity value.

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `check_inner_valid`

```
        }
        if (const auto check_inner_valid = child_data.find('[', next_bg_id + 1); check_inner_valid < ed_id) {
            RecoverableError(S...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `child_data`

```
    }
    std::string_view child_data = data.substr(1, data_size - 2);
    std::vector<std::string_view> ret;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `column`

```

module infinity_core:column_vector.impl;

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `column_vector`

```

module infinity_core:column_vector.impl;

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `columns`

```
        case LogicalType::kTuple: {
            UnrecoverableError("Shouldn't store tuple directly, a tuple is flatten as many columns");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `come`

```
    } else {
        // Initialize after reset will come to this branch
        buffer_->ResetToInit(vector_buffer_type);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `complete`

```
    array_offset = std::min(array_size, available_space);
    bool complete = false;
    if (array_offset == array_val.element_num_) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `const`

```
import sparse_info;
import constant_expr;
import data_type;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `const_cast`

```
        case ColumnVectorMode::kReadOnly: {
            data_ptr_ = const_cast<char *>(buffer_->GetData());
            break;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `const_expr`

```

void ColumnVector::AppendByConstantExpr(const ConstantExpr *const_expr) {
    ExpressionBinder tmp_binder(nullptr);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `constant`

```
import sparse_info;
import constant_expr;
import data_type;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `constant_expr`

```
import sparse_info;
import constant_expr;
import data_type;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `constexpr`

```
void CopyVarBufferType(T &dst_ref, VectorBuffer *dst_vec_buffer, const T &src_ref, const VectorBuffer *src_vec_buffer, const TypeInfo *type_info) {
  ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `constructor`

```
ColumnVector::~ColumnVector() {
    // Reset(); // TODO: overload copy constructor and move constructor TO PREVENT USING `Reset`
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `contain`

```
        if (data[i] == '[' || data[i] == ']') {
            Status status = Status::ImportFileFormatError("Invalid Embedding data format: should not c...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `correct`

```

// used in BatchInvertTask::BatchInvertTask, keep ObjectCount correct
ColumnVector::ColumnVector(const ColumnVector &right)
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `count`

```
                              BufferObj *outline_buffer_obj,
                              size_t current_row_count,
                              Col...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `current`

```
                              BufferObj *outline_buffer_obj,
                              size_t current_row_count,
                              Col...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `current_row_count`

```
                              BufferObj *outline_buffer_obj,
                              size_t current_row_count,
                              Col...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
    this->Reset();
    this->Initialize(vector_type, DEFAULT_VECTOR_SIZE);
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Data`

```

std::shared_ptr<ColumnVector> ColumnVector::Make(std::shared_ptr<DataType> data_type) { return std::make_shared<ColumnVector>(std::move(data_type)); ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `DataSize`

```
    const auto *sparse_info = static_cast<const SparseInfo *>(data_type_->type_info().get());
    size_t data_size = sparse_info->DataSize(nnz);
    s...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `DataType`

```

std::shared_ptr<ColumnVector> ColumnVector::Make(std::shared_ptr<DataType> data_type) { return std::make_shared<ColumnVector>(std::move(data_type)); ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Date`

```
            }
            case LogicalType::kDate: {
                CopyFrom<DateT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_selec...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `DateT`

```
            case LogicalType::kDate: {
                CopyFrom<DateT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
          ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `DateTimeT`

```
            case LogicalType::kDateTime: {
                CopyFrom<DateTimeT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
  ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `DecimalT`

```
            case LogicalType::kDecimal: {
                CopyFrom<DecimalT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("ColumnVector");
#endif
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Dimension`

```
            embedding_element.ptr = (data_ptr_ + row_index * data_type_->type_info()->Size());
            std::string embedding_str = EmbeddingT::Emb...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `DoubleT`

```
            case LogicalType::kDouble: {
                CopyFrom<DoubleT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
      ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data`

```
import constant_expr;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data1`

```
        for (size_t i = 0; i < this->tail_index_.load(); i++) {
            std::span<const char> data1 = this->GetVarchar(i);
            std::span<c...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data2`

```
            std::span<const char> data1 = this->GetVarchar(i);
            std::span<const char> data2 = other.GetVarchar(i);
            if (data1.si...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_`

```
import constant_expr;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_ptr`

```
    : data_type_size_(right.data_type_size_), buffer_(right.buffer_), nulls_ptr_(right.nulls_ptr_), initialized(right.initialized),
      vector_type_...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_ptr_`

```
    : data_type_size_(right.data_type_size_), buffer_(right.buffer_), nulls_ptr_(right.nulls_ptr_), initialized(right.initialized),
      vector_type_...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_size`

```
std::vector<std::string_view> SplitArrayElement(std::string_view data, char delimiter) {
    size_t data_size = data.size();
    if (data_size < 2 || ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_span`

```
            const auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
            const auto [data_span, index_span, nnz] = ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_type`

```
import constant_expr;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_type_`

```
// Construct a column vector without initialization;
ColumnVector::ColumnVector(std::shared_ptr<DataType> data_type) : vector_type_(ColumnVectorType::...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_type_size`

```
ColumnVector::ColumnVector(const ColumnVector &right)
    : data_type_size_(right.data_type_size_), buffer_(right.buffer_), nulls_ptr_(right.nulls_ptr...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_type_size_`

```
ColumnVector::ColumnVector(const ColumnVector &right)
    : data_type_size_(right.data_type_size_), buffer_(right.buffer_), nulls_ptr_(right.nulls_ptr...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `data_vec`

```
    auto data = ColumnVector::GetTensorArray(src_ref, src_buffer, embedding_info);
    std::vector<std::span<const char>> data_vec;
    for (const aut...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `default`

```
import :infinity_exception;
import :default_values;
import :roaring_bitmap;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `default_val`

```
import :infinity_exception;
import :default_values;
import :roaring_bitmap;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :roaring_bitmap;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `delimiter`

```
namespace {
std::vector<std::string_view> SplitArrayElement(std::string_view data, char delimiter) {
    size_t data_size = data.size();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `depth`

```
        }
        i32 depth = -1;
        u32 ed_id = next_bg_id + 1;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dest_buffer`

```
void ColumnVector::SetMultiVector(MultiVectorT &dest_multi_vec,
                                  VectorBuffer *dest_buffer,
                         ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dest_multi_vec`

```

void ColumnVector::SetMultiVector(MultiVectorT &dest_multi_vec,
                                  VectorBuffer *dest_buffer,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dest_tensor`

```

void ColumnVector::SetTensor(TensorT &dest_tensor, VectorBuffer *dest_buffer, std::span<const char> data, const EmbeddingInfo *embedding_info) {
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dest_tensor_array`

```

void ColumnVector::SetTensorArrayMeta(TensorArrayT &dest_tensor_array, VectorBuffer *dest_buffer, std::span<const TensorT> tensors) {
    dest_tensor...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `destructed`

```
        // This part of memory should managed by ColumnVector, but it isn't now.
        // So, when ColumnVector is destructed, this part need to fre...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `different`

```
    if (value.type() != *data_type_) {
        UnrecoverableError(fmt::format("Attempt to store a different type value into column vector: {}, column ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dimension`

```
        if (sub_result.size() != unit_embedding_dim) {
            RecoverableError(Status::ImportFileFormatError("Tensor data member embedding size m...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `directly`

```
        case LogicalType::kTuple: {
            UnrecoverableError("Shouldn't store tuple directly, a tuple is flatten as many columns");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_array`

```
                const ArrayT &src_array = base_src_ptr[from + idx];
                ArrayT &dst_array = base_dst_ptr[idx];
                CopyArray(d...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_array_data`

```
        assert(raw_data.size() == element_num * elem_size);
        const auto dst_array_data = std::make_unique_for_overwrite<char[]>(raw_data.size()...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_buffer`

```
void CopyTensorArray(TensorArrayT &dst_ref,
                     VectorBuffer *dst_buffer,
                     const TensorArrayT &src_ref,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_idx`

```

void ColumnVector::CopyRow(const ColumnVector &other, size_t dst_idx, size_t src_idx) {
    if (!initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_off`

```
            }
            size_t dst_off = index * data_type_->Size();
            switch (embedding_info->Type()) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_ptr`

```

void ColumnVector::SetArrayValueRecursively(const Value &value, char *dst_ptr) {
    auto plain_assign_func = [&value, dst_ptr]<typename T>() {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_ref`

```
                VarcharT &src_ref = base_src_ptr[from + idx];
                VarcharT &dst_ref = base_dst_ptr[idx];
                CopyVarchar(dst_r...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_sparse`

```
                const SparseT &src_sparse = base_src_ptr[from + idx];
                SparseT &dst_sparse = base_dst_ptr[idx];
                CopySpa...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_v`

```
template <typename T>
void CopyVarBufferType(T &dst_ref, VectorBuffer *dst_vec_buffer, const T &src_ref, const VectorBuffer *src_vec_buffer, const Typ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dst_vec_buffer`

```
template <typename T>
void CopyVarBufferType(T &dst_ref, VectorBuffer *dst_vec_buffer, const T &src_ref, const VectorBuffer *src_vec_buffer, const Typ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dynamic_cast`

```
    } else if constexpr (std::is_same_v<T, MultiVectorT>) {
        CopyMultiVector(dst_ref, dst_vec_buffer, src_ref, src_vec_buffer, dynamic_cast<con...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `dynamic_pointer_cast`

```
    auto expr = tmp_binder.BuildValueExpr(*const_expr, nullptr, 0, false);
    auto value_expr = std::dynamic_pointer_cast<ValueExpression>(expr);
   ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## E

### `ElemSize`

```
            const auto &elem_type = array_info->ElemType();
            const auto elem_size = array_info->ElemSize();
            std::vector<Value> ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ElemType`

```
            const auto [raw_data, element_num] = GetArray(src_array, buffer_.get(), array_info);
            const auto &elem_type = array_info->ElemT...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Embedding`

```
                //            }
            case LogicalType::kEmbedding: {
                CopyFrom<EmbeddingT>(other.buffer_.get(), this->buffer_.ge...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Embedding2String`

```
            embedding_element.ptr = (data_ptr_ + row_index * data_type_->type_info()->Size());
            std::string embedding_str = EmbeddingT::Emb...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `EmbeddingDataType`

```
            switch (embedding_info->Type()) {
                case EmbeddingDataType::kElemBit: {
                    AppendEmbedding<BooleanT>(ele_st...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `EmbeddingInfo`

```
            }
            auto *embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            EmbeddingT embedding_element...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `EmbeddingT`

```
            case LogicalType::kEmbedding: {
                CopyFrom<EmbeddingT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `End`

```
    if (end_idx <= start_idx) {
        UnrecoverableError("End index should larger than start index.");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Exceed`

```
        tail_index_.fetch_sub(1);
        UnrecoverableError(fmt::format("Exceed the column vector capacity.({}/{})", tail_index, capacity_));
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Execute`

```
        evaluator.Init(nullptr);
        evaluator.Execute(cast_expr, expr_state, output_column_vector);
        AppendWith(*output_column_vector, 0, ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ExpressionBinder`

```
void ColumnVector::AppendByConstantExpr(const ConstantExpr *const_expr) {
    ExpressionBinder tmp_binder(nullptr);
    auto expr = tmp_binder.BuildVa...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ExpressionEvaluator`

```
        output_column_vector->Initialize(ColumnVectorType::kConstant, 1);
        ExpressionEvaluator evaluator;
        evaluator.Init(nullptr);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ExpressionState`

```
        std::shared_ptr<BaseExpression> cast_expr = std::make_shared<CastExpression>(cast, expr, *data_type());
        std::shared_ptr<ExpressionStat...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ed_id`

```
        }
        const auto ed_id = child_data.find(']', next_bg_id);
        if (ed_id == std::string_view::npos) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ele_str_view`

```
            auto embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            std::vector<std::string_view> ele_str_views...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ele_str_views`

```
            auto embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            std::vector<std::string_view> ele_str_views...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `elem_size`

```
            const auto &elem_type = array_info->ElemType();
            const auto elem_size = array_info->ElemSize();
            std::vector<Value> ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `elem_type`

```
            const auto [raw_data, element_num] = GetArray(src_array, buffer_.get(), array_info);
            const auto &elem_type = array_info->ElemT...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `elem_type_info`

```
        const auto dst_array_data = std::make_unique_for_overwrite<char[]>(raw_data.size());
        const auto *elem_type_info = elem_type.type_info(...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `element`

```
            auto *embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            EmbeddingT embedding_element(nullptr, fals...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `element_dst_ptr`

```
            const auto element_num = array_elements.size();
            const auto element_dst_ptr = std::make_unique_for_overwrite<char[]>(element_nu...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `element_num`

```
            const auto src_array = *reinterpret_cast<const ArrayT *>(data_ptr);
            const auto [raw_data, element_num] = GetArray(src_array, b...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `element_num_`

```
            ArrayT array_val{};
            array_val.element_num_ = element_num;
            array_val.file_offset_ = buffer_->AppendArrayRaw(element...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `element_value`

```
            for (size_t i = 0; i < element_num; ++i) {
                const auto &element_value = array_elements[i];
                if (element_valu...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `elements_bytes`

```
ColumnVector::GetArray(const ArrayT &src_array, const VectorBuffer *src_buffer, const ArrayInfo *array_info) {
    const auto elements_bytes = src_arr...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `else`

```
            nulls_ptr_ = Bitmask::MakeSharedAllTrue(1);
        } else {
            buffer_ = VectorBuffer::Make(data_type_size_, capacity_, vector_b...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `embedding`

```
import logical_type;
import embedding_info;
import array_info;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `embedding_element`

```
            auto *embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            EmbeddingT embedding_element(nullptr, fals...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import array_info;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `embedding_num`

```
            const auto embedding_info = static_cast<const EmbeddingInfo *>(data_type_->type_info().get());
            const auto [raw_data, embedding...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `embedding_num_`

```
    const auto embedding_num = data.size() / unit_embedding_bytes;
    dest_multi_vec.embedding_num_ = embedding_num;
    dest_multi_vec.file_offset_ ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `embedding_ptr`

```
        case LogicalType::kEmbedding: {
            //            auto *embedding_ptr = (EmbeddingT *)(value_ptr);
            char *ptr = data_ptr_ +...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `embedding_str`

```
            embedding_element.ptr = (data_ptr_ + row_index * data_type_->type_info()->Size());
            std::string embedding_str = EmbeddingT::Emb...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `emplace_back`

```
                auto v = GetArrayValueRecursively(elem_type, raw_data.data() + i * elem_size);
                array_values.emplace_back(std::move(v))...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("ColumnVector");
#endif
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `end_idx`

```

void ColumnVector::Initialize(ColumnVectorType vector_type, const ColumnVector &other, size_t start_idx, size_t end_idx) {
    if (end_idx <= start_i...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("ColumnVector");
#endif
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `endl`

```
    for (size_t idx = 0; idx < tail_index_.load(); ++idx) {
        ss << ToString(idx) << std::endl;
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `enough`

```
    if (src_ref.IsInlined()) {
        // Only prefix is enough to contain all string data.
        std::memcpy(dst_ref.short_.data_, src_ref.short_.d...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `equal`

```
        if (sub_result.size() != unit_embedding_dim) {
            RecoverableError(Status::ImportFileFormatError("Tensor data member embedding size m...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `error`

```
        if (ed_id == child_data.size() or depth != 0) {
            Status status = Status::ImportFileFormatError("TensorArray format error");
       ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `evaluator`

```
import :cast_expression;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `exceeds`

```
            if (embedding_info->Dimension() < ele_str_views.size()) {
                Status status = Status::ImportFileFormatError("Embedding data si...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `exchange`

```
        data_type_ = std::move(right.data_type_);
        data_ptr_ = std::exchange(right.data_ptr_, nullptr);
        capacity_ = right.capacity_;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `expr_state`

```
        std::shared_ptr<BaseExpression> cast_expr = std::make_shared<CastExpression>(cast, expr, *data_type());
        std::shared_ptr<ExpressionStat...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `expression_binder`

```
import :value_expression;
import :expression_binder;
import :cast_function;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `expression_evaluator`

```
import :cast_expression;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `expression_state`

```
import :expression_evaluator;
import :expression_state;

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## F

### `Finalize`

```

void ColumnVector::Finalize(size_t index) {
    if (index > capacity_) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Float16T`

```
            case LogicalType::kFloat16: {
                CopyFrom<Float16T>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `FloatT`

```
            case LogicalType::kFloat: {
                CopyFrom<FloatT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
        ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `For`

```
    if (data_size < 2 || data[0] != '[' || data[data_size - 1] != ']') {
        Status status = Status::ImportFileFormatError("Embedding data must be...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `FromString`

```
        case LogicalType::kDate: {
            ((DateT *)data_ptr_)[index].FromString(sv);
            break;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `fallthrough`

```
#endif
                [[fallthrough]];
            }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `false`

```
        case LogicalType::kBoolean: {
            return buffer_->GetCompactBit(row_index) ? "true" : "false";
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `fetch_add`

```

    size_t tail_index = tail_index_.fetch_add(1);
    if (tail_index >= capacity_) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `fetch_sub`

```
    if (tail_index >= capacity_) {
        tail_index_.fetch_sub(1);
        UnrecoverableError(fmt::format("Exceed the column vector capacity.({}/{})...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `file_offset_`

```
            const auto sparse = *reinterpret_cast<const SparseT *>(data_ptr);
            const auto [raw_data_ptr, raw_idx_ptr] = buffer_->GetSparseR...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `find`

```
    while (true) {
        const auto next_bg_id = child_data.find('[', bg_id);
        if (next_bg_id == std::string_view::npos) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `first`

```
    if (other.vector_type_ == ColumnVectorType::kConstant) {
        // Copy from constant vector, only first row have value.
        src_idx = 0;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `fixed`

```
    WriteBufAdv<ColumnVectorType>(ptr, this->vector_type_);
    // write fixed part
    WriteBufAdv<i32>(ptr, tail_index_.load());
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `flag`

```

    // 8. Reset initialized flag
    initialized = false;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `flatten`

```
        case LogicalType::kTuple: {
            UnrecoverableError("Shouldn't store tuple directly, a tuple is flatten as many columns");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `float`

```
        case LogicalType::kFloat16: {
            return std::to_string(static_cast<float>(((Float16T *)data_ptr_)[row_index]));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `fmt`

```
        tail_index_.fetch_sub(1);
        UnrecoverableError(fmt::format("Exceed the column vector capacity.({}/{})", tail_index, capacity_));
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `format`

```
        tail_index_.fetch_sub(1);
        UnrecoverableError(fmt::format("Exceed the column vector capacity.({}/{})", tail_index, capacity_));
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `free`

```
        // This part of memory should managed by ColumnVector, but it isn't now.
        // So, when ColumnVector is destructed, this part need to fre...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `from`

```

        // Copy data from other column vector to here according to the select
        switch (data_type_->type()) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## G

### `GetArray`

```
    }
    return GetArrayValueRecursively(*data_type_, data_ptr_ + index * data_type_->Size());
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetArrayRaw`

```
    const auto elements_bytes = src_array.element_num_ * array_info->ElemSize();
    const char *raw_data = src_buffer->GetArrayRaw(src_array.file_off...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetArrayValue`

```
    }
    return GetArrayValueRecursively(*data_type_, data_ptr_ + index * data_type_->Size());
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetArrayValueRecursively`

```
    }
    return GetArrayValueRecursively(*data_type_, data_ptr_ + index * data_type_->Size());
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetBoundFunc`

```
        // try cast
        BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *data_type());
        std::shared_ptr<BaseExpression>...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetCompactBit`

```
        case LogicalType::kBoolean: {
            return buffer_->GetCompactBit(row_index) ? "true" : "false";
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetData`

```
        }
        data_ptr_ = buffer_->GetDataMut();
    } else {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetDataMut`

```
        }
        data_ptr_ = buffer_->GetDataMut();
    } else {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetEmbedding`

```
        case LogicalType::kEmbedding: {
            const std::span<char> data_span = value.GetEmbedding();
            if (data_span.size() != data_t...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetMultiVector`

```
            const auto embedding_info = static_cast<const EmbeddingInfo *>(data_type_->type_info().get());
            const auto [raw_data, embedding...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetMultiVectorRaw`

```
            const auto embedding_info = static_cast<const EmbeddingInfo *>(data_type_->type_info().get());
            const auto [raw_data, embedding...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetRawPtr`

```

char *ColumnVector::GetRawPtr(size_t index) { return data_ptr_ + index * data_type_->Size(); }

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetSizeInBytes`

```

i32 ColumnVector::GetSizeInBytes() const {
    if (!initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetSparse`

```
            const auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
            const auto [data_span, index_span, nnz] = ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetSparseRaw`

```
            const auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
            const auto [data_span, index_span, nnz] = ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetTensor`

```
            const EmbeddingInfo *embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            auto [raw_data, embedding_n...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetTensorArray`

```
            const EmbeddingInfo *embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            std::vector<std::pair<std::...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetTensorArrayMeta`

```

std::vector<TensorT> ColumnVector::GetTensorArrayMeta(const TensorArrayT &src_tensor_array, const VectorBuffer *src_buffer) {
    const size_t tensor...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetTensorArrayRaw`

```
            const EmbeddingInfo *embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            std::vector<std::pair<std::...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetTensorRaw`

```
            const EmbeddingInfo *embedding_info = static_cast<EmbeddingInfo *>(data_type_->type_info().get());
            auto [raw_data, embedding_n...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetValue`

```
        case LogicalType::kArray: {
            const auto array_value = GetValueByIndex(row_index);
            return array_value.ToString();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetValueByIndex`

```
        case LogicalType::kArray: {
            const auto array_value = GetValueByIndex(row_index);
            return array_value.ToString();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetVarchar`

```
        case LogicalType::kVarchar: {
            std::span<const char> data = this->GetVarchar(row_index);
            return {data.data(), data.size...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetVarcharInner`

```
            const auto varchar = *reinterpret_cast<const VarcharT *>(data_ptr);
            const auto data = GetVarcharInner(varchar);
            re...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GetVectorBufferType`

```

VectorBufferType ColumnVector::GetVectorBufferType(const DataType &data_type) {
    VectorBufferType vector_buffer_type = VectorBufferType::kInvalid;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ColumnVector");
#endif
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `get`

```

    if (buffer_.get() == nullptr) {
        if (vector_type_ == ColumnVectorType::kConstant) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `global_resource_usage`

```
import data_type;
import global_resource_usage;
import logical_type;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `goes`

```
    if (maxbytes < 0) {
        UnrecoverableError("ptr goes out of range when reading ColumnVector");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `going`

```
        // So, when ColumnVector is destructed, this part need to free here.
        // TODO: we are going to manage the nested object in ColumnVector...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `got`

```
            if (data_span.size() != data_type.Size()) {
                UnrecoverableError(fmt::format("{}: Attempt to store Embedding with different ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## H

### `HugeIntT`

```
            case LogicalType::kHugeInt: {
                CopyFrom<HugeIntT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `have`

```
        if (tail_index_.load() >= 1) {
            UnrecoverableError("Constant column vector will only have 1 value.");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `have_child_embedding`

```
    }
    bool have_child_embedding = false;
    for (size_t i = 1; i < data_size - 1; ++i) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `heap`

```
    // 4. For trivial data type, the VectorBuffer will not be reset.
    // But for non-trivial data type, the heap memory manage need to be reset
   ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `here`

```

        // Copy data from other column vector to here according to the select
        switch (data_type_->type()) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `huge`

```
    if (data_type_->type() == LogicalType::kHugeInt) {
        UnrecoverableError("Attempt to serialize huge integer type");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
ColumnVector::ColumnVector() : vector_type_(ColumnVectorType::kInvalid) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ColumnVector...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ImportFileFormatError`

```
    if (data_size < 2 || data[0] != '[' || data[data_size - 1] != ']') {
        Status status = Status::ImportFileFormatError("Embedding data must be...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ColumnVector");
#endif
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `IndexType`

```
            const auto [data_span, index_span, nnz] = this->GetSparseRaw(row_index);
            auto res = SparseT::Sparse2String(data_span.data(), i...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `IndiceSize`

```
    size_t data_size = sparse_info->DataSize(nnz);
    size_t idx_size = sparse_info->IndiceSize(nnz);
    auto [raw_data_ptr, raw_idx_ptr] = buffer_-...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Init`

```
    this->Reset();
    this->Initialize(vector_type, DEFAULT_VECTOR_SIZE);
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Initialize`

```
    this->Reset();
    this->Initialize(vector_type, DEFAULT_VECTOR_SIZE);
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `InitializeHelper`

```

VectorBufferType ColumnVector::InitializeHelper(ColumnVectorType vector_type, size_t capacity) {
    if (initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `IntegerT`

```
            case LogicalType::kInteger: {
                CopyFrom<IntegerT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `IntervalT`

```
            case LogicalType::kInterval: {
                CopyFrom<IntervalT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
  ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Invalid`

```

ColumnVector::ColumnVector() : vector_type_(ColumnVectorType::kInvalid) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `IsInlined`

```
    varchar.length_ = data.size();
    if (varchar.IsInlined()) {
        std::memcpy(varchar.short_.data_, data.data(), data.size());
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `IsTrue`

```
    // Not valid, make a same data type with null indicator
    if (!(this->nulls_ptr_->IsTrue(row_index))) {
        return "null";
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `i32`

```
        }
        i32 depth = -1;
        u32 ed_id = next_bg_id + 1;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `idx`

```
    std::stringstream ss;
    for (size_t idx = 0; idx < tail_index_.load(); ++idx) {
        ss << ToString(idx) << std::endl;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `idx_size`

```
    size_t data_size = sparse_info->DataSize(nnz);
    size_t idx_size = sparse_info->IndiceSize(nnz);
    auto [raw_data_ptr, raw_idx_ptr] = buffer_-...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ifdef`

```
ColumnVector::ColumnVector() : vector_type_(ColumnVectorType::kInvalid) {
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ColumnVector...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `implement`

```
            case LogicalType::kNull: {
                Status status = Status::NotSupport("Not implemented");
                RecoverableError(status)...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `implemented`

```
            case LogicalType::kNull: {
                Status status = Status::NotSupport("Not implemented");
                RecoverableError(status)...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `import`

```

import :column_vector;
import :selection;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `index`

```
      vector_type_(right.vector_type_), data_type_(right.data_type_), data_ptr_(right.data_ptr_), capacity_(right.capacity_),
      tail_index_(right....
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `index_span`

```
            const auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
            const auto [data_span, index_span, nnz] = ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `indicator`

```

    // Not valid, make a same data type with null indicator
    if (!(this->nulls_ptr_->IsTrue(row_index))) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_vector.impl;

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_vector.impl;

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `infinity_exception`

```
import :selection;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `initialization`

```

// Construct a column vector without initialization;
ColumnVector::ColumnVector(std::shared_ptr<DataType> data_type) : vector_type_(ColumnVectorType:...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `initialize`

```
ColumnVector::ColumnVector(const ColumnVector &right)
    : data_type_size_(right.data_type_size_), buffer_(right.buffer_), nulls_ptr_(right.nulls_ptr...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `initialized`

```
ColumnVector::ColumnVector(const ColumnVector &right)
    : data_type_size_(right.data_type_size_), buffer_(right.buffer_), nulls_ptr_(right.nulls_ptr...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `inner`

```
        }
        if (const auto check_inner_valid = child_data.find('[', next_bg_id + 1); check_inner_valid < ed_id) {
            RecoverableError(S...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `input_select`

```

void ColumnVector::Initialize(const ColumnVector &other, const Selection &input_select) {
    ColumnVectorType vector_type = other.vector_type_;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `insert`

```
        }
        ret.insert(ret.end(), sub_result.begin(), sub_result.end());
        bg_id = ed_id + 1;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `int`

```
import array_info;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `integer`

```
    if (data_type_->type() == LogicalType::kHugeInt) {
        UnrecoverableError("Attempt to serialize huge integer type");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `internal_types`

```
import array_info;
import internal_types;
import logical_type;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `into`

```
        UnrecoverableError(
            fmt::format("Attempt to store value into unavailable row of column vector: {}, current column tail index: {}, ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `invalid`

```
    if (data_type_->type() == LogicalType::kInvalid) {
        UnrecoverableError("Attempt to initialize column vector to invalid type.");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `is_same_v`

```
void CopyVarBufferType(T &dst_ref, VectorBuffer *dst_vec_buffer, const T &src_ref, const VectorBuffer *src_vec_buffer, const TypeInfo *type_info) {
  ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `isn`

```
    if (!initialized) {
        UnrecoverableError("Column vector isn't initialized.");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `keep`

```

// used in BatchInvertTask::BatchInvertTask, keep ObjectCount correct
ColumnVector::ColumnVector(const ColumnVector &right)
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `LOG_TRACE`

```
    SetValueByIndex(tail_index, value);
    // LOG_TRACE(fmt::format("ColumnVector::AppendValue: data_ptr_ {:p}, tail_index {}, value {}", data_ptr_, ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `LineSegT`

```
            case LogicalType::kLineSeg: {
                CopyFrom<LineSegT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `LineT`

```
            case LogicalType::kLine: {
                CopyFrom<LineT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
          ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `LogicalType`

```
    switch (data_type.type()) {
            //        case LogicalType::kBlob:
            //        case LogicalType::kBitmap:
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Long`

```
        // Current solution:
        // std::tuple/Array/Long std::string will use heap memory which isn't managed by ColumnVector.
        // This pa...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `larger`

```
    if (end_idx <= start_idx) {
        UnrecoverableError("End index should larger than start index.");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `length`

```
void ColumnVector::AppendVarcharInner(std::span<const char> data, VarcharT &varchar) {
    varchar.length_ = data.size();
    if (varchar.IsInlined())...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `length_`

```
void ColumnVector::AppendVarcharInner(std::span<const char> data, VarcharT &varchar) {
    varchar.length_ = data.size();
    if (varchar.IsInlined())...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `load`

```
      vector_type_(right.vector_type_), data_type_(right.data_type_), data_ptr_(right.data_ptr_), capacity_(right.capacity_),
      tail_index_(right....
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `logger`

```
import :vector_buffer;
import :logger;
import :value;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `logical_type`

```
import global_resource_usage;
import logical_type;
import embedding_info;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<ColumnVector> ColumnVector::Make(std::shared_ptr<DataType> data_type) { return std::make_shared<ColumnVector>(std::move(data_type)); ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeArray`

```
            }
            return Value::MakeArray(std::move(array_values), data_type.type_info());
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeBFloat16`

```
        case LogicalType::kBFloat16: {
            return Value::MakeBFloat16(*reinterpret_cast<const BFloat16T *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeBigInt`

```
        case LogicalType::kBigInt: {
            return Value::MakeBigInt(*reinterpret_cast<const BigIntT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeBool`

```
        // special case for boolean
        return Value::MakeBool(buffer_->GetCompactBit(index));
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeBox`

```
        case LogicalType::kBox: {
            return Value::MakeBox(*reinterpret_cast<const BoxT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeCircle`

```
        case LogicalType::kCircle: {
            return Value::MakeCircle(*reinterpret_cast<const CircleT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeDate`

```
        case LogicalType::kDate: {
            return Value::MakeDate(*reinterpret_cast<const DateT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeDateTime`

```
        case LogicalType::kDateTime: {
            return Value::MakeDateTime(*reinterpret_cast<const DateTimeT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeDecimal`

```
        case LogicalType::kDecimal: {
            return Value::MakeDecimal(*reinterpret_cast<const DecimalT *>(data_ptr), data_type.type_info());
   ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeDouble`

```
        case LogicalType::kDouble: {
            return Value::MakeDouble(*reinterpret_cast<const DoubleT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeEmbedding`

```
        case LogicalType::kEmbedding: {
            return Value::MakeEmbedding(data_ptr, data_type.type_info());
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeFloat`

```
        case LogicalType::kFloat: {
            return Value::MakeFloat(*reinterpret_cast<const FloatT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeFloat16`

```
        case LogicalType::kFloat16: {
            return Value::MakeFloat16(*reinterpret_cast<const Float16T *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeHugeInt`

```
        case LogicalType::kHugeInt: {
            return Value::MakeHugeInt(*reinterpret_cast<const HugeIntT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeInt`

```
        case LogicalType::kInteger: {
            return Value::MakeInt(*reinterpret_cast<const IntegerT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeInterval`

```
        case LogicalType::kInterval: {
            return Value::MakeInterval(*reinterpret_cast<const IntervalT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeInvalid`

```
    }
    return Value::MakeInvalid();
}
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeLine`

```
        case LogicalType::kLine: {
            return Value::MakeLine(*reinterpret_cast<const LineT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeLineSegment`

```
        case LogicalType::kLineSeg: {
            return Value::MakeLineSegment(*reinterpret_cast<const LineSegT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeMultiVector`

```
            const auto [raw_data, embedding_num] = GetMultiVector(src_multi_vec, buffer_.get(), embedding_info);
            return Value::MakeMultiVe...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakePoint`

```
        case LogicalType::kPoint: {
            return Value::MakePoint(*reinterpret_cast<const PointT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeRow`

```
        case LogicalType::kRowID: {
            return Value::MakeRow(*reinterpret_cast<const RowID *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeSharedAllTrue`

```
            buffer_ = VectorBuffer::Make(data_type_size_, 1, vector_buffer_type);
            nulls_ptr_ = Bitmask::MakeSharedAllTrue(1);
        } el...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeSmallInt`

```
        case LogicalType::kSmallInt: {
            return Value::MakeSmallInt(*reinterpret_cast<const SmallIntT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeSparse`

```
            const auto [raw_data_ptr, raw_idx_ptr] = buffer_->GetSparseRaw(sparse.file_offset_, sparse.nnz_, sparse_info);
            return Value::M...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeTensor`

```
            const auto [raw_data, embedding_num] = GetTensor(src_tensor, buffer_.get(), embedding_info);
            return Value::MakeTensor(raw_data...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeTensorArray`

```
            const auto raw_datas = GetTensorArray(src_tensor_array, buffer_.get(), embedding_info);
            Value value = Value::MakeTensorArray(d...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeTime`

```
        case LogicalType::kTime: {
            return Value::MakeTime(*reinterpret_cast<const TimeT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeTimestamp`

```
        case LogicalType::kTimestamp: {
            return Value::MakeTimestamp(*reinterpret_cast<const TimestampT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeTinyInt`

```
        case LogicalType::kTinyInt: {
            return Value::MakeTinyInt(*reinterpret_cast<const TinyIntT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeUuid`

```
        case LogicalType::kUuid: {
            return Value::MakeUuid(*reinterpret_cast<const UuidT *>(data_ptr));
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeValue`

```
    if (!(this->nulls_ptr_->IsTrue(index))) {
        return Value::MakeValue(*this->data_type_);
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MakeVarchar`

```
            const auto data = GetVarcharInner(varchar);
            return Value::MakeVarchar(data.data(), data.size());
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Missing`

```
        case LogicalType::kNull:
        case LogicalType::kMissing: {
            UnrecoverableError("Unexpected data type for column vector.");
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MixedT`

```
            case LogicalType::kMixed: {
                CopyFrom<MixedT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
        ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MultiVector`

```
        case LogicalType::kVarchar:
        case LogicalType::kMultiVector:
        case LogicalType::kTensor:
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MultiVector2String`

```
            const auto [raw_data, embedding_num] = GetMultiVectorRaw(row_index);
            return MultiVectorT::MultiVector2String(raw_data.data(), ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `MultiVectorT`

```
            case LogicalType::kMultiVector: {
                CopyFrom<MultiVectorT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_selec...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## N

### `Not`

```
            case LogicalType::kNull: {
                Status status = Status::NotSupport("Not implemented");
                RecoverableError(status)...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `NotSupport`

```
            case LogicalType::kNull: {
                Status status = Status::NotSupport("Not implemented");
                RecoverableError(status)...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Null`

```
        case LogicalType::kInvalid:
        case LogicalType::kNull:
        case LogicalType::kMissing: {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## O

### `ObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("ColumnVector");
#endif
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Only`

```
        }
        case ColumnVectorMode::kReadOnly: {
            data_ptr_ = const_cast<char *>(buffer_->GetData());
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## P

### `PREVENT`

```
ColumnVector::~ColumnVector() {
    // Reset(); // TODO: overload copy constructor and move constructor TO PREVENT USING `Reset`
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `PointT`

```
            case LogicalType::kPoint: {
                CopyFrom<PointT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
        ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## R

### `RAII`

```
                // BUG1213_1: with no initialize of `this->buffer`, this will cause a segfault
                // `VectorBuffer` should be `RAII`
#if ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ReadAdv`

```

std::shared_ptr<ColumnVector> ColumnVector::ReadAdv(const char *&ptr, i32 maxbytes) {
    const char *ptr_end = ptr + maxbytes;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ReadBufAdv`

```
    std::shared_ptr<DataType> data_type = DataType::ReadAdv(ptr, maxbytes);
    ColumnVectorType vector_type = ReadBufAdv<ColumnVectorType>(ptr);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `RecoverableError`

```
                Status status = Status::NotSupport("Not implemented");
                RecoverableError(status);
            }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Reset`

```
ColumnVector::~ColumnVector() {
    // Reset(); // TODO: overload copy constructor and move constructor TO PREVENT USING `Reset`
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ResetToInit`

```
        // Initialize after reset will come to this branch
        buffer_->ResetToInit(vector_buffer_type);
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `RowID`

```
            }
            case LogicalType::kRowID: {
                CopyFrom<RowID>(other.buffer_.get(), this->buffer_.get(), tail_index, input_sele...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Selection`

```

void ColumnVector::Initialize(const ColumnVector &other, const Selection &input_select) {
    ColumnVectorType vector_type = other.vector_type_;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetArrayValue`

```
    } else {
        SetArrayValueRecursively(value, data_ptr_ + index * data_type_->Size());
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetArrayValueRecursively`

```
    } else {
        SetArrayValueRecursively(value, data_ptr_ + index * data_type_->Size());
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetByRawPtr`

```

void ColumnVector::SetByRawPtr(size_t index, const char *raw_ptr) {
    if (!initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetCompactBit`

```
    if (data_type_->type() == LogicalType::kBoolean) {
        buffer_->SetCompactBit(index, value.GetValue<BooleanT>());
    } else {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetMultiVector`

```
            MultiVectorT target_multivec{};
            SetMultiVector(target_multivec, buffer_.get(), data_span, embedding_info);
            std::me...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetNull`

```
            std::string embedding_str = EmbeddingT::Embedding2String(embedding_element, embedding_info->Type(), embedding_info->Dimension());
        ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetTensor`

```
            TensorT target_tensor{};
            SetTensor(target_tensor, buffer_.get(), data_span, embedding_info);
            std::memcpy(dst_ptr, ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetTensorArray`

```
            TensorArrayT target_tensor_array{};
            SetTensorArray(target_tensor_array, buffer_.get(), data, embedding_info);
            std:...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetTensorArrayMeta`

```

void ColumnVector::SetTensorArrayMeta(TensorArrayT &dest_tensor_array, VectorBuffer *dest_buffer, std::span<const TensorT> tensors) {
    dest_tensor...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetToCatalog`

```

void ColumnVector::SetToCatalog(BufferObj *buffer_obj, BufferObj *outline_buffer_obj, ColumnVectorMode vector_tipe) {
    if (buffer_.get() == nullpt...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetValueByIndex`

```
    }
    SetValueByIndex(tail_index, value);
    // LOG_TRACE(fmt::format("ColumnVector::AppendValue: data_ptr_ {:p}, tail_index {}, value {}", data_...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SetVectorType`

```

void ColumnVector::SetVectorType(ColumnVectorType vector_type) {
    if (initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ShallowCopy`

```

void ColumnVector::ShallowCopy(const ColumnVector &other) {
    if (*this->data_type_ != *other.data_type_) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Shouldn`

```
        case LogicalType::kTuple: {
            UnrecoverableError("Shouldn't store tuple directly, a tuple is flatten as many columns");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Since`

```

    // 3. Since data type isn't change, data_type_size_ won't be changed, either.

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Size`

```

void ColumnVector::AppendWith(const ColumnVector &other) { return AppendWith(other, 0, other.Size()); }

```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SmallIntT`

```
            case LogicalType::kSmallInt: {
                CopyFrom<SmallIntT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
  ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Sparse`

```
        case LogicalType::kArray:
        case LogicalType::kSparse:
        case LogicalType::kVarchar:
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Sparse2String`

```
            const auto [data_span, index_span, nnz] = this->GetSparseRaw(row_index);
            auto res = SparseT::Sparse2String(data_span.data(), i...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SparseInfo`

```
            }
            const auto *sparse_info = static_cast<SparseInfo *>(data_type_->type_info().get());
            const auto [data_span, index...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SparseT`

```
            case LogicalType::kSparse: {
                CopyFrom<SparseT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
      ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SplitArrayElement`

```
namespace {
std::vector<std::string_view> SplitArrayElement(std::string_view data, char delimiter) {
    size_t data_size = data.size();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SplitTensorArrayElement`

```

std::vector<std::vector<std::string_view>> SplitTensorArrayElement(std::string_view data, const u32 unit_embedding_dim) {
    size_t data_size = data...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `SplitTensorElement`

```

std::vector<std::string_view> SplitTensorElement(std::string_view data, const u32 unit_embedding_dim) {
    size_t data_size = data.size();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Status`

```
            case LogicalType::kNull: {
                Status status = Status::NotSupport("Not implemented");
                RecoverableError(status)...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `StringToValue`

```
        case LogicalType::kBoolean: {
            buffer_->SetCompactBit(index, DataType::StringToValue<BooleanT>(sv));
            break;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TODO`

```
ColumnVector::~ColumnVector() {
    // Reset(); // TODO: overload copy constructor and move constructor TO PREVENT USING `Reset`
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Tail`

```

    // 7. Tail index is set to zero
    tail_index_.store(0);
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Tensor`

```
        case LogicalType::kMultiVector:
        case LogicalType::kTensor:
        case LogicalType::kTensorArray: {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Tensor2String`

```
            auto [raw_data, embedding_num] = GetTensorRaw(row_index);
            return TensorT::Tensor2String(raw_data.data(), embedding_info->Type(...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TensorArray`

```
        case LogicalType::kTensor:
        case LogicalType::kTensorArray: {
            vector_buffer_type = VectorBufferType::kVarBuffer;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TensorArray2String`

```
            std::vector<std::pair<std::span<const char>, size_t>> raw_data = GetTensorArrayRaw(row_index);
            return TensorArrayT::TensorArra...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TensorArrayT`

```
            case LogicalType::kTensorArray: {
                CopyFrom<TensorArrayT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_selec...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TensorT`

```
            case LogicalType::kTensor: {
                CopyFrom<TensorT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
      ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `This`

```
        // std::tuple/Array/Long std::string will use heap memory which isn't managed by ColumnVector.
        // This part of memory should managed b...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TimeT`

```
            case LogicalType::kTime: {
                CopyFrom<TimeT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
          ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TimestampT`

```
            case LogicalType::kTimestamp: {
                CopyFrom<TimestampT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TinyIntT`

```
            case LogicalType::kTinyInt: {
                CopyFrom<TinyIntT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ToString`

```

std::string ColumnVector::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TotalSize`

```
    }
    size += buffer_->TotalSize(data_type_.get());
    size += this->nulls_ptr_->GetSizeInBytes();
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TupleT`

```
            // case LogicalType::kTuple: {
            //    CopyFrom<TupleT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
   ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Type`

```

std::shared_ptr<ColumnVector> ColumnVector::Make(std::shared_ptr<DataType> data_type) { return std::make_shared<ColumnVector>(std::move(data_type)); ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TypeInfo`

```
            //            RecoverableError(Status::NotSupport("Not implemented"));
            if (data_type_->type_info()->type() != TypeInfoType::kE...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `TypeInfoType`

```
            //            RecoverableError(Status::NotSupport("Not implemented"));
            if (data_type_->type_info()->type() != TypeInfoType::kE...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## U

### `USING`

```
ColumnVector::~ColumnVector() {
    // Reset(); // TODO: overload copy constructor and move constructor TO PREVENT USING `Reset`
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Unexpected`

```
        case LogicalType::kMissing: {
            UnrecoverableError("Unexpected data type for column vector.");
        }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Unhandled`

```
        case LogicalType::kInvalid: {
            UnrecoverableError(fmt::format("{}: Unhandled element type: {}", __func__, elem_type.ToString()));
 ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!initialized) {
        UnrecoverableError("Column vector isn't initialized.");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Unsupported`

```
    } else {
        static_assert(false, "Unsupported type!");
    }
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `UuidT`

```
            case LogicalType::kUuid: {
                CopyFrom<UuidT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
          ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## V

### `VARCHAR_PREFIX_LEN`

```
    } else {
        std::memcpy(dst_ref.vector_.prefix_, src_ref.vector_.prefix_, VARCHAR_PREFIX_LEN);
        dst_ref.vector_.file_offset_ =
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Value`

```

void ColumnVector::AppendValue(const Value &value) {
    if (!initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `ValueExpression`

```
    auto expr = tmp_binder.BuildValueExpr(*const_expr, nullptr, 0, false);
    auto value_expr = std::dynamic_pointer_cast<ValueExpression>(expr);
   ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Varchar`

```
        case LogicalType::kSparse:
        case LogicalType::kVarchar:
        case LogicalType::kMultiVector:
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `VarcharT`

```
            case LogicalType::kVarchar: {
                CopyFrom<VarcharT>(other.buffer_.get(), this->buffer_.get(), tail_index, input_select);
    ...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `VectorBuffer`

```

VectorBufferType ColumnVector::GetVectorBufferType(const DataType &data_type) {
    VectorBufferType vector_buffer_type = VectorBufferType::kInvalid;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `VectorBufferType`

```

VectorBufferType ColumnVector::GetVectorBufferType(const DataType &data_type) {
    VectorBufferType vector_buffer_type = VectorBufferType::kInvalid;
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `WriteAdv`

```

void ColumnVector::WriteAdv(char *&ptr) const {
    if (!initialized) {
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)

### `WriteBufAdv`

```
    this->data_type_->WriteAdv(ptr);
    WriteBufAdv<ColumnVectorType>(ptr, this->vector_type_);
    // write fixed part
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
