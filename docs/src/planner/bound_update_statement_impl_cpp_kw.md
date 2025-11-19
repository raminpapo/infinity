# Keywords Index: bound_update_statement_impl.cpp

**Source:** `src/planner/bound_update_statement_impl.cpp`
**Total Keywords:** 170

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `all`

```
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ shall not be empty");
        RecoverableError(sta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `all_columns_in_table_`

```
                                                       update_columns_,
                                                       all_columns_in_table_,
...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `auto`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
    auto update_node = std::make_shared<LogicalUpdate>(bind_context...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BaseExpression`

```
std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildFilter(std::shared_ptr<LogicalNode> &root,
                                                   ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BaseTableRef`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
    auto update_node = std::make_shared<LogicalUpdate>(bind_context...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BindContext`

```
std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BoundUpdateStatement`

```

std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BuildBaseTable`

```
    }
    return BuildBaseTable(table_ref, query_context, bind_context);
}
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BuildFilter`

```
    if (!where_conditions_.empty()) {
        std::shared_ptr<LogicalNode> filter_node = BuildFilter(table_scan_node, where_conditions_, query_context...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BuildFrom`

```
    }
    std::shared_ptr<LogicalNode> table_scan_node = BuildFrom(table_ref_ptr_, query_context, bind_context);
    if (!where_conditions_.empty()) {
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BuildPlan`

```

std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `BuildSubquery`

```
        //                        });
        BuildSubquery(root, cond, query_context, bind_context);
    }
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `base_expression`

```
import :table_ref;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `base_table_ref`

```
import :status;
import :base_table_ref;
import :subquery_table_ref;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `bind_context`

```
import :base_expression;
import :bind_context;
import :logical_node;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `bind_context_`

```
std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `bound_select_statement_ptr_`

```
    SubqueryExpression *subquery_expr_ptr = (SubqueryExpression *)condition.get();
    std::shared_ptr<LogicalNode> subquery_plan = subquery_expr_ptr-...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `bound_statement`

```
import :bound_update_statement;
import :bound_statement;
import :table_ref;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `bound_update_statement`

```

module infinity_core:bound_update_statement.impl;

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `building_subquery_`

```
    if (condition->type() == ExpressionType::kSubQuery) {
        if (building_subquery_) {
            // nested subquery
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `ComposeExpressionWithDelimiter`

```
    // std::shared_ptr<BaseExpression> filter_expr
    auto filter_expr = ComposeExpressionWithDelimiter(conditions, ConjunctionType::kAnd);

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `ConjunctionType`

```
    // std::shared_ptr<BaseExpression> filter_expr
    auto filter_expr = ComposeExpressionWithDelimiter(conditions, ConjunctionType::kAnd);

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `cond`

```
    std::shared_ptr<LogicalNode> current_node;
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ sha...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `condition`

```
    std::shared_ptr<LogicalNode> current_node;
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ sha...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `conditions`

```
    std::shared_ptr<LogicalNode> current_node;
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ sha...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `conjunction_expression`

```
import :subquery_unnest;
import :conjunction_expression;

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `const`

```
std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `correlated`

```
    if (subquery_expr_ptr->bound_select_statement_ptr_->bind_context_->HasCorrelatedColumn()) {
        // If correlated subquery
        return_expr ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `current_node`

```
    const std::shared_ptr<BindContext> &bind_context = this->bind_context_;
    std::shared_ptr<LogicalNode> current_node;
    if (where_conditions_.e...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## D

### `detected`

```
            // nested subquery
            Status status = Status::SyntaxError("Nested subquery detected");
            RecoverableError(status);
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## E

### `ExpressionType`

```

    if (condition->type() == ExpressionType::kSubQuery) {
        if (building_subquery_) {
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `else`

```
        current_node = filter_node;
    } else {
        current_node = table_scan_node;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `empty`

```
    std::shared_ptr<LogicalNode> current_node;
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ sha...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `expression`

```
import :table_ref;
import :base_expression;
import :bind_context;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `expression_transformer`

```
import :subquery_table_ref;
import :expression_transformer;
import :expression_type;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `expression_type`

```
import :expression_transformer;
import :expression_type;
import :subquery_expression;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## F

### `false`

```
    }
    building_subquery_ = false;
    return return_expr;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `filter`

```
import :logical_table_scan;
import :logical_filter;
import :logical_update;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `filter_expr`

```

    // std::shared_ptr<BaseExpression> filter_expr
    auto filter_expr = ComposeExpressionWithDelimiter(conditions, ConjunctionType::kAnd);
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `filter_node`

```
    if (!where_conditions_.empty()) {
        std::shared_ptr<LogicalNode> filter_node = BuildFilter(table_scan_node, where_conditions_, query_context...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `final_result_columns_`

```
                                                       all_columns_in_table_,
                                                       final_result_colu...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `find`

```
    for (auto &cond : conditions) {
        // 1. Go through all the expression to find subquery
        //        VisitExpression(cond,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## G

### `GetNewLogicalNodeId`

```
    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
    auto update_node = std::make_shared<LogicalUpdate>(bind_context-...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `get`

```
BoundUpdateStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## H

### `HasCorrelatedColumn`

```
    std::shared_ptr<BaseExpression> return_expr = nullptr;
    if (subquery_expr_ptr->bound_select_statement_ptr_->bind_context_->HasCorrelatedColumn(...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `import`

```

import :bound_update_statement;
import :bound_statement;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bound_update_statement.impl;

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bound_update_statement.impl;

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `infinity_exception`

```
import :query_context;
import :infinity_exception;
import :status;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `LogicalFilter`

```

    // std::shared_ptr<LogicalFilter> filter
    auto filter = std::make_shared<LogicalFilter>(bind_context->GetNewLogicalNodeId(), filter_expr);
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `LogicalNode`

```

std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `LogicalTableScan`

```

    std::shared_ptr<LogicalTableScan> table_scan_node = std::make_shared<LogicalTableScan>(bind_context->GetNewLogicalNodeId(), base_table_ref, true)...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `LogicalUpdate`

```
    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
    auto update_node = std::make_shared<LogicalUpdate>(bind_context-...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `logical_filter`

```
import :logical_table_scan;
import :logical_filter;
import :logical_update;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `logical_node`

```
import :bind_context;
import :logical_node;
import :query_context;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `logical_table_scan`

```
import :query_context;
import :logical_table_scan;
import :logical_filter;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `logical_update`

```
import :logical_filter;
import :logical_update;
import :subquery_unnest;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## M

### `make_shared`

```
    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
    auto update_node = std::make_shared<LogicalUpdate>(bind_context-...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `make_unique`

```
    building_subquery_ = true;
    //    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(query_context,
    //          ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `module`

```

module infinity_core:bound_update_statement.impl;

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## N

### `Nested`

```
            // nested subquery
            Status status = Status::SyntaxError("Nested subquery detected");
            RecoverableError(status);
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `nested`

```
        if (building_subquery_) {
            // nested subquery
            Status status = Status::SyntaxError("Nested subquery detected");
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `nullptr`

```
BoundUpdateStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## Q

### `QueryBinder`

```
    building_subquery_ = true;
    //    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(query_context,
    //          ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `QueryContext`

```

std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `query_binder_ptr`

```
    building_subquery_ = true;
    //    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(query_context,
    //          ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `query_context`

```
import :logical_node;
import :query_context;
import :infinity_exception;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::SyntaxError("where_conditions_ shall not be empty");
        RecoverableError(status);
    }
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `return`

```
    update_node->set_left_node(current_node);
    return update_node;
}
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `return_expr`

```
    std::shared_ptr<LogicalNode> subquery_plan = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    std::shared_ptr<BaseExp...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `root`

```

std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildFilter(std::shared_ptr<LogicalNode> &root,
                                                  ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `Status`

```
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ shall not be empty");
        RecoverableError(sta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `SubqueryExpression`

```
    //                                                                      bind_context);
    SubqueryExpression *subquery_expr_ptr = (SubqueryExpres...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `SubqueryUnnest`

```
        //                        [&](std::shared_ptr<BaseExpression> &expr) {
        //                            SubqueryUnnest::UnnestSubqueries(...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `SyntaxError`

```
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ shall not be empty");
        RecoverableError(sta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `set_left_node`

```
        std::shared_ptr<LogicalNode> filter_node = BuildFilter(table_scan_node, where_conditions_, query_context, bind_context);
        filter_node->...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `shall`

```
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ shall not be empty");
        RecoverableError(sta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `static_pointer_cast`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
    auto update_node = std::make_shared<LogicalUpdate>(bind_context...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :base_table_ref;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `subquery`

```
import :base_table_ref;
import :subquery_table_ref;
import :expression_transformer;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `subquery_expr_ptr`

```
    //                                                                      bind_context);
    SubqueryExpression *subquery_expr_ptr = (SubqueryExpres...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `subquery_expression`

```
import :expression_type;
import :subquery_expression;
import :query_context;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `subquery_plan`

```
    SubqueryExpression *subquery_expr_ptr = (SubqueryExpression *)condition.get();
    std::shared_ptr<LogicalNode> subquery_plan = subquery_expr_ptr-...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `subquery_table_ref`

```
import :base_table_ref;
import :subquery_table_ref;
import :expression_transformer;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `subquery_unnest`

```
import :logical_update;
import :subquery_unnest;
import :conjunction_expression;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## T

### `TableRef`

```

    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
    auto update_node = std::make_shared<LogicalUpdate>(bind_context...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `TableRefType`

```
BoundUpdateStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `table_info_`

```
    auto update_node = std::make_shared<LogicalUpdate>(bind_context->GetNewLogicalNodeId(),
                                                       bas...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `table_ref`

```
import :bound_statement;
import :table_ref;
import :base_expression;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `table_ref_ptr_`

```
    }
    std::shared_ptr<LogicalNode> table_scan_node = BuildFrom(table_ref_ptr_, query_context, bind_context);
    if (!where_conditions_.empty()) {
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `table_reference`

```

import table_reference;

```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `table_scan_node`

```
    }
    std::shared_ptr<LogicalNode> table_scan_node = BuildFrom(table_ref_ptr_, query_context, bind_context);
    if (!where_conditions_.empty()) {
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `through`

```
    for (auto &cond : conditions) {
        // 1. Go through all the expression to find subquery
        //        VisitExpression(cond,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `true`

```

    std::shared_ptr<LogicalTableScan> table_scan_node = std::make_shared<LogicalTableScan>(bind_context->GetNewLogicalNodeId(), base_table_ref, true)...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `type`

```
import :expression_transformer;
import :expression_type;
import :subquery_expression;
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `type_`

```
BoundUpdateStatement::BuildFrom(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &bind_context) {...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `UnnestCorrelated`

```
        // If correlated subquery
        return_expr = SubqueryUnnest::UnnestCorrelated(subquery_expr_ptr,
                                          ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `UnnestSubqueries`

```
        //                        [&](std::shared_ptr<BaseExpression> &expr) {
        //                            SubqueryUnnest::UnnestSubqueries(...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `UnnestSubquery`

```
        }
        condition = UnnestSubquery(root, condition, query_context, bind_context);
    }
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `UnnestUncorrelated`

```
        // If uncorrelated subquery
        return_expr = SubqueryUnnest::UnnestUncorrelated(subquery_expr_ptr,
                                      ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (table_ref.get() == nullptr || table_ref->type_ != TableRefType::kTable) {
        UnrecoverableError("Unsupported");
    }
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `Unsupported`

```
    if (table_ref.get() == nullptr || table_ref->type_ != TableRefType::kTable) {
        UnrecoverableError("Unsupported");
    }
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `uncorrelated`

```
    } else {
        // If uncorrelated subquery
        return_expr = SubqueryUnnest::UnnestUncorrelated(subquery_expr_ptr,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `unique_ptr`

```
    building_subquery_ = true;
    //    std::unique_ptr<QueryBinder> query_binder_ptr = std::make_unique<QueryBinder>(query_context,
    //          ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `update_columns_`

```
                                                       base_table_ref->table_info_,
                                                       update_colu...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `update_node`

```
    auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
    auto update_node = std::make_shared<LogicalUpdate>(bind_context-...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `VisitExpression`

```
        // 1. Go through all the expression to find subquery
        //        VisitExpression(cond,
        //                        [&](std::shared...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `vector`

```
std::shared_ptr<LogicalNode> BoundUpdateStatement::BuildFilter(std::shared_ptr<LogicalNode> &root,
                                                   ...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `void`

```

void BoundUpdateStatement::BuildSubquery(std::shared_ptr<LogicalNode> &root,
                                         std::shared_ptr<BaseExpression>...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `where_conditions_`

```
    std::shared_ptr<LogicalNode> current_node;
    if (where_conditions_.empty()) {
        Status status = Status::SyntaxError("where_conditions_ sha...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_update_statement_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
