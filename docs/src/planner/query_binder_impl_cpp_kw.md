# Keywords Index: query_binder_impl.cpp

**Source:** `src/planner/query_binder_impl.cpp`
**Total Keywords:** 500

---


## A

### `AND`

```

            // TODO: Construct join condition: left_column_expr = right_column_expr AND left_column_expr = right_column_expr;
            for (auto &...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `AST`

```

    // In AST, name is the alias of CTE and name of table
    // In AST, alias is the alias of table
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Add`

```

    // TODO: Add projection before sort, limit?
    //    // Push order by expression to projection
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `AddCTEBinding`

```
    // Add binding into bind context
    this->bind_context_ptr_->AddCTEBinding(name, cte_table_index, bound_statement_ptr->types_ptr_, bound_statemen...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `AddCastToType`

```
        std::shared_ptr<BaseExpression> update_expr = project_binder->Bind(*expr, this->bind_context_ptr_.get(), 0, true);
        update_expr = CastE...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `AddLeftChild`

```
        std::shared_ptr<BindContext> cross_product_bind_context = bind_contexts[bind_context_idx--];
        cross_product_bind_context->AddLeftChild(...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `AddRightChild`

```
        cross_product_bind_context->AddLeftChild(left_bind_context);
        cross_product_bind_context->AddRightChild(right_bind_context);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `AddSubqueryBinding`

```
    // Add binding into bind context
    this->bind_context_ptr_->AddSubqueryBinding(binding_name, subquery_table_index, bound_statement_ptr->types_pt...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `AddTableBinding`

```
    // Insert the table in the binding context
    this->bind_context_ptr_->AddTableBinding(alias, table_index, table_info, std::move(types_ptr), std:...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `AddViewBinding`

```
    //    // Add binding into bind context
    //    this->bind_context_ptr_->AddViewBinding(from_table->table_name_, view_index, view_entry->column_t...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Ambiguous`

```
                if (left_column_binding_names.size() != 1) {
                    Status status = Status::SyntaxError(fmt::format("Ambiguous column tab...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Attempt`

```
    if (from_table->db_name_.empty()) {
        // Before find the table meta from catalog, Attempt to get CTE info from bind context which saved CTE ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `about`

```

    // TODO: Not care about the correlated expression

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `add`

```
std::shared_ptr<TableRef> QueryBinder::BuildSubquery(QueryContext *, const SubqueryReference *subquery_ref) {
    // Create new bind context and add i...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `aggregate`

```
    BuildSelectList(query_context_ptr_, bound_select_statement);
    bound_select_statement->aggregate_expressions_ = bind_context_ptr_->aggregate_exp...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `aggregate_`

```
    BuildSelectList(query_context_ptr_, bound_select_statement);
    bound_select_statement->aggregate_expressions_ = bind_context_ptr_->aggregate_exp...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `aggregate_expressions_`

```
    BuildSelectList(query_context_ptr_, bound_select_statement);
    bound_select_statement->aggregate_expressions_ = bind_context_ptr_->aggregate_exp...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `aggregate_exprs_`

```
    BuildSelectList(query_context_ptr_, bound_select_statement);
    bound_select_statement->aggregate_expressions_ = bind_context_ptr_->aggregate_exp...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `aggregate_index_`

```
    bound_select_statement->groupby_index_ = bind_context_ptr_->group_by_table_index_;
    bound_select_statement->aggregate_index_ = bind_context_ptr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `aggregate_table_index_`

```
    bound_select_statement->groupby_index_ = bind_context_ptr_->group_by_table_index_;
    bound_select_statement->aggregate_index_ = bind_context_ptr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `aggregate_table_name_`

```

        bind_context_ptr_->aggregate_table_name_ = fmt::format("aggregate_{}", table_index);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `alias`

```
import :table_ref;
import :bind_alias_proxy;
import :base_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `alias_`

```
import :table_ref;
import :bind_alias_proxy;
import :base_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `aliases`

```

    // 5. SELECT list (aliases)
    // Unfold the star expression in the select list.
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `all`

```
        } else {
            // KNN expression without alias, isn't allowed
            if (select_expr->type_ == ParsedExprType::kKnn) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `all_column_names`

```
        std::unordered_set<std::string> left_binding_column_names;
        // TODO: Is there any way to get all_column_names size ? Collect all left b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `all_columns`

```
    const std::vector<std::shared_ptr<DataType>> &column_types = *base_table_ref->column_types_;
    // add all columns in table to all_columns_in_tab...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `all_columns_in_table_`

```
    const std::vector<std::shared_ptr<DataType>> &column_types = *base_table_ref->column_types_;
    // add all columns in table to all_columns_in_tab...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `allowed`

```
        } else {
            // KNN expression without alias, isn't allowed
            if (select_expr->type_ == ParsedExprType::kKnn) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `already`

```
            if (bind_context_ptr_->select_expr_name2index_.contains(select_expr_name)) {
                LOG_TRACE(fmt::format("Same expression: {} ha...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `also`

```
    // Recursive CTE (not supported by parser.)
    // View*, which is also a subquery (may include correlated expression).
    // Table*
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `any`

```
        std::unordered_set<std::string> left_binding_column_names;
        // TODO: Is there any way to get all_column_names size ? Collect all left b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `appear`

```

    // All having expr must appear in group by list or aggregate function list.
    if (select.group_by_list_ != nullptr && select.having_expr_ != nu...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `array`

```
std::shared_ptr<TableRef> QueryBinder::BuildSubquery(QueryContext *, const SubqueryReference *subquery_ref) {
    // Create new bind context and add i...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ascending`

```
            if (order_type != OrderType::kAsc) {
                Status status = Status::SyntaxError("L2 and Hamming distance need ascending order");
...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `auto`

```

        auto where_binder = std::make_shared<WhereBinder>(query_context_ptr_, bind_alias_proxy);
        std::shared_ptr<BaseExpression> search_expr ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Base`

```

    // 2. FROM clause (BaseTable, Join and Subquery)
    // 3. ON
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BaseEntry`

```
std::shared_ptr<TableRef> QueryBinder::BuildView(QueryContext *query_context, const TableReference *from_table) {
    //    BaseEntry *base_view_entry...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BaseExpression`

```
        auto where_binder = std::make_shared<WhereBinder>(query_context_ptr_, bind_alias_proxy);
        std::shared_ptr<BaseExpression> search_expr =...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BaseTable`

```

    // 2. FROM clause (BaseTable, Join and Subquery)
    // 3. ON
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BaseTableRef`

```

std::shared_ptr<TableRef> QueryBinder::BuildFromClause(QueryContext *query_context, const BaseTableReference *table_ref) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BaseTableReference`

```

std::shared_ptr<TableRef> QueryBinder::BuildFromClause(QueryContext *query_context, const BaseTableReference *table_ref) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Before`

```
    if (from_table->db_name_.empty()) {
        // Before find the table meta from catalog, Attempt to get CTE info from bind context which saved CTE ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Bind`

```

std::unique_ptr<BoundSelectStatement> QueryBinder::BindSelect(const SelectStatement &statement) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BindAliasProxy`

```

    std::shared_ptr<BindAliasProxy> bind_alias_proxy = std::make_shared<BindAliasProxy>();

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BindCompact`

```

std::unique_ptr<BoundCompactStatement> QueryBinder::BindCompact(const CompactStatement &statement) {
    std::shared_ptr<BaseTableRef> base_table_ref...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BindContext`

```
    // Create new bind context and add into context array;
    std::shared_ptr<BindContext> subquery_bind_context_ptr = BindContext::Make(this->bind_c...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BindDelete`

```

std::unique_ptr<BoundDeleteStatement> QueryBinder::BindDelete(const DeleteStatement &statement) {
    // refers to QueryBinder::BindSelect
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BindInsert`

```

std::unique_ptr<BoundInsertStatement> QueryBinder::BindInsert(const InsertStatement &statement) {
    std::unique_ptr<BoundInsertStatement> bound_ins...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BindSelect`

```

std::unique_ptr<BoundSelectStatement> QueryBinder::BindSelect(const SelectStatement &statement) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BindUpdate`

```

std::unique_ptr<BoundUpdateStatement> QueryBinder::BindUpdate(const UpdateStatement &statement) {
    // refers to QueryBinder::BindSelect
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Binding`

```
    // Add binding into bind context
    this->bind_context_ptr_->AddSubqueryBinding(binding_name, subquery_table_index, bound_statement_ptr->types_pt...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BindingType`

```

        case BindingType::kInvalid: {
            UnrecoverableError("Invalid binding type");
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BlockIndex`

```

    std::shared_ptr<BlockIndex> block_index;
    block_index = std::make_shared<BlockIndex>();
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Bound`

```

std::unique_ptr<BoundSelectStatement> QueryBinder::BindSelect(const SelectStatement &statement) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundCTE`

```
    // insert into CTE Bound in bind context
    this->bind_context_ptr_->BoundCTE(cte);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundColumn`

```
        !bind_context_ptr_->aggregate_exprs_.empty()) {
        if (!project_binder->BoundColumn().empty()) {
            Status status = Status::Synt...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundCompactStatement`

```

std::unique_ptr<BoundCompactStatement> QueryBinder::BindCompact(const CompactStatement &statement) {
    std::shared_ptr<BaseTableRef> base_table_ref...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundDeleteStatement`

```

std::unique_ptr<BoundDeleteStatement> QueryBinder::BindDelete(const DeleteStatement &statement) {
    // refers to QueryBinder::BindSelect
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundInsertStatement`

```

std::unique_ptr<BoundInsertStatement> QueryBinder::BindInsert(const InsertStatement &statement) {
    std::unique_ptr<BoundInsertStatement> bound_ins...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundSearch`

```
    if (statement.search_expr_ != nullptr) {
        bind_context_ptr_->BoundSearch(statement.search_expr_);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundSelectStatement`

```

std::unique_ptr<BoundSelectStatement> QueryBinder::BindSelect(const SelectStatement &statement) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundUpdateStatement`

```

std::unique_ptr<BoundUpdateStatement> QueryBinder::BindUpdate(const UpdateStatement &statement) {
    // refers to QueryBinder::BindSelect
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BoundView`

```
    //    }
    //    this->bind_context_ptr_->BoundView(from_table->table_name_);
    //
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Build`

```
    if (statement.table_ref_ != nullptr) {
        // Build table reference
        bound_select_statement->table_ref_ptr_ = BuildFromClause(query_con...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildBaseTable`

```
    // Base Table
    if (std::shared_ptr<TableRef> base_table_ref = BuildBaseTable(query_context, from_table); base_table_ref.get() != nullptr) {
   ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildCTE`

```
        // Before find the table meta from catalog, Attempt to get CTE info from bind context which saved CTE info into before.
        if (std::share...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildCrossProduct`

```
            // select t1.b, t2.c from t1, t2;
            result = BuildCrossProduct(query_context, (CrossProductReference *)table_ref);
            b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildDummyTable`

```
        // No table reference, just evaluate the expr of the select list.
        bound_select_statement->table_ref_ptr_ = BuildDummyTable(query_conte...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildExpression`

```
    // std::shared_ptr<BaseExpression> on_condition_ptr
    auto on_condition_ptr = join_binder->BuildExpression(*from_table->condition_, this->bind_c...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildFromClause`

```
        // Build table reference
        bound_select_statement->table_ref_ptr_ = BuildFromClause(query_context_ptr_, statement.table_ref_);
    } els...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildGroupBy`

```
    // 7. GROUP BY
    BuildGroupBy(query_context_ptr_, statement, bind_alias_proxy, bound_select_statement);
    // 8. WITH CUBE / WITH ROLLUP
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildHaving`

```
    // 9. HAVING
    BuildHaving(query_context_ptr_, statement, bind_alias_proxy, bound_select_statement);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildJoin`

```
            // select t1.b, t2.c from t1 join t2 on t1.a = t2.a
            result = BuildJoin(query_context, (JoinReference *)table_ref);
           ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildLimit`

```
    if (statement.limit_expr_ != nullptr) {
        BuildLimit(query_context_ptr_, statement, bound_select_statement);
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildOrderBy`

```
    if (statement.order_by_list_ != nullptr) {
        BuildOrderBy(query_context_ptr_, statement, bound_select_statement);
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildSelectList`

```
    // 11. SELECT (not flatten subquery)
    BuildSelectList(query_context_ptr_, bound_select_statement);
    bound_select_statement->aggregate_expres...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildSubquery`

```
            auto *subquery_ref = (SubqueryReference *)table_ref;
            result = BuildSubquery(query_context, subquery_ref);
            break;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildTable`

```
            // Only one table: select * from t1;
            result = BuildTable(query_context, (TableReference *)table_ref);
            break;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `BuildView`

```
    // View
    if (std::shared_ptr<TableRef> view_ref = BuildView(query_context, from_table); view_ref.get() != nullptr) {
        return view_ref;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `base_expression`

```
import :bind_alias_proxy;
import :base_expression;
import :conjunction_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `base_statement`

```
import internal_types;
import base_statement;
import select_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `base_table_ref`

```
import :join_table_ref;
import :base_table_ref;
import :query_context;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `base_table_reference`

```
import column_def;
import base_table_reference;
import table_reference;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `base_view_entry`

```
std::shared_ptr<TableRef> QueryBinder::BuildView(QueryContext *query_context, const TableReference *from_table) {
    //    BaseEntry *base_view_entry...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `been`

```
            if (bind_context_ptr_->select_expr_name2index_.contains(select_expr_name)) {
                LOG_TRACE(fmt::format("Same expression: {} ha...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `before`

```

    // TODO: Add projection before sort, limit?
    //    // Push order by expression to projection
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `begin`

```
        std::unordered_set<std::string> left_binding_column_names;
        // TODO: Is there any way to get all_column_names size ? Collect all left b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `beginning`

```
        std::unordered_set<std::string> left_binding_column_names;
        // TODO: Is there any way to get all_column_names size ? Collect all left b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bind`

```

module infinity_core:query_binder.impl;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bind_alias_proxy`

```
import :table_ref;
import :bind_alias_proxy;
import :base_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bind_context`

```
import :infinity_exception;
import :bind_context;
import :join_table_ref;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bind_context_idx`

```

    size_t bind_context_idx = bind_contexts.size() - 1;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bind_context_ptr_`

```

    std::unique_ptr<BoundSelectStatement> bound_select_statement = BoundSelectStatement::Make(bind_context_ptr_);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bind_contexts`

```

    std::vector<std::shared_ptr<BindContext>> bind_contexts;
    {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `binder`

```

module infinity_core:query_binder.impl;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `binding`

```
import :query_context;
import :binding;
import :bound_select_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `binding_by_name_`

```
        // TODO: Is there any way to get all_column_names size ? Collect all left binding columns numbers at very beginning?
        for (auto &left_b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `binding_context_id_`

```
                                                                          0);
        result->source_position_ = SourcePosition(bind_context_ptr_->bin...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `binding_name`

```
            if ((not bind_context_ptr_->select_expr_name2index_.contains(select_expr_name)) and
                bind_context_ptr_->binding_names_by_co...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `binding_names_by_column_`

```
            if ((not bind_context_ptr_->select_expr_name2index_.contains(select_expr_name)) and
                bind_context_ptr_->binding_names_by_co...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `binding_type_`

```
                                  std::vector<ParsedExpr *> &output_select_list) {
    switch (binding->binding_type_) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `block_index`

```
import :cross_product_table_ref;
import :block_index;
import :cast_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseTableRef> QueryBinder::BuildBaseTable(QueryContext *query_context, const TableReference *from_table, bool update) {
    std::stri...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound`

```
import :binding;
import :bound_select_statement;
import :bound_insert_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_column_index`

```
            if (bind_context_ptr_->select_alias2index_.contains(select_expr->alias_)) {
                i64 bound_column_index = bind_context_ptr_->se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_compact_statement`

```
import :bound_update_statement;
import :bound_compact_statement;
import :table_ref;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_delete_statement`

```
import :bound_insert_statement;
import :bound_delete_statement;
import :bound_update_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_expr`

```
        const ParsedExpr *select_expr = bind_context_ptr_->select_expression_[column_id];
        std::shared_ptr<BaseExpression> bound_expr = project...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_insert_statement`

```
import :bound_select_statement;
import :bound_insert_statement;
import :bound_delete_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_order_expr`

```
    for (const OrderByExpr *order_expr : *statement.order_by_list_) {
        auto bound_order_expr = order_binder->Bind(*order_expr->expr_, this->bin...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_select_statement`

```
import :binding;
import :bound_select_statement;
import :bound_insert_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_statement`

```
    QueryBinder subquery_binder(this->query_context_ptr_, subquery_bind_context_ptr);
    std::unique_ptr<BoundSelectStatement> bound_statement_ptr = ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_statement_ptr`

```
    QueryBinder subquery_binder(this->query_context_ptr_, subquery_bind_context_ptr);
    std::unique_ptr<BoundSelectStatement> bound_statement_ptr = ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `bound_update_statement`

```
import :bound_delete_statement;
import :bound_update_statement;
import :bound_compact_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `break`

```
            result = BuildTable(query_context, (TableReference *)table_ref);
            break;
        }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CTE`

```
        size_t with_stmt_count = statement.with_exprs_->size();
        bind_context_ptr_->CTE_map_.reserve(with_stmt_count);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CTE_map_`

```
        size_t with_stmt_count = statement.with_exprs_->size();
        bind_context_ptr_->CTE_map_.reserve(with_stmt_count);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CUBE`

```
    BuildGroupBy(query_context_ptr_, statement, bind_alias_proxy, bound_select_statement);
    // 8. WITH CUBE / WITH ROLLUP
    // 9. HAVING
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Call`

```

            // Call GroupBinder BuildExpression
            std::shared_ptr<BaseExpression> group_by_expr = group_binder->Bind(expr, this->bind_conte...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Cannot`

```
    if (base_table_ref.get() == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Cannot bind {}.{} to a table", statement.schema_na...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CastExpression`

```
        std::shared_ptr<BaseExpression> update_expr = project_binder->Bind(*expr, this->bind_context_ptr_.get(), 0, true);
        update_expr = CastE...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Check`

```

        // Check if select expression has alias.
        if (!select_expr->alias_.empty()) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CheckKnnAndOrderBy`

```

void QueryBinder::CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type) {
    switch (distance_type) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Collect`

```
        std::unordered_set<std::string> left_binding_column_names;
        // TODO: Is there any way to get all_column_names size ? Collect all left b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Column`

```
            if (!(bind_context_ptr_->project_index_by_name_.contains(column_name))) {
                Status status = Status::InvalidColumnName(fmt::f...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ColumnDef`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        const ColumnDef *column_def = table_info->column_defs_[idx].get();
        types_ptr->em...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ColumnExpr`

```

                std::shared_ptr<ColumnExpression> left_column_expression_ptr = std::make_shared<ColumnExpression>(*left_column_type,
                ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ColumnExpression`

```

                std::shared_ptr<ColumnExpression> left_column_expression_ptr = std::make_shared<ColumnExpression>(*left_column_type,
                ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CommonTableExpressionInfo`

```
            masked_name_set.insert(name);
            std::shared_ptr<CommonTableExpressionInfo> cte_info_ptr =
                std::make_shared<Commo...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CompactStatement`

```

std::unique_ptr<BoundCompactStatement> QueryBinder::BindCompact(const CompactStatement &statement) {
    std::shared_ptr<BaseTableRef> base_table_ref...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ConjunctionExpression`

```
                auto condition =
                    std::make_shared<ConjunctionExpression>(ConjunctionType::kAnd, left_column_expression_ptr, right_...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ConjunctionType`

```
        }
        bound_select_statement->where_conditions_ = SplitExpressionByDelimiter(where_expr, ConjunctionType::kAnd);
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Construct`

```

            // TODO: Construct join condition: left_column_expr = right_column_expr AND left_column_expr = right_column_expr;
            for (auto &...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Create`

```
std::shared_ptr<TableRef> QueryBinder::BuildSubquery(QueryContext *, const SubqueryReference *subquery_ref) {
    // Create new bind context and add i...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CrossProductReference`

```
            // select t1.b, t2.c from t1, t2;
            result = BuildCrossProduct(query_context, (CrossProductReference *)table_ref);
            b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `CrossProductTableRef`

```

    std::shared_ptr<CrossProductTableRef> cross_product_table_ref{};

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Current`

```

    // Current parser doesn't support On using column syntax, so only consider the case of natural join.
    if (result->join_type_ == JoinType::kNat...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `can`

```
    if (statement.select_list_->empty()) {
        UnrecoverableError("SELECT list can't be empty");
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `care`

```

    // TODO: Not care about the correlated expression

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `case`

```
    switch (table_ref->type_) {
        case TableRefType::kTable: {
            // Only one table: select * from t1;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cases`

```
std::shared_ptr<TableRef> QueryBinder::BuildTable(QueryContext *query_context, const TableReference *from_table) {
    // There are five cases here:
 ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cast_expression`

```
import :block_index;
import :cast_expression;
import :search_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `catalog`

```
import :table_meta;
import :new_catalog;
import :kv_store;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `check`

```

    // Trying to check if order by import new invisible column in project
    if (select_column_count < bound_select_statement->projection_expression...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `checked`

```
    // If schema is null, it may from CTE
    // else the table will be checked in catalog

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `child`

```

    // Build left child
    auto left_bind_context_ptr = BindContext::Make(this->bind_context_ptr_);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `clause`

```

    // 1. WITH clause
    if (statement.with_exprs_ != nullptr) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column`

```
import :conjunction_expression;
import :column_expression;
import :expression_transformer;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_alias_array_`

```
        binding_name = subquery_ref->alias_->alias_;
        if (subquery_ref->alias_->column_alias_array_ != nullptr) {
            // Column alias
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_count`

```

    size_t select_column_count = bind_context_ptr_->select_expression_.size();
    for (size_t column_index = 0; column_index < select_column_count; ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_count_`

```

    size_t column_count = table_info->column_count_;
    types_ptr->reserve(column_count);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_def`

```
import knn_expr;
import column_def;
import base_table_reference;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_defs_`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        const ColumnDef *column_def = table_info->column_defs_[idx].get();
        types_ptr->em...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_expr`

```
import :conjunction_expression;
import :column_expression;
import :expression_transformer;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_expression`

```
import :conjunction_expression;
import :column_expression;
import :expression_transformer;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_id`

```
            }
            size_t column_id = bind_context_ptr_->project_index_by_name_[column_name];
            bound_select_statement->highlight_col...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_index`

```
    size_t select_column_count = bind_context_ptr_->select_expression_.size();
    for (size_t column_index = 0; column_index < select_column_count; +...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_name`

```
        for (auto *highlight_expr : *statement.highlight_list_) {
            const std::string &column_name = highlight_expr->GetName();
            ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_names`

```
    //    // Add binding into bind context
    //    this->bind_context_ptr_->AddViewBinding(from_table->table_name_, view_index, view_entry->column_t...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_names_`

```
        for (auto &left_binding_pair : result->left_bind_context_->binding_by_name_) {
            for (auto &left_column_name : *left_binding_pair.se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_type_`

```
        const ColumnDef *column_def = table_info->column_defs_[idx].get();
        types_ptr->emplace_back(column_def->column_type_);
        names_pt...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_types`

```
    //    // Add binding into bind context
    //    this->bind_context_ptr_->AddViewBinding(from_table->table_name_, view_index, view_entry->column_t...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `column_types_`

```
                auto left_column_index = left_binding_ptr->name2index_[column_name];
                auto left_column_type = left_binding_ptr->column_...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `columns`

```
            size_t column_id = bind_context_ptr_->project_index_by_name_[column_name];
            bound_select_statement->highlight_columns_.emplace(...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `columns_for_select_`

```
    // Handle column names for SELECT
    if (!statement.columns_for_select_.empty()) {
        bound_insert_statement->columns_for_select_ = statemen...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `compact_statement`

```
import :bound_update_statement;
import :bound_compact_statement;
import :table_ref;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `compact_type_`

```
    base_table_ref = GetTableRef(compact_statement.db_name_, compact_statement.table_name_);
    return std::make_unique<BoundCompactStatement>(bind_c...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `condition`

```
        }
        bound_select_statement->where_conditions_ = SplitExpressionByDelimiter(where_expr, ConjunctionType::kAnd);
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `condition_`

```

    // std::shared_ptr<BaseExpression> on_condition_ptr
    auto on_condition_ptr = join_binder->BuildExpression(*from_table->condition_, this->bind_...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `conjunction_expression`

```
import :base_expression;
import :conjunction_expression;
import :column_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `consider`

```

    // Current parser doesn't support On using column syntax, so only consider the case of natural join.
    if (result->join_type_ == JoinType::kNat...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `const`

```

std::unique_ptr<BoundSelectStatement> QueryBinder::BindSelect(const SelectStatement &statement) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `contains`

```
            std::string name = with_expr->alias_;
            if (bind_context_ptr_->CTE_map_.contains(name)) {
                Status status = Status...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `context`

```
import :infinity_exception;
import :bind_context;
import :join_table_ref;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `continue`

```

                continue;
            }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `correlated`

```
    // There are five cases here:
    // CTE*, which is subquery (may include correlated expression).
    // Recursive CTE (not supported by parser.)
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cosine`

```
            if (order_type != OrderType::kDesc) {
                Status status = Status::SyntaxError("Inner product and cosine distance need descendi...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `count`

```
        // Prepare to store the with statement
        size_t with_stmt_count = statement.with_exprs_->size();
        bind_context_ptr_->CTE_map_.res...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `create`

```
                                      bind_context_ptr_->select_expr_name2index_[select_expr_name]));
                // TODO: create an map from seco...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `create_timestamp`

```
    std::shared_ptr<TableMeta> table_meta;
    TxnTimeStamp create_timestamp;
    status = new_txn->GetTableMeta(db_name, table_name, db_meta, table_m...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cross`

```
import :subquery_table_ref;
import :cross_product_table_ref;
import :block_index;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cross_product`

```
import :subquery_table_ref;
import :cross_product_table_ref;
import :block_index;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cross_product_bind_context`

```

        std::shared_ptr<BindContext> cross_product_bind_context = bind_contexts[bind_context_idx--];
        cross_product_bind_context->AddLeftChild...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cross_product_query_binder`

```

        std::unique_ptr<QueryBinder> cross_product_query_binder = std::make_unique<QueryBinder>(query_context, cross_product_bind_context);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cross_product_reference`

```
import join_reference;
import cross_product_reference;
import data_type;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cross_product_table_name`

```
            // It is cross product, but not a natural join with dummy name
            std::string cross_product_table_name = "cross_product";
       ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cross_product_table_ref`

```
import :subquery_table_ref;
import :cross_product_table_ref;
import :block_index;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cte`

```
            masked_name_set.insert(name);
            std::shared_ptr<CommonTableExpressionInfo> cte_info_ptr =
                std::make_shared<Commo...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cte_info_ptr`

```
            masked_name_set.insert(name);
            std::shared_ptr<CommonTableExpressionInfo> cte_info_ptr =
                std::make_shared<Commo...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cte_ref`

```
        // Before find the table meta from catalog, Attempt to get CTE info from bind context which saved CTE info into before.
        if (std::share...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cte_table_index`

```

    u64 cte_table_index = bound_statement_ptr->result_index_;
    // Add binding into bind context
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `cte_table_ref_ptr`

```
    // Use CTE name as the subquery table reference name
    auto cte_table_ref_ptr = std::make_shared<SubqueryTableRef>(std::move(bound_statement_ptr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `current_bind_context`

```
    {
        std::shared_ptr<BindContext> current_bind_context = this->bind_context_ptr_;
        size_t table_count = tables.size();
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `currently`

```

            // TODO: No case currently, since parser doesn't support it.
            //        case hsql::kExpressionList: {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## D

### `DBMeta`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `DISTINCT`

```

    // 10. DISTINCT
    bound_select_statement->distinct_ = statement.select_distinct_;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `DataType`

```
    std::string alias = from_table->GetTableName();
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> types_ptr = std::make_shared<std::vect...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `DeferFn`

```
        std::vector<ParsedExpr *> all_columns;
        DeferFn defer([&all_columns] {
            for (auto &expr : all_columns) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `DeleteStatement`

```

std::unique_ptr<BoundDeleteStatement> QueryBinder::BindDelete(const DeleteStatement &statement) {
    // refers to QueryBinder::BindSelect
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Duplicate`

```
        if (bound_update_statement->update_columns_[i].first == bound_update_statement->update_columns_[i - 1].first) {
            RecoverableError(S...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `data`

```
import cross_product_reference;
import data_type;
import logical_type;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `data_type`

```
import cross_product_reference;
import data_type;
import logical_type;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `db_name`

```
    std::string schema_name{};
    if (from_table->db_name_.empty()) {
        // Before find the table meta from catalog, Attempt to get CTE info fro...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `db_name_`

```
    std::string schema_name{};
    if (from_table->db_name_.empty()) {
        // Before find the table meta from catalog, Attempt to get CTE info fro...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `default`

```
import :status;
import :default_values;
import :logger;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :logger;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `defer`

```
import :logger;
import :defer_op;
import :highlighter;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `defer_op`

```
import :logger;
import :defer_op;
import :highlighter;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `delete`

```
import :bound_insert_statement;
import :bound_delete_statement;
import :bound_update_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `delete_statement`

```
import :bound_insert_statement;
import :bound_delete_statement;
import :bound_update_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `descending`

```
            if (order_type != OrderType::kDesc) {
                Status status = Status::SyntaxError("Inner product and cosine distance need descendi...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `distance`

```

void QueryBinder::CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type) {
    switch (distance_type) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `distance_type`

```

void QueryBinder::CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type) {
    switch (distance_type) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `distinct_`

```
    // 10. DISTINCT
    bound_select_statement->distinct_ = statement.select_distinct_;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `doesn`

```

            // TODO: No case currently, since parser doesn't support it.
            //        case hsql::kExpressionList: {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `dummy`

```
        if (using_column_names.empty()) {
            // It is cross product, but not a natural join with dummy name
            std::string cross_pro...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `duplicate`

```
    std::sort(bound_update_statement->update_columns_.begin(), bound_update_statement->update_columns_.end());
    // check duplicate in update_column...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## E

### `EXCEPT`

```
    // 15. TOP
    // 16. UNION/INTERSECT/EXCEPT

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ExprSourceType`

```
                                                                          0);
        result->source_position_ = SourcePosition(bind_context_ptr_->bin...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ExpressionBinder`

```
    {
        ExpressionBinder expression_binder(query_context_ptr_);
        const auto fake_star = std::make_unique<ColumnExpr>();
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `External`

```
    // Table*
    // External Table (not supported by parser.)

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `else`

```
        bound_select_statement->table_ref_ptr_ = BuildFromClause(query_context_ptr_, statement.table_ref_);
    } else {
        // No table reference...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `emplace`

```
            size_t column_id = bind_context_ptr_->project_index_by_name_[column_name];
            bound_select_statement->highlight_columns_.emplace(...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `emplace_back`

```
        const ColumnDef *column_def = table_info->column_defs_[idx].get();
        types_ptr->emplace_back(column_def->column_type_);
        names_pt...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `empty`

```
    }
    if (statement.select_list_->empty()) {
        UnrecoverableError("SELECT list can't be empty");
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `end`

```
            if (order_type != OrderType::kAsc) {
                Status status = Status::SyntaxError("L2 and Hamming distance need ascending order");
...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `evaluate`

```
    } else {
        // No table reference, just evaluate the expr of the select list.
        bound_select_statement->table_ref_ptr_ = BuildDummyTabl...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `exist`

```
                if (!result->left_bind_context_->binding_names_by_column_.contains(column_name)) {
                    Status status = Status::SyntaxE...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `expected`

```
    if (select_column_count < bound_select_statement->projection_expressions_.size()) {
        UnrecoverableError("Projection expressions more than e...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `expr_`

```

            std::string select_expr_name = select_expr->ToString();
            if ((not bind_context_ptr_->select_expr_name2index_.contains(select_e...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `expr_name`

```

            std::string select_expr_name = select_expr->ToString();
            if ((not bind_context_ptr_->select_expr_name2index_.contains(select_e...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `expression`

```
import :bind_alias_proxy;
import :base_expression;
import :conjunction_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `expression_binder`

```
import :expression_transformer;
import :expression_binder;
import :where_binder;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `expression_transformer`

```
import :column_expression;
import :expression_transformer;
import :expression_binder;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `expressions`

```
    // Unfold the star expression in the select list.
    // Star expression will be unfolded and bound as column expressions.
    UnfoldStarExpressio...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## F

### `FROM`

```

    // 2. FROM clause (BaseTable, Join and Subquery)
    // 3. ON
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `For`

```

                // For natural join, we can return now.
                return result;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `failed`

```
            RecoverableError(
                Status::SyntaxError(fmt::format("Column count mismatch, failed to bind table {}.{}", statement.schema_na...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `fake_input`

```
        fake_star->star_ = true;
        const std::vector<ParsedExpr *> fake_input = {fake_star.get()};
        std::vector<ParsedExpr *> all_columns...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `fake_star`

```
        ExpressionBinder expression_binder(query_context_ptr_);
        const auto fake_star = std::make_unique<ColumnExpr>();
        fake_star->star...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `final_result_columns_`

```
    {
        // generate final_result_columns_
        bound_update_statement->final_result_columns_.reserve(column_names.size());
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `find`

```
    if (from_table->db_name_.empty()) {
        // Before find the table meta from catalog, Attempt to get CTE info from bind context which saved CTE ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `first`

```
    for (size_t i = 1; i < bound_update_statement->update_columns_.size(); i++) {
        if (bound_update_statement->update_columns_[i].first == boun...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `five`

```
std::shared_ptr<TableRef> QueryBinder::BuildTable(QueryContext *query_context, const TableReference *from_table) {
    // There are five cases here:
 ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `flatten`

```

    // 11. SELECT (not flatten subquery)
    BuildSelectList(query_context_ptr_, bound_select_statement);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `fmt`

```
            if (bind_context_ptr_->CTE_map_.contains(name)) {
                Status status = Status::SyntaxError(fmt::format("WITH query table_name: ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `format`

```
            if (bind_context_ptr_->CTE_map_.contains(name)) {
                Status status = Status::SyntaxError(fmt::format("WITH query table_name: ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `found`

```
            if (bind_context_ptr_->select_expr_name2index_.contains(select_expr_name)) {
                LOG_TRACE(fmt::format("Same expression: {} ha...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `from`

```
                                      bind_context_ptr_->select_expr_name2index_[select_expr_name]));
                // TODO: create an map from seco...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `from_table`

```

std::shared_ptr<TableRef> QueryBinder::BuildTable(QueryContext *query_context, const TableReference *from_table) {
    // There are five cases here:
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `function`

```

    // All having expr must appear in group by list or aggregate function list.
    if (select.group_by_list_ != nullptr && select.having_expr_ != nu...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## G

### `GROUP`

```

    // 7. GROUP BY
    BuildGroupBy(query_context_ptr_, statement, bind_alias_proxy, bound_select_statement);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GenerateColumns`

```
                        }
                        GenerateColumns(binding, table_name, output_select_list);
                    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GenerateTableIndex`

```
        UnrecoverableError("Projection expressions more than expected!");
        //        bind_context_ptr_->result_index_ = bind_context_ptr_->Gene...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Get`

```
        for (auto *highlight_expr : *statement.highlight_list_) {
            const std::string &column_name = highlight_expr->GetName();
            ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetCTE`

```
std::shared_ptr<TableRef> QueryBinder::BuildCTE(QueryContext *, const std::string &name) {
    std::shared_ptr<CommonTableExpressionInfo> cte = this->...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetColumnDefByIdx`

```
            for (size_t idx = 0; idx < column_count; ++idx) {
                std::string column_name = binding->table_info_->GetColumnDefByIdx(idx)->...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetName`

```
        for (auto *highlight_expr : *statement.highlight_list_) {
            const std::string &column_name = highlight_expr->GetName();
            ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetNewTxn`

```
    Status status;
    NewTxn *new_txn = query_context->GetNewTxn();
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetSQLStatement`

```
    //
    //    const SelectStatement *select_stmt_ptr = view_entry->GetSQLStatement();
    //
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetTableInfo`

```
    table_info = std::make_shared<TableInfo>();
    status = table_meta->GetTableInfo(*table_info);
    if (!status.ok()) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetTableMeta`

```
    TxnTimeStamp create_timestamp;
    status = new_txn->GetTableMeta(db_name, table_name, db_meta, table_meta, create_timestamp);
    if (!status.ok(...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetTableName`

```

    std::string alias = from_table->GetTableName();
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> types_ptr = std::make_shared<std::vec...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GetTableRef`

```

std::shared_ptr<BaseTableRef> QueryBinder::GetTableRef(const std::string &db_name, const std::string &table_name, bool update) {
    TableReference f...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `GroupBinder`

```
        // Set group binder
        auto group_binder = std::make_shared<GroupBinder>(query_context, bind_alias_proxy);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `generate`

```
                column_expr->names_.emplace_back(column_name);
                column_expr->generated_ = true;
                output_select_list.empl...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `generated_`

```
                column_expr->names_.emplace_back(column_name);
                column_expr->generated_ = true;
                output_select_list.empl...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `get`

```
        auto where_binder = std::make_shared<WhereBinder>(query_context_ptr_, bind_alias_proxy);
        std::shared_ptr<BaseExpression> search_expr =...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group`

```
import :join_binder;
import :group_binder;
import :having_binder;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_binder`

```
import :join_binder;
import :group_binder;
import :having_binder;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_by_expr`

```
            // set group-by expression index
            group_binder->group_by_expr_index = idx;
            const ParsedExpr &expr = *(*select.group...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_by_expr_index`

```
            // set group-by expression index
            group_binder->group_by_expr_index = idx;
            const ParsedExpr &expr = *(*select.group...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_by_expressions_`

```

        select_statement->group_by_expressions_ = bind_context_ptr_->group_exprs_;
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_by_list_`

```
    bind_context_ptr_->group_by_table_index_ = table_index;
    if (select.group_by_list_ != nullptr) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_by_table_index_`

```
    bound_select_statement->projection_index_ = bind_context_ptr_->project_table_index_;
    bound_select_statement->groupby_index_ = bind_context_ptr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_by_table_name_`

```

        bind_context_ptr_->group_by_table_name_ = fmt::format("groupby_{}", table_index);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_count`

```
        // Reserve the group names used in GroupBinder::BuildExpression
        size_t group_count = select.group_by_list_->size();
        bind_conte...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `group_exprs_`

```
        size_t group_count = select.group_by_list_->size();
        bind_context_ptr_->group_exprs_.reserve(group_count);
        for (size_t idx = 0;...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `groupby_`

```
    bound_select_statement->projection_index_ = bind_context_ptr_->project_table_index_;
    bound_select_statement->groupby_index_ = bind_context_ptr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `groupby_index_`

```
    bound_select_statement->projection_index_ = bind_context_ptr_->project_table_index_;
    bound_select_statement->groupby_index_ = bind_context_ptr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## H

### `HAVING`

```
    // 8. WITH CUBE / WITH ROLLUP
    // 9. HAVING
    BuildHaving(query_context_ptr_, statement, bind_alias_proxy, bound_select_statement);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Hamming`

```
        case KnnDistanceType::kL2:
        case KnnDistanceType::kHamming: {
            if (order_type != OrderType::kAsc) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Handle`

```

    // Handle column names for SELECT
    if (!statement.columns_for_select_.empty()) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Hash`

```

        // Hash set to restrict the with statement name visibility
        std::unordered_set<std::string> masked_name_set;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Having`

```
    // 9. HAVING
    BuildHaving(query_context_ptr_, statement, bind_alias_proxy, bound_select_statement);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `HavingBinder`

```
        // Set having binder
        auto having_binder = std::make_shared<HavingBinder>(query_context, bind_alias_proxy);
        std::shared_ptr<Bas...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Highlight`

```
            if (!(bind_context_ptr_->project_index_by_name_.contains(column_name))) {
                Status status = Status::InvalidColumnName(fmt::f...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `HighlightInfo`

```
            size_t column_id = bind_context_ptr_->project_index_by_name_[column_name];
            bound_select_statement->highlight_columns_.emplace(...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `had`

```
            if (bind_context_ptr_->select_expr_name2index_.contains(select_expr_name)) {
                LOG_TRACE(fmt::format("Same expression: {} ha...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `has`

```

        // Check if select expression has alias.
        if (!select_expr->alias_.empty()) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `have`

```
                Status status = Status::SyntaxError(bind_context_ptr_->select_expression_[bound_column_index]->ToString() + " and " +
                ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `having`

```
import :group_binder;
import :having_binder;
import :order_binder;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `having_binder`

```
import :group_binder;
import :having_binder;
import :order_binder;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `having_expr`

```
    // All having expr must appear in group by list or aggregate function list.
    if (select.group_by_list_ != nullptr && select.having_expr_ != nul...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `having_expr_`

```
    // All having expr must appear in group by list or aggregate function list.
    if (select.group_by_list_ != nullptr && select.having_expr_ != nul...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `having_expressions_`

```
        std::shared_ptr<BaseExpression> having_expr = having_binder->Bind(*(select.having_expr_), bind_context_ptr_.get(), 0, true);
        select_st...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `here`

```
import :expression_binder;
import :where_binder;
import :join_binder;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `highlight`

```
import :defer_op;
import :highlighter;
import :meta_info;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `highlight_columns_`

```
            size_t column_id = bind_context_ptr_->project_index_by_name_[column_name];
            bound_select_statement->highlight_columns_.emplace(...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `highlight_expr`

```
    if (statement.highlight_list_ != nullptr) {
        for (auto *highlight_expr : *statement.highlight_list_) {
            const std::string &colum...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `highlight_list_`

```
    // 12. highlight list
    if (statement.highlight_list_ != nullptr) {
        for (auto *highlight_expr : *statement.highlight_list_) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `highlighter`

```
import :defer_op;
import :highlighter;
import :meta_info;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `hsql`

```
            // TODO: No case currently, since parser doesn't support it.
            //        case hsql::kExpressionList: {
            //           ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## I

### `INTERSECT`

```
    // 15. TOP
    // 16. UNION/INTERSECT/EXCEPT

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Inner`

```
            // It is a natural join, we only consider the inner natural join case.
            result->join_type_ = JoinType::kInner;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Insert`

```

    // Insert the table in the binding context
    this->bind_context_ptr_->AddTableBinding(alias, table_index, table_info, std::move(types_ptr), std...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `InsertStatement`

```

std::unique_ptr<BoundInsertStatement> QueryBinder::BindInsert(const InsertStatement &statement) {
    std::unique_ptr<BoundInsertStatement> bound_ins...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Invalid`

```
        if (where_expr->Type().type() != LogicalType::kBoolean) {
            Status status = Status::InvalidFilterExpression(where_expr->Type().ToStr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `InvalidColumnName`

```
            if (!(bind_context_ptr_->project_index_by_name_.contains(column_name))) {
                Status status = Status::InvalidColumnName(fmt::f...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `InvalidFilterExpression`

```
        if (where_expr->Type().type() != LogicalType::kBoolean) {
            Status status = Status::InvalidFilterExpression(where_expr->Type().ToStr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `IsCTEBound`

```
    // Table is from CTE
    if (this->bind_context_ptr_->IsCTEBound(cte)) {
        // The CTE is bound before.
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `IsViewBound`

```
    //    // Build view scan operator
    //    if (this->bind_context_ptr_->IsViewBound(from_table->table_name_)) {
    //        Status status = Sta...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `i64`

```

        for (i64 i = with_stmt_count - 1; i >= 0; --i) {
            WithExpr *with_expr = (*statement.with_exprs_)[i];
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `id_`

```
            names_ptr->emplace_back(name);
            columns.emplace_back(column_def->id_);
        }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `idx`

```
            size_t column_count = subquery_ref->alias_->column_alias_array_->size();
            for (size_t idx = 0; idx < column_count; ++idx) {
   ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `implemented`

```
        case BindingType::kView: {
            Status status = Status::SyntaxError("Not implemented");
            RecoverableError(status);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `import`

```

import :query_binder;
import :infinity_exception;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `include`

```
    // There are five cases here:
    // CTE*, which is subquery (may include correlated expression).
    // Recursive CTE (not supported by parser.)
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `index`

```
import :cross_product_table_ref;
import :block_index;
import :cast_expression;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:query_binder.impl;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:query_binder.impl;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :query_binder;
import :infinity_exception;
import :bind_context;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `info`

```
import :highlighter;
import :meta_info;
import :new_txn;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `inner`

```
        } else {
            // It is a natural join, we only consider the inner natural join case.
            result->join_type_ = JoinType::kInner;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `input_select_list`

```
void QueryBinder::UnfoldStarExpression(QueryContext *,
                                       const std::vector<ParsedExpr *> &input_select_list,
    ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `insert`

```
import :bound_select_statement;
import :bound_insert_statement;
import :bound_delete_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import base_statement;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `into`

```
    if (from_table->db_name_.empty()) {
        // Before find the table meta from catalog, Attempt to get CTE info from bind context which saved CTE ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `invisible`

```

    // Trying to check if order by import new invisible column in project
    if (select_column_count < bound_select_statement->projection_expression...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `isn`

```
        } else {
            // KNN expression without alias, isn't allowed
            if (select_expr->type_ == ParsedExprType::kKnn) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## J

### `JOIN`

```
    // 3. ON
    // 4. JOIN
    if (statement.table_ref_ != nullptr) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Join`

```

    // 2. FROM clause (BaseTable, Join and Subquery)
    // 3. ON
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `JoinBinder`

```

    // std::shared_ptr<JoinBinder> join_binder
    auto join_binder = std::make_shared<JoinBinder>(query_context);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `JoinReference`

```
            // select t1.b, t2.c from t1 join t2 on t1.a = t2.a
            result = BuildJoin(query_context, (JoinReference *)table_ref);
           ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `JoinTableRef`

```

    auto result = std::make_shared<JoinTableRef>(alias);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `JoinType`

```
    // Current parser doesn't support On using column syntax, so only consider the case of natural join.
    if (result->join_type_ == JoinType::kNatu...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `join`

```
import :bind_context;
import :join_table_ref;
import :base_table_ref;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `join_binder`

```
import :where_binder;
import :join_binder;
import :group_binder;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `join_reference`

```
import subquery_reference;
import join_reference;
import cross_product_reference;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `join_table_ref`

```
import :bind_context;
import :join_table_ref;
import :base_table_ref;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `join_type_`

```

    result->join_type_ = from_table->join_type_;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `just`

```
    } else {
        // No table reference, just evaluate the expr of the select list.
        bound_select_statement->table_ref_ptr_ = BuildDummyTabl...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `KNN`

```
        } else {
            // KNN expression without alias, isn't allowed
            if (select_expr->type_ == ParsedExprType::kKnn) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `KnnDistanceType`

```

void QueryBinder::CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type) {
    switch (distance_type) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `knn_expr`

```
import column_expr;
import knn_expr;
import column_def;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `knn_index_`

```
    bound_select_statement->result_index_ = bind_context_ptr_->result_index_;
    bound_select_statement->knn_index_ = bind_context_ptr_->knn_table_in...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `knn_table_index_`

```
    bound_select_statement->result_index_ = bind_context_ptr_->result_index_;
    bound_select_statement->knn_index_ = bind_context_ptr_->knn_table_in...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `kv_store`

```
import :new_catalog;
import :kv_store;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `LIMIT`

```

    // 14. LIMIT
    if (statement.limit_expr_ != nullptr) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `LOG_TRACE`

```
            if (bind_context_ptr_->select_expr_name2index_.contains(select_expr_name)) {
                LOG_TRACE(fmt::format("Same expression: {} ha...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Last`

```
    } else {
        // Last table index is the project table index
        bind_context_ptr_->result_index_ = bind_context_ptr_->project_table_index_...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `LimitBinder`

```
                             std::unique_ptr<BoundSelectStatement> &bound_statement) const {
    auto limit_binder = std::make_shared<LimitBinder>(que...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `LogicalType`

```
        std::shared_ptr<BaseExpression> where_expr = where_binder->Bind(*statement.where_expr_, this->bind_context_ptr_.get(), 0, true);
        if (w...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left`

```
            std::shared_ptr<BindContext> right_bind_context = BindContext::Make(current_bind_context);
            std::shared_ptr<BindContext> left_b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_`

```
            std::shared_ptr<BindContext> right_bind_context = BindContext::Make(current_bind_context);
            std::shared_ptr<BindContext> left_b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_bind_context`

```
            std::shared_ptr<BindContext> right_bind_context = BindContext::Make(current_bind_context);
            std::shared_ptr<BindContext> left_b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_bind_context_`

```
    // Build left child
    auto left_bind_context_ptr = BindContext::Make(this->bind_context_ptr_);
    std::unique_ptr<QueryBinder> left_query_binde...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_bind_context_ptr`

```
    // Build left child
    auto left_bind_context_ptr = BindContext::Make(this->bind_context_ptr_);
    std::unique_ptr<QueryBinder> left_query_binde...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_binding_column_names`

```
    if (result->join_type_ == JoinType::kNatural) {
        std::unordered_set<std::string> left_binding_column_names;
        // TODO: Is there any w...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_binding_name`

```

                auto &left_binding_name = left_column_binding_names[0];
                auto &left_binding_ptr = result->left_bind_context_->binding_...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_binding_pair`

```
        // TODO: Is there any way to get all_column_names size ? Collect all left binding columns numbers at very beginning?
        for (auto &left_b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_binding_ptr`

```
                auto &left_binding_name = left_column_binding_names[0];
                auto &left_binding_ptr = result->left_bind_context_->binding_b...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_bound_table_ref`

```
    std::unique_ptr<QueryBinder> left_query_binder = std::make_unique<QueryBinder>(query_context, left_bind_context_ptr);
    auto left_bound_table_re...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_column_binding_names`

```

                auto &left_column_binding_names = result->left_bind_context_->binding_names_by_column_[column_name];

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_column_expr`

```

            // TODO: Construct join condition: left_column_expr = right_column_expr AND left_column_expr = right_column_expr;
            for (auto &...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_column_expression_ptr`

```

                std::shared_ptr<ColumnExpression> left_column_expression_ptr = std::make_shared<ColumnExpression>(*left_column_type,
                ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_column_index`

```
                auto &left_binding_ptr = result->left_bind_context_->binding_by_name_[left_binding_name];
                auto left_column_index = lef...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_column_name`

```
        for (auto &left_binding_pair : result->left_bind_context_->binding_by_name_) {
            for (auto &left_column_name : *left_binding_pair.se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_column_type`

```
                auto left_column_index = left_binding_ptr->name2index_[column_name];
                auto left_column_type = left_binding_ptr->column_...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_query_binder`

```
    std::shared_ptr<BindContext> left_bind_context = bind_contexts[bind_context_idx--];
    std::unique_ptr<QueryBinder> left_query_binder = std::make...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_table_ref`

```
    std::unique_ptr<QueryBinder> left_query_binder = std::make_unique<QueryBinder>(query_context, left_bind_context);
    std::shared_ptr<TableRef> le...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `left_table_ref_`

```
        cross_product_table_ref = std::make_shared<CrossProductTableRef>("cross product");
        cross_product_table_ref->left_table_ref_ = left_tab...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `limit_binder`

```
import :project_binder;
import :limit_binder;
import :subquery_table_ref;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `limit_expr_`

```
    // 14. LIMIT
    if (statement.limit_expr_ != nullptr) {
        BuildLimit(query_context_ptr_, statement, bound_select_statement);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `limit_expression_`

```
    auto limit_binder = std::make_shared<LimitBinder>(query_context);
    bound_statement->limit_expression_ = limit_binder->Bind(*statement.limit_exp...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `list`

```

    if (statement.select_list_ == nullptr) {
        UnrecoverableError("SELECT list is needed");
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `logger`

```
import :default_values;
import :logger;
import :defer_op;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## M

### `Make`

```

    std::unique_ptr<BoundSelectStatement> bound_select_statement = BoundSelectStatement::Make(bind_context_ptr_);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ManualCompactStatement`

```
    std::shared_ptr<BaseTableRef> base_table_ref = nullptr;
    const auto &compact_statement = static_cast<const ManualCompactStatement &>(statement)...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Mismatched`

```
    if (bind_context_idx != 0) {
        Status status = Status::SyntaxError("Mismatched bind context count.");
        RecoverableError(status);
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `make_shared`

```
            std::shared_ptr<CommonTableExpressionInfo> cte_info_ptr =
                std::make_shared<CommonTableExpressionInfo>(name, (SelectStateme...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `make_unique`

```
    std::shared_ptr<BindContext> left_bind_context = bind_contexts[bind_context_idx--];
    std::unique_ptr<QueryBinder> left_query_binder = std::make...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `map`

```
        size_t with_stmt_count = statement.with_exprs_->size();
        bind_context_ptr_->CTE_map_.reserve(with_stmt_count);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## N

### `Name`

```
        for (auto *highlight_expr : *statement.highlight_list_) {
            const std::string &column_name = highlight_expr->GetName();
            ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `NewCatalog`

```
    if (!update) {
        NewCatalog *catalog = query_context_ptr_->storage()->new_catalog();
        for (const auto &[name, column_def] : catalog->...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `NewInit`

```
    block_index = std::make_shared<BlockIndex>();
    block_index->NewInit(table_meta);

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `NewTxn`

```
    Status status;
    NewTxn *new_txn = query_context->GetNewTxn();
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Non`

```
            if (with_expr->select_->type_ != StatementType::kSelect) {
                Status status = Status::SyntaxError("Non-select statement in WI...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Not`

```

    // TODO: Not care about the correlated expression

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## O

### `ORDER`

```

    // 13. ORDER BY
    if (statement.order_by_list_ != nullptr) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Only`

```
        case TableRefType::kTable: {
            // Only one table: select * from t1;
            result = BuildTable(query_context, (TableReference *...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `OrderBinder`

```
        } else {
            OrderBinder::PushExtraExprToSelectList(order_by_expr->expr_, bind_context_ptr_);
        }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `OrderByExpr`

```
void QueryBinder::PushOrderByToProject(QueryContext *, const SelectStatement &statement) {
    for (const OrderByExpr *order_by_expr : *statement.orde...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `OrderType`

```

void QueryBinder::CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type) {
    switch (distance_type) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## P

### `ParsedExpr`

```
    for (size_t column_index = 0; column_index < select_column_count; ++column_index) {
        const ParsedExpr *select_expr = bind_context_ptr_->sel...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ParsedExprType`

```
            // KNN expression without alias, isn't allowed
            if (select_expr->type_ == ParsedExprType::kKnn) {
                Status status...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Prepare`

```

        // Prepare to store the with statement
        size_t with_stmt_count = statement.with_exprs_->size();
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ProjectBinder`

```

    auto project_binder = std::make_shared<ProjectBinder>(query_context_ptr_, bound_select_statement.get());

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Projection`

```
    if (select_column_count < bound_select_statement->projection_expressions_.size()) {
        UnrecoverableError("Projection expressions more than e...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `PruneOutput`

```
        //        bind_context_ptr_->result_index_ = bind_context_ptr_->GenerateTableIndex();
        //        PruneOutput(query_context_ptr_, select...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Push`

```
    // TODO: Add projection before sort, limit?
    //    // Push order by expression to projection
    //    if (statement.order_by_list_ != nullptr)...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `PushExtraExprToSelectList`

```
        } else {
            OrderBinder::PushExtraExprToSelectList(order_by_expr->expr_, bind_context_ptr_);
        }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `PushOrderByToProject`

```
    //    if (statement.order_by_list_ != nullptr) {
    //        PushOrderByToProject(query_context_ptr_, statement);
    //    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## Q

### `QueryBinder`

```

std::unique_ptr<BoundSelectStatement> QueryBinder::BindSelect(const SelectStatement &statement) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `QueryContext`

```

std::shared_ptr<TableRef> QueryBinder::BuildFromClause(QueryContext *query_context, const BaseTableReference *table_ref) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## R

### `ROLLUP`

```
    BuildGroupBy(query_context_ptr_, statement, bind_alias_proxy, bound_select_statement);
    // 8. WITH CUBE / WITH ROLLUP
    // 9. HAVING
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `RecoverableError`

```
                Status status = Status::SyntaxError(fmt::format("WITH query table_name: {} occurs more than once.", name));
                Recoverabl...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Recursive`

```
    // CTE*, which is subquery (may include correlated expression).
    // Recursive CTE (not supported by parser.)
    // View*, which is also a subq...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Reserve`

```

            // Reserve the on condition space for the expression.
            result->on_conditions_.reserve(using_column_names.size());
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## S

### `SEARCH`

```

    // 6.1 SEARCH
    if (statement.search_expr_ != nullptr) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `SELECT`

```
    if (statement.select_list_ == nullptr) {
        UnrecoverableError("SELECT list is needed");
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Same`

```
            if (bind_context_ptr_->select_expr_name2index_.contains(select_expr_name)) {
                LOG_TRACE(fmt::format("Same expression: {} ha...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `SearchExpression`

```
        std::shared_ptr<BaseExpression> search_expr = where_binder->Bind(*statement.search_expr_, this->bind_context_ptr_.get(), 0, true);
        bou...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `SelectStatement`

```

std::unique_ptr<BoundSelectStatement> QueryBinder::BindSelect(const SelectStatement &statement) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Set`

```
        // Start to bind GROUP BY clause
        // Set group binder
        auto group_binder = std::make_shared<GroupBinder>(query_context, bind_ali...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `SourcePosition`

```
                                                                          0);
        result->source_position_ = SourcePosition(bind_context_ptr_->bin...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `SplitExpressionByDelimiter`

```
        }
        bound_select_statement->where_conditions_ = SplitExpressionByDelimiter(where_expr, ConjunctionType::kAnd);
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Star`

```
    // Unfold the star expression in the select list.
    // Star expression will be unfolded and bound as column expressions.
    UnfoldStarExpressio...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Start`

```

        // Start to bind GROUP BY clause
        // Set group binder
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `StatementType`

```

            if (with_expr->select_->type_ != StatementType::kSelect) {
                Status status = Status::SyntaxError("Non-select statement in W...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Status`

```
            if (bind_context_ptr_->CTE_map_.contains(name)) {
                Status status = Status::SyntaxError(fmt::format("WITH query table_name: ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Store`

```
            } else {
                // Store the alias to column index mapping, the mapping will be used in
                // - where clause binding
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Subquery`

```

    // 2. FROM clause (BaseTable, Join and Subquery)
    // 3. ON
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `SubqueryReference`

```
            // select t1.a from (select * from t2 as t1);
            auto *subquery_ref = (SubqueryReference *)table_ref;
            result = BuildS...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `SubqueryTableRef`

```
    // Use binding name as the subquery table reference name
    auto subquery_table_ref_ptr = std::make_shared<SubqueryTableRef>(std::move(bound_stat...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `SyntaxError`

```
            if (bind_context_ptr_->CTE_map_.contains(name)) {
                Status status = Status::SyntaxError(fmt::format("WITH query table_name: ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## T

### `TODO`

```
                                      bind_context_ptr_->select_expr_name2index_[select_expr_name]));
                // TODO: create an map from seco...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `TOP`

```

    // 15. TOP
    // 16. UNION/INTERSECT/EXCEPT
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Table`

```
            masked_name_set.insert(name);
            std::shared_ptr<CommonTableExpressionInfo> cte_info_ptr =
                std::make_shared<Commo...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `TableInfo`

```

    std::shared_ptr<TableInfo> table_info;
    Status status;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `TableMeta`

```
    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta;
    TxnTimeStamp create_timestamp;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `TableRef`

```

std::shared_ptr<TableRef> QueryBinder::BuildFromClause(QueryContext *query_context, const BaseTableReference *table_ref) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `TableRefType`

```
    switch (table_ref->type_) {
        case TableRefType::kTable: {
            // Only one table: select * from t1;
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `TableReference`

```

std::shared_ptr<TableRef> QueryBinder::BuildFromClause(QueryContext *query_context, const BaseTableReference *table_ref) {

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `The`

```
std::shared_ptr<TableRef> QueryBinder::BuildTable(QueryContext *query_context, const TableReference *from_table) {
    // There are five cases here:
 ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `There`

```
std::shared_ptr<TableRef> QueryBinder::BuildTable(QueryContext *query_context, const TableReference *from_table) {
    // There are five cases here:
 ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ToString`

```
                i64 bound_column_index = bind_context_ptr_->select_alias2index_[select_expr->alias_];
                Status status = Status::SyntaxEr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Trying`

```

    // Trying to check if order by import new invisible column in project
    if (select_column_count < bound_select_statement->projection_expression...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    std::shared_ptr<TableMeta> table_meta;
    TxnTimeStamp create_timestamp;
    status = new_txn->GetTableMeta(db_name, table_name, db_meta, table_m...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Type`

```

            if (with_expr->select_->type_ != StatementType::kSelect) {
                Status status = Status::SyntaxError("Non-select statement in W...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## U

### `UNION`

```
    // 15. TOP
    // 16. UNION/INTERSECT/EXCEPT

```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Unexpected`

```
        case TableRefType::kDummy: {
            UnrecoverableError("Unexpected table reference type.");
        }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Unfold`

```
    // 5. SELECT list (aliases)
    // Unfold the star expression in the select list.
    // Star expression will be unfolded and bound as column expr...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `UnfoldStarExpression`

```
    // Star expression will be unfolded and bound as column expressions.
    UnfoldStarExpression(query_context_ptr_, *statement.select_list_, bind_co...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (statement.select_list_ == nullptr) {
        UnrecoverableError("SELECT list is needed");
    }
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Update`

```

std::unique_ptr<BoundUpdateStatement> QueryBinder::BindUpdate(const UpdateStatement &statement) {
    // refers to QueryBinder::BindSelect
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `UpdateExpr`

```
    auto project_binder = std::make_shared<ProjectBinder>(query_context_ptr_);
    for (UpdateExpr *upd_expr : *statement.update_expr_array_) {
      ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `UpdateStatement`

```

std::unique_ptr<BoundUpdateStatement> QueryBinder::BindUpdate(const UpdateStatement &statement) {
    // refers to QueryBinder::BindSelect
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `Use`

```

    // Use binding name as the subquery table reference name
    auto subquery_table_ref_ptr = std::make_shared<SubqueryTableRef>(std::move(bound_sta...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `View`

```
    // Recursive CTE (not supported by parser.)
    // View*, which is also a subquery (may include correlated expression).
    // Table*
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `ViewEntry`

```
    //    BaseEntry *base_view_entry{nullptr};
    //    ViewEntry *view_entry = static_cast<ViewEntry *>(base_view_entry);
    //
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `WHERE`

```

    // 6.2 WHERE
    if (statement.where_expr_) {
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `WhereBinder`

```

        auto where_binder = std::make_shared<WhereBinder>(query_context_ptr_, bind_alias_proxy);
        std::shared_ptr<BaseExpression> search_expr ...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)

### `WithExpr`

```
        for (i64 i = with_stmt_count - 1; i >= 0; --i) {
            WithExpr *with_expr = (*statement.with_exprs_)[i];
            std::string name =...
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
