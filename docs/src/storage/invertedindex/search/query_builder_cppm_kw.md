# Keywords Index: query_builder.cppm

**Source:** `src/storage/invertedindex/search/query_builder.cppm`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `BM25Params`

```
    const FulltextSimilarity ft_similarity_{};
    const BM25Params bm25_params_{};
    const MinimumShouldMatchOption minimum_should_match_option_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `base_table_ref`

```
import :default_values;
import :base_table_ref;
import :parse_fulltext_options;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `bm25_params`

```
    const FulltextSimilarity ft_similarity_{};
    const BM25Params bm25_params_{};
    const MinimumShouldMatchOption minimum_should_match_option_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `bm25_params_`

```
    const FulltextSimilarity ft_similarity_{};
    const BM25Params bm25_params_{};
    const MinimumShouldMatchOption minimum_should_match_option_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `CreateSearch`

```

    std::unique_ptr<DocIterator> CreateSearch(FullTextQueryContext &context);

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `class`

```

export class QueryBuilder {
public:
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `column_index_reader`

```
import :doc_iterator;
import :column_index_reader;
import :meta_info;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `const`

```
    std::unique_ptr<QueryNode> optimized_query_tree_{};
    const FulltextSimilarity ft_similarity_{};
    const BM25Params bm25_params_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `context`

```

    std::unique_ptr<DocIterator> CreateSearch(FullTextQueryContext &context);

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_cppm_docs.md)


## D

### `DocIterator`

```

    std::unique_ptr<DocIterator> CreateSearch(FullTextQueryContext &context);

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `default_values`

```
import :meta_info;
import :default_values;
import :base_table_ref;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `doc_iterator`

```

import :doc_iterator;
import :column_index_reader;
```

[↑ Back to docs](query_builder_cppm_docs.md)


## E

### `EarlyTermAlgo`

```
    u32 topn_ = 0;
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `early_term_algo_`

```
    u32 topn_ = 0;
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `explicit`

```
public:
    explicit QueryBuilder(std::shared_ptr<TableInfo> table_info) : table_info_(std::move(table_info)) {};

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `export`

```

export module infinity_core:query_builder;

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_cppm_docs.md)


## F

### `FullTextQueryContext`

```

export struct FullTextQueryContext {
    std::unique_ptr<QueryNode> query_tree_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `FulltextSimilarity`

```
    std::unique_ptr<QueryNode> optimized_query_tree_{};
    const FulltextSimilarity ft_similarity_{};
    const BM25Params bm25_params_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `ft_similarity`

```
    std::unique_ptr<QueryNode> optimized_query_tree_{};
    const FulltextSimilarity ft_similarity_{};
    const BM25Params bm25_params_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `ft_similarity_`

```
    std::unique_ptr<QueryNode> optimized_query_tree_{};
    const FulltextSimilarity ft_similarity_{};
    const BM25Params bm25_params_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)


## G

### `GetColumn2Analyzer`

```

    std::map<std::string, std::map<std::string, std::string>> GetColumn2Analyzer() const { return index_reader_->GetColumn2Analyzer(); }

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `IndexReader`

```

    void Init(std::shared_ptr<IndexReader> index_reader);

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `Init`

```

    void Init(std::shared_ptr<IndexReader> index_reader);

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `import`

```

import :doc_iterator;
import :column_index_reader;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `index_reader`

```
import :doc_iterator;
import :column_index_reader;
import :meta_info;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `index_reader_`

```

    std::map<std::string, std::map<std::string, std::string>> GetColumn2Analyzer() const { return index_reader_->GetColumn2Analyzer(); }

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `infinity`

```

export module infinity_core:query_builder;

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:query_builder;

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](query_builder_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_builder_cppm_docs.md)


## M

### `MinimumShouldMatchOption`

```
    const BM25Params bm25_params_{};
    const MinimumShouldMatchOption minimum_should_match_option_{};
    const RankFeaturesOption rank_features_opt...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `map`

```

    std::map<std::string, std::map<std::string, std::string>> GetColumn2Analyzer() const { return index_reader_->GetColumn2Analyzer(); }

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `meta_info`

```
import :column_index_reader;
import :meta_info;
import :default_values;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `minimum_should_match_`

```
    const BM25Params bm25_params_{};
    const MinimumShouldMatchOption minimum_should_match_option_{};
    const RankFeaturesOption rank_features_opt...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `minimum_should_match_option`

```
    const BM25Params bm25_params_{};
    const MinimumShouldMatchOption minimum_should_match_option_{};
    const RankFeaturesOption rank_features_opt...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `minimum_should_match_option_`

```
    const BM25Params bm25_params_{};
    const MinimumShouldMatchOption minimum_should_match_option_{};
    const RankFeaturesOption rank_features_opt...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `module`

```

export module infinity_core:query_builder;

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `move`

```
public:
    explicit QueryBuilder(std::shared_ptr<TableInfo> table_info) : table_info_(std::move(table_info)) {};

```

[↑ Back to docs](query_builder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `nullptr`

```
private:
    std::shared_ptr<TableInfo> table_info_{nullptr};
    std::shared_ptr<IndexReader> index_reader_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `optimized_query_tree_`

```
    std::unique_ptr<QueryNode> query_tree_{};
    std::unique_ptr<QueryNode> optimized_query_tree_{};
    const FulltextSimilarity ft_similarity_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_cppm_docs.md)


## P

### `parse_fulltext_options`

```
import :base_table_ref;
import :parse_fulltext_options;
import :query_node;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<TableInfo> table_info_{nullptr};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `public`

```
export class QueryBuilder {
public:
    explicit QueryBuilder(std::shared_ptr<TableInfo> table_info) : table_info_(std::move(table_info)) {};
```

[↑ Back to docs](query_builder_cppm_docs.md)


## Q

### `QueryBuilder`

```

export class QueryBuilder {
public:
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `QueryNode`

```
export struct FullTextQueryContext {
    std::unique_ptr<QueryNode> query_tree_{};
    std::unique_ptr<QueryNode> optimized_query_tree_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `query_builder`

```

export module infinity_core:query_builder;

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `query_node`

```
import :parse_fulltext_options;
import :query_node;

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `query_tree_`

```
export struct FullTextQueryContext {
    std::unique_ptr<QueryNode> query_tree_{};
    std::unique_ptr<QueryNode> optimized_query_tree_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)


## R

### `RankFeaturesOption`

```
    const MinimumShouldMatchOption minimum_should_match_option_{};
    const RankFeaturesOption rank_features_option_{};
    u32 minimum_should_match_...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `rank_features_option`

```
    const MinimumShouldMatchOption minimum_should_match_option_{};
    const RankFeaturesOption rank_features_option_{};
    u32 minimum_should_match_...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `rank_features_option_`

```
    const MinimumShouldMatchOption minimum_should_match_option_{};
    const RankFeaturesOption rank_features_option_{};
    u32 minimum_should_match_...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `return`

```

    std::map<std::string, std::map<std::string, std::string>> GetColumn2Analyzer() const { return index_reader_->GetColumn2Analyzer(); }

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit QueryBuilder(std::shared_ptr<TableInfo> table_info) : table_info_(std::move(table_info)) {};

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `std`

```
export struct FullTextQueryContext {
    std::unique_ptr<QueryNode> query_tree_{};
    std::unique_ptr<QueryNode> optimized_query_tree_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `string`

```

    std::map<std::string, std::map<std::string, std::string>> GetColumn2Analyzer() const { return index_reader_->GetColumn2Analyzer(); }

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `struct`

```

export struct FullTextQueryContext {
    std::unique_ptr<QueryNode> query_tree_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)


## T

### `TableInfo`

```
public:
    explicit QueryBuilder(std::shared_ptr<TableInfo> table_info) : table_info_(std::move(table_info)) {};

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `table_info`

```
public:
    explicit QueryBuilder(std::shared_ptr<TableInfo> table_info) : table_info_(std::move(table_info)) {};

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `table_info_`

```
public:
    explicit QueryBuilder(std::shared_ptr<TableInfo> table_info) : table_info_(std::move(table_info)) {};

```

[↑ Back to docs](query_builder_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `topn`

```
    u32 minimum_should_match_ = 0;
    u32 topn_ = 0;
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `topn_`

```
    u32 minimum_should_match_ = 0;
    u32 topn_ = 0;
    EarlyTermAlgo early_term_algo_ = EarlyTermAlgo::kNaive;
```

[↑ Back to docs](query_builder_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `u32`

```
    const RankFeaturesOption rank_features_option_{};
    u32 minimum_should_match_ = 0;
    u32 topn_ = 0;
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `unique_ptr`

```
export struct FullTextQueryContext {
    std::unique_ptr<QueryNode> query_tree_{};
    std::unique_ptr<QueryNode> optimized_query_tree_{};
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `void`

```

    void Init(std::shared_ptr<IndexReader> index_reader);

```

[↑ Back to docs](query_builder_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_builder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
