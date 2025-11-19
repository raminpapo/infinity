# Keywords Index: like_impl.cpp

**Source:** `src/function/scalar/like_impl.cpp`
**Total Keywords:** 145

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `AddFunction`

```
                                         &ScalarFunction::BinaryFunction<VarcharT, VarcharT, BooleanT, LikeFunction>);
    function_set_ptr->AddFuncti...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `AddFunctionSet`

```

    NewCatalog::AddFunctionSet(catalog_ptr, function_set_ptr);
}
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `any`

```

            // Check any left part is matched with rest of right part.
            while (left_idx < left_len) {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](like_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `BinaryFunction`

```
                                         DataType(LogicalType::kBoolean),
                                         &ScalarFunction::BinaryFunction<Var...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `BooleanT`

```
                                         DataType(LogicalType::kBoolean),
                                         &ScalarFunction::BinaryFunction<Var...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `bool`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Check`

```

            // Check any left part is matched with rest of right part.
            while (left_idx < left_len) {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `catalog_ptr`

```

void RegisterLikeFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "like";
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `char`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `character`

```

            // % is the last character
            if (right_idx == right_len) {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `const`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](like_impl_cpp_docs.md)


## D

### `DataType`

```
    ScalarFunction varchar_like_function(func_name,
                                         {DataType(LogicalType::kVarchar), DataType(LogicalType::k...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](like_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `else`

```
            ++right_idx;
        } else if (right_char == '%') {
            ++right_idx;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)


## F

### `false`

```
            // Not matched
            return false;
        } else {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `func_name`

```
void RegisterLikeFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "like";

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](like_impl_cpp_docs.md)


## G

### `GetDataLen`

```
    //    char * left_ptr = left.GetDataPtr();
    //    size_t left_len = left.GetDataLen();
    //    char * right_ptr = right.GetDataPtr();
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `GetDataPtr`

```

    //    char * left_ptr = left.GetDataPtr();
    //    size_t left_len = left.GetDataLen();
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](like_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](like_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `implement`

```
inline void LikeFunction::Run(VarcharT &, VarcharT &, bool &) {
    UnrecoverableError("Not implement");

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `import`

```

import :like;
import :new_catalog;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:like.impl;

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:like.impl;

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :scalar_function;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `inline`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA, TB, TC &) {
        Status status = Status::NotSupport("Not suppor...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](like_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Like`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `LikeFunction`

```

struct LikeFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `LikeOperator`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `LogicalType`

```
    ScalarFunction varchar_like_function(func_name,
                                         {DataType(LogicalType::kVarchar), DataType(LogicalType::k...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `last`

```

            // % is the last character
            if (right_idx == right_len) {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `left`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `left_char`

```
    while (right_idx < right_len) {
        char left_char = left_ptr[left_idx];
        char right_char = right_ptr[right_idx];
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `left_idx`

```
bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `left_len`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `left_ptr`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `like`

```

module infinity_core:like.impl;

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](like_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `matched`

```

            // Check any left part is matched with rest of right part.
            while (left_idx < left_len) {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `module`

```

module infinity_core:like.impl;

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `more`

```

            // If there are more than one %
            while (right_idx < right_len && right_ptr[right_idx] == '%') {
```

[↑ Back to docs](like_impl_cpp_docs.md)


## N

### `NewCatalog`

```

void RegisterLikeFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "like";
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Not`

```

            // Not matched
            return false;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `NotLikeFunction`

```

struct NotLikeFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `NotSupport`

```
    static inline void Run(TA, TB, TC &) {
        Status status = Status::NotSupport("Not support: Like function");
        RecoverableError(status);
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `new_catalog`

```
import :like;
import :new_catalog;
import :status;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `not_like`

```
void RegisterNotLikeFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "not_like";

```

[↑ Back to docs](like_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `one`

```

            // If there are more than one %
            while (right_idx < right_len && right_ptr[right_idx] == '%') {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](like_impl_cpp_docs.md)


## P

### `part`

```

            // Check any left part is matched with rest of right part.
            while (left_idx < left_len) {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](like_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not support: Like function");
        RecoverableError(status);
    }
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `RegisterLikeFunction`

```

void RegisterLikeFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "like";
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `RegisterNotLikeFunction`

```

void RegisterNotLikeFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "not_like";
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Run`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA, TB, TC &) {
        Status status = Status::NotSupport("Not suppor...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `rest`

```

            // Check any left part is matched with rest of right part.
            while (left_idx < left_len) {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `result`

```

    //    result = LikeOperator(left_ptr, left_len, right_ptr, right_len);
}
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `return`

```
            if (right_idx == right_len) {
                return true;
            }
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `right_char`

```
        char left_char = left_ptr[left_idx];
        char right_char = right_ptr[right_idx];
        if (right_char == '_' or (left_char == right_char...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `right_idx`

```
bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `right_len`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `right_ptr`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](like_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Status`

```
    static inline void Run(TA, TB, TC &) {
        Status status = Status::NotSupport("Not support: Like function");
        RecoverableError(status);
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `scalar_function`

```
import :infinity_exception;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<ScalarFunctionSet> function_set_ptr = std::make_shared<ScalarFunctionSet>(func_name);

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `size_t`

```

bool LikeOperator(const char *left_ptr, size_t left_len, const char *right_ptr, size_t right_len) {
    size_t left_idx{0}, right_idx{0};
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `static`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA, TB, TC &) {
        Status status = Status::NotSupport("Not suppor...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;
import :infinity_exception;
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `std`

```
void RegisterLikeFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "like";

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `string`

```
void RegisterLikeFunction(NewCatalog *catalog_ptr) {
    std::string func_name = "like";

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `struct`

```

struct LikeFunction {
    template <typename TA, typename TB, typename TC>
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `support`

```
    static inline void Run(TA, TB, TC &) {
        Status status = Status::NotSupport("Not support: Like function");
        RecoverableError(status);
```

[↑ Back to docs](like_impl_cpp_docs.md)


## T

### `template`

```
struct LikeFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA, TB, TC &) {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `than`

```

            // If there are more than one %
            while (right_idx < right_len && right_ptr[right_idx] == '%') {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `there`

```

            // If there are more than one %
            while (right_idx < right_len && right_ptr[right_idx] == '%') {
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `true`

```
            if (right_idx == right_len) {
                return true;
            }
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `typename`

```
struct LikeFunction {
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA, TB, TC &) {
```

[↑ Back to docs](like_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `UnrecoverableError`

```
inline void LikeFunction::Run(VarcharT &, VarcharT &, bool &) {
    UnrecoverableError("Not implement");

```

[↑ Back to docs](like_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)


## V

### `VarcharT`

```
template <>
inline void LikeFunction::Run(VarcharT &, VarcharT &, bool &) {
    UnrecoverableError("Not implement");
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `varchar_like_function`

```

    ScalarFunction varchar_like_function(func_name,
                                         {DataType(LogicalType::kVarchar), DataType(LogicalType::...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `varchar_not_like_function`

```

    ScalarFunction varchar_not_like_function(func_name,
                                             {DataType(LogicalType::kVarchar), DataType(Logic...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `void`

```
    template <typename TA, typename TB, typename TC>
    static inline void Run(TA, TB, TC &) {
        Status status = Status::NotSupport("Not suppor...
```

[↑ Back to docs](like_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `while`

```

    while (right_idx < right_len) {
        char left_char = left_ptr[left_idx];
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](like_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](like_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](like_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
