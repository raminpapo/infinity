# Keywords Index: dependent_join_flattener_impl.cpp

**Source:** `src/planner/subquery/dependent_join_flattener_impl.cpp`
**Total Keywords:** 282

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `aggregate_node`

```
            // Push the correlated column to the group by list
            LogicalAggregate *aggregate_node = (LogicalAggregate *)subquery_plan.get();...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `alias`

```
            u64 logical_node_id = bind_context_ptr_->GetNewLogicalNodeId();
            std::string alias = "logical_join";
            alias += std::...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `all`

```

    // 2. if no correlated expression in this operator. which means all correlated expressions are unnested
    if (!operator2correlated_expression_m...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `any`

```

            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `auto`

```
            // Push down the dependent join
            auto pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
            subquery...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `BaseExpression`

```
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "=");
            std::vector<std::shared_ptr<Ba...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `BaseTableRef`

```

    std::shared_ptr<BaseTableRef> base_table_ref = std::make_shared<BaseTableRef>(table_binding_ptr->table_info_,
                                   ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Binding`

```

    const Binding *table_binding_ptr = bind_context_ptr_->GetBindingFromCurrentOrParentByName(correlated_columns[0]->table_name());
    if (table_bin...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Both`

```

            // Both sides have correlated expression
            auto left_pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `BuildNoCorrelatedInternal`

```
    if (!operator2correlated_expression_map_[subquery_plan->node_id()]) {
        return BuildNoCorrelatedInternal(subquery_plan);
    }
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `base_binding_`

```
            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `base_expression`

```
import :function_expression;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `base_table_ref`

```
import :binding;
import :base_table_ref;
import :new_catalog;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `before`

```
std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoinInternal(const std::shared_ptr<LogicalNode> &subquery_plan) {
    // 1. Validate...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `bind_context_ptr_`

```
bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detecto...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `binding`

```
import :column_expression;
import :binding;
import :base_table_ref;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `block_index`

```
import :rewrite_correlated_expression;
import :block_index;
import :query_context;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `block_index_`

```
                                                                                  column_ids,
                                                        ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `bool`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `break`

```

            break;
        }
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Can`

```
        case LogicalNodeType::kIntersect: {
            Status status = Status::SyntaxError("Can't push down through set operation node");
           ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Catalog`

```

            NewCatalog *catalog = query_context_->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::G...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Check`

```

    // Check child.
    if (logical_node->left_node().get() != nullptr) {
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `ColumnExpression`

```
            for (size_t idx = 0; idx < column_count; ++idx) {
                std::shared_ptr<ColumnExpression> correlated_column = bind_context_ptr_-...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Correlated`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `CorrelatedExpressionsDetector`

```
bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detecto...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `case`

```
    switch (subquery_plan->operator_type()) {
        case LogicalNodeType::kAggregate: {
            // Push down the dependent join
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `catalog`

```
import :base_table_ref;
import :new_catalog;
import :function_set;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `checked`

```
std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoinInternal(const std::shared_ptr<LogicalNode> &subquery_plan) {
    // 1. Validate...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `child`

```

    // Check child.
    if (logical_node->left_node().get() != nullptr) {
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `column`

```
import :base_expression;
import :column_expression;
import :binding;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `column_count`

```
            LogicalAggregate *aggregate_node = (LogicalAggregate *)subquery_plan.get();
            size_t column_count = bind_context_ptr_->correlate...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `column_expression`

```
import :base_expression;
import :column_expression;
import :binding;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `column_ids`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    std::vector...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `column_idx`

```
                                                                                      correlated_column->column_name(),
                              ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `column_name`

```
                                                                                      base_binding_.table_idx,
                                       ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `column_names`

```
    // Get the correlated column and generate table scan
    std::shared_ptr<std::vector<std::string>> column_names = std::make_shared<std::vector<std...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `column_types`

```
    std::shared_ptr<std::vector<std::string>> column_names = std::make_shared<std::vector<std::string>>();
    std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `condition`

```
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "=");
            std::vector<std::shared_ptr<Ba...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `const`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `contains`

```
    // 1. Validates if the logical node was checked in operator2correlated_expression_map_ before.
    if (!operator2correlated_expression_map_.contai...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `context`

```
import :block_index;
import :query_context;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `correlated`

```
import :corrlated_expr_detector;
import :rewrite_correlated_expression;
import :block_index;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `correlated_column`

```
bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detecto...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `correlated_column_exprs_`

```
bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detecto...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `correlated_columns`

```
std::shared_ptr<LogicalNode> DependentJoinFlattener::BuildNoCorrelatedInternal(const std::shared_ptr<LogicalNode> &subquery_plan) {
    const std::vec...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `correlated_expression_offset_`

```

            correlated_expression_offset_ = base_binding_.column_idx;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `correlated_map`

```

            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `corresponding`

```

            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `corrlated_expr_detector`

```
import :scalar_function_set;
import :corrlated_expr_detector;
import :rewrite_correlated_expression;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `cross`

```
import :logical_table_scan;
import :logical_cross_product;
import :logical_project;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `cross_product`

```
import :logical_table_scan;
import :logical_cross_product;
import :logical_project;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `cross_product_node`

```
    alias += std::to_string(logical_node_id);
    std::shared_ptr<LogicalCrossProduct> cross_product_node =
        std::make_shared<LogicalCrossProdu...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## D

### `DataType`

```
    std::shared_ptr<std::vector<std::string>> column_names = std::make_shared<std::vector<std::string>>();
    std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `DependentJoinFlattener`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `DetectCorrelatedExpressions`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `data_type`

```
import join_reference;
import data_type;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("Unsupported logical operator node");
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `dependent`

```

module infinity_core:dependent_join_flattener.impl;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `dependent_join_flattener`

```

module infinity_core:dependent_join_flattener.impl;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `detected`

```
    if (!operator2correlated_expression_map_.contains(subquery_plan->node_id())) {
        Status status = Status::SyntaxError(fmt::format("Logical no...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `detector`

```
import :scalar_function_set;
import :corrlated_expr_detector;
import :rewrite_correlated_expression;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `different`

```
        if (correlated_columns[idx]->binding().table_idx != table_index) {
            Status status = Status::SyntaxError(fmt::format("Correlated col...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `down`

```
        case LogicalNodeType::kAggregate: {
            // Push down the dependent join
            auto pushed_plan = PushDependentJoinInternal(subqu...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `emplace_back`

```
                                                                                      0);
                aggregate_node->groups_.emplace_back(new_col...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `entry`

```

            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `equi_function`

```
                auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
                ScalarFunction equi_function ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `expression`

```
import :logical_project;
import :function_expression;
import :base_expression;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `expressions`

```

    // 2. if no correlated expression in this operator. which means all correlated expressions are unnested
    if (!operator2correlated_expression_m...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `expressions_`

```
            size_t column_count = bind_context_ptr_->correlated_column_exprs_.size();
            project_node->expressions_.reserve(project_node->exp...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## F

### `FunctionExpression`

```

                std::shared_ptr<FunctionExpression> function_expr_ptr = std::make_shared<FunctionExpression>(equi_function, function_arguments);
    ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `FunctionSet`

```
            NewCatalog *catalog = query_context_->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::Ge...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `find`

```
    if (table_binding_ptr == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Can't find table: {} in binding context.", correlated...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `fmt`

```
    if (!operator2correlated_expression_map_.contains(subquery_plan->node_id())) {
        Status status = Status::SyntaxError(fmt::format("Logical no...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `format`

```
    if (!operator2correlated_expression_map_.contains(subquery_plan->node_id())) {
        Status status = Status::SyntaxError(fmt::format("Logical no...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `from`

```
        if (correlated_columns[idx]->binding().table_idx != table_index) {
            Status status = Status::SyntaxError(fmt::format("Correlated col...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `function_arguments`

```
                // Generate join condition expression
                std::vector<std::shared_ptr<BaseExpression>> function_arguments;
               ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `function_expr_ptr`

```

                std::shared_ptr<FunctionExpression> function_expr_ptr = std::make_shared<FunctionExpression>(equi_function, function_arguments);
    ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `function_expression`

```
import :logical_project;
import :function_expression;
import :base_expression;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `function_set`

```
import :new_catalog;
import :function_set;
import :scalar_function;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `function_set_ptr`

```
            NewCatalog *catalog = query_context_->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::Ge...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## G

### `Generate`

```

                // Generate join condition expression
                std::vector<std::shared_ptr<BaseExpression>> function_arguments;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Get`

```
            NewCatalog *catalog = query_context_->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::Ge...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `GetBindingFromCurrentOrParentByName`

```

    const Binding *table_binding_ptr = bind_context_ptr_->GetBindingFromCurrentOrParentByName(correlated_columns[0]->table_name());
    if (table_bin...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `GetFunctionSetByName`

```
            NewCatalog *catalog = query_context_->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::Ge...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `GetMostMatchFunction`

```
                auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
                ScalarFunction equi_function ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `GetNewLogicalNodeId`

```

            u64 logical_node_id = bind_context_ptr_->GetNewLogicalNodeId();
            std::string alias = "logical_join";
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `GetOutputNames`

```

    this->correlated_expression_offset_ = subquery_plan->GetOutputNames()->size();

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `generate`

```

    // Get the correlated column and generate table scan
    std::shared_ptr<std::vector<std::string>> column_names = std::make_shared<std::vector<st...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `get`

```
    // Check child.
    if (logical_node->left_node().get() != nullptr) {
        if (DetectCorrelatedExpressions(logical_node->left_node())) {
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `group`

```

            // Push the correlated column to the group by list
            LogicalAggregate *aggregate_node = (LogicalAggregate *)subquery_plan.get()...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `groupby_index_`

```
            // Update parent table information
            base_binding_.table_idx = aggregate_node->groupby_index_;
            base_binding_.column_...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `groups_`

```
            size_t column_count = bind_context_ptr_->correlated_column_exprs_.size();
            aggregate_node->groups_.reserve(aggregate_node->grou...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## H

### `have`

```

            // Both sides have correlated expression
            auto left_pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Invalid`

```
        }
        case LogicalNodeType::kInvalid: {
            UnrecoverableError("Invalid logical operator node");
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `IsCorrelated`

```

    bool is_correlated = detector.IsCorrelated();

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `idx`

```
            aggregate_node->groups_.reserve(aggregate_node->groups_.size() + column_count);
            for (size_t idx = 0; idx < column_count; ++idx...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `import`

```

import :dependent_join_flattener;
import :status;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:dependent_join_flattener.impl;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:dependent_join_flattener.impl;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `infinity_exception`

```
import :logical_node_type;
import :infinity_exception;
import :logical_aggregate;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `information`

```

            // Update parent table information
            base_binding_.table_idx = aggregate_node->groupby_index_;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import join_reference;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `involved`

```
        case LogicalNodeType::kPrepare: {
            Status status = Status::SyntaxError(fmt::format("Logical node {} should be involved in subquery....
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `is_correlated`

```

    bool is_correlated = detector.IsCorrelated();

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## J

### `JoinType`

```
            std::shared_ptr<LogicalJoin> logical_join = std::make_shared<LogicalJoin>(logical_node_id,
                                               ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `join`

```

module infinity_core:dependent_join_flattener.impl;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `join_conditions`

```
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "=");
            std::vector<std::shared_ptr<Ba...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `join_reference`

```
import internal_types;
import join_reference;
import data_type;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Logical`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `LogicalAggregate`

```
            // Push the correlated column to the group by list
            LogicalAggregate *aggregate_node = (LogicalAggregate *)subquery_plan.get();...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `LogicalCrossProduct`

```
    alias += std::to_string(logical_node_id);
    std::shared_ptr<LogicalCrossProduct> cross_product_node =
        std::make_shared<LogicalCrossProdu...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `LogicalJoin`

```
            alias += std::to_string(logical_node_id);
            std::shared_ptr<LogicalJoin> logical_join = std::make_shared<LogicalJoin>(logical_no...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `LogicalNode`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `LogicalNodeType`

```
    switch (subquery_plan->operator_type()) {
        case LogicalNodeType::kAggregate: {
            // Push down the dependent join
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `LogicalProject`

```
            // Push the correlated column to the project list
            LogicalProject *project_node = (LogicalProject *)subquery_plan.get();
      ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `LogicalTableScan`

```

    std::shared_ptr<LogicalTableScan> logical_table_scan =
        std::make_shared<LogicalTableScan>(bind_context_ptr_->GetNewLogicalNodeId(), base_...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `left_column_expr`

```

                std::shared_ptr<ColumnExpression> left_column_expr =
                    ColumnExpression::Make(bind_context_ptr_->correlated_column_...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `left_correlated_binding`

```
            auto left_pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
            auto left_correlated_binding = this->base_bindi...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `left_correlated_column_index`

```
            for (size_t idx = 0; idx < column_count; ++idx) {
                size_t left_correlated_column_index = left_correlated_binding.column_idx...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `left_has_correlated_expr`

```
        case LogicalNodeType::kCrossProduct: {
            bool left_has_correlated_expr = operator2correlated_expression_map_.contains(subquery_plan-...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `left_node`

```
    // Check child.
    if (logical_node->left_node().get() != nullptr) {
        if (DetectCorrelatedExpressions(logical_node->left_node())) {
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `left_pushed_plan`

```
            // Both sides have correlated expression
            auto left_pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
      ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `list`

```

            // Push the correlated column to the group by list
            LogicalAggregate *aggregate_node = (LogicalAggregate *)subquery_plan.get()...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical`

```
import :status;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical_aggregate`

```
import :infinity_exception;
import :logical_aggregate;
import :logical_join;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical_cross_product`

```
import :logical_table_scan;
import :logical_cross_product;
import :logical_project;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical_join`

```
import :logical_aggregate;
import :logical_join;
import :logical_table_scan;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical_node`

```
import :status;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical_node_id`

```

            u64 logical_node_id = bind_context_ptr_->GetNewLogicalNodeId();
            std::string alias = "logical_join";
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :infinity_exception;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical_project`

```
import :logical_cross_product;
import :logical_project;
import :function_expression;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `logical_table_scan`

```
import :logical_join;
import :logical_table_scan;
import :logical_cross_product;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## M

### `Make`

```
                std::shared_ptr<ColumnExpression> correlated_column = bind_context_ptr_->correlated_column_exprs_[idx];
                std::shared_pt...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `make_shared`

```

                std::shared_ptr<FunctionExpression> function_expr_ptr = std::make_shared<FunctionExpression>(equi_function, function_arguments);
    ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `means`

```

    // 2. if no correlated expression in this operator. which means all correlated expressions are unnested
    if (!operator2correlated_expression_m...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `module`

```

module infinity_core:dependent_join_flattener.impl;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## N

### `NewCatalog`

```

            NewCatalog *catalog = query_context_->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::G...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `new_catalog`

```
import :base_table_ref;
import :new_catalog;
import :function_set;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `new_column`

```
                std::shared_ptr<ColumnExpression> correlated_column = bind_context_ptr_->correlated_column_exprs_[idx];
                std::shared_pt...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `node`

```
import :status;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `node_id`

```

    operator2correlated_expression_map_[logical_node->node_id()] = is_correlated;
    return is_correlated;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `nullptr`

```
    // Check child.
    if (logical_node->left_node().get() != nullptr) {
        if (DetectCorrelatedExpressions(logical_node->left_node())) {
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `operation`

```
        case LogicalNodeType::kIntersect: {
            Status status = Status::SyntaxError("Can't push down through set operation node");
           ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `operator`

```

    operator2correlated_expression_map_[logical_node->node_id()] = is_correlated;
    return is_correlated;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `operator2correlated_expression_map_`

```

    operator2correlated_expression_map_[logical_node->node_id()] = is_correlated;
    return is_correlated;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `operator_type`

```
    }
    switch (subquery_plan->operator_type()) {
        case LogicalNodeType::kAggregate: {
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `order`

```
        case LogicalNodeType::kSort: {
            Status status = Status::SyntaxError("Can't push down through order by node");
            Recoverab...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## P

### `Push`

```

std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoin(const std::shared_ptr<LogicalNode> &logical_node) {
    return PushDependentJo...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `PushDependentJoin`

```

std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoin(const std::shared_ptr<LogicalNode> &logical_node) {
    return PushDependentJo...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `PushDependentJoinInternal`

```
std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoin(const std::shared_ptr<LogicalNode> &logical_node) {
    return PushDependentJoi...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `parent`

```

            // Update parent table information
            base_binding_.table_idx = aggregate_node->groupby_index_;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `product`

```
import :logical_table_scan;
import :logical_cross_product;
import :logical_project;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `project`

```
import :logical_cross_product;
import :logical_project;
import :function_expression;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `project_node`

```
            // Push the correlated column to the project list
            LogicalProject *project_node = (LogicalProject *)subquery_plan.get();
      ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `push`

```
            // Push down the dependent join
            auto pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
            subquery...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `pushed_plan`

```
            // Push down the dependent join
            auto pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
            subquery...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## Q

### `query_context`

```
import :block_index;
import :query_context;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `query_context_`

```

            NewCatalog *catalog = query_context_->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::G...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::SyntaxError(fmt::format("Logical node {} wasn't detected before.", subquery_plan->node_id()));
        RecoverableErro...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `RewriteCorrelatedExpressions`

```
            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `replace`

```

            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `return`

```
    operator2correlated_expression_map_[logical_node->node_id()] = is_correlated;
    return is_correlated;
}
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `rewrite_correlated_expression`

```
import :corrlated_expr_detector;
import :rewrite_correlated_expression;
import :block_index;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `rewriter`

```
            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `right_column_expr`

```

                std::shared_ptr<ColumnExpression> right_column_expr =
                    ColumnExpression::Make(bind_context_ptr_->correlated_column...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `right_correlated_binding`

```
            auto right_pushed_plan = PushDependentJoinInternal(subquery_plan->right_node());
            auto right_correlated_binding = this->base_bi...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `right_correlated_column_index`

```
                size_t left_correlated_column_index = left_correlated_binding.column_idx + idx;
                size_t right_correlated_column_index =...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `right_has_correlated_expr`

```
            bool left_has_correlated_expr = operator2correlated_expression_map_.contains(subquery_plan->left_node()->node_id());
            bool righ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `right_node`

```
    }
    if (logical_node->right_node().get() != nullptr) {
        if (DetectCorrelatedExpressions(logical_node->right_node())) {
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `right_pushed_plan`

```
            auto left_correlated_binding = this->base_binding_;
            auto right_pushed_plan = PushDependentJoinInternal(subquery_plan->right_no...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## S

### `ScalarFunction`

```

                auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
                ScalarFunction equi_function...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

                auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
                ScalarFunction equi_function...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Status`

```
    if (!operator2correlated_expression_map_.contains(subquery_plan->node_id())) {
        Status status = Status::SyntaxError(fmt::format("Logical no...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `SyntaxError`

```
    if (!operator2correlated_expression_map_.contains(subquery_plan->node_id())) {
        Status status = Status::SyntaxError(fmt::format("Logical no...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `scalar_function`

```
import :function_set;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :corrlated_expr_detector;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `scalar_function_set_ptr`

```

                auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
                ScalarFunction equi_function...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `scan`

```
import :logical_join;
import :logical_table_scan;
import :logical_cross_product;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `set`

```
import :new_catalog;
import :function_set;
import :scalar_function;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `set_left_node`

```
            auto pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
            subquery_plan->set_left_node(pushed_plan);

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `set_right_node`

```
                auto pushed_plan = PushDependentJoinInternal(subquery_plan->right_node());
                subquery_plan->set_right_node(pushed_plan);...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `shared_ptr`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `should`

```
        case LogicalNodeType::kPrepare: {
            Status status = Status::SyntaxError(fmt::format("Logical node {} should be involved in subquery....
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `sides`

```

            // Both sides have correlated expression
            auto left_pushed_plan = PushDependentJoinInternal(subquery_plan->left_node());
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `size`

```
            LogicalAggregate *aggregate_node = (LogicalAggregate *)subquery_plan.get();
            size_t column_count = bind_context_ptr_->correlate...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `size_t`

```
            LogicalAggregate *aggregate_node = (LogicalAggregate *)subquery_plan.get();
            size_t column_count = bind_context_ptr_->correlate...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `static_pointer_cast`

```

                auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
                ScalarFunction equi_function...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `status`

```
import :dependent_join_flattener;
import :status;
import :logical_node;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `std`

```

bool DependentJoinFlattener::DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node) {
    CorrelatedExpressionsDetector detect...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `storage`

```

            NewCatalog *catalog = query_context_->storage()->new_catalog();
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::G...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `string`

```
            u64 logical_node_id = bind_context_ptr_->GetNewLogicalNodeId();
            std::string alias = "logical_join";
            alias += std::...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `subquery`

```

std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoinInternal(const std::shared_ptr<LogicalNode> &subquery_plan) {
    // 1. Validat...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `subquery_plan`

```

std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoinInternal(const std::shared_ptr<LogicalNode> &subquery_plan) {
    // 1. Validat...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `switch`

```
    }
    switch (subquery_plan->operator_type()) {
        case LogicalNodeType::kAggregate: {
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## T

### `Type`

```
    switch (subquery_plan->operator_type()) {
        case LogicalNodeType::kAggregate: {
            // Push down the dependent join
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `table`

```
import :logical_join;
import :logical_table_scan;
import :logical_cross_product;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `table_binding_ptr`

```

    const Binding *table_binding_ptr = bind_context_ptr_->GetBindingFromCurrentOrParentByName(correlated_columns[0]->table_name());
    if (table_bin...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `table_idx`

```
                                                                                      correlated_column->table_name(),
                               ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `table_index`

```
            // Update parent table information
            base_binding_.table_idx = project_node->table_index_;
            base_binding_.column_idx ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `table_index_`

```
            // Update parent table information
            base_binding_.table_idx = project_node->table_index_;
            base_binding_.column_idx ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `table_info_`

```

    std::shared_ptr<BaseTableRef> base_table_ref = std::make_shared<BaseTableRef>(table_binding_ptr->table_info_,
                                   ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `table_name`

```
                std::shared_ptr<ColumnExpression> new_column = ColumnExpression::Make(correlated_column->Type(),
                                     ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `table_name_`

```
                                                                                  table_binding_ptr->block_index_,
                                   ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `then`

```

            // then we replace any correlated expressions with the corresponding entry in the correlated_map
            RewriteCorrelatedExpressions...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `through`

```
        case LogicalNodeType::kIntersect: {
            Status status = Status::SyntaxError("Can't push down through set operation node");
           ...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `to_string`

```
            std::string alias = "logical_join";
            alias += std::to_string(logical_node_id);
            std::shared_ptr<LogicalJoin> logical...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `true`

```
        if (DetectCorrelatedExpressions(logical_node->left_node())) {
            is_correlated = true;
        }
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Unreachable`

```
    }
    UnrecoverableError("Unreachable");
    return nullptr;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case LogicalNodeType::kInvalid: {
            UnrecoverableError("Invalid logical operator node");
        }
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError("Unsupported logical operator node");
        }
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Update`

```

            // Update parent table information
            base_binding_.table_idx = aggregate_node->groupby_index_;
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `u64`

```

            u64 logical_node_id = bind_context_ptr_->GetNewLogicalNodeId();
            std::string alias = "logical_join";
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `unnested`

```

    // 2. if no correlated expression in this operator. which means all correlated expressions are unnested
    if (!operator2correlated_expression_m...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## V

### `Validates`

```
std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoinInternal(const std::shared_ptr<LogicalNode> &subquery_plan) {
    // 1. Validate...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `VisitNode`

```

    detector.VisitNode(*logical_node);

```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `vector`

```
            std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, "=");
            std::vector<std::shared_ptr<Ba...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `was`

```
std::shared_ptr<LogicalNode> DependentJoinFlattener::PushDependentJoinInternal(const std::shared_ptr<LogicalNode> &subquery_plan) {
    // 1. Validate...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `wasn`

```
    if (!operator2correlated_expression_map_.contains(subquery_plan->node_id())) {
        Status status = Status::SyntaxError(fmt::format("Logical no...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `which`

```

    // 2. if no correlated expression in this operator. which means all correlated expressions are unnested
    if (!operator2correlated_expression_m...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
