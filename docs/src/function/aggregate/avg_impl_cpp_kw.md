# Keywords Index: avg_impl.cpp

**Source:** `src/function/aggregate/avg_impl.cpp`
**Total Keywords:** 156

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `AVG`

```
void RegisterAvgFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "AVG";

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `AddFunction`

```
                                                                                                        DataType(LogicalType::kDouble));
        funct...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `AggregateFunction`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `AggregateFunctionSet`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Average`

```
    inline static size_t Size(const DataType &data_type) {
        Status status = Status::NotSupport(fmt::format("Average state type size: {}", data_...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `AvgState`

```
template <typename ValueType, typename ResultType>
struct AvgState {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `aggregate_function`

```
import :infinity_exception;
import :aggregate_function;
import :aggregate_function_set;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `aggregate_function_set`

```
import :aggregate_function;
import :aggregate_function_set;

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `average`

```
    inline void Initialize() {
        Status status = Status::NotSupport("Initialize average state.");
        RecoverableError(status);
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `avg`

```

module infinity_core:avg.impl;

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `avg_function`

```
    {
        AggregateFunction avg_function = UnaryAggregate<AvgState<TinyIntT, DoubleT>, TinyIntT, DoubleT>(func_name,
                             ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `BFloat16T`

```
template <>
struct AvgState<BFloat16T, DoubleT> {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `BigIntT`

```
template <>
struct AvgState<BigIntT, DoubleT> {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Constant`

```

    inline void ConstantUpdate(const ValueType *__restrict, size_t, size_t) {
        Status status = Status::NotSupport("Constant update average sta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `ConstantUpdate`

```

    inline void ConstantUpdate(const ValueType *__restrict, size_t, size_t) {
        Status status = Status::NotSupport("Constant update average sta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterAvgFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "AVG";
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `char`

```

    inline char *Finalize() {
        Status status = Status::NotSupport("Finalize average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `check`

```
    inline void ConstantUpdate(const SmallIntT *__restrict input, size_t idx, size_t count) {
        // TODO: Need to check overflow.
        this->c...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `const`

```

    inline void Update(const ValueType *__restrict, size_t) {
        Status status = Status::NotSupport("Update average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `count`

```
    double value_{};
    i64 count_{};
    double result_{};
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `count_`

```
    double value_{};
    i64 count_{};
    double result_{};
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## D

### `Data`

```

    inline static size_t Size(const DataType &data_type) {
        Status status = Status::NotSupport(fmt::format("Average state type size: {}", data...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `DataType`

```

    inline static size_t Size(const DataType &data_type) {
        Status status = Status::NotSupport(fmt::format("Average state type size: {}", data...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Decimal`

```
    {
        // Decimal average function isn't implemented
#if 0
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `DecimalT`

```
        AggregateFunction avg_function
                = UnaryAggregate<AvgState<DecimalT, DoubleT>, DecimalT, DoubleT>(func_name,
                   ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `DoubleT`

```
template <>
struct AvgState<TinyIntT, DoubleT> {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `double`

```
public:
    double value_{};
    i64 count_{};
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `endif`

```
        function_set_ptr->AddFunction(avg_function);
#endif
    }
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `exceeds`

```
        if (count_ == std::numeric_limits<i64>::max()) {
            UnrecoverableError(fmt::format("Data count exceeds: {}", count_));
        }
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## F

### `Finalize`

```

    inline char *Finalize() {
        Status status = Status::NotSupport("Finalize average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Float16T`

```
template <>
struct AvgState<Float16T, DoubleT> {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `FloatT`

```
template <>
struct AvgState<FloatT, DoubleT> {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `float`

```
        this->count_++;
        value_ += static_cast<float>(input[idx]);
    }
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `fmt`

```
    inline static size_t Size(const DataType &data_type) {
        Status status = Status::NotSupport(fmt::format("Average state type size: {}", data_...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `format`

```
    inline static size_t Size(const DataType &data_type) {
        Status status = Status::NotSupport(fmt::format("Average state type size: {}", data_...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `func_name`

```
void RegisterAvgFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "AVG";

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `function`

```
import :infinity_exception;
import :aggregate_function;
import :aggregate_function_set;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](avg_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## H

### `HugeIntT`

```
    {
        // HugeIntT average function isn't implemented
#if 0
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Initialize`

```
public:
    inline void Initialize() {
        Status status = Status::NotSupport("Initialize average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `IntegerT`

```
template <>
struct AvgState<IntegerT, DoubleT> {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `i64`

```
    double value_{};
    i64 count_{};
    double result_{};
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `idx`

```

    inline void Update(const TinyIntT *__restrict input, size_t idx) {
        if (count_ == std::numeric_limits<i64>::max()) {
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `implemented`

```
    {
        // HugeIntT average function isn't implemented
#if 0
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `import`

```

import :avg;
import :new_catalog;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:avg.impl;

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:avg.impl;

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :aggregate_function;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `inline`

```
public:
    inline void Initialize() {
        Status status = Status::NotSupport("Initialize average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `input`

```

    inline void Update(const TinyIntT *__restrict input, size_t idx) {
        if (count_ == std::numeric_limits<i64>::max()) {
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `isn`

```
    {
        // HugeIntT average function isn't implemented
#if 0
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `LogicalType`

```
        AggregateFunction avg_function = UnaryAggregate<AvgState<TinyIntT, DoubleT>, TinyIntT, DoubleT>(func_name,
                                   ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `max`

```
    inline void Update(const TinyIntT *__restrict input, size_t idx) {
        if (count_ == std::numeric_limits<i64>::max()) {
            Unrecovera...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `module`

```

module infinity_core:avg.impl;

```

[↑ Back to docs](avg_impl_cpp_docs.md)


## N

### `Need`

```
    inline void ConstantUpdate(const SmallIntT *__restrict input, size_t idx, size_t count) {
        // TODO: Need to check overflow.
        this->c...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `NewCatalog`

```

void RegisterAvgFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "AVG";
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `NotSupport`

```
    inline void Initialize() {
        Status status = Status::NotSupport("Initialize average state.");
        RecoverableError(status);
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `new_catalog`

```
import :avg;
import :new_catalog;
import :status;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline char *Finalize() {
        result_ = value_ / count_;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `numeric_limits`

```
    inline void Update(const TinyIntT *__restrict input, size_t idx) {
        if (count_ == std::numeric_limits<i64>::max()) {
            Unrecovera...
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `overflow`

```
    inline void ConstantUpdate(const SmallIntT *__restrict input, size_t idx, size_t count) {
        // TODO: Need to check overflow.
        this->c...
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `public`

```
struct AvgState {
public:
    inline void Initialize() {
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Initialize average state.");
        RecoverableError(status);
    }
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `RegisterAvgFunction`

```

void RegisterAvgFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "AVG";
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `ResultType`

```

template <typename ValueType, typename ResultType>
struct AvgState {
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `result_`

```
    i64 count_{};
    double result_{};

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `return`

```
        result_ = value_ / count_;
        return (char *)&result_;
    }
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Size`

```

    inline static size_t Size(const DataType &data_type) {
        Status status = Status::NotSupport(fmt::format("Average state type size: {}", data...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `SmallIntT`

```
template <>
struct AvgState<SmallIntT, DoubleT> {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Status`

```
    inline void Initialize() {
        Status status = Status::NotSupport("Initialize average state.");
        RecoverableError(status);
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `size`

```

    inline void Update(const ValueType *__restrict, size_t) {
        Status status = Status::NotSupport("Update average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `size_t`

```

    inline void Update(const ValueType *__restrict, size_t) {
        Status status = Status::NotSupport("Update average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `sizeof`

```

    inline static size_t Size(const DataType &) { return sizeof(value_) + sizeof(count_) + sizeof(result_); }
};
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `state`

```
    inline void Initialize() {
        Status status = Status::NotSupport("Initialize average state.");
        RecoverableError(status);
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `static`

```

    inline static size_t Size(const DataType &data_type) {
        Status status = Status::NotSupport(fmt::format("Average state type size: {}", data...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `static_cast`

```
        this->count_++;
        value_ += static_cast<float>(input[idx]);
    }
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `std`

```
    inline void Update(const TinyIntT *__restrict input, size_t idx) {
        if (count_ == std::numeric_limits<i64>::max()) {
            Unrecovera...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `string`

```
void RegisterAvgFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "AVG";

```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `struct`

```
template <typename ValueType, typename ResultType>
struct AvgState {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## T

### `TODO`

```
    inline void ConstantUpdate(const SmallIntT *__restrict input, size_t idx, size_t count) {
        // TODO: Need to check overflow.
        this->c...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `TinyIntT`

```
template <>
struct AvgState<TinyIntT, DoubleT> {
public:
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `ToString`

```
    inline static size_t Size(const DataType &data_type) {
        Status status = Status::NotSupport(fmt::format("Average state type size: {}", data_...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `template`

```

template <typename ValueType, typename ResultType>
struct AvgState {
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `typename`

```

template <typename ValueType, typename ResultType>
struct AvgState {
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## U

### `UnaryAggregate`

```
    {
        AggregateFunction avg_function = UnaryAggregate<AvgState<TinyIntT, DoubleT>, TinyIntT, DoubleT>(func_name,
                             ...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (count_ == std::numeric_limits<i64>::max()) {
            UnrecoverableError(fmt::format("Data count exceeds: {}", count_));
        }
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Update`

```

    inline void Update(const ValueType *__restrict, size_t) {
        Status status = Status::NotSupport("Update average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `update`

```
    inline void ConstantUpdate(const ValueType *__restrict, size_t, size_t) {
        Status status = Status::NotSupport("Constant update average stat...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## V

### `ValueType`

```

template <typename ValueType, typename ResultType>
struct AvgState {
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `value_`

```
public:
    double value_{};
    i64 count_{};
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `void`

```
public:
    inline void Initialize() {
        Status status = Status::NotSupport("Initialize average state.");
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](avg_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](avg_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
