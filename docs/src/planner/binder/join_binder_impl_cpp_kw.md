# Keywords Index: join_binder_impl.cpp

**Source:** `src/planner/binder/join_binder_impl.cpp`
**Total Keywords:** 106

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `allowed`

```
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN condition.");
            Re...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `BindContext`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `BuildExpression`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `BuildKnnExpr`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `base_expression`

```
import :join_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :status;
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `bind_context_ptr`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `case`

```
    switch (expr.type_) {
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN co...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `clause`

```

    Status status = Status::SyntaxError("KNN expression isn't supported in join clause.");
    RecoverableError(status);
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `condition`

```
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN condition.");
            Re...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## D

### `default`

```
        }
        default: {
            result = ExpressionBinder::BuildExpression(expr, bind_context_ptr, depth, root);
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `depth`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## E

### `ExpressionBinder`

```
        default: {
            result = ExpressionBinder::BuildExpression(expr, bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `expression`

```
import :join_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `import`

```

import :join_binder;
import :base_expression;
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:join_binder.impl;

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:join_binder.impl;

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :join_binder;
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `isn`

```
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN condition.");
            Re...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## J

### `JOIN`

```
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN condition.");
            Re...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `JoinBinder`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `join`

```

module infinity_core:join_binder.impl;

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `join_binder`

```

module infinity_core:join_binder.impl;

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `KNN`

```

    Status status = Status::SyntaxError("KNN expression isn't supported in join clause.");
    RecoverableError(status);
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `KnnExpr`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `knn_expr`

```
import parsed_expr;
import knn_expr;

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `module`

```

module infinity_core:join_binder.impl;

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `nullptr`

```
    RecoverableError(status);
    return nullptr;
}
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## P

### `ParsedExpr`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `ParsedExprType`

```
    switch (expr.type_) {
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN co...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;
import knn_expr;
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN condition.");
            RecoverableError(status);
        }
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::sh...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `root`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `Status`

```
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN condition.");
            Re...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `Subquery`

```
    switch (expr.type_) {
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN co...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `SyntaxError`

```
        case ParsedExprType::kSubquery: {
            Status status = Status::SyntaxError("Subquery isn't allowed in JOIN condition.");
            Re...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `status`

```
import :bind_context;
import :status;
import :infinity_exception;
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression> JoinBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `supported`

```

    Status status = Status::SyntaxError("KNN expression isn't supported in join clause.");
    RecoverableError(status);
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `switch`

```
    std::shared_ptr<BaseExpression> result;
    switch (expr.type_) {
        case ParsedExprType::kSubquery: {
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `type_`

```
    std::shared_ptr<BaseExpression> result;
    switch (expr.type_) {
        case ParsedExprType::kSubquery: {
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](join_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
