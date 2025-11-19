# Keywords Index: logical_node_visitor_impl.cpp

**Source:** `src/planner/logical_node_visitor_impl.cpp`
**Total Keywords:** 206

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `AggregateExpression`

```
        case ExpressionType::kAggregate: {
            auto aggregate_expression = static_pointer_cast<AggregateExpression>(expression);
            f...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `aggregate_expression`

```
import :logical_unnest_aggregate;
import :aggregate_expression;
import :between_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `aggregates`

```
            }
            for (auto &expression : node.aggregates_) {
                VisitExpression(expression);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `aggregates_`

```
            }
            for (auto &expression : node.aggregates_) {
                VisitExpression(expression);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `all_columns_in_table_`

```
            auto &node = (LogicalUpdate &)op;
            for (auto &column : node.all_columns_in_table_) {
                VisitExpression(column);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `always`

```
        case LogicalNodeType::kIndexScan: {
            // always keep the original expression
            break;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `argument`

```
            auto unnest_expression = static_pointer_cast<UnnestExpression>(expression);
            VisitExpression(unnest_expression->arguments()[0])...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `arguments`

```
            auto unnest_expression = static_pointer_cast<UnnestExpression>(expression);
            VisitExpression(unnest_expression->arguments()[0])...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `auto`

```
    if (op.operator_type() == LogicalNodeType::kFusion) {
        for (const auto &fusion = static_cast<const LogicalFusion &>(op); auto &child : fusi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `BaseExpression`

```

void LogicalNodeVisitor::VisitExpression(std::shared_ptr<BaseExpression> &expression) {
    std::shared_ptr<BaseExpression> result;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `BetweenExpression`

```

std::shared_ptr<BaseExpression> LogicalNodeVisitor::VisitReplace(const std::shared_ptr<BetweenExpression> &) { return nullptr; }

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `base_expression`

```
import :logical_node_visitor;
import :base_expression;
import :logical_node_type;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `between_expression`

```
import :aggregate_expression;
import :between_expression;
import :case_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `Case`

```
        }
        case ExpressionType::kCase: {
            auto case_expression = static_pointer_cast<CaseExpression>(expression);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `CaseExpr`

```
        case ExpressionType::kCase: {
            auto case_expression = static_pointer_cast<CaseExpression>(expression);
            if (!case_expres...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `CaseExpression`

```
        case ExpressionType::kCase: {
            auto case_expression = static_pointer_cast<CaseExpression>(expression);
            if (!case_expres...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `CastExpression`

```
        case ExpressionType::kCast: {
            auto cast_expression = static_pointer_cast<CastExpression>(expression);
            for (auto &argum...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `ColumnExpression`

```
        case ExpressionType::kColumn: {
            auto column_expression = static_pointer_cast<ColumnExpression>(expression);
            if (!colum...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `ConjunctionExpression`

```
        case ExpressionType::kConjunction: {
            auto conjunction_expression = static_pointer_cast<ConjunctionExpression>(expression);
       ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `case`

```
import :between_expression;
import :case_expression;
import :cast_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `case_expr`

```
import :between_expression;
import :case_expression;
import :cast_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `case_expression`

```
import :between_expression;
import :case_expression;
import :cast_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `cast_expression`

```
import :case_expression;
import :cast_expression;
import :column_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `child`

```
    if (op.operator_type() == LogicalNodeType::kFusion) {
        for (const auto &fusion = static_cast<const LogicalFusion &>(op); auto &child : fusi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `column`

```
import :cast_expression;
import :column_expression;
import :function_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `column_expression`

```
import :cast_expression;
import :column_expression;
import :function_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `common_query_filter_`

```
            auto &node = static_cast<LogicalMatchScanBase &>(op);
            if (node.common_query_filter_ and node.common_query_filter_->leftover_fi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `conditions_`

```
            auto &node = (LogicalJoin &)op;
            for (auto &expression : node.conditions_) {
                VisitExpression(expression);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `conjunction_expression`

```
import :knn_expression;
import :conjunction_expression;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `const`

```
    if (op.operator_type() == LogicalNodeType::kFusion) {
        for (const auto &fusion = static_cast<const LogicalFusion &>(op); auto &child : fusi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## D

### `default`

```
        }
        default: {
            //            LOG_TRACE(fmt::format("Visit logical node: {}", op.name()));
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## E

### `ElseExpr`

```

            VisitExpression(case_expression->ElseExpr());

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `ExpressionType`

```
    switch (expression->type()) {
        case ExpressionType::kUnnest: {
            auto unnest_expression = static_pointer_cast<UnnestExpression>(e...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `empty`

```
            auto case_expression = static_pointer_cast<CaseExpression>(expression);
            if (!case_expression->arguments().empty()) {
         ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `expression`

```
import :logical_node_visitor;
import :base_expression;
import :logical_node_type;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `expression_list`

```
            auto &node = (LogicalUnnest &)op;
            for (auto &expression : node.expression_list()) {
                VisitExpression(expression...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `expression_type`

```
import :infinity_exception;
import :expression_type;
import :logical_node_type;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `expressions_`

```
            auto &node = (LogicalProject &)op;
            for (auto &expression : node.expressions_) {
                VisitExpression(expression);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## F

### `FunctionExpression`

```
        case ExpressionType::kFunction: {
            auto function_expression = static_pointer_cast<FunctionExpression>(expression);
            for ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `final_result_columns_`

```
            }
            for (auto &column : node.final_result_columns_) {
                VisitExpression(column);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `fmt`

```
        default: {
            //            LOG_TRACE(fmt::format("Visit logical node: {}", op.name()));
        }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `format`

```
        default: {
            //            LOG_TRACE(fmt::format("Visit logical node: {}", op.name()));
        }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `function_expression`

```
import :column_expression;
import :function_expression;
import :value_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `fusion`

```
import :logical_match_scan_base;
import :logical_fusion;
import :logical_unnest;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## G

### `get`

```
            auto &node = (LogicalLimit &)op;
            if (node.limit_expression_.get() != nullptr) {
                VisitExpression(node.limit_exp...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `groups`

```
            auto &node = (LogicalAggregate &)op;
            for (auto &expression : node.groups_) {
                VisitExpression(expression);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `groups_`

```
            auto &node = (LogicalAggregate &)op;
            for (auto &expression : node.groups_) {
                VisitExpression(expression);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## H

### `have`

```
            if (!case_expression->arguments().empty()) {
                UnrecoverableError("Case expression shouldn't have arguments");
            }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## I

### `InExpression`

```
        case ExpressionType::kIn: {
            auto in_expression = static_pointer_cast<InExpression>(expression);

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `import`

```

import :logical_node_visitor;
import :base_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `in_expression`

```
import :value_expression;
import :in_expression;
import :subquery_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_node_visitor.impl;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_node_visitor.impl;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `infinity_exception`

```
import :logical_node_type;
import :infinity_exception;
import :expression_type;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `KnnExpression`

```
        case ExpressionType::kKnn: {
            auto knn_expression = static_pointer_cast<KnnExpression>(expression);
            VisitExpression(knn...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `keep`

```
        case LogicalNodeType::kIndexScan: {
            // always keep the original expression
            break;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `knn_expression`

```
import :subquery_expression;
import :knn_expression;
import :conjunction_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LOG_TRACE`

```
        default: {
            //            LOG_TRACE(fmt::format("Visit logical node: {}", op.name()));
        }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalAggregate`

```
        case LogicalNodeType::kAggregate: {
            auto &node = (LogicalAggregate &)op;
            for (auto &expression : node.groups_) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalFilter`

```
        case LogicalNodeType::kFilter: {
            auto &node = (LogicalFilter &)op;
            VisitExpression(node.expression());
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalFusion`

```
    if (op.operator_type() == LogicalNodeType::kFusion) {
        for (const auto &fusion = static_cast<const LogicalFusion &>(op); auto &child : fusi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalInsert`

```
        case LogicalNodeType::kInsert: {
            auto &node = (LogicalInsert &)op;
            for (auto &value : node.value_list())
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalJoin`

```
        case LogicalNodeType::kJoin: {
            auto &node = (LogicalJoin &)op;
            for (auto &expression : node.conditions_) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalLimit`

```
        case LogicalNodeType::kLimit: {
            auto &node = (LogicalLimit &)op;
            if (node.limit_expression_.get() != nullptr) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalMatch`

```
        case LogicalNodeType::kMatchSparseScan: {
            auto &node = static_cast<LogicalMatchScanBase &>(op);
            if (node.common_query_...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalMatchScanBase`

```
        case LogicalNodeType::kMatchSparseScan: {
            auto &node = static_cast<LogicalMatchScanBase &>(op);
            if (node.common_query_...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalNode`

```

void LogicalNodeVisitor::VisitNodeChildren(LogicalNode &op) {
    if (op.left_node()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalNodeType`

```
    }
    if (op.operator_type() == LogicalNodeType::kFusion) {
        for (const auto &fusion = static_cast<const LogicalFusion &>(op); auto &child ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalNodeVisitor`

```

void LogicalNodeVisitor::VisitNodeChildren(LogicalNode &op) {
    if (op.left_node()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalProject`

```
        case LogicalNodeType::kProjection: {
            auto &node = (LogicalProject &)op;
            for (auto &expression : node.expressions_) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalSort`

```
        case LogicalNodeType::kSort: {
            auto &node = (LogicalSort &)op;
            for (auto &expression : node.expressions_) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalTop`

```
        case LogicalNodeType::kTop: {
            auto &node = (LogicalTop &)op;
            for (auto &expression : node.sort_expressions_) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalUnnest`

```
        case LogicalNodeType::kUnnest: {
            auto &node = (LogicalUnnest &)op;
            for (auto &expression : node.expression_list()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalUnnestAggregate`

```
        case LogicalNodeType::kUnnestAggregate: {
            auto &node = (LogicalUnnestAggregate &)op;
            for (auto &expression : node.unne...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `LogicalUpdate`

```
        case LogicalNodeType::kUpdate: {
            auto &node = (LogicalUpdate &)op;
            for (auto &column : node.all_columns_in_table_) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `left_node`

```
void LogicalNodeVisitor::VisitNodeChildren(LogicalNode &op) {
    if (op.left_node()) {
        VisitNode(*op.left_node());
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `left_operand`

```

            VisitExpression(in_expression->left_operand());
            for (auto &argument : in_expression->arguments()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `leftover_filter_`

```
            auto &node = static_cast<LogicalMatchScanBase &>(op);
            if (node.common_query_filter_ and node.common_query_filter_->leftover_fi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `limit_expression_`

```
            auto &node = (LogicalLimit &)op;
            if (node.limit_expression_.get() != nullptr) {
                VisitExpression(node.limit_exp...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical`

```

module infinity_core:logical_node_visitor.impl;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_aggregate`

```
import :logical_node;
import :logical_aggregate;
import :logical_join;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_filter`

```
import :logical_limit;
import :logical_filter;
import :logical_project;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_fusion`

```
import :logical_match_scan_base;
import :logical_fusion;
import :logical_unnest;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_index_scan`

```
import :logical_knn_scan;
import :logical_index_scan;
import :logical_match;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_insert`

```
import :logical_top;
import :logical_insert;
import :logical_update;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_join`

```
import :logical_aggregate;
import :logical_join;
import :logical_limit;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :logical_update;
import :logical_knn_scan;
import :logical_index_scan;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_limit`

```
import :logical_join;
import :logical_limit;
import :logical_filter;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_match`

```
import :logical_index_scan;
import :logical_match;
import :logical_match_tensor_scan;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_match_scan_base`

```
import :logical_match_tensor_scan;
import :logical_match_scan_base;
import :logical_fusion;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_match;
import :logical_match_tensor_scan;
import :logical_match_scan_base;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_node`

```

module infinity_core:logical_node_visitor.impl;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_node_type`

```
import :base_expression;
import :logical_node_type;
import :infinity_exception;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_node_visitor`

```

module infinity_core:logical_node_visitor.impl;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_project`

```
import :logical_filter;
import :logical_project;
import :logical_sort;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_sort`

```
import :logical_project;
import :logical_sort;
import :logical_top;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_top`

```
import :logical_sort;
import :logical_top;
import :logical_insert;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_unnest`

```
import :logical_fusion;
import :logical_unnest;
import :logical_unnest_aggregate;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_unnest_aggregate`

```
import :logical_unnest;
import :logical_unnest_aggregate;
import :aggregate_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `logical_update`

```
import :logical_insert;
import :logical_update;
import :logical_knn_scan;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_node_visitor.impl;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## N

### `Name`

```
        default: {
            UnrecoverableError(fmt::format("Unexpected expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `node`

```

module infinity_core:logical_node_visitor.impl;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `nullptr`

```
            auto &node = (LogicalLimit &)op;
            if (node.limit_expression_.get() != nullptr) {
                VisitExpression(node.limit_exp...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `offset_expression_`

```
            }
            if (node.offset_expression_.get() != nullptr) {
                VisitExpression(node.offset_expression_);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `operator_type`

```
    }
    if (op.operator_type() == LogicalNodeType::kFusion) {
        for (const auto &fusion = static_cast<const LogicalFusion &>(op); auto &child ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `original`

```
        case LogicalNodeType::kIndexScan: {
            // always keep the original expression
            break;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `other_children_`

```
    if (op.operator_type() == LogicalNodeType::kFusion) {
        for (const auto &fusion = static_cast<const LogicalFusion &>(op); auto &child : fusi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `result`

```
            }
            for (auto &column : node.final_result_columns_) {
                VisitExpression(column);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `return`

```

std::shared_ptr<BaseExpression> LogicalNodeVisitor::VisitReplace(const std::shared_ptr<AggregateExpression> &) { return nullptr; }

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `rewrite`

```
            if (result.get() == nullptr) {
                UnrecoverableError("Visit column expression will always rewrite the expression");
         ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `right_node`

```
    }
    if (op.right_node()) {
        VisitNode(*op.right_node());
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `SubqueryExpression`

```
        case ExpressionType::kSubQuery: {
            auto subquery_expression = static_pointer_cast<SubqueryExpression>(expression);

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `second`

```
            for (auto &update_column_pair : node.update_columns_) {
                VisitExpression(update_column_pair.second);
            }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `shared_ptr`

```

void LogicalNodeVisitor::VisitExpression(std::shared_ptr<BaseExpression> &expression) {
    std::shared_ptr<BaseExpression> result;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `shouldn`

```
            if (!case_expression->arguments().empty()) {
                UnrecoverableError("Case expression shouldn't have arguments");
            }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `sort_expressions_`

```
            auto &node = (LogicalTop &)op;
            for (auto &expression : node.sort_expressions_) {
                VisitExpression(expression);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `static_cast`

```
    if (op.operator_type() == LogicalNodeType::kFusion) {
        for (const auto &fusion = static_cast<const LogicalFusion &>(op); auto &child : fusi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `static_pointer_cast`

```
        case ExpressionType::kUnnest: {
            auto unnest_expression = static_pointer_cast<UnnestExpression>(expression);
            VisitExpre...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `subquery`

```
import :in_expression;
import :subquery_expression;
import :knn_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `subquery_expression`

```
import :in_expression;
import :subquery_expression;
import :knn_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `switch`

```
void LogicalNodeVisitor::VisitNodeExpression(LogicalNode &op) {
    switch (op.operator_type()) {
        case LogicalNodeType::kAggregate: {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `then_expr_`

```
            for (auto &case_expr : case_expression->CaseExpr()) {
                VisitExpression(case_expr.then_expr_);
                VisitExpressi...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `type`

```
import :base_expression;
import :logical_node_type;
import :infinity_exception;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## U

### `Unexpected`

```
        default: {
            UnrecoverableError(fmt::format("Unexpected expression type: {}", expression->Name()));
        }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `UnnestExpression`

```
        case ExpressionType::kUnnest: {
            auto unnest_expression = static_pointer_cast<UnnestExpression>(expression);
            VisitExpre...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (!case_expression->arguments().empty()) {
                UnrecoverableError("Case expression shouldn't have arguments");
            }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `unnest_expression`

```
            auto &node = (LogicalUnnestAggregate &)op;
            for (auto &expression : node.unnest_expression_list()) {
                VisitExpre...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `unnest_expression_list`

```
            auto &node = (LogicalUnnestAggregate &)op;
            for (auto &expression : node.unnest_expression_list()) {
                VisitExpre...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `update_column_pair`

```
            }
            for (auto &update_column_pair : node.update_columns_) {
                VisitExpression(update_column_pair.second);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `update_columns_`

```
            }
            for (auto &update_column_pair : node.update_columns_) {
                VisitExpression(update_column_pair.second);
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## V

### `ValueExpression`

```
        case ExpressionType::kValue: {
            auto value_expression = static_pointer_cast<ValueExpression>(expression);

```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `Visit`

```

void LogicalNodeVisitor::VisitNodeChildren(LogicalNode &op) {
    if (op.left_node()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `VisitExpression`

```
            for (auto &expression : node.groups_) {
                VisitExpression(expression);
            }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `VisitExpressionChildren`

```

void LogicalNodeVisitor::VisitExpressionChildren(std::shared_ptr<BaseExpression> &expression) {
    switch (expression->type()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `VisitNode`

```

void LogicalNodeVisitor::VisitNodeChildren(LogicalNode &op) {
    if (op.left_node()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `VisitNodeChildren`

```

void LogicalNodeVisitor::VisitNodeChildren(LogicalNode &op) {
    if (op.left_node()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `VisitNodeExpression`

```

void LogicalNodeVisitor::VisitNodeExpression(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `VisitReplace`

```
            VisitExpression(unnest_expression->arguments()[0]);
            result = VisitReplace(unnest_expression);
            if (result.get() != ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `value`

```
import :function_expression;
import :value_expression;
import :in_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `value_expression`

```
import :function_expression;
import :value_expression;
import :in_expression;
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `value_list`

```
            auto &node = (LogicalInsert &)op;
            for (auto &value : node.value_list())
                for (auto &expression : value) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `void`

```

void LogicalNodeVisitor::VisitNodeChildren(LogicalNode &op) {
    if (op.left_node()) {
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `when_expr_`

```
                VisitExpression(case_expr.then_expr_);
                VisitExpression(case_expr.when_expr_);
            }
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `will`

```
            if (result.get() == nullptr) {
                UnrecoverableError("Visit column expression will always rewrite the expression");
         ...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_node_visitor_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
