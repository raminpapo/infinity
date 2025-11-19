# Keywords Index: subtract_impl.cpp

**Source:** `src/function/scalar/subtract_impl.cpp`
**Total Keywords:** 157

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `AddFunction`

```

    //    GenerateAddFunction<bool>(function_set_ptr, LogicalTypeId::kBoolean);
    ScalarFunction sub_function_int8(func_name,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `auto`

```
    result = left - right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `BFloat16T`

```

// BFloat16T - BFloat16T = BFloat16T, and check overflow
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline bool SubFunction::Run(BigIntT left, BigIntT right, BigIntT &result) {
    if (__builtin_sub_overflow(left, right, &result)) {
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `BinaryFunctionWithFailure`

```
                                     {DataType(LogicalType::kTinyInt)},
                                     &ScalarFunction::BinaryFunctionWithFailur...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: SubFunction...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterSubtractFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "-";
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `check`

```

// HugeIntT - HugeIntT = HugeIntT, and check overflow
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `const`

```
    result = left - right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction sub_function_int8(func_name,
                                     {DataType(LogicalType::kTinyInt), DataType(LogicalType::kTinyInt)...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `DateT`

```

// DateT - Interval
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `DateTime`

```

// DateTime - Interval
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `DateTimeT`

```
template <>
inline bool SubFunction::Run(DateTimeT left, IntervalT right, DateTimeT &result) {
    return DateTimeT::Subtract(left, right, result);
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Decimal`

```

// Decimal - Decimal = Decimal
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `DecimalT`

```
template <>
inline bool SubFunction::Run(DecimalT, DecimalT, DecimalT &) {
    UnrecoverableError("Not implement: SubFunction::Run");
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `DoubleT`

```

// DoubleT - DoubleT = DoubleT, and check overflow
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `double`

```

    ScalarFunction sub_function_double(func_name,
                                       {DataType(LogicalType::kDouble), DataType(LogicalType::kDoub...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## F

### `Float16T`

```

// Float16T - Float16T = Float16T, and check overflow
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `FloatT`

```

// FloatT - FloatT = FloatT, and check overflow
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `f64`

```

// Mixed Type - f64
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `false`

```
    if (__builtin_sub_overflow(left, right, &result)) {
        return false;
    }
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `float`

```
    result = left - right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `func_name`

```
void RegisterSubtractFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "-";

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## G

### `GenerateAddFunction`

```

    //    GenerateAddFunction<bool>(function_set_ptr, LogicalTypeId::kBoolean);
    ScalarFunction sub_function_int8(func_name,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## H

### `HugeIntT`

```

// HugeIntT - HugeIntT = HugeIntT, and check overflow
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `IntegerT`

```
template <>
inline bool SubFunction::Run(IntegerT left, IntegerT right, IntegerT &result) {
    if (__builtin_sub_overflow(left, right, &result)) {
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Interval`

```

// DateT - Interval
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `IntervalT`

```
template <>
inline bool SubFunction::Run(DateT left, IntervalT right, DateT &result) {
    return DateT::Subtract(left, right, result);
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `i64`

```

// Mixed Type - i64
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `implement`

```
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: SubFunction::Run");
    }
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `import`

```

import :subtract;
import :new_catalog;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:subtract.impl;

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:subtract.impl;

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: SubFunction...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `isinf`

```
    result = left - right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `isnan`

```
    result = left - right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `LogicalType`

```

    //    GenerateAddFunction<bool>(function_set_ptr, LogicalTypeId::kBoolean);
    ScalarFunction sub_function_int8(func_name,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `LogicalTypeId`

```

    //    GenerateAddFunction<bool>(function_set_ptr, LogicalTypeId::kBoolean);
    ScalarFunction sub_function_int8(func_name,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `left`

```
template <>
inline bool SubFunction::Run(TinyIntT left, TinyIntT right, TinyIntT &result) {
    if (__builtin_sub_overflow(left, right, &result)) {
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## M

### `Mixed`

```

// Mixed Type - i64
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `MixedT`

```
template <>
inline bool SubFunction::Run(MixedT, BigIntT, MixedT &) {
    UnrecoverableError("Not implement: SubFunction::Run");
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `module`

```

module infinity_core:subtract.impl;

```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterSubtractFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "-";
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Not`

```
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: SubFunction::Run");
    }
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `new_catalog`

```
import :subtract;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `overflow`

```
inline bool SubFunction::Run(TinyIntT left, TinyIntT right, TinyIntT &result) {
    if (__builtin_sub_overflow(left, right, &result)) {
        return...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## R

### `RegisterSubtractFunction`

```

void RegisterSubtractFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "-";
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: SubFunction...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `result`

```
template <>
inline bool SubFunction::Run(TinyIntT left, TinyIntT right, TinyIntT &result) {
    if (__builtin_sub_overflow(left, right, &result)) {
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `return`

```
    if (__builtin_sub_overflow(left, right, &result)) {
        return false;
    }
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `SmallIntT`

```
template <>
inline bool SubFunction::Run(SmallIntT left, SmallIntT right, SmallIntT &result) {
    if (__builtin_sub_overflow(left, right, &result)) {
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `SubFunction`

```

struct SubFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Subtract`

```
inline bool SubFunction::Run(DateT left, IntervalT right, DateT &result) {
    return DateT::Subtract(left, right, result);
}
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: SubFunction...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `static_cast`

```
    result = left - right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `std`

```
    result = left - right;
    if (const auto f = static_cast<float>(result); std::isnan(f) || std::isinf(f)) {
        return false;
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `string`

```
void RegisterSubtractFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "-";

```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `struct`

```

struct SubFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_bfloat16`

```

    ScalarFunction sub_function_bfloat16(func_name,
                                         {DataType(LogicalType::kBFloat16), DataType(LogicalType:...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_bigint_mixed`

```

    ScalarFunction sub_function_bigint_mixed(func_name,
                                             {DataType(LogicalType::kBigInt), DataType(Logica...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_date_interval`

```

    ScalarFunction sub_function_date_interval(func_name,
                                              {DataType(LogicalType::kDate), DataType(Logica...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_datetime_interval`

```

    ScalarFunction sub_function_datetime_interval(func_name,
                                                  {DataType(LogicalType::kDateTime), Dat...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_decimal`

```

    ScalarFunction sub_function_decimal(func_name,
                                        {DataType(LogicalType::kDecimal), DataType(LogicalType::kD...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_double`

```

    ScalarFunction sub_function_double(func_name,
                                       {DataType(LogicalType::kDouble), DataType(LogicalType::kDoub...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_double_mixed`

```

    ScalarFunction sub_function_double_mixed(func_name,
                                             {DataType(LogicalType::kDouble), DataType(Logica...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_float`

```

    ScalarFunction sub_function_float(func_name,
                                      {DataType(LogicalType::kFloat), DataType(LogicalType::kFloat)}...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_float16`

```

    ScalarFunction sub_function_float16(func_name,
                                        {DataType(LogicalType::kFloat16), DataType(LogicalType::kF...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_int128`

```

    ScalarFunction sub_function_int128(func_name,
                                       {DataType(LogicalType::kHugeInt), DataType(LogicalType::kHug...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_int16`

```

    ScalarFunction sub_function_int16(func_name,
                                      {DataType(LogicalType::kSmallInt), DataType(LogicalType::kSmal...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_int32`

```

    ScalarFunction sub_function_int32(func_name,
                                      {DataType(LogicalType::kInteger), DataType(LogicalType::kInteg...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_int64`

```

    ScalarFunction sub_function_int64(func_name,
                                      {DataType(LogicalType::kBigInt), DataType(LogicalType::kBigInt...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_int8`

```
    //    GenerateAddFunction<bool>(function_set_ptr, LogicalTypeId::kBoolean);
    ScalarFunction sub_function_int8(func_name,
                      ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_mixed_bigint`

```

    ScalarFunction sub_function_mixed_bigint(func_name,
                                             {DataType(LogicalType::kMixed), DataType(Logical...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_mixed_double`

```

    ScalarFunction sub_function_mixed_double(func_name,
                                             {DataType(LogicalType::kMixed), DataType(Logical...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_mixed_mixed`

```

    ScalarFunction sub_function_mixed_mixed(func_name,
                                            {DataType(LogicalType::kMixed), DataType(LogicalTy...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_time_interval`

```

    ScalarFunction sub_function_time_interval(func_name,
                                              {DataType(LogicalType::kTime), DataType(Logica...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `sub_function_timestamp_interval`

```

    ScalarFunction sub_function_timestamp_interval(func_name,
                                                   {DataType(LogicalType::kTimestamp), ...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `subtract`

```

module infinity_core:subtract.impl;

```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## T

### `TimeT`

```

// TimeT - Interval
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `TimestampT`

```

// TimestampT - Interval
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `TinyIntT`

```
template <>
inline bool SubFunction::Run(TinyIntT left, TinyIntT right, TinyIntT &result) {
    if (__builtin_sub_overflow(left, right, &result)) {
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `Type`

```

// Mixed Type - i64
template <>
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `template`

```
struct SubFunction {
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `typename`

```
struct SubFunction {
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA, TB, TC &) {
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `UnrecoverableError`

```
    static inline bool Run(TA, TB, TC &) {
        UnrecoverableError("Not implement: SubFunction::Run");
    }
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `void`

```

void RegisterSubtractFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "-";
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subtract_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subtract_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
