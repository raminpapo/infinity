# Keywords Index: plus_impl.cpp

**Source:** `src/function/scalar/plus_impl.cpp`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `AddFunction`

```
    ScalarFunction plus_int8(func_name, {DataType(LogicalType::kTinyInt)}, DataType(LogicalType::kTinyInt), &ScalarFunction::NoOpFunction);
    functi...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `AddFunctionSet`

```
    auto function_set_ptr = GetPlusFunctionSet();
    NewCatalog::AddFunctionSet(catalog_ptr, std::move(function_set_ptr));
}
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `AppendRegisterPlusFunction`

```

void AppendRegisterPlusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetPlusFunctionSet();
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `AppendToScalarFunctionSet`

```
    auto function_set_ptr = GetPlusFunctionSet();
    NewCatalog::AppendToScalarFunctionSet(catalog_ptr, std::move(function_set_ptr));
}
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `auto`

```
void RegisterPlusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetPlusFunctionSet();
    NewCatalog::AddFunctionSet(catalog_ptr, std...
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB>
    static inline bool Run(TA, TB &) {
        UnrecoverableError("Not implement: PlusFunction::Run");
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterPlusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetPlusFunctionSet();
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## D

### `DataType`

```
    // Plus operator
    ScalarFunction plus_int8(func_name, {DataType(LogicalType::kTinyInt)}, DataType(LogicalType::kTinyInt), &ScalarFunction::NoOp...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `else`

```
        return true;
    } else {
        result.type = MixedValueType::kNull;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## F

### `false`

```
        UnrecoverableError("Not implement: PlusFunction::Run");
        return false;
    }
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `func_name`

```
std::shared_ptr<ScalarFunctionSet> GetPlusFunctionSet() {
    std::string func_name = "+";

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](plus_impl_cpp_docs.md)


## G

### `GetPlusFunctionSet`

```

std::shared_ptr<ScalarFunctionSet> GetPlusFunctionSet() {
    std::string func_name = "+";
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `implement`

```
    static inline bool Run(TA, TB &) {
        UnrecoverableError("Not implement: PlusFunction::Run");
        return false;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `import`

```

import :plus;
import :new_catalog;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:plus.impl;

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:plus.impl;

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline bool Run(TA, TB &) {
        UnrecoverableError("Not implement: PlusFunction::Run");
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import logical_type;
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `LogicalType`

```
    // Plus operator
    ScalarFunction plus_int8(func_name, {DataType(LogicalType::kTinyInt)}, DataType(LogicalType::kTinyInt), &ScalarFunction::NoOp...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## M

### `MixedT`

```
template <>
inline bool PlusFunction::Run(MixedT value, MixedT &result) {
    if (value.type == MixedValueType::kInteger || value.type == MixedValueTy...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `MixedValueType`

```
inline bool PlusFunction::Run(MixedT value, MixedT &result) {
    if (value.type == MixedValueType::kInteger || value.type == MixedValueType::kFloat) ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `module`

```

module infinity_core:plus.impl;

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `move`

```
    auto function_set_ptr = GetPlusFunctionSet();
    NewCatalog::AddFunctionSet(catalog_ptr, std::move(function_set_ptr));
}
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterPlusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetPlusFunctionSet();
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `NoOpFunction`

```
    // Plus operator
    ScalarFunction plus_int8(func_name, {DataType(LogicalType::kTinyInt)}, DataType(LogicalType::kTinyInt), &ScalarFunction::NoOp...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA, TB &) {
        UnrecoverableError("Not implement: PlusFunction::Run");
        return false;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `new_catalog`

```
import :plus;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `operator`

```

    // Plus operator
    ScalarFunction plus_int8(func_name, {DataType(LogicalType::kTinyInt)}, DataType(LogicalType::kTinyInt), &ScalarFunction::NoO...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## P

### `Plus`

```

struct PlusFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `PlusFunction`

```

struct PlusFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus`

```

module infinity_core:plus.impl;

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_bfloat16`

```

    ScalarFunction plus_bfloat16(func_name, {DataType(LogicalType::kBFloat16)}, DataType(LogicalType::kBFloat16), &ScalarFunction::NoOpFunction);
   ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_decimal`

```

    ScalarFunction plus_decimal(func_name, {DataType(LogicalType::kDecimal)}, DataType(LogicalType::kDecimal), &ScalarFunction::NoOpFunction);
    fu...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_double`

```

    ScalarFunction plus_double(func_name, {DataType(LogicalType::kDouble)}, DataType(LogicalType::kDouble), &ScalarFunction::NoOpFunction);
    funct...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_float`

```

    ScalarFunction plus_float16(func_name, {DataType(LogicalType::kFloat16)}, DataType(LogicalType::kFloat16), &ScalarFunction::NoOpFunction);
    fu...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_float16`

```

    ScalarFunction plus_float16(func_name, {DataType(LogicalType::kFloat16)}, DataType(LogicalType::kFloat16), &ScalarFunction::NoOpFunction);
    fu...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_int128`

```

    ScalarFunction plus_int128(func_name, {DataType(LogicalType::kHugeInt)}, DataType(LogicalType::kHugeInt), &ScalarFunction::NoOpFunction);
    fun...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_int16`

```

    ScalarFunction plus_int16(func_name, {DataType(LogicalType::kSmallInt)}, DataType(LogicalType::kSmallInt), &ScalarFunction::NoOpFunction);
    fu...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_int32`

```

    ScalarFunction plus_int32(func_name, {DataType(LogicalType::kInteger)}, DataType(LogicalType::kInteger), &ScalarFunction::NoOpFunction);
    func...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_int64`

```

    ScalarFunction plus_int64(func_name, {DataType(LogicalType::kBigInt)}, DataType(LogicalType::kBigInt), &ScalarFunction::NoOpFunction);
    functi...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_int8`

```
    // Plus operator
    ScalarFunction plus_int8(func_name, {DataType(LogicalType::kTinyInt)}, DataType(LogicalType::kTinyInt), &ScalarFunction::NoOp...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `plus_mixed`

```

    ScalarFunction plus_mixed(func_name,
                              {DataType(LogicalType::kMixed)},
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## R

### `RegisterPlusFunction`

```

void RegisterPlusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetPlusFunctionSet();
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline bool Run(TA, TB &) {
        UnrecoverableError("Not implement: PlusFunction::Run");
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `result`

```
template <>
inline bool PlusFunction::Run(MixedT value, MixedT &result) {
    if (value.type == MixedValueType::kInteger || value.type == MixedValueTy...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `return`

```
        UnrecoverableError("Not implement: PlusFunction::Run");
        return false;
    }
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

std::shared_ptr<ScalarFunctionSet> GetPlusFunctionSet() {
    std::string func_name = "+";
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

std::shared_ptr<ScalarFunctionSet> GetPlusFunctionSet() {
    std::string func_name = "+";
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<ScalarFunctionSet> GetPlusFunctionSet() {
    std::string func_name = "+";
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline bool Run(TA, TB &) {
        UnrecoverableError("Not implement: PlusFunction::Run");
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<ScalarFunctionSet> GetPlusFunctionSet() {
    std::string func_name = "+";
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `string`

```
std::shared_ptr<ScalarFunctionSet> GetPlusFunctionSet() {
    std::string func_name = "+";

```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `struct`

```

struct PlusFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## T

### `template`

```
struct PlusFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA, TB &) {
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `true`

```
        result = value;
        return true;
    } else {
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `type`

```

import internal_types;
import logical_type;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `typename`

```
struct PlusFunction {
    template <typename TA, typename TB>
    static inline bool Run(TA, TB &) {
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## U

### `UnaryFunctionWithFailure`

```
                              DataType(LogicalType::kMixed),
                              &ScalarFunction::UnaryFunctionWithFailure<MixedT, MixedT, P...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `UnrecoverableError`

```
    static inline bool Run(TA, TB &) {
        UnrecoverableError("Not implement: PlusFunction::Run");
        return false;
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `value`

```
template <>
inline bool PlusFunction::Run(MixedT value, MixedT &result) {
    if (value.type == MixedValueType::kInteger || value.type == MixedValueTy...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `void`

```

void RegisterPlusFunction(NewCatalog *catalog_ptr) {
    auto function_set_ptr = GetPlusFunctionSet();
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plus_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plus_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
