# Keywords Index: limit_binder_impl.cpp

**Source:** `src/planner/binder/limit_binder_impl.cpp`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `allowed`

```
        case ParsedExprType::kParameter: {
            Status status = Status::SyntaxError("Parameter expression isn't allowed in limit expression.");...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `BindContext`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `BuildColExpr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    if (expr...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `BuildExpression`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `BuildFuncExpr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `BuildKnnExpr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    Status status = Status::SyntaxError("KNN e...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `base_expression`

```
import :limit_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :function_set;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `bind_context_ptr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `ColumnExpr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    if (expr...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `case`

```
    switch (expr.type_) {
        case ParsedExprType::kParameter: {
            Status status = Status::SyntaxError("Parameter expression isn't allow...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `clause`

```
    if (function_set_ptr->type_ != FunctionType::kScalar) {
        Status status = Status::SyntaxError("Only scalar function is supported in limit cl...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `column_expr`

```
import function_expr;
import column_expr;
import knn_expr;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## D

### `default`

```
        }
        default: {
            return ExpressionBinder::BuildExpression(expr, bind_context_ptr, depth, root);
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `depth`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## E

### `ExpressionBinder`

```
        default: {
            return ExpressionBinder::BuildExpression(expr, bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `expression`

```
import :limit_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## F

### `FunctionExpr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `FunctionSet`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `FunctionType`

```
    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set_...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `function`

```
import :bind_context;
import :function_set;
import :function;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `function_expr`

```
import parsed_expr;
import function_expr;
import column_expr;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `function_set`

```
import :bind_context;
import :function_set;
import :function;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `function_set_ptr`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## G

### `GetFunctionSet`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `import`

```

import :limit_binder;
import :base_expression;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:limit_binder.impl;

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:limit_binder.impl;

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :new_catalog;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `is`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `isn`

```
        case ParsedExprType::kParameter: {
            Status status = Status::SyntaxError("Parameter expression isn't allowed in limit expression.");...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `KNN`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    Status status = Status::SyntaxError("KNN ex...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `KnnExpr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    Status status = Status::SyntaxError("KNN e...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `knn_expr`

```
import column_expr;
import knn_expr;

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `LimitBinder`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `limit_binder`

```

module infinity_core:limit_binder.impl;

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `module`

```

module infinity_core:limit_binder.impl;

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `new_catalog`

```
import :infinity_exception;
import :new_catalog;
import :query_context;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `nullptr`

```
    RecoverableError(status);
    return nullptr;
}
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## O

### `Only`

```
    if (function_set_ptr->type_ != FunctionType::kScalar) {
        Status status = Status::SyntaxError("Only scalar function is supported in limit cl...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## P

### `Parameter`

```
    switch (expr.type_) {
        case ParsedExprType::kParameter: {
            Status status = Status::SyntaxError("Parameter expression isn't allow...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `ParsedExpr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `ParsedExprType`

```
    switch (expr.type_) {
        case ParsedExprType::kParameter: {
            Status status = Status::SyntaxError("Parameter expression isn't allow...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;
import function_expr;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## Q

### `query_context`

```
import :new_catalog;
import :query_context;

```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `query_context_`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::SyntaxError("Parameter expression isn't allowed in limit expression.");
            RecoverableError(status);
    ...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `return`

```
        default: {
            return ExpressionBinder::BuildExpression(expr, bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `root`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `Star`

```
    if (expr.star_) {
        Status status = Status::SyntaxError("Star expression isn't allowed in limit clause.");
        RecoverableError(status);
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `Status`

```
        case ParsedExprType::kParameter: {
            Status status = Status::SyntaxError("Parameter expression isn't allowed in limit expression.");...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `Subquery`

```
        }
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery expression isn't allowed in limit expres...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `SyntaxError`

```
        case ParsedExprType::kParameter: {
            Status status = Status::SyntaxError("Parameter expression isn't allowed in limit expression.");...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `scalar`

```
    if (function_set_ptr->type_ != FunctionType::kScalar) {
        Status status = Status::SyntaxError("Only scalar function is supported in limit cl...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `star_`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    if (expr....
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `status`

```
import :function;
import :status;
import :infinity_exception;
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switc...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `storage`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `supported`

```
    if (function_set_ptr->type_ != FunctionType::kScalar) {
        Status status = Status::SyntaxError("Only scalar function is supported in limit cl...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `switch`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switch...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `type_`

```
std::shared_ptr<BaseExpression> LimitBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    switch...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](limit_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
