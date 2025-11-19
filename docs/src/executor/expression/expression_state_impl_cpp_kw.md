# Keywords Index: expression_state_impl.cpp

**Source:** `src/executor/expression/expression_state_impl.cpp`
**Total Keywords:** 183

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `AddChild`

```
    result->agg_flag_ = agg_flag;
    result->AddChild(agg_expr->arguments()[0]);

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Aggregate`

```
    switch (expression->type()) {
        case ExpressionType::kAggregate:
            return CreateState(static_pointer_cast<AggregateExpression>(exp...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `AggregateExpression`

```
        case ExpressionType::kAggregate:
            return CreateState(static_pointer_cast<AggregateExpression>(expression), agg_state, AggregateFlag...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `AggregateFlag`

```
        case ExpressionType::kAggregate:
            return CreateState(static_pointer_cast<AggregateExpression>(expression), agg_state, AggregateFlag...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `AppendToChunk`

```
    result->column_vector_->Initialize(ColumnVectorType::kConstant, DEFAULT_VECTOR_SIZE);
    value_expr->AppendToChunk(result->column_vector_);

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `agg_expr`

```
std::shared_ptr<ExpressionState>
ExpressionState::CreateState(const std::shared_ptr<AggregateExpression> &agg_expr, char *agg_state, const AggregateFl...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `agg_flag`

```
std::shared_ptr<ExpressionState>
ExpressionState::CreateState(const std::shared_ptr<AggregateExpression> &agg_expr, char *agg_state, const AggregateFl...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `agg_flag_`

```
    result->agg_state_ = agg_state;
    result->agg_flag_ = agg_flag;
    result->AddChild(agg_expr->arguments()[0]);
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `agg_state`

```

std::shared_ptr<ExpressionState> ExpressionState::CreateState(const std::shared_ptr<BaseExpression> &expression, char *agg_state) {

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `agg_state_`

```
    std::shared_ptr<ExpressionState> result = std::make_shared<ExpressionState>();
    result->agg_state_ = agg_state;
    result->agg_flag_ = agg_fla...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `aggregate_expression`

```
import :expression_type;
import :aggregate_expression;
import :base_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `arg`

```
ExpressionState::CreateState(const std::shared_ptr<AggregateExpression> &agg_expr, char *agg_state, const AggregateFlag agg_flag) {
    if (agg_expr->...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `arguments`

```
ExpressionState::CreateState(const std::shared_ptr<AggregateExpression> &agg_expr, char *agg_state, const AggregateFlag agg_flag) {
    if (agg_expr->...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `auto`

```
    std::vector<CaseCheck> &case_checks = case_expr->CaseExpr();
    for (auto &case_check : case_checks) {
        result->AddChild(case_check.when_e...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<ExpressionState> ExpressionState::CreateState(const std::shared_ptr<BaseExpression> &expression, char *agg_state) {

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `base_expression`

```
import :aggregate_expression;
import :base_expression;
import :case_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `bool`

```

    bool result_is_constant = true;
    for (auto &child_state : result->Children()) {
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `break`

```
            result_column_vector_type = ColumnVectorType::kFlat;
            break;
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `CaseCheck`

```

    std::vector<CaseCheck> &case_checks = case_expr->CaseExpr();
    for (auto &case_check : case_checks) {
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `CaseExpr`

```
        case ExpressionType::kCase:
            return CreateState(static_pointer_cast<CaseExpression>(expression));
        case ExpressionType::kFun...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `CaseExpression`

```
        case ExpressionType::kCase:
            return CreateState(static_pointer_cast<CaseExpression>(expression));
        case ExpressionType::kFun...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `CastExpression`

```
        case ExpressionType::kCast:
            return CreateState(static_pointer_cast<CastExpression>(expression));
        case ExpressionType::kCas...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Children`

```
    ColumnVectorType result_column_vector_type = ColumnVectorType::kConstant;
    for (size_t idx = 0; idx < result->Children().size(); ++idx) {
     ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `ColumnVector`

```
    // Aggregate function will only have one output value.
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg_...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `ColumnVectorType`

```
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg_expr->Type()));
    result->column_vector_->Initialize(Colu...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `CreateState`

```

std::shared_ptr<ExpressionState> ExpressionState::CreateState(const std::shared_ptr<BaseExpression> &expression, char *agg_state) {

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `case`

```
import :base_expression;
import :case_expression;
import :cast_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `case_check`

```

    std::vector<CaseCheck> &case_checks = case_expr->CaseExpr();
    for (auto &case_check : case_checks) {
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `case_checks`

```

    std::vector<CaseCheck> &case_checks = case_expr->CaseExpr();
    for (auto &case_check : case_checks) {
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `case_expr`

```
import :base_expression;
import :case_expression;
import :cast_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `case_expression`

```
import :base_expression;
import :case_expression;
import :cast_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `cast_expr`

```
import :case_expression;
import :cast_expression;
import :column_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `cast_expression`

```
import :case_expression;
import :cast_expression;
import :column_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `char`

```

std::shared_ptr<ExpressionState> ExpressionState::CreateState(const std::shared_ptr<BaseExpression> &expression, char *agg_state) {

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `child_state`

```
    bool result_is_constant = true;
    for (auto &child_state : result->Children()) {
        if (auto &column_ptr = child_state->OutputColumnVector(...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `children_`

```

void ExpressionState::AddChild(const std::shared_ptr<BaseExpression> &expression) { children_.emplace_back(CreateState(expression)); }

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `column_expression`

```
import :cast_expression;
import :column_expression;
import :function_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `column_ptr`

```
    for (auto &child_state : result->Children()) {
        if (auto &column_ptr = child_state->OutputColumnVector(); !column_ptr || column_ptr->vector...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import :expression_type;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `column_vector_`

```
    // Aggregate function will only have one output value.
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg_...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<ExpressionState> ExpressionState::CreateState(const std::shared_ptr<BaseExpression> &expression, char *agg_state) {

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg_expr->Type()));
    result->column_vector_->Initialize(Colu...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `DataType`

```
    // Aggregate function will only have one output value.
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg_...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `default`

```
import :status;
import :default_values;
import :logger;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :logger;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## E

### `ElseExpr`

```
    }
    result->AddChild(case_expr->ElseExpr());

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `ExpressionState`

```

std::shared_ptr<ExpressionState> ExpressionState::CreateState(const std::shared_ptr<BaseExpression> &expression, char *agg_state) {

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `ExpressionType`

```
    switch (expression->type()) {
        case ExpressionType::kAggregate:
            return CreateState(static_pointer_cast<AggregateExpression>(exp...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `else`

```
        result->column_vector_->Initialize(ColumnVectorType::kConstant, DEFAULT_VECTOR_SIZE);
    } else {
        result->column_vector_->Initialize(...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `emplace_back`

```

void ExpressionState::AddChild(const std::shared_ptr<BaseExpression> &expression) { children_.emplace_back(CreateState(expression)); }

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `expression`

```

module infinity_core:expression_state.impl;

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `expression_state`

```

module infinity_core:expression_state.impl;

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `expression_type`

```
import :column_vector;
import :expression_type;
import :aggregate_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## F

### `FilterFulltextExpression`

```
        case ExpressionType::kFilterFullText: {
            return CreateState(static_pointer_cast<FilterFulltextExpression>(expression));
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `FunctionArgsError`

```
    if (agg_expr->arguments().size() != 1) {
        Status status = Status::FunctionArgsError(agg_expr->ToString());
        RecoverableError(status)...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `FunctionExpression`

```
        case ExpressionType::kFunction:
            return CreateState(static_pointer_cast<FunctionExpression>(expression));
        case ExpressionTy...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `false`

```
        if (auto &column_ptr = child_state->OutputColumnVector(); !column_ptr || column_ptr->vector_type() != ColumnVectorType::kConstant) {
         ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `filter_fulltext_expr`

```
import :value_expression;
import :filter_fulltext_expression;
import :status;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `filter_fulltext_expression`

```
import :value_expression;
import :filter_fulltext_expression;
import :status;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `function`

```
import :column_expression;
import :function_expression;
import :in_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `function_expr`

```
import :column_expression;
import :function_expression;
import :in_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `function_expr_data_type`

```
    std::shared_ptr<ExpressionState> result = std::make_shared<ExpressionState>();
    std::shared_ptr<DataType> function_expr_data_type = std::make_s...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `function_expression`

```
import :column_expression;
import :function_expression;
import :in_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## H

### `have`

```

    // Aggregate function will only have one output value.
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## I

### `InExpression`

```
        case ExpressionType::kIn:
            return CreateState(static_pointer_cast<InExpression>(expression));
        case ExpressionType::kFilterF...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Init`

```
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg_expr->Type()));
    result->column_vector_->Initialize(Colu...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Initialize`

```
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg_expr->Type()));
    result->column_vector_->Initialize(Colu...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `idx`

```
    ColumnVectorType result_column_vector_type = ColumnVectorType::kConstant;
    for (size_t idx = 0; idx < result->Children().size(); ++idx) {
     ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `import`

```

import :expression_state;
import :infinity_exception;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `in_expr`

```
import :function_expression;
import :in_expression;
import :reference_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `in_expr_data_type`

```
    std::shared_ptr<ExpressionState> result = std::make_shared<ExpressionState>();
    std::shared_ptr<DataType> in_expr_data_type = std::make_shared<...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `in_expression`

```
import :function_expression;
import :in_expression;
import :reference_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:expression_state.impl;

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:expression_state.impl;

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `infinity_exception`

```
import :expression_state;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `KNN`

```
        case ExpressionType::kKnn: {
            UnrecoverableError("Unexpected expression type: KNN");
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `left_operand`

```

    result->AddChild(in_expr->left_operand());

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `logger`

```
import :default_values;
import :logger;

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## M

### `make_shared`

```

    std::shared_ptr<ExpressionState> result = std::make_shared<ExpressionState>();
    result->agg_state_ = agg_state;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `module`

```

module infinity_core:expression_state.impl;

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## N

### `Name`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `nullptr`

```
    }
    return nullptr;
}
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## O

### `OutputColumnVector`

```
    for (size_t idx = 0; idx < result->Children().size(); ++idx) {
        if (result->Children()[idx]->OutputColumnVector()->vector_type() != ColumnV...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `one`

```

    // Aggregate function will only have one output value.
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `only`

```

    // Aggregate function will only have one output value.
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `output`

```

    // Aggregate function will only have one output value.
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `output_data_block_`

```
    result->column_vector_->Initialize(ColumnVectorType::kFlat, DEFAULT_VECTOR_SIZE);
    //    result->output_data_block_.Init({agg_expr->Type()});
 ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::FunctionArgsError(agg_expr->ToString());
        RecoverableError(status);
    }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `ReferenceExpression`

```
        case ExpressionType::kReference:
            return CreateState(static_pointer_cast<ReferenceExpression>(expression));
        case Expression...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `reference_expression`

```
import :in_expression;
import :reference_expression;
import :value_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `result`

```

    std::shared_ptr<ExpressionState> result = std::make_shared<ExpressionState>();
    result->agg_state_ = agg_state;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `result_column_vector_type`

```

    ColumnVectorType result_column_vector_type = ColumnVectorType::kConstant;
    for (size_t idx = 0; idx < result->Children().size(); ++idx) {
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `result_is_constant`

```

    bool result_is_constant = true;
    for (auto &child_state : result->Children()) {
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `return`

```
        case ExpressionType::kAggregate:
            return CreateState(static_pointer_cast<AggregateExpression>(expression), agg_state, AggregateFlag...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Status`

```
    if (agg_expr->arguments().size() != 1) {
        Status status = Status::FunctionArgsError(agg_expr->ToString());
        RecoverableError(status)...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<ExpressionState> ExpressionState::CreateState(const std::shared_ptr<BaseExpression> &expression, char *agg_state) {

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `size`

```
ExpressionState::CreateState(const std::shared_ptr<AggregateExpression> &agg_expr, char *agg_state, const AggregateFlag agg_flag) {
    if (agg_expr->...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `size_t`

```
    ColumnVectorType result_column_vector_type = ColumnVectorType::kConstant;
    for (size_t idx = 0; idx < result->Children().size(); ++idx) {
     ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `static_pointer_cast`

```
        case ExpressionType::kAggregate:
            return CreateState(static_pointer_cast<AggregateExpression>(expression), agg_state, AggregateFlag...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `status`

```
import :filter_fulltext_expression;
import :status;
import :default_values;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `switch`

```

    switch (expression->type()) {
        case ExpressionType::kAggregate:
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## T

### `ToString`

```
    if (agg_expr->arguments().size() != 1) {
        Status status = Status::FunctionArgsError(agg_expr->ToString());
        RecoverableError(status)...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Type`

```
    switch (expression->type()) {
        case ExpressionType::kAggregate:
            return CreateState(static_pointer_cast<AggregateExpression>(exp...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `then_expr_`

```
        result->AddChild(case_check.when_expr_);
        result->AddChild(case_check.then_expr_);
    }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `true`

```

    bool result_is_constant = true;
    for (auto &child_state : result->Children()) {
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `type`

```
import :column_vector;
import :expression_type;
import :aggregate_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## U

### `Unexpected`

```
        case ExpressionType::kKnn: {
            UnrecoverableError("Unexpected expression type: KNN");
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Unknown`

```
        default: {
            UnrecoverableError(fmt::format("Unknown expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case ExpressionType::kKnn: {
            UnrecoverableError("Unexpected expression type: KNN");
        }
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## V

### `ValueExpression`

```
        case ExpressionType::kValue:
            return CreateState(static_pointer_cast<ValueExpression>(expression));
        case ExpressionType::kR...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `value`

```
import :reference_expression;
import :value_expression;
import :filter_fulltext_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `value_data_type`

```
    std::shared_ptr<ExpressionState> result = std::make_shared<ExpressionState>();
    std::shared_ptr<DataType> value_data_type = std::make_shared<Da...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `value_expr`

```
import :reference_expression;
import :value_expression;
import :filter_fulltext_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `value_expression`

```
import :reference_expression;
import :value_expression;
import :filter_fulltext_expression;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `vector`

```
import :infinity_exception;
import :column_vector;
import :expression_type;
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `vector_type`

```

    ColumnVectorType result_column_vector_type = ColumnVectorType::kConstant;
    for (size_t idx = 0; idx < result->Children().size(); ++idx) {
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `void`

```

void ExpressionState::AddChild(const std::shared_ptr<BaseExpression> &expression) { children_.emplace_back(CreateState(expression)); }

```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `when_expr_`

```
    for (auto &case_check : case_checks) {
        result->AddChild(case_check.when_expr_);
        result->AddChild(case_check.then_expr_);
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `will`

```

    // Aggregate function will only have one output value.
    result->column_vector_ = std::make_shared<ColumnVector>(std::make_shared<DataType>(agg...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_state_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
