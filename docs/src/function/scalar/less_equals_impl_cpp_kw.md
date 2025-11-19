# Keywords Index: less_equals_impl.cpp

**Source:** `src/function/scalar/less_equals_impl.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `AddFunction`

```
                                 &ScalarFunction::BinaryFunction<CompareType, CompareType, BooleanT, LessEqualsFunction>);
    function_set_ptr->AddFu...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline void LessEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessEqualsFunction::Run");
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `BinaryFunction`

```
                                 {DataType(LogicalType::kBoolean)},
                                 &ScalarFunction::BinaryFunction<CompareType, Comp...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `BooleanT`

```
                                 {DataType(LogicalType::kBoolean)},
                                 &ScalarFunction::BinaryFunction<CompareType, Comp...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `bigint_less_equals_mixed`

```

    ScalarFunction bigint_less_equals_mixed(func_name,
                                            {DataType(LogicalType::kBigInt), DataType(LogicalT...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `bool`

```
template <>
inline void LessEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessEqualsFunction::Run");
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `CharT`

```
    GenerateLessEqualsFunction<VarcharT, ColumnValueReaderTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kVarchar));
    //    Genera...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `ColumnValueReaderTypeLessEqualsFunction`

```

struct ColumnValueReaderTypeLessEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `CompareType`

```

template <typename CompareType, typename LessEqualsFunction>
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterLessEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<=";
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## D

### `DataType`

```
template <typename CompareType, typename LessEqualsFunction>
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_p...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `DateT`

```

    GenerateLessEqualsFunction<DateT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateLessEqualsFunction<Time...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `DateTimeT`

```
    GenerateLessEqualsFunction<TimeT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kTime));
    GenerateLessEqualsFunction<DateT...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Decimal128T`

```
    //    GenerateLessEqualsFunction<Decimal64T>(function_set_ptr, DataType(LogicalType::kDecimal64));
    //    GenerateLessEqualsFunction<Decimal128...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Decimal16T`

```

    //    GenerateLessEqualsFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateLessEqualsFunction<Decimal32...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Decimal32T`

```
    //    GenerateLessEqualsFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateLessEqualsFunction<Decimal32T...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Decimal64T`

```
    //    GenerateLessEqualsFunction<Decimal32T>(function_set_ptr, DataType(LogicalType::kDecimal32));
    //    GenerateLessEqualsFunction<Decimal64T...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline void LessEqualsFunction::Run(MixedT, DoubleT, bool &) {
    UnrecoverableError("Not implement: LessEqualsFunction::Run");
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `double_less_equals_mixed`

```

    ScalarFunction double_less_equals_mixed(func_name,
                                            {DataType(LogicalType::kDouble), DataType(LogicalT...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## F

### `FloatT`

```
    GenerateLessEqualsFunction<HugeIntT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kHugeInt));
    GenerateLessEqualsFunction...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `false`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `func_name`

```
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = "<=";
 ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `function_set_ptr`

```
template <typename CompareType, typename LessEqualsFunction>
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_p...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## G

### `GenerateEqualsFunction`

```

    //    GenerateEqualsFunction<MixedT>(function_set_ptr, DataType(LogicalType::kMixed));

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `GenerateLessEqualsFunction`

```
template <typename CompareType, typename LessEqualsFunction>
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_p...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `greater`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) != std::strong_ordering:...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    GenerateLessEqualsFunction<BigIntT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kBigInt));
    GenerateLessEqualsFunction<H...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `IntegerT`

```
    GenerateLessEqualsFunction<SmallIntT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kSmallInt));
    GenerateLessEqualsFuncti...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `implement`

```
inline void LessEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessEqualsFunction::Run");
}
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `import`

```

import :less_equals;
import :new_catalog;
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:less_equals.impl;

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:less_equals.impl;

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `LessEqualsFunction`

```

struct LessEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `LogicalType`

```
                                 {data_type, data_type},
                                 {DataType(LogicalType::kBoolean)},
                         ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `less_equals`

```

module infinity_core:less_equals.impl;

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `less_function`

```
    std::string func_name = "<=";
    ScalarFunction less_function(func_name,
                                 {data_type, data_type},
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## M

### `MixedT`

```
template <>
inline void LessEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessEqualsFunction::Run");
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `mix_less_equals_bigint`

```

    ScalarFunction mix_less_equals_bigint(func_name,
                                          {DataType(LogicalType::kMixed), DataType(LogicalType::...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `mix_less_equals_double`

```

    ScalarFunction mix_less_equals_double(func_name,
                                          {DataType(LogicalType::kMixed), DataType(LogicalType::...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `mix_less_equals_varchar`

```

    ScalarFunction mix_less_equals_varchar(func_name,
                                           {DataType(LogicalType::kMixed), DataType(LogicalType...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `module`

```

module infinity_core:less_equals.impl;

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterLessEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<=";
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Not`

```
inline void LessEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessEqualsFunction::Run");
}
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `new_catalog`

```
import :less_equals;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## P

### `PODTypeLessEqualsFunction`

```

struct PODTypeLessEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## R

### `RegisterLessEqualsFunction`

```

void RegisterLessEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<=";
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
template <typename CompareType, typename LessEqualsFunction>
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_p...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
template <typename CompareType, typename LessEqualsFunction>
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_p...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `SetValue`

```
    static inline void Run(TA left, TB right, TC &result) {
        result.SetValue(left <= right);
    }
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `SmallIntT`

```
    GenerateLessEqualsFunction<TinyIntT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateLessEqualsFunction...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `shared_ptr`

```
template <typename CompareType, typename LessEqualsFunction>
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_p...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `static_assert`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `string`

```
static void GenerateLessEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = "<=";
 ...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `strong_ordering`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) != std::strong_ordering:...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `struct`

```

struct LessEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## T

### `ThreeWayCompareReaderValue`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) != std::strong_ordering:...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `TimeT`

```
    GenerateLessEqualsFunction<DateT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateLessEqualsFunction<TimeT...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `TimestampT`

```
    GenerateLessEqualsFunction<DateTimeT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kDateTime));
    GenerateLessEqualsFuncti...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `TimestampTZT`

```
    GenerateLessEqualsFunction<TimestampT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kTimestamp));
    //    GenerateLessEqua...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `TinyIntT`

```

    GenerateLessEqualsFunction<TinyIntT, PODTypeLessEqualsFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateLessEqualsFunctio...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `template`

```
struct LessEqualsFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `type`

```

import internal_types;
import data_type;
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `typename`

```
struct LessEqualsFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `UnrecoverableError`

```
inline void LessEqualsFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessEqualsFunction::Run");
}
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Unsupported`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void LessEqualsFunction::Run(MixedT, VarcharT, bool &) {
    UnrecoverableError("Not implement: LessEqualsFunction::Run");
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `varchar_less_equals_mixed`

```

    ScalarFunction varchar_less_equals_mixed(func_name,
                                             {DataType(LogicalType::kVarchar), DataType(Logic...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_equals_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
