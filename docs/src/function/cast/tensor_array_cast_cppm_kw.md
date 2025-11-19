# Keywords Index: tensor_array_cast.cppm

**Source:** `src/function/cast/tensor_array_cast.cppm`
**Total Keywords:** 182

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `arrays`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `auto`

```
    }
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(t...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `BFloat16T`

```
        case EmbeddingDataType::kElemBFloat16: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, BFloat16T>(basic_embedding_dim,
    ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `BigIntT`

```
        case EmbeddingDataType::kElemInt64: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, BigIntT>(basic_embedding_dim, source, s...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `BindTensorArrayCast`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `BooleanT`

```
        case EmbeddingDataType::kElemBit: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, BooleanT>(basic_embedding_dim, source, so...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `BoundCastFunc`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `basic`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `basic_embedding_dim`

```
template <typename TargetValueType, typename SourceValueType>
void TensorArrayTryCastToTensorArrayImpl(const u32 basic_embedding_dim,
                ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `between`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `bool`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `bound_cast_func`

```
import :vector_buffer;
import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `break`

```
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, BooleanT>(basic_embedding_dim, source, source_vector_ptr, target, target_vector_ptr);...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `buffer_`

```
                                         ColumnVector *target_vector_ptr) {
    const std::vector<TensorT> &source_tensors = ColumnVector::GetTensorAr...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `buffer_type_`

```
    }
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("TensorArray column v...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `ColumnVector`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<TensorArrayT, TensorArrayT, TensorArrayTryCastToTensorArray>);
}
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `ColumnVectorCast`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<TensorArrayT, TensorArrayT, TensorArrayTryCastToTensorArray>);
}
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `case`

```
    switch (src_type) {
        case EmbeddingDataType::kElemBit: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, BooleanT>(basic_e...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:tensor_array_cast;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `code`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `column`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `column_vector`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `column_vector_cast`

```
import :bound_cast_func;
import :column_vector_cast;
import :float_cast;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `const`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## D

### `DataType`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `DataTypeMismatch`

```
    if (source_info->Dimension() != target_info->Dimension()) {
        RecoverableError(Status::DataTypeMismatch(source.ToString(), target.ToString()...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Dimension`

```
    auto target_info = static_cast<const EmbeddingInfo *>(target.type_info().get());
    if (source_info->Dimension() != target_info->Dimension()) {
 ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `DoubleT`

```
        case EmbeddingDataType::kElemDouble: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, DoubleT>(basic_embedding_dim, source, ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `data`

```
import knn_expr;
import data_type;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `data_type`

```
import knn_expr;
import data_type;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :embedding_cast;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `dimension`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `dst_type`

```
                                        TensorArrayT &target,
                                        const EmbeddingDataType dst_type,
              ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## E

### `EmbeddingDataType`

```
                                         const TensorArrayT &source,
                                         const EmbeddingDataType src_type,
      ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `EmbeddingInfo`

```
    }
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(t...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `embedding_cast`

```
import :default_values;
import :embedding_cast;
import :tensor_cast;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `embedding_info`

```
import internal_types;
import embedding_info;
import knn_expr;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `export`

```

export module infinity_core:tensor_array_cast;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## F

### `Float16T`

```
        case EmbeddingDataType::kElemFloat16: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, Float16T>(basic_embedding_dim, source...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `FloatT`

```
        case EmbeddingDataType::kElemFloat: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, FloatT>(basic_embedding_dim, source, so...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `false`

```
        UnrecoverableError("Unreachable case");
        return false;
    }
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `float_cast`

```
import :column_vector_cast;
import :float_cast;
import :integer_cast;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `fmt`

```
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("TensorArray column vector ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `format`

```
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("TensorArray column vector ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## G

### `GetTensorArrayMeta`

```
                                         ColumnVector *target_vector_ptr) {
    const std::vector<TensorT> &source_tensors = ColumnVector::GetTensorAr...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `get`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `IntegerT`

```
        case EmbeddingDataType::kElemInt32: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, IntegerT>(basic_embedding_dim, source, ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `import`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:tensor_array_cast;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:tensor_array_cast;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `infinity_exception`

```
import :integer_cast;
import :infinity_exception;
import :status;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `inline`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `integer_cast`

```
import :float_cast;
import :integer_cast;
import :infinity_exception;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import embedding_info;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `knn_expr`

```
import embedding_info;
import knn_expr;
import data_type;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `LogicalType`

```
    // now we only support cast between two tensor-arrays of the same basic dimension
    if (source.type() != LogicalType::kTensorArray || target.typ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `module`

```

export module infinity_core:tensor_array_cast;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## N

### `NotSupportedTypeConversion`

```
    if (source.type() != LogicalType::kTensorArray || target.type() != LogicalType::kTensorArray) {
        RecoverableError(Status::NotSupportedTypeC...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `now`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `only`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## R

### `RecoverableError`

```
    if (source.type() != LogicalType::kTensorArray || target.type() != LogicalType::kTensorArray) {
        RecoverableError(Status::NotSupportedTypeC...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Run`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `return`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<TensorArrayT, TensorArrayT, TensorArrayTryCastToTensorArray>);
}
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `SetTensorArrayMeta`

```
    }
    ColumnVector::SetTensorArrayMeta(target, target_vector_ptr->buffer_.get(), {target_tensors.data(), tensor_num});
}
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `SmallIntT`

```
        case EmbeddingDataType::kElemInt16: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, SmallIntT>(basic_embedding_dim,
       ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `SourceT`

```
struct TensorArrayTryCastToTensorArray {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `SourceValueType`

```

template <typename TargetValueType, typename SourceValueType>
void TensorArrayTryCastToTensorArrayImpl(const u32 basic_embedding_dim,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Status`

```
    if (source.type() != LogicalType::kTensorArray || target.type() != LogicalType::kTensorArray) {
        RecoverableError(Status::NotSupportedTypeC...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `same`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `should`

```
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("TensorArray column vector ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `size`

```
    const std::vector<TensorT> &source_tensors = ColumnVector::GetTensorArrayMeta(source, source_vector_ptr->buffer_.get());
    size_t tensor_num = s...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `size_t`

```
    const std::vector<TensorT> &source_tensors = ColumnVector::GetTensorArrayMeta(source, source_vector_ptr->buffer_.get());
    size_t tensor_num = s...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `source`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `source_embedding_dim`

```
    const EmbeddingInfo *target_embedding_info = (EmbeddingInfo *)(target_type.type_info().get());
    const auto source_embedding_dim = source_embedd...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `source_embedding_info`

```
                                                                      ColumnVector *target_vector_ptr) {
    const EmbeddingInfo *source_embedding_inf...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `source_info`

```
    }
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(t...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `source_tensors`

```
                                         ColumnVector *target_vector_ptr) {
    const std::vector<TensorT> &source_tensors = ColumnVector::GetTensorAr...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `source_type`

```
    static bool Run(const SourceT &source,
                    const DataType &source_type,
                    ColumnVector *source_vector_ptr,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `source_vector_ptr`

```
                                         const TensorArrayT &source,
                                         const ColumnVector *source_vector_ptr,
 ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `src_type`

```
                                         const TensorArrayT &source,
                                         const EmbeddingDataType src_type,
      ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `static`

```
    }
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(t...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `static_cast`

```
    }
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(t...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :default_values;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `std`

```
                                         ColumnVector *target_vector_ptr) {
    const std::vector<TensorT> &source_tensors = ColumnVector::GetTensorAr...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `struct`

```

struct TensorArrayTryCastToTensorArray;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `support`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `switch`

```
                                         ColumnVector *target_vector_ptr) {
    switch (src_type) {
        case EmbeddingDataType::kElemBit: {
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## T

### `TargetT`

```
struct TensorArrayTryCastToTensorArray {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TargetValueType`

```

template <typename TargetValueType, typename SourceValueType>
void TensorArrayTryCastToTensorArrayImpl(const u32 basic_embedding_dim,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TensorArray`

```

struct TensorArrayTryCastToTensorArray;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TensorArrayT`

```

struct TensorArrayTryCastToTensorArray;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TensorArrayTryCastToTensorArray`

```

struct TensorArrayTryCastToTensorArray;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TensorArrayTryCastToTensorArrayFun`

```

void TensorArrayTryCastToTensorArrayFun(const u32 basic_embedding_dim,
                                        const TensorArrayT &source,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TensorArrayTryCastToTensorArrayImpl`

```
template <typename TargetValueType, typename SourceValueType>
void TensorArrayTryCastToTensorArrayImpl(const u32 basic_embedding_dim,
                ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TensorT`

```
                                         ColumnVector *target_vector_ptr) {
    const std::vector<TensorT> &source_tensors = ColumnVector::GetTensorAr...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TensorTryCastToTensorImpl`

```
    for (size_t i = 0; i < tensor_num; ++i) {
        TensorTryCastToTensorImpl<TargetValueType, SourceValueType>(source_tensors.data()[i],
          ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TinyIntT`

```
        case EmbeddingDataType::kElemInt8: {
            TensorArrayTryCastToTensorArrayImpl<TargetValueType, TinyIntT>(basic_embedding_dim, source, s...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `ToString`

```
    if (source.type() != LogicalType::kTensorArray || target.type() != LogicalType::kTensorArray) {
        RecoverableError(Status::NotSupportedTypeC...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `TryCastColumnVectorVarlenWithType`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<TensorArrayT, TensorArrayT, TensorArrayTryCastToTensorArray>);
}
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Type`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `target`

```

export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `target_embedding_dim`

```
    const auto source_embedding_dim = source_embedding_info->Dimension();
    const auto target_embedding_dim = target_embedding_info->Dimension();
  ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `target_embedding_info`

```
    const EmbeddingInfo *source_embedding_info = (EmbeddingInfo *)(source_type.type_info().get());
    const EmbeddingInfo *target_embedding_info = (E...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `target_info`

```
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(target....
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `target_tensors`

```
    size_t tensor_num = source_tensors.size();
    std::vector<TensorT> target_tensors(tensor_num);
    for (size_t i = 0; i < tensor_num; ++i) {
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `target_type`

```
                    TargetT &target,
                    const DataType &target_type,
                    ColumnVector *target_vector_ptr) {
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `target_vector_ptr`

```
                                         TensorArrayT &target,
                                         ColumnVector *target_vector_ptr) {
    const s...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `template`

```

template <typename TargetValueType, typename SourceValueType>
void TensorArrayTryCastToTensorArrayImpl(const u32 basic_embedding_dim,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `tensor`

```

export module infinity_core:tensor_array_cast;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `tensor_array_cast`

```

export module infinity_core:tensor_array_cast;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `tensor_cast`

```
import :embedding_cast;
import :tensor_cast;

```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `tensor_num`

```
    const std::vector<TensorT> &source_tensors = ColumnVector::GetTensorArrayMeta(source, source_vector_ptr->buffer_.get());
    size_t tensor_num = s...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `true`

```
                                       target_vector_ptr);
    return true;
}
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `two`

```
export inline BoundCastFunc BindTensorArrayCast(const DataType &source, const DataType &target) {
    // now we only support cast between two tensor-a...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `type_info`

```
    }
    auto source_info = static_cast<const EmbeddingInfo *>(source.type_info().get());
    auto target_info = static_cast<const EmbeddingInfo *>(t...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `typename`

```

template <typename TargetValueType, typename SourceValueType>
void TensorArrayTryCastToTensorArrayImpl(const u32 basic_embedding_dim,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Unreachable`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `UnrecoverableError`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Unreachable code");
        }
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `u32`

```
template <typename TargetValueType, typename SourceValueType>
void TensorArrayTryCastToTensorArrayImpl(const u32 basic_embedding_dim,
                ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## V

### `VectorBuffer`

```
    }
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("TensorArray column v...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `VectorBufferType`

```
    }
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("TensorArray column v...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `vector`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :bound_cast_func;
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `void`

```
template <typename TargetValueType, typename SourceValueType>
void TensorArrayTryCastToTensorArrayImpl(const u32 basic_embedding_dim,
                ...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tensor_array_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
