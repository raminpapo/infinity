# Keywords Index: query_builder_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/search/query_builder_ut.cpp`
**Total Keywords:** 246

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `ASSERT_EQ`

```
    ASSERT_NE(and_iter, nullptr);
    ASSERT_EQ(and_iter->GetChildren().size(), u32(5));
    // check result
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `ASSERT_NE`

```
    auto and_iter = dynamic_cast<AndIterator *>(result_iter.get());
    ASSERT_NE(and_iter, nullptr);
    ASSERT_EQ(and_iter->GetChildren().size(), u3...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `Add`

```
            std::set_intersection(vec_A.begin(), vec_A.end(), vec_B.begin(), vec_B.end(), std::back_inserter(vec_AB_and));
            and_AB->Add(std...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `AndIterator`

```
    // A and B and C and D and E
    auto and_iter = dynamic_cast<AndIterator *>(result_iter.get());
    ASSERT_NE(and_iter, nullptr);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `AndNotIterator`

```
    // child: 1. (A or B or C), 2. D, 3. E
    auto and_not_iter = dynamic_cast<AndNotIterator *>(result_iter.get());
    ASSERT_NE(and_not_iter, null...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `AndQueryNode`

```
    // prepare query node
    auto and_root = std::make_unique<AndQueryNode>();
    std::vector<RowID> expect_result;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `after`

```
    oss.str("");
    oss << "DocIterator tree after optimization:" << std::endl;
    result_iter->PrintTree(oss);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `and_iter`

```
import :doc_iterator;
import :and_iterator;
import :or_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `and_iterator`

```
import :doc_iterator;
import :and_iterator;
import :or_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `and_not_iter`

```
import :or_iterator;
import :and_not_iterator;
import :column_index_reader;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `and_not_iterator`

```
import :or_iterator;
import :and_not_iterator;
import :column_index_reader;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `and_not_root`

```
    // prepare query node
    auto and_not_root = std::make_unique<AndQueryNode>();
    std::vector<RowID> expect_result;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `and_root`

```
    // prepare query node
    auto and_root = std::make_unique<AndQueryNode>();
    std::vector<RowID> expect_result;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `apply`

```
    LOG_INFO(oss.str());
    // apply query builder
    FullTextQueryContext context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `auto`

```

auto get_random_doc_ids = [](std::mt19937 &rng, u32 param_len) -> std::vector<RowID> {
    // generate random doc ids
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `BM25Params`

```
    // apply query builder
    FullTextQueryContext context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{},...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `BaseTest`

```

class QueryBuilderTest : public BaseTest {};

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `back_inserter`

```
            auto vec_B = get_random_doc_ids(rng, TestAndVecN);
            std::set_intersection(vec_A.begin(), vec_A.end(), vec_B.begin(), vec_B.end(...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `been`

```
    ASSERT_EQ(and_not_iter->GetChildren().size(), u32(3));
    // check if child "or" has been flattened to (A or B or C)
    auto &child_or = and_not...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `begin`

```
    // sort and unique
    std::sort(doc_ids.begin(), doc_ids.end());
    doc_ids.erase(std::unique(doc_ids.begin(), doc_ids.end()), doc_ids.end());
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `body`

```
            std::set_intersection(vec_A.begin(), vec_A.end(), vec_B.begin(), vec_B.end(), std::back_inserter(vec_AB_and));
            and_AB->Add(std...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `bool`

```

    bool Next(RowID doc_id) override {
        while (idx_ < doc_ids_.size() and doc_ids_[idx_] < doc_id) {
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `break`

```
        if (!ok1 || !ok2)
            break;
    }
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `builder`

```

module infinity_core:ut.query_builder;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `CreateSearch`

```
    void PushDownWeight(float factor) final { MultiplyWeight(factor); }
    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams, bool) const ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `CreateSearchParams`

```
    void PushDownWeight(float factor) final { MultiplyWeight(factor); }
    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams, bool) const ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `char`

```
union FakeQueryBuilder {
    char empty_space[2 * sizeof(QueryBuilder)];
    QueryBuilder builder;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `check`

```

    // check iter tree
    // A and B and C and D and E
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `child`

```
        os << "MockVectorDocIterator (term: " << term_ << ", column: " << column_ << ")" << '\n';
        int print_child_num = std::min<int>(doc_ids_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `child_and`

```
    // check if child "and" has been flattened to (A and B and D)
    auto &child_and = and_not_iter->GetChildren()[0];
    auto child_and_iter = dyna...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `child_and_iter`

```
    auto &child_and = and_not_iter->GetChildren()[0];
    auto child_and_iter = dynamic_cast<AndIterator *>(child_and.get());
    ASSERT_NE(child_and_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `child_or`

```
    // check if child "or" has been flattened to (A or B or C)
    auto &child_or = and_not_iter->GetChildren()[0];
    auto child_or_iter = dynamic_c...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `child_or_iter`

```
    auto &child_or = and_not_iter->GetChildren()[0];
    auto child_or_iter = dynamic_cast<OrIterator *>(child_or.get());
    ASSERT_NE(child_or_iter,...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `class`

```

class MockVectorDocIterator : public DocIterator {
public:
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `column`

```
import :and_not_iterator;
import :column_index_reader;
import :query_builder;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `column_`

```
import :and_not_iterator;
import :column_index_reader;
import :query_builder;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `column_index_reader`

```
import :and_not_iterator;
import :column_index_reader;
import :query_builder;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `const`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `constexpr`

```

constexpr int DocIDMaxN = 100'000;
constexpr int TestAndVecN = 70'000;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `context`

```
import :search_driver;
import :infinity_context;
import third_party;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## D

### `DocID`

```

    u32 MatchCount() const override { return DocID() != INVALID_ROWID; }

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `DocIDMaxN`

```

constexpr int DocIDMaxN = 100'000;
constexpr int TestAndVecN = 70'000;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `DocIterator`

```

class MockVectorDocIterator : public DocIterator {
public:
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kTermDocIterator; }
    std::string Name() const override { return "MockVector...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `default`

```
import :index_defines;
import :default_values;
import :doc_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `default_values`

```
import :index_defines;
import :default_values;
import :doc_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `doc`

```
import :default_values;
import :doc_iterator;
import :and_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `doc_id`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `doc_id_`

```
        if (idx_ < doc_ids_.size()) {
            doc_id_ = doc_ids_[idx_];
            return true;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `doc_ids`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `doc_ids_`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `doc_iterator`

```
import :default_values;
import :doc_iterator;
import :and_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `dynamic_cast`

```
    // A and B and C and D and E
    auto and_iter = dynamic_cast<AndIterator *>(result_iter.get());
    ASSERT_NE(and_iter, nullptr);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## E

### `EarlyTermAlgo`

```
    FullTextQueryContext context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);
    context.early_ter...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `early_term_algo_`

```
    FullTextQueryContext context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{}, 10);
    context.early_ter...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `empty_space`

```
union FakeQueryBuilder {
    char empty_space[2 * sizeof(QueryBuilder)];
    QueryBuilder builder;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `end`

```
    // sort and unique
    std::sort(doc_ids.begin(), doc_ids.end());
    doc_ids.erase(std::unique(doc_ids.begin(), doc_ids.end()), doc_ids.end());
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `endl`

```
    std::ostringstream oss;
    oss << "QueryNode tree:" << std::endl;
    static_cast<QueryNode *>(and_root.get())->PrintTree(oss);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `erase`

```
    std::sort(doc_ids.begin(), doc_ids.end());
    doc_ids.erase(std::unique(doc_ids.begin(), doc_ids.end()), doc_ids.end());
    return doc_ids;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `expect_iter_result`

```
    // check result
    std::unique_ptr<DocIterator> expect_iter_result = std::make_unique<MockVectorDocIterator>(std::move(expect_result), "", "");
 ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `expect_result`

```
    auto and_root = std::make_unique<AndQueryNode>();
    std::vector<RowID> expect_result;
    {
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## F

### `FakeQueryBuilder`

```

union FakeQueryBuilder {
    char empty_space[2 * sizeof(QueryBuilder)];
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `FullTextQueryContext`

```
    // apply query builder
    FullTextQueryContext context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{},...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `FulltextSimilarity`

```
    // apply query builder
    FullTextQueryContext context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{},...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `factor`

```

    void PushDownWeight(float factor) final { MultiplyWeight(factor); }
    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams, bool) const...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `fake_query_builder`

```
    context.query_tree_ = std::move(and_root);
    FakeQueryBuilder fake_query_builder;
    QueryBuilder &builder = fake_query_builder.builder;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `false`

```
        doc_id_ = INVALID_ROWID;
        return false;
    }
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `final`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final = true) const override {
        os << prefix;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `first`

```
        int print_child_num = std::min<int>(doc_ids_.size(), 5);
        os << " (first " << print_child_num << " doc_ids_: ";
        for (int i = 0;...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `flattened`

```
    ASSERT_EQ(and_not_iter->GetChildren().size(), u32(3));
    // check if child "or" has been flattened to (A or B or C)
    auto &child_or = and_not...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `float`

```

    float Score() override { return 0.1f; }

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## G

### `GetChildren`

```
    ASSERT_NE(and_iter, nullptr);
    ASSERT_EQ(and_iter->GetChildren().size(), u32(5));
    // check result
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kTermDocIterator; }
    std::string Name() const override { return "MockVector...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `gen_id`

```
    doc_ids.reserve(size);
    std::uniform_int_distribution<SegmentOffset> gen_id(0, DocIDMaxN);
    for (u32 i = 0; i < size; ++i) {
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `generate`

```
auto get_random_doc_ids = [](std::mt19937 &rng, u32 param_len) -> std::vector<RowID> {
    // generate random doc ids
    std::vector<RowID> doc_ids;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `get`

```

auto get_random_doc_ids = [](std::mt19937 &rng, u32 param_len) -> std::vector<RowID> {
    // generate random doc ids
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `get_random_doc_ids`

```

auto get_random_doc_ids = [](std::mt19937 &rng, u32 param_len) -> std::vector<RowID> {
    // generate random doc ids
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `global_resource_usage`

```
import internal_types;
import global_resource_usage;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## H

### `has`

```
    ASSERT_EQ(and_not_iter->GetChildren().size(), u32(3));
    // check if child "or" has been flattened to (A or B or C)
    auto &child_or = and_not...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## I

### `INVALID_ROWID`

```
        }
        doc_id_ = INVALID_ROWID;
        return false;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `ids`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `idx_`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `index_defines`

```

import :index_defines;
import :default_values;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.query_builder;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `infinity_context`

```
import :search_driver;
import :infinity_context;
import third_party;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.query_builder;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `int`

```

import internal_types;
import global_resource_usage;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `internal_types`

```

import internal_types;
import global_resource_usage;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `is_final`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final = true) const override {
        os << prefix;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `iter`

```
import :default_values;
import :doc_iterator;
import :and_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `LOG_INFO`

```
    static_cast<QueryNode *>(and_root.get())->PrintTree(oss);
    LOG_INFO(oss.str());
    // apply query builder
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :parse_fulltext_options;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override { return DocID() != INVALID_ROWID; }

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `MinimumShouldMatchOption`

```
    // apply query builder
    FullTextQueryContext context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{},...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `MockQueryNode`

```

struct MockQueryNode : public TermQueryNode {
    std::vector<RowID> doc_ids_;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `MockVectorDocIterator`

```

class MockVectorDocIterator : public DocIterator {
public:
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `MultiplyWeight`

```

    void PushDownWeight(float factor) final { MultiplyWeight(factor); }
    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams, bool) const...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `make_unique`

```
    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams, bool) const override {
        return std::make_unique<MockVectorDocIterator>(std::m...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `min`

```
        os << "MockVectorDocIterator (term: " << term_ << ", column: " << column_ << ")" << '\n';
        int print_child_num = std::min<int>(doc_ids_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `move`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `mt19937`

```

auto get_random_doc_ids = [](std::mt19937 &rng, u32 param_len) -> std::vector<RowID> {
    // generate random doc ids
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## N

### `Name`

```
    DocIteratorType GetType() const override { return DocIteratorType::kTermDocIterator; }
    std::string Name() const override { return "MockVectorD...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `Next`

```

    bool Next(RowID doc_id) override {
        while (idx_ < doc_ids_.size() and doc_ids_[idx_] < doc_id) {
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `NotQueryNode`

```
            and_not_ABC_D->Add(std::move(or_ABC));
            auto not_D = std::make_unique<NotQueryNode>();
            not_D->Add(std::make_unique<...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `node`

```
import :query_builder;
import :query_node;
import :search_driver;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `nullptr`

```
    auto and_iter = dynamic_cast<AndIterator *>(result_iter.get());
    ASSERT_NE(and_iter, nullptr);
    ASSERT_EQ(and_iter->GetChildren().size(), u3...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## O

### `OrIterator`

```
    // A or B or C or D or E
    auto or_iter = dynamic_cast<OrIterator *>(result_iter.get());
    ASSERT_NE(or_iter, nullptr);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `OrQueryNode`

```
    // prepare query node
    auto or_root = std::make_unique<OrQueryNode>();
    std::vector<RowID> expect_result;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `ok1`

```
    for (RowID doc_id = 0; doc_id < DocIDMaxN + 1'000; ++doc_id) {
        bool ok1 = result_iter->Next(doc_id);
        bool ok2 = expect_iter_result...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `ok2`

```
        bool ok1 = result_iter->Next(doc_id);
        bool ok2 = expect_iter_result->Next(doc_id);
        ASSERT_EQ(ok1, ok2);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `optimization`

```
    oss.str("");
    oss << "DocIterator tree after optimization:" << std::endl;
    result_iter->PrintTree(oss);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `or_iter`

```
import :and_iterator;
import :or_iterator;
import :and_not_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `or_iterator`

```
import :and_iterator;
import :or_iterator;
import :and_not_iterator;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `or_root`

```
    // prepare query node
    auto or_root = std::make_unique<OrQueryNode>();
    std::vector<RowID> expect_result;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `oss`

```
    }
    std::ostringstream oss;
    oss << "QueryNode tree:" << std::endl;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `ostream`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final = true) const override {
        os << prefix;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `ostringstream`

```
    }
    std::ostringstream oss;
    oss << "QueryNode tree:" << std::endl;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `override`

```
    }
    ~MockVectorDocIterator() override = default;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## P

### `PrintTree`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final = true) const override {
        os << prefix;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `PushDownWeight`

```

    void PushDownWeight(float factor) final { MultiplyWeight(factor); }
    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams, bool) const...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `param_len`

```

auto get_random_doc_ids = [](std::mt19937 &rng, u32 param_len) -> std::vector<RowID> {
    // generate random doc ids
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `parse_fulltext_options`

```
import :logger;
import :parse_fulltext_options;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `prefix`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final = true) const override {
        os << prefix;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `prepare`

```
TEST_F(QueryBuilderTest, test_and) {
    // prepare random seed
    std::random_device rd;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `print_child_num`

```
        os << "MockVectorDocIterator (term: " << term_ << ", column: " << column_ << ")" << '\n';
        int print_child_num = std::min<int>(doc_ids_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `public`

```

class MockVectorDocIterator : public DocIterator {
public:
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `push_back`

```
    for (u32 i = 0; i < size; ++i) {
        doc_ids.push_back(gen_id(rng));
    }
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## Q

### `QueryBuilder`

```

class QueryBuilderTest : public BaseTest {};

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `QueryBuilderTest`

```

class QueryBuilderTest : public BaseTest {};

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `QueryNode`

```

struct MockQueryNode : public TermQueryNode {
    std::vector<RowID> doc_ids_;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `query`

```

module infinity_core:ut.query_builder;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `query_builder`

```

module infinity_core:ut.query_builder;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `query_node`

```
import :query_builder;
import :query_node;
import :search_driver;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `query_tree_`

```
    context.early_term_algo_ = EarlyTermAlgo::kNaive;
    context.query_tree_ = std::move(and_root);
    FakeQueryBuilder fake_query_builder;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## R

### `RankFeaturesOption`

```
    // apply query builder
    FullTextQueryContext context(FulltextSimilarity::kBM25, BM25Params{}, MinimumShouldMatchOption{}, RankFeaturesOption{},...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `RowID`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `random`

```

auto get_random_doc_ids = [](std::mt19937 &rng, u32 param_len) -> std::vector<RowID> {
    // generate random doc ids
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `random_device`

```
    // prepare random seed
    std::random_device rd;
    std::mt19937 rng{rd()};
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `reserve`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `result`

```
    auto and_root = std::make_unique<AndQueryNode>();
    std::vector<RowID> expect_result;
    {
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `result_iter`

```
    QueryBuilder &builder = fake_query_builder.builder;
    std::unique_ptr<DocIterator> result_iter = builder.CreateSearch(context);

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `return`

```

    DocIteratorType GetType() const override { return DocIteratorType::kTermDocIterator; }
    std::string Name() const override { return "MockVector...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `rng`

```

auto get_random_doc_ids = [](std::mt19937 &rng, u32 param_len) -> std::vector<RowID> {
    // generate random doc ids
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## S

### `Score`

```

    float Score() override { return 0.1f; }

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `SegmentOffset`

```
    doc_ids.reserve(size);
    std::uniform_int_distribution<SegmentOffset> gen_id(0, DocIDMaxN);
    for (u32 i = 0; i < size; ++i) {
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `search_driver`

```
import :query_node;
import :search_driver;
import :infinity_context;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `seed`

```
TEST_F(QueryBuilderTest, test_and) {
    // prepare random seed
    std::random_device rd;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `set_difference`

```
            auto vec_D = get_random_doc_ids(rng, TestNotVecN);
            std::set_difference(vec_ABC_or.begin(), vec_ABC_or.end(), vec_D.begin(), ve...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `set_intersection`

```
            auto vec_B = get_random_doc_ids(rng, TestAndVecN);
            std::set_intersection(vec_A.begin(), vec_A.end(), vec_B.begin(), vec_B.end(...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `set_union`

```
            auto vec_B = get_random_doc_ids(rng, TestOrVecN);
            std::set_union(vec_A.begin(), vec_A.end(), vec_B.begin(), vec_B.end(), std::...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `size`

```
    bool Next(RowID doc_id) override {
        while (idx_ < doc_ids_.size() and doc_ids_[idx_] < doc_id) {
            ++idx_;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `sizeof`

```
union FakeQueryBuilder {
    char empty_space[2 * sizeof(QueryBuilder)];
    QueryBuilder builder;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `sort`

```
    }
    // sort and unique
    std::sort(doc_ids.begin(), doc_ids.end());
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `static_cast`

```
    oss << "QueryNode tree:" << std::endl;
    static_cast<QueryNode *>(and_root.get())->PrintTree(oss);
    LOG_INFO(oss.str());
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `std`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `str`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `string`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `struct`

```

struct MockQueryNode : public TermQueryNode {
    std::vector<RowID> doc_ids_;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(QueryBuilderTest, test_and) {
    // prepare random seed
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `TermQueryNode`

```

struct MockQueryNode : public TermQueryNode {
    std::vector<RowID> doc_ids_;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `TestAndVecN`

```
constexpr int DocIDMaxN = 100'000;
constexpr int TestAndVecN = 70'000;
constexpr int TestOrVecN = 10'000;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `TestNotVecN`

```
constexpr int TestOrVecN = 10'000;
constexpr int TestNotVecN = 5'000;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `TestOrVecN`

```
constexpr int TestAndVecN = 70'000;
constexpr int TestOrVecN = 10'000;
constexpr int TestNotVecN = 5'000;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `ToUint64`

```
        for (int i = 0; i < print_child_num; ++i) {
            os << doc_ids_[i].ToUint64();
            if (i != print_child_num - 1) {
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `term`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `term_`

```
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_(0) {
  ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `test_and`

```

TEST_F(QueryBuilderTest, test_and) {
    // prepare random seed
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `test_and_not`

```

TEST_F(QueryBuilderTest, test_and_not) {
    // prepare random seed
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `test_and_not2`

```

TEST_F(QueryBuilderTest, test_and_not2) {
    // prepare random seed
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `test_or`

```

TEST_F(QueryBuilderTest, test_or) {
    // prepare random seed
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `third_party`

```
import :infinity_context;
import third_party;
import :logger;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(float threshold) override {}

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `tree`

```
    std::ostringstream oss;
    oss << "QueryNode tree:" << std::endl;
    static_cast<QueryNode *>(and_root.get())->PrintTree(oss);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `true`

```
            doc_id_ = doc_ids_[idx_];
            return true;
        }
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(float threshold) override {}

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `u32`

```

    u32 MatchCount() const override { return DocID() != INVALID_ROWID; }

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `uniform_int_distribution`

```
    // random size
    u32 size = std::uniform_int_distribution<u32>(0, param_len)(rng);
    doc_ids.reserve(size);
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `union`

```

union FakeQueryBuilder {
    char empty_space[2 * sizeof(QueryBuilder)];
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `unique`

```
    void PushDownWeight(float factor) final { MultiplyWeight(factor); }
    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams, bool) const ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `unique_ptr`

```
    void PushDownWeight(float factor) final { MultiplyWeight(factor); }
    std::unique_ptr<DocIterator> CreateSearch(CreateSearchParams, bool) const ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `vector`

```
public:
    MockVectorDocIterator(std::vector<RowID> doc_ids, const std::string &term, const std::string &column) : doc_ids_(std::move(doc_ids)), idx_...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `void`

```

    void UpdateScoreThreshold(float threshold) override {}

```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `while`

```
    bool Next(RowID doc_id) override {
        while (idx_ < doc_ids_.size() and doc_ids_[idx_] < doc_id) {
            ++idx_;
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](query_builder_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
