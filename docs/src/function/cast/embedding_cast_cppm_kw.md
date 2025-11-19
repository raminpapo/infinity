# Keywords Index: embedding_cast.cppm

**Source:** `src/function/cast/embedding_cast.cppm`
**Total Keywords:** 246

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `AppendSparseInner`

```
    if constexpr (std::is_same_v<IdxT, SourceType>) {
        target_vector_ptr->AppendSparseInner(source_dim, static_cast<const bool *>(nullptr), rei...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `AppendVarcharInner`

```
    std::string res = EmbeddingT::Embedding2String(source, embedding_info->Type(), embedding_info->Dimension());
    vector_ptr->AppendVarcharInner({r...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `actually`

```
    if (source_type.type() != LogicalType::kEmbedding) {
        UnrecoverableError(fmt::format("Type here is expected as Embedding, but actually it i...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `args`

```

export void ColumnVectorSetResult(TensorT &target, auto &&...args) { ColumnVector::SetTensor(target, std::forward<decltype(args)>(args)...); }

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `auto`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kSparse) {
        auto *sparse_info = static_cast<const SparseInfo ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `BFloat16T`

```
        case EmbeddingDataType::kElemBFloat16: {
            return BindEmbeddingCast<BFloat16T>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `BigIntT`

```
        case EmbeddingDataType::kElemInt64: {
            return BindEmbeddingCast<BigIntT>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `BindEmbeddingCast`

```
template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `BooleanT`

```
        case EmbeddingDataType::kElemBit: {
            return BindEmbeddingCast<BooleanT>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `BoundCastFunc`

```
template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `bool`

```
    template <typename SourceElemType, typename TargetElemType>
    static inline bool Run(const SourceElemType *source, TargetElemType *target, size_...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `bound_cast_func`

```
import :vector_buffer;
import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `break`

```
            EmbeddingTryCastToTensorMultiVector<BooleanT, T...>(source, source_embedding_dim, target, target_vector_ptr, args...);
            break;
...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `buffer_`

```
        std::span<const char> tensor_data = {source.ptr, source_size};
        ColumnVectorSetResult(target, target_vector_ptr->buffer_.get(), tensor_...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `buffer_type_`

```
    target.embedding_num_ = target_tensor_num;
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        Unrecoverab...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Cannot`

```
            UnrecoverableError(
                fmt::format("Cannot cast from embedding with type {} to sparse", EmbeddingInfo::EmbeddingDataTypeToStr...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `ColumnVector`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kVarchar) {
        return BoundCastFunc(&ColumnVectorCast::TryCastC...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `ColumnVectorCast`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kVarchar) {
        return BoundCastFunc(&ColumnVectorCast::TryCastC...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `ColumnVectorSetResult`

```

export void ColumnVectorSetResult(TensorT &target, auto &&...args) { ColumnVector::SetTensor(target, std::forward<decltype(args)>(args)...); }

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `case`

```
    switch (source_info->Type()) {
        case EmbeddingDataType::kElemBit: {
            return BindEmbeddingCast<BooleanT>(target_info);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:embedding_cast;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `char`

```
export inline BoundCastFunc BindEmbeddingCast(const DataType &source, const DataType &target) {
    if (source.type() == LogicalType::kEmbedding && ta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `code`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `column`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `column_vector`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `column_vector_cast`

```
import :bound_cast_func;
import :column_vector_cast;
import :float_cast;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `const`

```
template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `constexpr`

```
    static inline bool Run(const SourceElemType *source, TargetElemType *target, size_t len) {
        if constexpr (std::is_same_v<TargetElemType, bo...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## D

### `DataType`

```

export inline BoundCastFunc BindEmbeddingCast(const DataType &source, const DataType &target) {
    if (source.type() == LogicalType::kEmbedding && t...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `DataTypeMismatch`

```
    if (source_info->Dimension() != target_info->Dimension()) {
        Status status = Status::DataTypeMismatch(source.ToString(), target.ToString())...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Dimension`

```
    auto target_info = static_cast<const EmbeddingInfo *>(target.type_info().get());
    if (source_info->Dimension() != target_info->Dimension()) {
 ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `DoubleT`

```
        case EmbeddingDataType::kElemDouble: {
            return BindEmbeddingCast<DoubleT>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `data`

```
import knn_expr;
import data_type;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `data_type`

```
import knn_expr;
import data_type;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `decay_t`

```
                                             ColumnVector *target_vector_ptr) {
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `decltype`

```

export void ColumnVectorSetResult(TensorT &target, auto &&...args) { ColumnVector::SetTensor(target, std::forward<decltype(args)>(args)...); }

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `default`

```
import :status;
import :default_values;
import :sparse_util;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :sparse_util;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `dst`

```
            }
            auto *dst = reinterpret_cast<u8 *>(target);
            std::fill_n(dst, (len + 7) / 8, 0);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## E

### `Embedding`

```

export struct EmbeddingTryCastToFixlen;
struct EmbeddingTryCastToVarlen;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Embedding2String`

```

    std::string res = EmbeddingT::Embedding2String(source, embedding_info->Type(), embedding_info->Dimension());
    vector_ptr->AppendVarcharInner({...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingDataType`

```
        auto *sparse_info = static_cast<const SparseInfo *>(target.type_info().get());
        if (sparse_info->DataType() == EmbeddingDataType::kElem...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingDataType2String`

```
    if (target_info->DataType() != EmbeddingDataType::kElemBit) {
        UnrecoverableError(fmt::format("No support data type: {}", EmbeddingType::Em...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingDataTypeToString`

```
            UnrecoverableError(
                fmt::format("Cannot cast from embedding with type {} to sparse", EmbeddingInfo::EmbeddingDataTypeToStr...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingInfo`

```
template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingT`

```

export struct EmbeddingTryCastToFixlen;
struct EmbeddingTryCastToVarlen;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingTryCastToFixlen`

```

export struct EmbeddingTryCastToFixlen;
struct EmbeddingTryCastToVarlen;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingTryCastToSparse`

```
template <typename IdxT, typename SourceType>
void EmbeddingTryCastToSparseImpl(const EmbeddingT &source,
                                  const Embe...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingTryCastToSparseImpl`

```
template <typename IdxT, typename SourceType>
void EmbeddingTryCastToSparseImpl(const EmbeddingT &source,
                                  const Embe...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingTryCastToTensorMultiVector`

```
template <typename TargetValueType, typename SourceValueType>
void EmbeddingTryCastToTensorMultiVectorImpl(const EmbeddingT &source,
                 ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingTryCastToTensorMultiVectorImpl`

```
template <typename TargetValueType, typename SourceValueType>
void EmbeddingTryCastToTensorMultiVectorImpl(const EmbeddingT &source,
                 ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingTryCastToVarlen`

```
export struct EmbeddingTryCastToFixlen;
struct EmbeddingTryCastToVarlen;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingTryCastToVarlenTensorMultiVector`

```

inline bool EmbeddingTryCastToVarlenTensorMultiVector(const EmbeddingT &source,
                                                      const DataType ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `EmbeddingType`

```
    if (target_info->DataType() != EmbeddingDataType::kElemBit) {
        UnrecoverableError(fmt::format("No support data type: {}", EmbeddingType::Em...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `else`

```
            return true;
        } else if constexpr (std::is_same_v<SourceElemType, bool>) {
            if constexpr (!(std::is_same_v<TargetElemTyp...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `emb_data_type`

```
                                         ColumnVector *target_vector_ptr,
                                         const EmbeddingDataType emb_data_ty...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `embedding`

```

export module infinity_core:embedding_cast;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `embedding_cast`

```

export module infinity_core:embedding_cast;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `embedding_num_`

```
    const auto target_tensor_num = source_embedding_dim / target_embedding_dim;
    target.embedding_num_ = target_tensor_num;
    if (target_vector_p...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `expected`

```
    if (source_type.type() != LogicalType::kEmbedding) {
        UnrecoverableError(fmt::format("Type here is expected as Embedding, but actually it i...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `export`

```

export module infinity_core:embedding_cast;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## F

### `Failed`

```
                                           source_embedding_dim)) {
            UnrecoverableError(fmt::format("Failed to cast from embedding with typ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Float16T`

```
        case EmbeddingDataType::kElemFloat16: {
            return BindEmbeddingCast<Float16T>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `FloatT`

```
        case EmbeddingDataType::kElemFloat: {
            return BindEmbeddingCast<FloatT>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `FloatTryCastToFixlen`

```
            for (size_t i = 0; i < len; ++i) {
                if (!FloatTryCastToFixlen::Run(source[i], target[i])) {
                    return fals...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `false`

```
                } else {
                    static_assert(false, "Some case not handled!");
                }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `fill_n`

```
            auto *dst = reinterpret_cast<u8 *>(target);
            std::fill_n(dst, (len + 7) / 8, 0);
            for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `float_cast`

```
import :column_vector_cast;
import :float_cast;
import :integer_cast;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `fmt`

```
                            std::is_same_v<SourceElemType, BFloat16T>)) {
                UnrecoverableError(fmt::format("Not support to cast from {} ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `format`

```
                            std::is_same_v<SourceElemType, BFloat16T>)) {
                UnrecoverableError(fmt::format("Not support to cast from {} ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `forward`

```

export void ColumnVectorSetResult(TensorT &target, auto &&...args) { ColumnVector::SetTensor(target, std::forward<decltype(args)>(args)...); }

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `from`

```
                            std::is_same_v<SourceElemType, BFloat16T>)) {
                UnrecoverableError(fmt::format("Not support to cast from {} ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## G

### `get`

```
template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## H

### `handled`

```
                } else {
                    static_assert(false, "Some case not handled!");
                }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `here`

```
    if (source_type.type() != LogicalType::kEmbedding) {
        UnrecoverableError(fmt::format("Type here is expected as Embedding, but actually it i...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## I

### `IdxT`

```

template <typename IdxT, typename SourceType>
void EmbeddingTryCastToSparseImpl(const EmbeddingT &source,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `IndexType`

```
    if (target_info->DataType() != EmbeddingDataType::kElemBit) {
        UnrecoverableError(fmt::format("No support data type: {}", EmbeddingType::Em...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `IntegerT`

```
        case EmbeddingDataType::kElemInt32: {
            return BindEmbeddingCast<IntegerT>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `IntegerTryCastToFixlen`

```
            for (size_t i = 0; i < len; ++i) {
                if (!IntegerTryCastToFixlen::Run(source[i], target[i])) {
                    return fa...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `InvalidDataType`

```
            if (!inserted) {
                RecoverableError(Status::InvalidDataType());
            }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `idx_set`

```
    {
        std::unordered_set<IdxT> idx_set;
        const auto *source_ptr = reinterpret_cast<const SourceType *>(source.ptr);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `import`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:embedding_cast;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:embedding_cast;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `infinity_exception`

```
import :integer_cast;
import :infinity_exception;
import :status;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `inline`

```

export inline BoundCastFunc BindEmbeddingCast(const DataType &source, const DataType &target) {
    if (source.type() == LogicalType::kEmbedding && t...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `insert`

```
            }
            auto [_, inserted] = idx_set.insert(static_cast<IdxT>(source_ptr[i]));
            if (!inserted) {
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `inserted`

```
            }
            auto [_, inserted] = idx_set.insert(static_cast<IdxT>(source_ptr[i]));
            if (!inserted) {
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `integer_cast`

```
import :float_cast;
import :integer_cast;
import :infinity_exception;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import embedding_info;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `is_same`

```
    static inline bool Run(const SourceElemType *source, TargetElemType *target, size_t len) {
        if constexpr (std::is_same_v<TargetElemType, bo...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `is_same_v`

```
    static inline bool Run(const SourceElemType *source, TargetElemType *target, size_t len) {
        if constexpr (std::is_same_v<TargetElemType, bo...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `knn_expr`

```
import sparse_info;
import knn_expr;
import data_type;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `LOG_TRACE`

```

    LOG_TRACE(fmt::format("EmbeddingInfo Dimension: {}", embedding_info->Dimension()));

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `LogicalType`

```
export inline BoundCastFunc BindEmbeddingCast(const DataType &source, const DataType &target) {
    if (source.type() == LogicalType::kEmbedding && ta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `len`

```

export struct EmbeddingTryCastToFixlen;
struct EmbeddingTryCastToVarlen;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## M

### `MultiVector`

```
    }
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kMultiVector) {
        return BoundCastFunc(&ColumnVectorCast...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `MultiVectorT`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kMultiVector) {
        return BoundCastFunc(&ColumnVectorCast::TryC...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `make_unique`

```
        const auto target_size = (source_embedding_dim + 7) / 8;
        auto target_tmp_ptr = std::make_unique<char[]>(target_size);
        auto src...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `make_unique_for_overwrite`

```
        const auto target_size = source_embedding_dim * sizeof(TargetValueType);
        auto target_tmp_ptr = std::make_unique_for_overwrite<TargetVa...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `module`

```

export module infinity_core:embedding_cast;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## N

### `Not`

```
    if (source.type() != LogicalType::kEmbedding || target.type() != LogicalType::kEmbedding) {
        Status status = Status::NotSupportedTypeConver...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `NotSupportedTypeConversion`

```
    if (source.type() != LogicalType::kEmbedding || target.type() != LogicalType::kEmbedding) {
        Status status = Status::NotSupportedTypeConver...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `nnz_`

```

    target.nnz_ = source_dim;
    if constexpr (std::is_same_v<IdxT, SourceType>) {
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `nullptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `ptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupportedTypeConversion(source.ToString(), target.ToString());
        RecoverableError(status);
    }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Run`

```
    template <typename SourceElemType, typename TargetElemType>
    static inline bool Run(const SourceElemType *source, TargetElemType *target, size_...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `reinterpret_cast`

```
            }
            auto *dst = reinterpret_cast<u8 *>(target);
            std::fill_n(dst, (len + 7) / 8, 0);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `return`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kVarchar) {
        return BoundCastFunc(&ColumnVectorCast::TryCastC...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `SetMultiVector`

```
export void ColumnVectorSetResult(MultiVectorT &target, auto &&...args) {
    ColumnVector::SetMultiVector(target, std::forward<decltype(args)>(args)....
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `SetTensor`

```

export void ColumnVectorSetResult(TensorT &target, auto &&...args) { ColumnVector::SetTensor(target, std::forward<decltype(args)>(args)...); }

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `SmallIntT`

```
        case EmbeddingDataType::kElemInt16: {
            return BindEmbeddingCast<SmallIntT>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Some`

```
                } else {
                    static_assert(false, "Some case not handled!");
                }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `SourceElemType`

```

template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `SourceType`

```
struct EmbeddingTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, const DataTyp...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `SourceValueType`

```

template <typename TargetValueType, typename SourceValueType>
void EmbeddingTryCastToTensorMultiVectorImpl(const EmbeddingT &source,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `SparseInfo`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kSparse) {
        auto *sparse_info = static_cast<const SparseInfo ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `SparseT`

```
        if (sparse_info->DataType() == EmbeddingDataType::kElemBit) {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlenW...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Status`

```
    if (source.type() != LogicalType::kEmbedding || target.type() != LogicalType::kEmbedding) {
        Status status = Status::NotSupportedTypeConver...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `should`

```
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("Tensor / MultiVector colum...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `size`

```
    template <typename SourceElemType, typename TargetElemType>
    static inline bool Run(const SourceElemType *source, TargetElemType *target, size_...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `size_t`

```
    template <typename SourceElemType, typename TargetElemType>
    static inline bool Run(const SourceElemType *source, TargetElemType *target, size_...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `sizeof`

```
        const auto source_size =
            std::is_same_v<SourceValueType, BooleanT> ? (source_embedding_dim + 7) / 8 : source_embedding_dim * sizeo...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `source`

```

export inline BoundCastFunc BindEmbeddingCast(const DataType &source, const DataType &target) {
    if (source.type() == LogicalType::kEmbedding && t...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `source_dim`

```
                                  ColumnVector *target_vector_ptr) {
    size_t source_dim = source_info->Dimension();
    auto target_max_dim = stati...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `source_embedding_dim`

```
void EmbeddingTryCastToTensorMultiVectorImpl(const EmbeddingT &source,
                                             const size_t source_embedding_dim,...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `source_info`

```
    }
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(t...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `source_ptr`

```
        std::unordered_set<IdxT> idx_set;
        const auto *source_ptr = reinterpret_cast<const SourceType *>(source.ptr);
        for (size_t i = 0...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `source_size`

```
    if constexpr (std::is_same_v<TargetValueType, SourceValueType>) {
        const auto source_size =
            std::is_same_v<SourceValueType, Boo...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `source_type`

```
inline bool EmbeddingTryCastToVarlen::Run(const EmbeddingT &source,
                                          const DataType &source_type,
           ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `span`

```
            std::is_same_v<SourceValueType, BooleanT> ? (source_embedding_dim + 7) / 8 : source_embedding_dim * sizeof(SourceValueType);
        std::...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `sparse`

```
import :default_values;
import :sparse_util;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import knn_expr;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `sparse_util`

```
import :default_values;
import :sparse_util;

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `src`

```
            }
            const auto *src = reinterpret_cast<const u8 *>(source);
            for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `src_ptr`

```
        auto target_tmp_ptr = std::make_unique<char[]>(target_size);
        auto src_ptr = reinterpret_cast<const SourceValueType *>(source.ptr);
   ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `static`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kSparse) {
        auto *sparse_info = static_cast<const SparseInfo ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `static_assert`

```
                } else {
                    static_assert(false, "Some case not handled!");
                }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `static_cast`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kSparse) {
        auto *sparse_info = static_cast<const SparseInfo ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :default_values;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `std`

```
    static inline bool Run(const SourceElemType *source, TargetElemType *target, size_t len) {
        if constexpr (std::is_same_v<TargetElemType, bo...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `string`

```

    std::string res = EmbeddingT::Embedding2String(source, embedding_info->Type(), embedding_info->Dimension());
    vector_ptr->AppendVarcharInner({...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `struct`

```

export struct EmbeddingTryCastToFixlen;
struct EmbeddingTryCastToVarlen;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `support`

```
                            std::is_same_v<SourceElemType, BFloat16T>)) {
                UnrecoverableError(fmt::format("Not support to cast from {} ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `switch`

```
    }
    switch (source_info->Type()) {
        case EmbeddingDataType::kElemBit: {
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## T

### `TargetElemType`

```
struct EmbeddingTryCastToFixlen {
    template <typename SourceElemType, typename TargetElemType>
    static inline bool Run(const SourceElemType *sou...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `TargetT`

```
struct EmbeddingTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, const DataTyp...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `TargetType`

```
struct EmbeddingTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, const DataTyp...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `TargetValueType`

```

template <typename TargetValueType, typename SourceValueType>
void EmbeddingTryCastToTensorMultiVectorImpl(const EmbeddingT &source,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Tensor`

```
    }
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kTensor) {
        return BoundCastFunc(&ColumnVectorCast::Try...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `TensorT`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kTensor) {
        return BoundCastFunc(&ColumnVectorCast::TryCastCo...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `TinyIntT`

```
        case EmbeddingDataType::kElemInt8: {
            return BindEmbeddingCast<TinyIntT>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `ToString`

```
    if (source.type() != LogicalType::kEmbedding || target.type() != LogicalType::kEmbedding) {
        Status status = Status::NotSupportedTypeConver...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `TryCastColumnVectorEmbedding`

```
        case EmbeddingDataType::kElemBit: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorEmbedding<SourceElemType, BooleanT,...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `TryCastColumnVectorToVarlenWithType`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kVarchar) {
        return BoundCastFunc(&ColumnVectorCast::TryCastC...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Type`

```

template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `TypeToString`

```
                UnrecoverableError(fmt::format("Not support to cast from {} to {}",
                                               DataType::TypeToStr...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target`

```
template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);

```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_embedding_dim`

```
    const auto source_embedding_dim = embedding_info->Dimension();
    const auto target_embedding_dim = target_embedding_info->Dimension();
    if (s...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_embedding_info`

```
    const auto embedding_info = static_cast<const EmbeddingInfo *>(source_type.type_info().get());
    const auto target_embedding_info = static_cast<...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_info`

```
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(target....
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_max_dim`

```
    size_t source_dim = source_info->Dimension();
    auto target_max_dim = static_cast<SourceType>(target_info->Dimension());
    {
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_size`

```
        static_assert(sizeof(bool) == 1);
        const auto target_size = (source_embedding_dim + 7) / 8;
        auto target_tmp_ptr = std::make_uni...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_tensor_num`

```
    }
    const auto target_tensor_num = source_embedding_dim / target_embedding_dim;
    target.embedding_num_ = target_tensor_num;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_tmp_ptr`

```
        const auto target_size = (source_embedding_dim + 7) / 8;
        auto target_tmp_ptr = std::make_unique<char[]>(target_size);
        auto src...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_type`

```
                                          VarcharT &target,
                                          const DataType &target_type,
                   ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `target_vector_ptr`

```
                                             auto &target,
                                             ColumnVector *target_vector_ptr) {
    using T...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `template`

```

template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `tensor`

```
            std::is_same_v<SourceValueType, BooleanT> ? (source_embedding_dim + 7) / 8 : source_embedding_dim * sizeof(SourceValueType);
        std::...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `tensor_data`

```
            std::is_same_v<SourceValueType, BooleanT> ? (source_embedding_dim + 7) / 8 : source_embedding_dim * sizeof(SourceValueType);
        std::...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `true`

```
            }
            return true;
        } else if constexpr (std::is_same_v<SourceElemType, bool>) {
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `type_info`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kSparse) {
        auto *sparse_info = static_cast<const SparseInfo ...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `typename`

```

template <typename SourceElemType>
BoundCastFunc BindEmbeddingCast(const EmbeddingInfo *target);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Unreachable`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `UnrecoverableError`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `u8`

```
        case EmbeddingDataType::kElemUInt8: {
            return BindEmbeddingCast<u8>(target_info);
        }
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `unordered_set`

```
    {
        std::unordered_set<IdxT> idx_set;
        const auto *source_ptr = reinterpret_cast<const SourceType *>(source.ptr);
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `using`

```
                                             ColumnVector *target_vector_ptr) {
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## V

### `VarcharT`

```
    if (source.type() == LogicalType::kEmbedding && target.type() == LogicalType::kVarchar) {
        return BoundCastFunc(&ColumnVectorCast::TryCastC...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `VectorBuffer`

```
    target.embedding_num_ = target_tensor_num;
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        Unrecoverab...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `VectorBufferType`

```
    target.embedding_num_ = target_tensor_num;
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        Unrecoverab...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :bound_cast_func;
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `vector_ptr`

```
                                          const DataType &target_type,
                                          ColumnVector *vector_ptr) {
    if (s...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `void`

```

export void ColumnVectorSetResult(TensorT &target, auto &&...args) { ColumnVector::SetTensor(target, std::forward<decltype(args)>(args)...); }

```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
