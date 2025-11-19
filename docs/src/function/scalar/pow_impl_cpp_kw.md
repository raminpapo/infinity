# Keywords Index: pow_impl.cpp

**Source:** `src/function/scalar/pow_impl.cpp`
**Total Keywords:** 120

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `AddFunction`

```
                                      &ScalarFunction::BinaryFunctionWithFailure<FloatT, FloatT, FloatT, PowFunction>);
    function_set_ptr->AddFunct...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `auto`

```
    result = std::pow(static_cast<float>(base), static_cast<float>(exponent));
    if (const auto f = static_cast<float>(result); std::isnan(f) || std...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `BFloat16T`

```
template <>
inline bool PowFunction::Run(BFloat16T base, BFloat16T exponent, BFloat16T &result) {
    result = std::pow(static_cast<float>(base), stat...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `BinaryFunctionWithFailure`

```
                                      {DataType(LogicalType::kFloat)},
                                      &ScalarFunction::BinaryFunctionWithFailur...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `base`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
        result = std::pow(base, ex...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
        result = std::pow(base, ex...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterPowFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "POW";
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `const`

```
    result = std::pow(static_cast<float>(base), static_cast<float>(exponent));
    if (const auto f = static_cast<float>(result); std::isnan(f) || std...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction pow_function_float(func_name,
                                      {DataType(LogicalType::kFloat), DataType(LogicalType::kFloat)},...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline bool PowFunction::Run(MixedT, DoubleT, DoubleT &) {
    UnrecoverableError("Not implement: PowFunction::Run");
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `exponent`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
        result = std::pow(base, ex...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## F

### `Float16T`

```
template <>
inline bool PowFunction::Run(Float16T base, Float16T exponent, Float16T &result) {
    result = std::pow(static_cast<float>(base), static_...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `FloatT`

```
                                      {DataType(LogicalType::kFloat)},
                                      &ScalarFunction::BinaryFunctionWithFailur...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `false`

```
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
    }
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `float`

```
inline bool PowFunction::Run(Float16T base, Float16T exponent, Float16T &result) {
    result = std::pow(static_cast<float>(base), static_cast<float>(...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `func_name`

```
void RegisterPowFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "POW";

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](pow_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `implement`

```
inline bool PowFunction::Run(MixedT, DoubleT, DoubleT &) {
    UnrecoverableError("Not implement: PowFunction::Run");
    return false;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `import`

```

import :pow;
import :new_catalog;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:pow.impl;

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:pow.impl;

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
        result = std::pow(base, ex...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `isinf`

```
    result = std::pow(static_cast<float>(base), static_cast<float>(exponent));
    if (const auto f = static_cast<float>(result); std::isnan(f) || std...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `isnan`

```
    result = std::pow(static_cast<float>(base), static_cast<float>(exponent));
    if (const auto f = static_cast<float>(result); std::isnan(f) || std...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction pow_function_float(func_name,
                                      {DataType(LogicalType::kFloat), DataType(LogicalType::kFloat)},...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](pow_impl_cpp_docs.md)


## M

### `MixedT`

```
template <>
inline bool PowFunction::Run(MixedT, DoubleT, DoubleT &) {
    UnrecoverableError("Not implement: PowFunction::Run");
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `module`

```

module infinity_core:pow.impl;

```

[↑ Back to docs](pow_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterPowFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "POW";
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `Not`

```
inline bool PowFunction::Run(MixedT, DoubleT, DoubleT &) {
    UnrecoverableError("Not implement: PowFunction::Run");
    return false;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `new_catalog`

```
import :pow;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## P

### `POW`

```
void RegisterPowFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "POW";

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `PowFunction`

```

struct PowFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `pow`

```

module infinity_core:pow.impl;

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `pow_function_bfloat16`

```

    ScalarFunction pow_function_bfloat16(func_name,
                                         {DataType(LogicalType::kBFloat16), DataType(LogicalType:...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `pow_function_double`

```

    ScalarFunction pow_function_double(func_name,
                                       {DataType(LogicalType::kDouble), DataType(LogicalType::kDoub...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `pow_function_float`

```

    ScalarFunction pow_function_float(func_name,
                                      {DataType(LogicalType::kFloat), DataType(LogicalType::kFloat)}...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `pow_function_float16`

```

    ScalarFunction pow_function_float16(func_name,
                                        {DataType(LogicalType::kFloat16), DataType(LogicalType::kF...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `pow_function_mixed_double`

```

    ScalarFunction pow_function_mixed_double(func_name,
                                             {DataType(LogicalType::kMixed), DataType(Logical...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## R

### `RegisterPowFunction`

```

void RegisterPowFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "POW";
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
        result = std::pow(base, ex...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
        result = std::pow(base, ex...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `return`

```
        result = std::pow(base, exponent);
        return true;
    }
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
        result = std::pow(base, ex...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `static_cast`

```
inline bool PowFunction::Run(Float16T base, Float16T exponent, Float16T &result) {
    result = std::pow(static_cast<float>(base), static_cast<float>(...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `std`

```
    static inline bool Run(TA base, TB exponent, TC &result) {
        result = std::pow(base, exponent);
        return true;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `string`

```
void RegisterPowFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "POW";

```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `struct`

```

struct PowFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## T

### `template`

```
struct PowFunction {
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `true`

```
        result = std::pow(base, exponent);
        return true;
    }
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `typename`

```
struct PowFunction {
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA base, TB exponent, TC &result) {
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `UnrecoverableError`

```
inline bool PowFunction::Run(MixedT, DoubleT, DoubleT &) {
    UnrecoverableError("Not implement: PowFunction::Run");
    return false;
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `void`

```

void RegisterPowFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "POW";
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](pow_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](pow_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
