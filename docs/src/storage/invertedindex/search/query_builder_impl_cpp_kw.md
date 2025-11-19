# Keywords Index: query_builder_impl.cpp

**Source:** `src/storage/invertedindex/search/query_builder_impl.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `Add`

```
            rank_feature_node->boost_ = rank_feature.boost_;
            rank_features_node->Add(std::move(rank_feature_node));
        }
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `auto`

```
        if (!context.minimum_should_match_option_.empty()) {
            const auto leaf_count = context.optimized_query_tree_->LeafCount();
         ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `base_table_ref`

```
import :query_node;
import :base_table_ref;
import :term_doc_iterator;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `bm25_params_`

```
                                    context.ft_similarity_,
                                    context.bm25_params_,
                                ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `boost_`

```
            rank_feature_node->column_ = rank_feature.field_;
            rank_feature_node->boost_ = rank_feature.boost_;
            rank_features_n...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `Create`

```

std::unique_ptr<DocIterator> QueryBuilder::CreateSearch(FullTextQueryContext &context) {
    // Optimize the query tree.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `CreateSearch`

```

std::unique_ptr<DocIterator> QueryBuilder::CreateSearch(FullTextQueryContext &context) {
    // Optimize the query tree.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `CreateSearchParams`

```
    // Create the iterator from the query tree.
    const CreateSearchParams params{table_info_.get(),
                                    index_reade...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `column_`

```
import :doc_iterator;
import :column_index_reader;
import :index_base;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `column_index_reader`

```
import :doc_iterator;
import :column_index_reader;
import :index_base;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `const`

```
        if (!context.minimum_should_match_option_.empty()) {
            const auto leaf_count = context.optimized_query_tree_->LeafCount();
         ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `context`

```

std::unique_ptr<DocIterator> QueryBuilder::CreateSearch(FullTextQueryContext &context) {
    // Optimize the query tree.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## D

### `DocIterator`

```

std::unique_ptr<DocIterator> QueryBuilder::CreateSearch(FullTextQueryContext &context) {
    // Optimize the query tree.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `doc_iterator`

```
import :query_builder;
import :doc_iterator;
import :column_index_reader;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## E

### `Empty`

```
        } else {
            oss << "Empty tree!\n";
        }
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `early_term_algo_`

```
                                    index_reader_.get(),
                                    context.early_term_algo_,
                               ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `else`

```
            result->PrintTree(oss);
        } else {
            oss << "Empty tree!\n";
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `empty`

```
        context.optimized_query_tree_ = QueryNode::GetOptimizedQueryTree(std::move(context.query_tree_));
        if (!context.minimum_should_match_op...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `endif`

```
    }
#endif
    return result;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## F

### `FullTextQueryContext`

```

std::unique_ptr<DocIterator> QueryBuilder::CreateSearch(FullTextQueryContext &context) {
    // Optimize the query tree.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `feature_`

```
        for (auto rank_feature : context.rank_features_option_) {
            auto rank_feature_node = std::make_unique<RankFeatureQueryNode>();
     ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `field_`

```
            rank_feature_node->term_ = rank_feature.feature_;
            rank_feature_node->column_ = rank_feature.field_;
            rank_feature_n...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `from`

```
    }
    // Create the iterator from the query tree.
    const CreateSearchParams params{table_info_.get(),
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `ft_similarity_`

```
                                    context.early_term_algo_,
                                    context.ft_similarity_,
                            ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## G

### `GetMinimumShouldMatchParameter`

```
            const auto leaf_count = context.optimized_query_tree_->LeafCount();
            context.minimum_should_match_ = GetMinimumShouldMatchParam...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `GetOptimizedQueryTree`

```
    if (!context.optimized_query_tree_) {
        context.optimized_query_tree_ = QueryNode::GetOptimizedQueryTree(std::move(context.query_tree_));
  ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `get`

```
    // Create the iterator from the query tree.
    const CreateSearchParams params{table_info_.get(),
                                    index_reade...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    auto result = context.optimized_query_tree_->CreateSearch(params);
#ifdef INFINITY_DEBUG
    {
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `IndexReader`

```

void QueryBuilder::Init(std::shared_ptr<IndexReader> index_reader) { index_reader_ = std::move(index_reader); }

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `Init`

```

void QueryBuilder::Init(std::shared_ptr<IndexReader> index_reader) { index_reader_ = std::move(index_reader); }

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `ifdef`

```
    auto result = context.optimized_query_tree_->CreateSearch(params);
#ifdef INFINITY_DEBUG
    {
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `import`

```

import :query_builder;
import :doc_iterator;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `index_base`

```
import :column_index_reader;
import :index_base;
import :infinity_exception;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `index_reader`

```
import :doc_iterator;
import :column_index_reader;
import :index_base;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `index_reader_`

```

void QueryBuilder::Init(std::shared_ptr<IndexReader> index_reader) { index_reader_ = std::move(index_reader); }

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:query_builder.impl;

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:query_builder.impl;

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `infinity_exception`

```
import :index_base;
import :infinity_exception;
import :query_node;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `iterator`

```
import :query_builder;
import :doc_iterator;
import :column_index_reader;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        }
        LOG_DEBUG(std::move(oss).str());
    }
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `LeafCount`

```
        if (!context.minimum_should_match_option_.empty()) {
            const auto leaf_count = context.optimized_query_tree_->LeafCount();
         ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `leaf_count`

```
        if (!context.minimum_should_match_option_.empty()) {
            const auto leaf_count = context.optimized_query_tree_->LeafCount();
         ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `logger`

```
import :term_doc_iterator;
import :logger;
import :parse_fulltext_options;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## M

### `make_unique`

```
    if (!context.rank_features_option_.empty()) {
        auto rank_features_node = std::make_unique<RankFeaturesQueryNode>();
        for (auto rank_...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `minimum_should_match_`

```
        context.optimized_query_tree_ = QueryNode::GetOptimizedQueryTree(std::move(context.query_tree_));
        if (!context.minimum_should_match_op...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `minimum_should_match_option_`

```
        context.optimized_query_tree_ = QueryNode::GetOptimizedQueryTree(std::move(context.query_tree_));
        if (!context.minimum_should_match_op...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `module`

```

module infinity_core:query_builder.impl;

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `move`

```

void QueryBuilder::Init(std::shared_ptr<IndexReader> index_reader) { index_reader_ = std::move(index_reader); }

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## O

### `Optimize`

```
std::unique_ptr<DocIterator> QueryBuilder::CreateSearch(FullTextQueryContext &context) {
    // Optimize the query tree.
    if (!context.optimized_qu...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `OrQueryNode`

```
        }
        auto query_tree = std::make_unique<OrQueryNode>();
        query_tree->Add(std::move(context.optimized_query_tree_));
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `optimized_query_tree_`

```
    // Optimize the query tree.
    if (!context.optimized_query_tree_) {
        context.optimized_query_tree_ = QueryNode::GetOptimizedQueryTree(std...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `oss`

```
    {
        std::ostringstream oss;
        oss << "DocIterator:\n";
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `ostringstream`

```
    {
        std::ostringstream oss;
        oss << "DocIterator:\n";
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## P

### `PrintTree`

```
        if (result) {
            result->PrintTree(oss);
        } else {
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `params`

```
    // Create the iterator from the query tree.
    const CreateSearchParams params{table_info_.get(),
                                    index_reade...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `parse_fulltext_options`

```
import :logger;
import :parse_fulltext_options;
import :query_node;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## Q

### `QueryBuilder`

```

void QueryBuilder::Init(std::shared_ptr<IndexReader> index_reader) { index_reader_ = std::move(index_reader); }

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `QueryNode`

```
    if (!context.optimized_query_tree_) {
        context.optimized_query_tree_ = QueryNode::GetOptimizedQueryTree(std::move(context.query_tree_));
  ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `query`

```

module infinity_core:query_builder.impl;

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `query_builder`

```

module infinity_core:query_builder.impl;

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `query_node`

```
import :infinity_exception;
import :query_node;
import :base_table_ref;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `query_tree`

```
    // Optimize the query tree.
    if (!context.optimized_query_tree_) {
        context.optimized_query_tree_ = QueryNode::GetOptimizedQueryTree(std...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `query_tree_`

```
    // Optimize the query tree.
    if (!context.optimized_query_tree_) {
        context.optimized_query_tree_ = QueryNode::GetOptimizedQueryTree(std...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## R

### `RankFeatureQueryNode`

```
        for (auto rank_feature : context.rank_features_option_) {
            auto rank_feature_node = std::make_unique<RankFeatureQueryNode>();
     ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `RankFeaturesQueryNode`

```
    if (!context.rank_features_option_.empty()) {
        auto rank_features_node = std::make_unique<RankFeaturesQueryNode>();
        for (auto rank_...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `rank_feature`

```
                                    context.topn_};
    if (!context.rank_features_option_.empty()) {
        auto rank_features_node = std::make_uniq...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `rank_feature_node`

```
        for (auto rank_feature : context.rank_features_option_) {
            auto rank_feature_node = std::make_unique<RankFeatureQueryNode>();
     ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `rank_features_node`

```
    if (!context.rank_features_option_.empty()) {
        auto rank_features_node = std::make_unique<RankFeaturesQueryNode>();
        for (auto rank_...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `rank_features_option_`

```
                                    context.topn_};
    if (!context.rank_features_option_.empty()) {
        auto rank_features_node = std::make_uniq...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `result`

```
    }
    auto result = context.optimized_query_tree_->CreateSearch(params);
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `return`

```
#endif
    return result;
}
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `shared_ptr`

```

void QueryBuilder::Init(std::shared_ptr<IndexReader> index_reader) { index_reader_ = std::move(index_reader); }

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## T

### `table_info_`

```
    // Create the iterator from the query tree.
    const CreateSearchParams params{table_info_.get(),
                                    index_reade...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `term_`

```
import :base_table_ref;
import :term_doc_iterator;
import :logger;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `term_doc_iterator`

```
import :base_table_ref;
import :term_doc_iterator;
import :logger;
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `topn_`

```
                                    context.minimum_should_match_,
                                    context.topn_};
    if (!context.rank_features_...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `tree`

```
std::unique_ptr<DocIterator> QueryBuilder::CreateSearch(FullTextQueryContext &context) {
    // Optimize the query tree.
    if (!context.optimized_qu...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<DocIterator> QueryBuilder::CreateSearch(FullTextQueryContext &context) {
    // Optimize the query tree.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `void`

```

void QueryBuilder::Init(std::shared_ptr<IndexReader> index_reader) { index_reader_ = std::move(index_reader); }

```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
