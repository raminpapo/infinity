# Keywords Index: first_impl.cpp

**Source:** `src/function/aggregate/first_impl.cpp`
**Total Keywords:** 144

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `AddFunction`

```
                                                                                                              DataType(LogicalType::kBoolean));
      ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `AggregateFunction`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `AggregateFunctionSet`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `aggregate_function`

```
import :infinity_exception;
import :aggregate_function;
import :aggregate_function_set;
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `aggregate_function_set`

```
import :aggregate_function;
import :aggregate_function_set;

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `assignment`

```
        is_set_ = true;
        // This assignment will call varchar deep copy
        value_ = input[idx];
```

[↑ Back to docs](first_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `BFloat16T`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<BFloat16T, BFloat16T>, BFloat16T, BFloat16T>(func_name,
                   ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `BigIntT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<BigIntT, BigIntT>, BigIntT, BigIntT>(func_name, DataType(LogicalType:...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `BooleanT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<BooleanT, BooleanT>, BooleanT, BooleanT>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `BoxT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<BoxT, BoxT>, BoxT, BoxT>(func_name, DataType(LogicalType::kBox), Data...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `bool`

```
    ValueType value_;
    bool is_set_{false};

```

[↑ Back to docs](first_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `CircleT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<CircleT, CircleT>, CircleT, CircleT>(func_name, DataType(LogicalType:...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `ConstantUpdate`

```

    inline void ConstantUpdate(const ValueType *__restrict input, size_t idx, size_t) {
        if (is_set_)
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `call`

```
        is_set_ = true;
        // This assignment will call varchar deep copy
        value_ = input[idx];
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterFirstFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FIRST";
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `char`

```

    [[nodiscard]] inline char *Finalize() const { return (char *)&value_; }

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `const`

```

    inline void Update(const ValueType *__restrict input, size_t idx) {
        if (is_set_)
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](first_impl_cpp_docs.md)


## D

### `DataType`

```

    inline static size_t Size(const DataType &) { return sizeof(FirstState<ValueType, ResultType>); }
};
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `DateT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<DateT, DateT>, DateT, DateT>(func_name, DataType(LogicalType::kDate),...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `DateTimeT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<DateTimeT, DateTimeT>, DateTimeT, DateTimeT>(func_name,
                   ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `DecimalT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<DecimalT, DecimalT>, DecimalT, DecimalT>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `DoubleT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<DoubleT, DoubleT>, DoubleT, DoubleT>(func_name, DataType(LogicalType:...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `deep`

```
        is_set_ = true;
        // This assignment will call varchar deep copy
        value_ = input[idx];
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](first_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)


## F

### `FIRST`

```
void RegisterFirstFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FIRST";

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Finalize`

```

    [[nodiscard]] inline char *Finalize() const { return (char *)&value_; }

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `FirstState`

```
template <typename ValueType, typename ResultType>
struct FirstState {
public:
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Float16T`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<Float16T, Float16T>, Float16T, Float16T>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `FloatT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<FloatT, FloatT>, FloatT, FloatT>(func_name, DataType(LogicalType::kFl...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `false`

```
    ValueType value_;
    bool is_set_{false};

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `first`

```

module infinity_core:first.impl;

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `first_function`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<BooleanT, BooleanT>, BooleanT, BooleanT>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `func_name`

```
void RegisterFirstFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FIRST";

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](first_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<HugeIntT, HugeIntT>, HugeIntT, HugeIntT>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Initialize`

```

    inline void Initialize() { is_set_ = false; }

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `IntegerT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<IntegerT, IntegerT>, IntegerT, IntegerT>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `IntervalT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<IntervalT, IntervalT>, IntervalT, IntervalT>(func_name,
                   ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `idx`

```

    inline void Update(const ValueType *__restrict input, size_t idx) {
        if (is_set_)
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `import`

```

import :first;
import :new_catalog;
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:first.impl;

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:first.impl;

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :aggregate_function;
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `inline`

```

    inline void Initialize() { is_set_ = false; }

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `input`

```

    inline void Update(const ValueType *__restrict input, size_t idx) {
        if (is_set_)
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `is_set_`

```
    ValueType value_;
    bool is_set_{false};

```

[↑ Back to docs](first_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `LineSegT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<LineSegT, LineSegT>, LineSegT, LineSegT>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `LineT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<LineT, LineT>, LineT, LineT>(func_name, DataType(LogicalType::kLine),...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `LogicalType`

```
        AggregateFunction first_function = UnaryAggregate<FirstState<BooleanT, BooleanT>, BooleanT, BooleanT>(func_name,
                             ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](first_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `module`

```

module infinity_core:first.impl;

```

[↑ Back to docs](first_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterFirstFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FIRST";
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `new_catalog`

```
import :first;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline char *Finalize() const { return (char *)&value_; }

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_impl_cpp_docs.md)


## P

### `PathT`

```
// template <>
// struct FirstState<PathT, PathT> {
// public:
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `PointT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<PointT, PointT>, PointT, PointT>(func_name, DataType(LogicalType::kPo...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `public`

```
struct FirstState {
public:
    ValueType value_;
```

[↑ Back to docs](first_impl_cpp_docs.md)


## R

### `RegisterFirstFunction`

```

void RegisterFirstFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FIRST";
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `ResultType`

```

template <typename ValueType, typename ResultType>
struct FirstState {
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `return`

```
        if (is_set_)
            return;

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](first_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Size`

```

    inline static size_t Size(const DataType &) { return sizeof(FirstState<ValueType, ResultType>); }
};
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `SmallIntT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<SmallIntT, SmallIntT>, SmallIntT, SmallIntT>(func_name,
                   ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `size_t`

```

    inline void Update(const ValueType *__restrict input, size_t idx) {
        if (is_set_)
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `sizeof`

```

    inline static size_t Size(const DataType &) { return sizeof(FirstState<ValueType, ResultType>); }
};
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `static`

```

    inline static size_t Size(const DataType &) { return sizeof(FirstState<ValueType, ResultType>); }
};
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `std`

```
void RegisterFirstFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FIRST";

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `string`

```
void RegisterFirstFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "FIRST";

```

[↑ Back to docs](first_impl_cpp_docs.md)

### `struct`

```
template <typename ValueType, typename ResultType>
struct FirstState {
public:
```

[↑ Back to docs](first_impl_cpp_docs.md)


## T

### `This`

```
        is_set_ = true;
        // This assignment will call varchar deep copy
        value_ = input[idx];
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `TimeT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<TimeT, TimeT>, TimeT, TimeT>(func_name, DataType(LogicalType::kTime),...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `TimestampT`

```
        AggregateFunction first_function =
            UnaryAggregate<FirstState<TimestampT, TimestampT>, TimestampT, TimestampT>(func_name,
         ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `TinyIntT`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<TinyIntT, TinyIntT>, TinyIntT, TinyIntT>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `template`

```

template <typename ValueType, typename ResultType>
struct FirstState {
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `true`

```

        is_set_ = true;
        value_ = input[idx];
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `typename`

```

template <typename ValueType, typename ResultType>
struct FirstState {
```

[↑ Back to docs](first_impl_cpp_docs.md)


## U

### `UnaryAggregate`

```
    {
        AggregateFunction first_function = UnaryAggregate<FirstState<BooleanT, BooleanT>, BooleanT, BooleanT>(func_name,
                       ...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Update`

```

    inline void Update(const ValueType *__restrict input, size_t idx) {
        if (is_set_)
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)


## V

### `ValueType`

```

template <typename ValueType, typename ResultType>
struct FirstState {
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `VarcharT`

```
template <>
struct FirstState<VarcharT, VarcharT> {
public:
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `value_`

```
public:
    ValueType value_;
    bool is_set_{false};
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `varchar`

```
        is_set_ = true;
        // This assignment will call varchar deep copy
        value_ = input[idx];
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `void`

```

    inline void Initialize() { is_set_ = false; }

```

[↑ Back to docs](first_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `will`

```
        is_set_ = true;
        // This assignment will call varchar deep copy
        value_ = input[idx];
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](first_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](first_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](first_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
