# Keywords Index: filter_expression_push_down_indexscanfilter_impl.cpp

**Source:** `src/planner/optimizer/index_scan/filter_expression_push_down_indexscanfilter_impl.cpp`
**Total Keywords:** 448

---


## A

### `AND`

```
                        if (!all_column_or_unknown) {
                            tree.info = f_name == "AND" ? Enum::kAndExpr : Enum::kOrExpr;
      ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `all`

```
                }
                // 1. all value
                // 2. and, or
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `all_column_or_unknown`

```
                        // 2. other: and / or
                        bool all_column_or_unknown = true;
                        for (const auto &chil...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `all_index_filter`

```
                }
                bool all_index_filter = true;
                for (const auto &child : tree_node.children) {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `all_value`

```
                { // 1.
                    bool all_value = true;
                    for (const auto &child : tree.children) {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `and_func`

```
    void Init() {
        const auto and_function_set_ptr = NewCatalog::GetFunctionSetByName(query_context_->storage()->new_catalog(), "AND");
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `and_function_set_ptr`

```
    void Init() {
        const auto and_function_set_ptr = NewCatalog::GetFunctionSetByName(query_context_->storage()->new_catalog(), "AND");
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `and_scalar_function_set_ptr_`

```
    TableInfo *table_info_ = nullptr;
    ScalarFunctionSet *and_scalar_function_set_ptr_ = nullptr;
    ExpressionIndexScanInfo tree_info_;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `argument`

```
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
                for (const auto &...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `arguments`

```
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
                for (const auto &...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `array`

```
                auto const &f_name = function_expression->ScalarFunctionName();
                static constexpr std::array<std::string, 5> PossibleFu...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `auto`

```
        table_meta_ = base_table_ref->block_index_->table_meta_.get();
        auto &table_index_meta_map = base_table_ref->block_index_->table_index_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BM25`

```
                f32 score_threshold = {};
                FulltextSimilarity ft_similarity = FulltextSimilarity::kBM25;
                BM25Params bm2...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BM25Params`

```
                FulltextSimilarity ft_similarity = FulltextSimilarity::kBM25;
                BM25Params bm25_params;
                {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BaseExpression`

```

    ExpressionInfoTree<ExpressionIndexScanInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
        Exp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BaseTableRef`

```

    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BooleanT`

```
                }
                if (val.GetValue<BooleanT>()) {
                    // all true
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BuildFilterFulltextExpression`

```

void FilterExpressionPushDown::BuildFilterFulltextExpression(QueryContext *query_context,
                                                           ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BuildIndexFilterEvaluator`

```
            const auto index_filter_tree = tree_info_.BuildTree(result.index_filter_);
            result.index_filter_evaluator_ = BuildIndexFilterEv...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BuildIndexFilterEvaluatorForLeftoverFilterFulltextExpression`

```
            // build IndexFilterEvaluator for FilterFulltextExpression
            BuildIndexFilterEvaluatorForLeftoverFilterFulltextExpression(result...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `BuildTree`

```

    ExpressionInfoTree<ExpressionIndexScanInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
        Exp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `b_v`

```
                    if (iter = search_ops.options_.find("bm25_param_b"); iter != search_ops.options_.end()) {
                        const auto b_v =...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `base_expression`

```
import :expression_type;
import :base_expression;
import :function_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `base_table_ref`

```
import :filter_fulltext_expression;
import :base_table_ref;
import :scalar_function;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `base_table_ref_ptr`

```
    QueryContext *query_context_;
    const BaseTableRef *base_table_ref_ptr_;
    TableInfo *table_info_ = nullptr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `base_table_ref_ptr_`

```
    QueryContext *query_context_;
    const BaseTableRef *base_table_ref_ptr_;
    TableInfo *table_info_ = nullptr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `batch`

```
                        early_term_algo = EarlyTermAlgo::kAuto;
                    } else if (iter->second == "batch") {
                        earl...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `begin`

```
                    if (const auto &f_name = function_expression->ScalarFunctionName();
                        std::find(LogicalFunctionNames.begin()...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `binding`

```
                auto *column_expression = static_cast<const ColumnExpression *>(expression.get());
                const ColumnID column_id = column_e...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `block`

```
import :parse_fulltext_options;
import :block_index;
import :new_txn;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `block_index`

```
import :parse_fulltext_options;
import :block_index;
import :new_txn;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `block_index_`

```
        Status status;
        if (!base_table_ref->block_index_->table_meta_) {
            base_table_ref->block_index_->table_meta_ =
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `block_max`

```
                    // option: block max
                    iter = search_ops.options_.find("block_max");
                    if (iter == search_ops....
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bm25`

```
                FulltextSimilarity ft_similarity = FulltextSimilarity::kBM25;
                BM25Params bm25_params;
                {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bm25_param_b`

```
                    }
                    if (iter = search_ops.options_.find("bm25_param_b"); iter != search_ops.options_.end()) {
                  ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bm25_param_delta`

```
                    }
                    if (iter = search_ops.options_.find("bm25_param_delta"); iter != search_ops.options_.end()) {
              ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bm25_param_delta_phrase`

```
                    }
                    if (iter = search_ops.options_.find("bm25_param_delta_phrase"); iter != search_ops.options_.end()) {
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bm25_param_delta_term`

```
                    }
                    if (iter = search_ops.options_.find("bm25_param_delta_term"); iter != search_ops.options_.end()) {
         ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bm25_param_k1`

```
                    // option: bm25_params
                    if (iter = search_ops.options_.find("bm25_param_k1"); iter != search_ops.options_.end()...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bm25_params`

```
                FulltextSimilarity ft_similarity = FulltextSimilarity::kBM25;
                BM25Params bm25_params;
                {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bmw`

```
                        early_term_algo = EarlyTermAlgo::kNaive;
                    } else if (iter->second == "true" || iter->second == "bmw") {
   ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `bool`

```
                { // 1.
                    bool all_value = true;
                    for (const auto &child : tree.children) {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `boolean`

```
                if (val.type().type() != LogicalType::kBoolean) {
                    UnrecoverableError("Filter Expression must be boolean type!");
 ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `break`

```
                tree.info = Enum::kValueExpr;
                break;
            }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `build`

```
        if (expression) {
            // build info tree
            const auto original_tree = tree_info_.BuildTree(expression);
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `CalcValueResult`

```
            case Enum::kValueExpr: {
                const auto val = FilterExpressionPushDownHelper::CalcValueResult(*index_filter_tree_node.src_ptr)...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Column`

```
        // secondary index column
        kSecondaryIndexColumnExprOrAfterCast,
        kVarcharSecondaryIndexColumnExprOrAfterCast,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ColumnExpression`

```
            case ExpressionType::kColumn: {
                auto *column_expression = static_cast<const ColumnExpression *>(expression.get());
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ColumnID`

```
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_index_map_;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `CommonCheckCast`

```
            case ExpressionType::kCast: {
                CommonCheckCast(this, tree, expression, depth);
                break;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `CompareFunctionNames`

```
                        }
                    } else if (std::find(CompareFunctionNames.begin(), CompareFunctionNames.end(), f_name) != CompareFunctio...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `candidates`

```
            case Enum::kAndExpr: {
                std::vector<std::unique_ptr<IndexFilterEvaluator>> candidates;
                for (const auto &chi...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `case`

```
        switch (expression->type()) {
            case ExpressionType::kValue: {
                tree.info = Enum::kValueExpr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `cast_expression`

```
import :function_expression;
import :cast_expression;
import :column_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `check`

```
                        }
                        auto check_column_value = [](const Enum col, const Enum val, const bool is_equal_func) -> bool {
   ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `check_column_value`

```
                        }
                        auto check_column_value = [](const Enum col, const Enum val, const bool is_equal_func) -> bool {
   ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `child`

```
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
                for (const auto &...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `child_expression`

```
                tree.children.reserve(expression->arguments().size());
                for (const auto &child_expression : expression->arguments()) {
...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `child_index`

```
                for (const auto &child : tree_node.children) {
                    auto [child_index, child_leftover] = GetIndexFilterAndLeftoverFilte...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `child_leftover`

```
                for (const auto &child : tree_node.children) {
                    auto [child_index, child_leftover] = GetIndexFilterAndLeftoverFilte...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `children`

```
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
                for (const auto &...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `class`

```
struct ExpressionIndexScanInfo {
    enum class Enum {
        // mysterious expr
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `classify`

```
            //    1. flatten simple "AND" and "OR", build children first, check children result type
            //    2. classify children by 3 types...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `col`

```
import :cast_expression;
import :column_expression;
import :value_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `col_expr`

```
                }
                auto SolveForColVal = [&](std::shared_ptr<BaseExpression> &col_expr,
                                          std::...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `col_index`

```
                // 2. and, or
                // 3. col_index, val, >, <, >=, <=, =
                { // 1.
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `column`

```
import :cast_expression;
import :column_expression;
import :value_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `column2analyzer`

```

                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = index_reader->GetColumn2Analyzer();
                 ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `column_expression`

```
import :cast_expression;
import :column_expression;
import :value_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `column_id`

```
            auto column_name = index_base->column_name();
            ColumnID column_id = 0;
            std::tie(column_id, status) = table_meta_->G...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `column_idx`

```
                auto *column_expression = static_cast<const ColumnExpression *>(expression.get());
                const ColumnID column_id = column_e...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `column_index_reader`

```
import :query_node;
import :column_index_reader;
import :secondary_index_data;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `column_name`

```
            }
            auto column_name = index_base->column_name();
            ColumnID column_id = 0;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `compact`

```
            //    2. classify children by 3 types: column range (secondary index), filter fulltext, and complex logic
            //    3. try to comp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `compare`

```
                                          std::shared_ptr<BaseExpression> &val_expr,
                                          FilterCompareType initi...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `compare_type`

```
                                          std::shared_ptr<BaseExpression> &val_expr,
                                          FilterCompareType initi...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `complex`

```
            //    1. flatten simple "AND" and "OR", build children first, check children result type
            //    2. classify children by 3 types...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `const`

```

        // constant value
        kValueExpr,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `const_cast`

```
            table_info_ = base_table_ref_ptr_->table_info_.get();
            tree_info_.NewInitColumnIndexEntries(table_info_, query_context_->GetNew...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `constant`

```

        // constant value
        kValueExpr,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `constexpr`

```
                auto const &f_name = function_expression->ScalarFunctionName();
                static constexpr std::array<std::string, 5> PossibleFu...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `contains`

```
            }
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `continue`

```
            if (index_base->index_type_ != IndexType::kSecondary) {
                continue;
            }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `create_index_info`

```
import logical_type;
import create_index_info;
import search_options;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## D

### `DataType`

```
                    if (iter = search_ops.options_.find("threshold"); iter != search_ops.options_.end()) {
                        score_threshold = D...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `db_id_`

```
            base_table_ref->block_index_->table_meta_ =
                std::make_unique<TableMeta>(table_info->db_id_, table_info->table_id_, *table_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `db_meta`

```
import :table_meta;
import :db_meta;
import :kv_store;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `db_name_`

```
                NewTxn *new_txn = query_context_->GetNewTxn();
                Status status = new_txn->GetFullTextIndexReader(*table_info_->db_name_,...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `default`

```
                                }
                                default: {
                                    return false;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `default_field`

```
                    // option: default field
                    auto iter = search_ops.options_.find("default_field");
                    std::strin...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `delta_phrase`

```
                        bm25_params.delta_term = delta_v;
                        bm25_params.delta_phrase = delta_v;
                    }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `delta_phrase_v`

```
                    if (iter = search_ops.options_.find("bm25_param_delta_phrase"); iter != search_ops.options_.end()) {
                        const...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `delta_term`

```
                        }
                        bm25_params.delta_term = delta_v;
                        bm25_params.delta_phrase = delta_v;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `delta_term_v`

```
                    if (iter = search_ops.options_.find("bm25_param_delta_term"); iter != search_ops.options_.end()) {
                        const a...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `delta_v`

```
                    if (iter = search_ops.options_.find("bm25_param_delta"); iter != search_ops.options_.end()) {
                        const auto d...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `depth`

```

    ExpressionInfoTree<ExpressionIndexScanInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
        Exp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `distance`

```
                                              function_expression->arguments()[1],
                                              PossibleCompareTypes[...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `doc_iterator`

```
import :secondary_index_data;
import :doc_iterator;
import :search_driver;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## E

### `EarlyTermAlgo`

```

                EarlyTermAlgo early_term_algo = EarlyTermAlgo::kAuto;
                std::unique_ptr<QueryNode> query_tree;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Enum`

```
struct ExpressionIndexScanInfo {
    enum class Enum {
        // mysterious expr
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Expression`

```

struct ExpressionIndexScanInfo {
    enum class Enum {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ExpressionIndexScanInfo`

```

struct ExpressionIndexScanInfo {
    enum class Enum {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ExpressionInfoTree`

```

    ExpressionInfoTree<ExpressionIndexScanInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
        Exp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ExpressionType`

```
        switch (expression->type()) {
            case ExpressionType::kValue: {
                tree.info = Enum::kValueExpr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `early_term_algo`

```

                EarlyTermAlgo early_term_algo = EarlyTermAlgo::kAuto;
                std::unique_ptr<QueryNode> query_tree;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `else`

```
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} has multiple secondary indexes. Skipping one.", column_id));
           ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `emplace`

```
                auto table_index_meta = std::make_shared<TableIndexMeta>(index_id_str, index_name_str, *table_meta_);
                table_index_meta...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `emplace_back`

```
                auto table_index_meta = std::make_shared<TableIndexMeta>(index_id_str, index_name_str, *table_meta_);
                table_index_meta...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `empty`

```
                auto GetAndExpr = [&](std::vector<std::shared_ptr<BaseExpression>> expressions) -> std::shared_ptr<BaseExpression> {
                 ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `end`

```
                    if (const auto &f_name = function_expression->ScalarFunctionName();
                        std::find(LogicalFunctionNames.begin()...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `enum`

```
struct ExpressionIndexScanInfo {
    enum class Enum {
        // mysterious expr
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `error`

```
                        default: {
                            // error
                            UnrecoverableError("Wrong compare type!");
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `evaluator`

```

import :index_filter_evaluators;
import :index_filter_expression_info_tree;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `explicit`

```
public:
    explicit IndexScanFilterExpressionPushDownMethod(QueryContext *query_context, const BaseTableRef *base_table_ref_ptr)
        : query_cont...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `expr`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `expression`

```

module infinity_core:filter_expression_push_down_indexscanfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `expression_type`

```
import :infinity_exception;
import :expression_type;
import :base_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `expressions`

```
                }
                std::vector<std::shared_ptr<BaseExpression>> index_filter_expressions;
                std::vector<std::shared_ptr<B...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## F

### `Filter`

```
        // fulltext filter
        kFilterFulltextExpr,

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `FilterCompareType`

```
                static constexpr std::array<std::string, 5> PossibleFunctionNames{"<", ">", "<=", ">=", "="};
                constexpr std::array<Fil...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `FilterExpressionPushDown`

```

class IndexScanFilterExpressionPushDownMethod {
    using TreeT = ExpressionInfoTree<ExpressionIndexScanInfo>;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `FilterExpressionPushDownHelper`

```
            case Enum::kValueExpr: {
                const auto val = FilterExpressionPushDownHelper::CalcValueResult(*index_filter_tree_node.src_ptr)...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `FilterFulltextExpression`

```
        if (result.leftover_filter_) {
            // build IndexFilterEvaluator for FilterFulltextExpression
            BuildIndexFilterEvaluatorFor...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `FloatT`

```
                    if (iter = search_ops.options_.find("threshold"); iter != search_ops.options_.end()) {
                        score_threshold = D...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `For`

```

    IndexScanFilterExpressionPushDownResult SolveForIndexScan(const std::shared_ptr<BaseExpression> &expression) const {
        IndexScanFilterExpre...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `FulltextQueryOperatorOption`

```

                    auto query_operator_option = FulltextQueryOperatorOption::kInfinitySyntax;
                    // option: operator
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `FulltextSimilarity`

```
                f32 score_threshold = {};
                FulltextSimilarity ft_similarity = FulltextSimilarity::kBM25;
                BM25Params bm2...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Function`

```
            }
            case ExpressionType::kFunction: {
                tree.children.reserve(expression->arguments().size());
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `FunctionExpression`

```
                { // 2. 3. now not all value
                    auto *function_expression = static_cast<const FunctionExpression *>(expression.get())...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `f32`

```
                MinimumShouldMatchOption minimum_should_match_option;
                f32 score_threshold = {};
                FulltextSimilarity ft_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `f_name`

```
                    auto *function_expression = static_cast<const FunctionExpression *>(expression.get());
                    if (const auto &f_name ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `fake_tree`

```
                filter_fulltext_expression->block_index_ = base_table_ref_ptr_->block_index_;
                TreeT fake_tree;
                fake_tr...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `false`

```
                        if (child.info != Enum::kValueExpr) {
                            all_value = false;
                            break;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `field`

```

                    // option: default field
                    auto iter = search_ops.options_.find("default_field");
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `fields_`

```
                    SearchDriver search_driver(std::move(column2analyzer), default_field, query_operator_option);
                    query_tree = sea...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `filter`

```

module infinity_core:filter_expression_push_down_indexscanfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `filter_expression_push_down_helper`

```
import :index_filter_expression_info_tree;
import :filter_expression_push_down_helper;
import :query_context;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `filter_expression_push_down_indexscanfilter`

```

module infinity_core:filter_expression_push_down_indexscanfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `filter_expression_push_down_method`

```
                                                                                      const std::shared_ptr<BaseExpression> &expression) {
    IndexSc...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `filter_fulltext`

```
import :value_expression;
import :filter_fulltext_expression;
import :base_table_ref;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `filter_fulltext_evaluator_`

```
                fake_tree.info = Enum::kFilterFulltextExpr;
                filter_fulltext_expression->filter_fulltext_evaluator_ = BuildIndexFilterE...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `filter_fulltext_expr`

```
import :value_expression;
import :filter_fulltext_expression;
import :base_table_ref;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `filter_fulltext_expression`

```
import :value_expression;
import :filter_fulltext_expression;
import :base_table_ref;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `find`

```
                    if (const auto &f_name = function_expression->ScalarFunctionName();
                        std::find(LogicalFunctionNames.begin()...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `first`

```
            // For index:
            //    1. flatten simple "AND" and "OR", build children first, check children result type
            //    2. cl...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `flatten`

```
            // For index:
            //    1. flatten simple "AND" and "OR", build children first, check children result type
            //    2. cl...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `float`

```
                        if (k1_v < 0.0f) {
                            RecoverableError(Status::SyntaxError("bm25_param_k1 must be a non-negative floa...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `fmt`

```
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} h...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `format`

```
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} h...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `found`

```
                if (it == PossibleFunctionNames.end()) {
                    UnrecoverableError("Function name not found");
                }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `fst`

```
                for (const auto &child : tree_node.children) {
                    if (const auto [fst, snd] = GetIndexFilterAndLeftoverFilterFromTree...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ft_filter`

```
            case Type::kFulltextIndex: {
                auto *ft_filter = static_cast<IndexFilterEvaluatorFulltext *>(evaluator);
                ft_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ft_sim`

```
                f32 score_threshold = {};
                FulltextSimilarity ft_similarity = FulltextSimilarity::kBM25;
                BM25Params bm2...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ft_similarity`

```
                f32 score_threshold = {};
                FulltextSimilarity ft_similarity = FulltextSimilarity::kBM25;
                BM25Params bm2...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `full`

```
import :value_expression;
import :filter_fulltext_expression;
import :base_table_ref;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `fulltext`

```
import :value_expression;
import :filter_fulltext_expression;
import :base_table_ref;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `fulltext_evaluator_`

```
                fake_tree.info = Enum::kFilterFulltextExpr;
                filter_fulltext_expression->filter_fulltext_evaluator_ = BuildIndexFilterE...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `function`

```
import :base_expression;
import :function_expression;
import :cast_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `function_expression`

```
import :base_expression;
import :function_expression;
import :cast_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## G

### `Get`

```
        std::vector<std::string> *index_name_strs_ptr = nullptr;
        status = table_meta_->GetIndexIDs(index_id_strs_ptr, &index_name_strs_ptr);
 ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetAndExpr`

```
                }
                auto GetAndExpr = [&](std::vector<std::shared_ptr<BaseExpression>> expressions) -> std::shared_ptr<BaseExpression> {...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetColumn2Analyzer`

```

                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = index_reader->GetColumn2Analyzer();
                 ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetColumnIDByColumnName`

```
            ColumnID column_id = 0;
            std::tie(column_id, status) = table_meta_->GetColumnIDByColumnName(column_name);
            if (!stat...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetFullTextIndexReader`

```
                NewTxn *new_txn = query_context_->GetNewTxn();
                Status status = new_txn->GetFullTextIndexReader(*table_info_->db_name_,...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetFunctionSetByName`

```
    void Init() {
        const auto and_function_set_ptr = NewCatalog::GetFunctionSetByName(query_context_->storage()->new_catalog(), "AND");
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetIndexBase`

```
            std::shared_ptr<IndexBase> index_base;
            std::tie(index_base, status) = it->GetIndexBase();
            if (!status.ok()) {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetIndexFilterAndLeftoverFilterFromTreeNode`

```
            //    3. try to compact column range of same column into one range
            std::tie(result.index_filter_, result.leftover_filter_) = G...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetIndexIDs`

```
        std::vector<std::string> *index_name_strs_ptr = nullptr;
        status = table_meta_->GetIndexIDs(index_id_strs_ptr, &index_name_strs_ptr);
 ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetMostMatchFunction`

```
                    // build "and" function
                    ScalarFunction and_func = and_scalar_function_set_ptr_->GetMostMatchFunction(expressio...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetNewTxn`

```
            table_info_ = base_table_ref_ptr_->table_info_.get();
            tree_info_.NewInitColumnIndexEntries(table_info_, query_context_->GetNew...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `GetValue`

```
                }
                if (val.GetValue<BooleanT>()) {
                    // all true
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `get`

```
        }
        table_meta_ = base_table_ref->block_index_->table_meta_.get();
        auto &table_index_meta_map = base_table_ref->block_index_->ta...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## H

### `has`

```
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} h...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexBase`

```

            std::shared_ptr<IndexBase> index_base;
            std::tie(index_base, status) = it->GetIndexBase();
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexFilterEvaluator`

```
            const auto index_filter_tree = tree_info_.BuildTree(result.index_filter_);
            result.index_filter_evaluator_ = BuildIndexFilterEv...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexFilterEvaluatorAllFalse`

```
                // all false
                return std::make_unique<IndexFilterEvaluatorAllFalse>();
            }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexFilterEvaluatorAllTrue`

```
        } else {
            result.index_filter_evaluator_ = std::make_unique<IndexFilterEvaluatorAllTrue>();
        }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexFilterEvaluatorBuildFromAnd`

```
                // merge 2
                return IndexFilterEvaluatorBuildFromAnd(std::move(candidates));
            }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexFilterEvaluatorBuildFromOr`

```
                // merge 2
                return IndexFilterEvaluatorBuildFromOr(std::move(candidates));
            }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexFilterEvaluatorFulltext`

```
                }
                return std::make_unique<IndexFilterEvaluatorFulltext>(filter_fulltext_expr,
                                        ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexFilterEvaluatorLogicalChildren`

```
            case Type::kOr: {
                auto *mc = static_cast<const IndexFilterEvaluatorLogicalChildren *>(evaluator);
                Optimize...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexFilterEvaluatorSecondary`

```
                            std::shared_ptr<TableIndexMeta> secondary_index = tree_info_.new_candidate_column_index_map_.at(column_id);
              ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexIndex`

```
        if (!base_table_ref->index_index_) {
            base_table_ref->index_index_ = std::make_shared<IndexIndex>();
        }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexReader`

```
                auto *filter_fulltext_expr = static_cast<const FilterFulltextExpression *>(index_filter_tree_node.src_ptr->get());
                std...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexScanFilterExpressionPushDownMethod`

```

class IndexScanFilterExpressionPushDownMethod {
    using TreeT = ExpressionInfoTree<ExpressionIndexScanInfo>;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexScanFilterExpressionPushDownResult`

```

    IndexScanFilterExpressionPushDownResult SolveForIndexScan(const std::shared_ptr<BaseExpression> &expression) const {
        IndexScanFilterExpre...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `IndexType`

```
            }
            if (index_base->index_type_ != IndexType::kSecondary) {
                continue;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Init`

```

    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Invalid`

```
                    switch (auto res = BuildIndexFilterEvaluator(child); res->type()) {
                        case IndexFilterEvaluator::Type::kInva...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `import`

```

import :index_filter_evaluators;
import :index_filter_expression_info_tree;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index`

```

module infinity_core:filter_expression_push_down_indexscanfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_base`

```
import :scalar_function_set;
import :index_base;
import :new_catalog;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_filter`

```

import :index_filter_evaluators;
import :index_filter_expression_info_tree;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_filter_`

```

import :index_filter_evaluators;
import :index_filter_expression_info_tree;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_filter_evaluator_`

```
            const auto index_filter_tree = tree_info_.BuildTree(result.index_filter_);
            result.index_filter_evaluator_ = BuildIndexFilterEv...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_filter_evaluators`

```

import :index_filter_evaluators;
import :index_filter_expression_info_tree;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_filter_expression_info_tree`

```
import :index_filter_evaluators;
import :index_filter_expression_info_tree;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_filter_expressions`

```
                }
                std::vector<std::shared_ptr<BaseExpression>> index_filter_expressions;
                std::vector<std::shared_ptr<B...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_filter_tree`

```
            // build info tree
            const auto index_filter_tree = tree_info_.BuildTree(result.index_filter_);
            result.index_filter_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_filter_tree_node`

```

    inline std::unique_ptr<IndexFilterEvaluator> BuildIndexFilterEvaluator(const TreeT &index_filter_tree_node) const {
        switch (index_filter_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_id_str`

```

        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_name_strs_ptr = nullptr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_id_strs_ptr`

```

        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_name_strs_ptr = nullptr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_index_`

```
        }
        if (!base_table_ref->index_index_) {
            base_table_ref->index_index_ = std::make_shared<IndexIndex>();
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_name_str`

```
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_name_strs_ptr = nullptr;
        status = table...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_name_strs_ptr`

```
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_name_strs_ptr = nullptr;
        status = table...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_reader`

```
import :query_node;
import :column_index_reader;
import :secondary_index_data;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `index_type_`

```
            }
            if (index_base->index_type_ != IndexType::kSecondary) {
                continue;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `indexes`

```
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} h...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:filter_expression_push_down_indexscanfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:filter_expression_push_down_indexscanfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `infinity_exception`

```
import :query_context;
import :infinity_exception;
import :expression_type;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `info`

```
import :index_filter_evaluators;
import :index_filter_expression_info_tree;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `initial_compare_type`

```
                                          std::shared_ptr<BaseExpression> &val_expr,
                                          FilterCompareType initi...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `inline`

```

    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `into`

```
            //    2. classify children by 3 types: column range (secondary index), filter fulltext, and complex logic
            //    3. try to comp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `is_equal_func`

```
                        }
                        auto check_column_value = [](const Enum col, const Enum val, const bool is_equal_func) -> bool {
   ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `iter`

```
import :secondary_index_data;
import :doc_iterator;
import :search_driver;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `k1_v`

```
                    if (iter = search_ops.options_.find("bm25_param_k1"); iter != search_ops.options_.end()) {
                        const auto k1_v...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `kv_store`

```
import :db_meta;
import :kv_store;
import :utility;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `LOG_TRACE`

```
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} h...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `LogicalFunctionNames`

```
                    if (const auto &f_name = function_expression->ScalarFunctionName();
                        std::find(LogicalFunctionNames.begin()...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `LogicalType`

```
                if (new_candidate_column_index_map_.contains(column_id)) {
                    tree.info = column_expression->Type().type() == Logical...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `leftover_filter`

```
            //    3. try to compact column range of same column into one range
            std::tie(result.index_filter_, result.leftover_filter_) = G...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `leftover_filter_`

```
            //    3. try to compact column range of same column into one range
            std::tie(result.index_filter_, result.leftover_filter_) = G...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `leftover_filter_expressions`

```
                std::vector<std::shared_ptr<BaseExpression>> index_filter_expressions;
                std::vector<std::shared_ptr<BaseExpression>> le...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `logic`

```
import data_type;
import logical_type;
import create_index_info;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `logical`

```
import data_type;
import logical_type;
import create_index_info;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import create_index_info;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## M

### `Make`

```
                            std::shared_ptr<TableIndexMeta> secondary_index = tree_info_.new_candidate_column_index_map_.at(column_id);
              ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `MinimumShouldMatchOption`

```
                std::unique_ptr<QueryNode> query_tree;
                MinimumShouldMatchOption minimum_should_match_option;
                f32 score...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `make_shared`

```
        if (!base_table_ref->index_index_) {
            base_table_ref->index_index_ = std::make_shared<IndexIndex>();
        }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `make_unique`

```
            base_table_ref->block_index_->table_meta_ =
                std::make_unique<TableMeta>(table_info->db_id_, table_info->table_id_, *table_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `many`

```
                if (candidates.size() > 2) {
                    UnrecoverableError("Too many candidates");
                }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `map`

```
import :meta_info;
import :roaring_bitmap;
import :query_node;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `matching_text_`

```
                    SearchDriver search_driver(std::move(column2analyzer), default_field, query_operator_option);
                    query_tree = sea...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `max`

```

                    // option: block max
                    iter = search_ops.options_.find("block_max");
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `merge`

```
                }
                // merge 2
                return IndexFilterEvaluatorBuildFromAnd(std::move(candidates));
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `message`

```
                if (!status.ok()) {
                    UnrecoverableError(fmt::format("Get full text index reader error: {}", status.message()));
   ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `meta_info`

```
import :value;
import :meta_info;
import :roaring_bitmap;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `minimum_should_match`

```
                std::unique_ptr<QueryNode> query_tree;
                MinimumShouldMatchOption minimum_should_match_option;
                f32 score...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `minimum_should_match_option`

```
                std::unique_ptr<QueryNode> query_tree;
                MinimumShouldMatchOption minimum_should_match_option;
                f32 score...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `module`

```

module infinity_core:filter_expression_push_down_indexscanfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `move`

```
                auto table_index_meta = std::make_shared<TableIndexMeta>(index_id_str, index_name_str, *table_meta_);
                table_index_meta...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `multiple`

```
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} h...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `must`

```
                if (val.type().type() != LogicalType::kBoolean) {
                    UnrecoverableError("Filter Expression must be boolean type!");
 ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `mysterious`

```
    enum class Enum {
        // mysterious expr
        kUnknownExpr,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## N

### `NewCatalog`

```
    void Init() {
        const auto and_function_set_ptr = NewCatalog::GetFunctionSetByName(query_context_->storage()->new_catalog(), "AND");
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `NewInitColumnIndexEntries`

```

    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `NewTxn`

```

    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `negative`

```
                        if (k1_v < 0.0f) {
                            RecoverableError(Status::SyntaxError("bm25_param_k1 must be a non-negative floa...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `new_candidate_column_index_map_`

```
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_index_map_;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `new_catalog`

```
import :index_base;
import :new_catalog;
import :value;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `new_txn`

```
import :block_index;
import :new_txn;
import :table_index_meta;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `nodes`

```
            result.index_filter_evaluator_ = BuildIndexFilterEvaluator(index_filter_tree);
            // optimize fulltext nodes
            Optimize...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `non`

```
                        if (k1_v < 0.0f) {
                            RecoverableError(Status::SyntaxError("bm25_param_k1 must be a non-negative floa...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `now`

```
        // mysterious expr
        kUnknownExpr,

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `nullptr`

```
    // for index scan
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_ind...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `num`

```
struct ExpressionIndexScanInfo {
    enum class Enum {
        // mysterious expr
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `number`

```
                if (tree_node.children.size() != 2) {
                    UnrecoverableError("Wrong number of children");
                }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## O

### `OptimizeFulltextTree`

```
            // optimize fulltext nodes
            OptimizeFulltextTree(result.index_filter_evaluator_.get());
        } else {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `OptimizeQueryTree`

```
                auto *ft_filter = static_cast<IndexFilterEvaluatorFulltext *>(evaluator);
                ft_filter->OptimizeQueryTree();
            ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `one`

```
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} h...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `only`

```
            const auto original_tree = tree_info_.BuildTree(expression);
            // try split AND children that only use index
            // For ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `operator`

```

                    auto query_operator_option = FulltextQueryOperatorOption::kInfinitySyntax;
                    // option: operator
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `optimize`

```
            result.index_filter_evaluator_ = BuildIndexFilterEvaluator(index_filter_tree);
            // optimize fulltext nodes
            Optimize...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `option`

```
import :status;
import :parse_fulltext_options;
import :block_index;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `options_`

```
                {
                    SearchOptions search_ops(filter_fulltext_expr->options_text_);

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `options_text_`

```
                {
                    SearchOptions search_ops(filter_fulltext_expr->options_text_);

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `original_tree`

```
            // build info tree
            const auto original_tree = tree_info_.BuildTree(expression);
            // try split AND children that onl...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `other`

```
                        // 1. all column / unknown children: unknown
                        // 2. other: and / or
                        bool all_co...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `other_children_evaluators_`

```
                OptimizeFulltextTree(mc->fulltext_evaluator_.get());
                for (auto &ptr : mc->other_children_evaluators_) {
              ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## P

### `ParseMatchExprFailed`

```
                    if (!query_tree) {
                        RecoverableError(Status::ParseMatchExprFailed(filter_fulltext_expr->fields_, filter_ful...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ParseMinimumShouldMatchOption`

```
                    if (iter = search_ops.options_.find("minimum_should_match"); iter != search_ops.options_.end()) {
                        minimum_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ParseSingleWithFields`

```
                    SearchDriver search_driver(std::move(column2analyzer), default_field, query_operator_option);
                    query_tree = sea...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `PossibleCompareTypes`

```
                static constexpr std::array<std::string, 5> PossibleFunctionNames{"<", ">", "<=", ">=", "="};
                constexpr std::array<Fil...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `PossibleFunctionNames`

```
                auto const &f_name = function_expression->ScalarFunctionName();
                static constexpr std::array<std::string, 5> PossibleFu...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `PossibleReverseCompareTypes`

```
                                                                                FilterCompareType::kEqual};
                constexpr std::array<Filte...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `PushDownToIndexScan`

```

IndexScanFilterExpressionPushDownResult FilterExpressionPushDown::PushDownToIndexScan(QueryContext *query_context,
                                  ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `pair`

```
    //                    index_filter               leftover_filter
    inline std::pair<std::shared_ptr<BaseExpression>, std::shared_ptr<BaseExpress...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `parse_fulltext_options`

```
import :status;
import :parse_fulltext_options;
import :block_index;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `prepare`

```
        and_scalar_function_set_ptr_ = static_cast<ScalarFunctionSet *>(and_function_set_ptr.get());
        // prepare secondary index info
        i...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `private`

```

private:
    //                    index_filter               leftover_filter
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ptr`

```
    // for index scan
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_ind...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `public`

```

public:
    explicit IndexScanFilterExpressionPushDownMethod(QueryContext *query_context, const BaseTableRef *base_table_ref_ptr)
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `push_back`

```
                for (const auto &child_expression : expression->arguments()) {
                    tree.children.push_back(BuildTree(child_expression,...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## Q

### `QueryContext`

```
    // for index
    QueryContext *query_context_;
    const BaseTableRef *base_table_ref_ptr_;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `QueryNode`

```
                EarlyTermAlgo early_term_algo = EarlyTermAlgo::kAuto;
                std::unique_ptr<QueryNode> query_tree;
                MinimumSh...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `query_context`

```
import :filter_expression_push_down_helper;
import :query_context;
import :infinity_exception;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `query_context_`

```
    // for index
    QueryContext *query_context_;
    const BaseTableRef *base_table_ref_ptr_;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `query_node`

```
import :roaring_bitmap;
import :query_node;
import :column_index_reader;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `query_operator_option`

```

                    auto query_operator_option = FulltextQueryOperatorOption::kInfinitySyntax;
                    // option: operator
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `query_tree`

```
                EarlyTermAlgo early_term_algo = EarlyTermAlgo::kAuto;
                std::unique_ptr<QueryNode> query_tree;
                MinimumSh...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (!status.ok()) {
            RecoverableError(status);
        }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `range`

```
            //    1. flatten simple "AND" and "OR", build children first, check children result type
            //    2. classify children by 3 types...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `reader`

```
import :query_node;
import :column_index_reader;
import :secondary_index_data;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `res`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `reserve`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `result`

```
    IndexScanFilterExpressionPushDownResult SolveForIndexScan(const std::shared_ptr<BaseExpression> &expression) const {
        IndexScanFilterExpres...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `return`

```
                            if (val != Enum::kValueExpr) {
                                return false;
                            }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :meta_info;
import :roaring_bitmap;
import :query_node;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## S

### `ScalarFunction`

```
                    auto *function_expression = static_cast<const FunctionExpression *>(expression.get());
                    if (const auto &f_name ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ScalarFunctionName`

```
                    auto *function_expression = static_cast<const FunctionExpression *>(expression.get());
                    if (const auto &f_name ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
    TableInfo *table_info_ = nullptr;
    ScalarFunctionSet *and_scalar_function_set_ptr_ = nullptr;
    ExpressionIndexScanInfo tree_info_;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `SearchDriver`

```
                    std::map<std::string, std::map<std::string, std::string>> column2analyzer = index_reader->GetColumn2Analyzer();
                  ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `SearchOptions`

```
                {
                    SearchOptions search_ops(filter_fulltext_expr->options_text_);

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Skipping`

```
            if (new_candidate_column_index_map_.contains(column_id)) {
                LOG_TRACE(fmt::format("NewInitColumnIndexEntries(): Column {} h...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `SolveForColVal`

```
                }
                auto SolveForColVal = [&](std::shared_ptr<BaseExpression> &col_expr,
                                          std::...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `SolveForIndexScan`

```

    IndexScanFilterExpressionPushDownResult SolveForIndexScan(const std::shared_ptr<BaseExpression> &expression) const {
        IndexScanFilterExpre...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Status`

```
    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
        if (!...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `StringToValue`

```
                    if (iter = search_ops.options_.find("threshold"); iter != search_ops.options_.end()) {
                        score_threshold = D...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `SyntaxError`

```
                    } else {
                        RecoverableError(Status::SyntaxError("block_max option must be empty, auto, batch, false, true, b...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `same`

```
            //    2. classify children by 3 types: column range (secondary index), filter fulltext, and complex logic
            //    3. try to comp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `scalar_function`

```
import :base_table_ref;
import :scalar_function;
import :scalar_function_set;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `scalar_function_set`

```
import :scalar_function;
import :scalar_function_set;
import :index_base;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `scan`

```

module infinity_core:filter_expression_push_down_indexscanfilter.impl;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `score_threshold`

```
                MinimumShouldMatchOption minimum_should_match_option;
                f32 score_threshold = {};
                FulltextSimilarity ft_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `search_driver`

```
import :doc_iterator;
import :search_driver;
import :status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `search_ops`

```
                {
                    SearchOptions search_ops(filter_fulltext_expr->options_text_);

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `search_options`

```
import create_index_info;
import search_options;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `second`

```
import :column_index_reader;
import :secondary_index_data;
import :doc_iterator;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `secondary`

```
import :column_index_reader;
import :secondary_index_data;
import :doc_iterator;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `secondary_index`

```
import :column_index_reader;
import :secondary_index_data;
import :doc_iterator;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `secondary_index_data`

```
import :column_index_reader;
import :secondary_index_data;
import :doc_iterator;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :table_meta;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `shared_ptr`

```
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_index_map_;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `should`

```
                std::unique_ptr<QueryNode> query_tree;
                MinimumShouldMatchOption minimum_should_match_option;
                f32 score...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `similarity`

```
                f32 score_threshold = {};
                FulltextSimilarity ft_similarity = FulltextSimilarity::kBM25;
                BM25Params bm2...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `simple`

```
            // For index:
            //    1. flatten simple "AND" and "OR", build children first, check children result type
            //    2. cl...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `size`

```
        }
        for (size_t i = 0; i < index_id_strs_ptr->size(); ++i) {
            const std::string &index_id_str = (*index_id_strs_ptr)[i];
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `size_t`

```
        }
        for (size_t i = 0; i < index_id_strs_ptr->size(); ++i) {
            const std::string &index_id_str = (*index_id_strs_ptr)[i];
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `snd`

```
                for (const auto &child : tree_node.children) {
                    if (const auto [fst, snd] = GetIndexFilterAndLeftoverFilterFromTree...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `split`

```
            const auto original_tree = tree_info_.BuildTree(expression);
            // try split AND children that only use index
            // For ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `src_ptr`

```
        ExpressionInfoTree<ExpressionIndexScanInfo> tree;
        tree.src_ptr = &expression;
        switch (expression->type()) {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `static`

```
            case ExpressionType::kColumn: {
                auto *column_expression = static_cast<const ColumnExpression *>(expression.get());
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `static_cast`

```
            case ExpressionType::kColumn: {
                auto *column_expression = static_cast<const ColumnExpression *>(expression.get());
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `status`

```
import :search_driver;
import :status;
import :parse_fulltext_options;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `storage`

```
    void Init() {
        const auto and_function_set_ptr = NewCatalog::GetFunctionSetByName(query_context_->storage()->new_catalog(), "AND");
       ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `string`

```

        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_name_strs_ptr = nullptr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `struct`

```

struct ExpressionIndexScanInfo {
    enum class Enum {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `switch`

```
        tree.src_ptr = &expression;
        switch (expression->type()) {
            case ExpressionType::kValue: {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## T

### `TableIndexMeta`

```
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_index_map_;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `TableInfo`

```

    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `TableMeta`

```
    // for index scan
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_ind...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `ToLower`

```
                    if (iter = search_ops.options_.find("operator"); iter != search_ops.options_.end()) {
                        ToLower(iter->second...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Too`

```
                if (candidates.size() > 2) {
                    UnrecoverableError("Too many candidates");
                }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `TreeT`

```
class IndexScanFilterExpressionPushDownMethod {
    using TreeT = ExpressionInfoTree<ExpressionIndexScanInfo>;
    using Enum = ExpressionIndexScanInf...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Type`

```
            }
            if (index_base->index_type_ != IndexType::kSecondary) {
                continue;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_id_`

```
            base_table_ref->block_index_->table_meta_ =
                std::make_unique<TableMeta>(table_info->db_id_, table_info->table_id_, *table_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_index_meta`

```
import :new_txn;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_index_meta_map`

```
        table_meta_ = base_table_ref->block_index_->table_meta_.get();
        auto &table_index_meta_map = base_table_ref->block_index_->table_index_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_index_meta_map_`

```
        table_meta_ = base_table_ref->block_index_->table_meta_.get();
        auto &table_index_meta_map = base_table_ref->block_index_->table_index_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_info`

```

    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_info_`

```
    const BaseTableRef *base_table_ref_ptr_;
    TableInfo *table_info_ = nullptr;
    ScalarFunctionSet *and_scalar_function_set_ptr_ = nullptr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_meta`

```
import :segment_index_meta;
import :table_meta;
import :db_meta;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_meta_`

```
    // for index scan
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_ind...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `table_name_`

```
            base_table_ref->block_index_->table_meta_ =
                std::make_unique<TableMeta>(table_info->db_id_, table_info->table_id_, *table_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `text`

```
import :filter_expression_push_down_helper;
import :query_context;
import :infinity_exception;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `that`

```
            const auto original_tree = tree_info_.BuildTree(expression);
            // try split AND children that only use index
            // For ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `threshold`

```
                MinimumShouldMatchOption minimum_should_match_option;
                f32 score_threshold = {};
                FulltextSimilarity ft_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `tie`

```
            std::shared_ptr<IndexBase> index_base;
            std::tie(index_base, status) = it->GetIndexBase();
            if (!status.ok()) {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `top`

```

                    // option: top n
                    if (search_ops.options_.contains("topn")) {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `topn`

```
                    // option: top n
                    if (search_ops.options_.contains("topn")) {
                        RecoverableError(Status::...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `treated`

```

        // logical expr ("not" is treated as unknown)
        kAndExpr,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `tree`

```
import :index_filter_evaluators;
import :index_filter_expression_info_tree;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `tree_info_`

```
    ScalarFunctionSet *and_scalar_function_set_ptr_ = nullptr;
    ExpressionIndexScanInfo tree_info_;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `tree_node`

```
    inline std::pair<std::shared_ptr<BaseExpression>, std::shared_ptr<BaseExpression>>
    GetIndexFilterAndLeftoverFilterFromTreeNode(const TreeT &tr...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `true`

```
                { // 1.
                    bool all_value = true;
                    for (const auto &child : tree.children) {
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `try`

```
            const auto original_tree = tree_info_.BuildTree(expression);
            // try split AND children that only use index
            // For ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `type`

```
import :infinity_exception;
import :expression_type;
import :base_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `UnrecoverableError`

```
                        if (tree.children.size() != 2) {
                            UnrecoverableError("Function argument num != 2");
               ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `UnwindCast`

```
                    auto [column_id, value, compare_type] =
                        FilterExpressionPushDownHelper::UnwindCast(col_expr, std::move(val...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `u32`

```

    ExpressionInfoTree<ExpressionIndexScanInfo> BuildTree(const std::shared_ptr<BaseExpression> &expression, const u32 depth = 0) const {
        Exp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `unique_ptr`

```

    inline std::unique_ptr<IndexFilterEvaluator> BuildIndexFilterEvaluator(const TreeT &index_filter_tree_node) const {
        switch (index_filter_...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `unknown`

```

        // logical expr ("not" is treated as unknown)
        kAndExpr,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `unordered_map`

```
    TableMeta *table_meta_ = nullptr;
    std::unordered_map<ColumnID, std::shared_ptr<TableIndexMeta>> new_candidate_column_index_map_;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `using`

```
class IndexScanFilterExpressionPushDownMethod {
    using TreeT = ExpressionInfoTree<ExpressionIndexScanInfo>;
    using Enum = ExpressionIndexScanInf...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `utility`

```
import :kv_store;
import :utility;

```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `val`

```

import :index_filter_evaluators;
import :index_filter_expression_info_tree;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `val_expr`

```
                auto SolveForColVal = [&](std::shared_ptr<BaseExpression> &col_expr,
                                          std::shared_ptr<BaseExp...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `val_right`

```
                                          FilterCompareType initial_compare_type) -> std::unique_ptr<IndexFilterEvaluator> {
                    auto ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `value`

```
import :column_expression;
import :value_expression;
import :filter_fulltext_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `value_expression`

```
import :column_expression;
import :value_expression;
import :filter_fulltext_expression;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `vector`

```

        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_name_strs_ptr = nullptr;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `void`

```

    inline void NewInitColumnIndexEntries(TableInfo *table_info, NewTxn *new_txn, BaseTableRef *base_table_ref) {
        Status status;
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `Wrong`

```
                if (tree_node.children.size() != 2) {
                    UnrecoverableError("Wrong number of children");
                }
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](filter_expression_push_down_indexscanfilter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
