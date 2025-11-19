# Keywords Index: truncate_impl.cpp

**Source:** `src/function/scalar/truncate_impl.cpp`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `AddFunction`

```
                                          &ScalarFunction::BinaryFunctionToVarlen<DoubleT, BigIntT, VarcharT, TruncFunction>);
    function_set_ptr->A...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `AppendVarcharInner`

```
    std::string truncated_str(buffer, len);
    result_ptr->AppendVarcharInner(truncated_str, result);
}
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `BigIntT`

```
template <>
inline void TruncFunction::Run(DoubleT left, BigIntT right, VarcharT &result, ColumnVector *result_ptr) {
    constexpr int MaxRight = 17;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `BinaryFunctionToVarlen`

```
                                          DataType(LogicalType::kVarchar),
                                          &ScalarFunction::BinaryFunctionTo...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `buffer`

```

    char buffer[MinBufferSize];

```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `ColumnVector`

```
template <>
inline void TruncFunction::Run(DoubleT left, BigIntT right, VarcharT &result, ColumnVector *result_ptr) {
    constexpr int MaxRight = 17;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterTruncFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trunc";
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `char`

```
template <>
inline void TruncFunction::Run(DoubleT left, BigIntT right, VarcharT &result, ColumnVector *result_ptr) {
    constexpr int MaxRight = 17;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `column_vector`

```
import :scalar_function_set;
import :column_vector;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `constexpr`

```
inline void TruncFunction::Run(DoubleT left, BigIntT right, VarcharT &result, ColumnVector *result_ptr) {
    constexpr int MaxRight = 17;
    constex...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## D

### `DataType`

```
    if (right < static_cast<BigIntT>(0) || std::isnan(right) || std::isinf(right)) {
        Status status = Status::InvalidDataType();
        Recove...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `DoubleT`

```
template <>
inline void TruncFunction::Run(DoubleT left, BigIntT right, VarcharT &result, ColumnVector *result_ptr) {
    constexpr int MaxRight = 17;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## F

### `FloatT`

```
template <>
inline void TruncFunction::Run(FloatT left, BigIntT right, VarcharT &result, ColumnVector *result_ptr) {
    constexpr int MaxRight = 7;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `func_name`

```
void RegisterTruncFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trunc";

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `InvalidDataType`

```
    if (right < static_cast<BigIntT>(0) || std::isnan(right) || std::isinf(right)) {
        Status status = Status::InvalidDataType();
        Recove...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `implemented`

```
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        Reco...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `import`

```

import :trunc;
import :new_catalog;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:truncate.impl;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:truncate.impl;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        S...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `int`

```

import internal_types;
import data_type;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `isinf`

```

    if (right < static_cast<BigIntT>(0) || std::isnan(right) || std::isinf(right)) {
        Status status = Status::InvalidDataType();
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `isnan`

```

    if (right < static_cast<BigIntT>(0) || std::isnan(right) || std::isinf(right)) {
        Status status = Status::InvalidDataType();
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction truncate_double_bigint(func_name,
                                          {DataType(LogicalType::kDouble), DataType(LogicalType::...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `left`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        S...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `len`

```

    int len = std::snprintf(buffer, sizeof(buffer) - 1, "%.*f", (int)right, left);
    if (len < 0) {
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## M

### `MaxRight`

```
inline void TruncFunction::Run(DoubleT left, BigIntT right, VarcharT &result, ColumnVector *result_ptr) {
    constexpr int MaxRight = 17;
    constex...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `MinBufferSize`

```
    constexpr int MaxRight = 17;
    constexpr int MinBufferSize = 50;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `module`

```

module infinity_core:truncate.impl;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterTruncFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trunc";
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `Not`

```
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        Reco...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        Reco...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `new_catalog`

```
import :trunc;
import :new_catalog;
import :status;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `RegisterTruncFunction`

```

void RegisterTruncFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "trunc";
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        S...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        S...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `result_ptr`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        S...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `return`

```
        RecoverableError(status);
        return;
    }
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        Status status = Status::NotSupport("Not implemented");
        Reco...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :column_vector;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `sizeof`

```

    int len = std::snprintf(buffer, sizeof(buffer) - 1, "%.*f", (int)right, left);
    if (len < 0) {
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `snprintf`

```

    int len = std::snprintf(buffer, sizeof(buffer) - 1, "%.*f", (int)right, left);
    if (len < 0) {
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        S...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `static_cast`

```

    if (right < static_cast<BigIntT>(0) || std::isnan(right) || std::isinf(right)) {
        Status status = Status::InvalidDataType();
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `string`

```
    }
    std::string truncated_str(buffer, len);
    result_ptr->AppendVarcharInner(truncated_str, result);
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `struct`

```

struct TruncFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## T

### `TruncFunction`

```

struct TruncFunction {
    template <typename TA, typename TB, typename TC, typename TD>
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `template`

```
struct TruncFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `trunc`

```

module infinity_core:truncate.impl;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `truncate`

```

module infinity_core:truncate.impl;

```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `truncate_double_bigint`

```

    ScalarFunction truncate_double_bigint(func_name,
                                          {DataType(LogicalType::kDouble), DataType(LogicalType:...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `truncate_float_bigint`

```

    ScalarFunction truncate_float_bigint(func_name,
                                         {DataType(LogicalType::kFloat), DataType(LogicalType::kB...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `truncated_str`

```
    }
    std::string truncated_str(buffer, len);
    result_ptr->AppendVarcharInner(truncated_str, result);
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `typename`

```
struct TruncFunction {
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD ...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void TruncFunction::Run(DoubleT left, BigIntT right, VarcharT &result, ColumnVector *result_ptr) {
    constexpr int MaxRight = 17;
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC, typename TD>
    static inline void Run(TA left, TB right, TC &result, TD result_ptr) {
        S...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](truncate_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](truncate_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
