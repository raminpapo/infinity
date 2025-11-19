# Keywords Index: column_vector_cast.cppm

**Source:** `src/function/cast/column_vector_cast.cppm`
**Total Keywords:** 165

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `all_converted_`

```
    bool strict_{false};
    bool all_converted_{true};
    ColumnVector *source_column_vector_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `auto`

```

        auto *data_ptr = (ColumnVectorCastData *)(state_ptr);
        // This convert is failed
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `Bitmask`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `bool`

```
struct ColumnVectorCastData {
    explicit ColumnVectorCastData(bool strict,
                                  ColumnVector *source_column_vector_ptr,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `bound_cast_func`

```
import :roaring_bitmap;
import :bound_cast_func;
import :unary_operator;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `CastParameters`

```
                                           size_t count,
                                           CastParameters &parameters) {
        ColumnVector...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `CharT`

```
struct TryCastValueWithType {
    // Now, this class is used to cast value to CharT
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `ColumnVector`

```

struct ColumnVectorCastData {
    explicit ColumnVectorCastData(bool strict,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `ColumnVectorCast`

```

struct ColumnVectorCastData {
    explicit ColumnVectorCastData(bool strict,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `ColumnVectorCastData`

```

struct ColumnVectorCastData {
    explicit ColumnVectorCastData(bool strict,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:column_vector_cast;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `cast_data_ptr`

```
    inline static void Execute(const SourceValueType &input, TargetValueType &result, Bitmask *nulls_ptr, size_t idx, void *, void *state_ptr) {
     ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `class`

```
struct TryCastValueWithType {
    // Now, this class is used to cast value to CharT
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `column_vector`

```

export module infinity_core:column_vector_cast;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `column_vector_cast`

```

export module infinity_core:column_vector_cast;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `const`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `convert`

```
    bool strict_{false};
    bool all_converted_{true};
    ColumnVector *source_column_vector_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `count`

```
                                           std::shared_ptr<ColumnVector> &result,
                                           size_t count,
           ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## D

### `DataType`

```
                                  ColumnVector *target_column_vector_ptr,
                                  DataType source_type,
                    ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `data_ptr`

```

        auto *data_ptr = (ColumnVectorCastData *)(state_ptr);
        // This convert is failed
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `dim`

```
    template <typename SourceElemType, typename TargetElemType>
    inline static void Execute(const SourceElemType *input, TargetElemType *result, si...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## E

### `EmbeddingUnaryOperator`

```
        ColumnVectorCastData input(parameters.strict, source.get(), target.get(), *source->data_type(), *target->data_type());
        EmbeddingUnaryO...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `Execute`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `embedding_unary_operator`

```
import :unary_operator;
import :embedding_unary_operator;
import :null_value;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `explicit`

```
struct ColumnVectorCastData {
    explicit ColumnVectorCastData(bool strict,
                                  ColumnVector *source_column_vector_ptr,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `export`

```

export module infinity_core:column_vector_cast;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## F

### `failed`

```
        auto *data_ptr = (ColumnVectorCastData *)(state_ptr);
        // This convert is failed
        data_ptr->all_converted_ = false;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `false`

```
    DataType target_type_{LogicalType::kInvalid};
    bool strict_{false};
    bool all_converted_{true};
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `fmt`

```
        auto *cast_data_ptr = (ColumnVectorCastData *)(state_ptr);
        // LOG_INFO(fmt::format("{}, {}", cast_data_ptr->source_type_.ToString(), c...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `format`

```
        auto *cast_data_ptr = (ColumnVectorCastData *)(state_ptr);
        // LOG_INFO(fmt::format("{}, {}", cast_data_ptr->source_type_.ToString(), c...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## G

### `GenericTryCastColumnVector`

```
    template <class SourceType, class TargetType, class Operator>
    static bool GenericTryCastColumnVector(const std::shared_ptr<ColumnVector> &sour...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `get`

```
                                  ColumnVector *source_column_vector_ptr,
                                  ColumnVector *target_column_vector_ptr,
  ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `idx`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `import`

```

import :column_vector;
import :roaring_bitmap;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:column_vector_cast;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:column_vector_cast;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `inline`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `input`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `is`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `LOG_INFO`

```
        auto *cast_data_ptr = (ColumnVectorCastData *)(state_ptr);
        // LOG_INFO(fmt::format("{}, {}", cast_data_ptr->source_type_.ToString(), c...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `LOG_TRACE`

```
        auto *cast_data_ptr = (ColumnVectorCastData *)(state_ptr);
        //        LOG_TRACE("{}, {}", cast_data_ptr->source_type_.ToString(), cast_...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `LogicalType`

```

    DataType source_type_{LogicalType::kInvalid};
    DataType target_type_{LogicalType::kInvalid};
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `module`

```

export module infinity_core:column_vector_cast;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `move`

```
                                  DataType target_type)
        : source_type_(std::move(source_type)), target_type_(std::move(target_type)), strict_(...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## N

### `Now`

```
struct TryCastValueWithType {
    // Now, this class is used to cast value to CharT
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `NullValue`

```
        nulls_ptr->SetFalse(idx);
        result = NullValue<TargetValueType>();

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `null_value`

```
import :embedding_unary_operator;
import :null_value;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `nullptr`

```
    bool all_converted_{true};
    ColumnVector *source_column_vector_ptr_{nullptr};
    ColumnVector *target_column_vector_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `nulls_ptr`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## O

### `Operator`

```

template <typename Operator>
struct TryCastValue {
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## P

### `parameters`

```
                                           size_t count,
                                           CastParameters &parameters) {
        ColumnVector...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## R

### `Run`

```
    inline static void Execute(const SourceValueType &input, TargetValueType &result, Bitmask *nulls_ptr, size_t idx, void *, void *state_ptr) {
     ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `result`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `result_ref_`

```
        //        data_ptr->target_type_  =
        //        data_ptr->result_ref_
    }
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `return`

```
        if (Operator::template Run<SourceValueType, TargetValueType>(std::move(input), result)) {
            return;
        }
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `roaring_bitmap`

```
import :column_vector;
import :roaring_bitmap;
import :bound_cast_func;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `SetEmbeddingNullValue`

```

        SetEmbeddingNullValue(result, dim);

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `SetFalse`

```

        nulls_ptr->SetFalse(idx);
        result = NullValue<TargetValueType>();
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `SourceElemType`

```
struct TryCastValueEmbedding {
    template <typename SourceElemType, typename TargetElemType>
    inline static void Execute(const SourceElemType *in...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `SourceType`

```

    template <class SourceType, class TargetType, class Operator>
    static bool GenericTryCastColumnVector(const std::shared_ptr<ColumnVector> &sou...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `SourceValueType`

```
struct TryCastValue {
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, T...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `shared_ptr`

```
    template <class SourceType, class TargetType, class Operator>
    static bool GenericTryCastColumnVector(const std::shared_ptr<ColumnVector> &sour...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `size_t`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `source`

```
    explicit ColumnVectorCastData(bool strict,
                                  ColumnVector *source_column_vector_ptr,
                             ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `source_column_vector_ptr`

```
    explicit ColumnVectorCastData(bool strict,
                                  ColumnVector *source_column_vector_ptr,
                             ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `source_column_vector_ptr_`

```
        : source_type_(std::move(source_type)), target_type_(std::move(target_type)), strict_(strict),
          source_column_vector_ptr_(source_colu...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `source_type`

```
                                  ColumnVector *target_column_vector_ptr,
                                  DataType source_type,
                    ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `source_type_`

```
                                  DataType target_type)
        : source_type_(std::move(source_type)), target_type_(std::move(target_type)), strict_(...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `state_ptr`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `static`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `std`

```
                                  DataType target_type)
        : source_type_(std::move(source_type)), target_type_(std::move(target_type)), strict_(...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `strict`

```
struct ColumnVectorCastData {
    explicit ColumnVectorCastData(bool strict,
                                  ColumnVector *source_column_vector_ptr,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `strict_`

```
                                  DataType target_type)
        : source_type_(std::move(source_type)), target_type_(std::move(target_type)), strict_(...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `struct`

```

struct ColumnVectorCastData {
    explicit ColumnVectorCastData(bool strict,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## T

### `TargetElemType`

```
struct TryCastValueEmbedding {
    template <typename SourceElemType, typename TargetElemType>
    inline static void Execute(const SourceElemType *in...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TargetType`

```

    template <class SourceType, class TargetType, class Operator>
    static bool GenericTryCastColumnVector(const std::shared_ptr<ColumnVector> &sou...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TargetValueType`

```
struct TryCastValue {
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, T...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `This`

```
        auto *data_ptr = (ColumnVectorCastData *)(state_ptr);
        // This convert is failed
        data_ptr->all_converted_ = false;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `ToString`

```
        auto *cast_data_ptr = (ColumnVectorCastData *)(state_ptr);
        //        LOG_TRACE("{}, {}", cast_data_ptr->source_type_.ToString(), cast_...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastColumnVector`

```
    template <class SourceType, class TargetType, class Operator>
    static bool GenericTryCastColumnVector(const std::shared_ptr<ColumnVector> &sour...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastColumnVectorEmbedding`

```
    template <class SourceElemType, class TargetElemType, class Operator>
    inline static bool TryCastColumnVectorEmbedding(const std::shared_ptr<Co...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastColumnVectorToVarlen`

```
    template <class SourceType, class TargetType, class Operator>
    inline static bool TryCastColumnVectorToVarlen(const std::shared_ptr<ColumnVecto...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastColumnVectorToVarlenWithType`

```
    template <class SourceType, class TargetType, class Operator>
    inline static bool TryCastColumnVectorToVarlenWithType(const std::shared_ptr<Col...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastColumnVectorVarlenWithType`

```
    template <class SourceType, class TargetType, class Operator>
    inline static bool TryCastColumnVectorVarlenWithType(const std::shared_ptr<Colum...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastColumnVectorWithType`

```
    template <class SourceType, class TargetType, class Operator>
    inline static bool TryCastColumnVectorWithType(const std::shared_ptr<ColumnVecto...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastValue`

```
template <typename Operator>
struct TryCastValue {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastValueEmbedding`

```
template <typename Operator>
struct TryCastValueEmbedding {
    template <typename SourceElemType, typename TargetElemType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastValueToVarlen`

```
template <typename Operator>
struct TryCastValueToVarlen {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastValueToVarlenWithType`

```
template <typename Operator>
struct TryCastValueToVarlenWithType {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastValueWithType`

```
template <typename Operator>
struct TryCastValueWithType {
    // Now, this class is used to cast value to CharT
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastVarlenColumnVector`

```
    template <class SourceType, class TargetType, class Operator>
    inline static bool TryCastVarlenColumnVector(const std::shared_ptr<ColumnVector>...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastVarlenToValue`

```
template <typename Operator>
struct TryCastVarlenToValue {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `TryCastVarlenWithTypeToVarlenWithType`

```
template <typename Operator>
struct TryCastVarlenWithTypeToVarlenWithType {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `target`

```
                                  ColumnVector *source_column_vector_ptr,
                                  ColumnVector *target_column_vector_ptr,
  ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `target_column_vector_ptr`

```
                                  ColumnVector *source_column_vector_ptr,
                                  ColumnVector *target_column_vector_ptr,
  ...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `target_column_vector_ptr_`

```
        : source_type_(std::move(source_type)), target_type_(std::move(target_type)), strict_(strict),
          source_column_vector_ptr_(source_colu...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `target_type`

```
                                  DataType source_type,
                                  DataType target_type)
        : source_type_(std::move(sourc...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `target_type_`

```
                                  DataType target_type)
        : source_type_(std::move(source_type)), target_type_(std::move(target_type)), strict_(...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `template`

```

template <typename Operator>
struct TryCastValue {
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `true`

```
    bool strict_{false};
    bool all_converted_{true};
    ColumnVector *source_column_vector_ptr_{nullptr};
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `typename`

```

template <typename Operator>
struct TryCastValue {
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## U

### `UnaryOperator`

```
        ColumnVectorCastData input(parameters.strict, source.get(), result.get(), *source->data_type(), *result->data_type());
        UnaryOperator::...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `unary_operator`

```
import :bound_cast_func;
import :unary_operator;
import :embedding_unary_operator;
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `used`

```
struct TryCastValueWithType {
    // Now, this class is used to cast value to CharT
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `value`

```
import :embedding_unary_operator;
import :null_value;

```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `void`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(const SourceValueType &input, TargetValueType &result...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_vector_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
