# Keywords Index: greater_equals_impl.cpp

**Source:** `src/function/scalar/greater_equals_impl.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `AddFunction`

```
                                           &ScalarFunction::BinaryFunction<CompareType, CompareType, BooleanT, GreaterEqualsFunction>);
    function_s...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline void GreaterEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: GreaterEqualsFunction::Run");
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `BinaryFunction`

```
                                           {DataType(LogicalType::kBoolean)},
                                           &ScalarFunction::BinaryFuncti...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `BooleanT`

```
                                           {DataType(LogicalType::kBoolean)},
                                           &ScalarFunction::BinaryFuncti...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `bigint_greater_equals_mixed`

```

    ScalarFunction bigint_greater_equals_mixed(func_name,
                                               {DataType(LogicalType::kBigInt), DataType(Lo...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `bool`

```
template <>
inline void GreaterEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: GreaterEqualsFunction::Run");
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `CharT`

```
    GenerateGreaterEqualsFunction<VarcharT, ColumnValueReaderTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kVarchar));
    //    ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `ColumnValueReaderTypeGreaterEqualsFunction`

```

struct ColumnValueReaderTypeGreaterEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `CompareType`

```

template <typename CompareType, typename GreaterEqualsFunction>
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &functio...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterGreaterEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = ">=";
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## D

### `DataType`

```
template <typename CompareType, typename GreaterEqualsFunction>
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `DateT`

```

    GenerateGreaterEqualsFunction<DateT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateGreaterEqualsFunc...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `DateTimeT`

```
    GenerateGreaterEqualsFunction<TimeT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kTime));
    GenerateGreaterEqualsFunct...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Decimal128T`

```
    //    GenerateGreaterEqualsFunction<Decimal64T>(function_set_ptr, DataType(LogicalType::kDecimal64));
    //    GenerateGreaterEqualsFunction<Deci...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Decimal16T`

```

    //    GenerateGreaterEqualsFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateGreaterEqualsFunction<Dec...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Decimal32T`

```
    //    GenerateGreaterEqualsFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateGreaterEqualsFunction<Deci...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Decimal64T`

```
    //    GenerateGreaterEqualsFunction<Decimal32T>(function_set_ptr, DataType(LogicalType::kDecimal32));
    //    GenerateGreaterEqualsFunction<Deci...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline void GreaterEqualsFunction::Run(MixedT, DoubleT, bool &) {
    UnrecoverableError("Not implement: GreaterEqualsFunction::Run");
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `double_greater_equals_mixed`

```

    ScalarFunction double_greater_equals_mixed(func_name,
                                               {DataType(LogicalType::kDouble), DataType(Lo...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## F

### `FloatT`

```
    GenerateGreaterEqualsFunction<HugeIntT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kHugeInt));
    GenerateGreaterEqual...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `false`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `func_name`

```
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = ">="...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `function_set_ptr`

```
template <typename CompareType, typename GreaterEqualsFunction>
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## G

### `GenerateGreaterEqualsFunction`

```
template <typename CompareType, typename GreaterEqualsFunction>
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `GreaterEqualsFunction`

```

struct GreaterEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `greater_equals`

```

module infinity_core:greater_equals.impl;

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `greater_equals_function`

```
    std::string func_name = ">=";
    ScalarFunction greater_equals_function(func_name,
                                           {data_type, data_ty...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    GenerateGreaterEqualsFunction<BigIntT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kBigInt));
    GenerateGreaterEqualsF...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `IntegerT`

```
    GenerateGreaterEqualsFunction<SmallIntT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kSmallInt));
    GenerateGreaterEqu...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `implement`

```
inline void GreaterEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: GreaterEqualsFunction::Run");
}
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `import`

```

import :greater_equals;
import :new_catalog;
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:greater_equals.impl;

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:greater_equals.impl;

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `LogicalType`

```
                                           {data_type, data_type},
                                           {DataType(LogicalType::kBoolean)},
     ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## M

### `MixedT`

```
template <>
inline void GreaterEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: GreaterEqualsFunction::Run");
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `mix_greater_equals_bigint`

```

    ScalarFunction mix_greater_equals_bigint(func_name,
                                             {DataType(LogicalType::kMixed), DataType(Logical...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `mix_greater_equals_double`

```

    ScalarFunction mix_greater_equals_double(func_name,
                                             {DataType(LogicalType::kMixed), DataType(Logical...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `mix_greater_equals_varchar`

```

    ScalarFunction mix_greater_equals_varchar(func_name,
                                              {DataType(LogicalType::kMixed), DataType(Logic...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `module`

```

module infinity_core:greater_equals.impl;

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterGreaterEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = ">=";
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Not`

```
inline void GreaterEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: GreaterEqualsFunction::Run");
}
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `new_catalog`

```
import :greater_equals;
import :new_catalog;
import :status;
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## P

### `PODTypeGreaterEqualsFunction`

```

struct PODTypeGreaterEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## R

### `RegisterGreaterEqualsFunction`

```

void RegisterGreaterEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = ">=";
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
template <typename CompareType, typename GreaterEqualsFunction>
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
template <typename CompareType, typename GreaterEqualsFunction>
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `SetValue`

```
    static inline void Run(TA left, TB right, TC &result) {
        result.SetValue(left >= right);
    }
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `SmallIntT`

```
    GenerateGreaterEqualsFunction<TinyIntT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateGreaterEqual...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `shared_ptr`

```
template <typename CompareType, typename GreaterEqualsFunction>
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `static_assert`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `string`

```
static void GenerateGreaterEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = ">="...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `strong_ordering`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) != std::strong_ordering:...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `struct`

```

struct GreaterEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## T

### `ThreeWayCompareReaderValue`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) != std::strong_ordering:...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `TimeT`

```
    GenerateGreaterEqualsFunction<DateT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateGreaterEqualsFunct...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `TimestampT`

```
    GenerateGreaterEqualsFunction<DateTimeT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kDateTime));
    GenerateGreaterEqu...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `TimestampTZT`

```
    GenerateGreaterEqualsFunction<TimestampT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kTimestamp));
    //    GenerateGr...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `TinyIntT`

```

    GenerateGreaterEqualsFunction<TinyIntT, PODTypeGreaterEqualsFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateGreaterEqua...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `template`

```
struct GreaterEqualsFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `typename`

```
struct GreaterEqualsFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `UnrecoverableError`

```
inline void GreaterEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: GreaterEqualsFunction::Run");
}
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Unsupported`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void GreaterEqualsFunction::Run(MixedT, VarcharT, bool &) {
    UnrecoverableError("Not implement: GreaterEqualsFunction::Run");
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `varchar_greater_equals_mixed`

```

    ScalarFunction varchar_greater_equals_mixed(func_name,
                                                {DataType(LogicalType::kVarchar), DataType...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_equals_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
