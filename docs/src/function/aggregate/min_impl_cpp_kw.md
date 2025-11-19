# Keywords Index: min_impl.cpp

**Source:** `src/function/aggregate/min_impl.cpp`
**Total Keywords:** 138

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `AddFunction`

```
                                                                                                          DataType(LogicalType::kBoolean));
        fu...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `AddFunctionSet`

```
#endif
    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `AggregateFunction`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `AggregateFunctionSet`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `aggregate_function`

```
import :infinity_exception;
import :aggregate_function;
import :aggregate_function_set;
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `aggregate_function_set`

```
import :aggregate_function;
import :aggregate_function_set;
import :status;
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `BFloat16T`

```
template <>
struct MinState<BFloat16T, BFloat16T> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `BigIntT`

```
template <>
struct MinState<BigIntT, BigIntT> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `BooleanT`

```
template <>
struct MinState<BooleanT, BooleanT> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `ConstantUpdate`

```

    inline void ConstantUpdate(const ValueType *__restrict, size_t, size_t) { UnrecoverableError("Not implement: MinState::ConstantUpdate"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterMinFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "MIN";
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `char`

```

    [[nodiscard]] char *Finalize() const { UnrecoverableError("Not implement: MinState::Finalize"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `const`

```

    void Update(const ValueType *__restrict, size_t) { UnrecoverableError("Not implement: MinState::Update"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](min_impl_cpp_docs.md)


## D

### `DataType`

```

    inline static size_t Size(const DataType &) { UnrecoverableError("Not implement: MinState::Size"); }
};
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `DecimalT`

```
        AggregateFunction max_function
                = UnaryAggregate<MinState<DecimalT, DecimalT>, DecimalT, DecimalT>(func_name,
                 ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `DoubleT`

```
template <>
struct MinState<DoubleT, DoubleT> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](min_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `endif`

```
    }
#endif
    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)


## F

### `Finalize`

```

    [[nodiscard]] char *Finalize() const { UnrecoverableError("Not implement: MinState::Finalize"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Float16T`

```
template <>
struct MinState<Float16T, Float16T> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `FloatT`

```
template <>
struct MinState<FloatT, FloatT> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `f32`

```

    void Initialize() { this->value_ = std::numeric_limits<f32>::max(); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `f64`

```

    void Initialize() { this->value_ = std::numeric_limits<f64>::max(); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `func_name`

```
void RegisterMinFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "MIN";

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](min_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](min_impl_cpp_docs.md)


## H

### `HugeIntT`

```
template <>
struct MinState<HugeIntT, HugeIntT> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Initialize`

```

    void Initialize() { UnrecoverableError("Not implement: MinState::Initialize"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `IntegerT`

```
template <>
struct MinState<IntegerT, IntegerT> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `i16`

```

    void Initialize() { this->value_ = std::numeric_limits<i16>::max(); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `i32`

```

    void Initialize() { this->value_ = std::numeric_limits<i32>::max(); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `i64`

```

    void Initialize() { this->value_ = std::numeric_limits<i64>::max(); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `idx`

```

    void Update(const BooleanT *__restrict input, size_t idx) { value_ = input[idx] < value_ ? input[idx] : value_; }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `implement`

```

    void Initialize() { UnrecoverableError("Not implement: MinState::Initialize"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `import`

```

import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:min.impl;

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:min.impl;

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :aggregate_function;
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `inline`

```

    inline void ConstantUpdate(const ValueType *__restrict, size_t, size_t) { UnrecoverableError("Not implement: MinState::ConstantUpdate"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `input`

```

    void Update(const BooleanT *__restrict input, size_t idx) { value_ = input[idx] < value_ ? input[idx] : value_; }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](min_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `LogicalType`

```
        AggregateFunction max_function = UnaryAggregate<MinState<BooleanT, BooleanT>, BooleanT, BooleanT>(func_name,
                                 ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `lower`

```
    void Initialize() {
        this->value_.lower = std::numeric_limits<i64>::max();
        this->value_.upper = std::numeric_limits<i64>::max();
```

[↑ Back to docs](min_impl_cpp_docs.md)


## M

### `MIN`

```
void RegisterMinFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "MIN";

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `MinState`

```
template <typename ValueType, typename ResultType>
struct MinState {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `max`

```

    void Initialize() { this->value_ = std::numeric_limits<i8>::max(); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `max_function`

```
    {
        AggregateFunction max_function = UnaryAggregate<MinState<BooleanT, BooleanT>, BooleanT, BooleanT>(func_name,
                           ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `min`

```

module infinity_core:min.impl;

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `module`

```

module infinity_core:min.impl;

```

[↑ Back to docs](min_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterMinFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "MIN";
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Not`

```

    void Initialize() { UnrecoverableError("Not implement: MinState::Initialize"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `new_catalog`

```

import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `nodiscard`

```

    [[nodiscard]] char *Finalize() const { UnrecoverableError("Not implement: MinState::Finalize"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `numeric_limits`

```

    void Initialize() { this->value_ = std::numeric_limits<i8>::max(); }

```

[↑ Back to docs](min_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `public`

```
struct MinState {
public:
    ValueType value_;
```

[↑ Back to docs](min_impl_cpp_docs.md)


## R

### `RegisterMinFunction`

```

void RegisterMinFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "MIN";
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `ResultType`

```

template <typename ValueType, typename ResultType>
struct MinState {
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `return`

```

    inline char *Finalize() { return (char *)&value_; }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](min_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Size`

```

    inline static size_t Size(const DataType &) { UnrecoverableError("Not implement: MinState::Size"); }
};
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `SmallIntT`

```
template <>
struct MinState<SmallIntT, SmallIntT> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<AggregateFunctionSet> function_set_ptr = std::make_shared<AggregateFunctionSet>(func_name);

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `size_t`

```

    void Update(const ValueType *__restrict, size_t) { UnrecoverableError("Not implement: MinState::Update"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `sizeof`

```

    inline static size_t Size(const DataType &) { return sizeof(TinyIntT); }
};
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `static`

```

    inline static size_t Size(const DataType &) { UnrecoverableError("Not implement: MinState::Size"); }
};
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `status`

```
import :aggregate_function_set;
import :status;

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `std`

```

    void Initialize() { this->value_ = std::numeric_limits<i8>::max(); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `string`

```
void RegisterMinFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "MIN";

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `struct`

```
template <typename ValueType, typename ResultType>
struct MinState {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)


## T

### `TinyIntT`

```
template <>
struct MinState<TinyIntT, TinyIntT> {
public:
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `template`

```

template <typename ValueType, typename ResultType>
struct MinState {
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `true`

```

    void Initialize() { this->value_ = true; }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `typename`

```

template <typename ValueType, typename ResultType>
struct MinState {
```

[↑ Back to docs](min_impl_cpp_docs.md)


## U

### `UnaryAggregate`

```
    {
        AggregateFunction max_function = UnaryAggregate<MinState<BooleanT, BooleanT>, BooleanT, BooleanT>(func_name,
                           ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `UnrecoverableError`

```

    void Initialize() { UnrecoverableError("Not implement: MinState::Initialize"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Update`

```

    void Update(const ValueType *__restrict, size_t) { UnrecoverableError("Not implement: MinState::Update"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `upper`

```
        this->value_.lower = std::numeric_limits<i64>::max();
        this->value_.upper = std::numeric_limits<i64>::max();
    }
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)


## V

### `ValueType`

```

template <typename ValueType, typename ResultType>
struct MinState {
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `VarcharT`

```
        AggregateFunction max_function
                = UnaryAggregate<MinState<VarcharT, VarcharT>, VarcharT, VarcharT>(func_name,
                 ...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `value_`

```
public:
    ValueType value_;

```

[↑ Back to docs](min_impl_cpp_docs.md)

### `void`

```

    void Initialize() { UnrecoverableError("Not implement: MinState::Initialize"); }

```

[↑ Back to docs](min_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](min_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](min_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](min_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
