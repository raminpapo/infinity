# Keywords Index: group_binder_impl.cpp

**Source:** `src/planner/binder/group_binder_impl.cpp`
**Total Keywords:** 213

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Add`

```

        // Add the group by expression into bind context
        bind_context_ptr->group_exprs_.emplace_back(result);
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `alias`

```
import :function_set;
import :bind_alias_proxy;
import :new_catalog;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `anyway`

```

    // Bind it anyway.
    std::shared_ptr<BaseExpression> result = this->Bind(expr, bind_context_ptr, 0, false);
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `auto`

```
            case ParsedExprType::kConstant: {
                auto &const_expr = (ConstantExpr &)expr;
                if (const_expr.literal_type_ ==...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Bind`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BindAlias`

```
    // Check if the column is using an alias from select list.
    auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, depth, ro...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BindColumnReference`

```
                // For example: select a as x from t1 group by x;
                result = BindColumnReference((ColumnExpr &)expr, bind_context_ptr);
...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BindConstantExpression`

```
                    // For example: select a, sum(a) from t1 group by 1; # group by a
                    result = BindConstantExpression(const_expr, ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BindContext`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BuildColExpr`

```

    std::shared_ptr<BaseExpression> result = ExpressionBinder::BuildColExpr(col_expr, bind_context_ptr, 0, false);
    return result;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BuildExpression`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BuildFuncExpr`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BuildKnnExpr`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    RecoverableError(Status::SyntaxError("KNN ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `BuildSubquery`

```

std::shared_ptr<SubqueryExpression> GroupBinder::BuildSubquery(const SubqueryExpr &, BindContext *, SubqueryType, i64, bool) {
    RecoverableError(S...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `base`

```
import :group_binder;
import :base_expression;
import :subquery_expression;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `base_expression`

```
import :group_binder;
import :base_expression;
import :subquery_expression;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `bind`

```

module infinity_core:group_binder.impl;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `bind_alias_proxy`

```
import :function_set;
import :bind_alias_proxy;
import :new_catalog;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `bind_alias_proxy_`

```
    // Check if the column is using an alias from select list.
    auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, depth, ro...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `bind_context`

```
import :subquery_expression;
import :bind_context;
import :function;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `bind_context_ptr`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `binder`

```

module infinity_core:group_binder.impl;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `break`

```
                }
                break;
            }
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Check`

```
    // TODO: refactor:
    // - Check if the column is from base table.
    // - Check if the column is from an alias of select list expression.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `CheckFuncType`

```

void GroupBinder::CheckFuncType(FunctionType func_type) const {
    if (func_type != FunctionType::kScalar) {
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `ColumnExpr`

```
                // For example: select a as x from t1 group by x;
                result = BindColumnReference((ColumnExpr &)expr, bind_context_ptr);
...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `ConstantExpr`

```
            case ParsedExprType::kConstant: {
                auto &const_expr = (ConstantExpr &)expr;
                if (const_expr.literal_type_ ==...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `case`

```
        switch (expr.type_) {
            case ParsedExprType::kConstant: {
                auto &const_expr = (ConstantExpr &)expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `clause`

```
    if (select_idx > static_cast<i64>(expr_array.size()) or select_idx < 1) {
        RecoverableError(Status::SyntaxError(fmt::format("GROUP BY claus...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `col_expr`

```

    auto &col_expr = static_cast<ColumnExpr &>(*expr_array[select_idx]);

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `column`

```
import constant_expr;
import column_expr;
import function_expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `column_expr`

```
import constant_expr;
import column_expr;
import function_expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `column_name`

```
    // Either the expr is a column or a alias
    std::string column_name = expr.GetName();

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `const`

```
import parsed_expr;
import constant_expr;
import column_expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `const_expr`

```
            case ParsedExprType::kConstant: {
                auto &const_expr = (ConstantExpr &)expr;
                if (const_expr.literal_type_ ==...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `constant`

```
import parsed_expr;
import constant_expr;
import column_expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `constant_expr`

```
import parsed_expr;
import constant_expr;
import column_expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `contains`

```

        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            RecoverableError(Status::SyntaxError(fmt::format("Duplicated gr...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `context`

```
import :subquery_expression;
import :bind_context;
import :function;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## D

### `Duplicated`

```
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            RecoverableError(Status::SyntaxError(fmt::format("Duplicated gro...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                LOG_TRACE("Go to bind non-constant and column expression in group binder");
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `depth`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## E

### `Either`

```

    // Either the expr is a column or a alias
    std::string column_name = expr.GetName();
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `ExpressionBinder`

```
        // Group by expr isn't constant int or column expression same as select list.
        result = ExpressionBinder::BuildExpression(expr, bind_co...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `emplace_back`

```
        // Add the group by expression into bind context
        bind_context_ptr->group_exprs_.emplace_back(result);
        bind_context_ptr->group_...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `example`

```
                    // Group by the expression of the given index in select list;
                    // For example: select a, sum(a) from t1 group b...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `expr_array`

```

    std::vector<ParsedExpr *> &expr_array = bind_context_ptr->select_expression_;
    if (select_idx > static_cast<i64>(expr_array.size()) or select_...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `expr_name`

```
    if (root) {
        std::string expr_name = expr.GetName();

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `expression`

```
import :group_binder;
import :base_expression;
import :subquery_expression;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `expression_binder`

```
import :function;
import :expression_binder;
import :status;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## F

### `For`

```
                    // Group by the expression of the given index in select list;
                    // For example: select a, sum(a) from t1 group b...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `FunctionExpr`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `FunctionSet`

```
std::shared_ptr<BaseExpression> GroupBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `FunctionType`

```
    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set_...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `false`

```
    // Bind it anyway.
    std::shared_ptr<BaseExpression> result = this->Bind(expr, bind_context_ptr, 0, false);
    return result;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `fmt`

```
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            RecoverableError(Status::SyntaxError(fmt::format("Duplicated gro...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `format`

```
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            RecoverableError(Status::SyntaxError(fmt::format("Duplicated gro...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `from`

```
                    // Group by the expression of the given index in select list;
                    // For example: select a, sum(a) from t1 group b...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `func_type`

```

void GroupBinder::CheckFuncType(FunctionType func_type) const {
    if (func_type != FunctionType::kScalar) {
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `function`

```
import :bind_context;
import :function;
import :expression_binder;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `function_expr`

```
import column_expr;
import function_expr;
import subquery_expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `function_set`

```
import :infinity_exception;
import :function_set;
import :bind_alias_proxy;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `function_set_ptr`

```
std::shared_ptr<BaseExpression> GroupBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## G

### `GROUP`

```
    if (select_idx > static_cast<i64>(expr_array.size()) or select_idx < 1) {
        RecoverableError(Status::SyntaxError(fmt::format("GROUP BY claus...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `GetFunctionSet`

```
std::shared_ptr<BaseExpression> GroupBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `GetName`

```
    if (root) {
        std::string expr_name = expr.GetName();

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Group`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `GroupBinder`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `get`

```

    if (result.get() == nullptr) {
        // Group by expr isn't constant int or column expression same as select list.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `given`

```
                if (const_expr.literal_type_ == LiteralType::kInteger) {
                    // Group by the expression of the given index in select l...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `group`

```

module infinity_core:group_binder.impl;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `group_binder`

```

module infinity_core:group_binder.impl;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `group_by_expr_index`

```
        bind_context_ptr->group_exprs_.emplace_back(result);
        bind_context_ptr->group_index_by_name_[expr_name] = this->group_by_expr_index;
  ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `group_exprs_`

```
        // Add the group by expression into bind context
        bind_context_ptr->group_exprs_.emplace_back(result);
        bind_context_ptr->group_...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `group_index_by_name_`

```

        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            RecoverableError(Status::SyntaxError(fmt::format("Duplicated gr...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `import`

```

import :group_binder;
import :base_expression;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `index`

```
                if (const_expr.literal_type_ == LiteralType::kInteger) {
                    // Group by the expression of the given index in select l...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:group_binder.impl;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:group_binder.impl;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :function_set;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `int`

```
    if (result.get() == nullptr) {
        // Group by expr isn't constant int or column expression same as select list.
        result = ExpressionBi...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `integer`

```
    if (expr.literal_type_ != LiteralType::kInteger) {
        UnrecoverableError("Not an integer.");
    }
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `integer_value_`

```
    }
    i64 select_idx = expr.integer_value_;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `into`

```

        // Add the group by expression into bind context
        bind_context_ptr->group_exprs_.emplace_back(result);
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `is`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `isn`

```
    if (result.get() == nullptr) {
        // Group by expr isn't constant int or column expression same as select list.
        result = ExpressionBi...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `item`

```
    if (bind_context_ptr->select_alias2index_.contains(column_name)) {
        // Save this item is from group by output
        i64 select_expr_index...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `KNN`

```
std::shared_ptr<BaseExpression> GroupBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    RecoverableError(Status::SyntaxError("KNN e...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `KnnExpr`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    RecoverableError(Status::SyntaxError("KNN ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `knn_expr`

```
import subquery_expr;
import knn_expr;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `LOG_TRACE`

```
            default: {
                LOG_TRACE("Go to bind non-constant and column expression in group binder");
                break;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `LiteralType`

```
                auto &const_expr = (ConstantExpr &)expr;
                if (const_expr.literal_type_ == LiteralType::kInteger) {
                    ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `list`

```
                if (const_expr.literal_type_ == LiteralType::kInteger) {
                    // Group by the expression of the given index in select l...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `literal_type_`

```
                auto &const_expr = (ConstantExpr &)expr;
                if (const_expr.literal_type_ == LiteralType::kInteger) {
                    ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `module`

```

module infinity_core:group_binder.impl;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## N

### `Not`

```
    if (expr.literal_type_ != LiteralType::kInteger) {
        UnrecoverableError("Not an integer.");
    }
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `new_catalog`

```
import :bind_alias_proxy;
import :new_catalog;
import :query_context;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `non`

```
            default: {
                LOG_TRACE("Go to bind non-constant and column expression in group binder");
                break;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `nullptr`

```
std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## O

### `Only`

```
    if (function_set_ptr->type_ != FunctionType::kScalar) {
        RecoverableError(Status::SyntaxError("Only scalar function is supported in group b...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `out`

```
    // - Check if the column is from an alias of select list expression.
    // - Check if the column is from outer queries.

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `outer`

```
    // - Check if the column is from an alias of select list expression.
    // - Check if the column is from outer queries.

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `output`

```
    if (bind_context_ptr->select_alias2index_.contains(column_name)) {
        // Save this item is from group by output
        i64 select_expr_index...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## P

### `ParsedExpr`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `ParsedExprType`

```
        switch (expr.type_) {
            case ParsedExprType::kConstant: {
                auto &const_expr = (ConstantExpr &)expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;
import constant_expr;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## Q

### `queries`

```
    // - Check if the column is from an alias of select list expression.
    // - Check if the column is from outer queries.

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `query_context`

```
import :new_catalog;
import :query_context;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `query_context_`

```
std::shared_ptr<BaseExpression> GroupBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            RecoverableError(Status::SyntaxError(fmt::format("Duplicated gro...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `range`

```
    if (select_idx > static_cast<i64>(expr_array.size()) or select_idx < 1) {
        RecoverableError(Status::SyntaxError(fmt::format("GROUP BY claus...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `refactor`

```
std::shared_ptr<BaseExpression> GroupBinder::BindColumnReference(const ColumnExpr &expr, BindContext *bind_context_ptr) {
    // TODO: refactor:
    /...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `return`

```

    return result;
}
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `root`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## S

### `Save`

```
    if (bind_context_ptr->select_alias2index_.contains(column_name)) {
        // Save this item is from group by output
        i64 select_expr_index...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Status`

```
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            RecoverableError(Status::SyntaxError(fmt::format("Duplicated gro...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `Subquery`

```

std::shared_ptr<SubqueryExpression> GroupBinder::BuildSubquery(const SubqueryExpr &, BindContext *, SubqueryType, i64, bool) {
    RecoverableError(S...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `SubqueryExpr`

```

std::shared_ptr<SubqueryExpression> GroupBinder::BuildSubquery(const SubqueryExpr &, BindContext *, SubqueryType, i64, bool) {
    RecoverableError(S...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `SubqueryExpression`

```

std::shared_ptr<SubqueryExpression> GroupBinder::BuildSubquery(const SubqueryExpr &, BindContext *, SubqueryType, i64, bool) {
    RecoverableError(S...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `SubqueryType`

```

std::shared_ptr<SubqueryExpression> GroupBinder::BuildSubquery(const SubqueryExpr &, BindContext *, SubqueryType, i64, bool) {
    RecoverableError(S...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `SyntaxError`

```
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            RecoverableError(Status::SyntaxError(fmt::format("Duplicated gro...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `same`

```
    if (result.get() == nullptr) {
        // Group by expr isn't constant int or column expression same as select list.
        result = ExpressionBi...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `scalar`

```
    if (function_set_ptr->type_ != FunctionType::kScalar) {
        RecoverableError(Status::SyntaxError("Only scalar function is supported in group b...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `select`

```
                if (const_expr.literal_type_ == LiteralType::kInteger) {
                    // Group by the expression of the given index in select l...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `select_alias2index_`

```
    // Check if the column is from select list alias
    if (bind_context_ptr->select_alias2index_.contains(column_name)) {
        // Save this item ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `select_expr_index`

```
        // Save this item is from group by output
        i64 select_expr_index = bind_context_ptr->select_alias2index_[column_name];
        bind_con...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `select_expr_name2index_`

```
    // Check if the column is from select list column
    if (bind_context_ptr->select_expr_name2index_.contains(column_name)) {
        // Save this ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `select_expression_`

```

    std::vector<ParsedExpr *> &expr_array = bind_context_ptr->select_expression_;
    if (select_idx > static_cast<i64>(expr_array.size()) or select_...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `select_idx`

```
    }
    i64 select_idx = expr.integer_value_;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `select_index_to_group_by_index_`

```
        i64 select_expr_index = bind_context_ptr->select_alias2index_[column_name];
        bind_context_ptr->select_index_to_group_by_index_[select_e...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `should`

```
    if (select_idx > static_cast<i64>(expr_array.size()) or select_idx < 1) {
        RecoverableError(Status::SyntaxError(fmt::format("GROUP BY claus...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `size`

```
    std::vector<ParsedExpr *> &expr_array = bind_context_ptr->select_expression_;
    if (select_idx > static_cast<i64>(expr_array.size()) or select_i...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `static_cast`

```
    std::vector<ParsedExpr *> &expr_array = bind_context_ptr->select_expression_;
    if (select_idx > static_cast<i64>(expr_array.size()) or select_i...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `status`

```
import :expression_binder;
import :status;
import :infinity_exception;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression> GroupBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `storage`

```
std::shared_ptr<BaseExpression> GroupBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::s...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `string`

```
    if (root) {
        std::string expr_name = expr.GetName();

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `subquery_expr`

```
import :base_expression;
import :subquery_expression;
import :bind_context;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `subquery_expression`

```
import :base_expression;
import :subquery_expression;
import :bind_context;
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `sum`

```
                    // Group by the expression of the given index in select list;
                    // For example: select a, sum(a) from t1 group b...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `supported`

```
    if (function_set_ptr->type_ != FunctionType::kScalar) {
        RecoverableError(Status::SyntaxError("Only scalar function is supported in group b...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `switch`

```
    if (depth == 0 && root) {
        switch (expr.type_) {
            case ParsedExprType::kConstant: {
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## T

### `TODO`

```
std::shared_ptr<BaseExpression> GroupBinder::BindColumnReference(const ColumnExpr &expr, BindContext *bind_context_ptr) {
    // TODO: refactor:
    /...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `table`

```
    // TODO: refactor:
    // - Check if the column is from base table.
    // - Check if the column is from an alias of select list expression.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `type_`

```
    if (depth == 0 && root) {
        switch (expr.type_) {
            case ParsedExprType::kConstant: {
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (expr.literal_type_ != LiteralType::kInteger) {
        UnrecoverableError("Not an integer.");
    }
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `using`

```

    // Check if the column is using an alias from select list.
    auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, depth, r...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `vector`

```

    std::vector<ParsedExpr *> &expr_array = bind_context_ptr->select_expression_;
    if (select_idx > static_cast<i64>(expr_array.size()) or select_...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `void`

```

void GroupBinder::CheckFuncType(FunctionType func_type) const {
    if (func_type != FunctionType::kScalar) {
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](group_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
