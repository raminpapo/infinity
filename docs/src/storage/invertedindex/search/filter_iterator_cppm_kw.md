# Keywords Index: filter_iterator.cppm

**Source:** `src/storage/invertedindex/search/filter_iterator.cppm`
**Total Keywords:** 171

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `auto`

```
    void FilterOptimizeQueryTree() override {
        auto new_query_tree = GetOptimizedQueryTree(std::move(query_tree_));
        query_tree_ = std::...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `BM25Params`

```
namespace infinity {
// struct BM25Params;
// enum class FulltextSimilarity;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `BaseExpression`

```
    const std::map<SegmentID, Bitmask> *filter_result_ptr_ = &common_query_filter_->filter_result_;
    const BaseExpression *filter_expression = comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `Bitmask`

```
    const size_t filter_result_count_ = common_query_filter_->filter_result_count_;
    const std::map<SegmentID, Bitmask> *filter_result_ptr_ = &comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `base_expression`

```
import :common_query_filter;
import :base_expression;
import :roaring_bitmap;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `bm25_params`

```
        FulltextSimilarity ft_similarity;
        const BM25Params &bm25_params;
        u32 minimum_should_match;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `bool`

```

    bool Next(RowID doc_id) override {
        while (true) {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `CommonQueryFilter`

```
public:
    explicit FilterIterator(CommonQueryFilter *common_query_filter, std::unique_ptr<DocIterator> &&query_iterator)
        : common_query_filt...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `CreateSearch`

```

    struct CreateSearchParams {
        const TableInfo *table_info;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `CreateSearchParams`

```

    struct CreateSearchParams {
        const TableInfo *table_info;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `check`

```
            doc_id = query_iterator_->DocID();
            // check filter
            if (common_query_filter_ == nullptr || common_query_filter_->Pa...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `class`

```
// struct BM25Params;
// enum class FulltextSimilarity;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `column_index_reader`

```
import :roaring_bitmap;
import :column_index_reader;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `columns`

```

    void GetQueryColumnsTerms(std::vector<std::string> &columns, std::vector<std::string> &terms) const override {}
};
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `common_query_filter`

```
import :index_defines;
import :common_query_filter;
import :base_expression;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `common_query_filter_`

```
    explicit FilterIterator(CommonQueryFilter *common_query_filter, std::unique_ptr<DocIterator> &&query_iterator)
        : common_query_filter_(comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `const`

```
    struct CreateSearchParams {
        const TableInfo *table_info;
        const IndexReader *index_reader;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `copy_value`

```
        [[nodiscard]] CreateSearchParams RemoveMSM() const {
            CreateSearchParams copy_value = *this;
            copy_value.minimum_should_...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## D

### `DocID`

```
            }
            doc_id = query_iterator_->DocID();
            // check filter
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `DocIterator`

```

export class FilterIterator final : public DocIterator {

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kFilterIterator; }
    std::string Name() const override { return "FilterItera...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `doc_id`

```

    bool Next(RowID doc_id) override {
        while (true) {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `doc_id_`

```
            if (!(query_iterator_->Next(doc_id))) {
                doc_id_ = INVALID_ROWID;
                return false;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `doc_iterator`

```

import :doc_iterator;
import :query_node;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## E

### `EarlyTermAlgo`

```
        const IndexReader *index_reader;
        EarlyTermAlgo early_term_algo;
        FulltextSimilarity ft_similarity;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `early_term_algo`

```
        const IndexReader *index_reader;
        EarlyTermAlgo early_term_algo;
        FulltextSimilarity ft_similarity;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `enum`

```
// struct BM25Params;
// enum class FulltextSimilarity;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `explicit`

```
public:
    explicit FilterIterator(CommonQueryFilter *common_query_filter, std::unique_ptr<DocIterator> &&query_iterator)
        : common_query_filt...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:filter_iterator;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## F

### `FILTER`

```

// use QueryNodeType::FILTER
export struct FilterQueryNode final : public QueryNode {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `FilterIterator`

```

export class FilterIterator final : public DocIterator {

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `FilterOptimizeQueryTree`

```

    void FilterOptimizeQueryTree() override {
        auto new_query_tree = GetOptimizedQueryTree(std::move(query_tree_));
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `FilterQueryNode`

```
// use QueryNodeType::FILTER
export struct FilterQueryNode final : public QueryNode {
    // search iterator
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `FulltextSimilarity`

```
// struct BM25Params;
// enum class FulltextSimilarity;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `factor`

```

    void PushDownWeight(const float factor) override { MultiplyWeight(factor); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `false`

```
                doc_id_ = INVALID_ROWID;
                return false;
            }
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `filter`

```

export module infinity_core:filter_iterator;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `filter_expression`

```
    const std::map<SegmentID, Bitmask> *filter_result_ptr_ = &common_query_filter_->filter_result_;
    const BaseExpression *filter_expression = comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `filter_iterator`

```

export module infinity_core:filter_iterator;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `filter_result_`

```
    CommonQueryFilter *common_query_filter_{};
    const size_t filter_result_count_ = common_query_filter_->filter_result_count_;
    const std::map<...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `filter_result_count_`

```
    CommonQueryFilter *common_query_filter_{};
    const size_t filter_result_count_ = common_query_filter_->filter_result_count_;
    const std::map<...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `filter_result_ptr_`

```
    const size_t filter_result_count_ = common_query_filter_->filter_result_count_;
    const std::map<SegmentID, Bitmask> *filter_result_ptr_ = &comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `final`

```

export class FilterIterator final : public DocIterator {

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `float`

```

    float Score() override { return query_iterator_->Score(); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `ft_similarity`

```
        EarlyTermAlgo early_term_algo;
        FulltextSimilarity ft_similarity;
        const BM25Params &bm25_params;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## G

### `GetOptimizedQueryTree`

```
    void FilterOptimizeQueryTree() override {
        auto new_query_tree = GetOptimizedQueryTree(std::move(query_tree_));
        query_tree_ = std::...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `GetQueryColumnsTerms`

```

    void GetQueryColumnsTerms(std::vector<std::string> &columns, std::vector<std::string> &terms) const override {}
};
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kFilterIterator; }
    std::string Name() const override { return "FilterItera...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `get`

```
    const std::map<SegmentID, Bitmask> *filter_result_ptr_ = &common_query_filter_->filter_result_;
    const BaseExpression *filter_expression = comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
            if (!(query_iterator_->Next(doc_id))) {
                doc_id_ = INVALID_ROWID;
                return false;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `IndexReader`

```
        const TableInfo *table_info;
        const IndexReader *index_reader;
        EarlyTermAlgo early_term_algo;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `import`

```

import :doc_iterator;
import :query_node;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `index_defines`

```
import :query_node;
import :index_defines;
import :common_query_filter;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `index_names_`

```
        u32 topn;
        const std::vector<std::string> &index_names_;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `index_reader`

```
import :roaring_bitmap;
import :column_index_reader;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:filter_iterator;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:filter_iterator;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `info`

```
    struct CreateSearchParams {
        const TableInfo *table_info;
        const IndexReader *index_reader;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `is_final`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `is_top_level`

```

    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams params, bool is_top_level) const override;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `iterator`

```

export module infinity_core:filter_iterator;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `LeafCount`

```

    u32 LeafCount() const override { return query_tree_->LeafCount(); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## M

### `MatchCount`

```
    // for minimum_should_match parameter
    u32 MatchCount() const override { return query_iterator_->MatchCount(); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `MultiplyWeight`

```

    void PushDownWeight(const float factor) override { MultiplyWeight(factor); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `map`

```
import :base_expression;
import :roaring_bitmap;
import :column_index_reader;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `minimum_should_match`

```
        const BM25Params &bm25_params;
        u32 minimum_should_match;
        u32 topn;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:filter_iterator;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `move`

```

        [[nodiscard]] CreateSearchParams RemoveMSM() const {
            CreateSearchParams copy_value = *this;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## N

### `Name`

```
    DocIteratorType GetType() const override { return DocIteratorType::kFilterIterator; }
    std::string Name() const override { return "FilterIterat...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `Next`

```

    bool Next(RowID doc_id) override {
        while (true) {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {
// struct BM25Params;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `new_query_tree`

```
    void FilterOptimizeQueryTree() override {
        auto new_query_tree = GetOptimizedQueryTree(std::move(query_tree_));
        query_tree_ = std::...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `nodiscard`

```

        [[nodiscard]] CreateSearchParams RemoveMSM() const {
            CreateSearchParams copy_value = *this;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `nullptr`

```
            // check filter
            if (common_query_filter_ == nullptr || common_query_filter_->PassFilter(doc_id)) {
                doc_id_ = d...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `original_filter_`

```
    const std::map<SegmentID, Bitmask> *filter_result_ptr_ = &common_query_filter_->filter_result_;
    const BaseExpression *filter_expression = comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `ostream`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `override`

```

    DocIteratorType GetType() const override { return DocIteratorType::kFilterIterator; }
    std::string Name() const override { return "FilterItera...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## P

### `PassFilter`

```
            // check filter
            if (common_query_filter_ == nullptr || common_query_filter_->PassFilter(doc_id)) {
                doc_id_ = d...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `PrintTree`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `PushDownWeight`

```

    void PushDownWeight(const float factor) override { MultiplyWeight(factor); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `parameter`

```

    // for minimum_should_match parameter
    u32 MatchCount() const override { return query_iterator_->MatchCount(); }
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `params`

```
        FulltextSimilarity ft_similarity;
        const BM25Params &bm25_params;
        u32 minimum_should_match;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `prefix`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `private`

```

private:
    CommonQueryFilter *common_query_filter_{};
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `public`

```

export class FilterIterator final : public DocIterator {

```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## Q

### `QueryNode`

```

// use QueryNodeType::FILTER
export struct FilterQueryNode final : public QueryNode {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `QueryNodeType`

```

// use QueryNodeType::FILTER
export struct FilterQueryNode final : public QueryNode {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `query_iterator`

```
public:
    explicit FilterIterator(CommonQueryFilter *common_query_filter, std::unique_ptr<DocIterator> &&query_iterator)
        : common_query_filt...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `query_iterator_`

```
    explicit FilterIterator(CommonQueryFilter *common_query_filter, std::unique_ptr<DocIterator> &&query_iterator)
        : common_query_filter_(comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `query_node`

```
import :doc_iterator;
import :query_node;
import :index_defines;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `query_tree`

```
    // search iterator
    std::unique_ptr<QueryNode> query_tree_{};
    // filter info
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `query_tree_`

```
    // search iterator
    std::unique_ptr<QueryNode> query_tree_{};
    // filter info
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## R

### `RemoveMSM`

```

        [[nodiscard]] CreateSearchParams RemoveMSM() const {
            CreateSearchParams copy_value = *this;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `RowID`

```

    bool Next(RowID doc_id) override {
        while (true) {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `return`

```
            copy_value.minimum_should_match = 0;
            return copy_value;
        }
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `roaring_bitmap`

```
import :base_expression;
import :roaring_bitmap;
import :column_index_reader;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## S

### `Score`

```

    float Score() override { return query_iterator_->Score(); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `SegmentID`

```
    const size_t filter_result_count_ = common_query_filter_->filter_result_count_;
    const std::map<SegmentID, Bitmask> *filter_result_ptr_ = &comm...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `search`

```
export struct FilterQueryNode final : public QueryNode {
    // search iterator
    std::unique_ptr<QueryNode> query_tree_{};
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `size_t`

```
    CommonQueryFilter *common_query_filter_{};
    const size_t filter_result_count_ = common_query_filter_->filter_result_count_;
    const std::map<...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `std`

```
        u32 topn;
        const std::vector<std::string> &index_names_;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `string`

```
        u32 topn;
        const std::vector<std::string> &index_names_;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `struct`

```
namespace infinity {
// struct BM25Params;
// enum class FulltextSimilarity;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## T

### `TableInfo`

```
    struct CreateSearchParams {
        const TableInfo *table_info;
        const IndexReader *index_reader;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `table_info`

```
    struct CreateSearchParams {
        const TableInfo *table_info;
        const IndexReader *index_reader;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `terms`

```

    void GetQueryColumnsTerms(std::vector<std::string> &columns, std::vector<std::string> &terms) const override {}
};
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(const float threshold) override { query_iterator_->UpdateScoreThreshold(threshold); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `topn`

```
        u32 minimum_should_match;
        u32 topn;
        const std::vector<std::string> &index_names_;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `true`

```
    bool Next(RowID doc_id) override {
        while (true) {
            if (!(query_iterator_->Next(doc_id))) {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(const float threshold) override { query_iterator_->UpdateScoreThreshold(threshold); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `u32`

```
        const BM25Params &bm25_params;
        u32 minimum_should_match;
        u32 topn;
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    explicit FilterIterator(CommonQueryFilter *common_query_filter, std::unique_ptr<DocIterator> &&query_iterator)
        : common_query_filt...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `vector`

```
        u32 topn;
        const std::vector<std::string> &index_names_;

```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `void`

```

    void UpdateScoreThreshold(const float threshold) override { query_iterator_->UpdateScoreThreshold(threshold); }

```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `while`

```
    bool Next(RowID doc_id) override {
        while (true) {
            if (!(query_iterator_->Next(doc_id))) {
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](filter_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](filter_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
