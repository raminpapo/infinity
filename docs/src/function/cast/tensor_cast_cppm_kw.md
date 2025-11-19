# Keywords Index: tensor_cast.cppm

**Source:** `src/function/cast/tensor_cast.cppm`
**Total Keywords:** 196

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `args`

```
                                         const EmbeddingDataType emb_data_type,
                                         const auto... args) {
    swi...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `auto`

```
    }
    const auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    const auto target_info = static_cast<const Embedd...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `BFloat16T`

```
        case EmbeddingDataType::kElemBFloat16: {
            TensorTryCastToTensorMultiVectorFun<BFloat16T, T...>(source, source_vector_ptr, target, t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `BigIntT`

```
        case EmbeddingDataType::kElemInt64: {
            TensorTryCastToTensorMultiVectorFun<BigIntT, T...>(source, source_vector_ptr, target, target...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `BindTensorCast`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `BooleanT`

```
        ColumnVectorSetResult(target, target_vector_ptr->buffer_.get(), raw_data, target_embedding_info);
    } else if constexpr (std::is_same_v<Targ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `BoundCastFunc`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `basic`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `between`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `bool`

```
    } else if constexpr (std::is_same_v<TargetValueType, BooleanT>) {
        static_assert(sizeof(bool) == 1);
        const auto target_size = (sour...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `bound_cast_func`

```
import :vector_buffer;
import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `break`

```
            TensorTryCastToTensorMultiVectorFun<BooleanT, T...>(source, source_vector_ptr, target, target_vector_ptr, args...);
            break;
   ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `buffer_`

```

    auto [raw_data, embedding_num] = ColumnVector::GetTensor(source, source_vector_ptr->buffer_.get(), source_embedding_info);
    size_t source_tota...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `buffer_type_`

```
            const auto target_embedding_info = static_cast<const EmbeddingInfo *>(target_type.type_info().get());
            if (target_vector_ptr->b...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `ColumnVector`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<TensorT, TensorT, TensorTryCastToTensorMultiVector>);
}
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `ColumnVectorCast`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<TensorT, TensorT, TensorTryCastToTensorMultiVector>);
}
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `ColumnVectorSetResult`

```
    if constexpr (std::is_same_v<TargetValueType, SourceValueType>) {
        ColumnVectorSetResult(target, target_vector_ptr->buffer_.get(), raw_data...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `case`

```
    switch (emb_data_type) {
        case EmbeddingDataType::kElemBit: {
            TensorTryCastToTensorMultiVectorFun<BooleanT, T...>(source, sourc...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:tensor_cast;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `char`

```
        const auto target_size = (source_total_dim + 7) / 8;
        auto target_tmp_ptr = std::make_unique<char[]>(target_size);
        auto src_ptr...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `code`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `column`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `column_vector`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `column_vector_cast`

```
import :bound_cast_func;
import :column_vector_cast;
import :float_cast;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `const`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `constexpr`

```
    size_t source_total_dim = source_embedding_info->Dimension() * embedding_num;
    if constexpr (std::is_same_v<TargetValueType, SourceValueType>) ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## D

### `DataType`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `DataTypeMismatch`

```
    if (source_info->Dimension() != target_info->Dimension()) {
        RecoverableError(Status::DataTypeMismatch(source.ToString(), target.ToString()...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Dimension`

```
    const auto target_info = static_cast<const EmbeddingInfo *>(target.type_info().get());
    if (source_info->Dimension() != target_info->Dimension(...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `DoubleT`

```
        case EmbeddingDataType::kElemDouble: {
            TensorTryCastToTensorMultiVectorFun<DoubleT, T...>(source, source_vector_ptr, target, targe...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `data`

```
import knn_expr;
import data_type;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `data_type`

```
import knn_expr;
import data_type;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `decay_t`

```
                                          ColumnVector *target_vector_ptr) {
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(std...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `decltype`

```
                                          ColumnVector *target_vector_ptr) {
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(std...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :embedding_cast;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `dimension`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## E

### `EmbeddingDataType`

```
                                         ColumnVector *target_vector_ptr,
                                         const EmbeddingDataType emb_data_ty...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `EmbeddingInfo`

```
    }
    const auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    const auto target_info = static_cast<const Embedd...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `EmbeddingTryCastToFixlen`

```
        auto target_tmp_ptr = std::make_unique_for_overwrite<TargetValueType[]>(source_total_dim);
        if (!EmbeddingTryCastToFixlen::Run(reinterp...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `else`

```
        ColumnVectorSetResult(target, target_vector_ptr->buffer_.get(), raw_data, target_embedding_info);
    } else if constexpr (std::is_same_v<Targ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `emb_data_type`

```
                                         ColumnVector *target_vector_ptr,
                                         const EmbeddingDataType emb_data_ty...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `embedding_cast`

```
import :default_values;
import :embedding_cast;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import knn_expr;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `embedding_num`

```

    auto [raw_data, embedding_num] = ColumnVector::GetTensor(source, source_vector_ptr->buffer_.get(), source_embedding_info);
    size_t source_tota...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `export`

```

export module infinity_core:tensor_cast;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## F

### `Failed`

```
                                           source_total_dim)) {
            UnrecoverableError(fmt::format("Failed to cast from tensor with type {} to...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Float16T`

```
        case EmbeddingDataType::kElemFloat16: {
            TensorTryCastToTensorMultiVectorFun<Float16T, T...>(source, source_vector_ptr, target, tar...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `FloatT`

```
        case EmbeddingDataType::kElemFloat: {
            TensorTryCastToTensorMultiVectorFun<FloatT, T...>(source, source_vector_ptr, target, target_...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `false`

```
            UnrecoverableError("Unreachable case");
            return false;
        }
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `float_cast`

```
import :column_vector_cast;
import :float_cast;
import :integer_cast;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `fmt`

```
                                           source_total_dim)) {
            UnrecoverableError(fmt::format("Failed to cast from tensor with type {} to...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `format`

```
                                           source_total_dim)) {
            UnrecoverableError(fmt::format("Failed to cast from tensor with type {} to...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `from`

```
                                           source_total_dim)) {
            UnrecoverableError(fmt::format("Failed to cast from tensor with type {} to...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## G

### `GetTensor`

```

    auto [raw_data, embedding_num] = ColumnVector::GetTensor(source, source_vector_ptr->buffer_.get(), source_embedding_info);
    size_t source_tota...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `get`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `IntegerT`

```
        case EmbeddingDataType::kElemInt32: {
            TensorTryCastToTensorMultiVectorFun<IntegerT, T...>(source, source_vector_ptr, target, targe...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `import`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:tensor_cast;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:tensor_cast;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `infinity_exception`

```
import :integer_cast;
import :infinity_exception;
import :status;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `inline`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `integer_cast`

```
import :float_cast;
import :integer_cast;
import :infinity_exception;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import embedding_info;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `is_same_v`

```
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(std::is_same_v<TargetT, TensorT> || std::is_same_v<TargetT, MultiVectorT>);
    ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `knn_expr`

```
import embedding_info;
import knn_expr;
import data_type;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `LogicalType`

```
    // now we only support cast between two tensors of the same basic dimension
    if (source.type() != LogicalType::kTensor || (target.type() != Log...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## M

### `MultiVectorT`

```
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(std::is_same_v<TargetT, TensorT> || std::is_same_v<TargetT, MultiVectorT>);
    ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `make_unique`

```
        const auto target_size = (source_total_dim + 7) / 8;
        auto target_tmp_ptr = std::make_unique<char[]>(target_size);
        auto src_ptr...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `make_unique_for_overwrite`

```
        const auto target_size = source_total_dim * sizeof(TargetValueType);
        auto target_tmp_ptr = std::make_unique_for_overwrite<TargetValueT...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `module`

```

export module infinity_core:tensor_cast;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## N

### `NotSupportedTypeConversion`

```
    if (source.type() != LogicalType::kTensor || (target.type() != LogicalType::kTensor && target.type() != LogicalType::kMultiVector)) {
        Reco...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `now`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `only`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## R

### `RecoverableError`

```
    if (source.type() != LogicalType::kTensor || (target.type() != LogicalType::kTensor && target.type() != LogicalType::kMultiVector)) {
        Reco...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Run`

```
        auto target_tmp_ptr = std::make_unique_for_overwrite<TargetValueType[]>(source_total_dim);
        if (!EmbeddingTryCastToFixlen::Run(reinterp...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `raw_data`

```

    auto [raw_data, embedding_num] = ColumnVector::GetTensor(source, source_vector_ptr->buffer_.get(), source_embedding_info);
    size_t source_tota...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `reinterpret_cast`

```
        auto target_tmp_ptr = std::make_unique<char[]>(target_size);
        auto src_ptr = reinterpret_cast<const SourceValueType *>(raw_data.data())...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `return`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<TensorT, TensorT, TensorTryCastToTensorMultiVector>);
}
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `SmallIntT`

```
        case EmbeddingDataType::kElemInt16: {
            TensorTryCastToTensorMultiVectorFun<SmallIntT, T...>(source, source_vector_ptr, target, targ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `SourceT`

```
struct TensorTryCastToTensorMultiVector {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `SourceValueType`

```

template <typename TargetValueType, typename SourceValueType>
void TensorTryCastToTensorMultiVectorImpl(const TensorT &source,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Status`

```
    if (source.type() != LogicalType::kTensor || (target.type() != LogicalType::kTensor && target.type() != LogicalType::kMultiVector)) {
        Reco...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `same`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `should`

```
            if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
                UnrecoverableError(fmt::format("Tensor col...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `size_t`

```
    auto [raw_data, embedding_num] = ColumnVector::GetTensor(source, source_vector_ptr->buffer_.get(), source_embedding_info);
    size_t source_total...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `sizeof`

```
    } else if constexpr (std::is_same_v<TargetValueType, BooleanT>) {
        static_assert(sizeof(bool) == 1);
        const auto target_size = (sour...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `source`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `source_embedding_info`

```
    static_assert(std::is_same_v<TargetT, TensorT> || std::is_same_v<TargetT, MultiVectorT>);
    const auto *source_embedding_info = static_cast<cons...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `source_info`

```
    }
    const auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    const auto target_info = static_cast<const Embedd...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `source_total_dim`

```
    auto [raw_data, embedding_num] = ColumnVector::GetTensor(source, source_vector_ptr->buffer_.get(), source_embedding_info);
    size_t source_total...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `source_type`

```
    static bool Run(const SourceT &source,
                    const DataType &source_type,
                    const ColumnVector *source_vector_ptr,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `source_vector_ptr`

```
void TensorTryCastToTensorMultiVectorImpl(const TensorT &source,
                                          const ColumnVector *source_vector_ptr,
    ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `span`

```
                              target_vector_ptr->buffer_.get(),
                              std::span<const char>(target_tmp_ptr.get(), target_size)...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `src_ptr`

```
        auto target_tmp_ptr = std::make_unique<char[]>(target_size);
        auto src_ptr = reinterpret_cast<const SourceValueType *>(raw_data.data())...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `static`

```
    }
    const auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    const auto target_info = static_cast<const Embedd...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `static_assert`

```
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(std::is_same_v<TargetT, TensorT> || std::is_same_v<TargetT, MultiVectorT>);
    ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `static_cast`

```
    }
    const auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    const auto target_info = static_cast<const Embedd...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :default_values;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `std`

```
                                          ColumnVector *target_vector_ptr) {
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(std...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `struct`

```

struct TensorTryCastToTensorMultiVector;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `support`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `switch`

```
                                         const auto... args) {
    switch (emb_data_type) {
        case EmbeddingDataType::kElemBit: {
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## T

### `TargetT`

```
                                          ColumnVector *target_vector_ptr) {
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(std...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TargetValueType`

```

template <typename TargetValueType, typename SourceValueType>
void TensorTryCastToTensorMultiVectorImpl(const TensorT &source,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Tensor`

```

struct TensorTryCastToTensorMultiVector;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TensorT`

```

struct TensorTryCastToTensorMultiVector;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TensorTryCastToTensorImpl`

```
export template <typename TargetValueType, typename SourceValueType>
void TensorTryCastToTensorImpl(const TensorT &source, const ColumnVector *source_...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TensorTryCastToTensorMultiVector`

```

struct TensorTryCastToTensorMultiVector;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TensorTryCastToTensorMultiVectorFun`

```
template <typename... T>
void TensorTryCastToTensorMultiVectorFun(const TensorT &source,
                                         const ColumnVector *...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TensorTryCastToTensorMultiVectorImpl`

```
template <typename TargetValueType, typename SourceValueType>
void TensorTryCastToTensorMultiVectorImpl(const TensorT &source,
                       ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TinyIntT`

```
        case EmbeddingDataType::kElemInt8: {
            TensorTryCastToTensorMultiVectorFun<TinyIntT, T...>(source, source_vector_ptr, target, target...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `ToString`

```
    if (source.type() != LogicalType::kTensor || (target.type() != LogicalType::kTensor && target.type() != LogicalType::kMultiVector)) {
        Reco...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TryCastColumnVectorVarlenWithType`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<TensorT, TensorT, TensorTryCastToTensorMultiVector>);
}
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Type`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `TypeToString`

```
            UnrecoverableError(fmt::format("Failed to cast from tensor with type {} to tensor with type {}",
                                         ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `target`

```

export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of t...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `target_embedding_info`

```
    const auto *source_embedding_info = static_cast<const EmbeddingInfo *>(source_vector_ptr->data_type()->type_info().get());
    const auto *target_...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `target_info`

```
    const auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    const auto target_info = static_cast<const EmbeddingInf...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `target_size`

```
        static_assert(sizeof(bool) == 1);
        const auto target_size = (source_total_dim + 7) / 8;
        auto target_tmp_ptr = std::make_unique<...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `target_tmp_ptr`

```
        const auto target_size = (source_total_dim + 7) / 8;
        auto target_tmp_ptr = std::make_unique<char[]>(target_size);
        auto src_ptr...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `target_type`

```
                    TargetT &target,
                    const DataType &target_type,
                    ColumnVector *target_vector_ptr) {
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `target_vector_ptr`

```
                                          auto &target,
                                          ColumnVector *target_vector_ptr) {
    using TargetT...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `template`

```

template <typename TargetValueType, typename SourceValueType>
void TensorTryCastToTensorMultiVectorImpl(const TensorT &source,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `tensor`

```

export module infinity_core:tensor_cast;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `tensor_cast`

```

export module infinity_core:tensor_cast;

```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `tensors`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `true`

```
                                                  target_embedding_info->Type());
            return true;
        } else {
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `two`

```
export inline BoundCastFunc BindTensorCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensors of th...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `type_info`

```
    }
    const auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    const auto target_info = static_cast<const Embedd...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `typename`

```

template <typename TargetValueType, typename SourceValueType>
void TensorTryCastToTensorMultiVectorImpl(const TensorT &source,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Unreachable`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `UnrecoverableError`

```
                                           source_total_dim)) {
            UnrecoverableError(fmt::format("Failed to cast from tensor with type {} to...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `using`

```
                                          ColumnVector *target_vector_ptr) {
    using TargetT = std::decay_t<decltype(target)>;
    static_assert(std...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## V

### `VectorBuffer`

```
            const auto target_embedding_info = static_cast<const EmbeddingInfo *>(target_type.type_info().get());
            if (target_vector_ptr->b...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `VectorBufferType`

```
            const auto target_embedding_info = static_cast<const EmbeddingInfo *>(target_type.type_info().get());
            if (target_vector_ptr->b...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `vector`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :bound_cast_func;
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `void`

```
template <typename TargetValueType, typename SourceValueType>
void TensorTryCastToTensorMultiVectorImpl(const TensorT &source,
                       ...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tensor_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
