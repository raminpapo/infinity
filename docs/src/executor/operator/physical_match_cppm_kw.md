# Keywords Index: physical_match.cppm

**Source:** `src/executor/operator/physical_match.cppm`
**Total Keywords:** 171

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `AddCache`

```
private:
    void AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_bloc...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `alias_`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `BM25Params`

```
class BaseExpression;
struct BM25Params;
enum class FulltextSimilarity;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `BaseExpression`

```
namespace infinity {
class BaseExpression;
struct BM25Params;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `BaseTableRef`

```
    explicit PhysicalMatch(u64 id,
                           std::shared_ptr<BaseTableRef> base_table_ref,
                           std::shared_ptr...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `base_table_ref`

```
import :doc_iterator;
import :base_table_ref;
import :common_query_filter;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `base_table_ref_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `begin_threshold`

```
                           std::unique_ptr<QueryNode> &&query_tree,
                           float begin_threshold,
                           Early...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `begin_threshold_`

```
    std::unique_ptr<QueryNode> query_tree_;
    float begin_threshold_;
    EarlyTermAlgo early_term_algo_{EarlyTermAlgo::kAuto};
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `bm25_params`

```
                           FulltextSimilarity ft_similarity,
                           const BM25Params &bm25_params,
                           u64 ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `bm25_params_`

```
    FulltextSimilarity ft_similarity_{FulltextSimilarity::kBM25};
    BM25Params bm25_params_;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `bool`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
                           bool cache_result);

```

[↑ Back to docs](physical_match_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `CommonQueryFilter`

```
                           u32 top_n,
                           const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                      ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `cache_mgr`

```
private:
    void AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_bloc...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `cache_result`

```
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
                           bool cache_result);

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `class`

```
namespace infinity {
class BaseExpression;
struct BM25Params;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `common_query_filter`

```
import :base_table_ref;
import :common_query_filter;
import :meta_info;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `common_query_filter_`

```

    std::shared_ptr<BaseExpression> filter_expression() const { return common_query_filter_->original_filter_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `const`

```
                           u32 top_n,
                           const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                      ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_cppm_docs.md)


## D

### `DataBlock`

```
class ResultCacheManager;
struct DataBlock;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `DataType`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `doc_iterator`

```
import :parse_fulltext_options;
import :doc_iterator;
import :base_table_ref;
```

[↑ Back to docs](physical_match_cppm_docs.md)


## E

### `EarlyTermAlgo`

```
                           float begin_threshold,
                           EarlyTermAlgo early_term_algo,
                           u32 top_n,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `ExecuteInner`

```

    bool ExecuteInner(QueryContext *query_context, OperatorState *operator_state);
};
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `early_term_algo`

```
                           float begin_threshold,
                           EarlyTermAlgo early_term_algo,
                           u32 top_n,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `early_term_algo_`

```
    float begin_threshold_;
    EarlyTermAlgo early_term_algo_{EarlyTermAlgo::kAuto};
    u32 top_n_{1};
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `enum`

```
struct BM25Params;
enum class FulltextSimilarity;
class MatchExpression;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalMatch(u64 id,
                           std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `export`

```

export module infinity_core:physical_match;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_cppm_docs.md)


## F

### `FillingTableRefs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `FulltextSimilarity`

```
struct BM25Params;
enum class FulltextSimilarity;
class MatchExpression;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `f32`

```
                           RankFeaturesOption &&rank_features_option,
                           f32 score_threshold,
                           Fullt...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `features`

```
                           MinimumShouldMatchOption &&minimum_should_match_option,
                           RankFeaturesOption &&rank_features_optio...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `filter`

```
import :base_table_ref;
import :common_query_filter;
import :meta_info;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `filter_expression`

```

    std::shared_ptr<BaseExpression> filter_expression() const { return common_query_filter_->original_filter_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `final`

```

export class PhysicalMatch final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `float`

```
                           std::unique_ptr<QueryNode> &&query_tree,
                           float begin_threshold,
                           Early...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `ft_similarity`

```
                           f32 score_threshold,
                           FulltextSimilarity ft_similarity,
                           const BM25Para...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `ft_similarity_`

```
    f32 score_threshold_{};
    FulltextSimilarity ft_similarity_{FulltextSimilarity::kBM25};
    BM25Params bm25_params_;
```

[↑ Back to docs](physical_match_cppm_docs.md)


## G

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `get`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `IndexReader`

```
                           std::shared_ptr<MatchExpression> match_expr,
                           std::shared_ptr<IndexReader> index_reader,
        ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `import`

```

import :physical_operator;
import :parse_fulltext_options;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `index_reader`

```
                           std::shared_ptr<MatchExpression> match_expr,
                           std::shared_ptr<IndexReader> index_reader,
        ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `index_reader_`

```
    std::shared_ptr<MatchExpression> match_expr_;
    std::shared_ptr<IndexReader> index_reader_;
    std::unique_ptr<QueryNode> query_tree_;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_match;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_match;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `insert`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_match_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `LoadMeta`

```
                           u64 match_table_index,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
                      ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `load_metas`

```
                           u64 match_table_index,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
                      ...
```

[↑ Back to docs](physical_match_cppm_docs.md)


## M

### `MatchExpression`

```
enum class FulltextSimilarity;
class MatchExpression;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `MinimumShouldMatchOption`

```
                           const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                           MinimumShouldMatchOption &&minimu...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `match_expr`

```
                           std::shared_ptr<BaseTableRef> base_table_ref,
                           std::shared_ptr<MatchExpression> match_expr,
     ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `match_expr_`

```

    [[nodiscard]] inline const std::shared_ptr<MatchExpression> &match_expr() const { return match_expr_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `match_table_index`

```
                           const BM25Params &bm25_params,
                           u64 match_table_index,
                           std::shared_ptr...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `meta_info`

```
import :common_query_filter;
import :meta_info;
import :query_node;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `minimum_should_match`

```
                           const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                           MinimumShouldMatchOption &&minimu...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `minimum_should_match_option`

```
                           const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                           MinimumShouldMatchOption &&minimu...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `minimum_should_match_option_`

```
    // for minimum_should_match
    MinimumShouldMatchOption minimum_should_match_option_{};
    // for rank features
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `module`

```

export module infinity_core:physical_match;

```

[↑ Back to docs](physical_match_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
class BaseExpression;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `operator_state`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `original_filter_`

```

    std::shared_ptr<BaseExpression> filter_expression() const { return common_query_filter_->original_filter_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `output_data_blocks`

```
private:
    void AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_bloc...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `override`

```

    ~PhysicalMatch() override;

```

[↑ Back to docs](physical_match_cppm_docs.md)


## P

### `PhysicalMatch`

```

export class PhysicalMatch final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalMatch final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `parse_fulltext_options`

```
import :physical_operator;
import :parse_fulltext_options;
import :doc_iterator;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `physical_match`

```

export module infinity_core:physical_match;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `physical_operator`

```

import :physical_operator;
import :parse_fulltext_options;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `private`

```

private:
    void AddCache(QueryContext *query_context, ResultCacheManager *cache_mgr, const std::vector<std::unique_ptr<DataBlock>> &output_data_blo...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `public`

```

export class PhysicalMatch final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_match_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `QueryNode`

```
                           std::shared_ptr<IndexReader> index_reader,
                           std::unique_ptr<QueryNode> &&query_tree,
            ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `query_context`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `query_node`

```
import :meta_info;
import :query_node;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `query_tree`

```
                           std::shared_ptr<IndexReader> index_reader,
                           std::unique_ptr<QueryNode> &&query_tree,
            ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `query_tree_`

```
    std::shared_ptr<IndexReader> index_reader_;
    std::unique_ptr<QueryNode> query_tree_;
    float begin_threshold_;
```

[↑ Back to docs](physical_match_cppm_docs.md)


## R

### `RankFeaturesOption`

```
                           MinimumShouldMatchOption &&minimum_should_match_option,
                           RankFeaturesOption &&rank_features_optio...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `ResultCacheManager`

```

class ResultCacheManager;
struct DataBlock;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `rank`

```
                           MinimumShouldMatchOption &&minimum_should_match_option,
                           RankFeaturesOption &&rank_features_optio...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `rank_features_option`

```
                           MinimumShouldMatchOption &&minimum_should_match_option,
                           RankFeaturesOption &&rank_features_optio...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `rank_features_option_`

```
    // for rank features
    RankFeaturesOption rank_features_option_{};
    f32 score_threshold_{};
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `return`

```

    size_t TaskletCount() override { return 1; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `score_threshold`

```
                           RankFeaturesOption &&rank_features_option,
                           f32 score_threshold,
                           Fullt...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `score_threshold_`

```
    RankFeaturesOption rank_features_option_{};
    f32 score_threshold_{};
    FulltextSimilarity ft_similarity_{FulltextSimilarity::kBM25};
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `shared_ptr`

```
    explicit PhysicalMatch(u64 id,
                           std::shared_ptr<BaseTableRef> base_table_ref,
                           std::shared_ptr...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `size_t`

```

    size_t TaskletCount() override { return 1; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `space`

```

namespace infinity {
class BaseExpression;
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `std`

```
    explicit PhysicalMatch(u64 id,
                           std::shared_ptr<BaseTableRef> base_table_ref,
                           std::shared_ptr...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `string`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `struct`

```
class BaseExpression;
struct BM25Params;
enum class FulltextSimilarity;
```

[↑ Back to docs](physical_match_cppm_docs.md)


## T

### `TableAlias`

```

    [[nodiscard]] inline std::string TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `TableInfo`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `TaskletCount`

```

    size_t TaskletCount() override { return 1; }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const;

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `table_index`

```
                           const BM25Params &bm25_params,
                           u64 match_table_index,
                           std::shared_ptr...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `table_index_`

```
    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref_...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `table_info`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `table_info_`

```

    [[nodiscard]] inline TableInfo *table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_match_cppm_docs.md)

### `table_refs`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `top_n`

```
                           EarlyTermAlgo early_term_algo,
                           u32 top_n,
                           const std::shared_ptr<Commo...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `top_n_`

```

    size_t top_n() const { return top_n_; }

```

[↑ Back to docs](physical_match_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `u32`

```
                           EarlyTermAlgo early_term_algo,
                           u32 top_n,
                           const std::shared_ptr<Commo...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalMatch(u64 id,
                           std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `unique_ptr`

```
                           std::shared_ptr<IndexReader> index_reader,
                           std::unique_ptr<QueryNode> &&query_tree,
            ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `unordered_map`

```

    void FillingTableRefs(std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) override {
        table_refs.insert({base_table_ref...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `vector`

```
                           u64 match_table_index,
                           std::shared_ptr<std::vector<LoadMeta>> load_metas,
                      ...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_match_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
