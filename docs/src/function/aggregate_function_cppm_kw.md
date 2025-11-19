# Keywords Index: aggregate_function.cppm

**Source:** `src/function/aggregate_function.cppm`
**Total Keywords:** 179

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `AggregateFinalizeFuncType`

```
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<ColumnVector> &)>;
using AggregateFinalizeFuncType = std::function<ch...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `AggregateFunction`

```

export class AggregateFunction : public Function {
public:
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `AggregateInitializeFuncType`

```

using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Col...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `AggregateOperation`

```

class AggregateOperation {
public:
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `AggregateState`

```
public:
    template <typename AggregateState>
    static inline void StateInitialize(const char *state) {
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `AggregateUpdateFuncType`

```
using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Colu...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `according`

```
    static inline void StateUpdate(const char *state, const std::shared_ptr<ColumnVector> &input_column_vector) {
        // Loop execute state update...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `aggregate_function`

```

export module infinity_core:aggregate_function;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `argument_type`

```
    explicit AggregateFunction(std::string name,
                               DataType argument_type,
                               DataType return...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `argument_type_`

```
        : Function(std::move(name), FunctionType::kAggregate), init_func_(std::move(init_func)), update_func_(std::move(update_func)),
          final...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `auto`

```
                size_t row_count = input_column_vector->Size();
                auto *input_ptr = (InputType *)(input_column_vector->data());
        ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `BaseExpression`

```

    void CastArgumentTypes(BaseExpression &input_argument);

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Boolean`

```
            case ColumnVectorType::kCompactBit: {
                if constexpr (!std::is_same_v<InputType, BooleanT>) {
                    Unrecovera...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `BooleanT`

```
            case ColumnVectorType::kCompactBit: {
                if constexpr (!std::is_same_v<InputType, BooleanT>) {
                    Unrecovera...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `base_expression`

```
import :infinity_exception;
import :base_expression;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `break`

```
                }
                break;
            }
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `buffer`

```
import :column_vector;
import :vector_buffer;
import :infinity_exception;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `buffer_`

```
                    BooleanT value;
                    const VectorBuffer *buffer = input_column_vector->buffer_.get();
                    for (size...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `CastArgumentTypes`

```

    void CastArgumentTypes(BaseExpression &input_argument);

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `ColumnVector`

```
using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Colu...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `ColumnVectorType`

```
        switch (input_column_vector->vector_type()) {
            case ColumnVectorType::kCompactBit: {
                if constexpr (!std::is_same_v<...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `case`

```
        switch (input_column_vector->vector_type()) {
            case ColumnVectorType::kCompactBit: {
                if constexpr (!std::is_same_v<...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `char`

```

using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Col...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `class`

```

class AggregateOperation {
public:
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `column`

```
import :function_data;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `column_vector`

```
import :function_data;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `const`

```
using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Colu...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `constexpr`

```
            case ColumnVectorType::kCompactBit: {
                if constexpr (!std::is_same_v<InputType, BooleanT>) {
                    Unrecovera...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `count`

```
                } else {
                    // only for count, min, max
                    size_t row_count = input_column_vector->Size();
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## D

### `DataType`

```
    explicit AggregateFunction(std::string name,
                               DataType argument_type,
                               DataType return...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `data`

```
import :function;
import :function_data;
import :column_vector;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `default`

```
            }
            default: {
                UnrecoverableError("Not implement: Other type");
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `else`

```
                    UnrecoverableError("kCompactBit column vector only support Boolean type");
                } else {
                    // only fo...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `execute`

```
    static inline void StateUpdate(const char *state, const std::shared_ptr<ColumnVector> &input_column_vector) {
        // Loop execute state update...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `explicit`

```
public:
    explicit AggregateFunction(std::string name,
                               DataType argument_type,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `export`

```

export module infinity_core:aggregate_function;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## F

### `Finalize`

```
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<ColumnVector> &)>;
using AggregateFinalizeFuncType = std::function<ch...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Function`

```

export class AggregateFunction : public Function {
public:
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `FunctionType`

```
                               AggregateFinalizeFuncType finalize_func)
        : Function(std::move(name), FunctionType::kAggregate), init_func_(std:...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `finalize_func`

```
                               AggregateUpdateFuncType update_func,
                               AggregateFinalizeFuncType finalize_func)
        : ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `finalize_func_`

```
        : Function(std::move(name), FunctionType::kAggregate), init_func_(std::move(init_func)), update_func_(std::move(update_func)),
          final...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `function`

```

export module infinity_core:aggregate_function;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `function_data`

```
import :function;
import :function_data;
import :column_vector;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## G

### `GetCompactBit`

```
                    for (size_t idx = 0; idx < row_count; ++idx) {
                        value = buffer->GetCompactBit(idx);
                       ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `GetFuncName`

```

    [[nodiscard]] std::string GetFuncName() const { return name_; }

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `get`

```
                    BooleanT value;
                    const VectorBuffer *buffer = input_column_vector->buffer_.get();
                    for (size...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## H

### `Heterogeneous`

```
            }
            case ColumnVectorType::kHeterogeneous: {
                UnrecoverableError("Not implement: Heterogeneous type");
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `InitState`

```

    std::unique_ptr<char[]> InitState() const { return std::make_unique<char[]>(state_size_); }

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Initialize`

```

using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Col...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `InputType`

```

    template <typename AggregateState, typename InputType>
    static inline void StateUpdate(const char *state, const std::shared_ptr<ColumnVector> ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `idx`

```
                    const VectorBuffer *buffer = input_column_vector->buffer_.get();
                    for (size_t idx = 0; idx < row_count; ++idx) ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `implement`

```
            case ColumnVectorType::kHeterogeneous: {
                UnrecoverableError("Not implement: Heterogeneous type");
            }
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `import`

```

import :function;
import :function_data;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `infinity`

```

export module infinity_core:aggregate_function;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:aggregate_function;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `infinity_exception`

```
import :vector_buffer;
import :infinity_exception;
import :base_expression;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `init_func`

```
                               size_t state_size,
                               AggregateInitializeFuncType init_func,
                              ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `init_func_`

```
                               AggregateFinalizeFuncType finalize_func)
        : Function(std::move(name), FunctionType::kAggregate), init_func_(std:...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `inline`

```
    template <typename AggregateState>
    static inline void StateInitialize(const char *state) {
        ((AggregateState *)state)->Initialize();
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `input`

```
    template <typename AggregateState, typename InputType>
    static inline void StateUpdate(const char *state, const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `input_argument`

```

    void CastArgumentTypes(BaseExpression &input_argument);

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `input_column_vector`

```
    template <typename AggregateState, typename InputType>
    static inline void StateUpdate(const char *state, const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `input_ptr`

```
                size_t row_count = input_column_vector->Size();
                auto *input_ptr = (InputType *)(input_column_vector->data());
        ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `input_type`

```
export template <typename AggregateState, typename InputType, typename ResultType>
inline AggregateFunction UnaryAggregate(const std::string &name, co...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `is_same_v`

```
            case ColumnVectorType::kCompactBit: {
                if constexpr (!std::is_same_v<InputType, BooleanT>) {
                    Unrecovera...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `LogicalType`

```
            case ColumnVectorType::kConstant: {
                if (input_column_vector->data_type()->type() == LogicalType::kBoolean) {
             ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Loop`

```
    static inline void StateUpdate(const char *state, const std::shared_ptr<ColumnVector> &input_column_vector) {
        // Loop execute state update...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## M

### `make_unique`

```

    std::unique_ptr<char[]> InitState() const { return std::make_unique<char[]>(state_size_); }

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `match`

```
                    if constexpr (!std::is_same_v<InputType, BooleanT>) {
                        UnrecoverableError("types do not match");
          ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `max`

```
                } else {
                    // only for count, min, max
                    size_t row_count = input_column_vector->Size();
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `min`

```
                } else {
                    // only for count, min, max
                    size_t row_count = input_column_vector->Size();
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `module`

```

export module infinity_core:aggregate_function;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `move`

```
                               AggregateFinalizeFuncType finalize_func)
        : Function(std::move(name), FunctionType::kAggregate), init_func_(std:...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## N

### `Not`

```
            case ColumnVectorType::kHeterogeneous: {
                UnrecoverableError("Not implement: Heterogeneous type");
            }
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `name_`

```

    [[nodiscard]] std::string GetFuncName() const { return name_; }

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] const DataType &return_type() const { return return_type_; }

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## O

### `Other`

```
            default: {
                UnrecoverableError("Not implement: Other type");
            }
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `only`

```
                if constexpr (!std::is_same_v<InputType, BooleanT>) {
                    UnrecoverableError("kCompactBit column vector only support B...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `override`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `public`

```
class AggregateOperation {
public:
    template <typename AggregateState>
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## R

### `ResultType`

```

    template <typename AggregateState, typename ResultType>
    static inline char *StateFinalize(const char *state) {
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `result`

```
        // Loop execute state update according to the input column vector
        char *result = ((AggregateState *)state)->Finalize();
        return...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `return`

```
        char *result = ((AggregateState *)state)->Finalize();
        return result;
    }
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `return_type`

```
                               DataType argument_type,
                               DataType return_type,
                               size_t stat...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `return_type_`

```
        : Function(std::move(name), FunctionType::kAggregate), init_func_(std::move(init_func)), update_func_(std::move(update_func)),
          final...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `row_count`

```
                    // only for count, min, max
                    size_t row_count = input_column_vector->Size();
                    BooleanT value...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Size`

```
                    // only for count, min, max
                    size_t row_count = input_column_vector->Size();
                    BooleanT value...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `StateFinalize`

```
    template <typename AggregateState, typename ResultType>
    static inline char *StateFinalize(const char *state) {
        // Loop execute state u...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `StateInitialize`

```
    template <typename AggregateState>
    static inline void StateInitialize(const char *state) {
        ((AggregateState *)state)->Initialize();
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `StateUpdate`

```
    template <typename AggregateState, typename InputType>
    static inline void StateUpdate(const char *state, const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `shared_ptr`

```
using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Colu...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `size_t`

```
                    // only for count, min, max
                    size_t row_count = input_column_vector->Size();
                    BooleanT value...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `state`

```
    template <typename AggregateState>
    static inline void StateInitialize(const char *state) {
        ((AggregateState *)state)->Initialize();
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `state_size`

```
                               DataType return_type,
                               size_t state_size,
                               AggregateInitial...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `state_size_`

```
          finalize_func_(std::move(finalize_func)), argument_type_(std::move(argument_type)), return_type_(std::move(return_type)),
          state_si...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `static`

```
    template <typename AggregateState>
    static inline void StateInitialize(const char *state) {
        ((AggregateState *)state)->Initialize();
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `string`

```
public:
    explicit AggregateFunction(std::string name,
                               DataType argument_type,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `support`

```
                if constexpr (!std::is_same_v<InputType, BooleanT>) {
                    UnrecoverableError("kCompactBit column vector only support B...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `switch`

```

        switch (input_column_vector->vector_type()) {
            case ColumnVectorType::kCompactBit: {
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `template`

```
public:
    template <typename AggregateState>
    static inline void StateInitialize(const char *state) {
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `typename`

```
public:
    template <typename AggregateState>
    static inline void StateInitialize(const char *state) {
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## U

### `UnaryAggregate`

```
export template <typename AggregateState, typename InputType, typename ResultType>
inline AggregateFunction UnaryAggregate(const std::string &name, co...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `UnrecoverableError`

```
                if constexpr (!std::is_same_v<InputType, BooleanT>) {
                    UnrecoverableError("kCompactBit column vector only support B...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Update`

```
using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Colu...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<char[]> InitState() const { return std::make_unique<char[]>(state_size_); }

```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `update`

```
    static inline void StateUpdate(const char *state, const std::shared_ptr<ColumnVector> &input_column_vector) {
        // Loop execute state update...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `update_func`

```
                               AggregateInitializeFuncType init_func,
                               AggregateUpdateFuncType update_func,
            ...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `update_func_`

```
                               AggregateFinalizeFuncType finalize_func)
        : Function(std::move(name), FunctionType::kAggregate), init_func_(std:...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `using`

```

using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Col...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## V

### `VectorBuffer`

```
                    BooleanT value;
                    const VectorBuffer *buffer = input_column_vector->buffer_.get();
                    for (size...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `value`

```
                    size_t row_count = input_column_vector->Size();
                    BooleanT value;
                    const VectorBuffer *buffer...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `vector`

```
import :function_data;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :infinity_exception;
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `vector_type`

```

        switch (input_column_vector->vector_type()) {
            case ColumnVectorType::kCompactBit: {
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `void`

```

using AggregateInitializeFuncType = std::function<void(char *)>;
using AggregateUpdateFuncType = std::function<void(char *, const std::shared_ptr<Col...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](aggregate_function_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](aggregate_function_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
