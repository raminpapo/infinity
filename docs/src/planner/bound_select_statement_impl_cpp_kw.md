# Keywords Index: bound_select_statement_impl.cpp

**Source:** `src/planner/bound_select_statement_impl.cpp`
**Total Keywords:** 498

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Attempt`

```
    if (table_ref.get() == nullptr) {
        UnrecoverableError("Attempt to do KNN scan without table");
    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `aggregate`

```
import :logical_match_sparse_scan;
import :logical_aggregate;
import :logical_sort;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `aggregate_expressions_`

```

        if (!group_by_expressions_.empty() || !aggregate_expressions_.empty()) {
            // Build logical aggregate
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `aggregate_index_`

```
                                                                aggregate_expressions_,
                                                              ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `alias`

```
    u64 logical_node_id = bind_context->GetNewLogicalNodeId();
    std::string alias(fmt::format("cross_product{}", logical_node_id));
    std::shared...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `all`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `analyzer_`

```
                                    highlight_info->query_terms_.insert(highlight_info->query_terms_.end(), terms.begin(), terms.end());
             ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `auto`

```
            // Build logical aggregate
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
            auto aggr...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BM25`

```
                        if (ft_sim == "bm25") {
                            match_node->ft_similarity_ = FulltextSimilarity::kBM25;
                  ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BaseExpression`

```
std::shared_ptr<LogicalNode> BoundSelectStatement::BuildFilter(std::shared_ptr<LogicalNode> &root,
                                                   ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BaseTableRef`

```
            // Build logical aggregate
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
            auto aggr...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BindContext`

```
std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BoundSelectStatement`

```

std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Build`

```

std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildBaseTable`

```
            case TableRefType::kTable: {
                return BuildBaseTable(table_ref, query_context, bind_context);
            }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildCrossProductTable`

```
            case TableRefType::kCrossProduct: {
                return BuildCrossProductTable(table_ref, query_context, bind_context);
            }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildDummyTable`

```
            case TableRefType::kDummy: {
                return BuildDummyTable(table_ref, query_context, bind_context);
            }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildFilter`

```
        if (!where_conditions_.empty()) {
            std::shared_ptr<LogicalNode> filter = BuildFilter(root, where_conditions_, query_context, bind_c...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildFrom`

```
    if (search_expr_.get() == nullptr) {
        std::shared_ptr<LogicalNode> root = BuildFrom(table_ref_ptr_, query_context, bind_context);

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildInitialKnnScan`

```

std::shared_ptr<LogicalKnnScan> BoundSelectStatement::BuildInitialKnnScan(std::shared_ptr<TableRef> &table_ref,
                                     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildJoinTable`

```
            case TableRefType::kJoin: {
                return BuildJoinTable(table_ref, query_context, bind_context);
            }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildPlan`

```

std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildSubquery`

```
            case TableRefType::kSubquery: {
                return BuildSubqueryTable(table_ref, query_context, bind_context);
            }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildSubqueryTable`

```
            case TableRefType::kSubquery: {
                return BuildSubqueryTable(table_ref, query_context, bind_context);
            }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `BuildUnnest`

```
        if (!unnest_expressions_.empty()) {
            std::shared_ptr<LogicalNode> unnest = BuildUnnest(root, unnest_expressions_, query_context, bi...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `b_v`

```
                    if (iter = search_ops.options_.find("bm25_param_b"); iter != search_ops.options_.end()) {
                        const auto b_v =...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `base`

```
import :table_ref;
import :base_expression;
import :conjunction_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `base_expression`

```
import :table_ref;
import :base_expression;
import :conjunction_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `base_table_ref`

```
import :expression_type;
import :base_table_ref;
import :subquery_table_ref;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `batch`

```
                        match_node->early_term_algo_ = EarlyTermAlgo::kBMW;
                    } else if (iter->second == "batch") {
                ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `begin`

```

                    // option: begin_threshold
                    const std::string &threshold = search_ops.options_["begin_threshold"];
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `begin_threshold`

```

                    // option: begin_threshold
                    const std::string &threshold = search_ops.options_["begin_threshold"];
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `begin_threshold_`

```
                    const std::string &threshold = search_ops.options_["begin_threshold"];
                    match_node->begin_threshold_ = strtof(t...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bind`

```
import :query_context;
import :bind_context;
import :table_ref;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bind_context`

```
import :query_context;
import :bind_context;
import :table_ref;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bind_context_`

```
std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `block`

```

                    // option: block max
                    iter = search_ops.options_.find("block_max");
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `block_max`

```
                    // option: block max
                    iter = search_ops.options_.find("block_max");
                    if (iter == search_ops....
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bm25`

```
                        ToLower(ft_sim);
                        if (ft_sim == "bm25") {
                            match_node->ft_similarity_ = Full...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bm25_param_b`

```
                    }
                    if (iter = search_ops.options_.find("bm25_param_b"); iter != search_ops.options_.end()) {
                  ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bm25_param_delta`

```
                    }
                    if (iter = search_ops.options_.find("bm25_param_delta"); iter != search_ops.options_.end()) {
              ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bm25_param_delta_phrase`

```
                    }
                    if (iter = search_ops.options_.find("bm25_param_delta_phrase"); iter != search_ops.options_.end()) {
       ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bm25_param_delta_term`

```
                    }
                    if (iter = search_ops.options_.find("bm25_param_delta_term"); iter != search_ops.options_.end()) {
         ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bm25_param_k1`

```
                    // option: bm25_params
                    if (iter = search_ops.options_.find("bm25_param_k1"); iter != search_ops.options_.end()...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bm25_params`

```
                    }
                    // option: bm25_params
                    if (iter = search_ops.options_.find("bm25_param_k1"); iter != sea...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bm25_params_`

```
                        }
                        match_node->bm25_params_.k1 = k1_v;
                    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bmw`

```
                        match_node->early_term_algo_ = EarlyTermAlgo::kAuto;
                    } else if (iter->second == "true" || iter->second == ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `boolean`

```
                            match_node->ft_similarity_ = FulltextSimilarity::kBM25;
                        } else if (ft_sim == "boolean") {
        ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bound_select_statement`

```

module infinity_core:bound_select_statement.impl;

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `bound_select_statement_ptr_`

```
    SubqueryExpression *subquery_expr_ptr = (SubqueryExpression *)condition.get();
    std::shared_ptr<LogicalNode> subquery_plan = subquery_expr_ptr-...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `break`

```
                    match_knn_nodes.push_back(std::move(match_node));
                    break;
                }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `building_subquery_`

```
    if (condition->type() == ExpressionType::kSubQuery) {
        if (building_subquery_) {
            // nested subquery
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `CROSS`

```
        case TableRefType::kCrossProduct: {
            UnrecoverableError("KNN is not supported on CROSS PRODUCT relation, now.");
            break;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Cannot`

```
        if (default_filter_expr && search_expr_->have_filter_in_subsearch_) {
            RecoverableError(Status::SyntaxError("Cannot have filter in ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Change`

```
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref);
            // Change function table to knn table scan function
 ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Clause`

```
    } else {
        // No FROM-Clause, only select constant expression.
    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `CommonQueryFilter`

```

        std::shared_ptr<CommonQueryFilter> default_common_query_filter;
        default_common_query_filter = std::make_shared<CommonQueryFilter>(def...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ComposeExpressionWithDelimiter`

```
        // FIXME: need check if there is subquery inside the where conditions
        auto default_filter_expr = ComposeExpressionWithDelimiter(where_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ConjunctionType`

```
        // FIXME: need check if there is subquery inside the where conditions
        auto default_filter_expr = ComposeExpressionWithDelimiter(where_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `CrossProductTableRef`

```
                                                                          const std::shared_ptr<BindContext> &bind_context) {
    // std::shared_ptr<C...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `c_str`

```
                    const std::string &threshold = search_ops.options_["begin_threshold"];
                    match_node->begin_threshold_ = strtof(t...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `case`

```
            switch (match_expr->type()) {
                case ExpressionType::kMatch: {
                    auto match_text_expr = std::dynamic_point...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `changed`

```
        if (!pruned_expression_.empty()) {
            UnrecoverableError("Projection method changed!");
            auto pruned_project = std::make_s...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `check`

```
        auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
        // FIXME: need check if there is subquery inside the whe...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `clause`

```
        if (default_filter_expr && search_expr_->have_filter_in_subsearch_) {
            RecoverableError(Status::SyntaxError("Cannot have filter in ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `coarse`

```
                                    highlight_info->query_terms_.insert(highlight_info->query_terms_.end(), terms.begin(), terms.end());
             ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `column2analyzer`

```

                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = match_node->index_reader_->GetColumn2Analyzer();
    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `column_name`

```

                        for (auto &column_name : columns) {
                            for (auto &[highlight_column_id, highlight_info] : highlight_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `columns`

```
                    // Initialize highlight info
                    if (!highlight_columns_.empty()) {
                        std::vector<std::strin...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `common_query_filter`

```
import :match_sparse_expression;
import :common_query_filter;
import :search_driver;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `common_query_filter_`

```
                    match_node->filter_expression_ = std::move(filter_expr);
                    match_node->common_query_filter_ = std::move(common_q...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `compare`

```
                        match_node->early_term_algo_ = EarlyTermAlgo::kNaive;
                    } else if (iter->second == "compare") {
            ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `cond`

```

        if (!where_conditions_.empty()) {
            std::shared_ptr<LogicalNode> filter = BuildFilter(root, where_conditions_, query_context, bind_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `condition`

```

        if (!where_conditions_.empty()) {
            std::shared_ptr<LogicalNode> filter = BuildFilter(root, where_conditions_, query_context, bind_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `conditions`

```

        if (!where_conditions_.empty()) {
            std::shared_ptr<LogicalNode> filter = BuildFilter(root, where_conditions_, query_context, bind_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `conjunction_expression`

```
import :base_expression;
import :conjunction_expression;
import :subquery_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `const`

```
std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = thi...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `constant`

```
    } else {
        // No FROM-Clause, only select constant expression.
    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `context`

```
import :logical_node;
import :query_context;
import :bind_context;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `correlated`

```
    if (subquery_expr_ptr->bound_select_statement_ptr_->bind_context_->HasCorrelatedColumn()) {
        // If correlated subquery
        return_expr ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `cross_product`

```
import :logical_top;
import :logical_cross_product;
import :logical_join;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `cross_product_table_ref`

```
import :subquery_table_ref;
import :cross_product_table_ref;
import :join_table_ref;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## D

### `DEFAULT_MATCH_TEXT_OPTION_TOP_N`

```
                    } else {
                        match_node->top_n_ = DEFAULT_MATCH_TEXT_OPTION_TOP_N;
                    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `DataType`

```
                    if (iter = search_ops.options_.find("threshold"); iter != search_ops.options_.end()) {
                        match_node->score_t...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Deduplicate`

```

                        // Deduplicate columns
                        std::sort(columns.begin(), columns.end());
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `DummyTable`

```
            case TableRefType::kDummy: {
                return BuildDummyTable(table_ref, query_context, bind_context);
            }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import search_options;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `db_name_`

```

                    Status status = new_txn_ptr->GetFullTextIndexReader(*base_table_ref->table_info_->db_name_,
                                     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `default`

```
import :status;
import :default_values;
import :parse_fulltext_options;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `default_common_query_filter`

```

        std::shared_ptr<CommonQueryFilter> default_common_query_filter;
        default_common_query_filter = std::make_shared<CommonQueryFilter>(def...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `default_field`

```
                    // option: default field
                    auto iter = search_ops.options_.find("default_field");
                    std::strin...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `default_filter_expr`

```
        // FIXME: need check if there is subquery inside the where conditions
        auto default_filter_expr = ComposeExpressionWithDelimiter(where_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `default_values`

```
import :status;
import :default_values;
import :parse_fulltext_options;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `delta_phrase`

```
                        match_node->bm25_params_.delta_term = delta_v;
                        match_node->bm25_params_.delta_phrase = delta_v;
      ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `delta_phrase_v`

```
                    if (iter = search_ops.options_.find("bm25_param_delta_phrase"); iter != search_ops.options_.end()) {
                        const...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `delta_term`

```
                        }
                        match_node->bm25_params_.delta_term = delta_v;
                        match_node->bm25_params_.delt...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `delta_term_v`

```
                    if (iter = search_ops.options_.find("bm25_param_delta_term"); iter != search_ops.options_.end()) {
                        const a...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `delta_v`

```
                    if (iter = search_ops.options_.find("bm25_param_delta"); iter != search_ops.options_.end()) {
                        const auto d...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `detected`

```
            // nested subquery
            UnrecoverableError("Nested subquery detected");
        }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `doc_iterator`

```
import :query_node;
import :doc_iterator;
import :status;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `dummy_scan_node`

```
    std::string alias(fmt::format("DummyTable{}", logical_node_id));
    std::shared_ptr<LogicalDummyScan> dummy_scan_node =
        std::make_shared<...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `dynamic_pointer_cast`

```
                case ExpressionType::kMatch: {
                    auto match_text_expr = std::dynamic_pointer_cast<MatchExpression>(match_expr);
    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## E

### `EarlyTermAlgo`

```
                    if (iter == search_ops.options_.end() || iter->second == "auto") {
                        match_node->early_term_algo_ = EarlyTer...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ExpressionType`

```
            switch (match_expr->type()) {
                case ExpressionType::kMatch: {
                    auto match_text_expr = std::dynamic_point...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `early_term_algo_`

```
                    if (iter == search_ops.options_.end() || iter->second == "auto") {
                        match_node->early_term_algo_ = EarlyTer...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `else`

```
                root = sort;
            } else {
                std::shared_ptr<LogicalNode> top = std::make_shared<LogicalTop>(bind_context->GetNew...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `empty`

```

        if (!unnest_expressions_.empty()) {
            std::shared_ptr<LogicalNode> unnest = BuildUnnest(root, unnest_expressions_, query_context, b...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `end`

```
                    std::string default_field;
                    if (iter != search_ops.options_.end()) {
                        default_field = it...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `erase`

```
                        std::sort(columns.begin(), columns.end());
                        columns.erase(std::unique(columns.begin(), columns.end()), ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `error`

```
            if (order_by_expressions_.size() != order_by_types_.size()) {
                UnrecoverableError("Unknown error on order by expression");
...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `expression`

```
import :table_ref;
import :base_expression;
import :conjunction_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `expression_transformer`

```
import :infinity_exception;
import :expression_transformer;
import :expression_type;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `expression_type`

```
import :expression_transformer;
import :expression_type;
import :base_table_ref;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `expressions`

```

        if (!unnest_expressions_.empty()) {
            std::shared_ptr<LogicalNode> unnest = BuildUnnest(root, unnest_expressions_, query_context, b...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `extra`

```
            root = std::move(firstfusionNode);
            // extra fusion nodes
            for (u32 i = 1; i < search_expr_->fusion_exprs_.size(); +...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## F

### `FIXME`

```
        auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
        // FIXME: need check if there is subquery inside the whe...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `FROM`

```
    } else {
        // No FROM-Clause, only select constant expression.
    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Finalize`

```

        // Finalize highlight info
        if (!highlight_columns_.empty()) {
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `FloatT`

```
                    if (iter = search_ops.options_.find("threshold"); iter != search_ops.options_.end()) {
                        match_node->score_t...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `FulltextQueryOperatorOption`

```

                    auto query_operator_option = FulltextQueryOperatorOption::kInfinitySyntax;
                    // option: operator
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `FulltextSimilarity`

```
                        if (ft_sim == "bm25") {
                            match_node->ft_similarity_ = FulltextSimilarity::kBM25;
                  ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `false`

```
                        match_node->early_term_algo_ = EarlyTermAlgo::kBatch;
                    } else if (iter->second == "false") {
              ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `field`

```

                    // option: default field
                    auto iter = search_ops.options_.find("default_field");
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `fields_`

```
                    std::unique_ptr<QueryNode> query_tree =
                        search_driver.ParseSingleWithFields(match_node->match_expr_->field...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `filter`

```
import :logical_project;
import :logical_filter;
import :logical_table_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `filter_expr`

```
        // FIXME: need check if there is subquery inside the where conditions
        auto default_filter_expr = ComposeExpressionWithDelimiter(where_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `filter_expression_`

```
                        std::make_shared<LogicalMatch>(bind_context->GetNewLogicalNodeId(), base_table_ref, std::move(match_text_expr));
             ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `find`

```
                    // option: default field
                    auto iter = search_ops.options_.find("default_field");
                    std::strin...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `float`

```
                        if (k1_v < 0.0f) {
                            RecoverableError(Status::SyntaxError("bm25_param_k1 must be a non-negative floa...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `fmt`

```
                    if (!status.ok()) {
                        UnrecoverableError(fmt::format("Get full text index reader error: {}", status.message(...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `format`

```
                    if (!status.ok()) {
                        UnrecoverableError(fmt::format("Get full text index reader error: {}", status.message(...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ft_sim`

```
                    if (iter = search_ops.options_.find("similarity"); iter != search_ops.options_.end()) {
                        std::string ft_sim...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ft_similarity_`

```
                        if (ft_sim == "bm25") {
                            match_node->ft_similarity_ = FulltextSimilarity::kBM25;
                  ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `full`

```
import :default_values;
import :parse_fulltext_options;
import :highlighter;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `function`

```
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref);
            // Change function table to knn table scan function
 ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `fusion`

```
import :logical_match;
import :logical_fusion;
import :logical_unnest;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `fusion_exprs_`

```
        bind_context->GenerateTableIndex();
        if (!(search_expr_->fusion_exprs_.empty())) {
            auto firstfusionNode =
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## G

### `GenerateTableIndex`

```
        }
        bind_context->GenerateTableIndex();
        if (!(search_expr_->fusion_exprs_.empty())) {
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Get`

```
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
            auto aggregate = std::make_shared<LogicalAggrega...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `GetColumn2Analyzer`

```

                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = match_node->index_reader_->GetColumn2Analyzer();
    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `GetFullTextIndexReader`

```

                    Status status = new_txn_ptr->GetFullTextIndexReader(*base_table_ref->table_info_->db_name_,
                                     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `GetNewLogicalNodeId`

```
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
            auto aggregate = std::make_shared<LogicalAggrega...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `GetNewTxn`

```

        NewTxn *new_txn_ptr = query_context->GetNewTxn();

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `GetQueryColumnsTerms`

```
                        std::vector<std::string> columns, terms;
                        query_tree->GetQueryColumnsTerms(columns, terms);

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `get`

```
    const std::shared_ptr<BindContext> &bind_context = this->bind_context_;
    if (search_expr_.get() == nullptr) {
        std::shared_ptr<LogicalNo...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `group_by_expressions_`

```

        if (!group_by_expressions_.empty() || !aggregate_expressions_.empty()) {
            // Build logical aggregate
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `groupby_index_`

```
                                                                group_by_expressions_,
                                                               ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## H

### `HasCorrelatedColumn`

```
    std::shared_ptr<BaseExpression> return_expr = nullptr;
    if (subquery_expr_ptr->bound_select_statement_ptr_->bind_context_->HasCorrelatedColumn(...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `HighlightInfo`

```
                                                        projection_index_,
                                                        std::map<size_t, st...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `have`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `have_filter_in_subsearch_`

```
        auto default_filter_expr = ComposeExpressionWithDelimiter(where_conditions_, ConjunctionType::kAnd);
        if (default_filter_expr && search...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `having_expressions_`

```

        if (!having_expressions_.empty()) {
            // Build logical filter
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `having_filter`

```
            // Build logical filter
            auto having_filter = BuildFilter(root, having_expressions_, query_context, bind_context);
            ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `highlight`

```
import :parse_fulltext_options;
import :highlighter;
import :new_txn;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `highlight_column_id`

```
                        for (auto &column_name : columns) {
                            for (auto &[highlight_column_id, highlight_info] : highlight_c...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `highlight_columns_`

```
                    // Initialize highlight info
                    if (!highlight_columns_.empty()) {
                        std::vector<std::strin...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `highlight_info`

```
                        for (auto &column_name : columns) {
                            for (auto &[highlight_column_id, highlight_info] : highlight_c...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `highlighter`

```
import :parse_fulltext_options;
import :highlighter;
import :new_txn;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `InitExtraOptions`

```
                    match_tensor_node->common_query_filter_ = std::move(common_query_filter);
                    match_tensor_node->InitExtraOptions(...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Initialize`

```

                    // Initialize highlight info
                    if (!highlight_columns_.empty()) {
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `i32`

```
                    if (iter != search_ops.options_.end()) {
                        i32 top_n_option = std::strtol(iter->second.c_str(), nullptr, 0);...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `import`

```

import :bound_select_statement;
import :logical_node;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `index`

```
                                                                group_by_expressions_,
                                                               ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `index_reader_`

```
                                                                        *base_table_ref->table_info_->table_name_,
                                   ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bound_select_statement.impl;

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bound_select_statement.impl;

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `infinity_exception`

```
import :subquery_unnest;
import :infinity_exception;
import :expression_transformer;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `info`

```

                    Status status = new_txn_ptr->GetFullTextIndexReader(*base_table_ref->table_info_->db_name_,
                                     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `insert`

```
import :logical_flush;
import :logical_insert;
import :logical_project;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `inside`

```
        auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
        // FIXME: need check if there is subquery inside the whe...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `integer`

```
                        if (top_n_option <= 0) {
                            Status status = Status::SyntaxError("top n must be a positive integer");
...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `internal_types`

```
import table_reference;
import internal_types;
import data_type;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `iter`

```
import :query_node;
import :doc_iterator;
import :status;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## J

### `JOIN`

```
        case TableRefType::kJoin: {
            UnrecoverableError("KNN is not supported on JOIN relation, now.");
        }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `JoinTableRef`

```
                                                                  const std::shared_ptr<BindContext> &bind_context) {
    // std::shared_ptr<JoinTable...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `join`

```
import :logical_cross_product;
import :logical_join;
import :logical_show;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `join_table_ref`

```
import :cross_product_table_ref;
import :join_table_ref;
import :knn_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `join_type_`

```
    std::shared_ptr<LogicalJoin> logical_join_node =
        std::make_shared<LogicalJoin>(logical_node_id, join_table_ref->join_type_, alias, join_ta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `KNN`

```
    if (table_ref.get() == nullptr) {
        UnrecoverableError("Attempt to do KNN scan without table");
    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `KnnExpression`

```
                case ExpressionType::kKnn: {
                    auto match_dense_expr = std::dynamic_pointer_cast<KnnExpression>(match_expr);
       ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `k1_v`

```
                    if (iter = search_ops.options_.find("bm25_param_k1"); iter != search_ops.options_.end()) {
                        const auto k1_v...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `knn`

```
import :logical_table_scan;
import :logical_knn_scan;
import :logical_match_tensor_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `knn_expr`

```
import :join_table_ref;
import :knn_expression;
import :match_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `knn_expression`

```
import :join_table_ref;
import :knn_expression;
import :match_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `knn_scan`

```
import :logical_table_scan;
import :logical_knn_scan;
import :logical_match_tensor_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `knn_scan_node`

```
            // Change function table to knn table scan function
            std::shared_ptr<LogicalKnnScan> knn_scan_node = std::make_shared<LogicalKn...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `knn_table_index_`

```
                                                                     std::move(match_dense_expr),
                                                    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalAggregate`

```
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
            auto aggregate = std::make_shared<LogicalAggrega...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalCrossProduct`

```
    std::string alias(fmt::format("cross_product{}", logical_node_id));
    std::shared_ptr<LogicalCrossProduct> logical_cross_product_node =
        ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalDummyScan`

```
    std::string alias(fmt::format("DummyTable{}", logical_node_id));
    std::shared_ptr<LogicalDummyScan> dummy_scan_node =
        std::make_shared<...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalFilter`

```

    // std::shared_ptr<LogicalFilter> filter
    auto filter = std::make_shared<LogicalFilter>(bind_context->GetNewLogicalNodeId(), filter_expr);
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalFusion`

```
            auto firstfusionNode =
                std::make_shared<LogicalFusion>(bind_context->GetNewLogicalNodeId(), base_table_ref, search_expr_->...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalJoin`

```
    std::string alias(fmt::format("join{}", logical_node_id));
    std::shared_ptr<LogicalJoin> logical_join_node =
        std::make_shared<LogicalJo...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalKnnScan`

```
                    }
                    auto knn_scan = std::make_shared<LogicalKnnScan>(bind_context->GetNewLogicalNodeId(),
                      ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalLimit`

```
        } else if (limit_expression_.get() != nullptr) {
            auto limit = std::make_shared<LogicalLimit>(bind_context->GetNewLogicalNodeId(),
...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalMatch`

```
                    }
                    std::shared_ptr<LogicalMatch> match_node =
                        std::make_shared<LogicalMatch>(bind_conte...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalMatchSparseScan`

```
                    auto match_sparse_node =
                        std::make_shared<LogicalMatchSparseScan>(bind_context->GetNewLogicalNodeId(), bas...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalMatchTensorScan`

```
                    auto match_tensor_node =
                        std::make_shared<LogicalMatchTensorScan>(bind_context->GetNewLogicalNodeId(), bas...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalNode`

```

std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalProject`

```

        auto project = std::make_shared<LogicalProject>(bind_context->GetNewLogicalNodeId(),
                                                        ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalSort`

```
                std::shared_ptr<LogicalNode> sort =
                    std::make_shared<LogicalSort>(bind_context->GetNewLogicalNodeId(), order_by_ex...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalTableScan`

```

    std::shared_ptr<LogicalTableScan> table_scan_node = std::make_shared<LogicalTableScan>(bind_context->GetNewLogicalNodeId(), base_table_ref);
    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalTop`

```
            } else {
                std::shared_ptr<LogicalNode> top = std::make_shared<LogicalTop>(bind_context->GetNewLogicalNodeId(),
            ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `LogicalUnnest`

```
                                                               const std::shared_ptr<BindContext> &bind_context) {
    // std::shared_ptr<LogicalUnnes...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `least`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `left_node`

```
            std::shared_ptr<LogicalNode> unnest = BuildUnnest(root, unnest_expressions_, query_context, bind_context);
            unnest->set_left_no...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `left_table_ref_`

```

    auto left_node = BuildFrom(cross_product_table_ref->left_table_ref_, query_context, bind_context);
    auto right_node = BuildFrom(cross_product_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `limit_expression_`

```

            if (limit_expression_.get() == nullptr) {
                std::shared_ptr<LogicalNode> sort =
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical`

```
import :bound_select_statement;
import :logical_node;
import :query_context;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_aggregate`

```
import :logical_match_sparse_scan;
import :logical_aggregate;
import :logical_sort;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_create_collection`

```
import :logical_create_table;
import :logical_create_collection;
import :logical_drop_schema;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_create_schema`

```
import :logical_node_type;
import :logical_create_schema;
import :logical_create_view;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_create_table`

```
import :logical_create_view;
import :logical_create_table;
import :logical_create_collection;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_create_view`

```
import :logical_create_schema;
import :logical_create_view;
import :logical_create_table;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_cross_product`

```
import :logical_top;
import :logical_cross_product;
import :logical_join;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_cross_product_node`

```
    std::string alias(fmt::format("cross_product{}", logical_node_id));
    std::shared_ptr<LogicalCrossProduct> logical_cross_product_node =
        ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_drop_collection`

```
import :logical_drop_table;
import :logical_drop_collection;
import :logical_drop_view;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_drop_schema`

```
import :logical_create_collection;
import :logical_drop_schema;
import :logical_drop_table;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_drop_table`

```
import :logical_drop_schema;
import :logical_drop_table;
import :logical_drop_collection;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_drop_view`

```
import :logical_drop_collection;
import :logical_drop_view;
import :logical_flush;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_dummy_scan`

```
import :logical_import;
import :logical_dummy_scan;
import :logical_match;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_export`

```
import :logical_show;
import :logical_export;
import :logical_import;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_filter`

```
import :logical_project;
import :logical_filter;
import :logical_table_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_flush`

```
import :logical_drop_view;
import :logical_flush;
import :logical_insert;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_fusion`

```
import :logical_match;
import :logical_fusion;
import :logical_unnest;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_import`

```
import :logical_export;
import :logical_import;
import :logical_dummy_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_insert`

```
import :logical_flush;
import :logical_insert;
import :logical_project;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_join`

```
import :logical_cross_product;
import :logical_join;
import :logical_show;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_join_node`

```
    std::string alias(fmt::format("join{}", logical_node_id));
    std::shared_ptr<LogicalJoin> logical_join_node =
        std::make_shared<LogicalJo...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :logical_table_scan;
import :logical_knn_scan;
import :logical_match_tensor_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_limit`

```
import :logical_sort;
import :logical_limit;
import :logical_top;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_match`

```
import :logical_knn_scan;
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_match_sparse_scan`

```
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
import :logical_aggregate;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_knn_scan;
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_node`

```
import :bound_select_statement;
import :logical_node;
import :query_context;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_node_id`

```
    // TODO: Merge bind context ?
    u64 logical_node_id = bind_context->GetNewLogicalNodeId();
    std::string alias(fmt::format("cross_product{}", ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :logical_create_schema;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_project`

```
import :logical_insert;
import :logical_project;
import :logical_filter;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_show`

```
import :logical_join;
import :logical_show;
import :logical_export;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_sort`

```
import :logical_aggregate;
import :logical_sort;
import :logical_limit;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_table_scan`

```
import :logical_filter;
import :logical_table_scan;
import :logical_knn_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_top`

```
import :logical_limit;
import :logical_top;
import :logical_cross_product;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `logical_unnest`

```
import :logical_fusion;
import :logical_unnest;
import :subquery_unnest;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## M

### `MATCH`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `MatchExpression`

```
                case ExpressionType::kMatch: {
                    auto match_text_expr = std::dynamic_pointer_cast<MatchExpression>(match_expr);
    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `MatchSparseExpression`

```
                case ExpressionType::kMatchSparse: {
                    auto match_sparse_expr = std::dynamic_pointer_cast<MatchSparseExpression>(mat...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `MatchTensorExpression`

```
                case ExpressionType::kMatchTensor: {
                    auto match_tensor_expr = std::dynamic_pointer_cast<MatchTensorExpression>(mat...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Merge`

```

    // TODO: Merge bind context ?
    u64 logical_node_id = bind_context->GetNewLogicalNodeId();
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `make_shared`

```
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
            auto aggregate = std::make_shared<LogicalAggrega...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `map`

```
                                                        projection_index_,
                                                        std::map<size_t, st...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match`

```
import :logical_knn_scan;
import :logical_match_tensor_scan;
import :logical_match_sparse_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_dense_expr`

```
                case ExpressionType::kKnn: {
                    auto match_dense_expr = std::dynamic_pointer_cast<KnnExpression>(match_expr);
       ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_expr`

```
import :knn_expression;
import :match_expression;
import :match_tensor_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_expr_`

```
                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = match_node->index_reader_->GetColumn2Analyzer();
     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_expression`

```
import :knn_expression;
import :match_expression;
import :match_tensor_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_exprs_`

```
        std::shared_ptr<LogicalNode> root = nullptr;
        const size_t num_children = search_expr_->match_exprs_.size();
        if (num_children <...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_knn_nodes`

```

        std::vector<std::shared_ptr<LogicalNode>> match_knn_nodes;
        match_knn_nodes.reserve(num_children);
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_node`

```
                    }
                    std::shared_ptr<LogicalMatch> match_node =
                        std::make_shared<LogicalMatch>(bind_conte...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_sparse_expr`

```
import :match_tensor_expression;
import :match_sparse_expression;
import :common_query_filter;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_sparse_expression`

```
import :match_tensor_expression;
import :match_sparse_expression;
import :common_query_filter;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_sparse_node`

```
                    }
                    auto match_sparse_node =
                        std::make_shared<LogicalMatchSparseScan>(bind_context->GetN...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_tensor_expr`

```
import :match_expression;
import :match_tensor_expression;
import :match_sparse_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_tensor_expression`

```
import :match_expression;
import :match_tensor_expression;
import :match_sparse_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_tensor_node`

```
                    }
                    auto match_tensor_node =
                        std::make_shared<LogicalMatchTensorScan>(bind_context->GetN...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `match_text_expr`

```
                case ExpressionType::kMatch: {
                    auto match_text_expr = std::dynamic_pointer_cast<MatchExpression>(match_expr);
    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `matching_text_`

```
                    std::unique_ptr<QueryNode> query_tree =
                        search_driver.ParseSingleWithFields(match_node->match_expr_->field...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `max`

```

                    // option: block max
                    iter = search_ops.options_.find("block_max");
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `message`

```
                    if (!status.ok()) {
                        UnrecoverableError(fmt::format("Get full text index reader error: {}", status.message(...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `method`

```
        if (!pruned_expression_.empty()) {
            UnrecoverableError("Projection method changed!");
            auto pruned_project = std::make_s...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `minimum_should_match`

```

                    // option: minimum_should_match
                    if (iter = search_ops.options_.find("minimum_should_match"); iter != search_o...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `minimum_should_match_option_`

```
                    if (iter = search_ops.options_.find("minimum_should_match"); iter != search_ops.options_.end()) {
                        match_no...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `module`

```

module infinity_core:bound_select_statement.impl;

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `move`

```
                    std::shared_ptr<LogicalMatch> match_node =
                        std::make_shared<LogicalMatch>(bind_context->GetNewLogicalNodeI...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `must`

```
                    } else {
                        RecoverableError(Status::SyntaxError("block_max option must be empty, auto, bmw, true, batch, fal...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## N

### `Name`

```
                            for (auto &[highlight_column_id, highlight_info] : highlight_columns_) {
                                if (column_name =...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Nested`

```
            // nested subquery
            UnrecoverableError("Nested subquery detected");
        }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `NewTxn`

```

        NewTxn *new_txn_ptr = query_context->GetNewTxn();

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Not`

```
        if (table_ref_ptr_->type() != TableRefType::kTable) {
            UnrecoverableError("Not base table reference");
        }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `need`

```
        auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
        // FIXME: need check if there is subquery inside the whe...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `negative`

```
                        if (k1_v < 0.0f) {
                            RecoverableError(Status::SyntaxError("bm25_param_k1 must be a non-negative floa...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `nested`

```
        if (building_subquery_) {
            // nested subquery
            UnrecoverableError("Nested subquery detected");
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `new_txn`

```
import :highlighter;
import :new_txn;
import :utility;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `new_txn_ptr`

```

        NewTxn *new_txn_ptr = query_context->GetNewTxn();

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `nodes`

```

        std::vector<std::shared_ptr<LogicalNode>> match_knn_nodes;
        match_knn_nodes.reserve(num_children);
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `non`

```
                        if (k1_v < 0.0f) {
                            RecoverableError(Status::SyntaxError("bm25_param_k1 must be a non-negative floa...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `now`

```
            if (order_by_expressions_.size() != order_by_types_.size()) {
                UnrecoverableError("Unknown error on order by expression");
...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `nullptr`

```
    const std::shared_ptr<BindContext> &bind_context = this->bind_context_;
    if (search_expr_.get() == nullptr) {
        std::shared_ptr<LogicalNo...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `num_children`

```
        std::shared_ptr<LogicalNode> root = nullptr;
        const size_t num_children = search_expr_->match_exprs_.size();
        if (num_children <...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `offset_expression_`

```
                                                                                limit_expression_,
                                                   ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `on_conditions_`

```
    std::shared_ptr<LogicalJoin> logical_join_node =
        std::make_shared<LogicalJoin>(logical_node_id, join_table_ref->join_type_, alias, join_ta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `one`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `only`

```
    } else {
        // No FROM-Clause, only select constant expression.
    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `operator`

```

                    auto query_operator_option = FulltextQueryOperatorOption::kInfinitySyntax;
                    // option: operator
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `option`

```
import :default_values;
import :parse_fulltext_options;
import :highlighter;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `optional_filter_`

```
                    auto match_text_expr = std::dynamic_pointer_cast<MatchExpression>(match_expr);
                    if (match_text_expr->optional_f...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `options_`

```
                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = match_node->index_reader_->GetColumn2Analyzer();
     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `options_text_`

```
                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = match_node->index_reader_->GetColumn2Analyzer();
     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `order`

```

        if (!order_by_expressions_.empty()) {
            if (order_by_expressions_.size() != order_by_types_.size()) {
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `order_by_expressions_`

```

        if (!order_by_expressions_.empty()) {
            if (order_by_expressions_.size() != order_by_types_.size()) {
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `order_by_types_`

```
        if (!order_by_expressions_.empty()) {
            if (order_by_expressions_.size() != order_by_types_.size()) {
                UnrecoverableE...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `other_children_`

```
                    for (size_t i = 2; i < match_knn_nodes.size(); i++) {
                        firstfusionNode->other_children_.push_back(std::move...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## P

### `PRODUCT`

```
        case TableRefType::kCrossProduct: {
            UnrecoverableError("KNN is not supported on CROSS PRODUCT relation, now.");
            break;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ParseMatchExprFailed`

```
                    if (query_tree.get() == nullptr) {
                        Status status = Status::ParseMatchExprFailed(match_node->match_expr_->f...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ParseMinimumShouldMatchOption`

```
                    if (iter = search_ops.options_.find("minimum_should_match"); iter != search_ops.options_.end()) {
                        match_no...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ParseRankFeaturesOption`

```
                    if (iter = search_ops.options_.find("rank_features"); iter != search_ops.options_.end()) {
                        match_node->ran...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ParseSingleWithFields`

```
                    std::unique_ptr<QueryNode> query_tree =
                        search_driver.ParseSingleWithFields(match_node->match_expr_->field...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Projection`

```
        if (!pruned_expression_.empty()) {
            UnrecoverableError("Projection method changed!");
            auto pruned_project = std::make_s...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `parse_fulltext_options`

```
import :default_values;
import :parse_fulltext_options;
import :highlighter;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `positive`

```
                        if (top_n_option <= 0) {
                            Status status = Status::SyntaxError("top n must be a positive integer");
...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `project`

```
import :logical_insert;
import :logical_project;
import :logical_filter;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `projection_expressions_`

```
        auto project = std::make_shared<LogicalProject>(bind_context->GetNewLogicalNodeId(),
                                                        p...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `projection_index_`

```
                                                        projection_expressions_,
                                                        projection_in...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `pruned_expression_`

```

        if (!pruned_expression_.empty()) {
            UnrecoverableError("Projection method changed!");
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `pruned_project`

```
            UnrecoverableError("Projection method changed!");
            auto pruned_project = std::make_shared<LogicalProject>(bind_context->GetNewL...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `push_back`

```
                    match_node->query_tree_ = std::move(query_tree);
                    match_knn_nodes.push_back(std::move(match_node));
           ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## Q

### `QueryContext`

```

std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `QueryNode`

```
                    SearchDriver search_driver(std::move(column2analyzer), default_field, query_operator_option);
                    std::unique_ptr<...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `query_context`

```
import :logical_node;
import :query_context;
import :bind_context;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `query_node`

```
import :search_driver;
import :query_node;
import :doc_iterator;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `query_operator_option`

```

                    auto query_operator_option = FulltextQueryOperatorOption::kInfinitySyntax;
                    // option: operator
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `query_terms_`

```
                                if (column_name == projection_expressions_[highlight_column_id]->Name()) {
                                    highlig...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `query_tree`

```
                    SearchDriver search_driver(std::move(column2analyzer), default_field, query_operator_option);
                    std::unique_ptr<...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `query_tree_`

```

                    match_node->query_tree_ = std::move(query_tree);
                    match_knn_nodes.push_back(std::move(match_node));
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (default_filter_expr && search_expr_->have_filter_in_subsearch_) {
            RecoverableError(Status::SyntaxError("Cannot have filter in ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `rag`

```
                                    highlight_info->query_terms_.insert(highlight_info->query_terms_.end(), terms.begin(), terms.end());
             ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `range`

```
                        if (b_v < 0.0f || b_v > 1.0f) {
                            RecoverableError(Status::SyntaxError("bm25_param_b must be in the ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `rank_features`

```

                    // option: rank_features
                    if (iter = search_ops.options_.find("rank_features"); iter != search_ops.options_.en...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `rank_features_option_`

```
                    if (iter = search_ops.options_.find("rank_features"); iter != search_ops.options_.end()) {
                        match_node->ran...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `reader`

```
                                                                        *base_table_ref->table_info_->table_name_,
                                   ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `reference`

```

import table_reference;
import internal_types;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `relation`

```
        case TableRefType::kCrossProduct: {
            UnrecoverableError("KNN is not supported on CROSS PRODUCT relation, now.");
            break;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `result_index_`

```
                                                                   pruned_expression_,
                                                               ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `return`

```

        return root;
    } else {
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `return_expr`

```
    std::shared_ptr<LogicalNode> subquery_plan = subquery_expr_ptr->bound_select_statement_ptr_->BuildPlan(query_context);
    std::shared_ptr<BaseExp...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `right_node`

```
            if (match_knn_nodes.size() > 1) {
                firstfusionNode->set_right_node(match_knn_nodes[1]);
                if (match_knn_nodes...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `right_table_ref_`

```
    auto left_node = BuildFrom(cross_product_table_ref->left_table_ref_, query_context, bind_context);
    auto right_node = BuildFrom(cross_product_t...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `root`

```
    if (search_expr_.get() == nullptr) {
        std::shared_ptr<LogicalNode> root = BuildFrom(table_ref_ptr_, query_context, bind_context);

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## S

### `SEARCH`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `SPARSE`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `SUBQUERY`

```
        case TableRefType::kSubquery: {
            UnrecoverableError("KNN is not supported on a SUBQUERY, now.");
            break;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `SearchDriver`

```

                    SearchDriver search_driver(std::move(column2analyzer), default_field, query_operator_option);
                    std::unique_ptr...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `SearchOptions`

```
                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = match_node->index_reader_->GetColumn2Analyzer();
     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Status`

```
        if (default_filter_expr && search_expr_->have_filter_in_subsearch_) {
            RecoverableError(Status::SyntaxError("Cannot have filter in ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `StringToValue`

```
                    if (iter = search_ops.options_.find("threshold"); iter != search_ops.options_.end()) {
                        match_node->score_t...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `SubqueryExpression`

```
    building_subquery_ = true;
    SubqueryExpression *subquery_expr_ptr = (SubqueryExpression *)condition.get();
    std::shared_ptr<LogicalNode> sub...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `SubqueryTableRef`

```
BoundSelectStatement::BuildSubqueryTable(std::shared_ptr<TableRef> &table_ref, QueryContext *query_context, const std::shared_ptr<BindContext> &) {
  ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `SubqueryUnnest`

```
        //                        [&](std::shared_ptr<BaseExpression> &expr) {
        //                            SubqueryUnnest::UnnestSubqueries(...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `SyntaxError`

```
        if (default_filter_expr && search_expr_->have_filter_in_subsearch_) {
            RecoverableError(Status::SyntaxError("Cannot have filter in ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `same`

```
        if (default_filter_expr && search_expr_->have_filter_in_subsearch_) {
            RecoverableError(Status::SyntaxError("Cannot have filter in ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `scan`

```
import :logical_filter;
import :logical_table_scan;
import :logical_knn_scan;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `score_threshold_`

```
                    if (iter = search_ops.options_.find("threshold"); iter != search_ops.options_.end()) {
                        match_node->score_t...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `search_driver`

```
import :common_query_filter;
import :search_driver;
import :query_node;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `search_expr_`

```
    const std::shared_ptr<BindContext> &bind_context = this->bind_context_;
    if (search_expr_.get() == nullptr) {
        std::shared_ptr<LogicalNo...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `search_ops`

```
                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = match_node->index_reader_->GetColumn2Analyzer();
     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `search_options`

```
import data_type;
import search_options;

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `second`

```
                    if (iter != search_ops.options_.end()) {
                        default_field = iter->second;
                    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `select`

```

module infinity_core:bound_select_statement.impl;

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `set_left_node`

```
            std::shared_ptr<LogicalNode> unnest = BuildUnnest(root, unnest_expressions_, query_context, bind_context);
            unnest->set_left_no...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `set_right_node`

```
            if (match_knn_nodes.size() > 1) {
                firstfusionNode->set_right_node(match_knn_nodes[1]);
                if (match_knn_nodes...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `shall`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<LogicalNode> BoundSelectStatement::BuildPlan(QueryContext *query_context) {
    const std::shared_ptr<BindContext> &bind_context = th...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `similarity`

```

                    // option: similarity
                    if (iter = search_ops.options_.find("similarity"); iter != search_ops.options_.end()) {
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `size`

```
        if (!order_by_expressions_.empty()) {
            if (order_by_expressions_.size() != order_by_types_.size()) {
                UnrecoverableE...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `size_t`

```
                                                        projection_index_,
                                                        std::map<size_t, st...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `sort`

```
import :logical_aggregate;
import :logical_sort;
import :logical_limit;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `static_pointer_cast`

```
            // Build logical aggregate
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
            auto aggr...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `status`

```
import :doc_iterator;
import :status;
import :default_values;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `string`

```

                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = match_node->index_reader_->GetColumn2Analyzer();
    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `strtof`

```
                    const std::string &threshold = search_ops.options_["begin_threshold"];
                    match_node->begin_threshold_ = strtof(t...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `strtol`

```
                    if (iter != search_ops.options_.end()) {
                        i32 top_n_option = std::strtol(iter->second.c_str(), nullptr, 0);...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `subquery`

```
import :conjunction_expression;
import :subquery_expression;
import :logical_node;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `subquery_expr_ptr`

```
    building_subquery_ = true;
    SubqueryExpression *subquery_expr_ptr = (SubqueryExpression *)condition.get();
    std::shared_ptr<LogicalNode> sub...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `subquery_expression`

```
import :conjunction_expression;
import :subquery_expression;
import :logical_node;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `subquery_node_`

```
    auto subquery_table_ref = static_pointer_cast<SubqueryTableRef>(table_ref);
    std::shared_ptr<LogicalNode> subquery = subquery_table_ref->subque...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `subquery_plan`

```
    SubqueryExpression *subquery_expr_ptr = (SubqueryExpression *)condition.get();
    std::shared_ptr<LogicalNode> subquery_plan = subquery_expr_ptr-...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `subquery_table_ref`

```
import :base_table_ref;
import :subquery_table_ref;
import :cross_product_table_ref;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `subquery_unnest`

```
import :logical_unnest;
import :subquery_unnest;
import :infinity_exception;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `subsearch`

```
        auto default_filter_expr = ComposeExpressionWithDelimiter(where_conditions_, ConjunctionType::kAnd);
        if (default_filter_expr && search...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `supported`

```
                default: {
                    UnrecoverableError(fmt::format("Unsupported match expression: {}.", match_expr->ToString()));
         ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `switch`

```
            auto common_query_filter = default_common_query_filter;
            switch (match_expr->type()) {
                case ExpressionType::kMa...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## T

### `TENSOR`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `TEXT`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `TODO`

```

    // TODO: Merge bind context ?
    u64 logical_node_id = bind_context->GetNewLogicalNodeId();
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `TableRef`

```
            // Build logical aggregate
            auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
            auto aggr...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `TableRefType`

```
        }
        if (table_ref_ptr_->type() != TableRefType::kTable) {
            UnrecoverableError("Not base table reference");
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ToLower`

```
                    if (iter = search_ops.options_.find("operator"); iter != search_ops.options_.end()) {
                        ToLower(iter->second...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `ToString`

```
                default: {
                    UnrecoverableError(fmt::format("Unsupported match expression: {}.", match_expr->ToString()));
         ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `table`

```
import :bind_context;
import :table_ref;
import :base_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `table_info_`

```

                    Status status = new_txn_ptr->GetFullTextIndexReader(*base_table_ref->table_info_->db_name_,
                                     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `table_name_`

```
                    Status status = new_txn_ptr->GetFullTextIndexReader(*base_table_ref->table_info_->db_name_,
                                      ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `table_ref`

```
import :bind_context;
import :table_ref;
import :base_expression;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `table_ref_ptr_`

```
    if (search_expr_.get() == nullptr) {
        std::shared_ptr<LogicalNode> root = BuildFrom(table_ref_ptr_, query_context, bind_context);

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `table_reference`

```

import table_reference;
import internal_types;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `table_scan_node`

```

    std::shared_ptr<LogicalTableScan> table_scan_node = std::make_shared<LogicalTableScan>(bind_context->GetNewLogicalNodeId(), base_table_ref);
    ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `terms`

```
                    if (!highlight_columns_.empty()) {
                        std::vector<std::string> columns, terms;
                        query_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `text`

```
import :logical_node;
import :query_context;
import :bind_context;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `there`

```
        auto base_table_ref = std::static_pointer_cast<BaseTableRef>(table_ref_ptr_);
        // FIXME: need check if there is subquery inside the whe...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `threshold`

```

                    // option: begin_threshold
                    const std::string &threshold = search_ops.options_["begin_threshold"];
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `through`

```
    for (auto &cond : conditions) {
        // 1. Go through all the expression to find subquery
        //        VisitExpression(cond,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `time`

```
        if (default_filter_expr && search_expr_->have_filter_in_subsearch_) {
            RecoverableError(Status::SyntaxError("Cannot have filter in ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `top`

```
import :logical_limit;
import :logical_top;
import :logical_cross_product;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `top_n_`

```
                    if (iter != search_ops.options_.end()) {
                        i32 top_n_option = std::strtol(iter->second.c_str(), nullptr, 0);...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `top_n_option`

```
                    if (iter != search_ops.options_.end()) {
                        i32 top_n_option = std::strtol(iter->second.c_str(), nullptr, 0);...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `topn`

```
                    // option: top n
                    iter = search_ops.options_.find("topn");
                    if (iter != search_ops.options_....
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `total_hits_count_flag_`

```
                                                                                order_by_types_,
                                                     ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `true`

```
                        match_node->early_term_algo_ = EarlyTermAlgo::kAuto;
                    } else if (iter->second == "true" || iter->second == ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `type`

```
import :logical_node;
import :logical_node_type;
import :logical_create_schema;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `type_`

```
    }
    switch (table_ref->type_) {
        case TableRefType::kCrossProduct: {
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## U

### `Unexpected`

```
        default: {
            UnrecoverableError("Unexpected table type");
        }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Unknown`

```
            if (order_by_expressions_.size() != order_by_types_.size()) {
                UnrecoverableError("Unknown error on order by expression");
...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `UnnestCorrelated`

```
        // If correlated subquery
        return_expr = SubqueryUnnest::UnnestCorrelated(subquery_expr_ptr,
                                          ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `UnnestSubqueries`

```
        //                        [&](std::shared_ptr<BaseExpression> &expr) {
        //                            SubqueryUnnest::UnnestSubqueries(...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `UnnestSubquery`

```
        }
        condition = UnnestSubquery(root, condition, query_context, bind_context);
    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `UnnestUncorrelated`

```
        // If uncorrelated subquery
        return_expr = SubqueryUnnest::UnnestUncorrelated(subquery_expr_ptr,
                                      ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (order_by_expressions_.size() != order_by_types_.size()) {
                UnrecoverableError("Unknown error on order by expression");
...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Unsupported`

```
                default: {
                    UnrecoverableError(fmt::format("Unsupported match expression: {}.", match_expr->ToString()));
         ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `u32`

```
            // extra fusion nodes
            for (u32 i = 1; i < search_expr_->fusion_exprs_.size(); ++i) {
                auto extrafusionNode =
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `u64`

```
    // TODO: Merge bind context ?
    u64 logical_node_id = bind_context->GetNewLogicalNodeId();
    std::string alias(fmt::format("cross_product{}", ...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `uncorrelated`

```
    } else {
        // If uncorrelated subquery
        return_expr = SubqueryUnnest::UnnestUncorrelated(subquery_expr_ptr,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `unique`

```
                    SearchDriver search_driver(std::move(column2analyzer), default_field, query_operator_option);
                    std::unique_ptr<...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `unique_ptr`

```
                    SearchDriver search_driver(std::move(column2analyzer), default_field, query_operator_option);
                    std::unique_ptr<...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `unnest`

```
import :logical_fusion;
import :logical_unnest;
import :subquery_unnest;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `unnest_expressions_`

```

        if (!unnest_expressions_.empty()) {
            std::shared_ptr<LogicalNode> unnest = BuildUnnest(root, unnest_expressions_, query_context, b...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `unnest_exprs_`

```
    // std::shared_ptr<LogicalUnnest> unnest
    expressions = {bind_context->unnest_exprs_};
    size_t unnest_idx = bind_context->unnest_table_index...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `unnest_idx`

```
    expressions = {bind_context->unnest_exprs_};
    size_t unnest_idx = bind_context->unnest_table_index_;
    auto unnest = std::make_shared<Logical...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `unnest_table_index_`

```
    expressions = {bind_context->unnest_exprs_};
    size_t unnest_idx = bind_context->unnest_table_index_;
    auto unnest = std::make_shared<Logical...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `utility`

```
import :new_txn;
import :utility;

```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## V

### `VECTOR`

```
        if (num_children <= 0) {
            UnrecoverableError("SEARCH shall have at least one MATCH TEXT or MATCH VECTOR or MATCH TENSOR or MATCH SP...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `VisitExpression`

```
        // 1. Go through all the expression to find subquery
        //        VisitExpression(cond,
        //                        [&](std::shared...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `value`

```
import :status;
import :default_values;
import :parse_fulltext_options;
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `vector`

```

        std::vector<std::shared_ptr<LogicalNode>> match_knn_nodes;
        match_knn_nodes.reserve(num_children);
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `void`

```

void BoundSelectStatement::BuildSubquery(std::shared_ptr<LogicalNode> &root,
                                         std::shared_ptr<BaseExpression>...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `where`

```

        if (!where_conditions_.empty()) {
            std::shared_ptr<LogicalNode> filter = BuildFilter(root, where_conditions_, query_context, bind_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `where_conditions_`

```

        if (!where_conditions_.empty()) {
            std::shared_ptr<LogicalNode> filter = BuildFilter(root, where_conditions_, query_context, bind_...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `without`

```
    if (table_ref.get() == nullptr) {
        UnrecoverableError("Attempt to do KNN scan without table");
    }
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bound_select_statement_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
