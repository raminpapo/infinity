# Keywords Index: order_binder_impl.cpp

**Source:** `src/planner/binder/order_binder_impl.cpp`
**Total Keywords:** 204

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `add`

```
        std::string expr_name = expr.GetName();
        UnrecoverableError(fmt::format("Need to add support for {} in order_binder.", expr_name));

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `aggregate`

```
    std::string expr_name = expr.GetName();
    // If the expr isn't from aggregate function and coming from group by lists.
    if (bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `aggregate_expr`

```
        i64 aggregate_index = bind_context_ptr->aggregate_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &aggregate_expr = b...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `aggregate_exprs_`

```
        i64 aggregate_index = bind_context_ptr->aggregate_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &aggregate_expr = b...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `aggregate_index`

```
    // If the expr is coming from aggregate function list
    if (bind_context_ptr->aggregate_index_by_name_.contains(expr_name)) {
        i64 aggreg...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `aggregate_index_by_name_`

```
    // If the expr is coming from aggregate function list
    if (bind_context_ptr->aggregate_index_by_name_.contains(expr_name)) {
        i64 aggreg...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `aggregate_table_index_`

```
                                                                          bind_context_ptr->aggregate_table_name_,
                                   ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `aggregate_table_name_`

```
        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(aggregate_expr->Type(),
                                                    ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `appear`

```
    if (!bind_context_ptr->aggregate_index_by_name_.empty() || !bind_context_ptr->group_index_by_name_.empty()) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `auto`

```
        if (bind_context_ptr->binding_names_by_column_.contains(expr_name)) {
            auto table_name = bind_context_ptr->binding_names_by_column_...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> OrderBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `BindContext`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `BuildExpression`

```

std::shared_ptr<BaseExpression> OrderBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `BuildKnnExpr`

```
    if (expr.type_ == ParsedExprType::kKnn) {
        return ExpressionBinder::BuildKnnExpr((KnnExpr &)expr, bind_context_ptr, depth, root);
    }
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `base_expression`

```
import :order_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `before`

```
            --column_id;
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  n...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :column_expression;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `bind_context_ptr`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `binding_context_id_`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
        return result;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `binding_names_by_column_`

```

    if (bind_context_ptr->binding_names_by_column_.contains(expr_name)) {
        expr_name = fmt::format("{}.{}", bind_context_ptr->binding_names_by...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `binding_table_index`

```
    std::string binding_table_name = bind_context_ptr->project_table_name_;
    size_t binding_table_index = bind_context_ptr->project_table_index_;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `binding_table_name`

```
    i64 column_id = -1;
    std::string binding_table_name = bind_context_ptr->project_table_name_;
    size_t binding_table_index = bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseExpression> OrderBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `bug`

```

        // TODO: bug: create table tt2 (x int, y int); select y from tt2 order by x;
        if (bind_context_ptr->select_expr_name2index_.contains(e...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `Column`

```

        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                       ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `ColumnExpression`

```

        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                       ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `ConstantExpr`

```
    if (expr->type_ == ParsedExprType::kConstant) {
        ConstantExpr *order_by_index = (ConstantExpr *)expr;
        if (order_by_index->literal_t...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `chosen`

```
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  now return shared_ptr of t...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `clause`

```
    if (!bind_context_ptr->aggregate_index_by_name_.empty() || !bind_context_ptr->group_index_by_name_.empty()) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `column`

```
import :bind_context;
import :column_expression;
import :status;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `column_expression`

```
import :bind_context;
import :column_expression;
import :status;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `column_id`

```

    i64 column_id = -1;
    std::string binding_table_name = bind_context_ptr->project_table_name_;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `coming`

```
    std::string expr_name = expr.GetName();
    // If the expr isn't from aggregate function and coming from group by lists.
    if (bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `const`

```
import parsed_expr;
import constant_expr;
import knn_expr;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `const_expr`

```
    if (expr.type_ == ParsedExprType::kConstant) {
        ConstantExpr &const_expr = (ConstantExpr &)expr;
        if (const_expr.literal_type_ == Li...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `constant`

```
import parsed_expr;
import constant_expr;
import knn_expr;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `constant_expr`

```
import parsed_expr;
import constant_expr;
import knn_expr;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `contains`

```

    if (bind_context_ptr->binding_names_by_column_.contains(expr_name)) {
        expr_name = fmt::format("{}.{}", bind_context_ptr->binding_names_by...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `create`

```
    // TODO: fix "order by 1" statement
    // If the expr is from projection, then create a column reference from projection.
    if (expr.type_ == P...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## D

### `depth`

```

std::shared_ptr<BaseExpression> OrderBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## E

### `ExprSourceType`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
        return result;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `ExpressionBinder`

```
    if (expr.type_ == ParsedExprType::kFunction or expr.type_ == ParsedExprType::kColumn) {
        return ExpressionBinder::BuildExpression(expr, bin...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `else`

```
            return bind_context_ptr->project_exprs_[column_id];
        } else {
            Status status = Status::SyntaxError("Order by non-integer...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `emplace_back`

```
    bind_context_ptr->select_expr_name2index_[expr_name] = bind_context_ptr->select_expression_.size();
    bind_context_ptr->select_expression_.empla...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `empty`

```
    }
    if (!bind_context_ptr->aggregate_index_by_name_.empty() || !bind_context_ptr->group_index_by_name_.empty()) {
        std::string error_msg ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `error_msg`

```
    if (!bind_context_ptr->aggregate_index_by_name_.empty() || !bind_context_ptr->group_index_by_name_.empty()) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `evaluated`

```
            --column_id;
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  n...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `expr_name`

```

    std::string expr_name = expr->GetName();

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `expression`

```
import :order_binder;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `fix`

```

    // TODO: fix "order by 1" statement
    // If the expr is from projection, then create a column reference from projection.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `fmt`

```
    if (bind_context_ptr->binding_names_by_column_.contains(expr_name)) {
        expr_name = fmt::format("{}.{}", bind_context_ptr->binding_names_by_...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `format`

```
    if (bind_context_ptr->binding_names_by_column_.contains(expr_name)) {
        expr_name = fmt::format("{}.{}", bind_context_ptr->binding_names_by_...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `found`

```
        if (column_id == -1) {
            UnrecoverableError(fmt::format("{} isn't found in project list.", expr_name));
        }
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `from`

```
    std::string expr_name = expr.GetName();
    // If the expr isn't from aggregate function and coming from group by lists.
    if (bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `function`

```
import knn_expr;
import function_expr;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `function_expr`

```
import knn_expr;
import function_expr;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## G

### `GROUP`

```
    if (!bind_context_ptr->aggregate_index_by_name_.empty() || !bind_context_ptr->group_index_by_name_.empty()) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `GetName`

```

    std::string expr_name = expr->GetName();

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `going`

```
            if (column_id <= 0 or column_id > (i64)bind_context_ptr->project_exprs_.size()) {
                Status status = Status::SyntaxError("Ord...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `group`

```
    std::string expr_name = expr.GetName();
    // If the expr isn't from aggregate function and coming from group by lists.
    if (bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `group_by_table_index_`

```
                                                                          bind_context_ptr->group_by_table_name_,
                                    ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `group_by_table_name_`

```
        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                        ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `group_expr`

```
        i64 groupby_index = bind_context_ptr->group_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &group_expr = bind_contex...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `group_exprs_`

```
        i64 groupby_index = bind_context_ptr->group_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &group_expr = bind_contex...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `group_index_by_name_`

```
    // If the expr isn't from aggregate function and coming from group by lists.
    if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `groupby_index`

```
    if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
        i64 groupby_index = bind_context_ptr->group_index_by_name_[expr_name];
 ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## H

### `have`

```
            --column_id;
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  n...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<BaseExpression> OrderBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `import`

```

import :order_binder;
import :base_expression;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:order_binder.impl;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:order_binder.impl;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `int`

```
        if (order_by_index->literal_type_ != LiteralType::kInteger) {
            Status status = Status::SyntaxError("Order by non-integer constant v...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `integer`

```
        if (order_by_index->literal_type_ != LiteralType::kInteger) {
            Status status = Status::SyntaxError("Order by non-integer constant v...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `integer_value_`

```
        if (const_expr.literal_type_ == LiteralType::kInteger) {
            column_id = const_expr.integer_value_;
            if (column_id <= 0 or ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `isn`

```
    std::string expr_name = expr.GetName();
    // If the expr isn't from aggregate function and coming from group by lists.
    if (bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `item`

```
        }
        // Order by 1, means order by 1st select list item.
        return;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `KnnExpr`

```
    if (expr.type_ == ParsedExprType::kKnn) {
        return ExpressionBinder::BuildKnnExpr((KnnExpr &)expr, bind_context_ptr, depth, root);
    }
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `knn_expr`

```
import constant_expr;
import knn_expr;
import function_expr;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `LiteralType`

```
        ConstantExpr *order_by_index = (ConstantExpr *)expr;
        if (order_by_index->literal_type_ != LiteralType::kInteger) {
            Status ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `list`

```
        }
        // Order by 1, means order by 1st select list item.
        return;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `lists`

```
    std::string expr_name = expr.GetName();
    // If the expr isn't from aggregate function and coming from group by lists.
    if (bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `literal_type_`

```
        ConstantExpr *order_by_index = (ConstantExpr *)expr;
        if (order_by_index->literal_type_ != LiteralType::kInteger) {
            Status ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## M

### `Make`

```

        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                       ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `means`

```
        }
        // Order by 1, means order by 1st select list item.
        return;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `module`

```

module infinity_core:order_binder.impl;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `must`

```
    if (!bind_context_ptr->aggregate_index_by_name_.empty() || !bind_context_ptr->group_index_by_name_.empty()) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## N

### `Need`

```
        std::string expr_name = expr.GetName();
        UnrecoverableError(fmt::format("Need to add support for {} in order_binder.", expr_name));

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `need`

```
            --column_id;
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  n...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `non`

```
        if (order_by_index->literal_type_ != LiteralType::kInteger) {
            Status status = Status::SyntaxError("Order by non-integer constant v...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `nonexistent`

```
            if (column_id <= 0 or column_id > (i64)bind_context_ptr->project_exprs_.size()) {
                Status status = Status::SyntaxError("Ord...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `now`

```
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  now return shared_ptr of t...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## O

### `Order`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `OrderBinder`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `order`

```

module infinity_core:order_binder.impl;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `order_binder`

```

module infinity_core:order_binder.impl;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `order_by_index`

```
    if (expr->type_ == ParsedExprType::kConstant) {
        ConstantExpr *order_by_index = (ConstantExpr *)expr;
        if (order_by_index->literal_t...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## P

### `ParsedExpr`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `ParsedExprType`

```
void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedExp...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `PushExtraExprToSelectList`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;
import constant_expr;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `project`

```
    i64 column_id = -1;
    std::string binding_table_name = bind_context_ptr->project_table_name_;
    size_t binding_table_index = bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `project_expr`

```
            column_id = const_expr.integer_value_;
            if (column_id <= 0 or column_id > (i64)bind_context_ptr->project_exprs_.size()) {
     ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `project_exprs_`

```
            column_id = const_expr.integer_value_;
            if (column_id <= 0 or column_id > (i64)bind_context_ptr->project_exprs_.size()) {
     ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `project_table_index_`

```
    std::string binding_table_name = bind_context_ptr->project_table_name_;
    size_t binding_table_index = bind_context_ptr->project_table_index_;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `project_table_name_`

```
    i64 column_id = -1;
    std::string binding_table_name = bind_context_ptr->project_table_name_;
    size_t binding_table_index = bind_context_ptr-...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `projection`

```
    // TODO: fix "order by 1" statement
    // If the expr is from projection, then create a column reference from projection.
    if (expr.type_ == P...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::SyntaxError("Order by non-integer constant value.");
            RecoverableError(status);
        }
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `reference`

```
    // TODO: fix "order by 1" statement
    // If the expr is from projection, then create a column reference from projection.
    if (expr.type_ == P...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `result`

```

        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                       ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `return`

```
        // Order by 1, means order by 1st select list item.
        return;
    }
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `root`

```

std::shared_ptr<BaseExpression> OrderBinder::BuildExpression(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    std::...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `SourcePosition`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
        return result;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `Status`

```
        if (order_by_index->literal_type_ != LiteralType::kInteger) {
            Status status = Status::SyntaxError("Order by non-integer constant v...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `SyntaxError`

```
        if (order_by_index->literal_type_ != LiteralType::kInteger) {
            Status status = Status::SyntaxError("Order by non-integer constant v...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `select`

```
        }
        // Order by 1, means order by 1st select list item.
        return;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `select_alias2index_`

```

    if (bind_context_ptr->select_alias2index_.contains(expr_name)) {
        return;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `select_expr_name2index_`

```

    if (bind_context_ptr->select_expr_name2index_.contains(expr_name)) {
        return;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `select_expression_`

```

    bind_context_ptr->select_expr_name2index_[expr_name] = bind_context_ptr->select_expression_.size();
    bind_context_ptr->select_expression_.empl...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `shared_ptr`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `size`

```

    bind_context_ptr->select_expr_name2index_[expr_name] = bind_context_ptr->select_expression_.size();
    bind_context_ptr->select_expression_.empl...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `size_t`

```
    std::string binding_table_name = bind_context_ptr->project_table_name_;
    size_t binding_table_index = bind_context_ptr->project_table_index_;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `sort`

```
            --column_id;
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  n...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `source_position_`

```

        result->source_position_ = SourcePosition(bind_context_ptr->binding_context_id_, ExprSourceType::kGroupBy);
        return result;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `statement`

```

    // TODO: fix "order by 1" statement
    // If the expr is from projection, then create a column reference from projection.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `status`

```
import :column_expression;
import :status;
import :infinity_exception;
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `std`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `string`

```

    std::string expr_name = expr->GetName();

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `support`

```
        std::string expr_name = expr.GetName();
        UnrecoverableError(fmt::format("Need to add support for {} in order_binder.", expr_name));

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## T

### `TODO`

```

    // TODO: fix "order by 1" statement
    // If the expr is from projection, then create a column reference from projection.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `Type`

```
void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedExp...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `table`

```
        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                        ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `table_name`

```
        std::shared_ptr<ColumnExpression> result = ColumnExpression::Make(group_expr->Type(),
                                                        ...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `table_name2table_index_`

```
            binding_table_name = table_name;
            binding_table_index = bind_context_ptr->table_name2table_index_[table_name];
        }
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `then`

```
    // TODO: fix "order by 1" statement
    // If the expr is from projection, then create a column reference from projection.
    if (expr.type_ == P...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `to_string`

```
    std::shared_ptr<ColumnExpression> result =
        ColumnExpression::Make(project_expr->Type(), binding_table_name, binding_table_index, std::to_s...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `tt2`

```

        // TODO: bug: create table tt2 (x int, y int); select y from tt2 order by x;
        if (bind_context_ptr->select_expr_name2index_.contains(e...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `twice`

```
            --column_id;
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  n...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `type_`

```
void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedExp...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `UnrecoverableError`

```
        std::string expr_name = expr.GetName();
        UnrecoverableError(fmt::format("Need to add support for {} in order_binder.", expr_name));

```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `used`

```
    if (!bind_context_ptr->aggregate_index_by_name_.empty() || !bind_context_ptr->group_index_by_name_.empty()) {
        std::string error_msg = fmt:...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `value`

```
        if (order_by_index->literal_type_ != LiteralType::kInteger) {
            Status status = Status::SyntaxError("Order by non-integer constant v...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `void`

```

void OrderBinder::PushExtraExprToSelectList(ParsedExpr *expr, const std::shared_ptr<BindContext> &bind_context_ptr) {
    if (expr->type_ == ParsedEx...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `will`

```
            --column_id;
            // TODO: If we do not have a projection before sort, expression will need to be evaluated twice
            //  n...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](order_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
