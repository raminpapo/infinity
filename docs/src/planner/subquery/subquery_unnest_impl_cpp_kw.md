# Keywords Index: subquery_unnest_impl.cpp

**Source:** `src/planner/subquery/subquery_unnest_impl.cpp`
**Total Keywords:** 341

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Add`

```
            function_arguments.emplace_back(expr_ptr->left_);
            std::shared_ptr<BaseExpression> right_expr = CastExpression::AddCastToType(r...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `AddCastToType`

```
            function_arguments.emplace_back(expr_ptr->left_);
            std::shared_ptr<BaseExpression> right_expr = CastExpression::AddCastToType(r...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Aggregate`

```

            auto aggregate_function_set_ptr = static_pointer_cast<AggregateFunctionSet>(function_set_ptr);
            AggregateFunction first_functi...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `AggregateExpression`

```
            arguments.emplace_back(argument);
            auto first_function_expr = std::make_shared<AggregateExpression>(first_function, arguments);...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `AggregateFunction`

```

            auto aggregate_function_set_ptr = static_pointer_cast<AggregateFunctionSet>(function_set_ptr);
            AggregateFunction first_functi...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `AggregateFunctionSet`

```

            auto aggregate_function_set_ptr = static_pointer_cast<AggregateFunctionSet>(function_set_ptr);
            AggregateFunction first_functi...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `aggregate`

```
import :function_expression;
import :aggregate_expression;
import :cast_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `aggregate_expression`

```
import :function_expression;
import :aggregate_expression;
import :cast_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `aggregate_function`

```
import :scalar_function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `aggregate_function_set`

```
import :scalar_function_set;
import :aggregate_function_set;
import :aggregate_function;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `aggregate_function_set_ptr`

```

            auto aggregate_function_set_ptr = static_pointer_cast<AggregateFunctionSet>(function_set_ptr);
            AggregateFunction first_functi...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `aggregate_index`

```
            u64 group_by_index = bind_context->GenerateTableIndex();
            u64 aggregate_index = bind_context->GenerateTableIndex();
           ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `aggregate_node`

```
            u64 aggregate_index = bind_context->GenerateTableIndex();
            std::shared_ptr<LogicalAggregate> aggregate_node =
                s...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `aggregates`

```
            std::vector<std::shared_ptr<BaseExpression>> groups; // empty group by list
            std::vector<std::shared_ptr<BaseExpression>> aggre...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `alias`

```
            u64 logical_node_id = bind_context->GetNewLogicalNodeId();
            std::string alias = fmt::format("cross_product{}", logical_node_id)...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `also`

```
    // 2. Call different function to resolve uncorrelated subquery and correlated subquery.
    // 3. If the subquery also has another subquery nested...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `another`

```
    // 2. Call different function to resolve uncorrelated subquery and correlated subquery.
    // 3. If the subquery also has another subquery nested...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `any`

```
        case SubqueryType::kAny: {
            Status status = Status::SyntaxError("Unnest correlated any subquery.");
            RecoverableError(st...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `argument`

```

            std::shared_ptr<ColumnExpression> argument = ColumnExpression::Make(expr_ptr->Type(),
                                                   ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `arguments`

```

            std::vector<std::shared_ptr<BaseExpression>> arguments;
            arguments.emplace_back(argument);
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `auto`

```
    // 1. Check the subquery type: uncorrelated subquery or correlated subquery.
    auto subquery_expr_ptr = static_cast<SubqueryExpression *>(expr_p...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `BaseExpression`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `BindContext`

```
                                      QueryContext *query_context,
                                      const std::shared_ptr<BindContext> &bind_cont...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `BoundCastFunc`

```
            } else {
                BoundCastFunc cast = CastFunction::GetBoundFunc(*subplan_column_types->at(0), expr_ptr->left_->Type());
         ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `BuildPlan`

```

    auto right = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    // TODO: if the correlated information of the subquery...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `base_expression`

```
import :logical_node;
import :base_expression;
import :subquery_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `bind`

```
import :subquery_unnest;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `bind_context`

```
import :query_context;
import :bind_context;
import :expression_type;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `binding`

```
import :subquery_unnest;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `bound_cast_func`

```
import :cast_function;
import :bound_cast_func;
import :cast_table;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `bound_select_statement_ptr_`

```

    auto right = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    // TODO: if the correlated information of the subquery...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `break`

```
            RecoverableError(status);
            break;
        }
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Call`

```
                                      const std::shared_ptr<BindContext> &bind_context) {
    // 2. Call Unnest Subquery to resolve subquery
    if (e...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `CastExpression`

```
            function_arguments.emplace_back(expr_ptr->left_);
            std::shared_ptr<BaseExpression> right_expr = CastExpression::AddCastToType(r...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `CastFunction`

```
            } else {
                BoundCastFunc cast = CastFunction::GetBoundFunc(*subplan_column_types->at(0), expr_ptr->left_->Type());
         ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Check`

```
                                                               const std::shared_ptr<BindContext> &bind_context) {
    // 1. Check the subquery type: ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Column`

```
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "first");
            ColumnBinding limit_column...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `ColumnBinding`

```
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "first");
            ColumnBinding limit_column...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `ColumnExpression`

```

            std::shared_ptr<ColumnExpression> argument = ColumnExpression::Make(expr_ptr->Type(),
                                                   ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Construct`

```
        case SubqueryType::kExists: {
            // Construct following plan tree:
            // CrossProduct
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Correlated`

```

std::shared_ptr<BaseExpression> SubqueryUnnest::UnnestCorrelated(SubqueryExpression *expr_ptr,
                                                      ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `CorrelatedColumnBaseIndex`

```
            std::vector<std::shared_ptr<BaseExpression>> join_conditions;
            size_t correlated_base_index = dependent_join_flattener.Correlat...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `CrossProduct`

```
            std::string alias = fmt::format("cross_product{}", logical_node_id);
            std::shared_ptr<LogicalCrossProduct> cross_product_node =...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `can`

```
        if (table_index != correlated_columns[idx]->binding().table_idx) {
            Status status = Status::SyntaxError("Correlated columns can be ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `case`

```

        case SubqueryType::kScalar: {
            // Step1 Generate limit operator on the subquery
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `cast`

```
import :aggregate_expression;
import :cast_expression;
import :in_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `cast_expr`

```
import :aggregate_expression;
import :cast_expression;
import :in_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `cast_expression`

```
import :aggregate_expression;
import :cast_expression;
import :in_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `cast_function`

```
import :aggregate_function;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `cast_table`

```
import :bound_cast_func;
import :cast_table;
import :new_catalog;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `catalog`

```
import :cast_table;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `column`

```
import :subquery_unnest;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `column_binding`

```
import :subquery_unnest;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `column_count`

```
    // Valid the correlated columns are from one table.
    size_t column_count = correlated_columns.size();
    size_t table_index = correlated_colum...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `column_expression`

```
import :subquery_expression;
import :column_expression;
import :status;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `column_idx`

```
                                                                                "0",
                                                                 ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `column_name`

```
            const std::vector<ColumnBinding> &subplan_column_bindings = dependent_join->GetColumnBindings();
            const std::shared_ptr<std::ve...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `columns`

```
                                                                 const std::shared_ptr<BindContext> &bind_context) {
    auto &correlated_columns = bi...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `comparison`

```

            // IN comparison
            std::vector<std::shared_ptr<BaseExpression>> in_arguments;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `condition`

```

            // 2. Generate condition expression;
            std::vector<std::shared_ptr<BaseExpression>> function_arguments;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `conditions`

```

            std::vector<std::shared_ptr<BaseExpression>> conditions;
            conditions.emplace_back(function_expr_ptr);
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `const`

```
                                      QueryContext *query_context,
                                      const std::shared_ptr<BindContext> &bind_cont...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `context`

```
import :status;
import :query_context;
import :bind_context;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `correlated`

```
                                                               const std::shared_ptr<BindContext> &bind_context) {
    // 1. Check the subquery type: ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `correlated_base_index`

```
            std::vector<std::shared_ptr<BaseExpression>> join_conditions;
            size_t correlated_base_index = dependent_join_flattener.Correlat...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `correlated_column_exprs_`

```
                                                                 const std::shared_ptr<BindContext> &bind_context) {
    auto &correlated_columns = bi...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `correlated_column_index`

```
        auto &left_column_expr = correlated_columns[idx];
        size_t correlated_column_index = correlated_base_index + idx;
        if (correlated...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `correlated_columns`

```
                                                                 const std::shared_ptr<BindContext> &bind_context) {
    auto &correlated_columns = bi...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `count`

```
            // |-> left plan tree
            // |-> Project (count_star = 1)
            //     |-> Aggregate( count(*) as count_start)
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `count_star`

```
            // |-> left plan tree
            // |-> Project (count_star = 1)
            //     |-> Aggregate( count(*) as count_start)
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `count_start`

```
            // |-> Project (count_star = 1)
            //     |-> Aggregate( count(*) as count_start)
            //         |-> Limit (1)
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `cross`

```
import :logical_aggregate;
import :logical_cross_product;
import :function_set;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `cross_product`

```
import :logical_aggregate;
import :logical_cross_product;
import :function_set;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `cross_product_node`

```
            std::string alias = fmt::format("cross_product{}", logical_node_id);
            std::shared_ptr<LogicalCrossProduct> cross_product_node =...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## D

### `DataType`

```
            const std::shared_ptr<std::vector<std::string>> &subplan_column_names = dependent_join->GetOutputNames();
            const std::shared_pt...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `DependentJoinFlattener`

```
        case SubqueryType::kExists: {
            DependentJoinFlattener dependent_join_flattener(bind_context, query_context);

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `DetectCorrelatedExpressions`

```

            dependent_join_flattener.DetectCorrelatedExpressions(subquery_plan);

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import join_reference;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Unknown subquery type.");
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `dependent`

```
import :value;
import :dependent_join_flattener;
import :value_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `dependent_join`

```
import :value;
import :dependent_join_flattener;
import :value_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `dependent_join_flattener`

```
import :value;
import :dependent_join_flattener;
import :value_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `different`

```

    // 2. Call different function to resolve uncorrelated subquery and correlated subquery.
    // 3. If the subquery also has another subquery neste...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `down`

```

            // Push down the dependent join
            auto dependent_join = dependent_join_flattener.PushDependentJoin(subquery_plan);
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## E

### `EXISTS`

```
            //             |-> right plan tree
            Status status = Status::SyntaxError("Plan EXISTS uncorrelated subquery");
            Recov...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `ExpressionType`

```
    // 2. Call Unnest Subquery to resolve subquery
    if (expr_ptr->type() == ExpressionType::kSubQuery) {
        // Subquery, need to be unnested.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `else`

```
                function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "=");
            } else {
                function_set_ptr = NewCatalog:...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `emplace_back`

```
            std::vector<std::shared_ptr<BaseExpression>> arguments;
            arguments.emplace_back(argument);
            auto first_function_expr...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `empty`

```

            std::vector<std::shared_ptr<BaseExpression>> groups; // empty group by list
            std::vector<std::shared_ptr<BaseExpression>> aggr...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `equi_function`

```
            auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
            ScalarFunction equi_function = scalar...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `expr_ptr`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `expression`

```
import :logical_node;
import :base_expression;
import :subquery_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `expression_type`

```
import :bind_context;
import :expression_type;
import :value;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## F

### `FunctionExpression`

```

            std::shared_ptr<FunctionExpression> function_expr_ptr = std::make_shared<FunctionExpression>(equi_function, function_arguments);

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `FunctionSet`

```
            NewCatalog *catalog = query_context->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::Get...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `false`

```
            std::shared_ptr<LogicalLimit> limit_node =
                std::make_shared<LogicalLimit>(bind_context->GetNewLogicalNodeId(), nullptr, li...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `first`

```
            limit_node->set_left_node(subquery_plan);
            // Step2 Generate aggregate first operator on the limit operator
            NewCata...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `first_function`

```
            auto aggregate_function_set_ptr = static_pointer_cast<AggregateFunctionSet>(function_set_ptr);
            AggregateFunction first_functio...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `first_function_expr`

```
            arguments.emplace_back(argument);
            auto first_function_expr = std::make_shared<AggregateExpression>(first_function, arguments);...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `fmt`

```
            u64 logical_node_id = bind_context->GetNewLogicalNodeId();
            std::string alias = fmt::format("cross_product{}", logical_node_id)...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `following`

```
        case SubqueryType::kExists: {
            // Construct following plan tree:
            // CrossProduct
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `format`

```
    auto right = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    // TODO: if the correlated information of the subquery ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `from`

```

    // Valid the correlated columns are from one table.
    size_t column_count = correlated_columns.size();
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `function`

```
import :value_expression;
import :function_expression;
import :aggregate_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `function_arguments`

```
            // 2. Generate condition expression;
            std::vector<std::shared_ptr<BaseExpression>> function_arguments;
            function_arg...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `function_expr_ptr`

```

            std::shared_ptr<FunctionExpression> function_expr_ptr = std::make_shared<FunctionExpression>(equi_function, function_arguments);

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `function_expression`

```
import :value_expression;
import :function_expression;
import :aggregate_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `function_set`

```
import :logical_cross_product;
import :function_set;
import :scalar_function;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `function_set_ptr`

```
            NewCatalog *catalog = query_context->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::Get...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## G

### `Generate`

```
        case SubqueryType::kScalar: {
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GenerateJoinConditions`

```

            GenerateJoinConditions(query_context, join_conditions, correlated_columns, subplan_column_bindings, correlated_base_index);

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GenerateTableIndex`

```
            aggregates.emplace_back(first_function_expr);
            u64 group_by_index = bind_context->GenerateTableIndex();
            u64 aggrega...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GetBoundFunc`

```
            } else {
                BoundCastFunc cast = CastFunction::GetBoundFunc(*subplan_column_types->at(0), expr_ptr->left_->Type());
         ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GetColumnBindings`

```
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "first");
            ColumnBinding limit_column...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GetFunctionSetByName`

```
            NewCatalog *catalog = query_context->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::Get...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GetMostMatchFunction`

```
            auto aggregate_function_set_ptr = static_pointer_cast<AggregateFunctionSet>(function_set_ptr);
            AggregateFunction first_functio...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GetNewLogicalNodeId`

```
            std::shared_ptr<LogicalLimit> limit_node =
                std::make_shared<LogicalLimit>(bind_context->GetNewLogicalNodeId(), nullptr, li...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GetOutputNames`

```
            // Generate result expression
            std::shared_ptr<std::vector<std::string>> right_names = dependent_join->GetOutputNames();
      ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `GetOutputTypes`

```
            const std::shared_ptr<std::vector<std::string>> &subplan_column_names = dependent_join->GetOutputNames();
            const std::shared_pt...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `get`

```
    // 1. Check the subquery type: uncorrelated subquery or correlated subquery.
    auto subquery_expr_ptr = static_cast<SubqueryExpression *>(expr_p...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `group`

```

            std::vector<std::shared_ptr<BaseExpression>> groups; // empty group by list
            std::vector<std::shared_ptr<BaseExpression>> aggr...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `group_by_index`

```
            aggregates.emplace_back(first_function_expr);
            u64 group_by_index = bind_context->GenerateTableIndex();
            u64 aggrega...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `groups`

```

            std::vector<std::shared_ptr<BaseExpression>> groups; // empty group by list
            std::vector<std::shared_ptr<BaseExpression>> aggr...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## H

### `has`

```
    // 2. Call different function to resolve uncorrelated subquery and correlated subquery.
    // 3. If the subquery also has another subquery nested...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## I

### `InExpression`

```

            std::shared_ptr<InExpression> in_expression_ptr = std::make_shared<InExpression>(in_type, expr_ptr->left_, in_arguments);

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `InType`

```

            InType in_type = expr_ptr->subquery_type_ == SubqueryType::kIn ? InType::kIn : InType::kNotIn;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `idx`

```
                                                                                subquery_plan->name(),
                                               ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `implement`

```
    }
    UnrecoverableError("Not implement to unnest uncorrelated subquery.");
    return nullptr;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `import`

```

import :subquery_unnest;
import :column_binding;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `in_arguments`

```
            // IN comparison
            std::vector<std::shared_ptr<BaseExpression>> in_arguments;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `in_expression`

```
import :cast_expression;
import :in_expression;
import :logical_join;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `in_expression_ptr`

```

            std::shared_ptr<InExpression> in_expression_ptr = std::make_shared<InExpression>(in_type, expr_ptr->left_, in_arguments);

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `in_type`

```

            InType in_type = expr_ptr->subquery_type_ == SubqueryType::kIn ? InType::kIn : InType::kNotIn;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `index`

```
            aggregates.emplace_back(first_function_expr);
            u64 group_by_index = bind_context->GenerateTableIndex();
            u64 aggrega...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:subquery_unnest.impl;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:subquery_unnest.impl;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `infinity_exception`

```
import :new_catalog;
import :infinity_exception;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `information`

```
    auto right = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    // TODO: if the correlated information of the subquery ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `inner`

```

            // Generate inner join
            std::vector<std::shared_ptr<BaseExpression>> join_conditions;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `isn`

```
    auto result = UnnestUncorrelated(subquery_expr_ptr, root, right, query_context, bind_context);
    // If it isn't a correlated subquery

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## J

### `JoinType`

```
            std::shared_ptr<LogicalJoin> join_node =
                std::make_shared<LogicalJoin>(logical_node_id, JoinType::kMark, alias, conditions...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `join`

```
import :value;
import :dependent_join_flattener;
import :value_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `join_conditions`

```
            // Generate inner join
            std::vector<std::shared_ptr<BaseExpression>> join_conditions;
            size_t correlated_base_index ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `join_node`

```
            std::string alias = fmt::format("logical_join{}", logical_node_id);
            std::shared_ptr<LogicalJoin> join_node =
                s...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `join_reference`

```
import data_type;
import join_reference;
import subquery_expr;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Limit`

```
            std::shared_ptr<ValueExpression> offset_expression = std::make_shared<ValueExpression>(Value::MakeBigInt(0));
            std::shared_ptr<...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `LogicalAggregate`

```
            u64 aggregate_index = bind_context->GenerateTableIndex();
            std::shared_ptr<LogicalAggregate> aggregate_node =
                s...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `LogicalCrossProduct`

```
            std::string alias = fmt::format("cross_product{}", logical_node_id);
            std::shared_ptr<LogicalCrossProduct> cross_product_node =...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `LogicalJoin`

```
            std::string alias = fmt::format("logical_join{}", logical_node_id);
            std::shared_ptr<LogicalJoin> join_node =
                s...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `LogicalLimit`

```
            std::shared_ptr<ValueExpression> offset_expression = std::make_shared<ValueExpression>(Value::MakeBigInt(0));
            std::shared_ptr<...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `LogicalNode`

```
void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &r...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `left`

```

            limit_node->set_left_node(subquery_plan);
            // Step2 Generate aggregate first operator on the limit operator
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `left_`

```

            limit_node->set_left_node(subquery_plan);
            // Step2 Generate aggregate first operator on the limit operator
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `left_column_expr`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        auto &left_column_expr = correlated_columns[idx];
        size_t correlated_column_index...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `limit_column_binding`

```
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "first");
            ColumnBinding limit_column...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `limit_expression`

```
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_expression = std::make_shared<ValueExp...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `limit_node`

```
            std::shared_ptr<ValueExpression> offset_expression = std::make_shared<ValueExpression>(Value::MakeBigInt(0));
            std::shared_ptr<...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `list`

```

            std::vector<std::shared_ptr<BaseExpression>> groups; // empty group by list
            std::vector<std::shared_ptr<BaseExpression>> aggr...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `logical_aggregate`

```
import :logical_limit;
import :logical_aggregate;
import :logical_cross_product;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `logical_cross_product`

```
import :logical_aggregate;
import :logical_cross_product;
import :function_set;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `logical_join`

```
import :in_expression;
import :logical_join;
import :logical_limit;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `logical_limit`

```
import :logical_join;
import :logical_limit;
import :logical_aggregate;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `logical_node`

```
import :column_binding;
import :logical_node;
import :base_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `logical_node_id`

```
            // Step3 Generate cross product on the root and subquery plan
            u64 logical_node_id = bind_context->GetNewLogicalNodeId();
     ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## M

### `Make`

```
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_expression = std::make_shared<ValueExp...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `MakeBigInt`

```
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_expression = std::make_shared<ValueExp...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `make_shared`

```
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_expression = std::make_shared<ValueExp...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `mark`

```

            // 3. Generate mark join
            u64 logical_node_id = bind_context->GetNewLogicalNodeId();
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `mark_column`

```
            std::shared_ptr<std::vector<std::string>> right_names = dependent_join->GetOutputNames();
            std::shared_ptr<ColumnExpression> ma...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `mark_index_`

```
                std::make_shared<LogicalJoin>(logical_node_id, JoinType::kMark, alias, conditions, root, subquery_plan);
            join_node->mark_i...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `module`

```

module infinity_core:subquery_unnest.impl;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## N

### `NOT`

```

            // Add NOT function on the mark column
            NewCatalog *catalog = query_context->storage()->new_catalog();
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Name`

```
            NewCatalog *catalog = query_context->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::Get...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `NewCatalog`

```
            // Step2 Generate aggregate first operator on the limit operator
            NewCatalog *catalog = query_context->storage()->new_catalog()...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Not`

```
        }
        case SubqueryType::kNotExists: {
            Status status = Status::SyntaxError("Plan not EXISTS uncorrelated subquery");
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `need`

```
    if (expr_ptr->type() == ExpressionType::kSubQuery) {
        // Subquery, need to be unnested.
        UnnestSubquery(expr_ptr, root, query_contex...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `nested`

```
    if (expr_ptr->type() == ExpressionType::kSubQuery) {
        // Subquery, need to be unnested.
        UnnestSubquery(expr_ptr, root, query_contex...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `new`

```
import :cast_table;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `new_catalog`

```
import :cast_table;
import :new_catalog;
import :infinity_exception;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `now`

```
        default: {
            UnrecoverableError("Unknown subquery type.");
        }
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `nullptr`

```
            std::shared_ptr<LogicalLimit> limit_node =
                std::make_shared<LogicalLimit>(bind_context->GetNewLogicalNodeId(), nullptr, li...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `offset_expression`

```
            std::shared_ptr<ValueExpression> limit_expression = std::make_shared<ValueExpression>(Value::MakeBigInt(1));
            std::shared_ptr<V...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `on`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `one`

```

    // Valid the correlated columns are from one table.
    size_t column_count = correlated_columns.size();
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `only`

```
        if (table_index != correlated_columns[idx]->binding().table_idx) {
            Status status = Status::SyntaxError("Correlated columns can be ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `operator`

```
        case SubqueryType::kScalar: {
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `out`

```

            // 4. Generate output expression
            std::shared_ptr<ColumnExpression> result =
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `output`

```

            // 4. Generate output expression
            std::shared_ptr<ColumnExpression> result =
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## P

### `Plan`

```

    auto right = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    // TODO: if the correlated information of the subquery...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Project`

```
            // |-> left plan tree
            // |-> Project (count_star = 1)
            //     |-> Aggregate( count(*) as count_start)
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Push`

```

            // Push down the dependent join
            auto dependent_join = dependent_join_flattener.PushDependentJoin(subquery_plan);
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `PushDependentJoin`

```
            // Push down the dependent join
            auto dependent_join = dependent_join_flattener.PushDependentJoin(subquery_plan);
            c...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `plan`

```
                                                                   std::shared_ptr<LogicalNode> &root,
                                               ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `product`

```
import :logical_aggregate;
import :logical_cross_product;
import :function_set;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## Q

### `QueryContext`

```
                                      std::shared_ptr<LogicalNode> &root,
                                      QueryContext *query_context,
         ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `query_context`

```
import :status;
import :query_context;
import :bind_context;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::SyntaxError("Plan EXISTS uncorrelated subquery");
            RecoverableError(status);
            break;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Return`

```
            root = cross_product_node;
            // Step4 Return the first column of the cross product as the result
            std::shared_ptr<Col...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `range`

```
            Status status =
                Status::SyntaxError(fmt::format("Column index is out of range.{}/{}", correlated_column_index, subplan_col...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `recursively`

```
    // 2. Call different function to resolve uncorrelated subquery and correlated subquery.
    // 3. If the subquery also has another subquery nested...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `resolve`

```
                                      const std::shared_ptr<BindContext> &bind_context) {
    // 2. Call Unnest Subquery to resolve subquery
    if (e...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `result`

```
    // Check the correlated information
    auto result = UnnestUncorrelated(subquery_expr_ptr, root, right, query_context, bind_context);
    // If i...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `return`

```

    return result;
}
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `right_column`

```
            // 1. Generate right column expression
            ColumnBinding right_column_binding = subquery_plan->GetColumnBindings()[0];
           ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `right_column_binding`

```
            // 1. Generate right column expression
            ColumnBinding right_column_binding = subquery_plan->GetColumnBindings()[0];
           ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `right_column_expr`

```
        auto &right_column_binding = subplan_column_bindings[correlated_column_index];
        std::shared_ptr<ColumnExpression> right_column_expr = C...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `right_expr`

```
            function_arguments.emplace_back(expr_ptr->left_);
            std::shared_ptr<BaseExpression> right_expr = CastExpression::AddCastToType(r...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `right_first_output_binding`

```
            std::shared_ptr<std::vector<std::string>> right_names = dependent_join->GetOutputNames();
            ColumnBinding right_first_output_bin...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `right_names`

```
            // Generate result expression
            std::shared_ptr<std::vector<std::string>> right_names = dependent_join->GetOutputNames();
      ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `root`

```
void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &r...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
            }
            auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
            ScalarFunction equi_fun...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
            }
            auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
            ScalarFunction equi_fun...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Status`

```
            //             |-> right plan tree
            Status status = Status::SyntaxError("Plan EXISTS uncorrelated subquery");
            Recov...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Step1`

```
        case SubqueryType::kScalar: {
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Step2`

```
            limit_node->set_left_node(subquery_plan);
            // Step2 Generate aggregate first operator on the limit operator
            NewCata...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Step3`

```

            // Step3 Generate cross product on the root and subquery plan
            u64 logical_node_id = bind_context->GetNewLogicalNodeId();
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Step4`

```
            root = cross_product_node;
            // Step4 Return the first column of the cross product as the result
            std::shared_ptr<Col...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Subquery`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `SubqueryExpression`

```
    // 1. Check the subquery type: uncorrelated subquery or correlated subquery.
    auto subquery_expr_ptr = static_cast<SubqueryExpression *>(expr_p...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `SubqueryType`

```

        case SubqueryType::kScalar: {
            // Step1 Generate limit operator on the subquery
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `SubqueryUnnest`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `SyntaxError`

```
            //             |-> right plan tree
            Status status = Status::SyntaxError("Plan EXISTS uncorrelated subquery");
            Recov...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `scalar_function`

```
import :function_set;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :aggregate_function_set;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `scalar_function_set_ptr`

```
            }
            auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
            ScalarFunction equi_fun...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `set_left_node`

```

            limit_node->set_left_node(subquery_plan);
            // Step2 Generate aggregate first operator on the limit operator
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `shared_ptr`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `should`

```
    auto right = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    // TODO: if the correlated information of the subquery ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `size`

```
    // Valid the correlated columns are from one table.
    size_t column_count = correlated_columns.size();
    size_t table_index = correlated_colum...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `size_t`

```
    // Valid the correlated columns are from one table.
    size_t column_count = correlated_columns.size();
    size_t table_index = correlated_colum...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `static_cast`

```
    // 1. Check the subquery type: uncorrelated subquery or correlated subquery.
    auto subquery_expr_ptr = static_cast<SubqueryExpression *>(expr_p...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `static_pointer_cast`

```

            auto aggregate_function_set_ptr = static_pointer_cast<AggregateFunctionSet>(function_set_ptr);
            AggregateFunction first_functi...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `status`

```
import :column_expression;
import :status;
import :query_context;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `std`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `storage`

```
            // Step2 Generate aggregate first operator on the limit operator
            NewCatalog *catalog = query_context->storage()->new_catalog()...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `stored`

```
    auto right = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    // TODO: if the correlated information of the subquery ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `string`

```
            u64 logical_node_id = bind_context->GetNewLogicalNodeId();
            std::string alias = fmt::format("cross_product{}", logical_node_id)...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subplan_column_bindings`

```
            auto dependent_join = dependent_join_flattener.PushDependentJoin(subquery_plan);
            const std::vector<ColumnBinding> &subplan_col...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subplan_column_names`

```
            const std::vector<ColumnBinding> &subplan_column_bindings = dependent_join->GetColumnBindings();
            const std::shared_ptr<std::ve...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subplan_column_types`

```
            const std::shared_ptr<std::vector<std::string>> &subplan_column_names = dependent_join->GetOutputNames();
            const std::shared_pt...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subquery`

```

module infinity_core:subquery_unnest.impl;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subquery_expr`

```
import :base_expression;
import :subquery_expression;
import :column_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subquery_expr_ptr`

```
    // 1. Check the subquery type: uncorrelated subquery or correlated subquery.
    auto subquery_expr_ptr = static_cast<SubqueryExpression *>(expr_p...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subquery_expression`

```
import :base_expression;
import :subquery_expression;
import :column_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subquery_output_column`

```

            std::shared_ptr<ColumnExpression> subquery_output_column = ColumnExpression::Make(*subplan_column_types->at(0),
                         ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subquery_plan`

```
                                                                   std::shared_ptr<LogicalNode> &root,
                                               ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subquery_type_`

```
                                                                   const std::shared_ptr<BindContext> &bind_context) {
    switch (expr_ptr->subquery_...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `subquery_unnest`

```

module infinity_core:subquery_unnest.impl;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `switch`

```
                                                                   const std::shared_ptr<BindContext> &bind_context) {
    switch (expr_ptr->subquery_...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## T

### `TODO`

```
    auto right = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    // TODO: if the correlated information of the subquery ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Type`

```
    // 2. Call Unnest Subquery to resolve subquery
    if (expr_ptr->type() == ExpressionType::kSubQuery) {
        // Subquery, need to be unnested.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `table`

```
import :bound_cast_func;
import :cast_table;
import :new_catalog;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `table_idx`

```
                                                                                subquery_plan->name(),
                                               ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `table_index`

```
    size_t column_count = correlated_columns.size();
    size_t table_index = correlated_columns[0]->binding().table_idx;
    for (size_t idx = 1; idx...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `table_name`

```
        std::shared_ptr<ColumnExpression> right_column_expr = ColumnExpression::Make(left_column_expr->Type(),
                                       ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `to`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `tree`

```
        case SubqueryType::kExists: {
            // Construct following plan tree:
            // CrossProduct
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `type`

```
import :bind_context;
import :expression_type;
import :value;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## U

### `Unknown`

```
        default: {
            UnrecoverableError("Unknown subquery type.");
        }
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Unnest`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `UnnestCorrelated`

```

std::shared_ptr<BaseExpression> SubqueryUnnest::UnnestCorrelated(SubqueryExpression *expr_ptr,
                                                      ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `UnnestSubqueries`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `UnnestSubquery`

```
        // Subquery, need to be unnested.
        UnnestSubquery(expr_ptr, root, query_context, bind_context);
    }
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `UnnestUncorrelated`

```
    // Check the correlated information
    auto result = UnnestUncorrelated(subquery_expr_ptr, root, right, query_context, bind_context);
    // If i...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Unreachable`

```
    }
    UnrecoverableError("Unreachable");
    return nullptr;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError("Unknown subquery type.");
        }
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `u64`

```
            aggregates.emplace_back(first_function_expr);
            u64 group_by_index = bind_context->GenerateTableIndex();
            u64 aggrega...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `uncorrelated`

```
                                                               const std::shared_ptr<BindContext> &bind_context) {
    // 1. Check the subquery type: ...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `unnest`

```

module infinity_core:subquery_unnest.impl;

```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `unnested`

```
    if (expr_ptr->type() == ExpressionType::kSubQuery) {
        // Subquery, need to be unnested.
        UnnestSubquery(expr_ptr, root, query_contex...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## V

### `Valid`

```

    // Valid the correlated columns are from one table.
    size_t column_count = correlated_columns.size();
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Value`

```
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_expression = std::make_shared<ValueExp...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `ValueExpression`

```
            // Step1 Generate limit operator on the subquery
            std::shared_ptr<ValueExpression> limit_expression = std::make_shared<ValueExp...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `value`

```
import :expression_type;
import :value;
import :dependent_join_flattener;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `value_expression`

```
import :dependent_join_flattener;
import :value_expression;
import :function_expression;
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `vector`

```

            std::vector<std::shared_ptr<BaseExpression>> arguments;
            arguments.emplace_back(argument);
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `void`

```

void SubqueryUnnest::UnnestSubqueries(std::shared_ptr<BaseExpression> &expr_ptr,
                                      std::shared_ptr<LogicalNode> &...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](subquery_unnest_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
