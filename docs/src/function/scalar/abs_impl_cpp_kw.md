# Keywords Index: abs_impl.cpp

**Source:** `src/function/scalar/abs_impl.cpp`
**Total Keywords:** 123

---


## A

### `ABS`

```
void RegisterAbsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ABS";

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `AbsFunctionFloat`

```

struct AbsFunctionFloat {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `AbsFunctionInt`

```

struct AbsFunctionInt {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `AddFunction`

```
                            &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, TinyIntT, AbsFunctionInt>);
    function_set_ptr->AddFunction(abs_int8...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs`

```

module infinity_core:abs.impl;

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs_bfloat16`

```

    ScalarFunction abs_bfloat16(func_name,
                                {DataType(LogicalType::kBFloat16)},
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs_double`

```

    ScalarFunction abs_double(func_name,
                              {DataType(LogicalType::kDouble)},
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs_float`

```

    ScalarFunction abs_float(func_name,
                             {DataType(LogicalType::kFloat)},
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs_float16`

```

    ScalarFunction abs_float16(func_name,
                               {DataType(LogicalType::kFloat16)},
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs_int16`

```

    ScalarFunction abs_int16(func_name,
                             {DataType(LogicalType::kSmallInt)},
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs_int32`

```

    ScalarFunction abs_int32(func_name,
                             {DataType(LogicalType::kInteger)},
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs_int64`

```

    ScalarFunction abs_int64(func_name,
                             {DataType(LogicalType::kBigInt)},
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `abs_int8`

```

    ScalarFunction abs_int8(func_name,
                            {DataType(LogicalType::kTinyInt)},
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `BFloat16T`

```
                                {DataType(LogicalType::kBFloat16)},
                                &ScalarFunction::UnaryFunction<BFloat16T, BFloat16...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `BigIntT`

```
                             {DataType(LogicalType::kBigInt)},
                             &ScalarFunction::UnaryFunctionWithFailure<BigIntT, BigIntT...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value == std::n...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterAbsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ABS";
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction abs_int8(func_name,
                            {DataType(LogicalType::kTinyInt)},
                            DataType(LogicalType...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `DoubleT`

```
                              {DataType(LogicalType::kDouble)},
                              &ScalarFunction::UnaryFunction<DoubleT, DoubleT, AbsFunc...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## F

### `Float16T`

```
                               {DataType(LogicalType::kFloat16)},
                               &ScalarFunction::UnaryFunction<Float16T, Float16T, Ab...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `FloatT`

```
                             {DataType(LogicalType::kFloat)},
                             &ScalarFunction::UnaryFunction<FloatT, FloatT, AbsFunctionF...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `false`

```
        if (value == std::numeric_limits<SourceType>::min()) {
            return false;
        }
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `func_name`

```
void RegisterAbsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ABS";

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](abs_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `IntegerT`

```
                             {DataType(LogicalType::kInteger)},
                             &ScalarFunction::UnaryFunctionWithFailure<IntegerT, Integ...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `import`

```

import :abs;
import :new_catalog;
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:abs.impl;

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:abs.impl;

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `inline`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value == std::n...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction abs_int8(func_name,
                            {DataType(LogicalType::kTinyInt)},
                            DataType(LogicalType...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `min`

```
    static inline bool Run(SourceType value, TargetType &result) {
        if (value == std::numeric_limits<SourceType>::min()) {
            return f...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `module`

```

module infinity_core:abs.impl;

```

[↑ Back to docs](abs_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterAbsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ABS";
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `new_catalog`

```
import :abs;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `numeric_limits`

```
    static inline bool Run(SourceType value, TargetType &result) {
        if (value == std::numeric_limits<SourceType>::min()) {
            return f...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## R

### `RegisterAbsFunction`

```

void RegisterAbsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ABS";
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value == std::n...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `result`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value == std::n...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `return`

```
        if (value == std::numeric_limits<SourceType>::min()) {
            return false;
        }
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `SmallIntT`

```
                             {DataType(LogicalType::kSmallInt)},
                             &ScalarFunction::UnaryFunctionWithFailure<SmallIntT, Sma...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `SourceType`

```
struct AbsFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value == std::n...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `static_cast`

```
    static inline void Run(SourceType value, TargetType &result) {
        result = value < static_cast<SourceType>(0.0f) ? -value : value;
    }
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `string`

```
void RegisterAbsFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "ABS";

```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `struct`

```

struct AbsFunctionInt {
    template <typename SourceType, typename TargetType>
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## T

### `TargetType`

```
struct AbsFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `TinyIntT`

```
                            DataType(LogicalType::kTinyInt),
                            &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, TinyIntT,...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `template`

```
struct AbsFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `true`

```
        result = value < 0 ? -value : value;
        return true;
    }
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `typename`

```
struct AbsFunctionInt {
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## U

### `UnaryFunction`

```
                            DataType(LogicalType::kTinyInt),
                            &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, TinyIntT,...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `UnaryFunctionWithFailure`

```
                            DataType(LogicalType::kTinyInt),
                            &ScalarFunction::UnaryFunctionWithFailure<TinyIntT, TinyIntT,...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `value`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(SourceType value, TargetType &result) {
        if (value == std::n...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `void`

```
    template <typename SourceType, typename TargetType>
    static inline void Run(SourceType value, TargetType &result) {
        result = value < st...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](abs_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](abs_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
