# Keywords Index: equals_impl.cpp

**Source:** `src/function/scalar/equals_impl.cpp`
**Total Keywords:** 156

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `AddFunction`

```
                                   &ScalarFunction::BinaryFunction<CompareType, CompareType, BooleanT, EqualsFunction>);
    function_set_ptr->AddFunc...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline void EqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `BinaryFunction`

```
                                   DataType(LogicalType::kBoolean),
                                   &ScalarFunction::BinaryFunction<CompareType, Co...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `BitmapT`

```
    //
    //    GenerateEqualsFunction<BitmapT>(function_set_ptr, DataType(LogicalType::kBitmap));
    //    GenerateEqualsFunction<UuidT>(function_s...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `BlobT`

```
    //    GenerateEqualsFunction<UuidT>(function_set_ptr, DataType(LogicalType::kUuid));
    //    GenerateEqualsFunction<BlobT>(function_set_ptr, Dat...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `BooleanEqualsFunction`

```

struct BooleanEqualsFunction {
    // keep compatible with template Run call
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `BooleanT`

```
                                   DataType(LogicalType::kBoolean),
                                   &ScalarFunction::BinaryFunction<CompareType, Co...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `BoxT`

```
    //    GenerateEqualsFunction<LineSegT>(function_set_ptr, DataType(LogicalType::kLineSeg));
    //    GenerateEqualsFunction<BoxT>(function_set_ptr...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `bigint_equals_mixed`

```

    ScalarFunction bigint_equals_mixed(func_name,
                                       {DataType(LogicalType::kBigInt), DataType(LogicalType::kMixe...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `bool`

```
template <>
inline void BooleanEqualsFunction::Run<bool, bool, bool>(bool left, bool right, bool &result) {
    result = (left == right);
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `CharT`

```
    GenerateEqualsFunction<VarcharT, ColumnValueReaderTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kVarchar));
    //    GenerateEquals...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `CheckReaderValueEquality`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(CheckReaderValueEquality(left, right));
    }
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `CircleT`

```
    //    GenerateEqualsFunction<PolygonT>(function_set_ptr, DataType(LogicalType::kPolygon));
    //    GenerateEqualsFunction<CircleT>(function_set_...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `ColumnValueReaderTypeEqualsFunction`

```

struct ColumnValueReaderTypeEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `CompareType`

```

template <typename CompareType, typename EqualsFunction>
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Dat...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `call`

```
struct BooleanEqualsFunction {
    // keep compatible with template Run call
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "=";
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `compatible`

```
struct BooleanEqualsFunction {
    // keep compatible with template Run call
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## D

### `DataType`

```
template <typename CompareType, typename EqualsFunction>
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Data...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `DateT`

```

    GenerateEqualsFunction<DateT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateEqualsFunction<TimeT, PODTypeEq...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `DateTimeT`

```
    GenerateEqualsFunction<TimeT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kTime));
    GenerateEqualsFunction<DateTimeT, PODTyp...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Decimal128T`

```
    //    GenerateEqualsFunction<Decimal64T>(function_set_ptr, DataType(LogicalType::kDecimal64));
    //    GenerateEqualsFunction<Decimal128T>(funct...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Decimal16T`

```

    //    GenerateEqualsFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateEqualsFunction<Decimal32T>(funct...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Decimal32T`

```
    //    GenerateEqualsFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateEqualsFunction<Decimal32T>(functi...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Decimal64T`

```
    //    GenerateEqualsFunction<Decimal32T>(function_set_ptr, DataType(LogicalType::kDecimal32));
    //    GenerateEqualsFunction<Decimal64T>(functi...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline void EqualsFunction::Run(MixedT, DoubleT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `double_equals_mixed`

```

    ScalarFunction double_equals_mixed(func_name,
                                       {DataType(LogicalType::kDouble), DataType(LogicalType::kMixe...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## E

### `EmbeddingT`

```
    //    GenerateEqualsFunction<BlobT>(function_set_ptr, DataType(LogicalType::kBlob));
    //    GenerateEqualsFunction<EmbeddingT>(function_set_ptr...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `EqualsFunction`

```

struct EqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `equals`

```

module infinity_core:equals.impl;

```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `equals_function`

```
    std::string func_name = "=";
    ScalarFunction equals_function(func_name,
                                   {data_type, data_type},
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## F

### `FloatT`

```
    GenerateEqualsFunction<HugeIntT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kHugeInt));
    GenerateEqualsFunction<FloatT, POD...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `false`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `func_name`

```
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = "=";
    Sc...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `function_set_ptr`

```
template <typename CompareType, typename EqualsFunction>
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Data...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## G

### `GenerateEqualsFunction`

```
template <typename CompareType, typename EqualsFunction>
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Data...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    GenerateEqualsFunction<BigIntT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kBigInt));
    GenerateEqualsFunction<HugeIntT, POD...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `IntegerT`

```
    GenerateEqualsFunction<SmallIntT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kSmallInt));
    GenerateEqualsFunction<IntegerT,...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `IntervalT`

```
    //    GenerateEqualsFunction<TimestampTZT>(function_set_ptr, DataType(LogicalType::kTimestampTZ));
    //    GenerateEqualsFunction<IntervalT>(fun...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `implemented`

```
inline void EqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `import`

```

import :equals;
import :new_catalog;
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:equals.impl;

```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:equals.impl;

```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `keep`

```
struct BooleanEqualsFunction {
    // keep compatible with template Run call
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `LineSegT`

```
    //    GenerateEqualsFunction<LineT>(function_set_ptr, DataType(LogicalType::kLine));
    //    GenerateEqualsFunction<LineSegT>(function_set_ptr, ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `LineT`

```
    //    GenerateEqualsFunction<PointT>(function_set_ptr, DataType(LogicalType::kPoint));
    //    GenerateEqualsFunction<LineT>(function_set_ptr, D...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `LogicalType`

```
                                   {data_type, data_type},
                                   DataType(LogicalType::kBoolean),
                       ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## M

### `MixedT`

```
template <>
inline void EqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `mix_equals_bigint`

```

    ScalarFunction mix_equals_bigint(func_name,
                                     {DataType(LogicalType::kMixed), DataType(LogicalType::kBigInt)},
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `mix_equals_double`

```

    ScalarFunction mix_equals_double(func_name,
                                     {DataType(LogicalType::kMixed), DataType(LogicalType::kDouble)},
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `mix_equals_varchar`

```

    ScalarFunction mix_equals_varchar(func_name,
                                      {DataType(LogicalType::kMixed), DataType(LogicalType::kVarchar...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `module`

```

module infinity_core:equals.impl;

```

[↑ Back to docs](equals_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "=";
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Not`

```
inline void EqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `NotSupport`

```
inline void EqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `new_catalog`

```
import :equals;
import :new_catalog;
import :status;
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## P

### `PODTypeEqualsFunction`

```

struct PODTypeEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `PathT`

```
    //    GenerateEqualsFunction<BoxT>(function_set_ptr, DataType(LogicalType::kBox));
    //    GenerateEqualsFunction<PathT>(function_set_ptr, DataT...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `PointT`

```

    //    GenerateEqualsFunction<PointT>(function_set_ptr, DataType(LogicalType::kPoint));
    //    GenerateEqualsFunction<LineT>(function_set_ptr, ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `PolygonT`

```
    //    GenerateEqualsFunction<PathT>(function_set_ptr, DataType(LogicalType::kPath));
    //    GenerateEqualsFunction<PolygonT>(function_set_ptr, ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
}
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `RegisterEqualsFunction`

```

void RegisterEqualsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "=";
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
template <typename CompareType, typename EqualsFunction>
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Data...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
template <typename CompareType, typename EqualsFunction>
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Data...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `SetValue`

```
    static inline void Run(TA left, TB right, TC &result) {
        result.SetValue(left == right);
    }
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `SmallIntT`

```
    GenerateEqualsFunction<TinyIntT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateEqualsFunction<SmallIntT, ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Status`

```
inline void EqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implemented");
    RecoverableError(status);
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `shared_ptr`

```
template <typename CompareType, typename EqualsFunction>
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Data...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `static_assert`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `std`

```
template <typename CompareType, typename EqualsFunction>
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, Data...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `string`

```
static void GenerateEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = "=";
    Sc...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `struct`

```

struct EqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## T

### `TimeT`

```
    GenerateEqualsFunction<DateT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateEqualsFunction<TimeT, PODTypeEqu...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `TimestampT`

```
    GenerateEqualsFunction<DateTimeT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kDateTime));
    GenerateEqualsFunction<Timestamp...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `TimestampTZT`

```
    GenerateEqualsFunction<TimestampT, PODTypeEqualsFunction>(function_set_ptr, DataType(LogicalType::kTimestamp));
    //    GenerateEqualsFunction<T...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `TinyIntT`

```
    GenerateEqualsFunction<BooleanT, BooleanEqualsFunction>(function_set_ptr, DataType(LogicalType::kBoolean));
    GenerateEqualsFunction<TinyIntT, P...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `template`

```
struct EqualsFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `typename`

```
struct EqualsFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Unsupported`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `UuidT`

```
    //    GenerateEqualsFunction<BitmapT>(function_set_ptr, DataType(LogicalType::kBitmap));
    //    GenerateEqualsFunction<UuidT>(function_set_ptr,...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void EqualsFunction::Run(MixedT, VarcharT, bool &) {
    Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `varchar_equals_mixed`

```

    ScalarFunction varchar_equals_mixed(func_name,
                                        {DataType(LogicalType::kVarchar), DataType(LogicalType::kM...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](equals_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](equals_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
