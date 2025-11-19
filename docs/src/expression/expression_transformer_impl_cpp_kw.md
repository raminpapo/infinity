# Keywords Index: expression_transformer_impl.cpp

**Source:** `src/expression/expression_transformer_impl.cpp`
**Total Keywords:** 144

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `AggregateExpression`

```
        case ExpressionType::kAggregate: {
            auto *agg_expr = static_cast<AggregateExpression *>(expression.get());
            for (auto &a...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `agg_expr`

```
        case ExpressionType::kAggregate: {
            auto *agg_expr = static_cast<AggregateExpression *>(expression.get());
            for (auto &a...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `aggregate_expression`

```
import :base_expression;
import :aggregate_expression;
import :between_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `argument`

```
        if (visitor(expr) == VisitControlType::kVisit) {
            for (auto &argument : expr->arguments()) {
                queue.push(argument);
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `arguments`

```
        if (visitor(expr) == VisitControlType::kVisit) {
            for (auto &argument : expr->arguments()) {
                queue.push(argument);
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `auto`

```
        if (expr_ptr->type() == ExpressionType::kConjunction) {
            const auto conjunction_expr_ptr = std::static_pointer_cast<ConjunctionExpr...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `BaseExpression`

```

std::vector<std::shared_ptr<BaseExpression>> SplitExpressionByDelimiter(const std::shared_ptr<BaseExpression> &expression,
                          ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `BetweenExpression`

```
        case ExpressionType::kBetween: {
            auto *between_expr = static_cast<BetweenExpression *>(expression.get());
            for (auto &a...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `base_expression`

```

import :base_expression;
import :aggregate_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `between_expr`

```
import :aggregate_expression;
import :between_expression;
import :cast_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `between_expression`

```
import :aggregate_expression;
import :between_expression;
import :cast_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `CaseExpr`

```
        case ExpressionType::kCase: {
            auto *case_expr = static_cast<CaseExpression *>(expression.get());
            for (auto &argument :...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `CaseExpression`

```
        case ExpressionType::kCase: {
            auto *case_expr = static_cast<CaseExpression *>(expression.get());
            for (auto &argument :...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `CastExpression`

```
        case ExpressionType::kCast: {
            auto *cast_expr = static_cast<CastExpression *>(expression.get());
            for (auto &argument :...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `ComposeExpressionWithDelimiter`

```

std::shared_ptr<BaseExpression> ComposeExpressionWithDelimiter(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
                     ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `ConjunctionExpression`

```
        if (expr_ptr->type() == ExpressionType::kConjunction) {
            const auto conjunction_expr_ptr = std::static_pointer_cast<ConjunctionExpr...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `ConjunctionType`

```
std::vector<std::shared_ptr<BaseExpression>> SplitExpressionByDelimiter(const std::shared_ptr<BaseExpression> &expression,
                           ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `case`

```
import :cast_expression;
import :case_expression;
import :function_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `case_expr`

```
import :cast_expression;
import :case_expression;
import :function_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `case_expression`

```
import :cast_expression;
import :case_expression;
import :function_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `case_when`

```
            }
            for (auto &case_when : case_expr->CaseExpr()) {
                visitor(case_when.when_expr_);
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `cast_expr`

```
import :between_expression;
import :cast_expression;
import :case_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `cast_expression`

```
import :between_expression;
import :cast_expression;
import :case_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `child`

```

    std::function<VisitControlType(std::shared_ptr<BaseExpression> & child)> func =
        [&](const std::shared_ptr<BaseExpression> &expr_ptr) -> V...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `conjunction_expr`

```
import :in_expression;
import :conjunction_expression;
import :expression_type;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `conjunction_expr_ptr`

```
        if (expr_ptr->type() == ExpressionType::kConjunction) {
            const auto conjunction_expr_ptr = std::static_pointer_cast<ConjunctionExpr...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `conjunction_expression`

```
import :in_expression;
import :conjunction_expression;
import :expression_type;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `conjunction_type`

```
            const auto conjunction_expr_ptr = std::static_pointer_cast<ConjunctionExpression>(expr_ptr);
            if (conjunction_expr_ptr->conjunc...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `const`

```

std::vector<std::shared_ptr<BaseExpression>> SplitExpressionByDelimiter(const std::shared_ptr<BaseExpression> &expression,
                          ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## D

### `default`

```
            break;
        default: {
            UnrecoverableError(fmt::format("Unsupported expression type: {}", expression->Name()));
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `delimiter`

```
std::vector<std::shared_ptr<BaseExpression>> SplitExpressionByDelimiter(const std::shared_ptr<BaseExpression> &expression,
                           ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## E

### `ElseExpr`

```
            }
            visitor(case_expr->ElseExpr());
            break;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `ExpressionType`

```
        [&](const std::shared_ptr<BaseExpression> &expr_ptr) -> VisitControlType {
        if (expr_ptr->type() == ExpressionType::kConjunction) {
   ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `emplace_back`

```
        }
        result.emplace_back(expr_ptr);
        return VisitControlType::kNotVisit;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `empty`

```

    while (!queue.empty()) {
        auto expr = queue.front();
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `expr_count`

```
                                                               ConjunctionType conjunction_type) {
    auto expr_count = expressions.size();
    if (e...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `expr_ptr`

```
    std::function<VisitControlType(std::shared_ptr<BaseExpression> & child)> func =
        [&](const std::shared_ptr<BaseExpression> &expr_ptr) -> Vi...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `expression`

```

module infinity_core:expression_transformer.impl;

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `expression_transformer`

```

module infinity_core:expression_transformer.impl;

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `expression_type`

```
import :conjunction_expression;
import :expression_type;
import :infinity_exception;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `expressions`

```

std::shared_ptr<BaseExpression> ComposeExpressionWithDelimiter(const std::vector<std::shared_ptr<BaseExpression>> &expressions,
                     ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## F

### `FunctionExpression`

```
        case ExpressionType::kFunction: {
            auto *function_expr = static_cast<FunctionExpression *>(expression.get());
            for (auto...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Unsupported expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Unsupported expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `front`

```
    while (!queue.empty()) {
        auto expr = queue.front();
        queue.pop();
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `func`

```
import :case_expression;
import :function_expression;
import :in_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `function`

```
import :case_expression;
import :function_expression;
import :in_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `function_expr`

```
import :case_expression;
import :function_expression;
import :in_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `function_expression`

```
import :case_expression;
import :function_expression;
import :in_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## G

### `get`

```
        case ExpressionType::kAggregate: {
            auto *agg_expr = static_cast<AggregateExpression *>(expression.get());
            for (auto &a...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## I

### `InExpression`

```
        case ExpressionType::kIn: {
            auto *function_expr = static_cast<InExpression *>(expression.get());
            visitor(function_expr...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `import`

```

import :expression_transformer;

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `in_expression`

```
import :function_expression;
import :in_expression;
import :conjunction_expression;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:expression_transformer.impl;

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:expression_transformer.impl;

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `infinity_exception`

```
import :expression_type;
import :infinity_exception;

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `left_operand`

```
            auto *function_expr = static_cast<InExpression *>(expression.get());
            visitor(function_expr->left_operand());

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## M

### `make_shared`

```
    for (size_t i = 1; i < expr_count; ++i) {
        result = std::make_shared<ConjunctionExpression>(conjunction_type, result, expressions[i]);
    ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## N

### `Name`

```
        default: {
            UnrecoverableError(fmt::format("Unsupported expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `nullptr`

```
    if (expr_count == 0) {
        return nullptr;
    }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `pop`

```
        auto expr = queue.front();
        queue.pop();

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `push`

```
    std::queue<std::shared_ptr<BaseExpression>> queue;
    queue.push(expression);

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## Q

### `queue`

```
                     const std::function<VisitControlType(std::shared_ptr<BaseExpression> &child)> &visitor) {
    std::queue<std::shared_ptr<BaseExpr...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `result`

```
                                                                        ConjunctionType delimiter) {
    std::vector<std::shared_ptr<BaseExpression>> ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `return`

```
            if (conjunction_expr_ptr->conjunction_type() == delimiter)
                return VisitControlType::kVisit;
        }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `SplitExpressionByDelimiter`

```

std::vector<std::shared_ptr<BaseExpression>> SplitExpressionByDelimiter(const std::shared_ptr<BaseExpression> &expression,
                          ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `shared_ptr`

```

std::vector<std::shared_ptr<BaseExpression>> SplitExpressionByDelimiter(const std::shared_ptr<BaseExpression> &expression,
                          ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `size`

```
                                                               ConjunctionType conjunction_type) {
    auto expr_count = expressions.size();
    if (e...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `size_t`

```
    std::shared_ptr<BaseExpression> result = expressions[0];
    for (size_t i = 1; i < expr_count; ++i) {
        result = std::make_shared<Conjuncti...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `static_cast`

```
        case ExpressionType::kAggregate: {
            auto *agg_expr = static_cast<AggregateExpression *>(expression.get());
            for (auto &a...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `static_pointer_cast`

```
        if (expr_ptr->type() == ExpressionType::kConjunction) {
            const auto conjunction_expr_ptr = std::static_pointer_cast<ConjunctionExpr...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `switch`

```
void VisitExpression(const std::shared_ptr<BaseExpression> &expression, const std::function<void(std::shared_ptr<BaseExpression> &child)> &visitor) {
...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `then_expr_`

```
                visitor(case_when.when_expr_);
                visitor(case_when.then_expr_);
            }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `type`

```
import :conjunction_expression;
import :expression_type;
import :infinity_exception;
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError(fmt::format("Unsupported expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError(fmt::format("Unsupported expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `VisitControlType`

```

    std::function<VisitControlType(std::shared_ptr<BaseExpression> & child)> func =
        [&](const std::shared_ptr<BaseExpression> &expr_ptr) -> V...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `VisitExpression`

```

    VisitExpression(expression, func);

```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `vector`

```

std::vector<std::shared_ptr<BaseExpression>> SplitExpressionByDelimiter(const std::shared_ptr<BaseExpression> &expression,
                          ...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `visitor`

```
void VisitExpression(const std::shared_ptr<BaseExpression> &expression,
                     const std::function<VisitControlType(std::shared_ptr<Base...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `void`

```

void VisitExpression(const std::shared_ptr<BaseExpression> &expression,
                     const std::function<VisitControlType(std::shared_ptr<Bas...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `when_expr_`

```
            for (auto &case_when : case_expr->CaseExpr()) {
                visitor(case_when.when_expr_);
                visitor(case_when.then_expr...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `while`

```

    while (!queue.empty()) {
        auto expr = queue.front();
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_transformer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
