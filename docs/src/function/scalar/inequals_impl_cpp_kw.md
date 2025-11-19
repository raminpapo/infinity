# Keywords Index: inequals_impl.cpp

**Source:** `src/function/scalar/inequals_impl.cpp`
**Total Keywords:** 161

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `AddFunction`

```
                                     &ScalarFunction::BinaryFunction<CompareType, CompareType, BooleanT, InEqualsFunction>);
    function_set_ptr->Add...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline void InEqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `BinaryFunction`

```
                                     DataType(LogicalType::kBoolean),
                                     &ScalarFunction::BinaryFunction<CompareType...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `BitmapT`

```
    //
    //    GenerateInEqualsFunction<BitmapT>(function_set_ptr, DataType(LogicalType::kBitmap));
    //    GenerateInEqualsFunction<UuidT>(functi...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `BlobT`

```
    //    GenerateInEqualsFunction<UuidT>(function_set_ptr, DataType(LogicalType::kUuid));
    //    GenerateInEqualsFunction<BlobT>(function_set_ptr,...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `BooleanInEqualsFunction`

```

struct BooleanInEqualsFunction {
    // keep compatible with template Run call
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `BooleanT`

```
                                     DataType(LogicalType::kBoolean),
                                     &ScalarFunction::BinaryFunction<CompareType...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `BoxT`

```
    //    GenerateInEqualsFunction<LineSegT>(function_set_ptr, DataType(LogicalType::kLineSeg));
    //    GenerateInEqualsFunction<BoxT>(function_set...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `bigint`

```
inline void InEqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
    Recoverable...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `bigint_inequals_mixed`

```

    ScalarFunction bigint_inequals_mixed(func_name,
                                         {DataType(LogicalType::kBigInt), DataType(LogicalType::k...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `bool`

```
template <>
inline void BooleanInEqualsFunction::Run<bool, bool, bool>(bool left, bool right, bool &result) {
    result = (left != right);
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `CharT`

```
    GenerateInEqualsFunction<VarcharT, ColumnValueReaderTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kVarchar));
    //    GenerateIn...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `CheckReaderValueEquality`

```
    static inline void Run(TA &left, TB &right, TC &result) {
        result.SetValue(!CheckReaderValueEquality(left, right));
    }
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `CircleT`

```
    //    GenerateInEqualsFunction<PolygonT>(function_set_ptr, DataType(LogicalType::kPolygon));
    //    GenerateInEqualsFunction<CircleT>(function_...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `ColumnValueReaderTypeInEqualsFunction`

```

struct ColumnValueReaderTypeInEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `CompareType`

```

template <typename CompareType, typename InEqualsFunction>
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr,...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `call`

```
struct BooleanInEqualsFunction {
    // keep compatible with template Run call
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterInEqualFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<>";
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `compatible`

```
struct BooleanInEqualsFunction {
    // keep compatible with template Run call
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## D

### `DataType`

```
template <typename CompareType, typename InEqualsFunction>
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `DateT`

```

    GenerateInEqualsFunction<DateT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateInEqualsFunction<TimeT, POD...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `DateTimeT`

```
    GenerateInEqualsFunction<TimeT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kTime));
    GenerateInEqualsFunction<DateTimeT, ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Decimal128T`

```
    //    GenerateInEqualsFunction<Decimal64T>(function_set_ptr, DataType(LogicalType::kDecimal64));
    //    GenerateInEqualsFunction<Decimal128T>(f...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Decimal16T`

```

    //    GenerateInEqualsFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateInEqualsFunction<Decimal32T>(f...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Decimal32T`

```
    //    GenerateInEqualsFunction<Decimal16T>(function_set_ptr, DataType(LogicalType::kDecimal16));
    //    GenerateInEqualsFunction<Decimal32T>(fu...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Decimal64T`

```
    //    GenerateInEqualsFunction<Decimal32T>(function_set_ptr, DataType(LogicalType::kDecimal32));
    //    GenerateInEqualsFunction<Decimal64T>(fu...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline void InEqualsFunction::Run(MixedT, DoubleT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> double");
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `double`

```
inline void InEqualsFunction::Run(MixedT, DoubleT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> double");
    Recoverable...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `double_inequals_mixed`

```

    ScalarFunction double_inequals_mixed(func_name,
                                         {DataType(LogicalType::kDouble), DataType(LogicalType::k...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## E

### `EmbeddingT`

```
    //    GenerateInEqualsFunction<BlobT>(function_set_ptr, DataType(LogicalType::kBlob));
    //    GenerateInEqualsFunction<EmbeddingT>(function_set...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## F

### `FloatT`

```
    GenerateInEqualsFunction<HugeIntT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kHugeInt));
    GenerateInEqualsFunction<Float...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `false`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `func_name`

```
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = "<>";
   ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `function_set_ptr`

```
template <typename CompareType, typename InEqualsFunction>
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## G

### `GenerateInEqualsFunction`

```
template <typename CompareType, typename InEqualsFunction>
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    GenerateInEqualsFunction<BigIntT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kBigInt));
    GenerateInEqualsFunction<HugeInt...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## I

### `InEqualsFunction`

```

struct InEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `IntegerT`

```
    GenerateInEqualsFunction<SmallIntT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kSmallInt));
    GenerateInEqualsFunction<Int...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `IntervalT`

```
    //    GenerateInEqualsFunction<TimestampTZT>(function_set_ptr, DataType(LogicalType::kTimestampTZ));
    //    GenerateInEqualsFunction<IntervalT>...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `implement`

```
inline void InEqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
    Recoverable...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `import`

```

import :inequals;
import :new_catalog;
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `inequals`

```

module infinity_core:inequals.impl;

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `inequals_function`

```
    std::string func_name = "<>";
    ScalarFunction inequals_function(func_name,
                                     {data_type, data_type},
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:inequals.impl;

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:inequals.impl;

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `keep`

```
struct BooleanInEqualsFunction {
    // keep compatible with template Run call
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `LineSegT`

```
    //    GenerateInEqualsFunction<LineT>(function_set_ptr, DataType(LogicalType::kLine));
    //    GenerateInEqualsFunction<LineSegT>(function_set_p...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `LineT`

```
    //    GenerateInEqualsFunction<PointT>(function_set_ptr, DataType(LogicalType::kPoint));
    //    GenerateInEqualsFunction<LineT>(function_set_pt...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `LogicalType`

```
                                     {data_type, data_type},
                                     DataType(LogicalType::kBoolean),
                   ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## M

### `MixedT`

```
template <>
inline void InEqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `mix_inequals_bigint`

```

    ScalarFunction mix_inequals_bigint(func_name,
                                       {DataType(LogicalType::kMixed), DataType(LogicalType::kBigIn...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `mix_inequals_double`

```

    ScalarFunction mix_inequals_double(func_name,
                                       {DataType(LogicalType::kMixed), DataType(LogicalType::kDoubl...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `mix_inequals_varchar`

```

    ScalarFunction mix_inequals_varchar(func_name,
                                        {DataType(LogicalType::kMixed), DataType(LogicalType::kVar...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `mixed`

```
inline void InEqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
    Recoverable...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `module`

```

module infinity_core:inequals.impl;

```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterInEqualFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<>";
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Not`

```
inline void InEqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
    Recoverable...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `NotSupport`

```
inline void InEqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
    Recoverable...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `new_catalog`

```
import :inequals;
import :new_catalog;
import :status;
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## P

### `PODTypeInEqualsFunction`

```

struct PODTypeInEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `PathT`

```
    //    GenerateInEqualsFunction<BoxT>(function_set_ptr, DataType(LogicalType::kBox));
    //    GenerateInEqualsFunction<PathT>(function_set_ptr, D...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `PointT`

```

    //    GenerateInEqualsFunction<PointT>(function_set_ptr, DataType(LogicalType::kPoint));
    //    GenerateInEqualsFunction<LineT>(function_set_p...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `PolygonT`

```
    //    GenerateInEqualsFunction<PathT>(function_set_ptr, DataType(LogicalType::kPath));
    //    GenerateInEqualsFunction<PolygonT>(function_set_p...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
    RecoverableError(status);
}
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `RegisterInEqualAliasFunction`

```

void RegisterInEqualAliasFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "!=";
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `RegisterInEqualFunction`

```

void RegisterInEqualFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "<>";
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
template <typename CompareType, typename InEqualsFunction>
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
template <typename CompareType, typename InEqualsFunction>
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `SetValue`

```
    static inline void Run(TA left, TB right, TC &result) {
        result.SetValue(left != right);
    }
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `SmallIntT`

```
    GenerateInEqualsFunction<TinyIntT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kTinyInt));
    GenerateInEqualsFunction<Small...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Status`

```
inline void InEqualsFunction::Run(MixedT, BigIntT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> bigint");
    Recoverable...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `shared_ptr`

```
template <typename CompareType, typename InEqualsFunction>
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `static_assert`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `string`

```
static void GenerateInEqualsFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr, DataType data_type) {
    std::string func_name = "<>";
   ...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `struct`

```

struct InEqualsFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## T

### `TimeT`

```
    GenerateInEqualsFunction<DateT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kDate));
    GenerateInEqualsFunction<TimeT, PODT...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `TimestampT`

```
    GenerateInEqualsFunction<DateTimeT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kDateTime));
    GenerateInEqualsFunction<Tim...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `TimestampTZT`

```
    GenerateInEqualsFunction<TimestampT, PODTypeInEqualsFunction>(function_set_ptr, DataType(LogicalType::kTimestamp));
    //    GenerateInEqualsFunc...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `TinyIntT`

```
    GenerateInEqualsFunction<BooleanT, BooleanInEqualsFunction>(function_set_ptr, DataType(LogicalType::kBoolean));
    GenerateInEqualsFunction<TinyI...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `template`

```
struct InEqualsFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `typename`

```
struct InEqualsFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Unsupported`

```
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsupported type");
    }
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `UuidT`

```
    //    GenerateInEqualsFunction<BitmapT>(function_set_ptr, DataType(LogicalType::kBitmap));
    //    GenerateInEqualsFunction<UuidT>(function_set_...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void InEqualsFunction::Run(MixedT, VarcharT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> varchar");
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `varchar`

```
inline void InEqualsFunction::Run(MixedT, VarcharT, bool &) {
    Status status = Status::NotSupport("Not implement: mixed <> varchar");
    Recoverab...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `varchar_inequals_mixed`

```

    ScalarFunction varchar_inequals_mixed(func_name,
                                          {DataType(LogicalType::kVarchar), DataType(LogicalType...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA left, TB right, TC &result) {
        static_assert(false, "Unsuppo...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](inequals_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](inequals_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
