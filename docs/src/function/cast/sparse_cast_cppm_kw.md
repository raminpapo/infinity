# Keywords Index: sparse_cast.cppm

**Source:** `src/function/cast/sparse_cast.cppm`
**Total Keywords:** 205

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `AppendSparse`

```
        if constexpr (std::is_same_v<TargetIndiceType, SourceIndiceType>) {
            target.file_offset_ = tgt_vec_buffer->AppendSparse(source_spar...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `auto`

```
    std::sort(idx.begin(), idx.end(), [&old_sparse_ref](size_t i, size_t j) { return old_sparse_ref.indices_[i] < old_sparse_ref.indices_[j]; });
    ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `BFloat16T`

```
        case EmbeddingDataType::kElemBFloat16: {
            SparseTryCastToSparseFunT3<TargetValueType, TargetIndiceType, BFloat16T>(source_info,
   ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `BigIntT`

```
        case EmbeddingDataType::kElemInt64: {
            SparseTryCastToSparseFunT4<TargetValueType, TargetIndiceType, SourceValueType, BigIntT>(sour...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `BindSparseCast`

```

export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target....
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `BooleanT`

```
        std::unique_ptr<TargetValueType[]> target_value_tmp_ptr = nullptr;
        if constexpr (!std::is_same_v<TargetValueType, BooleanT>) {
       ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `BoundCastFunc`

```

export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target....
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `begin`

```
    std::vector<size_t> idx(old_sparse_ref.nnz_);
    std::iota(idx.begin(), idx.end(), 0);
    std::sort(idx.begin(), idx.end(), [&old_sparse_ref](si...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `bool`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `bound_cast_func`

```

import :bound_cast_func;
import :status;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `break`

```
                                                                                                     target_vector_ptr);
            break;
        }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `buffer_`

```
                                                                                                        source,
                                      ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `buffer_type_`

```
    }
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("Sparse column vector...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `ColumnVector`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<SparseT, SparseT, SparseTryCastToSparse>);
}
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `ColumnVectorCast`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<SparseT, SparseT, SparseTryCastToSparse>);
}
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `case`

```
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unexpected case");
        return false;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `code`

```
        default: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `column`

```
import :infinity_exception;
import :column_vector_cast;
import :column_vector;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector_cast;
import :column_vector;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `column_vector_cast`

```
import :infinity_exception;
import :column_vector_cast;
import :column_vector;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `const`

```

export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target....
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `constexpr`

```

    if constexpr (std::is_same_v<TargetValueType, SourceValueType>) {
        if constexpr (std::is_same_v<TargetIndiceType, SourceIndiceType>) {
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## D

### `DataType`

```

export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target....
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `DataTypeMismatch`

```
    if (source_dim > target_dim) {
        RecoverableError(Status::DataTypeMismatch(source_type.ToString(), target_type.ToString()));
    }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Dimension`

```
    const auto *target_info = static_cast<const SparseInfo *>(target_type.type_info().get());
    size_t source_dim = source_info->Dimension();
    si...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `DoubleT`

```
        case EmbeddingDataType::kElemDouble: {
            SparseTryCastToSparseFunT3<TargetValueType, TargetIndiceType, DoubleT>(source_info,
       ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `data_`

```

import data_type;
import logical_type;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Invalid source index type");
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## E

### `EmbeddingDataType`

```
    switch (source_info->IndexType()) {
        case EmbeddingDataType::kElemInt8: {
            SparseTryCastToSparseFunT4<TargetValueType, TargetInd...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `EmbeddingTryCastToFixlen`

```
            auto target_indice_tmp_ptr = std::make_unique_for_overwrite<TargetIndiceType[]>(source_nnz);
            if (!EmbeddingTryCastToFixlen::Ru...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `else`

```
            target.file_offset_ = tgt_vec_buffer->AppendSparse(source_sparse_ref);
        } else {
            auto target_indice_tmp_ptr = std::make...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `embedding_cast`

```
import :vector_buffer;
import :embedding_cast;
import :sparse_util;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `end`

```
    std::vector<size_t> idx(old_sparse_ref.nnz_);
    std::iota(idx.begin(), idx.end(), 0);
    std::sort(idx.begin(), idx.end(), [&old_sparse_ref](si...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `export`

```

export module infinity_core:sparse_cast;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## F

### `Fail`

```
            if (!EmbeddingTryCastToFixlen::Run(source_sparse_ref.indices_, target_indice_tmp_ptr.get(), source_nnz)) {
                UnrecoverableEr...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Float16T`

```
        case EmbeddingDataType::kElemFloat16: {
            SparseTryCastToSparseFunT3<TargetValueType, TargetIndiceType, Float16T>(source_info,
     ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `FloatT`

```
        case EmbeddingDataType::kElemFloat: {
            SparseTryCastToSparseFunT3<TargetValueType, TargetIndiceType, FloatT>(source_info,
         ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `false`

```
        UnrecoverableError("Unexpected case");
        return false;
    }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `file_offset_`

```
    if (source_nnz == 0) {
        target.file_offset_ = -1;
        return;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `fmt`

```
            if (!EmbeddingTryCastToFixlen::Run(source_sparse_ref.indices_, target_indice_tmp_ptr.get(), source_nnz)) {
                UnrecoverableEr...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `format`

```
            if (!EmbeddingTryCastToFixlen::Run(source_sparse_ref.indices_, target_indice_tmp_ptr.get(), source_nnz)) {
                UnrecoverableEr...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `from`

```
            if (!EmbeddingTryCastToFixlen::Run(source_sparse_ref.indices_, target_indice_tmp_ptr.get(), source_nnz)) {
                UnrecoverableEr...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## G

### `GetSparse`

```
    SparseVecRef<SourceValueType, SourceIndiceType> source_sparse_ref =
        src_vec_buffer->template GetSparse<SourceValueType, SourceIndiceType>(...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `get`

```

export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target....
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `IndexType`

```
                                ColumnVector *target_vector_ptr) {
    switch (source_info->IndexType()) {
        case EmbeddingDataType::kElemInt8: ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `IntegerT`

```
        case EmbeddingDataType::kElemInt32: {
            SparseTryCastToSparseFunT4<TargetValueType, TargetIndiceType, SourceValueType, IntegerT>(sou...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError("Invalid source index type");
        }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `i32`

```
    auto new_indices = std::make_unique_for_overwrite<SourceIndiceType[]>(old_sparse_ref.nnz_);
    for (i32 i = 0; i < old_sparse_ref.nnz_; ++i) {
  ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `idx`

```
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValueType, SourceIndiceType> old_sparse_ref) {
    std::vector<size_t...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `import`

```

import :bound_cast_func;
import :status;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `index`

```
        default: {
            UnrecoverableError("Invalid source index type");
        }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `indices_`

```
    std::iota(idx.begin(), idx.end(), 0);
    std::sort(idx.begin(), idx.end(), [&old_sparse_ref](size_t i, size_t j) { return old_sparse_ref.indices_...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:sparse_cast;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:sparse_cast;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :column_vector_cast;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `inline`

```

export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target....
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `iota`

```
    std::vector<size_t> idx(old_sparse_ref.nnz_);
    std::iota(idx.begin(), idx.end(), 0);
    std::sort(idx.begin(), idx.end(), [&old_sparse_ref](si...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `is_same_v`

```

    if constexpr (std::is_same_v<TargetValueType, SourceValueType>) {
        if constexpr (std::is_same_v<TargetIndiceType, SourceIndiceType>) {
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `LogicalType`

```
export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target.t...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import sparse_info;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## M

### `make_unique_for_overwrite`

```
    std::sort(idx.begin(), idx.end(), [&old_sparse_ref](size_t i, size_t j) { return old_sparse_ref.indices_[i] < old_sparse_ref.indices_[j]; });
    ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `module`

```

export module infinity_core:sparse_cast;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `move`

```
    }
    return {old_sparse_ref.nnz_, std::move(new_indices), std::move(new_data)};
}
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## N

### `NotSupportedTypeConversion`

```
    if (source.type() != LogicalType::kSparse || target.type() != LogicalType::kSparse) {
        RecoverableError(Status::NotSupportedTypeConversion(...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `new_data`

```
    std::sort(idx.begin(), idx.end(), [&old_sparse_ref](size_t i, size_t j) { return old_sparse_ref.indices_[i] < old_sparse_ref.indices_[j]; });
    ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `new_indices`

```
    auto new_data = std::make_unique_for_overwrite<SourceValueType[]>(old_sparse_ref.nnz_);
    auto new_indices = std::make_unique_for_overwrite<Sour...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `nnz_`

```
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValueType, SourceIndiceType> old_sparse_ref) {
    std::vector<size_t...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `nullptr`

```
    } else {
        std::unique_ptr<TargetValueType[]> target_value_tmp_ptr = nullptr;
        if constexpr (!std::is_same_v<TargetValueType, Boolean...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `old_sparse_ref`

```
template <typename SourceValueType, typename SourceIndiceType>
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValueT...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## R

### `RecoverableError`

```
    if (source.type() != LogicalType::kSparse || target.type() != LogicalType::kSparse) {
        RecoverableError(Status::NotSupportedTypeConversion(...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Run`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `return`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<SparseT, SparseT, SparseTryCastToSparse>);
}
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SmallIntT`

```
        case EmbeddingDataType::kElemInt16: {
            SparseTryCastToSparseFunT4<TargetValueType, TargetIndiceType, SourceValueType, SmallIntT>(so...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SortSourceSparse`

```
template <typename SourceValueType, typename SourceIndiceType>
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValueT...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SourceIndiceType`

```

template <typename SourceValueType, typename SourceIndiceType>
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValue...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SourceT`

```
struct SparseTryCastToSparse {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SourceValueType`

```

template <typename SourceValueType, typename SourceIndiceType>
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValue...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Sparse`

```

struct SparseTryCastToSparse;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseInfo`

```
template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType, typename SourceIndiceType>
void SparseTryCastToSparseFunInner...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseStoreType`

```
    SparseVec<SourceValueType, SourceIndiceType> source_tmp;
    if (target_info->StoreType() == SparseStoreType::kSort && source_info->StoreType() !=...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseT`

```

struct SparseTryCastToSparse;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseTryCastToSparse`

```

struct SparseTryCastToSparse;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseTryCastToSparseFun`

```
template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType, typename SourceIndiceType>
void SparseTryCastToSparseFunInner...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseTryCastToSparseFunInner`

```
template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType, typename SourceIndiceType>
void SparseTryCastToSparseFunInner...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseTryCastToSparseFunT1`

```
template <typename TargetValueType>
void SparseTryCastToSparseFunT1(const SparseInfo *source_info,
                                const SparseT &sour...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseTryCastToSparseFunT2`

```
template <typename TargetValueType, typename TargetIndiceType>
void SparseTryCastToSparseFunT2(const SparseInfo *source_info,
                        ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseTryCastToSparseFunT3`

```
template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType>
void SparseTryCastToSparseFunT3(const SparseInfo *source_info...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseTryCastToSparseFunT4`

```
template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType, typename SourceIndiceType>
void SparseTryCastToSparseFunT4(co...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseVec`

```
template <typename SourceValueType, typename SourceIndiceType>
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValueT...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `SparseVecRef`

```
template <typename SourceValueType, typename SourceIndiceType>
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValueT...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Status`

```
    if (source.type() != LogicalType::kSparse || target.type() != LogicalType::kSparse) {
        RecoverableError(Status::NotSupportedTypeConversion(...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `StoreType`

```
    SparseVec<SourceValueType, SourceIndiceType> source_tmp;
    if (target_info->StoreType() == SparseStoreType::kSort && source_info->StoreType() !=...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `should`

```
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("Sparse column vector shoul...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `size_t`

```
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValueType, SourceIndiceType> old_sparse_ref) {
    std::vector<size_t...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `sort`

```
    std::iota(idx.begin(), idx.end(), 0);
    std::sort(idx.begin(), idx.end(), [&old_sparse_ref](size_t i, size_t j) { return old_sparse_ref.indices_...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source`

```

export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target....
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source_dim`

```
    const auto *target_info = static_cast<const SparseInfo *>(target_type.type_info().get());
    size_t source_dim = source_info->Dimension();
    si...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source_file_offset`

```
                                   VectorBuffer *tgt_vec_buffer) {
    const auto &[source_nnz, source_file_offset] = source;
    target.nnz_ = source...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source_info`

```
template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType, typename SourceIndiceType>
void SparseTryCastToSparseFunInner...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source_nnz`

```
                                   VectorBuffer *tgt_vec_buffer) {
    const auto &[source_nnz, source_file_offset] = source;
    target.nnz_ = source...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source_sparse_ref`

```
    }
    SparseVecRef<SourceValueType, SourceIndiceType> source_sparse_ref =
        src_vec_buffer->template GetSparse<SourceValueType, SourceIndice...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source_tmp`

```
        src_vec_buffer->template GetSparse<SourceValueType, SourceIndiceType>(source_file_offset, source_nnz);
    SparseVec<SourceValueType, SourceIn...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source_type`

```
    static bool Run(const SourceT &source,
                    const DataType &source_type,
                    ColumnVector *source_vector_ptr,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `source_vector_ptr`

```
                    const DataType &source_type,
                    ColumnVector *source_vector_ptr,
                    TargetT &target,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `sparse`

```

export module infinity_core:sparse_cast;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `sparse_cast`

```

export module infinity_core:sparse_cast;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `sparse_info`

```
import logical_type;
import sparse_info;
import internal_types;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `sparse_util`

```
import :embedding_cast;
import :sparse_util;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `src_vec_buffer`

```
                                   const SparseT &source,
                                   const VectorBuffer *src_vec_buffer,
                     ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `static`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `static_cast`

```
            }
            SparseVecRef<TargetValueType, TargetIndiceType> target_sparse_ref{static_cast<i32>(source_nnz),
                            ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `status`

```
import :bound_cast_func;
import :status;
import :infinity_exception;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `std`

```
SparseVec<SourceValueType, SourceIndiceType> SortSourceSparse(SparseVecRef<SourceValueType, SourceIndiceType> old_sparse_ref) {
    std::vector<size_t...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `struct`

```

struct SparseTryCastToSparse;

```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `switch`

```
                                ColumnVector *target_vector_ptr) {
    switch (source_info->IndexType()) {
        case EmbeddingDataType::kElemInt8: ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## T

### `TargetIndiceType`

```

template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType, typename SourceIndiceType>
void SparseTryCastToSparseFunInne...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `TargetT`

```
struct SparseTryCastToSparse {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `TargetValueType`

```

template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType, typename SourceIndiceType>
void SparseTryCastToSparseFunInne...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `TinyIntT`

```
        case EmbeddingDataType::kElemInt8: {
            SparseTryCastToSparseFunT4<TargetValueType, TargetIndiceType, SourceValueType, TinyIntT>(sour...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `ToRef`

```
        source_tmp = SortSourceSparse<SourceValueType, SourceIndiceType>(source_sparse_ref);
        source_sparse_ref = source_tmp.ToRef();
    }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `ToString`

```
    if (source.type() != LogicalType::kSparse || target.type() != LogicalType::kSparse) {
        RecoverableError(Status::NotSupportedTypeConversion(...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `TryCastColumnVectorVarlenWithType`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<SparseT, SparseT, SparseTryCastToSparse>);
}
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `TypeToString`

```
                UnrecoverableError(fmt::format("Fail to case from sparse with idx {} to sparse with idx {}",
                                         ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `target`

```

export inline BoundCastFunc BindSparseCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kSparse || target....
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `target_dim`

```
    size_t source_dim = source_info->Dimension();
    size_t target_dim = target_info->Dimension();
    if (source_dim > target_dim) {
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `target_indice_tmp_ptr`

```
        } else {
            auto target_indice_tmp_ptr = std::make_unique_for_overwrite<TargetIndiceType[]>(source_nnz);
            if (!EmbeddingTr...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `target_info`

```
                                   const VectorBuffer *src_vec_buffer,
                                   const SparseInfo *target_info,
             ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `target_sparse_ref`

```
            }
            SparseVecRef<TargetValueType, TargetIndiceType> target_sparse_ref{static_cast<i32>(source_nnz),
                            ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `target_type`

```
                    TargetT &target,
                    const DataType &target_type,
                    ColumnVector *target_vector_ptr) {
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `target_value_tmp_ptr`

```
    } else {
        std::unique_ptr<TargetValueType[]> target_value_tmp_ptr = nullptr;
        if constexpr (!std::is_same_v<TargetValueType, Boolean...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `target_vector_ptr`

```
                    const DataType &target_type,
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unexpected case");
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `template`

```
struct SparseTryCastToSparse {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `tgt_vec_buffer`

```
                                   SparseT &target,
                                   VectorBuffer *tgt_vec_buffer) {
    const auto &[source_nnz, so...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `true`

```
    SparseTryCastToSparseFun(source_info, source, source_vector_ptr, target_info, target, target_vector_ptr);
    return true;
}
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `type_info`

```
                                ColumnVector *target_vector_ptr) {
    const auto *source_info = static_cast<const SparseInfo *>(source_type.type_info...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `typename`

```
struct SparseTryCastToSparse {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## U

### `Unexpected`

```
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unexpected case");
        return false;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Unimplemented`

```
        case EmbeddingDataType::kElemBit: {
            UnrecoverableError("Unimplemented");
        }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Unreachable`

```
        default: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `UnrecoverableError`

```
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unexpected case");
        return false;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `unique_ptr`

```
    } else {
        std::unique_ptr<TargetValueType[]> target_value_tmp_ptr = nullptr;
        if constexpr (!std::is_same_v<TargetValueType, Boolean...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## V

### `VectorBuffer`

```
                                   const SparseT &source,
                                   const VectorBuffer *src_vec_buffer,
                     ...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `VectorBufferType`

```
    }
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("Sparse column vector...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `vector`

```
import :infinity_exception;
import :column_vector_cast;
import :column_vector;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :embedding_cast;
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `void`

```
template <typename TargetValueType, typename TargetIndiceType, typename SourceValueType, typename SourceIndiceType>
void SparseTryCastToSparseFunInner...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
