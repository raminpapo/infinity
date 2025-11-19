# Keywords Index: multiply_impl.cpp

**Source:** `src/function/scalar/multiply_impl.cpp`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `AddFunction`

```
                                     &ScalarFunction::BinaryFunctionWithFailure<TinyIntT, TinyIntT, TinyIntT, MulFunction>);
    function_set_ptr->Add...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `add_function_bigint_mixed`

```

    ScalarFunction add_function_bigint_mixed(func_name,
                                             {DataType(LogicalType::kBigInt), DataType(Logica...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `add_function_double_mixed`

```

    ScalarFunction add_function_double_mixed(func_name,
                                             {DataType(LogicalType::kDouble), DataType(Logica...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `add_function_mixed_bigint`

```

    ScalarFunction add_function_mixed_bigint(func_name,
                                             {DataType(LogicalType::kMixed), DataType(Logical...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `add_function_mixed_double`

```

    ScalarFunction add_function_mixed_double(func_name,
                                             {DataType(LogicalType::kMixed), DataType(Logical...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `add_function_mixed_mixed`

```

    ScalarFunction add_function_mixed_mixed(func_name,
                                            {DataType(LogicalType::kMixed), DataType(LogicalTy...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `auto`

```
    result = left * right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `BFloat16T`

```

// BFloat16T * BFloat16T = BFloat16T, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `BigIntT`

```

// BigIntT * BigIntT = BigIntT, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `BinaryFunctionWithFailure`

```
                                     {DataType(LogicalType::kTinyInt)},
                                     &ScalarFunction::BinaryFunctionWithFailur...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: MulFunction...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterMulFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "*";
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `check`

```

// TinyIntT * TinyIntT = TinyIntT, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `const`

```
    result = left * right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction mul_function_int8(func_name,
                                     {DataType(LogicalType::kTinyInt), DataType(LogicalType::kTinyInt)...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `Decimal`

```

// Decimal * Decimal = Decimal
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `DecimalT`

```
template <>
inline bool MulFunction::Run(DecimalT, DecimalT, DecimalT &) {
    UnrecoverableError("Not implement: MulFunction::Run");
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `DoubleT`

```

// DoubleT * DoubleT = DoubleT, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## F

### `Float16T`

```

// Float16T * Float16T = Float16T, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `FloatT`

```

// FloatT * FloatT = FloatT, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `f64`

```

// Mixed Type * f64
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `false`

```
        UnrecoverableError("Not implement: MulFunction::Run");
        return false;
    }
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `float`

```
    result = left * right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `func_name`

```
void RegisterMulFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "*";

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## H

### `HugeIntT`

```
                                       {DataType(LogicalType::kHugeInt)},
                                       &ScalarFunction::BinaryFunctionWithFa...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `IntegerT`

```

// IntegerT * IntegerT = IntegerT, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `i64`

```

// Mixed Type * i64
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `implement`

```
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: MulFunction::Run");
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `import`

```

import :multiply;
import :new_catalog;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:multiply.impl;

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:multiply.impl;

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: MulFunction...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `isinf`

```
    result = left * right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `isnan`

```
    result = left * right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction mul_function_int8(func_name,
                                     {DataType(LogicalType::kTinyInt), DataType(LogicalType::kTinyInt)...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `left`

```
template <>
inline bool MulFunction::Run(TinyIntT left, TinyIntT right, TinyIntT &result) {
    if (__builtin_mul_overflow(left, right, &result)) {
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## M

### `Mixed`

```

// Mixed Type * i64
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `MixedT`

```
template <>
inline bool MulFunction::Run(MixedT, BigIntT, MixedT &) {
    UnrecoverableError("Not implement: MulFunction::Run");
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `MulFunction`

```

struct MulFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `module`

```

module infinity_core:multiply.impl;

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_bfloat16`

```

    ScalarFunction mul_function_bfloat16(func_name,
                                         {DataType(LogicalType::kBFloat16), DataType(LogicalType:...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_double`

```

    ScalarFunction mul_function_double(func_name,
                                       {DataType(LogicalType::kDouble), DataType(LogicalType::kDoub...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_float`

```

    ScalarFunction mul_function_float(func_name,
                                      {DataType(LogicalType::kFloat), DataType(LogicalType::kFloat)}...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_float16`

```

    ScalarFunction mul_function_float16(func_name,
                                        {DataType(LogicalType::kFloat16), DataType(LogicalType::kF...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_int128`

```

    ScalarFunction mul_function_int128(func_name,
                                       {DataType(LogicalType::kHugeInt), DataType(LogicalType::kHug...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_int16`

```

    ScalarFunction mul_function_int16(func_name,
                                      {DataType(LogicalType::kSmallInt), DataType(LogicalType::kSmal...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_int32`

```

    ScalarFunction mul_function_int32(func_name,
                                      {DataType(LogicalType::kInteger), DataType(LogicalType::kInteg...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_int64`

```

    ScalarFunction mul_function_int64(func_name,
                                      {DataType(LogicalType::kBigInt), DataType(LogicalType::kBigInt...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `mul_function_int8`

```

    ScalarFunction mul_function_int8(func_name,
                                     {DataType(LogicalType::kTinyInt), DataType(LogicalType::kTinyInt...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `multiply`

```

module infinity_core:multiply.impl;

```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterMulFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "*";
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: MulFunction::Run");
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `new_catalog`

```
import :multiply;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `overflow`

```

// TinyIntT * TinyIntT = TinyIntT, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## R

### `RegisterMulFunction`

```

void RegisterMulFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "*";
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: MulFunction...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `result`

```
template <>
inline bool MulFunction::Run(TinyIntT left, TinyIntT right, TinyIntT &result) {
    if (__builtin_mul_overflow(left, right, &result)) {
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `return`

```
        UnrecoverableError("Not implement: MulFunction::Run");
        return false;
    }
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `SmallIntT`

```

// SmallIntT * SmallIntT = SmallIntT, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: MulFunction...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `static_cast`

```
    result = left * right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `std`

```
    result = left * right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `string`

```
void RegisterMulFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "*";

```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `struct`

```

struct MulFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## T

### `TinyIntT`

```

// TinyIntT * TinyIntT = TinyIntT, and check overflow
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `Type`

```

// Mixed Type * i64
template <>
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `template`

```
struct MulFunction {
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `typename`

```
struct MulFunction {
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `UnrecoverableError`

```
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: MulFunction::Run");
        return false;
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `void`

```

void RegisterMulFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "*";
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](multiply_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](multiply_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
