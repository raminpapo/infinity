# Keywords Index: scalar_function.cppm

**Source:** `src/function/scalar_function.cppm`
**Total Keywords:** 236

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `all_converted_`

```

    bool all_converted_{true};
    ColumnVector *column_vector_ptr_{nullptr};
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `any`

```
public:
    // No argument function without any failure.
    template <typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `argument`

```
public:
    explicit ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `argument_types`

```
public:
    explicit ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `auto`

```
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        auto *function_data_ptr = (ScalarFunctionData *)(state_ptr);
      ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BaseExpression`

```

    void CastArgumentTypes(std::vector<BaseExpression> &input_arguments);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Binary`

```
template <typename Operator>
struct BinaryOpDirectWrapper {
    template <typename LeftValueType, typename RightValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryFunction`

```
    template <typename LeftType, typename RightType, typename OutputType, typename Operation>
    static inline void BinaryFunction(const DataBlock &i...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryFunctionToVarlen`

```
    template <typename LeftType, typename RightType, typename OutputType, typename Operation>
    static inline void BinaryFunctionToVarlen(const Data...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryFunctionToVarlenWithFailure`

```
    template <typename LeftType, typename RightType, typename OutputType, typename Operation>
    static inline void BinaryFunctionToVarlenWithFailure...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryFunctionVarlenToVarlen`

```
    template <typename LeftType, typename RightType, typename OutputType, typename Operation>
    static inline void BinaryFunctionVarlenToVarlen(cons...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryFunctionWithFailure`

```
    template <typename LeftType, typename RightType, typename OutputType, typename Operation>
    static inline void BinaryFunctionWithFailure(const D...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryOpDirectToVarlenWrapper`

```
template <typename Operator>
struct BinaryOpDirectToVarlenWrapper {
    template <typename LeftValueType, typename RightValueType, typename TargetValu...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryOpDirectVarlenToVarlenWrapper`

```
template <typename Operator>
struct BinaryOpDirectVarlenToVarlenWrapper {
    template <typename LeftValueType, typename RightValueType, typename Targ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryOpDirectWrapper`

```
template <typename Operator>
struct BinaryOpDirectWrapper {
    template <typename LeftValueType, typename RightValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryOperator`

```
        }
        BinaryOperator::Execute<LeftType, RightType, OutputType, BinaryOpDirectWrapper<Operation>>(input.column_vectors[0],
                ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryTryOpToVarlenWrapper`

```
template <typename Operator>
struct BinaryTryOpToVarlenWrapper {
    template <typename LeftValueType, typename RightValueType, typename TargetValueTy...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `BinaryTryOpWrapper`

```
template <typename Operator>
struct BinaryTryOpWrapper {
    template <typename LeftValueType, typename RightValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Bitmask`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(SourceValueType input, TargetValueType &result, Bitma...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `base_expression`

```
import :ternary_operator;
import :base_expression;
import :null_value;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `binary_operator`

```
import :unary_operator;
import :binary_operator;
import :ternary_operator;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `block`

```
import :infinity_exception;
import :data_block;
import :roaring_bitmap;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `bool`

```

    bool all_converted_{true};
    ColumnVector *column_vector_ptr_{nullptr};
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `CastArgumentTypes`

```

    void CastArgumentTypes(std::vector<BaseExpression> &input_arguments);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `ColumnVector`

```
struct ScalarFunctionData {
    explicit ScalarFunctionData(ColumnVector *column_vector_ptr) : column_vector_ptr_(column_vector_ptr) {}

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `class`

```

export class ScalarFunction final : public Function {
public:
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `column`

```
import :function_data;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `column_count`

```
    static inline void UnaryFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
        if (input.column_count() != 1) {
       ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `column_vector`

```
import :function_data;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `column_vector_ptr`

```
struct ScalarFunctionData {
    explicit ScalarFunctionData(ColumnVector *column_vector_ptr) : column_vector_ptr_(column_vector_ptr) {}

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `column_vector_ptr_`

```
struct ScalarFunctionData {
    explicit ScalarFunctionData(ColumnVector *column_vector_ptr) : column_vector_ptr_(column_vector_ptr) {}

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `column_vectors`

```
        }
        UnaryOperator::Execute<InputType, OutputType, UnaryOpDirectWrapper<Operation>>(input.column_vectors[0],
                            ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `const`

```

using ScalarFunctionTypePtr = void (*)(const DataBlock &, std::shared_ptr<ColumnVector> &);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `count`

```
    static inline void UnaryFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
        if (input.column_count() != 1) {
       ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## D

### `DataBlock`

```

using ScalarFunctionTypePtr = void (*)(const DataBlock &, std::shared_ptr<ColumnVector> &);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `DataType`

```
public:
    explicit ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `data`

```
import :function;
import :function_data;
import :column_vector;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `data_block`

```
import :infinity_exception;
import :data_block;
import :roaring_bitmap;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `data_type`

```

import data_type;
import internal_types;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## E

### `Execute`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        r...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `explicit`

```
struct ScalarFunctionData {
    explicit ScalarFunctionData(ColumnVector *column_vector_ptr) : column_vector_ptr_(column_vector_ptr) {}

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `export`

```

export module infinity_core:scalar_function;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## F

### `Finalized`

```
        }
        if (!input.Finalized()) {
            UnrecoverableError("Input data block is finalized");
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `FirstType`

```
struct TernaryOpDirectWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType>
    inline static void...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Function`

```

struct ScalarFunctionData {
    explicit ScalarFunctionData(ColumnVector *column_vector_ptr) : column_vector_ptr_(column_vector_ptr) {}
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `failure`

```
public:
    // No argument function without any failure.
    template <typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `failures`

```

    // Unary function with some failures such as overflow.
    template <typename InputType, typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `final`

```

export class ScalarFunction final : public Function {
public:
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `finalized`

```
        if (!input.Finalized()) {
            UnrecoverableError("Input data block is finalized");
        }
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `first`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType>
    inline static void Execute(FirstType first, Second...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `first_ptr`

```
                               size_t idx,
                               void *first_ptr,
                               void *state_ptr) {
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `fmt`

```
        if (input.column_count() != 2) {
            UnrecoverableError(fmt::format("Binary function: input column count is {}, not two.", input.colum...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `format`

```
        if (input.column_count() != 2) {
            UnrecoverableError(fmt::format("Binary function: input column count is {}, not two.", input.colum...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function`

```

export module infinity_core:scalar_function;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_`

```
import :function;
import :function_data;
import :column_vector;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data`

```
import :function;
import :function_data;
import :column_vector;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_first`

```
        }
        ScalarFunctionData function_data_first(input.column_vectors[0].get());
        ScalarFunctionData function_data(output.get());
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_input`

```
        }
        ScalarFunctionData function_data_input(input.column_vectors[0].get());
        ScalarFunctionData function_data_output(output.get())...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_left`

```
        }
        ScalarFunctionData function_data_left(input.column_vectors[0].get());
        ScalarFunctionData function_data_right(input.column_ve...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_output`

```
        ScalarFunctionData function_data_input(input.column_vectors[0].get());
        ScalarFunctionData function_data_output(output.get());
        ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_ptr`

```
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        auto *function_data_ptr = (ScalarFunctionData *)(state_ptr);
      ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_ptr_first`

```
                               void *state_ptr) {
        auto *function_data_ptr_first = (ScalarFunctionData *)(first_ptr);
        auto *function_da...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_ptr_input`

```
    inline static void Execute(SourceValueType input, TargetValueType &result, Bitmask *, size_t, void *state_ptr_input, void *state_ptr) {
        au...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_ptr_left`

```
                               void *state_ptr) {
        auto *function_data_ptr_left = (ScalarFunctionData *)(state_ptr_left);
        auto *functio...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_ptr_right`

```
        auto *function_data_ptr_left = (ScalarFunctionData *)(state_ptr_left);
        auto *function_data_ptr_right = (ScalarFunctionData *)(state_pt...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `function_data_right`

```
        ScalarFunctionData function_data_left(input.column_vectors[0].get());
        ScalarFunctionData function_data_right(input.column_vectors[1].g...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## G

### `get`

```
struct NullaryOpDirectWrapper {
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &resu...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## H

### `Hash`

```

    u64 Hash() const;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Input`

```
    // Unary function without any failure.
    template <typename InputType, typename OutputType, typename Operation>
    static inline void UnaryFunc...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `InputType`

```
    // Unary function without any failure.
    template <typename InputType, typename OutputType, typename Operation>
    static inline void UnaryFunc...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `idx`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(SourceValueType input, TargetValueType &result, Bitma...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `import`

```

import :function;
import :function_data;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `infinity`

```

export module infinity_core:scalar_function;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:scalar_function;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `infinity_exception`

```
import :column_vector;
import :infinity_exception;
import :data_block;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `inline`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        r...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `input`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(SourceValueType input, TargetValueType &result, Bitma...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `input_arguments`

```

    void CastArgumentTypes(std::vector<BaseExpression> &input_arguments);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `isn`

```
        if (input.column_count() != 1) {
            UnrecoverableError("Unary function: input column count isn't one.");
        }
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `LeftType`

```
    // Binary function without any failure.
    template <typename LeftType, typename RightType, typename OutputType, typename Operation>
    static i...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `LeftValueType`

```
struct BinaryOpDirectWrapper {
    template <typename LeftValueType, typename RightValueType, typename TargetValueType>
    inline static void Execute...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `left`

```
    template <typename LeftValueType, typename RightValueType, typename TargetValueType>
    inline static void Execute(LeftValueType left, RightValue...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](scalar_function_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](scalar_function_cppm_docs.md)


## N

### `NoOpFunction`

```
    // Unary function
    static void NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `NullValue`

```
        nulls_ptr->SetFalse(idx);
        result = NullValue<TargetValueType>();
    }
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `NullaryFunction`

```
    template <typename OutputType, typename Operation>
    static inline void NullaryFunction(const DataBlock &, std::shared_ptr<ColumnVector> &output...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `NullaryFunctionToVarlen`

```
    template <typename OutputType, typename Operation>
    static inline void NullaryFunctionToVarlen(const DataBlock &, std::shared_ptr<ColumnVector>...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `NullaryOpDirectToVarlenWrapper`

```
template <typename Operator>
struct NullaryOpDirectToVarlenWrapper {
    template <typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `NullaryOpDirectWrapper`

```
template <typename Operator>
struct NullaryOpDirectWrapper {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `NullaryOperator`

```
    static inline void NullaryFunction(const DataBlock &, std::shared_ptr<ColumnVector> &output) {
        NullaryOperator::Execute<OutputType, Nullar...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] const DataType &return_type() const { return return_type_; }

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `null_value`

```
import :base_expression;
import :null_value;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `nullary_operation`

```
import :roaring_bitmap;
import :nullary_operation;
import :unary_operator;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `nullptr`

```
    bool all_converted_{true};
    ColumnVector *column_vector_ptr_{nullptr};
};
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `nulls_ptr`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(SourceValueType input, TargetValueType &result, Bitma...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## O

### `Operation`

```
    // No argument function without any failure.
    template <typename OutputType, typename Operation>
    static inline void NullaryFunction(const D...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Operator`

```

template <typename Operator>
struct NullaryOpDirectWrapper {
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `OutputType`

```
    // No argument function without any failure.
    template <typename OutputType, typename Operation>
    static inline void NullaryFunction(const D...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `one`

```
        if (input.column_count() != 1) {
            UnrecoverableError("Unary function: input column count isn't one.");
        }
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `other`

```

    bool Eq(const ScalarFunction &other) const;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `output`

```
    template <typename OutputType, typename Operation>
    static inline void NullaryFunction(const DataBlock &, std::shared_ptr<ColumnVector> &output...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `overflow`

```

    // Unary function with some failures such as overflow.
    template <typename InputType, typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## P

### `parameter_types_`

```
public:
    std::vector<DataType> parameter_types_{};
    DataType return_type_;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `public`

```

export class ScalarFunction final : public Function {
public:
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## R

### `ResultType`

```
struct TernaryOpDirectWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType>
    inline static void...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `RightType`

```
    // Binary function without any failure.
    template <typename LeftType, typename RightType, typename OutputType, typename Operation>
    static i...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `RightValueType`

```
struct BinaryOpDirectWrapper {
    template <typename LeftValueType, typename RightValueType, typename TargetValueType>
    inline static void Execute...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Run`

```
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        return Operator::template Run<TargetValueType>(result);
    }
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `result`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        r...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `return`

```
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        return Operator::template Run<TargetValueType>(result);
    }
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `return_type`

```
public:
    explicit ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `return_type_`

```

    [[nodiscard]] const DataType &return_type() const { return return_type_; }

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `roaring_bitmap`

```
import :data_block;
import :roaring_bitmap;
import :nullary_operation;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `row_count`

```
                                                                                       output,
                                                       ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## S

### `ScalarFunction`

```

struct ScalarFunctionData {
    explicit ScalarFunctionData(ColumnVector *column_vector_ptr) : column_vector_ptr_(column_vector_ptr) {}
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `ScalarFunctionData`

```

struct ScalarFunctionData {
    explicit ScalarFunctionData(ColumnVector *column_vector_ptr) : column_vector_ptr_(column_vector_ptr) {}
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `ScalarFunctionTypePtr`

```

using ScalarFunctionTypePtr = void (*)(const DataBlock &, std::shared_ptr<ColumnVector> &);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `SecondType`

```
struct TernaryOpDirectWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType>
    inline static void...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `SetFalse`

```

        nulls_ptr->SetFalse(idx);
        result = NullValue<TargetValueType>();
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `SourceValueType`

```
struct NullaryOpDirectWrapper {
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &resu...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `scalar_function`

```

export module infinity_core:scalar_function;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `second`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType>
    inline static void Execute(FirstType first, Second...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `shared_ptr`

```

using ScalarFunctionTypePtr = void (*)(const DataBlock &, std::shared_ptr<ColumnVector> &);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `size_t`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(SourceValueType input, TargetValueType &result, Bitma...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `some`

```

    // Unary function with some failures such as overflow.
    template <typename InputType, typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `state_ptr`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        r...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `state_ptr_input`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(SourceValueType input, TargetValueType &result, Bitma...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `state_ptr_left`

```
                               size_t,
                               void *state_ptr_left,
                               void *state_ptr_right,
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `state_ptr_right`

```
                               void *state_ptr_left,
                               void *state_ptr_right,
                               void *state_...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `static`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        r...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `std`

```

using ScalarFunctionTypePtr = void (*)(const DataBlock &, std::shared_ptr<ColumnVector> &);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `string`

```
public:
    explicit ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function);

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `struct`

```

struct ScalarFunctionData {
    explicit ScalarFunctionData(ColumnVector *column_vector_ptr) : column_vector_ptr_(column_vector_ptr) {}
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `such`

```

    // Unary function with some failures such as overflow.
    template <typename InputType, typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## T

### `TargetValueType`

```
struct NullaryOpDirectWrapper {
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &resu...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Ternary`

```
template <typename Operator>
struct TernaryOpDirectWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typename Resul...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryFunction`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operation>
    static inline void TernaryFunc...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryFunctionToVarlen`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operation>
    static inline void TernaryFunc...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryFunctionToVarlenWithFailure`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operation>
    static inline void TernaryFunc...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryFunctionVarlenToVarlenWithFailure`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operation>
    static inline void TernaryFunc...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryFunctionWithFailure`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operation>
    static inline void TernaryFunc...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryOpDirectToVarlenWrapper`

```
template <typename Operator>
struct TernaryOpDirectToVarlenWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typena...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryOpDirectWrapper`

```
template <typename Operator>
struct TernaryOpDirectWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typename Resul...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryOperator`

```
        }
        TernaryOperator::Execute<FirstType, SecondType, ThirdType, ResultType, TernaryOpDirectWrapper<Operation>>(input.column_vectors[0],
 ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryTryOpToVarlenWrapper`

```
template <typename Operator>
struct TernaryTryOpToVarlenWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typename ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryTryOpVarlenToVarlenWrapper`

```
template <typename Operator>
struct TernaryTryOpVarlenToVarlenWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `TernaryTryOpWrapper`

```
template <typename Operator>
struct TernaryTryOpWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultTy...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `ThirdType`

```
struct TernaryOpDirectWrapper {
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType>
    inline static void...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `ToString`

```

    [[nodiscard]] std::string ToString() const final;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `template`

```

template <typename Operator>
struct NullaryOpDirectWrapper {
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `ternary_operator`

```
import :binary_operator;
import :ternary_operator;
import :base_expression;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `third`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType>
    inline static void Execute(FirstType first, Second...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `three`

```
        if (input.column_count() != 3) {
            UnrecoverableError("Ternary function: input column count isn't three.");
        }
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `true`

```

    bool all_converted_{true};
    ColumnVector *column_vector_ptr_{nullptr};
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `two`

```
        if (input.column_count() != 2) {
            UnrecoverableError(fmt::format("Binary function: input column count is {}, not two.", input.colum...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `typename`

```

template <typename Operator>
struct NullaryOpDirectWrapper {
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## U

### `Unary`

```
template <typename Operator>
struct UnaryOpDirectWrapper {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryFunction`

```
    template <typename InputType, typename OutputType, typename Operation>
    static inline void UnaryFunction(const DataBlock &input, std::shared_pt...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryFunctionToVarlen`

```
    template <typename InputType, typename OutputType, typename Operation>
    static inline void UnaryFunctionToVarlen(const DataBlock &input, std::s...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryFunctionToVarlenWithFailure`

```
    template <typename InputType, typename OutputType, typename Operation>
    static inline void UnaryFunctionToVarlenWithFailure(const DataBlock &in...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryFunctionVarlenToVarlen`

```
    template <typename InputType, typename OutputType, typename Operation>
    static inline void UnaryFunctionVarlenToVarlen(const DataBlock &input, ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryFunctionWithFailure`

```
    template <typename InputType, typename OutputType, typename Operation>
    static inline void UnaryFunctionWithFailure(const DataBlock &input, std...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryOpDirectToVarlenWrapper`

```
template <typename Operator>
struct UnaryOpDirectToVarlenWrapper {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryOpDirectVarlenToVarlenWrapper`

```
template <typename Operator>
struct UnaryOpDirectVarlenToVarlenWrapper {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryOpDirectWrapper`

```
template <typename Operator>
struct UnaryOpDirectWrapper {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryOperator`

```
        }
        UnaryOperator::Execute<InputType, OutputType, UnaryOpDirectWrapper<Operation>>(input.column_vectors[0],
                            ...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryTryOpToVarlenWrapper`

```
template <typename Operator>
struct UnaryTryOpToVarlenWrapper {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnaryTryOpWrapper`

```
template <typename Operator>
struct UnaryTryOpWrapper {
    template <typename SourceValueType, typename TargetValueType>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `UnrecoverableError`

```
        if (input.column_count() != 1) {
            UnrecoverableError("Unary function: input column count isn't one.");
        }
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `u64`

```

    u64 Hash() const;

```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `unary_operator`

```
import :nullary_operation;
import :unary_operator;
import :binary_operator;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `using`

```

using ScalarFunctionTypePtr = void (*)(const DataBlock &, std::shared_ptr<ColumnVector> &);

```

[↑ Back to docs](scalar_function_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `varchar`

```

    // No argument function result is varchar without any failure.
    template <typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `varlen`

```

    // Unary function result is varlen without any failure.
    template <typename InputType, typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `vector`

```
import :function_data;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `void`

```
    template <typename SourceValueType, typename TargetValueType>
    inline static void Execute(TargetValueType &result, void *state_ptr) {
        r...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `without`

```
public:
    // No argument function without any failure.
    template <typename OutputType, typename Operation>
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
