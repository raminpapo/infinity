# Keywords Index: less_impl.cpp

**Source:** `src/function/scalar/less_impl.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `AddFunction`

```
                                 &ScalarFunction::BinaryFunction<CompareType, CompareType, BooleanT, LessFunction>);
    function_set_ptr->AddFunction...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline void LessFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessFunction::Run");
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `BinaryFunction`

```
                                 {DataType(LogicalType::kBoolean)},
                                 &ScalarFunction::BinaryFunction<CompareType, Comp...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `BooleanT`

```
                                 {DataType(LogicalType::kBoolean)},
                                 &ScalarFunction::BinaryFunction<CompareType, Comp...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `bigint_less_mixed`

```

    ScalarFunction bigint_less_mixed(func_name,
                                     {DataType(LogicalType::kBigInt), DataType(LogicalType::kMixed)},
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `bool`

```
template <>
inline void LessFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessFunction::Run");
```

[↑ Back to docs](less_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `CharT`

```
    GenerateLessFunction<VarcharT, ColumnValueReaderTypeLessFunction>(function_set_ptr, DataType(LogicalType::kVarchar));
    //    GenerateLessFuncti...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `ColumnValueReaderTypeLessFunction`

```

struct ColumnValueReaderTypeLessFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `CompareType`

```

template <typename CompareType, typename LessFunction>
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataTyp...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterLessFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<";
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](less_impl_cpp_docs.md)


## D

### `DataType`

```
template <typename CompareType, typename LessFunction>
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `DateT`

```

    GenerateLessFunction<DateT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateLessFunction<TimeT, PODTypeLessFunc...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `DateTimeT`

```
    GenerateLessFunction<TimeT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kTime));
    GenerateLessFunction<DateTimeT, PODTypeLessF...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Decimal128T`

```
    //    GenerateLessFunction<Decimal64T>(function_set_ptr, DataType(LogicalType::kDecimal64));
    //    GenerateLessFunction<Decimal128T>(function_...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Decimal16T`

```

    //    GenerateLessFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateLessFunction<Decimal32T>(function_...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Decimal32T`

```
    //    GenerateLessFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateLessFunction<Decimal32T>(function_s...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Decimal64T`

```
    //    GenerateLessFunction<Decimal32T>(function_set_ptr, DataType(LogicalType::kDecimal32));
    //    GenerateLessFunction<Decimal64T>(function_s...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline void LessFunction::Run(MixedT, DoubleT, bool &) {
    UnrecoverableError("Not implement: LessFunction::Run");
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `double_less_mixed`

```

    ScalarFunction double_less_mixed(func_name,
                                     {DataType(LogicalType::kDouble), DataType(LogicalType::kMixed)},
```

[↑ Back to docs](less_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)


## F

### `FloatT`

```
    GenerateLessFunction<HugeIntT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kHugeInt));
    GenerateLessFunction<FloatT, PODTypeLe...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `false`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `func_name`

```
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = "<";

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `function_set_ptr`

```
template <typename CompareType, typename LessFunction>
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType...
```

[↑ Back to docs](less_impl_cpp_docs.md)


## G

### `GenerateEqualsFunction`

```

    //    GenerateEqualsFunction<MixedT>(function_set_ptr, DataType(LogicalType::kMixed));

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `GenerateLessFunction`

```
template <typename CompareType, typename LessFunction>
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    GenerateLessFunction<BigIntT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kBigInt));
    GenerateLessFunction<HugeIntT, PODTypeLe...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `IntegerT`

```
    GenerateLessFunction<SmallIntT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kSmallInt));
    GenerateLessFunction<IntegerT, PODTy...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `implement`

```
inline void LessFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessFunction::Run");
}
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `import`

```

import :less;
import :new_catalog;
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:less.impl;

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:less.impl;

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](less_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `LessFunction`

```

struct LessFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `LogicalType`

```
                                 {data_type, data_type},
                                 {DataType(LogicalType::kBoolean)},
                         ...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `less_function`

```

    ScalarFunction less_function(func_name,
                                 {data_type, data_type},
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](less_impl_cpp_docs.md)


## M

### `MixedT`

```
template <>
inline void LessFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessFunction::Run");
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `mix_less_bigint`

```

    ScalarFunction mix_less_bigint(func_name,
                                   {DataType(LogicalType::kMixed), DataType(LogicalType::kBigInt)},
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `mix_less_double`

```

    ScalarFunction mix_less_double(func_name,
                                   {DataType(LogicalType::kMixed), DataType(LogicalType::kDouble)},
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `mix_less_varchar`

```

    ScalarFunction mix_less_varchar(func_name,
                                    {DataType(LogicalType::kMixed), DataType(LogicalType::kVarchar)},
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `module`

```

module infinity_core:less.impl;

```

[↑ Back to docs](less_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterLessFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<";
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Not`

```
inline void LessFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessFunction::Run");
}
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `new_catalog`

```
import :less;
import :new_catalog;
import :status;
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_impl_cpp_docs.md)


## P

### `PODTypeLessFunction`

```

struct PODTypeLessFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_impl_cpp_docs.md)


## R

### `RegisterLessFunction`

```

void RegisterLessFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<";
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](less_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
template <typename CompareType, typename LessFunction>
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
template <typename CompareType, typename LessFunction>
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `SetValue`

```
    static inline void Run(TA left, TB right, TC &result) {
        result.SetValue(left < right);
    }
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `SmallIntT`

```
    GenerateLessFunction<TinyIntT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateLessFunction<SmallIntT, PODTyp...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `shared_ptr`

```
template <typename CompareType, typename LessFunction>
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `static_assert`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `string`

```
static void GenerateLessFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = "<";

```

[↑ Back to docs](less_impl_cpp_docs.md)

### `strong_ordering`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) == std::strong_ordering:...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `struct`

```

struct LessFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](less_impl_cpp_docs.md)


## T

### `ThreeWayCompareReaderValue`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(ThreeWayCompareReaderValue(left, right) == std::strong_ordering:...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `TimeT`

```
    GenerateLessFunction<DateT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateLessFunction<TimeT, PODTypeLessFunct...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `TimestampT`

```
    GenerateLessFunction<DateTimeT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kDateTime));
    GenerateLessFunction<TimestampT, POD...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `TimestampTZT`

```
    GenerateLessFunction<TimestampT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kTimestamp));
    //    GenerateLessFunction<Timesta...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `TinyIntT`

```

    GenerateLessFunction<TinyIntT, PODTypeLessFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateLessFunction<SmallIntT, PODTy...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `template`

```
struct LessFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `typename`

```
struct LessFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](less_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `UnrecoverableError`

```
inline void LessFunction::Run(MixedT, BigIntT, bool &) {
    UnrecoverableError("Not implement: LessFunction::Run");
}
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Unsupported`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void LessFunction::Run(MixedT, VarcharT, bool &) {
    UnrecoverableError("Not implement: LessFunction::Run");
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `varchar_less_mixed`

```

    ScalarFunction varchar_less_mixed(func_name,
                                      {DataType(LogicalType::kVarchar), DataType(LogicalType::kMixed...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](less_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](less_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](less_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](less_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
