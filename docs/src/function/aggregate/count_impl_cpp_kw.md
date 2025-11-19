# Keywords Index: count_impl.cpp

**Source:** `src/function/aggregate/count_impl.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `AddFunction`

```
                                                                                                            DataType(LogicalType::kBigInt));
        f...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `AddFunctionSet`

```
    }
    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `AggregateFunction`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `AggregateFunctionSet`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `ArrayT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<ArrayT, BigIntT>, ArrayT, BigIntT>(func_name, DataType(LogicalType::k...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `aggregate_function`

```
import :infinity_exception;
import :aggregate_function;
import :aggregate_function_set;
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `aggregate_function_set`

```
import :aggregate_function;
import :aggregate_function_set;

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](count_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `BFloat16T`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<BFloat16T, BigIntT>, BFloat16T, BigIntT>(func_name,
                       ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `BigIntT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<BooleanT, BigIntT>, BooleanT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `BitmapT`

```
        //        AggregateFunction count_function =
        //            UnaryAggregate<CountState<BitmapT, BigIntT>, BitmapT, BigIntT>(func_name, D...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `BlobT`

```
        //        AggregateFunction count_function =
        //            UnaryAggregate<CountState<BlobT, BigIntT>, BlobT, BigIntT>(func_name, DataT...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `BooleanT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<BooleanT, BigIntT>, BooleanT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `BoxT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<BoxT, BigIntT>, BoxT, BigIntT>(func_name, DataType(LogicalType::kBox)...
```

[↑ Back to docs](count_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `COUNT`

```
void RegisterCountFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "COUNT";

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `CircleT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<CircleT, BigIntT>, CircleT, BigIntT>(func_name, DataType(LogicalType:...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `ConstantUpdate`

```

    inline void ConstantUpdate(ValueType *__restrict, size_t, size_t count) { count_ += count; }

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `CountState`

```
template <typename ValueType, typename ResultType>
struct CountState {
public:
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterCountFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "COUNT";
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `char`

```

    inline char *Finalize() { return (char *)&count_; }

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `const`

```

    inline static size_t Size(const DataType &) { return sizeof(i64); }
};
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `count`

```

module infinity_core:count.impl;

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `count_`

```
public:
    i64 count_;

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `count_function`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<BooleanT, BigIntT>, BooleanT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)


## D

### `DataType`

```

    inline static size_t Size(const DataType &) { return sizeof(i64); }
};
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `DateT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<DateT, BigIntT>, DateT, BigIntT>(func_name, DataType(LogicalType::kDa...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `DateTimeT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<DateTimeT, BigIntT>, DateTimeT, BigIntT>(func_name,
                       ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `DecimalT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<DecimalT, BigIntT>, DecimalT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `DoubleT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<DoubleT, BigIntT>, DoubleT, BigIntT>(func_name, DataType(LogicalType:...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](count_impl_cpp_docs.md)


## E

### `EmbeddingT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<EmbeddingT, BigIntT>, EmbeddingT, BigIntT>(func_name,
                     ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)


## F

### `Finalize`

```

    inline char *Finalize() { return (char *)&count_; }

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Float16T`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<Float16T, BigIntT>, Float16T, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `FloatT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<FloatT, BigIntT>, FloatT, BigIntT>(func_name, DataType(LogicalType::k...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `func_name`

```
void RegisterCountFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "COUNT";

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](count_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](count_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<HugeIntT, BigIntT>, HugeIntT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](count_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Initialize`

```

    void Initialize() { this->count_ = 0; }

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `IntegerT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<IntegerT, BigIntT>, IntegerT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `i64`

```
public:
    i64 count_;

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `import`

```

import :count;
import :new_catalog;
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:count.impl;

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:count.impl;

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :aggregate_function;
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `inline`

```

    inline void ConstantUpdate(ValueType *__restrict, size_t, size_t count) { count_ += count; }

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](count_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `LineSegT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<LineSegT, BigIntT>, LineSegT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `LineT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<LineT, BigIntT>, LineT, BigIntT>(func_name, DataType(LogicalType::kLi...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `LogicalType`

```
        AggregateFunction count_function = UnaryAggregate<CountState<BooleanT, BigIntT>, BooleanT, BigIntT>(func_name,
                               ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](count_impl_cpp_docs.md)


## M

### `MixedT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<MixedT, BigIntT>, MixedT, BigIntT>(func_name, DataType(LogicalType::k...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `module`

```

module infinity_core:count.impl;

```

[↑ Back to docs](count_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterCountFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "COUNT";
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `new_catalog`

```
import :count;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](count_impl_cpp_docs.md)


## P

### `PathT`

```
        //        AggregateFunction count_function =
        //            UnaryAggregate<CountState<PathT, BigIntT>, PathT, BigIntT>(func_name, DataT...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `PointT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<PointT, BigIntT>, PointT, BigIntT>(func_name, DataType(LogicalType::k...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `PolygonT`

```
    {
        //        AggregateFunction count_function = UnaryAggregate<CountState<PolygonT, BigIntT>, PolygonT, BigIntT>(func_name,
        //     ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `public`

```
struct CountState {
public:
    i64 count_;
```

[↑ Back to docs](count_impl_cpp_docs.md)


## R

### `RegisterCountFunction`

```

void RegisterCountFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "COUNT";
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `ResultType`

```

template <typename ValueType, typename ResultType>
struct CountState {
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `RowID`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<RowID, BigIntT>, RowID, BigIntT>(func_name, DataType(LogicalType::kRo...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `return`

```

    inline char *Finalize() { return (char *)&count_; }

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](count_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Size`

```

    inline static size_t Size(const DataType &) { return sizeof(i64); }
};
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `SmallIntT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<SmallIntT, BigIntT>, SmallIntT, BigIntT>(func_name,
                       ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `size_t`

```

    void Update(ValueType *__restrict, size_t) { count_++; }

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `sizeof`

```

    inline static size_t Size(const DataType &) { return sizeof(i64); }
};
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `static`

```

    inline static size_t Size(const DataType &) { return sizeof(i64); }
};
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `std`

```
void RegisterCountFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "COUNT";

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `string`

```
void RegisterCountFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "COUNT";

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `struct`

```
template <typename ValueType, typename ResultType>
struct CountState {
public:
```

[↑ Back to docs](count_impl_cpp_docs.md)


## T

### `TimeT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<TimeT, BigIntT>, TimeT, BigIntT>(func_name, DataType(LogicalType::kTi...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `TimestampT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<TimestampT, BigIntT>, TimestampT, BigIntT>(func_name,
                     ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `TinyIntT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<TinyIntT, BigIntT>, TinyIntT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `TupleT`

```
    //     AggregateFunction count_function =
    //         UnaryAggregate<CountState<TupleT, BigIntT>, TupleT, BigIntT>(func_name, DataType(LogicalT...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `template`

```

template <typename ValueType, typename ResultType>
struct CountState {
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `typename`

```

template <typename ValueType, typename ResultType>
struct CountState {
```

[↑ Back to docs](count_impl_cpp_docs.md)


## U

### `UnaryAggregate`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<BooleanT, BigIntT>, BooleanT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Update`

```

    void Update(ValueType *__restrict, size_t) { count_++; }

```

[↑ Back to docs](count_impl_cpp_docs.md)

### `UuidT`

```
        AggregateFunction count_function =
            UnaryAggregate<CountState<UuidT, BigIntT>, UuidT, BigIntT>(func_name, DataType(LogicalType::kUu...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)


## V

### `ValueType`

```

template <typename ValueType, typename ResultType>
struct CountState {
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `VarcharT`

```
    {
        AggregateFunction count_function = UnaryAggregate<CountState<VarcharT, BigIntT>, VarcharT, BigIntT>(func_name,
                         ...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `void`

```

    void Initialize() { this->count_ = 0; }

```

[↑ Back to docs](count_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](count_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](count_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](count_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
