# Keywords Index: index_filter_evaluators.cppm

**Source:** `src/planner/optimizer/index_scan/index_filter_evaluators.cppm`
**Total Keywords:** 194

---


## A

### `AND`

```
// 2. filter_fulltext
// 3. AND, OR

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `after_optimize_`

```
    RankFeaturesOption rank_features_option_;
    std::atomic_flag after_optimize_ = {};
    f32 score_threshold_ = {};
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `atomic_flag`

```
    RankFeaturesOption rank_features_option_;
    std::atomic_flag after_optimize_ = {};
    f32 score_threshold_ = {};
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `BM25Params`

```
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
    BM25Params bm25_params_;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `BaseExpression`

```
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `Bitmask`

```
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segme...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `base_expression`

```
import :filter_fulltext_expression;
import :base_expression;
import :meta_info;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `bm25_params`

```
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
    BM25Params bm25_params_;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `bm25_params_`

```
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
    BM25Params bm25_params_;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `bool`

```
    ColumnID column_id() const { return column_id_; }
    virtual bool IsValid() const = 0;
    virtual void Merge(IndexFilterEvaluatorSecondary &othe...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `ColumnID`

```
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
    ColumnID column_id_ = std::numeric_limits<ColumnID>::max();
    L...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `candidates`

```

export std::unique_ptr<IndexFilterEvaluator> IndexFilterEvaluatorBuildFromAnd(std::vector<std::unique_ptr<IndexFilterEvaluator>> candidates);
export ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `column_id`

```
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
    ColumnID column_id_ = std::numeric_limits<ColumnID>::max();
    L...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `column_id_`

```
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
    ColumnID column_id_ = std::numeric_limits<ColumnID>::max();
    L...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `column_index_reader`

```
import :query_node;
import :column_index_reader;
import :value;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `column_logical_type`

```
    ColumnID column_id_ = std::numeric_limits<ColumnID>::max();
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    std::shared_ptr<Tabl...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `column_logical_type_`

```
    ColumnID column_id_ = std::numeric_limits<ColumnID>::max();
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    std::shared_ptr<Tabl...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `columns`

```
export struct IndexFilterEvaluatorLogicalChildren : IndexFilterEvaluator {
    // 1. several IndexFilterEvaluatorSecondary from different columns
    ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `combined`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `compare_type`

```
                                                               std::shared_ptr<TableIndexMeta> new_secondary_index,
                                  ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `complex`

```
    std::unique_ptr<IndexFilterEvaluatorFulltext> fulltext_evaluator_;
    // 3. complex logic
    std::vector<std::unique_ptr<IndexFilterEvaluator>> ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `const`

```
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segme...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## D

### `different`

```
export struct IndexFilterEvaluatorLogicalChildren : IndexFilterEvaluator {
    // 1. several IndexFilterEvaluatorSecondary from different columns
    ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `doc_iterator`

```
import :value;
import :doc_iterator;
import :parse_fulltext_options;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## E

### `EarlyTermAlgo`

```
    const TableInfo *table_info_ = nullptr;
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;
    std::shared_ptr<IndexReader> index_reader_...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `Evaluate`

```
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segme...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `early_term_algo`

```
    const TableInfo *table_info_ = nullptr;
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;
    std::shared_ptr<IndexReader> index_reader_...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `early_term_algo_`

```
    const TableInfo *table_info_ = nullptr;
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;
    std::shared_ptr<IndexReader> index_reader_...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `empty`

```
    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;
    bool HaveMinimumShouldMatchOption() const { return !mi...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `end`

```
// maybe combined from multiple exprs
// [start, end] pairs
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `export`

```

export module infinity_core:index_filter_evaluators;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `expr`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `exprs`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## F

### `FilterCompareType`

```
                                                               std::shared_ptr<TableIndexMeta> new_secondary_index,
                                  ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `FilterFulltextExpression`

```
export struct IndexFilterEvaluatorFulltext final : IndexFilterEvaluator {
    std::vector<const FilterFulltextExpression *> src_filter_fulltext_expres...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `FulltextSimilarity`

```
    f32 score_threshold_ = {};
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
    BM25Params bm25_params_;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `f32`

```
    std::atomic_flag after_optimize_ = {};
    f32 score_threshold_ = {};
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `filter_expression_push_down`

```
import :secondary_index_data;
import :filter_expression_push_down;
import :filter_expression_push_down_helper;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `filter_expression_push_down_helper`

```
import :filter_expression_push_down;
import :filter_expression_push_down_helper;
import :filter_fulltext_expression;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `filter_fulltext`

```
import :filter_expression_push_down_helper;
import :filter_fulltext_expression;
import :base_expression;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `filter_fulltext_expression`

```
import :filter_expression_push_down_helper;
import :filter_fulltext_expression;
import :base_expression;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `final`

```
// maybe combined from multiple filter_fulltext exprs
export struct IndexFilterEvaluatorFulltext final : IndexFilterEvaluator {
    std::vector<const ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `from`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `ft_similarity`

```
    f32 score_threshold_ = {};
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
    BM25Params bm25_params_;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `ft_similarity_`

```
    f32 score_threshold_ = {};
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
    BM25Params bm25_params_;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `fulltext_evaluator_`

```
    // 2. optional filter_fulltext expr
    std::unique_ptr<IndexFilterEvaluatorFulltext> fulltext_evaluator_;
    // 3. complex logic
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## G

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## H

### `HaveMinimumShouldMatchOption`

```
    Bitmask Evaluate(SegmentID segment_id, SegmentOffset segment_row_count) const override;
    bool HaveMinimumShouldMatchOption() const { return !mi...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluator`

```

export struct IndexFilterEvaluatorAllTrue : IndexFilterEvaluator {
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorAND`

```
// maybe combined from multiple AND
struct IndexFilterEvaluatorAND final : IndexFilterEvaluatorLogicalChildren {
    IndexFilterEvaluatorAND() : Index...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorAllFalse`

```

export struct IndexFilterEvaluatorAllFalse : IndexFilterEvaluator {
    IndexFilterEvaluatorAllFalse() : IndexFilterEvaluator(Type::kAllFalse) {}
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorAllTrue`

```

export struct IndexFilterEvaluatorAllTrue : IndexFilterEvaluator {
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorBuildFromAnd`

```

export std::unique_ptr<IndexFilterEvaluator> IndexFilterEvaluatorBuildFromAnd(std::vector<std::unique_ptr<IndexFilterEvaluator>> candidates);
export ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorBuildFromOr`

```
export std::unique_ptr<IndexFilterEvaluator> IndexFilterEvaluatorBuildFromAnd(std::vector<std::unique_ptr<IndexFilterEvaluator>> candidates);
export s...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorFulltext`

```
// maybe combined from multiple filter_fulltext exprs
export struct IndexFilterEvaluatorFulltext final : IndexFilterEvaluator {
    std::vector<const ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorLogicalChildren`

```

export struct IndexFilterEvaluatorLogicalChildren : IndexFilterEvaluator {
    // 1. several IndexFilterEvaluatorSecondary from different columns
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorOR`

```
// maybe combined from multiple OR
struct IndexFilterEvaluatorOR final : IndexFilterEvaluatorLogicalChildren {
    IndexFilterEvaluatorOR() : IndexFil...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexFilterEvaluatorSecondary`

```
// [start, end] pairs
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
    std::vector<const BaseExpression *> src_filter_secondar...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IndexReader`

```
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;
    std::shared_ptr<IndexReader> index_reader_;
    std::unique_ptr<QueryNode> query_tree_...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `IsValid`

```
    ColumnID column_id() const { return column_id_; }
    virtual bool IsValid() const = 0;
    virtual void Merge(IndexFilterEvaluatorSecondary &othe...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `import`

```

import :roaring_bitmap;
import :secondary_index_data;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `index`

```

export module infinity_core:index_filter_evaluators;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `index_filter_evaluators`

```

export module infinity_core:index_filter_evaluators;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `index_reader`

```
import :query_node;
import :column_index_reader;
import :value;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `index_reader_`

```
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;
    std::shared_ptr<IndexReader> index_reader_;
    std::unique_ptr<QueryNode> query_tree_...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `infinity`

```

export module infinity_core:index_filter_evaluators;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:index_filter_evaluators;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `LogicalType`

```
    ColumnID column_id_ = std::numeric_limits<ColumnID>::max();
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    std::shared_ptr<Tabl...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `logic`

```

import logical_type;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `logical_type`

```

import logical_type;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## M

### `Make`

```
    virtual void Merge(IndexFilterEvaluatorSecondary &other, Type op) = 0;
    static std::unique_ptr<IndexFilterEvaluatorSecondary> Make(const BaseEx...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `Merge`

```
    virtual bool IsValid() const = 0;
    virtual void Merge(IndexFilterEvaluatorSecondary &other, Type op) = 0;
    static std::unique_ptr<IndexFilte...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `MinimumShouldMatchOption`

```
    std::unique_ptr<QueryNode> query_tree_;
    MinimumShouldMatchOption minimum_should_match_option_;
    u32 minimum_should_match_ = 0;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `max`

```
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
    ColumnID column_id_ = std::numeric_limits<ColumnID>::max();
    L...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `maybe`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `meta_info`

```
import :base_expression;
import :meta_info;
import :query_node;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `minimum_should_match_`

```
    std::unique_ptr<QueryNode> query_tree_;
    MinimumShouldMatchOption minimum_should_match_option_;
    u32 minimum_should_match_ = 0;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `minimum_should_match_option`

```
    std::unique_ptr<QueryNode> query_tree_;
    MinimumShouldMatchOption minimum_should_match_option_;
    u32 minimum_should_match_ = 0;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `minimum_should_match_option_`

```
    std::unique_ptr<QueryNode> query_tree_;
    MinimumShouldMatchOption minimum_should_match_option_;
    u32 minimum_should_match_ = 0;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `module`

```

export module infinity_core:index_filter_evaluators;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `move`

```
        : IndexFilterEvaluator(Type::kSecondaryIndex), src_filter_secondary_index_expressions_({src_expr}), column_id_(column_id),
          column_lo...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `multiple`

```

// maybe combined from multiple exprs
// [start, end] pairs
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `new_secondary_index`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    std::shared_ptr<TableIndexMeta> new_secondary_index_ = nullptr;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `new_secondary_index_`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    std::shared_ptr<TableIndexMeta> new_secondary_index_ = nullptr;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `nullptr`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    std::shared_ptr<TableIndexMeta> new_secondary_index_ = nullptr;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `numeric_limits`

```
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
    ColumnID column_id_ = std::numeric_limits<ColumnID>::max();
    L...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## O

### `OptimizeQueryTree`

```
    bool HaveMinimumShouldMatchOption() const { return !minimum_should_match_option_.empty(); }
    void OptimizeQueryTree();
};
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `optional`

```
    std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>> secondary_index_evaluators_;
    // 2. optional filter_fulltext expr
    std::unique_p...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `other`

```
    virtual bool IsValid() const = 0;
    virtual void Merge(IndexFilterEvaluatorSecondary &other, Type op) = 0;
    static std::unique_ptr<IndexFilte...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `other_children_evaluators_`

```
    // 3. complex logic
    std::vector<std::unique_ptr<IndexFilterEvaluator>> other_children_evaluators_;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `override`

```
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segme...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## P

### `pairs`

```
// maybe combined from multiple exprs
// [start, end] pairs
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `parse_fulltext_options`

```
import :doc_iterator;
import :parse_fulltext_options;
import :table_index_meta;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `protected`

```

protected:
    IndexFilterEvaluatorSecondary(const BaseExpression *src_expr,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## Q

### `QueryNode`

```
    std::shared_ptr<IndexReader> index_reader_;
    std::unique_ptr<QueryNode> query_tree_;
    MinimumShouldMatchOption minimum_should_match_option_;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `query_node`

```
import :meta_info;
import :query_node;
import :column_index_reader;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `query_tree`

```
    std::shared_ptr<IndexReader> index_reader_;
    std::unique_ptr<QueryNode> query_tree_;
    MinimumShouldMatchOption minimum_should_match_option_;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `query_tree_`

```
    std::shared_ptr<IndexReader> index_reader_;
    std::unique_ptr<QueryNode> query_tree_;
    MinimumShouldMatchOption minimum_should_match_option_;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## R

### `RankFeaturesOption`

```
    u32 minimum_should_match_ = 0;
    RankFeaturesOption rank_features_option_;
    std::atomic_flag after_optimize_ = {};
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `rank_features_option_`

```
    u32 minimum_should_match_ = 0;
    RankFeaturesOption rank_features_option_;
    std::atomic_flag after_optimize_ = {};
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `result`

```
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segment_row_count) const override {
        Bitmask result(segment_row_count);
  ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `return`

```
        Bitmask result(segment_row_count);
        return result;
    }
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `roaring_bitmap`

```

import :roaring_bitmap;
import :secondary_index_data;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `SegmentID`

```
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segme...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `SegmentOffset`

```
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segme...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `SetAllFalse`

```
        Bitmask result(segment_row_count);
        result.SetAllFalse();
        return result;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `score_threshold`

```
    std::atomic_flag after_optimize_ = {};
    f32 score_threshold_ = {};
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `score_threshold_`

```
    std::atomic_flag after_optimize_ = {};
    f32 score_threshold_ = {};
    FulltextSimilarity ft_similarity_ = FulltextSimilarity::kBM25;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `secondary`

```
import :roaring_bitmap;
import :secondary_index_data;
import :filter_expression_push_down;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `secondary_index_data`

```
import :roaring_bitmap;
import :secondary_index_data;
import :filter_expression_push_down;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `secondary_index_evaluators_`

```
    // 1. several IndexFilterEvaluatorSecondary from different columns
    std::vector<std::unique_ptr<IndexFilterEvaluatorSecondary>> secondary_index...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `segment_id`

```
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segme...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `segment_row_count`

```
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bitmask Evaluate(const SegmentID segment_id, const SegmentOffset segme...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `several`

```
export struct IndexFilterEvaluatorLogicalChildren : IndexFilterEvaluator {
    // 1. several IndexFilterEvaluatorSecondary from different columns
    ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `shared_ptr`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    std::shared_ptr<TableIndexMeta> new_secondary_index_ = nullptr;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `src_expr`

```
protected:
    IndexFilterEvaluatorSecondary(const BaseExpression *src_expr,
                                  const ColumnID column_id,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `src_filter_fulltext_expression`

```
export struct IndexFilterEvaluatorFulltext final : IndexFilterEvaluator {
    std::vector<const FilterFulltextExpression *> src_filter_fulltext_expres...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `src_filter_fulltext_expressions_`

```
export struct IndexFilterEvaluatorFulltext final : IndexFilterEvaluator {
    std::vector<const FilterFulltextExpression *> src_filter_fulltext_expres...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `src_filter_secondary_index_expressions`

```
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `src_filter_secondary_index_expressions_`

```
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `start`

```
// maybe combined from multiple exprs
// [start, end] pairs
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `static`

```
    virtual void Merge(IndexFilterEvaluatorSecondary &other, Type op) = 0;
    static std::unique_ptr<IndexFilterEvaluatorSecondary> Make(const BaseEx...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `std`

```
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `struct`

```

export struct IndexFilterEvaluatorAllTrue : IndexFilterEvaluator {
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## T

### `TableIndexMeta`

```
    LogicalType column_logical_type_ = LogicalType::kInvalid;
    std::shared_ptr<TableIndexMeta> new_secondary_index_ = nullptr;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `TableInfo`

```
    std::vector<const FilterFulltextExpression *> src_filter_fulltext_expressions_;
    const TableInfo *table_info_ = nullptr;
    EarlyTermAlgo earl...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `Type`

```
export struct IndexFilterEvaluatorAllTrue : IndexFilterEvaluator {
    IndexFilterEvaluatorAllTrue() : IndexFilterEvaluator(Type::kAllTrue) {}
    Bit...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `table_index_meta`

```
import :parse_fulltext_options;
import :table_index_meta;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `table_info`

```
    std::vector<const FilterFulltextExpression *> src_filter_fulltext_expressions_;
    const TableInfo *table_info_ = nullptr;
    EarlyTermAlgo earl...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `table_info_`

```
    std::vector<const FilterFulltextExpression *> src_filter_fulltext_expressions_;
    const TableInfo *table_info_ = nullptr;
    EarlyTermAlgo earl...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `u32`

```
    MinimumShouldMatchOption minimum_should_match_option_;
    u32 minimum_should_match_ = 0;
    RankFeaturesOption rank_features_option_;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `unique_ptr`

```
    virtual void Merge(IndexFilterEvaluatorSecondary &other, Type op) = 0;
    static std::unique_ptr<IndexFilterEvaluatorSecondary> Make(const BaseEx...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `using`

```
protected:
    using IndexFilterEvaluator::IndexFilterEvaluator;
};
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## V

### `Value`

```
                                                               FilterCompareType compare_type,
                                                       ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `val`

```

export module infinity_core:index_filter_evaluators;

```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `value`

```
import :column_index_reader;
import :value;
import :doc_iterator;
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `vector`

```
export struct IndexFilterEvaluatorSecondary : IndexFilterEvaluator {
    std::vector<const BaseExpression *> src_filter_secondary_index_expressions_;
...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `virtual`

```
    ColumnID column_id() const { return column_id_; }
    virtual bool IsValid() const = 0;
    virtual void Merge(IndexFilterEvaluatorSecondary &othe...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `void`

```
    virtual bool IsValid() const = 0;
    virtual void Merge(IndexFilterEvaluatorSecondary &other, Type op) = 0;
    static std::unique_ptr<IndexFilte...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_evaluators_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
