# Keywords Index: sum_impl.cpp

**Source:** `src/function/aggregate/sum_impl.cpp`
**Total Keywords:** 134

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `AddFunction`

```
                                                                                                        DataType(LogicalType::kBigInt));
        funct...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `AddFunctionSet`

```
#endif
    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `AggregateFunction`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `AggregateFunctionSet`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `aggregate_function`

```
import :infinity_exception;
import :aggregate_function;
import :aggregate_function_set;
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `aggregate_function_set`

```
import :aggregate_function;
import :aggregate_function_set;

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `BFloat16T`

```
template <>
struct SumState<BFloat16T, DoubleT> {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `BigIntT`

```
template <>
struct SumState<TinyIntT, BigIntT> {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `ConstantUpdate`

```

    inline void ConstantUpdate(const ValueType *__restrict, size_t, size_t) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterSumFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "SUM";
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `char`

```

    inline char *Finalize() {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `const`

```

    inline void Update(const ValueType *__restrict, size_t) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `count`

```

    inline void ConstantUpdate(const TinyIntT *__restrict input, size_t idx, size_t count) { sum_ += input[idx] * count; }

```

[↑ Back to docs](sum_impl_cpp_docs.md)


## D

### `DataType`

```

    inline static size_t Size(const DataType &) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Decimal128T`

```
        AggregateFunction sum_function
                = UnaryAggregate<SumState<Decimal128T, Decimal128T>, Decimal128T, Decimal128T>(func_name,
     ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Decimal16T`

```
        AggregateFunction sum_function
                = UnaryAggregate<SumState<Decimal16T, Decimal16T>, Decimal16T, Decimal16T>(func_name,
         ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Decimal32T`

```
        AggregateFunction sum_function
                = UnaryAggregate<SumState<Decimal32T, Decimal32T>, Decimal32T, Decimal32T>(func_name,
         ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Decimal64T`

```
        AggregateFunction sum_function
                = UnaryAggregate<SumState<Decimal64T, Decimal64T>, Decimal64T, Decimal64T>(func_name,
         ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `DoubleT`

```
template <>
struct SumState<Float16T, DoubleT> {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `endif`

```
        function_set_ptr->AddFunction(sum_function);
#endif
    }
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## F

### `Finalize`

```

    inline char *Finalize() {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Float16T`

```
template <>
struct SumState<Float16T, DoubleT> {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `FloatT`

```
template <>
struct SumState<FloatT, DoubleT> {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `float`

```

    inline void Update(const Float16T *__restrict input, size_t idx) { sum_ += static_cast<float>(input[idx]); }

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `func_name`

```
void RegisterSumFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "SUM";

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](sum_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## H

### `HugeIntT`

```
        AggregateFunction sum_function
                = UnaryAggregate<SumState<HugeIntT, HugeIntT>, HugeIntT, HugeIntT>(func_name,
                 ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Initialize`

```
public:
    inline void Initialize() {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `IntegerT`

```
template <>
struct SumState<IntegerT, BigIntT> {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `i64`

```
public:
    i64 sum_;

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `idx`

```

    inline void Update(const TinyIntT *__restrict input, size_t idx) { sum_ += input[idx]; }

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `implemented`

```
    inline void Initialize() {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `import`

```

import :sum;
import :new_catalog;
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:sum.impl;

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:sum.impl;

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :aggregate_function;
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `inline`

```
public:
    inline void Initialize() {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `input`

```

    inline void Update(const TinyIntT *__restrict input, size_t idx) { sum_ += input[idx]; }

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `LogicalType`

```
        AggregateFunction sum_function = UnaryAggregate<SumState<TinyIntT, BigIntT>, TinyIntT, BigIntT>(func_name,
                                   ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `module`

```

module infinity_core:sum.impl;

```

[↑ Back to docs](sum_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterSumFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "SUM";
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Not`

```
    inline void Initialize() {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `NotSupport`

```
    inline void Initialize() {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `new_catalog`

```
import :sum;
import :new_catalog;
import :status;
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `public`

```
struct SumState {
public:
    inline void Initialize() {
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `RegisterSumFunction`

```

void RegisterSumFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "SUM";
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `ResultType`

```

template <typename ValueType, typename ResultType>
struct SumState {
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `return`

```

    inline char *Finalize() { return (char *)&sum_; }

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## S

### `SUM`

```
void RegisterSumFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "SUM";

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Size`

```

    inline static size_t Size(const DataType &) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `SmallIntT`

```
template <>
struct SumState<SmallIntT, BigIntT> {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Status`

```
    inline void Initialize() {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `SumState`

```
template <typename ValueType, typename ResultType>
struct SumState {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `size_t`

```

    inline void Update(const ValueType *__restrict, size_t) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `sizeof`

```

    inline static size_t Size(const DataType &) { return sizeof(i64); }
};
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `static`

```

    inline static size_t Size(const DataType &) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `static_cast`

```

    inline void Update(const Float16T *__restrict input, size_t idx) { sum_ += static_cast<float>(input[idx]); }

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `std`

```
void RegisterSumFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "SUM";

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `string`

```
void RegisterSumFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "SUM";

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `struct`

```
template <typename ValueType, typename ResultType>
struct SumState {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `sum`

```

module infinity_core:sum.impl;

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `sum_`

```
public:
    i64 sum_;

```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `sum_function`

```
    {
        AggregateFunction sum_function = UnaryAggregate<SumState<TinyIntT, BigIntT>, TinyIntT, BigIntT>(func_name,
                             ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## T

### `TinyIntT`

```
template <>
struct SumState<TinyIntT, BigIntT> {
public:
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `template`

```

template <typename ValueType, typename ResultType>
struct SumState {
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `typename`

```

template <typename ValueType, typename ResultType>
struct SumState {
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## U

### `UnaryAggregate`

```
    {
        AggregateFunction sum_function = UnaryAggregate<SumState<TinyIntT, BigIntT>, TinyIntT, BigIntT>(func_name,
                             ...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Update`

```

    inline void Update(const ValueType *__restrict, size_t) {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## V

### `ValueType`

```

template <typename ValueType, typename ResultType>
struct SumState {
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `void`

```
public:
    inline void Initialize() {
        Status status = Status::NotSupport("Not implemented");
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sum_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sum_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
