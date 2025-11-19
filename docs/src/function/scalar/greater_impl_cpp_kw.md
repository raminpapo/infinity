# Keywords Index: greater_impl.cpp

**Source:** `src/function/scalar/greater_impl.cpp`
**Total Keywords:** 142

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `AddFunction`

```
                                    &ScalarFunction::BinaryFunction<CompareType, CompareType, bool, GreaterFunction>);
    function_set_ptr->AddFuncti...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline void GreaterFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `BinaryFunction`

```
                                    DataType(LogicalType::kBoolean),
                                    &ScalarFunction::BinaryFunction<CompareType, ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `BooleanT`

```
                                      DataType(LogicalType::kBoolean),
                                      &ScalarFunction::BinaryFunction<MixedT, B...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `bigint_greater_mixed`

```

    ScalarFunction bigint_greater_mixed(func_name,
                                        {DataType(LogicalType::kBigInt), DataType(LogicalType::kMi...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `bool`

```
template <>
inline void GreaterFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `CharT`

```
    GenerateGreaterFunction<VarcharT, ColumnValueReaderTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kVarchar));
    //    GenerateGrea...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `ColumnValueReaderTypeGreaterFunction`

```

struct ColumnValueReaderTypeGreaterFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `CompareType`

```

template <typename CompareType, typename GreaterFunction>
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, D...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterGreaterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = ">";
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## D

### `DataType`

```
template <typename CompareType, typename GreaterFunction>
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Da...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `DateT`

```

    GenerateGreaterFunction<DateT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateGreaterFunction<TimeT, PODTyp...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `DateTimeT`

```
    GenerateGreaterFunction<TimeT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kTime));
    GenerateGreaterFunction<DateTimeT, POD...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Decimal128T`

```
    //    GenerateGreaterFunction<Decimal64T>(function_set_ptr, DataType(LogicalType::kDecimal64));
    //    GenerateGreaterFunction<Decimal128T>(fun...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Decimal16T`

```

    //    GenerateGreaterFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateGreaterFunction<Decimal32T>(fun...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Decimal32T`

```
    //    GenerateGreaterFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateGreaterFunction<Decimal32T>(func...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Decimal64T`

```
    //    GenerateGreaterFunction<Decimal32T>(function_set_ptr, DataType(LogicalType::kDecimal32));
    //    GenerateGreaterFunction<Decimal64T>(func...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline void GreaterFunction::Run(MixedT, DoubleT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `double_greater_mixed`

```

    ScalarFunction double_greater_mixed(func_name,
                                        {DataType(LogicalType::kDouble), DataType(LogicalType::kMi...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## F

### `FloatT`

```
    GenerateGreaterFunction<HugeIntT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kHugeInt));
    GenerateGreaterFunction<FloatT, ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `false`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `func_name`

```
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = ">";
    S...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `function_set_ptr`

```
template <typename CompareType, typename GreaterFunction>
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Da...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## G

### `GenerateEqualsFunction`

```

    //    GenerateEqualsFunction<MixedT>(function_set_ptr, DataType(LogicalType::kMixed));

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `GenerateGreaterFunction`

```
template <typename CompareType, typename GreaterFunction>
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Da...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `GreaterFunction`

```

struct GreaterFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `greater`

```

module infinity_core:greater.impl;

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `greater_function`

```
    std::string func_name = ">";
    ScalarFunction greater_function(func_name,
                                    {data_type, data_type},
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    GenerateGreaterFunction<BigIntT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kBigInt));
    GenerateGreaterFunction<HugeIntT, ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `IntegerT`

```
    GenerateGreaterFunction<SmallIntT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kSmallInt));
    GenerateGreaterFunction<Intege...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `implemented`

```
inline void GreaterFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `import`

```

import :greater;
import :new_catalog;
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:greater.impl;

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:greater.impl;

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `LogicalType`

```
                                    {data_type, data_type},
                                    DataType(LogicalType::kBoolean),
                     ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## M

### `MixedT`

```
template <>
inline void GreaterFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `make_shared`

```
    std::string func_name = ">";
    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `mix_greater_bigint`

```

    ScalarFunction mix_greater_bigint(func_name,
                                      {DataType(LogicalType::kMixed), DataType(LogicalType::kBigInt)...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `mix_greater_double`

```

    ScalarFunction mix_greater_double(func_name,
                                      {DataType(LogicalType::kMixed), DataType(LogicalType::kDouble)...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `mix_greater_varchar`

```

    ScalarFunction mix_greater_varchar(func_name,
                                       {DataType(LogicalType::kMixed), DataType(LogicalType::kVarch...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `module`

```

module infinity_core:greater.impl;

```

[↑ Back to docs](greater_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterGreaterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = ">";
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Not`

```
inline void GreaterFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `NotSupport`

```
inline void GreaterFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `new_catalog`

```
import :greater;
import :new_catalog;
import :status;
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## P

### `PODTypeGreaterFunction`

```

struct PODTypeGreaterFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
}
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `RegisterGreaterFunction`

```

void RegisterGreaterFunction(NewCatalog *catalog_ptr) {
    std::string func_name = ">";
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
template <typename CompareType, typename GreaterFunction>
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Da...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
template <typename CompareType, typename GreaterFunction>
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Da...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `SetValue`

```
    static inline void Run(TA left, TB right, TC &result) {
        result.SetValue(left > right);
    }
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `SmallIntT`

```
    GenerateGreaterFunction<TinyIntT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateGreaterFunction<SmallInt...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Status`

```
inline void GreaterFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `shared_ptr`

```
template <typename CompareType, typename GreaterFunction>
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Da...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `static_assert`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `string`

```
static void GenerateGreaterFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = ">";
    S...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `strong_ordering`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) == std::strong_ordering:...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `struct`

```

struct GreaterFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## T

### `ThreeWayCompareReaderValue`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) == std::strong_ordering:...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `TimeT`

```
    GenerateGreaterFunction<DateT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateGreaterFunction<TimeT, PODType...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `TimestampT`

```
    GenerateGreaterFunction<DateTimeT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kDateTime));
    GenerateGreaterFunction<Timest...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `TimestampTZT`

```
    GenerateGreaterFunction<TimestampT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kTimestamp));
    //    GenerateGreaterFunctio...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `TinyIntT`

```

    GenerateGreaterFunction<TinyIntT, PODTypeGreaterFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateGreaterFunction<SmallIn...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `template`

```
struct GreaterFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `typename`

```
struct GreaterFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Unsupported`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void GreaterFunction::Run(MixedT, VarcharT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `varchar_greater_mixed`

```

    ScalarFunction varchar_greater_mixed(func_name,
                                         {DataType(LogicalType::kVarchar), DataType(LogicalType::...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](greater_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](greater_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
