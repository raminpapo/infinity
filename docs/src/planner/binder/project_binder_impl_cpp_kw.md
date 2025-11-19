# Keywords Index: project_binder_impl.cpp

**Source:** `src/planner/binder/project_binder_impl.cpp`
**Total Keywords:** 197

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `AVG`

```

        if (function_set_ptr->name() == std::string("AVG") && function_expression.arguments_->size() == 1 &&
            (*function_expression.argume...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `Aggregate`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kAggregate);
        return result;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `aggregate`

```
    }
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_ind...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `aggregate_expr`

```
        i64 aggregate_index = bind_context_ptr->aggregate_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &aggregate_expr = b...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `aggregate_exprs_`

```
        i64 aggregate_index = bind_context_ptr->aggregate_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &aggregate_expr = b...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `aggregate_index`

```
    // If the expr is coming from aggregate function list
    if (bind_context_ptr->aggregate_index_by_name_.contains(expr_name)) {
        i64 aggreg...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `aggregate_index_by_name_`

```
    // If the expr is coming from aggregate function list
    if (bind_context_ptr->aggregate_index_by_name_.contains(expr_name)) {
        i64 aggreg...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `aggregate_table_index_`

```
                                                                          bind_context_ptr->aggregate_table_name_,
                                   ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `aggregate_table_name_`

```
        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(aggregate_expr->Type(),
                                                    ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `another`

```
        if (this->binding_agg_func_) {
            UnrecoverableError(fmt::format("Aggregate function {} is called in another aggregate function.", fu...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `argument`

```
    func_expression.func_name_ = "/";
    func_expression.arguments_->clear();
    auto createFunctionWithColumnArg = [&column_names](const std::strin...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `arguments_`

```
    func_expression.func_name_ = "/";
    func_expression.arguments_->clear();
    auto createFunctionWithColumnArg = [&column_names](const std::strin...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `array_info`

```
import logical_type;
import array_info;
import data_type;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `auto`

```
    func_expression.arguments_->clear();
    auto createFunctionWithColumnArg = [&column_names](const std::string &func_name) {
        auto function_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `avg`

```

    // Covert avg function expr to (sum / count) function expr
    if (expr.type_ == ParsedExprType::kFunction) {
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `BindContext`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `BuildColExpr`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    auto b...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `BuildExpression`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `BuildFuncExpr`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    aut...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `BuildUnnestExpr`

```
        if (IsUnnestedFunction(function_expression.func_name_)) {
            return BuildUnnestExpr(function_expression, bind_context_ptr, depth, roo...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `base_expression`

```
import :project_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :function;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `bind_context_ptr`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `binding`

```
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_index_by_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `binding_agg_func_`

```
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_index_by_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `binding_context_id_`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
        return result;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `bound_column_expr`

```
std::shared_ptr<BaseExpression> ProjectBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    auto bo...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `bound_column_name_`

```
    auto bound_column_expr = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
    if (bound_column_expr.get() != nullptr && bound_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `bound_select_statement_`

```

    bound_select_statement_->unnest_expressions_.push_back(col_expr);

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `ColumnExpr`

```
        function_expression->arguments_ = new std::vector<ParsedExpr *>();
        auto column_expr = std::make_unique<ColumnExpr>();
        column_e...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `ColumnExpression`

```

        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                       ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `ConvertAvgToSumDivideCount`

```

void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `Covert`

```

    // Covert avg function expr to (sum / count) function expr
    if (expr.type_ == ParsedExprType::kFunction) {
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `called`

```
        if (this->binding_agg_func_) {
            UnrecoverableError(fmt::format("Aggregate function {} is called in another aggregate function.", fu...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `clear`

```
    func_expression.func_name_ = "/";
    func_expression.arguments_->clear();
    auto createFunctionWithColumnArg = [&column_names](const std::strin...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `col_expr`

```
std::shared_ptr<BaseExpression> ProjectBinder::BuildUnnestExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    au...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `column_expr`

```
import :function_set;
import :column_expression;
import :unnest_expression;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `column_expr_ptr`

```

        std::shared_ptr<ColumnExpression> column_expr_ptr = ColumnExpression::Make(func_expr_ptr->Type(),
                                           ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `column_expression`

```
import :function_set;
import :column_expression;
import :unnest_expression;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `column_names`

```

void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `coming`

```
    }
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_ind...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `const`

```

void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `contains`

```
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_index_by_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `count`

```
    func_expression.arguments_->push_back(createFunctionWithColumnArg("sum"));
    func_expression.arguments_->push_back(createFunctionWithColumnArg("...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## D

### `data_type`

```
import array_info;
import data_type;
import function_expr;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `delete`

```
            std::vector<std::string> column_names(std::move(column_expr->names_));
            delete column_expr;
            ConvertAvgToSumDivideCo...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `depth`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## E

### `ExprSourceType`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
        return result;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `ExpressionBinder`

```
        if (special_function.has_value()) {
            return ExpressionBinder::BuildExpression(expr, bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `else`

```
            UnrecoverableError(fmt::format("Aggregate function {} is called in another aggregate function.", function_set_ptr->name()));
        } els...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `emplace_back`

```
        i64 aggregate_index = bind_context_ptr->aggregate_exprs_.size();
        bind_context_ptr->aggregate_exprs_.emplace_back(func_expr_ptr);
     ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `empty`

```
    auto bound_column_expr = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
    if (bound_column_expr.get() != nullptr && bound_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `expr_name`

```
std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std:...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## F

### `FunctionExpr`

```

void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `FunctionSet`

```
        }
        auto function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), function_expression);

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `FunctionType`

```
    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `false`

```
        column_expr_ptr->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kAggregate);
        this->binding_a...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `fmt`

```
        if (this->binding_agg_func_) {
            UnrecoverableError(fmt::format("Aggregate function {} is called in another aggregate function.", fu...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `format`

```
        if (this->binding_agg_func_) {
            UnrecoverableError(fmt::format("Aggregate function {} is called in another aggregate function.", fu...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `from`

```
    }
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_ind...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `func_expr_ptr`

```
    }
    auto func_expr_ptr = ExpressionBinder::BuildFuncExpr(expr, bind_context_ptr, depth, root);

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `func_expression`

```

void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `func_name`

```
void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
 ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `func_name_`

```
void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
 ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `function`

```
import :bind_context;
import :function;
import :function_set;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `function_expr`

```
import data_type;
import function_expr;
import parsed_expr;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `function_expression`

```
    auto createFunctionWithColumnArg = [&column_names](const std::string &func_name) {
        auto function_expression = std::make_unique<FunctionExp...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `function_set`

```
import :function;
import :function_set;
import :column_expression;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `function_set_ptr`

```
        }
        auto function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), function_expression);

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## G

### `GetFunctionSet`

```
        }
        auto function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), function_expression);

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `GetName`

```
std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std:...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `get`

```
    auto bound_column_expr = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
    if (bound_column_expr.get() != nullptr && bound_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `group`

```
    }
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_ind...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `group_by_table_index_`

```
                                                                          bind_context_ptr->group_by_table_name_,
                                    ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `group_by_table_name_`

```
        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                        ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `group_expr`

```
        i64 groupby_index = bind_context_ptr->group_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &group_expr = bind_contex...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `group_exprs_`

```
        i64 groupby_index = bind_context_ptr->group_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &group_expr = bind_contex...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `group_index_by_name_`

```
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_index_by_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `groupby_index`

```
    if (!this->binding_agg_func_ && bind_context_ptr->group_index_by_name_.contains(expr_name)) {
        i64 groupby_index = bind_context_ptr->group_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## H

### `HasAlias`

```

    if (expr.HasAlias()) {
        expr_name = expr.ToString();
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `has_value`

```
        auto special_function = TryBuildSpecialFuncExpr(function_expression, bind_context_ptr, depth);
        if (special_function.has_value()) {
   ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `IsUnnestedFunction`

```
        auto &function_expression = (FunctionExpr &)expr;
        if (IsUnnestedFunction(function_expression.func_name_)) {
            return BuildUn...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `import`

```

import :project_binder;
import :base_expression;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:project_binder.impl;

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:project_binder.impl;

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :unnest_expression;
import :infinity_exception;
import :status;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `isn`

```
    }
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_ind...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `list`

```
    }
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_ind...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `lists`

```
    }
    // If the expr isn't from aggregate function and coming from group by lists.
    if (!this->binding_agg_func_ && bind_context_ptr->group_ind...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import array_info;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## M

### `Make`

```

        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                       ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `make_unique`

```
    auto createFunctionWithColumnArg = [&column_names](const std::string &func_name) {
        auto function_expression = std::make_unique<FunctionExp...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `module`

```

module infinity_core:project_binder.impl;

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `move`

```
            auto column_expr = (ColumnExpr *)(*function_expression.arguments_)[0];
            std::vector<std::string> column_names(std::move(column_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## N

### `Name`

```
std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std:...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `Not`

```
    if (bound_column_expr.get() != nullptr && bound_column_name_.empty() && !binding_agg_func_) {
        // Not binding Aggregate function argument.
...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `name`

```

namespace {

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `names_`

```
        auto column_expr = std::make_unique<ColumnExpr>();
        column_expr->names_.push_back(column_names[0]);
        function_expression->argume...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `namespace`

```

namespace {

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `new`

```
import :status;
import :new_catalog;
import :query_context;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :query_context;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `nullptr`

```
    auto bound_column_expr = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
    if (bound_column_expr.get() != nullptr && bound_...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## P

### `ParsedExpr`

```
        function_expression->func_name_ = func_name;
        function_expression->arguments_ = new std::vector<ParsedExpr *>();
        auto column_ex...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `ParsedExprType`

```
    // Covert avg function expr to (sum / count) function expr
    if (expr.type_ == ParsedExprType::kFunction) {
        auto &function_expression = ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `ProjectBinder`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `parsed_expr`

```
import function_expr;
import parsed_expr;
import column_expr;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `project_binder`

```

module infinity_core:project_binder.impl;

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `push_back`

```
        auto column_expr = std::make_unique<ColumnExpr>();
        column_expr->names_.push_back(column_names[0]);
        function_expression->argume...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## Q

### `query_context`

```
import :new_catalog;
import :query_context;

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `query_context_`

```
        }
        auto function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), function_expression);

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## R

### `release`

```
        column_expr->names_.push_back(column_names[0]);
        function_expression->arguments_->push_back(column_expr.release());
        return func...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `result`

```

        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                       ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `return`

```
        function_expression->arguments_->push_back(column_expr.release());
        return function_expression.release();
    };
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `root`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `SourcePosition`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
        return result;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> ProjectBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `size`

```

        if (function_set_ptr->name() == std::string("AVG") && function_expression.arguments_->size() == 1 &&
            (*function_expression.argume...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `source_position_`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
        return result;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `special_function`

```
        }
        auto special_function = TryBuildSpecialFuncExpr(function_expression, bind_context_ptr, depth);
        if (special_function.has_valu...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :new_catalog;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `storage`

```
        }
        auto function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), function_expression);

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `string`

```

void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `sum`

```
    };
    func_expression.arguments_->push_back(createFunctionWithColumnArg("sum"));
    func_expression.arguments_->push_back(createFunctionWithColu...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## T

### `ToString`

```
    if (expr.HasAlias()) {
        expr_name = expr.ToString();
        if (bind_context_ptr->aggregate_index_by_name_.contains(expr_name)) {
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `TryBuildSpecialFuncExpr`

```
        }
        auto special_function = TryBuildSpecialFuncExpr(function_expression, bind_context_ptr, depth);
        if (special_function.has_valu...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `Type`

```
    // Covert avg function expr to (sum / count) function expr
    if (expr.type_ == ParsedExprType::kFunction) {
        auto &function_expression = ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `true`

```
        } else {
            this->binding_agg_func_ = true;
        }
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `type_`

```
    // Covert avg function expr to (sum / count) function expr
    if (expr.type_ == ParsedExprType::kFunction) {
        auto &function_expression = ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (this->binding_agg_func_) {
            UnrecoverableError(fmt::format("Aggregate function {} is called in another aggregate function.", fu...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `unnest_expression`

```
import :column_expression;
import :unnest_expression;
import :infinity_exception;
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `unnest_expressions_`

```

    bound_select_statement_->unnest_expressions_.push_back(col_expr);

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `value`

```
        auto special_function = TryBuildSpecialFuncExpr(function_expression, bind_context_ptr, depth);
        if (special_function.has_value()) {
   ...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `vector`

```

void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `void`

```

void ConvertAvgToSumDivideCount(FunctionExpr &func_expression, const std::vector<std::string> &column_names) {
    func_expression.func_name_ = "/";
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](project_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
