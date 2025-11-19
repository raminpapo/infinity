# Keywords Index: array_cast_impl.cpp

**Source:** `src/function/cast/array_cast_impl.cpp`
**Total Keywords:** 192

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `AppendValue`

```
            for (u64 i = 0; i < job_size; ++i) {
                src_elem_column_vector->AppendValue(src_elems[next_job_idx + i]);
            }
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Array`

```

struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `ArrayInfo`

```
        // non-empty array, need to cast each element
        const auto &src_elem_type = dynamic_cast<const ArrayInfo *>(src_value.type().type_info()...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `ArrayInfoCanConvertTo`

```

bool ArrayInfoCanConvertTo(const ArrayInfo *left, const ArrayInfo *right) {
    const auto &left_elem_type = left->ElemType();
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `ArrayT`

```

struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `ArrayTryCastToArray`

```

struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `any`

```
    if (left_elem_type.type() == LogicalType::kInvalid) {
        // empty array type can convert to any non-empty array type
        return true;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `array`

```

module infinity_core:array_cast.impl;

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `array_cast`

```

module infinity_core:array_cast.impl;

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `array_info`

```
import data_type;
import array_info;

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `auto`

```
    }
    const auto src_value = source_vector_ptr->GetArrayValue(source);
    if (src_value.type() != source_type) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `BindArrayCast`

```

BoundCastFunc BindArrayCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kArray || target.type() != Logica...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `BoundCastFunc`

```

BoundCastFunc BindArrayCast(const DataType &source, const DataType &target) {
    if (source.type() != LogicalType::kArray || target.type() != Logica...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `bool`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `bound_cast_func`

```
import :vector_buffer;
import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `buffer_`

```
                                              ColumnVector *target_vector_ptr) {
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType:...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `buffer_type_`

```
                                              ColumnVector *target_vector_ptr) {
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType:...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `CastFunction`

```
        }
        const auto cast_func = CastFunction::GetBoundFunc(src_elem_type, target_elem_type);
        const auto src_elem_type_ptr = std::make...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `CastParameters`

```
            cast_elem_column_vector->Initialize(ColumnVectorType::kFlat, DEFAULT_VECTOR_SIZE);
            CastParameters cast_parameters;
           ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `ColumnVector`

```
                    const DataType &source_type,
                    const ColumnVector *source_vector_ptr,
                    TargetT &target,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `ColumnVectorCast`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<ArrayT, ArrayT, ArrayTryCastToArray>);
}
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `ColumnVectorType`

```
            auto src_elem_column_vector = std::make_shared<ColumnVector>(src_elem_type_ptr);
            src_elem_column_vector->Initialize(ColumnVect...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `can`

```
    if (left_elem_type.type() == LogicalType::kInvalid) {
        // empty array type can convert to any non-empty array type
        return true;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `cast`

```

module infinity_core:array_cast.impl;

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `cast_elem_column_vector`

```
            }
            auto cast_elem_column_vector = std::make_shared<ColumnVector>(target_elem_type_ptr);
            cast_elem_column_vector->In...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `cast_func`

```
import :vector_buffer;
import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `cast_function`

```
import :value;
import :cast_function;
import :default_values;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `cast_parameters`

```
            cast_elem_column_vector->Initialize(ColumnVectorType::kFlat, DEFAULT_VECTOR_SIZE);
            CastParameters cast_parameters;
           ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `catch`

```
        return true;
    } catch (...) {
        // cast failed
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `code`

```
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unreachable code");
        return false;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `column`

```
import :array_cast;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `column_vector`

```
import :array_cast;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `column_vector_cast`

```
import :bound_cast_func;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `const`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `convert`

```
    if (left_elem_type.type() == LogicalType::kInvalid) {
        // empty array type can convert to any non-empty array type
        return true;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
        for (u64 next_job_idx = 0; next_job_idx < num_elements;) {
            const u64 job_size = std::min(num_elements - next_job_idx, static_cast<...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `DataType`

```
    static bool Run(const SourceT &source,
                    const DataType &source_type,
                    const ColumnVector *source_vector_ptr,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `DataTypeMismatch`

```
    if (!ArrayInfoCanConvertTo(source_info, target_info)) {
        RecoverableError(Status::DataTypeMismatch(source.ToString(), target.ToString()));
...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import array_info;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `default_values`

```
import :cast_function;
import :default_values;
import :bound_cast_func;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `dynamic_cast`

```
        // non-empty array, need to cast each element
        const auto &src_elem_type = dynamic_cast<const ArrayInfo *>(src_value.type().type_info()...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## E

### `ElemType`

```
        // non-empty array, need to cast each element
        const auto &src_elem_type = dynamic_cast<const ArrayInfo *>(src_value.type().type_info()...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Error`

```
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unreachable code");
        return false;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `each`

```
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unreachable code");
        return false;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `element`

```
    const auto &src_elems = src_value.GetArray();
    std::vector<Value> result_elements;
    if (!src_elems.empty()) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `emplace_back`

```
            for (u64 i = 0; i < job_size; ++i) {
                result_elements.emplace_back(cast_elem_column_vector->GetValueByIndex(i));
          ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `empty`

```
    std::vector<Value> result_elements;
    if (!src_elems.empty()) {
        // non-empty array, need to cast each element
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `error`

```
    if (src_value.type() != source_type) {
        UnrecoverableError(fmt::format("Source Array type error: expected {}, got {}.", source_type.ToStrin...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `expected`

```
    if (src_value.type() != source_type) {
        UnrecoverableError(fmt::format("Source Array type error: expected {}, got {}.", source_type.ToStrin...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## F

### `failed`

```
    } catch (...) {
        // cast failed
        return false;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `false`

```
        UnrecoverableError("Unreachable code");
        return false;
    }
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `fmt`

```
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("Array column vector should...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `format`

```
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("Array column vector should...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `function`

```
import :value;
import :cast_function;
import :default_values;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## G

### `GetArray`

```
    }
    const auto src_value = source_vector_ptr->GetArrayValue(source);
    if (src_value.type() != source_type) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `GetArrayValue`

```
    }
    const auto src_value = source_vector_ptr->GetArrayValue(source);
    if (src_value.type() != source_type) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `GetBoundFunc`

```
        }
        const auto cast_func = CastFunction::GetBoundFunc(src_elem_type, target_elem_type);
        const auto src_elem_type_ptr = std::make...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `GetValueByIndex`

```
            for (u64 i = 0; i < job_size; ++i) {
                result_elements.emplace_back(cast_elem_column_vector->GetValueByIndex(i));
          ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `get`

```
struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `got`

```
    if (src_value.type() != source_type) {
        UnrecoverableError(fmt::format("Source Array type error: expected {}, got {}.", source_type.ToStrin...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Initialize`

```
            auto src_elem_column_vector = std::make_shared<ColumnVector>(src_elem_type_ptr);
            src_elem_column_vector->Initialize(ColumnVect...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `import`

```

import :array_cast;
import :column_vector;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:array_cast.impl;

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:array_cast.impl;

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_vector_cast;
import :infinity_exception;
import :value;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## J

### `job_size`

```
        for (u64 next_job_idx = 0; next_job_idx < num_elements;) {
            const u64 job_size = std::min(num_elements - next_job_idx, static_cast<...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `LogicalType`

```
    }
    if (left_elem_type.type() == LogicalType::kInvalid) {
        // empty array type can convert to any non-empty array type
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `left`

```

bool ArrayInfoCanConvertTo(const ArrayInfo *left, const ArrayInfo *right) {
    const auto &left_elem_type = left->ElemType();
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `left_elem_type`

```
bool ArrayInfoCanConvertTo(const ArrayInfo *left, const ArrayInfo *right) {
    const auto &left_elem_type = left->ElemType();
    const auto &right_e...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## M

### `MakeArray`

```
    }
    const auto result_value = Value::MakeArray(std::move(result_elements), target_type.type_info());
    target_vector_ptr->SetArrayValue(target...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `make_shared`

```
        const auto cast_func = CastFunction::GetBoundFunc(src_elem_type, target_elem_type);
        const auto src_elem_type_ptr = std::make_shared<Da...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `min`

```
        for (u64 next_job_idx = 0; next_job_idx < num_elements;) {
            const u64 job_size = std::min(num_elements - next_job_idx, static_cast<...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `module`

```

module infinity_core:array_cast.impl;

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `move`

```
    }
    const auto result_value = Value::MakeArray(std::move(result_elements), target_type.type_info());
    target_vector_ptr->SetArrayValue(target...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## N

### `NotSupportedTypeConversion`

```
    if (source.type() != LogicalType::kArray || target.type() != LogicalType::kArray) {
        RecoverableError(Status::NotSupportedTypeConversion(so...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `need`

```
    if (!src_elems.empty()) {
        // non-empty array, need to cast each element
        const auto &src_elem_type = dynamic_cast<const ArrayInfo *...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `next_job_idx`

```
        const u64 num_elements = src_elems.size();
        for (u64 next_job_idx = 0; next_job_idx < num_elements;) {
            const u64 job_size =...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `non`

```
    if (!src_elems.empty()) {
        // non-empty array, need to cast each element
        const auto &src_elem_type = dynamic_cast<const ArrayInfo *...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `num_elements`

```
        const auto target_elem_type_ptr = std::make_shared<DataType>(target_elem_type);
        const u64 num_elements = src_elems.size();
        for...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (source.type() != LogicalType::kArray || target.type() != LogicalType::kArray) {
        RecoverableError(Status::NotSupportedTypeConversion(so...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Run`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `result_elements`

```
    const auto &src_elems = src_value.GetArray();
    std::vector<Value> result_elements;
    if (!src_elems.empty()) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `result_value`

```
    }
    const auto result_value = Value::MakeArray(std::move(result_elements), target_type.type_info());
    target_vector_ptr->SetArrayValue(target...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `return`

```
        UnrecoverableError("Unreachable code");
        return false;
    }
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `right_elem_type`

```
    const auto &left_elem_type = left->ElemType();
    const auto &right_elem_type = right->ElemType();
    if (left_elem_type == right_elem_type) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `SetArrayValue`

```
    const auto result_value = Value::MakeArray(std::move(result_elements), target_type.type_info());
    target_vector_ptr->SetArrayValue(target, resu...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Source`

```
struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `SourceT`

```
struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Status`

```
    if (source.type() != LogicalType::kArray || target.type() != LogicalType::kArray) {
        RecoverableError(Status::NotSupportedTypeConversion(so...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `same`

```
            // no need to cast
            UnrecoverableError("Error: source and target element types are the same. No need to cast.");
        }
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `should`

```
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType::kVarBuffer) {
        UnrecoverableError(fmt::format("Array column vector should...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `size`

```
        const auto target_elem_type_ptr = std::make_shared<DataType>(target_elem_type);
        const u64 num_elements = src_elems.size();
        for...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `source`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `source_info`

```
    }
    const auto *source_info = static_cast<const ArrayInfo *>(source.type_info().get());
    const auto *target_info = static_cast<const ArrayInf...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `source_type`

```
    static bool Run(const SourceT &source,
                    const DataType &source_type,
                    const ColumnVector *source_vector_ptr,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `source_vector_ptr`

```
                    const DataType &source_type,
                    const ColumnVector *source_vector_ptr,
                    TargetT &target,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `src_elem_column_vector`

```
            const u64 job_size = std::min(num_elements - next_job_idx, static_cast<u64>(DEFAULT_VECTOR_SIZE));
            auto src_elem_column_vector...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `src_elem_type`

```
        // non-empty array, need to cast each element
        const auto &src_elem_type = dynamic_cast<const ArrayInfo *>(src_value.type().type_info()...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `src_elem_type_ptr`

```
        const auto cast_func = CastFunction::GetBoundFunc(src_elem_type, target_elem_type);
        const auto src_elem_type_ptr = std::make_shared<Da...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `src_elems`

```
    }
    const auto &src_elems = src_value.GetArray();
    std::vector<Value> result_elements;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `src_value`

```
    }
    const auto src_value = source_vector_ptr->GetArrayValue(source);
    if (src_value.type() != source_type) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `static`

```
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
                    const DataType &source_type,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `static_cast`

```
        for (u64 next_job_idx = 0; next_job_idx < num_elements;) {
            const u64 job_size = std::min(num_elements - next_job_idx, static_cast<...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `status`

```
import :bound_cast_func;
import :status;

```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `std`

```
    const auto &src_elems = src_value.GetArray();
    std::vector<Value> result_elements;
    if (!src_elems.empty()) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `struct`

```

struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## T

### `TargetT`

```
struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `ToString`

```
    if (src_value.type() != source_type) {
        UnrecoverableError(fmt::format("Source Array type error: expected {}, got {}.", source_type.ToStrin...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `TryCastColumnVectorVarlenWithType`

```
    }
    return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorVarlenWithType<ArrayT, ArrayT, ArrayTryCastToArray>);
}
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `target`

```
                    const ColumnVector *source_vector_ptr,
                    TargetT &target,
                    const DataType &target_type,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `target_elem_type`

```
        const auto &src_elem_type = dynamic_cast<const ArrayInfo *>(src_value.type().type_info().get())->ElemType();
        const auto &target_elem_t...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `target_elem_type_ptr`

```
        const auto src_elem_type_ptr = std::make_shared<DataType>(src_elem_type);
        const auto target_elem_type_ptr = std::make_shared<DataType>...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `target_info`

```
    const auto *source_info = static_cast<const ArrayInfo *>(source.type_info().get());
    const auto *target_info = static_cast<const ArrayInfo *>(t...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `target_type`

```
                    TargetT &target,
                    const DataType &target_type,
                    ColumnVector *target_vector_ptr) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `target_vector_ptr`

```
                    const DataType &target_type,
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unreachable code")...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `template`

```
struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `true`

```
    target_vector_ptr->SetArrayValue(target, result_value);
    return true;
}
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `try`

```
    }
    // try cast element type
    try {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `type_info`

```
        // non-empty array, need to cast each element
        const auto &src_elem_type = dynamic_cast<const ArrayInfo *>(src_value.type().type_info()...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `typename`

```
struct ArrayTryCastToArray {
    template <typename SourceT, typename TargetT>
    static bool Run(const SourceT &source,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Unreachable`

```
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unreachable code");
        return false;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `UnrecoverableError`

```
                    ColumnVector *target_vector_ptr) {
        UnrecoverableError("Unreachable code");
        return false;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `u64`

```
        const auto target_elem_type_ptr = std::make_shared<DataType>(target_elem_type);
        const u64 num_elements = src_elems.size();
        for...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## V

### `Value`

```
    }
    const auto src_value = source_vector_ptr->GetArrayValue(source);
    if (src_value.type() != source_type) {
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `VectorBuffer`

```
                                              ColumnVector *target_vector_ptr) {
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType:...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `VectorBufferType`

```
                                              ColumnVector *target_vector_ptr) {
    if (target_vector_ptr->buffer_->buffer_type_ != VectorBufferType:...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `value`

```
import :infinity_exception;
import :value;
import :cast_function;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `vector`

```
import :array_cast;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :bound_cast_func;
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](array_cast_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
