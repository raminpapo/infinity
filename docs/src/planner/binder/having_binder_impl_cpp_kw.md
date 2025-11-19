# Keywords Index: having_binder_impl.cpp

**Source:** `src/planner/binder/having_binder_impl.cpp`
**Total Keywords:** 183

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Aggregate`

```

            result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kAggregate);
            return result;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `aggregate`

```

    if (bind_context_ptr->aggregate_index_by_name_.contains(expr_name)) {
        if (!this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `aggregate_expr`

```
            i64 aggregate_index = bind_context_ptr->aggregate_index_by_name_[expr_name];
            const std::shared_ptr<BaseExpression> &aggregate_...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `aggregate_exprs_`

```
            i64 aggregate_index = bind_context_ptr->aggregate_index_by_name_[expr_name];
            const std::shared_ptr<BaseExpression> &aggregate_...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `aggregate_index`

```

    if (bind_context_ptr->aggregate_index_by_name_.contains(expr_name)) {
        if (!this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `aggregate_index_by_name_`

```

    if (bind_context_ptr->aggregate_index_by_name_.contains(expr_name)) {
        if (!this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `aggregate_table_index_`

```
                                                                              bind_context_ptr->aggregate_table_name_,
                               ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `aggregate_table_name_`

```
            std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(aggregate_expr->Type(),
                                                ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `alias`

```
import :function_set;
import :bind_alias_proxy;
import :new_catalog;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `another`

```
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::SyntaxError("Aggr...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `appear`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Column {} must appear in the GROUP BY clause or be used in an aggregate functio...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `auto`

```
        // Check if the column is using an alias from select list.
        auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, d...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `BindAlias`

```
        // Check if the column is using an alias from select list.
        auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, d...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `BindContext`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `BuildColExpr`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `BuildExpression`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `BuildFuncExpr`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `BuildKnnExpr`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    RecoverableError(Status::SyntaxError("KNN...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `base_expression`

```
import :having_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `bind`

```

module infinity_core:having_binder.impl;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `bind_alias_proxy`

```
import :function_set;
import :bind_alias_proxy;
import :new_catalog;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `bind_alias_proxy_`

```
        // Check if the column is using an alias from select list.
        auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, d...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :column_expression;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `bind_context_ptr`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `binding_agg_func_`

```
    // Trying to bind in group by
    if (!this->binding_agg_func_) {
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `binding_context_id_`

```

            result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
            return result;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `bound`

```
        // SELECT sum(a) from t1 group by b having sum(a) > 0;
        // sum(a) is bound here

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Check`

```

        // Check if the column is using an alias from select list.
        auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Column`

```

            std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                   ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `ColumnExpr`

```

            std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                   ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `ColumnExpression`

```

            std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                   ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `called`

```
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::SyntaxError("Aggr...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `clause`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Column {} must appear in the GROUP BY clause or be used in an aggregate functio...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `column`

```
import :bind_context;
import :column_expression;
import :function;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `column_expr`

```
import :bind_context;
import :column_expression;
import :function;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `column_expression`

```
import :bind_context;
import :column_expression;
import :function;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `contains`

```
    if (!this->binding_agg_func_) {
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            i64 groupby_index = bind_con...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## D

### `depth`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## E

### `ExprSourceType`

```

            result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
            return result;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `ExpressionBinder`

```

    return ExpressionBinder::BuildExpression(expr, bind_context_ptr, 0, false);
}
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `else`

```
            return result;
        } else {
            // in an aggregate function, which means aggregate function nested, which is error.
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `emplace_back`

```
        i64 aggregate_index = bind_context_ptr->aggregate_exprs_.size();
        bind_context_ptr->aggregate_exprs_.emplace_back(func_expr_ptr);
     ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `error`

```
        } else {
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `expr_name`

```

    std::string expr_name = expr.GetName();

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `expression`

```
import :having_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## F

### `FunctionExpr`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `FunctionSet`

```

    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `FunctionType`

```
    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set_...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `false`

```

    return ExpressionBinder::BuildExpression(expr, bind_context_ptr, 0, false);
}
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `fmt`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Column {} must appear in the GROUP BY clause or be used in an aggregate functio...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `format`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Column {} must appear in the GROUP BY clause or be used in an aggregate functio...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `from`

```

    // SELECT sum(a) from t1 group by b having sum(a) > 0;
    if (this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `func_expr_ptr`

```
    }
    auto func_expr_ptr = ExpressionBinder::BuildFuncExpr(expr, bind_context_ptr, depth, root);

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `function`

```
import :column_expression;
import :function;
import :status;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `function_expr`

```
import column_expr;
import function_expr;
import knn_expr;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `function_set`

```
import :infinity_exception;
import :function_set;
import :bind_alias_proxy;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `function_set_ptr`

```

    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## G

### `GROUP`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Column {} must appear in the GROUP BY clause or be used in an aggregate functio...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `GetFunctionSet`

```

    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `GetName`

```

    std::string expr_name = expr.GetName();

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `get`

```

        if (result.get() == nullptr) {
            result = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `group`

```

    // Trying to bind in group by
    if (!this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `group_by_table_index_`

```
                                                                              bind_context_ptr->group_by_table_name_,
                                ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `group_by_table_name_`

```
            std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                    ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `group_expr`

```
            i64 groupby_index = bind_context_ptr->group_index_by_name_[expr_name];
            const std::shared_ptr<BaseExpression> &group_expr = bin...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `group_exprs_`

```
            i64 groupby_index = bind_context_ptr->group_index_by_name_[expr_name];
            const std::shared_ptr<BaseExpression> &group_expr = bin...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `group_index_by_name_`

```
    if (!this->binding_agg_func_) {
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            i64 groupby_index = bind_con...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `groupby_index`

```
        if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
            i64 groupby_index = bind_context_ptr->group_index_by_name_[expr_...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## H

### `HavingBinder`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `having`

```

module infinity_core:having_binder.impl;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `having_binder`

```

module infinity_core:having_binder.impl;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `here`

```
        // SELECT sum(a) from t1 group by b having sum(a) > 0;
        // sum(a) is bound here

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `import`

```

import :having_binder;
import :base_expression;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:having_binder.impl;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:having_binder.impl;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :function_set;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `is`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `isn`

```
std::shared_ptr<BaseExpression> HavingBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    RecoverableError(Status::SyntaxError("KNN ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `KNN`

```
std::shared_ptr<BaseExpression> HavingBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    RecoverableError(Status::SyntaxError("KNN ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `KnnExpr`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    RecoverableError(Status::SyntaxError("KNN...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `knn_expr`

```
import function_expr;
import knn_expr;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `list`

```

        // Check if the column is using an alias from select list.
        auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## M

### `Make`

```

            std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                   ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `means`

```
        } else {
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `module`

```

module infinity_core:having_binder.impl;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `must`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Column {} must appear in the GROUP BY clause or be used in an aggregate functio...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `nested`

```
        } else {
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `new_catalog`

```
import :bind_alias_proxy;
import :new_catalog;
import :query_context;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `nullptr`

```

        if (result.get() == nullptr) {
            result = ExpressionBinder::BuildColExpr(expr, bind_context_ptr, depth, root);
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## P

### `ParsedExpr`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;
import column_expr;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## Q

### `query_context`

```
import :new_catalog;
import :query_context;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `query_context_`

```

    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::SyntaxError("Aggr...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `result`

```

            std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                   ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `return`

```
            result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
            return result;
   ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `root`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## S

### `SELECT`

```

    // SELECT sum(a) from t1 group by b having sum(a) > 0;
    if (this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `SourcePosition`

```

            result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
            return result;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Status`

```
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::SyntaxError("Aggr...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `SyntaxError`

```
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::SyntaxError("Aggr...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `select`

```

        // Check if the column is using an alias from select list.
        auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `size`

```
        std::string expr_name = expr.GetName();
        i64 aggregate_index = bind_context_ptr->aggregate_exprs_.size();
        bind_context_ptr->agg...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `source_position_`

```

            result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
            return result;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `status`

```
import :function;
import :status;
import :infinity_exception;
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression> HavingBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `storage`

```

    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `string`

```

    std::string expr_name = expr.GetName();

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `sum`

```

    // SELECT sum(a) from t1 group by b having sum(a) > 0;
    if (this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `supported`

```
std::shared_ptr<BaseExpression> HavingBinder::BuildKnnExpr(const KnnExpr &, BindContext *, i64, bool) {
    RecoverableError(Status::SyntaxError("KNN ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## T

### `Try`

```

    // Trying to bind in group by
    if (!this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Trying`

```

    // Trying to bind in group by
    if (!this->binding_agg_func_) {
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `Type`

```

            std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                   ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `to_string`

```
                                                                              bind_context_ptr->group_by_table_index_,
                               ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `true`

```
        } else {
            this->binding_agg_func_ = true;
        }
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `type_`

```
    std::shared_ptr<FunctionSet> function_set_ptr = FunctionSet::GetFunctionSet(query_context_->storage()->new_catalog(), expr);
    if (function_set_...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `used`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Column {} must appear in the GROUP BY clause or be used in an aggregate functio...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `using`

```

        // Check if the column is using an alias from select list.
        auto result = bind_alias_proxy_->BindAlias(*this, expr, bind_context_ptr, ...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `which`

```
        } else {
            // in an aggregate function, which means aggregate function nested, which is error.
            RecoverableError(Status::...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](having_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
