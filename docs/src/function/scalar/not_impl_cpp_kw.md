# Keywords Index: not_impl.cpp

**Source:** `src/function/scalar/not_impl.cpp`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `AddFunction`

```
                                &ScalarFunction::UnaryFunction<BooleanT, BooleanT, NotFunction>);
    function_set_ptr->AddFunction(not_function);
}
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `accepts`

```
        } else {
            UnrecoverableError("NOT function accepts only u8 and BooleanT.");
        }
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](not_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `BooleanT`

```
            result = ~input;
        } else if constexpr (std::is_same_v<std::remove_cv_t<TA>, BooleanT> && std::is_same_v<std::remove_cv_t<TB>, Boole...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterNotFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "NOT";
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `constexpr`

```
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, u8> && std::is_same_v<std::remove_cv_t<T...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](not_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction not_function(func_name,
                                {DataType(LogicalType::kBoolean)},
                                {DataTyp...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `else`

```
            result = ~input;
        } else if constexpr (std::is_same_v<std::remove_cv_t<TA>, BooleanT> && std::is_same_v<std::remove_cv_t<TB>, Boole...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `func_name`

```
static void GenerateNotFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr) {
    std::string func_name = "NOT";

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `function_set_ptr`

```

static void GenerateNotFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr) {
    std::string func_name = "NOT";
```

[↑ Back to docs](not_impl_cpp_docs.md)


## G

### `GenerateNotFunction`

```

static void GenerateNotFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr) {
    std::string func_name = "NOT";
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](not_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `import`

```

import :not_func;
import :new_catalog;
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:not_func.impl;

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:not_func.impl;

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB>
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `input`

```
    template <typename TA, typename TB>
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `is_same_v`

```
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, u8> && std::is_same_v<std::remove_cv_t<T...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction not_function(func_name,
                                {DataType(LogicalType::kBoolean)},
                                {DataTyp...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](not_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `module`

```

module infinity_core:not_func.impl;

```

[↑ Back to docs](not_impl_cpp_docs.md)


## N

### `NOT`

```
        } else {
            UnrecoverableError("NOT function accepts only u8 and BooleanT.");
        }
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `NewCatalog`

```

void RegisterNotFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "NOT";
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `NotFunction`

```

struct NotFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `new_catalog`

```
import :not_func;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `not_func`

```

module infinity_core:not_func.impl;

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `not_function`

```

    ScalarFunction not_function(func_name,
                                {DataType(LogicalType::kBoolean)},
```

[↑ Back to docs](not_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `only`

```
        } else {
            UnrecoverableError("NOT function accepts only u8 and BooleanT.");
        }
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](not_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## R

### `RegisterNotFunction`

```

void RegisterNotFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "NOT";
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB>
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `remove_cv_t`

```
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, u8> && std::is_same_v<std::remove_cv_t<T...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `result`

```
    template <typename TA, typename TB>
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](not_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

static void GenerateNotFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr) {
    std::string func_name = "NOT";
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

static void GenerateNotFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr) {
    std::string func_name = "NOT";
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `shared_ptr`

```

static void GenerateNotFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr) {
    std::string func_name = "NOT";
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB>
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `string`

```
static void GenerateNotFunction(std::shared_ptr<ScalarFunctionSet> &function_set_ptr) {
    std::string func_name = "NOT";

```

[↑ Back to docs](not_impl_cpp_docs.md)

### `struct`

```

struct NotFunction {
    template <typename TA, typename TB>
```

[↑ Back to docs](not_impl_cpp_docs.md)


## T

### `template`

```
struct NotFunction {
    template <typename TA, typename TB>
    static inline void Run(TA input, TB &result) {
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `typename`

```
struct NotFunction {
    template <typename TA, typename TB>
    static inline void Run(TA input, TB &result) {
```

[↑ Back to docs](not_impl_cpp_docs.md)


## U

### `UnaryFunction`

```
                                {DataType(LogicalType::kBoolean)},
                                &ScalarFunction::UnaryFunction<BooleanT, BooleanT, ...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `UnrecoverableError`

```
        } else {
            UnrecoverableError("NOT function accepts only u8 and BooleanT.");
        }
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB>
    static inline void Run(TA input, TB &result) {
        if constexpr (std::is_same_v<std::remove_cv_t<TA>, ...
```

[↑ Back to docs](not_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](not_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](not_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](not_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
