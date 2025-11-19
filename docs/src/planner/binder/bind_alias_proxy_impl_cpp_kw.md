# Keywords Index: bind_alias_proxy_impl.cpp

**Source:** `src/planner/binder/bind_alias_proxy_impl.cpp`
**Total Keywords:** 112

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `alias`

```

module infinity_core:bind_alias_proxy.impl;

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `alias_pair`

```

    auto alias_pair = bind_context_ptr->select_alias2index_.find(expr_name);
    if (alias_pair == bind_context_ptr->select_alias2index_.end()) {
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `another`

```
    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_nam...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `auto`

```

    auto alias_pair = bind_context_ptr->select_alias2index_.find(expr_name);
    if (alias_pair == bind_context_ptr->select_alias2index_.end()) {
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr,...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `BindAlias`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `BindAliasProxy`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `BindContext`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `BuildExpression`

```
    binding_alias_ = true;
    std::shared_ptr<BaseExpression> bound_alias_expr = expression_binder.BuildExpression(*select_expr, bind_context_ptr, de...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `base_expression`

```
import :bind_alias_proxy;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `bind`

```

module infinity_core:bind_alias_proxy.impl;

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `bind_alias_proxy`

```

module infinity_core:bind_alias_proxy.impl;

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :expression_binder;
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `bind_context_ptr`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `binding_alias_`

```

    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_na...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `bool`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `bound_alias_expr`

```
    binding_alias_ = true;
    std::shared_ptr<BaseExpression> bound_alias_expr = expression_binder.BuildExpression(*select_expr, bind_context_ptr, de...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `const`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## D

### `depth`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## E

### `ExpressionBinder`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `end`

```
    auto alias_pair = bind_context_ptr->select_alias2index_.find(expr_name);
    if (alias_pair == bind_context_ptr->select_alias2index_.end()) {
    ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `expr_name`

```
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std:...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `expression_binder`

```
import :bind_context;
import :expression_binder;
import :status;
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## F

### `false`

```
    std::shared_ptr<BaseExpression> bound_alias_expr = expression_binder.BuildExpression(*select_expr, bind_context_ptr, depth, root);
    binding_ali...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `find`

```

    auto alias_pair = bind_context_ptr->select_alias2index_.find(expr_name);
    if (alias_pair == bind_context_ptr->select_alias2index_.end()) {
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `fmt`

```
    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_nam...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `format`

```
    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_nam...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## G

### `GetName`

```
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std:...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `i64`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `import`

```

import :bind_alias_proxy;
import :base_expression;
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bind_alias_proxy.impl;

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bind_alias_proxy.impl;

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :bind_alias_proxy;
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `module`

```

module infinity_core:bind_alias_proxy.impl;

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `nullptr`

```
    if (alias_pair == bind_context_ptr->select_alias2index_.end()) {
        return nullptr;
    }
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## P

### `ParsedExpr`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_nam...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `return`

```
    if (alias_pair == bind_context_ptr->select_alias2index_.end()) {
        return nullptr;
    }
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `root`

```
std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `Status`

```
    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_nam...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `SyntaxError`

```
    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_nam...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `second`

```

    const ParsedExpr *select_expr = bind_context_ptr->select_expression_[alias_pair->second];

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `select_alias2index_`

```

    auto alias_pair = bind_context_ptr->select_alias2index_.find(expr_name);
    if (alias_pair == bind_context_ptr->select_alias2index_.end()) {
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `select_expr`

```

    const ParsedExpr *select_expr = bind_context_ptr->select_expression_[alias_pair->second];

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `select_expression_`

```

    const ParsedExpr *select_expr = bind_context_ptr->select_expression_[alias_pair->second];

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr,...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `status`

```
import :expression_binder;
import :status;
import :infinity_exception;
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression>
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr,...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `string`

```
BindAliasProxy::BindAlias(ExpressionBinder &expression_binder, const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std:...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## T

### `Trying`

```
    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_nam...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `table_name`

```
    if (binding_alias_) {
        RecoverableError(Status::SyntaxError(fmt::format("Trying to bind an alias table_name: {} in another alias", expr_nam...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `true`

```

    binding_alias_ = true;
    std::shared_ptr<BaseExpression> bound_alias_expr = expression_binder.BuildExpression(*select_expr, bind_context_ptr, d...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_alias_proxy_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
