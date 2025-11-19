# Keywords Index: divide_impl.cpp

**Source:** `src/function/scalar/divide_impl.cpp`
**Total Keywords:** 133

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `AddFunction`

```
                                     &ScalarFunction::BinaryFunctionWithFailure<TinyIntT, TinyIntT, DoubleT, DivFunction>);
    function_set_ptr->AddF...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `BFloat16T`

```
template <>
inline bool DivFunction::Run(BFloat16T left, BFloat16T right, DoubleT &result) {
    return DivFunction::Run(static_cast<float>(left), sta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `BigIntT`

```
                                      {DataType(LogicalType::kDouble)},
                                      &ScalarFunction::BinaryFunctionWithFailu...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `BinaryFunctionWithFailure`

```
                                     {DataType(LogicalType::kDouble)},
                                     &ScalarFunction::BinaryFunctionWithFailure...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `bool`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA left, TB right, TC &result) {
        if (right == 0) {
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterDivFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "/";
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction div_function_int8(func_name,
                                     {DataType(LogicalType::kTinyInt), DataType(LogicalType::kTinyInt)...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `DivFunction`

```

struct DivFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `DoubleT`

```
        }
        result = DoubleT(left) / DoubleT(right);
        return true;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_bfloat16`

```

    ScalarFunction div_function_bfloat16(func_name,
                                         {DataType(LogicalType::kBFloat16), DataType(LogicalType:...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_double`

```

    ScalarFunction div_function_double(func_name,
                                       {DataType(LogicalType::kDouble), DataType(LogicalType::kDoub...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_float`

```

    ScalarFunction div_function_float16(func_name,
                                        {DataType(LogicalType::kFloat16), DataType(LogicalType::kF...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_float16`

```

    ScalarFunction div_function_float16(func_name,
                                        {DataType(LogicalType::kFloat16), DataType(LogicalType::kF...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_int128`

```

    ScalarFunction div_function_int128(func_name,
                                       {DataType(LogicalType::kHugeInt), DataType(LogicalType::kHug...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_int16`

```

    ScalarFunction div_function_int16(func_name,
                                      {DataType(LogicalType::kSmallInt), DataType(LogicalType::kSmal...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_int32`

```

    ScalarFunction div_function_int32(func_name,
                                      {DataType(LogicalType::kInteger), DataType(LogicalType::kInteg...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_int64`

```

    ScalarFunction div_function_int64(func_name,
                                      {DataType(LogicalType::kBigInt), DataType(LogicalType::kBigInt...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `div_function_int8`

```

    ScalarFunction div_function_int8(func_name,
                                     {DataType(LogicalType::kTinyInt), DataType(LogicalType::kTinyInt...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `divide`

```

module infinity_core:divide.impl;

```

[↑ Back to docs](divide_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## F

### `Float16T`

```
template <>
inline bool DivFunction::Run(Float16T left, Float16T right, DoubleT &result) {
    return DivFunction::Run(static_cast<float>(left), stati...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `FloatT`

```
template <>
inline bool DivFunction::Run(FloatT left, FloatT right, FloatT &result) {
    result = left / DoubleT(right);
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `false`

```
        if (right == 0) {
            return false;
        }
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `float`

```
inline bool DivFunction::Run(Float16T left, Float16T right, DoubleT &result) {
    return DivFunction::Run(static_cast<float>(left), static_cast<float...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `func_name`

```
void RegisterDivFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "/";

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](divide_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## H

### `HugeIntT`

```
template <>
inline bool DivFunction::Run(HugeIntT, HugeIntT, HugeIntT &) {
    Status status = Status::NotSupport("Not implement huge int divide opera...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `huge`

```
inline bool DivFunction::Run(HugeIntT, HugeIntT, HugeIntT &) {
    Status status = Status::NotSupport("Not implement huge int divide operator.");
    ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `IntegerT`

```
                                      {DataType(LogicalType::kDouble)},
                                      &ScalarFunction::BinaryFunctionWithFailu...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `implement`

```
inline bool DivFunction::Run(HugeIntT, HugeIntT, HugeIntT &) {
    Status status = Status::NotSupport("Not implement huge int divide operator.");
    ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `import`

```

import :divide;
import :status;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:divide.impl;

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:divide.impl;

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA left, TB right, TC &result) {
        if (right == 0) {
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `int`

```

import internal_types;
import data_type;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `isinf`

```
    result = left / DoubleT(right);
    if (std::isnan(result) || std::isinf(result))
        return false;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `isnan`

```
    result = left / DoubleT(right);
    if (std::isnan(result) || std::isinf(result))
        return false;
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction div_function_int8(func_name,
                                     {DataType(LogicalType::kTinyInt), DataType(LogicalType::kTinyInt)...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA left, TB right, TC &result) {
        if (right == 0) {
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](divide_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `min`

```
        }
        if (left == std::numeric_limits<TA>::min() && right == -1) {
            return false;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `module`

```

module infinity_core:divide.impl;

```

[↑ Back to docs](divide_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterDivFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "/";
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `Not`

```
inline bool DivFunction::Run(HugeIntT, HugeIntT, HugeIntT &) {
    Status status = Status::NotSupport("Not implement huge int divide operator.");
    ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `NotSupport`

```
inline bool DivFunction::Run(HugeIntT, HugeIntT, HugeIntT &) {
    Status status = Status::NotSupport("Not implement huge int divide operator.");
    ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `numeric_limits`

```
        }
        if (left == std::numeric_limits<TA>::min() && right == -1) {
            return false;
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `operator`

```
inline bool DivFunction::Run(HugeIntT, HugeIntT, HugeIntT &) {
    Status status = Status::NotSupport("Not implement huge int divide operator.");
    ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    Status status = Status::NotSupport("Not implement huge int divide operator.");
    RecoverableError(status);
    return false;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `RegisterDivFunction`

```

void RegisterDivFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "/";
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA left, TB right, TC &result) {
        if (right == 0) {
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA left, TB right, TC &result) {
        if (right == 0) {
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `return`

```
        if (right == 0) {
            return false;
        }
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `SmallIntT`

```
                                      {DataType(LogicalType::kDouble)},
                                      &ScalarFunction::BinaryFunctionWithFailu...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `Status`

```
inline bool DivFunction::Run(HugeIntT, HugeIntT, HugeIntT &) {
    Status status = Status::NotSupport("Not implement huge int divide operator.");
    ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA left, TB right, TC &result) {
        if (right == 0) {
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `static_cast`

```
inline bool DivFunction::Run(Float16T left, Float16T right, DoubleT &result) {
    return DivFunction::Run(static_cast<float>(left), static_cast<float...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `status`

```
import :divide;
import :status;
import :new_catalog;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `std`

```
        }
        if (left == std::numeric_limits<TA>::min() && right == -1) {
            return false;
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `string`

```
void RegisterDivFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "/";

```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `struct`

```

struct DivFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## T

### `TinyIntT`

```
                                     {DataType(LogicalType::kDouble)},
                                     &ScalarFunction::BinaryFunctionWithFailure...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `template`

```
struct DivFunction {
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `true`

```
        result = DoubleT(left) / DoubleT(right);
        return true;
    }
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `typename`

```
struct DivFunction {
    template <typename TA, typename TB, typename TC>
    static inline bool Run(TA left, TB right, TC &result) {
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `void`

```

void RegisterDivFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "/";
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](divide_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](divide_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
