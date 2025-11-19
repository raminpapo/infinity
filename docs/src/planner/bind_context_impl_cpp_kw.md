# Keywords Index: bind_context_impl.cpp

**Source:** `src/planner/bind_context_impl.cpp`
**Total Keywords:** 309

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddBindContext`

```
    this->left_child_ = left_child;
    this->AddBindContext(left_child);
}
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddBinding`

```

void BindContext::AddBinding(const std::shared_ptr<Binding> &binding) {
    binding_by_name_.emplace(binding->table_name_, binding);
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddCTEBinding`

```

void BindContext::AddCTEBinding(const std::string &name,
                                u64 table_index,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddChild`

```
// void
// BindContext::AddChild(const std::shared_ptr<BindContext>& child) {
//     child->binding_context_id_ = GenerateBindingContextIndex();
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddCorrelatedColumnExpr`

```

void BindContext::AddCorrelatedColumnExpr(const std::shared_ptr<ColumnExpression> &correlated_column) {
    if (parent_ != nullptr) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddLeftChild`

```

void BindContext::AddLeftChild(const std::shared_ptr<BindContext> &left_child) {
    this->left_child_ = left_child;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddRightChild`

```

void BindContext::AddRightChild(const std::shared_ptr<BindContext> &right_child) {
    this->right_child_ = right_child;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddSubqueryBinding`

```

void BindContext::AddSubqueryBinding(const std::string &name,
                                     u64 table_index,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddTableBinding`

```

void BindContext::AddTableBinding(const std::string &table_alias,
                                  u64 table_index,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `AddViewBinding`

```

void BindContext::AddViewBinding(const std::string &name,
                                 u64 table_index,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Ambiguous`

```
            if (binding_names.size() > 1) {
                Status status = Status::SyntaxError(fmt::format("Ambiguous column table_name: {}", column_...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `allow_distance`

```
                        case KnnDistanceType::kHamming: {
                            allow_distance = true;
                            break;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `allow_score`

```
    bool conflict = false;
    allow_score = !search_expr->fusion_exprs_.empty();
    if (!search_expr->fusion_exprs_.empty())
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `allow_similarity`

```
                        case KnnDistanceType::kCosine: {
                            allow_similarity = true;
                            break;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `also`

```

    // Not only parent bind context need have the correlated column expression but also current bind context
    if (correlated_column_map_.contains(...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `auto`

```
    for (size_t idx = 0; idx < expr_count; ++idx) {
        auto &expr = select_expression_[idx];
        if (expr->type_ == ParsedExprType::kColumn) ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Bind`

```

BindContext::~BindContext() {
    Destroy();
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `BindContext`

```

BindContext::~BindContext() {
    Destroy();
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Binding`

```

u64 BindContext::GenerateBindingContextIndex() { return parent_ ? parent_->GenerateBindingContextIndex() : next_bind_context_index_++; }

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `BindingType`

```
                                     std::shared_ptr<std::vector<std::string>> column_names) {
    auto binding = Binding::MakeBinding(BindingType::kS...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `BlockIndex`

```
                                  std::shared_ptr<std::vector<std::string>> column_names,
                                  std::shared_ptr<BlockIndex...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `BoundSearch`

```

void BindContext::BoundSearch(ParsedExpr *expr) {
    if (expr == nullptr) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `base_expression`

```
import :infinity_exception;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `before`

```
        if (table_name2table_index_.contains(table_name)) {
            UnrecoverableError(fmt::format("{} was bound before", table_name));
        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bind`

```

module infinity_core:bind_context.impl;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bind_context`

```

module infinity_core:bind_context.impl;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `binding`

```
import :bind_context;
import :binding;
import :status;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `binding_by_name_`

```
void BindContext::AddBinding(const std::shared_ptr<Binding> &binding) {
    binding_by_name_.emplace(binding->table_name_, binding);
    size_t column...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `binding_context_id_`

```
                                                           depth);
                bound_column_expr->source_position_ = SourcePosition(binding_contex...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `binding_iter`

```

            auto binding_iter = binding_by_name_.find(binding_name);
            if (binding_iter == binding_by_name_.end()) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `binding_name`

```
        auto &column_name = binding->column_names_->at(idx);
        auto iter = binding_names_by_column_.find(column_name);
        if (iter == bindi...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `binding_name_`

```
                bound_column_expr->source_position_ = SourcePosition(binding_context_id_, ExprSourceType::kBinding);
                bound_column_expr...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `binding_names`

```
        auto &column_name = binding->column_names_->at(idx);
        auto iter = binding_names_by_column_.find(column_name);
        if (iter == bindi...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `binding_names_by_column_`

```
        auto &column_name = binding->column_names_->at(idx);
        auto iter = binding_names_by_column_.find(column_name);
        if (iter == bindi...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bindings_names`

```
        auto &column_name = column_name_binding_pair.first;
        auto &bindings_names = column_name_binding_pair.second;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bindings_names_count`

```
        if (this->binding_names_by_column_.contains(column_name)) {
            size_t bindings_names_count = bindings_names.size();
            for (...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `block_index`

```
import :column_identifier;
import :block_index;
import :meta_info;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bool`

```

bool BindContext::IsCTEBound(const std::shared_ptr<CommonTableExpressionInfo> &cte) const {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bound`

```

    if (bound_cte_set_.contains(cte)) {
        return true;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bound_column_expr`

```

    std::shared_ptr<ColumnExpression> bound_column_expr;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bound_cte_set_`

```

    if (bound_cte_set_.contains(cte)) {
        return true;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bound_table_set_`

```

    if (bound_table_set_.contains(table_name)) {
        return true;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `bound_view_set_`

```

    if (bound_view_set_.contains(view_name)) {
        return true;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `break`

```
                            allow_distance = true;
                            break;
                        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `CTE`

```

std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `CTE_map_`

```
std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CTE...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `ColumnExpr`

```
        if (expr->type_ == ParsedExprType::kColumn) {
            ColumnExpr *col_expr = (ColumnExpr *)expr;
            if (col_expr->generated_) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `ColumnExpression`

```

std::shared_ptr<ColumnExpression> BindContext::ResolveColumnId(const ColumnIdentifier &column_identifier, i64 depth) {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `ColumnIdentifier`

```

std::shared_ptr<ColumnExpression> BindContext::ResolveColumnId(const ColumnIdentifier &column_identifier, i64 depth) {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `CommonTableExpressionInfo`

```

std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Consider`

```
    AddBinding(binding);
    // Consider the subquery as the table
    table_names_.emplace_back(name);
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `carefully`

```
void BindContext::Destroy() {
    // TODO: Bind context need to release the resource carefully.

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `case`

```
        switch (match_expr->type_) {
            case ParsedExprType::kKnn: {
                auto knn_expr = (KnnExpr *)match_expr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `child`

```

void BindContext::AddLeftChild(const std::shared_ptr<BindContext> &left_child) {
    this->left_child_ = left_child;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `children_`

```
//     child->binding_context_id_ = GenerateBindingContextIndex();
//     children_.emplace_back(child);
// }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `col_expr`

```
        if (expr->type_ == ParsedExprType::kColumn) {
            ColumnExpr *col_expr = (ColumnExpr *)expr;
            if (col_expr->generated_) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column`

```
import :base_expression;
import :column_expression;
import :column_identifier;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_count`

```
    binding_by_name_.emplace(binding->table_name_, binding);
    size_t column_count = binding->column_names_->size();
    for (size_t idx = 0; idx < ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_expr`

```
import :base_expression;
import :column_expression;
import :column_identifier;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_expression`

```
import :base_expression;
import :column_expression;
import :column_identifier;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_id`

```
import :column_expression;
import :column_identifier;
import :block_index;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_identifier`

```
import :column_expression;
import :column_identifier;
import :block_index;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_name`

```
    binding_by_name_.emplace(binding->table_name_, binding);
    size_t column_count = binding->column_names_->size();
    for (size_t idx = 0; idx < ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_name_binding_pair`

```

    for (auto &column_name_binding_pair : other_ptr->binding_names_by_column_) {
        auto &column_name = column_name_binding_pair.first;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_name_ptr_`

```

    const std::string &column_name_ref = *column_identifier.column_name_ptr_;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_name_ref`

```

    const std::string &column_name_ref = *column_identifier.column_name_ptr_;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_names`

```
    binding_by_name_.emplace(binding->table_name_, binding);
    size_t column_count = binding->column_names_->size();
    for (size_t idx = 0; idx < ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_names_`

```
    binding_by_name_.emplace(binding->table_name_, binding);
    size_t column_count = binding->column_names_->size();
    for (size_t idx = 0; idx < ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_types`

```
                                     u64 table_index,
                                     std::shared_ptr<std::vector<std::shared_ptr<DataType>>> col...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `column_types_`

```
                i64 column_id = binding->name2index_[column_name_ref];
                bound_column_expr = ColumnExpression::Make(*binding->column_typ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `conflict`

```
    auto search_expr = (SearchExpr *)expr;
    bool conflict = false;
    allow_score = !search_expr->fusion_exprs_.empty();
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `contains`

```
        std::shared_ptr<CommonTableExpressionInfo> matched_cte_info = entry->second;
        if (matched_cte_info->masked_name_set_.contains(name)) {
...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `context`

```

module infinity_core:bind_context.impl;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `continue`

```
        if (correlated_column_map_.contains(correlated_column->binding())) {
            continue;
        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `corr_column_count`

```

    size_t corr_column_count = other_ptr->correlated_column_exprs_.size();
    for (size_t idx = 0; idx < corr_column_count; ++idx) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `correlated`

```

    size_t corr_column_count = other_ptr->correlated_column_exprs_.size();
    for (size_t idx = 0; idx < corr_column_count; ++idx) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `correlated_column`

```

    size_t corr_column_count = other_ptr->correlated_column_exprs_.size();
    for (size_t idx = 0; idx < corr_column_count; ++idx) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `correlated_column_exprs_`

```

    size_t corr_column_count = other_ptr->correlated_column_exprs_.size();
    for (size_t idx = 0; idx < corr_column_count; ++idx) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `correlated_column_map_`

```
        auto &correlated_column = other_ptr->correlated_column_exprs_[idx];
        if (correlated_column_map_.contains(correlated_column->binding()))...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `cte`

```
    if (auto entry = CTE_map_.find(name); entry != CTE_map_.end()) {
        std::shared_ptr<CommonTableExpressionInfo> matched_cte_info = entry->seco...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `current`

```
        // Not table name
        // Try to find the column in current bind context;
        if (binding_names_by_column_.contains(column_name_ref)) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## D

### `DataType`

```
                                     u64 table_index,
                                     std::shared_ptr<std::vector<std::shared_ptr<DataType>>> col...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("BindContext");
#endif
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Destroy`

```
BindContext::~BindContext() {
    Destroy();
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `data_type`

```
import search_expr;
import data_type;
import knn_expr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `default`

```
                        }
                        default: {
                            UnrecoverableError("Invalid KNN metric type");
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `delete`

```
            if (col_expr->generated_) {
                delete expr;
            }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `depth`

```

std::shared_ptr<ColumnExpression> BindContext::ResolveColumnId(const ColumnIdentifier &column_identifier, i64 depth) {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `different`

```
            // We find the table
            // TODO: What will happen, when different tables have the same column name?
            std::vector<std::...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `distance_type_`

```
                if (first_distance_type == KnnDistanceType::kInvalid) {
                    first_distance_type = knn_expr->distance_type_;
          ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `doesn`

```
                // Found the binding, but the binding don't have the column, which should happen.
                Status status = Status::SyntaxError(...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `don`

```
            if (binding_iter == binding_by_name_.end()) {
                // Found the binding, but the binding don't have the column, which should ha...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## E

### `ExprSourceType`

```
                                                           depth);
                bound_column_expr->source_position_ = SourcePosition(binding_contex...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `else`

```
            binding_names_by_column_[column_name].emplace_back(binding->table_name_);
        } else {
            iter->second.emplace_back(binding->...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `emplace`

```
void BindContext::AddBinding(const std::shared_ptr<Binding> &binding) {
    binding_by_name_.emplace(binding->table_name_, binding);
    size_t column...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `emplace_back`

```
            binding_names_by_column_.emplace(column_name, std::vector<std::string>());
            binding_names_by_column_[column_name].emplace_back(...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `empty`

```
    bool conflict = false;
    allow_score = !search_expr->fusion_exprs_.empty();
    if (!search_expr->fusion_exprs_.empty())
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::DecrObjectCount("BindContext");
#endif
}
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::DecrObjectCount("BindContext");
#endif
}
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `entry`

```
std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CTE...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `exist`

```
                // Found the binding, but the binding don't have the column, which should happen.
                Status status = Status::SyntaxError(...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `expr_count`

```
    // Release raw pointer
    size_t expr_count = select_expression_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `expression`

```
import :infinity_exception;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## F

### `Find`

```
            if (binding->name2index_.contains(column_name_ref)) {
                // Find the table and column in the bind context.
                i6...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Found`

```
            if (binding_iter == binding_by_name_.end()) {
                // Found the binding, but the binding don't have the column, which should ha...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `false`

```

    return false;
}
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `find`

```
std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CTE...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `first`

```
    for (const auto &table_name2index_pair : other_ptr->table_name2table_index_) {
        const std::string &table_name = table_name2index_pair.first...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `first_distance_type`

```

    KnnDistanceType first_distance_type = KnnDistanceType::kInvalid;
    SparseMetricType first_metric_type = SparseMetricType::kInvalid;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `first_metric_type`

```
    KnnDistanceType first_distance_type = KnnDistanceType::kInvalid;
    SparseMetricType first_metric_type = SparseMetricType::kInvalid;
    for (siz...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `fmt`

```
        if (table_name2table_index_.contains(table_name)) {
            UnrecoverableError(fmt::format("{} was bound before", table_name));
        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `format`

```
        if (table_name2table_index_.contains(table_name)) {
            UnrecoverableError(fmt::format("{} was bound before", table_name));
        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `found`

```
        } else {
            // Table isn't found in current bind context, maybe its parent has it.
            bound_column_expr = nullptr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `fusion_exprs_`

```
    bool conflict = false;
    allow_score = !search_expr->fusion_exprs_.empty();
    if (!search_expr->fusion_exprs_.empty())
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## G

### `GenerateBindingContextIndex`

```

u64 BindContext::GenerateBindingContextIndex() { return parent_ ? parent_->GenerateBindingContextIndex() : next_bind_context_index_++; }

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `GenerateTableIndex`

```

u64 BindContext::GenerateTableIndex() {
    knn_table_index_ = parent_ ? parent_->GenerateTableIndex() : next_table_index_++;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `GetBindingFromCurrentOrParentByName`

```

const Binding *BindContext::GetBindingFromCurrentOrParentByName(const std::string &binding_name) const {
    auto binding_iter = binding_by_name_.fin...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `GetCTE`

```

std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `GetNewLogicalNodeId`

```

u64 BindContext::GetNewLogicalNodeId() { return parent_ ? parent_->GetNewLogicalNodeId() : next_logical_node_id_++; }

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("BindContext");
#endif
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `generated_`

```
            ColumnExpr *col_expr = (ColumnExpr *)expr;
            if (col_expr->generated_) {
                delete expr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `get`

```

    if (column_identifier.table_name_ptr_.get() == nullptr) {
        // Not table name
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `global_resource_usage`

```
import match_sparse_expr;
import global_resource_usage;
import column_expr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## H

### `happen`

```
            // We find the table
            // TODO: What will happen, when different tables have the same column name?
            std::vector<std::...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `has`

```
        } else {
            // Table isn't found in current bind context, maybe its parent has it.
            bound_column_expr = nullptr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `have`

```
            // We find the table
            // TODO: What will happen, when different tables have the same column name?
            std::vector<std::...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    Destroy();
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("BindContext");
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Invalid`

```

    KnnDistanceType first_distance_type = KnnDistanceType::kInvalid;
    SparseMetricType first_metric_type = SparseMetricType::kInvalid;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `IsCTEBound`

```

bool BindContext::IsCTEBound(const std::shared_ptr<CommonTableExpressionInfo> &cte) const {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `IsTableBound`

```

bool BindContext::IsTableBound(const std::string &table_name) const {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `IsViewBound`

```

bool BindContext::IsViewBound(const std::string &view_name) const {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<ColumnExpression> BindContext::ResolveColumnId(const ColumnIdentifier &column_identifier, i64 depth) {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `idx`

```
    size_t expr_count = select_expression_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
        auto &expr = select_expression_[idx];
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `ifdef`

```
    Destroy();
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("BindContext");
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `import`

```

import :bind_context;
import :binding;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `index`

```
import :column_identifier;
import :block_index;
import :meta_info;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bind_context.impl;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bind_context.impl;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :base_expression;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `isn`

```
        } else {
            // Table isn't found in current bind context, maybe its parent has it.
            bound_column_expr = nullptr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `iter`

```
        auto &column_name = binding->column_names_->at(idx);
        auto iter = binding_names_by_column_.find(column_name);
        if (iter == bindi...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `its`

```
        } else {
            // Table isn't found in current bind context, maybe its parent has it.
            bound_column_expr = nullptr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `KNN`

```
                        default: {
                            UnrecoverableError("Invalid KNN metric type");
                        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `KnnDistanceType`

```

    KnnDistanceType first_distance_type = KnnDistanceType::kInvalid;
    SparseMetricType first_metric_type = SparseMetricType::kInvalid;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `KnnExpr`

```
            case ParsedExprType::kKnn: {
                auto knn_expr = (KnnExpr *)match_expr;
                if (first_distance_type == KnnDistance...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `knn_expr`

```
import data_type;
import knn_expr;
import match_sparse_expr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `knn_table_index_`

```
u64 BindContext::GenerateTableIndex() {
    knn_table_index_ = parent_ ? parent_->GenerateTableIndex() : next_table_index_++;
    return knn_table_ind...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `left_child`

```

void BindContext::AddLeftChild(const std::shared_ptr<BindContext> &left_child) {
    this->left_child_ = left_child;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `left_child_`

```
void BindContext::AddLeftChild(const std::shared_ptr<BindContext> &left_child) {
    this->left_child_ = left_child;
    this->AddBindContext(left_chi...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## M

### `Make`

```
                                     std::shared_ptr<std::vector<std::string>> column_names) {
    auto binding = Binding::MakeBinding(BindingType::kS...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `MakeBinding`

```
                                     std::shared_ptr<std::vector<std::string>> column_names) {
    auto binding = Binding::MakeBinding(BindingType::kS...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `MatchSparseExpr`

```
            case ParsedExprType::kMatchSparse: {
                auto match_sparse_expr = (MatchSparseExpr *)match_expr;
                if (first_met...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `masked_name_set_`

```
        std::shared_ptr<CommonTableExpressionInfo> matched_cte_info = entry->second;
        if (matched_cte_info->masked_name_set_.contains(name)) {
...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `match`

```
import knn_expr;
import match_sparse_expr;
import global_resource_usage;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `match_expr`

```
    SparseMetricType first_metric_type = SparseMetricType::kInvalid;
    for (size_t i = 0; !conflict && i < search_expr->match_exprs_.size(); i++) {
...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `match_exprs_`

```
    SparseMetricType first_metric_type = SparseMetricType::kInvalid;
    for (size_t i = 0; !conflict && i < search_expr->match_exprs_.size(); i++) {
...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `match_sparse_expr`

```
import knn_expr;
import match_sparse_expr;
import global_resource_usage;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `matched_cte_info`

```
    if (auto entry = CTE_map_.find(name); entry != CTE_map_.end()) {
        std::shared_ptr<CommonTableExpressionInfo> matched_cte_info = entry->seco...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `maybe`

```
        } else {
            // Table isn't found in current bind context, maybe its parent has it.
            bound_column_expr = nullptr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `meta_info`

```
import :block_index;
import :meta_info;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `metric`

```
    KnnDistanceType first_distance_type = KnnDistanceType::kInvalid;
    SparseMetricType first_metric_type = SparseMetricType::kInvalid;
    for (siz...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `metric_type_`

```
                if (first_metric_type == SparseMetricType::kInvalid) {
                    first_metric_type = match_sparse_expr->metric_type_;
      ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `module`

```

module infinity_core:bind_context.impl;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `move`

```
                                     std::shared_ptr<std::vector<std::string>> column_names) {
    auto binding = Binding::MakeBinding(BindingType::kS...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## N

### `Not`

```
    if (column_identifier.table_name_ptr_.get() == nullptr) {
        // Not table name
        // Try to find the column in current bind context;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `name2index_`

```

    for (const auto &table_name2index_pair : other_ptr->table_name2table_index_) {
        const std::string &table_name = table_name2index_pair.firs...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `name_binding_pair`

```

    for (auto &name_binding_pair : other_ptr->binding_by_name_) {
        auto &binding_name = name_binding_pair.first;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `need`

```
void BindContext::Destroy() {
    // TODO: Bind context need to release the resource carefully.

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `next_bind_context_index_`

```

u64 BindContext::GenerateBindingContextIndex() { return parent_ ? parent_->GenerateBindingContextIndex() : next_bind_context_index_++; }

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `next_logical_node_id_`

```

u64 BindContext::GetNewLogicalNodeId() { return parent_ ? parent_->GetNewLogicalNodeId() : next_logical_node_id_++; }

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `next_table_index_`

```
u64 BindContext::GenerateTableIndex() {
    knn_table_index_ = parent_ ? parent_->GenerateTableIndex() : next_table_index_++;
    return knn_table_ind...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `nullptr`

```
    }
    return nullptr;
}
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `only`

```

    // Not only parent bind context need have the correlated column expression but also current bind context
    if (correlated_column_map_.contains(...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `other_ptr`

```

void BindContext::AddBindContext(const std::shared_ptr<BindContext> &other_ptr) {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## P

### `ParsedExpr`

```
        auto &expr = select_expression_[idx];
        if (expr->type_ == ParsedExprType::kColumn) {
            ColumnExpr *col_expr = (ColumnExpr *)e...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `ParsedExprType`

```
        auto &expr = select_expression_[idx];
        if (expr->type_ == ParsedExprType::kColumn) {
            ColumnExpr *col_expr = (ColumnExpr *)e...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `PlannerError`

```
    return nullptr;
    //    PlannerError(column_identifier.ToString() + " isn't found.");
}
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `parent`

```

    if (parent_) {
        return parent_->GetCTE(name);
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `parent_`

```

    if (parent_) {
        return parent_->GetCTE(name);
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `parsed_expr`

```

import parsed_expr;
import search_expr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `pointer`

```

    // Release raw pointer
    size_t expr_count = select_expression_.size();
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                Status status = Status::SyntaxError(fmt::format("Ambiguous column table_name: {}", column_identifier.ToString()));
                Rec...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Release`

```

    // Release raw pointer
    size_t expr_count = select_expression_.size();
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `ResolveColumnId`

```

std::shared_ptr<ColumnExpression> BindContext::ResolveColumnId(const ColumnIdentifier &column_identifier, i64 depth) {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `raw`

```

    // Release raw pointer
    size_t expr_count = select_expression_.size();
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `release`

```
void BindContext::Destroy() {
    // TODO: Bind context need to release the resource carefully.

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `resource`

```
import match_sparse_expr;
import global_resource_usage;
import column_expr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `return`

```
            // name is visible in this scope.
            return matched_cte_info;
        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `right_child`

```

void BindContext::AddRightChild(const std::shared_ptr<BindContext> &right_child) {
    this->right_child_ = right_child;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `right_child_`

```
void BindContext::AddRightChild(const std::shared_ptr<BindContext> &right_child) {
    this->right_child_ = right_child;
    this->AddBindContext(righ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## S

### `SearchExpr`

```
    }
    auto search_expr = (SearchExpr *)expr;
    bool conflict = false;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `SourcePosition`

```
                                                           depth);
                bound_column_expr->source_position_ = SourcePosition(binding_contex...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `SparseMetricType`

```
    KnnDistanceType first_distance_type = KnnDistanceType::kInvalid;
    SparseMetricType first_metric_type = SparseMetricType::kInvalid;
    for (siz...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Status`

```
            if (binding_names.size() > 1) {
                Status status = Status::SyntaxError(fmt::format("Ambiguous column table_name: {}", column_...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `SyntaxError`

```
            if (binding_names.size() > 1) {
                Status status = Status::SyntaxError(fmt::format("Ambiguous column table_name: {}", column_...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `same`

```
            // We find the table
            // TODO: What will happen, when different tables have the same column name?
            std::vector<std::...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `scope`

```
        if (matched_cte_info->masked_name_set_.contains(name)) {
            // name is visible in this scope.
            return matched_cte_info;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `search_expr`

```
import parsed_expr;
import search_expr;
import data_type;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `second`

```
    if (auto entry = CTE_map_.find(name); entry != CTE_map_.end()) {
        std::shared_ptr<CommonTableExpressionInfo> matched_cte_info = entry->seco...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `select_expression_`

```
    // Release raw pointer
    size_t expr_count = select_expression_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `should`

```
            if (binding_iter == binding_by_name_.end()) {
                // Found the binding, but the binding don't have the column, which should ha...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `size`

```
    // Release raw pointer
    size_t expr_count = select_expression_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `size_t`

```
    // Release raw pointer
    size_t expr_count = select_expression_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `source_position_`

```
                                                           depth);
                bound_column_expr->source_position_ = SourcePosition(binding_contex...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `sparse`

```
import knn_expr;
import match_sparse_expr;
import global_resource_usage;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `status`

```
import :binding;
import :status;
import :infinity_exception;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `subquery`

```
    AddBinding(binding);
    // Consider the subquery as the table
    table_names_.emplace_back(name);
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `switch`

```
        auto &match_expr = search_expr->match_exprs_[i];
        switch (match_expr->type_) {
            case ParsedExprType::kKnn: {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## T

### `TODO`

```
void BindContext::Destroy() {
    // TODO: Bind context need to release the resource carefully.

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Table`

```

std::shared_ptr<CommonTableExpressionInfo> BindContext::GetCTE(const std::string &name) const {
    if (auto entry = CTE_map_.find(name); entry != CT...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `TableInfo`

```
                                  u64 table_index,
                                  std::shared_ptr<TableInfo> table_info,
                          ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `ToString`

```
            if (binding_names.size() > 1) {
                Status status = Status::SyntaxError(fmt::format("Ambiguous column table_name: {}", column_...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `Try`

```
        // Not table name
        // Try to find the column in current bind context;
        if (binding_names_by_column_.contains(column_name_ref)) {
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table`

```

bool BindContext::IsTableBound(const std::string &table_name) const {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_alias`

```

void BindContext::AddTableBinding(const std::string &table_alias,
                                  u64 table_index,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_index`

```
u64 BindContext::GenerateTableIndex() {
    knn_table_index_ = parent_ ? parent_->GenerateTableIndex() : next_table_index_++;
    return knn_table_ind...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_index2name_pair`

```

    for (const auto &table_index2name_pair : other_ptr->table_table_index2table_name_) {
        u64 table_index = table_index2name_pair.first;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_index_`

```
u64 BindContext::GenerateTableIndex() {
    knn_table_index_ = parent_ ? parent_->GenerateTableIndex() : next_table_index_++;
    return knn_table_ind...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_info`

```
                                  u64 table_index,
                                  std::shared_ptr<TableInfo> table_info,
                          ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_name`

```

bool BindContext::IsTableBound(const std::string &table_name) const {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_name2index_pair`

```

    for (const auto &table_name2index_pair : other_ptr->table_name2table_index_) {
        const std::string &table_name = table_name2index_pair.firs...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_name2table_index_`

```
    table_names_.emplace_back(name);
    table_name2table_index_[name] = table_index;
    table_table_index2table_name_[table_index] = name;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_name_`

```
void BindContext::AddBinding(const std::shared_ptr<Binding> &binding) {
    binding_by_name_.emplace(binding->table_name_, binding);
    size_t column...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_name_count`

```

    size_t table_name_count = other_ptr->table_names_.size();
    table_names_.reserve(table_names_.size() + table_name_count);
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_name_ptr_`

```

    if (column_identifier.table_name_ptr_.get() == nullptr) {
        // Not table name
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_name_ref`

```
    } else {
        const std::string &table_name_ref = *column_identifier.table_name_ptr_;
        auto binding_iter = binding_by_name_.find(table_n...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_names_`

```
    // Consider the subquery as the table
    table_names_.emplace_back(name);
    table_name2table_index_[name] = table_index;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `table_table_index2table_name_`

```
    table_name2table_index_[name] = table_index;
    table_table_index2table_name_[table_index] = name;
}
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `tables`

```
            // We find the table
            // TODO: What will happen, when different tables have the same column name?
            std::vector<std::...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `true`

```
    if (bound_cte_set_.contains(cte)) {
        return true;
    }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `type`

```
import search_expr;
import data_type;
import knn_expr;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `type_`

```
        auto &expr = select_expression_[idx];
        if (expr->type_ == ParsedExprType::kColumn) {
            ColumnExpr *col_expr = (ColumnExpr *)e...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (table_name2table_index_.contains(table_name)) {
            UnrecoverableError(fmt::format("{} was bound before", table_name));
        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `u64`

```

u64 BindContext::GetNewLogicalNodeId() { return parent_ ? parent_->GetNewLogicalNodeId() : next_logical_node_id_++; }

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `vector`

```
        if (iter == binding_names_by_column_.end()) {
            binding_names_by_column_.emplace(column_name, std::vector<std::string>());
         ...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `view_name`

```

bool BindContext::IsViewBound(const std::string &view_name) const {

```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `visible`

```
        if (matched_cte_info->masked_name_set_.contains(name)) {
            // name is visible in this scope.
            return matched_cte_info;
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `void`

```

void BindContext::Destroy() {
    // TODO: Bind context need to release the resource carefully.
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `What`

```
            // We find the table
            // TODO: What will happen, when different tables have the same column name?
            std::vector<std::...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `was`

```
        if (table_name2table_index_.contains(table_name)) {
            UnrecoverableError(fmt::format("{} was bound before", table_name));
        }
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `when`

```
            // We find the table
            // TODO: What will happen, when different tables have the same column name?
            std::vector<std::...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `which`

```
            if (binding_iter == binding_by_name_.end()) {
                // Found the binding, but the binding don't have the column, which should ha...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `will`

```
            // We find the table
            // TODO: What will happen, when different tables have the same column name?
            std::vector<std::...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
