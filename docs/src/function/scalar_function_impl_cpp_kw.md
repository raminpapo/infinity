# Keywords Index: scalar_function_impl.cpp

**Source:** `src/function/scalar_function_impl.cpp`
**Total Keywords:** 144

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `add`

```
void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argument...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `argument_types`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `arguments`

```

void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argumen...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `arguments_count`

```
    // Check and add a cast function to cast the input arguments expression type to target type
    auto arguments_count = input_arguments.size();
   ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `auto`

```
    // Check and add a cast function to cast the input arguments expression type to target type
    auto arguments_count = input_arguments.size();
   ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `BaseExpression`

```

void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argumen...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `back`

```
        }
        ss << parameter_types_.back().ToString();
        ss << ")->" << return_type_.ToString();
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `base_expression`

```
import :data_block;
import :base_expression;
import :column_vector;
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `bool`

```

bool ScalarFunction::Eq(const ScalarFunction &other) const { return function_ == other.function_; }

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `CastArgumentTypes`

```

void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argumen...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `Check`

```
void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argument...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `ColumnVector`

```

void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `cast`

```
void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argument...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `column_vector`

```
import :base_expression;
import :column_vector;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `column_vectors`

```
    // Fixme: Output reference the data of input
    output->ShallowCopy(*input.column_vectors[0]);
}
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `const`

```

void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## D

### `DataBlock`

```

void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `DataType`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `data`

```
import :infinity_exception;
import :data_block;
import :base_expression;
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `data_block`

```
import :infinity_exception;
import :data_block;
import :base_expression;
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `else`

```

    } else {
        ss << "(";
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `expression`

```
import :data_block;
import :base_expression;
import :column_vector;
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## F

### `Fixme`

```

    // Fixme: Output reference the data of input
    output->ShallowCopy(*input.column_vectors[0]);
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `Function`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `FunctionType`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `fmt`

```
    if (input_arguments.size() == arguments_count) {
        UnrecoverableError(fmt::format("Function: {} arguments number isn't matched.", name_));
 ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `format`

```
    if (input_arguments.size() == arguments_count) {
        UnrecoverableError(fmt::format("Function: {} arguments number isn't matched.", name_));
 ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `from`

```
void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from i...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `function`

```

module infinity_core:scalar_function.impl;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `function_`

```
    : Function(std::move(name), FunctionType::kScalar), parameter_types_(std::move(argument_types)), return_type_(std::move(return_type)),
      funct...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## H

### `Hash`

```

u64 ScalarFunction::Hash() const { return std::hash<size_t>()(reinterpret_cast<size_t>(function_)); }

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `hash`

```

u64 ScalarFunction::Hash() const { return std::hash<size_t>()(reinterpret_cast<size_t>(function_)); }

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `idx`

```
    }
    for (size_t idx = 0; idx < arguments_count; ++idx) {
        if (parameter_types_[idx] != input_arguments[idx].Type()) {
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `implemented`

```
        if (parameter_types_[idx] != input_arguments[idx].Type()) {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `import`

```

import :scalar_function;
import :function;
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:scalar_function.impl;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:scalar_function.impl;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :data_block;
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `input`

```

void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argumen...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `input_arguments`

```

void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argumen...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `isn`

```
    if (input_arguments.size() == arguments_count) {
        UnrecoverableError(fmt::format("Function: {} arguments number isn't matched.", name_));
 ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## M

### `matched`

```
    if (input_arguments.size() == arguments_count) {
        UnrecoverableError(fmt::format("Function: {} arguments number isn't matched.", name_));
 ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `module`

```

module infinity_core:scalar_function.impl;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `move`

```
ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fun...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## N

### `NoOpFunction`

```

void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `Not`

```
        if (parameter_types_[idx] != input_arguments[idx].Type()) {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `NotSupport`

```
        if (parameter_types_[idx] != input_arguments[idx].Type()) {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `name_`

```
    if (input_arguments.size() == arguments_count) {
        UnrecoverableError(fmt::format("Function: {} arguments number isn't matched.", name_));
 ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `number`

```
    if (input_arguments.size() == arguments_count) {
        UnrecoverableError(fmt::format("Function: {} arguments number isn't matched.", name_));
 ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## O

### `Output`

```

    // Fixme: Output reference the data of input
    output->ShallowCopy(*input.column_vectors[0]);
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `other`

```

bool ScalarFunction::Eq(const ScalarFunction &other) const { return function_ == other.function_; }

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `output`

```

void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## P

### `parameter_count`

```
    ss << name_;
    auto parameter_count = parameter_types_.size();
    if (parameter_count == 0) {
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `parameter_types_`

```
ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fun...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `pointer`

```
void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from i...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (parameter_types_[idx] != input_arguments[idx].Type()) {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `reference`

```

    // Fixme: Output reference the data of input
    output->ShallowCopy(*input.column_vectors[0]);
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `reinterpret_cast`

```

u64 ScalarFunction::Hash() const { return std::hash<size_t>()(reinterpret_cast<size_t>(function_)); }

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `return`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `return_type`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `return_type_`

```
ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fun...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `ScalarFunctionTypePtr`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `ShallowCopy`

```
    // Fixme: Output reference the data of input
    output->ShallowCopy(*input.column_vectors[0]);
}
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `Status`

```
        if (parameter_types_[idx] != input_arguments[idx].Type()) {
            RecoverableError(Status::NotSupport("Not implemented"));
        }
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `scalar_function`

```

module infinity_core:scalar_function.impl;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `shared_ptr`

```

void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `should`

```
void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from i...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `size`

```
    // Check and add a cast function to cast the input arguments expression type to target type
    auto arguments_count = input_arguments.size();
   ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `size_t`

```
    }
    for (size_t idx = 0; idx < arguments_count; ++idx) {
        if (parameter_types_[idx] != input_arguments[idx].Type()) {
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `status`

```
import :function;
import :status;
import :infinity_exception;
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `string`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `stringstream`

```

    std::stringstream ss;
    ss << name_;
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## T

### `TODO`

```
void ScalarFunction::NoOpFunction(const DataBlock &input, std::shared_ptr<ColumnVector> &output) {
    // TODO: this should be the pointer copy from i...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `ToString`

```

std::string ScalarFunction::ToString() const {

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `Type`

```

ScalarFunction::ScalarFunction(std::string name, std::vector<DataType> argument_types, DataType return_type, ScalarFunctionTypePtr function)
    : Fu...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `target`

```
void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argument...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `to`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `type`

```

import data_type;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (input_arguments.size() == arguments_count) {
        UnrecoverableError(fmt::format("Function: {} arguments number isn't matched.", name_));
 ...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `u64`

```

u64 ScalarFunction::Hash() const { return std::hash<size_t>()(reinterpret_cast<size_t>(function_)); }

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `vector`

```
import :base_expression;
import :column_vector;

```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `void`

```

void ScalarFunction::CastArgumentTypes(std::vector<BaseExpression> &input_arguments) {
    // Check and add a cast function to cast the input argumen...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
