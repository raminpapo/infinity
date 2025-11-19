# Keywords Index: rewrite_correlated_expressions_impl.cpp

**Source:** `src/planner/subquery/rewrite_correlated_expressions_impl.cpp`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `auto`

```

    auto entry = bind_context_ptr_->correlated_column_map_.find(expression->binding());
    if (entry == bind_context_ptr_->correlated_column_map_.en...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    if (expression-...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `base_binding_`

```

    expression->SetBinding(base_binding_.table_idx, base_binding_.column_idx + entry->second);
    expression->SetDepth(0);
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `base_expression`

```
import :logical_node;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `before`

```
    if (entry == bind_context_ptr_->correlated_column_map_.end()) {
        // This column expression wasn't stored in correlated column map before
  ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `bind_context_ptr_`

```

    auto entry = bind_context_ptr_->correlated_column_map_.find(expression->binding());
    if (entry == bind_context_ptr_->correlated_column_map_.en...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `binding`

```

    auto entry = bind_context_ptr_->correlated_column_map_.find(expression->binding());
    if (entry == bind_context_ptr_->correlated_column_map_.en...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `ColumnExpression`

```

std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    if (expression-...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `Correlated`

```

void RewriteCorrelatedExpressions::VisitNode(LogicalNode &op) { VisitNodeExpression(op); }

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `column`

```
import :base_expression;
import :column_expression;
import :status;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `column_expression`

```
import :base_expression;
import :column_expression;
import :status;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `column_idx`

```

    expression->SetBinding(base_binding_.table_idx, base_binding_.column_idx + entry->second);
    expression->SetDepth(0);
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    if (expression-...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `correlated`

```

module infinity_core:rewrite_correlated_expressions.impl;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `correlated_column_map_`

```

    auto entry = bind_context_ptr_->correlated_column_map_.find(expression->binding());
    if (entry == bind_context_ptr_->correlated_column_map_.en...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `correlated_columns`

```
std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<SubqueryExpression> &expression) {
    if (expression...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## D

### `depth`

```
std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    if (expression->...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `empty`

```
std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<SubqueryExpression> &expression) {
    if (expression...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `end`

```
    auto entry = bind_context_ptr_->correlated_column_map_.find(expression->binding());
    if (entry == bind_context_ptr_->correlated_column_map_.end...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `entry`

```

    auto entry = bind_context_ptr_->correlated_column_map_.find(expression->binding());
    if (entry == bind_context_ptr_->correlated_column_map_.en...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `expression`

```

module infinity_core:rewrite_correlated_expressions.impl;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `find`

```

    auto entry = bind_context_ptr_->correlated_column_map_.find(expression->binding());
    if (entry == bind_context_ptr_->correlated_column_map_.en...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `found`

```
        // This column expression wasn't stored in correlated column map before
        UnrecoverableError("Correlated expression isn't found.");
    ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `import`

```

import :rewrite_correlated_expression;
import :logical_node;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:rewrite_correlated_expressions.impl;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:rewrite_correlated_expressions.impl;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :subquery_expression;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `isn`

```
        // This column expression wasn't stored in correlated column map before
        UnrecoverableError("Correlated expression isn't found.");
    ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `LogicalNode`

```

void RewriteCorrelatedExpressions::VisitNode(LogicalNode &op) { VisitNodeExpression(op); }

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `logical_node`

```
import :rewrite_correlated_expression;
import :logical_node;
import :base_expression;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## M

### `map`

```

    auto entry = bind_context_ptr_->correlated_column_map_.find(expression->binding());
    if (entry == bind_context_ptr_->correlated_column_map_.en...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `module`

```

module infinity_core:rewrite_correlated_expressions.impl;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## N

### `Not`

```
    if (expression->correlated_columns.empty()) {
        // Not correlated
        return nullptr;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `nested`

```

    RecoverableError(Status::SyntaxError("Not support rewrite nested correlated subquery in the subquery plan"));
    return nullptr;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `now`

```
    if (expression->depth() > 1) {
        RecoverableError(Status::SyntaxError("Correlated depth > 1 is not supported now."));
    }
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `nullptr`

```
        // Not correlated
        return nullptr;
    }
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `plan`

```

    RecoverableError(Status::SyntaxError("Not support rewrite nested correlated subquery in the subquery plan"));
    return nullptr;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (expression->depth() > 1) {
        RecoverableError(Status::SyntaxError("Correlated depth > 1 is not supported now."));
    }
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `RewriteCorrelatedExpressions`

```

void RewriteCorrelatedExpressions::VisitNode(LogicalNode &op) { VisitNodeExpression(op); }

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `return`

```
    if (expression->depth() == 0) {
        return expression;
    }
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `rewrite`

```

module infinity_core:rewrite_correlated_expressions.impl;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `rewrite_correlated_expression`

```

module infinity_core:rewrite_correlated_expressions.impl;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `rewrite_correlated_expressions`

```

module infinity_core:rewrite_correlated_expressions.impl;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `SetBinding`

```

    expression->SetBinding(base_binding_.table_idx, base_binding_.column_idx + entry->second);
    expression->SetDepth(0);
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `SetDepth`

```
    expression->SetBinding(base_binding_.table_idx, base_binding_.column_idx + entry->second);
    expression->SetDepth(0);

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `Status`

```
    if (expression->depth() > 1) {
        RecoverableError(Status::SyntaxError("Correlated depth > 1 is not supported now."));
    }
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `SubqueryExpression`

```

std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<SubqueryExpression> &expression) {
    if (expressio...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `SyntaxError`

```
    if (expression->depth() > 1) {
        RecoverableError(Status::SyntaxError("Correlated depth > 1 is not supported now."));
    }
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `second`

```

    expression->SetBinding(base_binding_.table_idx, base_binding_.column_idx + entry->second);
    expression->SetDepth(0);
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    if (expression-...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `status`

```
import :column_expression;
import :status;
import :infinity_exception;
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    if (expression-...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `stored`

```
    if (entry == bind_context_ptr_->correlated_column_map_.end()) {
        // This column expression wasn't stored in correlated column map before
  ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `subquery`

```
import :infinity_exception;
import :subquery_expression;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `subquery_expression`

```
import :infinity_exception;
import :subquery_expression;

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `support`

```
    if (expression->depth() > 1) {
        RecoverableError(Status::SyntaxError("Correlated depth > 1 is not supported now."));
    }
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `supported`

```
    if (expression->depth() > 1) {
        RecoverableError(Status::SyntaxError("Correlated depth > 1 is not supported now."));
    }
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## T

### `This`

```
    if (entry == bind_context_ptr_->correlated_column_map_.end()) {
        // This column expression wasn't stored in correlated column map before
  ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `table_idx`

```

    expression->SetBinding(base_binding_.table_idx, base_binding_.column_idx + entry->second);
    expression->SetDepth(0);
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `UnrecoverableError`

```
        // This column expression wasn't stored in correlated column map before
        UnrecoverableError("Correlated expression isn't found.");
    ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `VisitNode`

```

void RewriteCorrelatedExpressions::VisitNode(LogicalNode &op) { VisitNodeExpression(op); }

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `VisitNodeExpression`

```

void RewriteCorrelatedExpressions::VisitNode(LogicalNode &op) { VisitNodeExpression(op); }

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `VisitReplace`

```

std::shared_ptr<BaseExpression> RewriteCorrelatedExpressions::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    if (expression-...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `void`

```

void RewriteCorrelatedExpressions::VisitNode(LogicalNode &op) { VisitNodeExpression(op); }

```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `wasn`

```
    if (entry == bind_context_ptr_->correlated_column_map_.end()) {
        // This column expression wasn't stored in correlated column map before
  ...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rewrite_correlated_expressions_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
