# Keywords Index: where_binder_impl.cpp

**Source:** `src/planner/binder/where_binder_impl.cpp`
**Total Keywords:** 133

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `alias`

```
import :infinity_exception;
import :bind_alias_proxy;
import :status;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `allowed`

```
    if (func_type != FunctionType::kScalar) {
        UnrecoverableError("Only scalar function are allowed in where clause");
    }
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `auto`

```
    // Use expression binder to check the column firstly
    auto result = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `BindAlias`

```
        // Extract the expression, and bind it during binding where clause phase .
        result = bind_alias_proxy_->BindAlias(*this, expr, bind_con...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `BindContext`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `BuildColExpr`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Step ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `BuildExpression`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `base_expression`

```
import :where_binder;
import :base_expression;
import :function;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `bind`

```

module infinity_core:where_binder.impl;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `bind_alias_proxy`

```
import :infinity_exception;
import :bind_alias_proxy;
import :status;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `bind_alias_proxy_`

```
    // The column isn't found, check if it is an alias of select list expression
    if (bind_alias_proxy_.get() != nullptr) {
        // Yes, it is a...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `bind_context`

```
import :function;
import :bind_context;
import :infinity_exception;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `bind_context_ptr`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `binder`

```

module infinity_core:where_binder.impl;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `binding`

```
std::shared_ptr<BaseExpression> WhereBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Step 1...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `CheckFuncType`

```

void WhereBinder::CheckFuncType(FunctionType func_type) const {
    if (func_type != FunctionType::kScalar) {
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `ColumnExpr`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Step ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `ColumnNotExist`

```
    if (result.get() == nullptr) {
        Status status = Status::ColumnNotExist(expr.GetName());
        RecoverableError(status);
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `check`

```

    // Use expression binder to check the column firstly
    auto result = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `clause`

```
        // Yes, it is an alias from select list expression
        // Extract the expression, and bind it during binding where clause phase .
        ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `column`

```
import parsed_expr;
import column_expr;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `column_expr`

```
import parsed_expr;
import column_expr;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `current`

```
std::shared_ptr<BaseExpression> WhereBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Step 1...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## D

### `depth`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `done`

```
std::shared_ptr<BaseExpression> WhereBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Step 1...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `during`

```
        // Yes, it is an alias from select list expression
        // Extract the expression, and bind it during binding where clause phase .
        ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## E

### `ExpressionBinder`

```
std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `Extract`

```
        // Yes, it is an alias from select list expression
        // Extract the expression, and bind it during binding where clause phase .
        ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `expression`

```
import :where_binder;
import :base_expression;
import :function;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## F

### `FunctionType`

```

void WhereBinder::CheckFuncType(FunctionType func_type) const {
    if (func_type != FunctionType::kScalar) {
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `firstly`

```

    // Use expression binder to check the column firstly
    auto result = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `found`

```

    // The column isn't found, check if it is an alias of select list expression
    if (bind_alias_proxy_.get() != nullptr) {
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `from`

```
    if (bind_alias_proxy_.get() != nullptr) {
        // Yes, it is an alias from select list expression
        // Extract the expression, and bind i...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `func_type`

```

void WhereBinder::CheckFuncType(FunctionType func_type) const {
    if (func_type != FunctionType::kScalar) {
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `function`

```
import :base_expression;
import :function;
import :bind_context;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## G

### `GetName`

```
    if (result.get() == nullptr) {
        Status status = Status::ColumnNotExist(expr.GetName());
        RecoverableError(status);
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `get`

```

    if (result.get() != nullptr) {
        return result;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `import`

```

import :where_binder;
import :base_expression;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:where_binder.impl;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:where_binder.impl;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :bind_context;
import :infinity_exception;
import :bind_alias_proxy;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `isn`

```

    // The column isn't found, check if it is an alias of select list expression
    if (bind_alias_proxy_.get() != nullptr) {
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `list`

```
    // Step 1. Trying to bind the column to current binding. (done)
    // Step 2. Trying to bind the column to current select list alias. (done)

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `module`

```

module infinity_core:where_binder.impl;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `nullptr`

```

    if (result.get() != nullptr) {
        return result;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## O

### `Only`

```
    if (func_type != FunctionType::kScalar) {
        UnrecoverableError("Only scalar function are allowed in where clause");
    }
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## P

### `ParsedExpr`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;
import column_expr;
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `phase`

```
        // Yes, it is an alias from select list expression
        // Extract the expression, and bind it during binding where clause phase .
        ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::ColumnNotExist(expr.GetName());
        RecoverableError(status);
    }
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `return`

```
    std::shared_ptr<BaseExpression> result = ExpressionBinder::BuildExpression(expr, bind_context_ptr, depth, root);
    return result;
}
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `root`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `Status`

```
    if (result.get() == nullptr) {
        Status status = Status::ColumnNotExist(expr.GetName());
        RecoverableError(status);
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `Step`

```
std::shared_ptr<BaseExpression> WhereBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Step 1...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `scalar`

```
    if (func_type != FunctionType::kScalar) {
        UnrecoverableError("Only scalar function are allowed in where clause");
    }
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `select`

```
    // Step 1. Trying to bind the column to current binding. (done)
    // Step 2. Trying to bind the column to current select list alias. (done)

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `status`

```
import :bind_alias_proxy;
import :status;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## T

### `The`

```

    // The column isn't found, check if it is an alias of select list expression
    if (bind_alias_proxy_.get() != nullptr) {
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `Trying`

```
std::shared_ptr<BaseExpression> WhereBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Step 1...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (func_type != FunctionType::kScalar) {
        UnrecoverableError("Only scalar function are allowed in where clause");
    }
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `Use`

```

    // Use expression binder to check the column firstly
    auto result = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `void`

```

void WhereBinder::CheckFuncType(FunctionType func_type) const {
    if (func_type != FunctionType::kScalar) {
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `WhereBinder`

```

std::shared_ptr<BaseExpression> WhereBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `where`

```

module infinity_core:where_binder.impl;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `where_binder`

```

module infinity_core:where_binder.impl;

```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


## Y

### `Yes`

```
    if (bind_alias_proxy_.get() != nullptr) {
        // Yes, it is an alias from select list expression
        // Extract the expression, and bind i...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](where_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
