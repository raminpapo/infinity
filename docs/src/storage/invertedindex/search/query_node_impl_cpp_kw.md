# Keywords Index: query_node_impl.cpp

**Source:** `src/storage/invertedindex/search/query_node_impl.cpp`
**Total Keywords:** 382

---


## A

### `AND`

```
        }
        case QueryNodeType::AND:
        case QueryNodeType::OR: {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `AND_NOT`

```
        }
        case QueryNodeType::AND_NOT: {
            UnrecoverableError("Unexpected AndNotQueryNode from parser output");
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `AndIterator`

```
    } else if (params.minimum_should_match <= sub_doc_iters.size()) {
        return std::make_unique<AndIterator>(std::move(sub_doc_iters));
    } el...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `AndNotIterator`

```
    } else {
        return std::make_unique<AndNotIterator>(std::move(sub_doc_iters));
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `AndNotQueryNode`

```
        case QueryNodeType::AND_NOT: {
            UnrecoverableError("Unexpected AndNotQueryNode from parser output");
            break;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `AndQueryNode`

```

std::unique_ptr<QueryNode> AndQueryNode::InnerGetNewOptimizedQueryTree() {
    if (children_.size() < 2) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `accumulate`

```
        case QueryNodeType::AND: {
            return std::accumulate(children_.begin(), children_.end(), static_cast<u32>(0), [](const u32 cnt, const...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `after`

```
        oss << "Query tree optimization time cost: " << duration << std::endl;
        oss << "Query tree after optimization:\n";
        if (optimize...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `all`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `all_are_term_or_phrase`

```
    sub_doc_iters.reserve(children_.size());
    bool all_are_term_or_phrase = true; // describe sub_doc_iters
    const QueryNode *only_child = nullp...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `allowed`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `already`

```
// 2.1. for all children,
//      if a child is "and" (it is already optimized, can only contain term or "or"), then flatten it into "and list"
//    ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `always`

```
                if (params.topn) {
                    // always prefer BMW
                    choose_algo = EarlyTermAlgo::kBMW;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `and`

```
import :doc_iterator;
import :and_iterator;
import :and_not_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `and_iterator`

```
import :doc_iterator;
import :and_iterator;
import :and_not_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `and_list`

```
    }
    std::vector<std::unique_ptr<QueryNode>> and_list;
    std::vector<std::unique_ptr<QueryNode>> not_list;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `and_node`

```
            case QueryNodeType::AND: {
                auto &and_node = static_cast<AndQueryNode &>(*child);
                and_list.insert(and_list....
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `and_not`

```
import :and_iterator;
import :and_not_iterator;
import :or_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `and_not_iterator`

```
import :and_iterator;
import :and_not_iterator;
import :or_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `and_not_node`

```
            case QueryNodeType::AND_NOT: {
                auto &and_not_node = static_cast<AndNotQueryNode &>(*child);
                if (auto &firs...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `any`

```
        if (!iter) {
            // no need to continue if any child is invalid
            return nullptr;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `are`

```
    }
    // now children are all optimized
    return InnerGetNewOptimizedQueryTree();
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `auto`

```
    if (SHOULD_LOG_DEBUG()) {
        auto end_time = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<st...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## B

### `BMW`

```
                if (params.topn) {
                    // always prefer BMW
                    choose_algo = EarlyTermAlgo::kBMW;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `BatchOrIterator`

```
            keyword_iters.clear();
            return GetIterResultT.template operator()<BatchOrIterator>();
        }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `BlockMaxWandIterator`

```
            case EarlyTermAlgo::kBMW: {
                return GetIterResultT.template operator()<BlockMaxWandIterator>();
            }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `back`

```
            case QueryNodeType::AND_NOT: {
                new_not_list.emplace_back(std::move(child));
                break;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `batch_or_iter`

```
import :must_first_iterator;
import :batch_or_iterator;
import :blockmax_leaf_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `batch_or_iterator`

```
import :must_first_iterator;
import :batch_or_iterator;
import :blockmax_leaf_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `because`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `before`

```
        std::ostringstream oss;
        oss << "Query tree before optimization:\n";
        if (root) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `begin`

```
                and_list.insert(and_list.end(),
                                std::make_move_iterator(and_node.children_.begin()),
                 ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `block`

```
import :phrase_doc_iterator;
import :blockmax_wand_iterator;
import :minimum_should_match_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `blockmax_leaf_iterator`

```
import :batch_or_iterator;
import :blockmax_leaf_iterator;
import :rank_feature_doc_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `blockmax_wand_iterator`

```
import :phrase_doc_iterator;
import :blockmax_wand_iterator;
import :minimum_should_match_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `bm25_params`

```
    }
    search->InitBM25Info(std::move(column_length_reader), params.bm25_params.delta_term, params.bm25_params.k1, params.bm25_params.b);
    retur...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `bool`

```
            TermQueryNode *term_query_node1 = static_cast<TermQueryNode *>(child1.get());
            bool duplicated = false;
            for (auto &...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `boost_`

```
    }
    auto search = std::make_unique<RankFeatureDocIterator>(std::move(posting_iterator), column_, boost_);
    search->term_ptr_ = &term_;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `both`

```
    } else {
        RecoverableError(Status::SyntaxError("Invalid query statement: OrQueryNode should not have both not child and non-not child"));
 ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `break`

```
            optimized_root = std::move(root);
            break;
        }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `build`

```
//      if a child is "and_not", move first child to "and list" (flatten it if it is an "and"), other children to "not list"
// 2.2. build result:
// ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `but`

```
// invalid query: "A and ((not B) or C)" : subexpression "(not B) or C" is invalid
// here it is equivalent to "(A and_not B) or (A and C)", but it is...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## C

### `Column`

```
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReader *column_index_reader = p...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `ColumnIndexReader`

```
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReader *column_index_reader = p...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `CreateSearch`

```
// create search iterator
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReade...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `CreateSearchParams`

```
// create search iterator
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReade...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `can`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `cannot`

```
// properties of "not":
// 1.1. parent of "not" cannot be "not"
// 1.2. if parent is "and", then "not" should be combined with "and" and turn into "an...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `case`

```
    switch (root->GetType()) {
        case QueryNodeType::TERM:
        case QueryNodeType::PHRASE:
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `cases`

```
// 2.2. build result:
//      all cases:  "and list" | "not list"
//                       Y     |      Y       => build "and_not"
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `check`

```
    sub_doc_iters.reserve(children_.size());
    // check if the first child is a valid query
    auto first_iter = children_.front()->CreateSearch(pa...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `child`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `child1`

```
        std::vector<std::unique_ptr<QueryNode>> or_list_tmp;
        for (auto &child1 : or_list) {
            if (child1->GetType() != QueryNodeType...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `child2`

```
            bool duplicated = false;
            for (auto &child2 : or_list_tmp) {
                if (child2->GetType() == QueryNodeType::TERM) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `child_type`

```
            only_child = child.get();
            if (const auto child_type = child->GetType(); child_type == QueryNodeType::KEYWORD) {
              ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `children`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `children_`

```
std::unique_ptr<QueryNode> MultiQueryNode::GetNewOptimizedQueryTree() {
    for (auto &child : children_) {
        switch (child->GetType()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `choose_algo`

```
    if (is_top_level && all_are_term_or_phrase && params.ft_similarity == FulltextSimilarity::kBM25) {
        auto choose_algo = EarlyTermAlgo::kNaiv...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `chrono`

```
    }
    std::chrono::time_point<std::chrono::high_resolution_clock> start_time{};
    if (SHOULD_LOG_DEBUG()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `clear`

```
            sub_doc_iters = std::move(term_iters);
            keyword_iters.clear();
            return GetIterResultT.template operator()<BatchOrIte...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `cnt`

```
    auto column_length_reader = std::make_unique<FullTextColumnLengthReader>(column_index_reader);
    auto [doc_cnt, term_cnt] = column_length_reader...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `column`

```
import :meta_info;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `column_`

```
import :meta_info;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `column_index_reader`

```
import :meta_info;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `column_length_io`

```
import :index_defines;
import :column_length_io;
import :infinity_exception;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `column_length_reader`

```
    search->term_ptr_ = &term_;
    auto column_length_reader = std::make_unique<FullTextColumnLengthReader>(column_index_reader);
    auto [doc_cnt, ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `column_name_`

```
    search->terms_ptr_ = &terms_;
    search->column_name_ = column_;
    auto column_length_reader = std::make_unique<FullTextColumnLengthReader>(col...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `columns`

```

void TermQueryNode::GetQueryColumnsTerms(std::vector<std::string> &columns, std::vector<std::string> &terms) const {
    columns.push_back(column_);
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `combine`

```

// 1. deal with "not": "not" must finally combine with parent "and" and turn into "and_not"
// properties of "not":
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `combined`

```
// 1.1. parent of "not" cannot be "not"
// 1.2. if parent is "and", then "not" should be combined with "and" and turn into "and_not"
// 1.3. if parent...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `conditional_t`

```
            } else if (params.minimum_should_match < sub_doc_iters.size()) {
                using MSM_T = std::conditional_t<std::is_same_v<T, OrIter...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `const`

```
        // at least 2 children
        // build "not" of (child and ...), here child can be term, "and", "and_not" or "or" (reconstructed from "not" c...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `constexpr`

```
        } else if (params.minimum_should_match <= msm_bar) {
            if constexpr (std::is_same_v<T, OrIterator>) {
                sub_doc_iters....
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `contain`

```
// 2.1. for all children,
//      if a child is "and" (it is already optimized, can only contain term or "or"), then flatten it into "and list"
//    ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `continue`

```
                or_list_tmp.emplace_back(std::move(child1));
                continue;
            }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `cost`

```
        std::ostringstream oss;
        oss << "Query tree optimization time cost: " << duration << std::endl;
        oss << "Query tree after optimi...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `count`

```
    os << " (weight: " << weight_ << ")";
    os << " (children count: " << children_.size() << ")";
    os << '\n';
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `create`

```

// create search iterator
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## D

### `DocIterator`

```
// create search iterator
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReade...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `DocIteratorType`

```
        for (const auto &iter : sub_doc_iters) {
            if (iter->GetType() == DocIteratorType::kTermDocIterator) {
                const auto td...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `deal`

```

// 1. deal with "not": "not" must finally combine with parent "and" and turn into "and_not"
// properties of "not":
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError("GetOptimizedQueryTree: Unexpected case!");
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `delta_phrase`

```
    auto column_length_reader = std::make_unique<FullTextColumnLengthReader>(column_index_reader);
    search->InitBM25Info(std::move(column_length_re...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `delta_term`

```
    }
    search->InitBM25Info(std::move(column_length_reader), params.bm25_params.delta_term, params.bm25_params.k1, params.bm25_params.b);
    retur...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `describe`

```
    sub_doc_iters.reserve(children_.size());
    bool all_are_term_or_phrase = true; // describe sub_doc_iters
    const QueryNode *only_child = nullp...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `df_sum`

```
        u64 total_df = 0u;
        u64 df_sum = 0u;
        for (const auto &iter : sub_doc_iters) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `disallow`

```
// invalid query: "A and ((not B) or C)" : subexpression "(not B) or C" is invalid
// here it is equivalent to "(A and_not B) or (A and C)", but it is...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `doc_cnt`

```
    auto column_length_reader = std::make_unique<FullTextColumnLengthReader>(column_index_reader);
    auto [doc_cnt, term_cnt] = column_length_reader...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `doc_iterator`

```
import :logger;
import :doc_iterator;
import :and_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `does`

```
// 3. children of "or" can only be term, "and" or "and_not", because "or" will be optimized, and "not" is either optimized or not allowed
// 4. "and_n...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `doesn`

```
    if (!column_index_reader) {
        RecoverableError(Status::SyntaxError(fmt::format(R"(Invalid query statement: Column "{}" index "{}" doesn't ex...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `down`

```
    }
    // push down the weight to the leaf term node
    root->PushDownWeight();
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `duplicated`

```
    } else if (not_list.empty()) {
        // merge duplicated TermQueryNode children
        std::vector<std::unique_ptr<QueryNode>> or_list_tmp;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `duration`

```
        auto end_time = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::duration<float, std...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `duration_cast`

```
        auto end_time = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::duration<float, std...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `during`

```
// 3. children of "or" can only be term, "and" or "and_not", because "or" will be optimized, and "not" is either optimized or not allowed
// 4. "and_n...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## E

### `EarlyTermAlgo`

```
    if (is_top_level && all_are_term_or_phrase && params.ft_similarity == FulltextSimilarity::kBM25) {
        auto choose_algo = EarlyTermAlgo::kNaiv...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `Empty`

```
        } else {
            oss << "Empty query tree!\n";
        }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `early_term_algo`

```
        auto choose_algo = EarlyTermAlgo::kNaive;
        switch (params.early_term_algo) {
            case EarlyTermAlgo::kAuto: {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `either`

```
// 2. children of "and" can only be term or "or", because "and", "not", "and_not" will be optimized
// 3. children of "or" can only be term, "and" or ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `else`

```
            root->PrintTree(oss);
        } else {
            oss << "Empty query tree!\n";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `emplace_back`

```
            case QueryNodeType::AND_NOT: {
                new_not_list.emplace_back(std::move(child));
                break;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `empty`

```
std::unique_ptr<QueryNode> NotQueryNode::InnerGetNewOptimizedQueryTree() {
    if (children_.empty()) {
        UnrecoverableError("Invalid query stat...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `end`

```
    if (SHOULD_LOG_DEBUG()) {
        auto end_time = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<st...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `end_time`

```
    if (SHOULD_LOG_DEBUG()) {
        auto end_time = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<st...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `endl`

```
        std::ostringstream oss;
        oss << "Query tree optimization time cost: " << duration << std::endl;
        oss << "Query tree after optimi...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `equivalent`

```
// invalid query: "A and ((not B) or C)" : subexpression "(not B) or C" is invalid
// here it is equivalent to "(A and_not B) or (A and C)", but it is...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `example`

```
// 1.3. if parent is "or", then the children of parent "or" must all be "not", and the "or" should be turned into "not (child and ...)"
// example:
//...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `execute`

```
// 2. deal with "and":
// rule for "and" (in execute order)
// 2.1. for all children,
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `exist`

```
// 3. children of "or" can only be term, "and" or "and_not", because "or" will be optimized, and "not" is either optimized or not allowed
// 4. "and_n...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `expected`

```

// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## F

### `FILTER`

```
std::unique_ptr<QueryNode> QueryNode::GetOptimizedQueryTree(std::unique_ptr<QueryNode> root) {
    if (root->GetType() == QueryNodeType::FILTER) {
   ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `FilterOptimizeQueryTree`

```
//    "and_not": first child can be term, "and", "or", other children form a list of "not"
void QueryNode::FilterOptimizeQueryTree() { UnrecoverableEr...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `FullTextColumnLengthReader`

```
    search->term_ptr_ = &term_;
    auto column_length_reader = std::make_unique<FullTextColumnLengthReader>(column_index_reader);
    auto [doc_cnt, ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `FulltextSimilarity`

```
    }
    if (is_top_level && all_are_term_or_phrase && params.ft_similarity == FulltextSimilarity::kBM25) {
        auto choose_algo = EarlyTermAlgo:...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `false`

```
            TermQueryNode *term_query_node1 = static_cast<TermQueryNode *>(child1.get());
            bool duplicated = false;
            for (auto &...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `fetch_position`

```

    bool fetch_position = false;
    auto option_flag = column_index_reader->GetOptionFlag();
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `filter`

```
                } else if (term_children_need_batch()) {
                    // topn == 0, case of filter
                    choose_algo = EarlyTermA...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `finally`

```

// 1. deal with "not": "not" must finally combine with parent "and" and turn into "and_not"
// properties of "not":
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `first`

```
import :keyword_iterator;
import :must_first_iterator;
import :batch_or_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `first_child`

```
                auto &and_not_node = static_cast<AndNotQueryNode &>(*child);
                if (auto &first_child = and_not_node.children_.front(); f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `first_iter`

```
import :keyword_iterator;
import :must_first_iterator;
import :batch_or_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `flatten`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `flattened`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `float`

```
        auto end_time = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::duration<float, std...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `fmt`

```
    if (!column_index_reader) {
        RecoverableError(Status::SyntaxError(fmt::format(R"(Invalid query statement: Column "{}" index "{}" doesn't ex...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `for`

```
// 4. "and_not" does not exist in parser output, it is generated during optimization
//    "and_not": first child can be term, "and", "or", other chil...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `form`

```
// 4. "and_not" does not exist in parser output, it is generated during optimization
//    "and_not": first child can be term, "and", "or", other chil...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `format`

```
std::unique_ptr<QueryNode> KeywordQueryNode::InnerGetNewOptimizedQueryTree() {
    UnrecoverableError(std::format("{}: Should not reach here!", __func...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `from`

```

// optimize: from leaf to root, replace tree node in place

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `front`

```
                auto &and_not_node = static_cast<AndNotQueryNode &>(*child);
                if (auto &first_child = and_not_node.children_.front(); f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `ft_similarity`

```
    }
    auto search = std::make_unique<TermDocIterator>(std::move(posting_iterator), column_, GetWeight(), params.ft_similarity);
    search->term_p...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## G

### `GetColumnIndexReader`

```
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReader *column_index_reader = p...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetDocFreq`

```
                total_df = tdi->GetTotalDF();
                df_sum += tdi->GetDocFreq();
            }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetDocTermCount`

```
    auto column_length_reader = std::make_unique<FullTextColumnLengthReader>(column_index_reader);
    auto [doc_cnt, term_cnt] = column_length_reader...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetIterResultT`

```
    }
    auto GetIterResultT = [&params, &sub_doc_iters, &keyword_iters]<typename T>() -> std::unique_ptr<DocIterator> {
        const u32 msm_bar = ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetNewOptimizedQueryTree`

```
        case QueryNodeType::OR: {
            optimized_root = static_cast<MultiQueryNode *>(root.get())->GetNewOptimizedQueryTree();
            if (...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetOptimizedQueryTree`

```

std::unique_ptr<QueryNode> QueryNode::GetOptimizedQueryTree(std::unique_ptr<QueryNode> root) {
    if (root->GetType() == QueryNodeType::FILTER) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetOptionFlag`

```
    bool fetch_position = false;
    auto option_flag = column_index_reader->GetOptionFlag();
    if (option_flag & OptionFlag::of_position_list) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetQueryColumnsTerms`

```

void TermQueryNode::GetQueryColumnsTerms(std::vector<std::string> &columns, std::vector<std::string> &terms) const {
    columns.push_back(column_);
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetTotalDF`

```
                const auto tdi = static_cast<const TermDocIterator *>(iter.get());
                total_df = tdi->GetTotalDF();
                df_su...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetType`

```
std::unique_ptr<QueryNode> QueryNode::GetOptimizedQueryTree(std::unique_ptr<QueryNode> root) {
    if (root->GetType() == QueryNodeType::FILTER) {
   ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `GetWeight`

```
    }
    auto search = std::make_unique<TermDocIterator>(std::move(posting_iterator), column_, GetWeight(), params.ft_similarity);
    search->term_p...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `generate`

```
// 3. children of "or" can only be term, "and" or "and_not", because "or" will be optimized, and "not" is either optimized or not allowed
// 4. "and_n...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `generated`

```
// 3. children of "or" can only be term, "and" or "and_not", because "or" will be optimized, and "not" is either optimized or not allowed
// 4. "and_n...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `get`

```
        case QueryNodeType::OR: {
            optimized_root = static_cast<MultiQueryNode *>(root.get())->GetNewOptimizedQueryTree();
            if (...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## H

### `have`

```
    if (children_.empty()) {
        UnrecoverableError("Invalid query statement: NotQueryNode should have at least 1 children");
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `here`

```
//    "and_not": first child can be term, "and", "or", other children form a list of "not"
void QueryNode::FilterOptimizeQueryTree() { UnrecoverableEr...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `high_resolution_clock`

```
    }
    std::chrono::time_point<std::chrono::high_resolution_clock> start_time{};
    if (SHOULD_LOG_DEBUG()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## I

### `INVALID`

```
    switch (type) {
        case QueryNodeType::INVALID:
            return "INVALID";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `InitBM25Info`

```
    }
    search->InitBM25Info(std::move(column_length_reader), params.bm25_params.delta_term, params.bm25_params.k1, params.bm25_params.b);
    retur...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `InnerGetNewOptimizedQueryTree`

```
    // now children are all optimized
    return InnerGetNewOptimizedQueryTree();
}
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `Invalid`

```
    if (!root) {
        RecoverableError(Status::SyntaxError("Invalid query statement: Empty query tree"));
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `impl`

```

module infinity_core:query_node.impl;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `implicit`

```
        // build "not" of (child and ...), here child can be term, "and", "and_not" or "or" (reconstructed from "not" children), need optimization
   ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `import`

```

import :query_node;
import :status;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `index`

```
import :meta_info;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `index_`

```
import :meta_info;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `index_defines`

```
import :posting_iterator;
import :index_defines;
import :column_length_io;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `index_reader`

```
import :meta_info;
import :column_index_reader;
import :posting_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:query_node.impl;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:query_node.impl;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_length_io;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `insert`

```
                auto &and_node = static_cast<AndQueryNode &>(*child);
                and_list.insert(and_list.end(),
                                ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `into`

```

// 1. deal with "not": "not" must finally combine with parent "and" and turn into "and_not"
// properties of "not":
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `invalid`

```
// valid query: "A and ((not B) or (not C))" => "A and_not (B and C)"
// invalid query: "A or (not B)" : can't generate "and_not"
// invalid query: "A...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `is_final`

```

void TermQueryNode::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `is_same_v`

```
        } else if (params.minimum_should_match <= msm_bar) {
            if constexpr (std::is_same_v<T, OrIterator>) {
                sub_doc_iters....
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `is_top_level`

```

std::unique_ptr<DocIterator> AndQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    std::vector<std::unique...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `iter`

```
import :column_index_reader;
import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `iterator`

```
import :column_index_reader;
import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## K

### `KEYWORD`

```
        case QueryNodeType::PHRASE:
        case QueryNodeType::KEYWORD: {
            // no need to optimize
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `KeywordIterator`

```
    }
    return std::make_unique<KeywordIterator>(std::move(sub_doc_iters), GetWeight());
}
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `KeywordQueryNode`

```

std::unique_ptr<QueryNode> KeywordQueryNode::InnerGetNewOptimizedQueryTree() {
    UnrecoverableError(std::format("{}: Should not reach here!", __fun...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `keyword_iterator`

```
import :parse_fulltext_options;
import :keyword_iterator;
import :must_first_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `keyword_iters`

```
    std::vector<std::unique_ptr<DocIterator>> sub_doc_iters;
    std::vector<std::unique_ptr<DocIterator>> keyword_iters;
    sub_doc_iters.reserve(ch...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## L

### `LOG_DEBUG`

```
    std::chrono::time_point<std::chrono::high_resolution_clock> start_time{};
    if (SHOULD_LOG_DEBUG()) {
        start_time = std::chrono::high_res...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (doc_cnt <= 0 || term_cnt <= 0) {
        LOG_WARN(fmt::format("TermQueryNode::CreateSearch doc_cnt is {}, term_cnt is {}", doc_cnt, term_cnt))...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `LeafCount`

```

uint32_t MultiQueryNode::LeafCount() const {
    switch (GetType()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `Lookup`

```
    }
    auto posting_iterator = column_index_reader->Lookup(term_, fetch_position);
    if (!posting_iterator) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `later`

```
//      if a child is term or "or", move it to "and list"
//      if a child is "not", move it to "not list", deal with it later
//      if a child is...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `leaf`

```
import :batch_or_iterator;
import :blockmax_leaf_iterator;
import :rank_feature_doc_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `least`

```
    if (children_.empty()) {
        UnrecoverableError("Invalid query statement: NotQueryNode should have at least 1 children");
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `level`

```
        case QueryNodeType::NOT: {
            RecoverableError(Status::SyntaxError("Invalid query statement: NotQueryNode should not be on the top le...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `list`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `log10f`

```
        }
        return 50u / std::log10f(topn);
    };
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :doc_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## M

### `MSM_T`

```
            } else if (params.minimum_should_match < sub_doc_iters.size()) {
                using MSM_T = std::conditional_t<std::is_same_v<T, OrIter...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `MinimumShouldMatchIterator`

```
            } else if (params.minimum_should_match < sub_doc_iters.size()) {
                using MSM_T = std::conditional_t<std::is_same_v<T, OrIter...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `MinimumShouldMatchWrapper`

```
        assert(params.minimum_should_match > 2u);
        return std::make_unique<MinimumShouldMatchWrapper<AndIterator>>(std::move(sub_doc_iters), pa...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `MultiQueryNode`

```
        case QueryNodeType::OR: {
            optimized_root = static_cast<MultiQueryNode *>(root.get())->GetNewOptimizedQueryTree();
            if (...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `MustFirstIterator`

```
                keyword_iters.insert(keyword_iters.begin(), std::move(msm_iter));
                return std::make_unique<MustFirstIterator>(std::move...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `make_move_iterator`

```
                and_list.insert(and_list.end(),
                                std::make_move_iterator(and_node.children_.begin()),
                 ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `make_unique`

```
    }
    auto new_not_node = std::make_unique<NotQueryNode>(); // new node, weight is reset to 1.0
    auto &new_not_list = new_not_node->children_;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `max`

```
import :phrase_doc_iterator;
import :blockmax_wand_iterator;
import :minimum_should_match_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `maybe_unused`

```
    };
    [[maybe_unused]] auto term_num_threshold = [](const u32 topn) -> u32 {
        if (topn < 5u) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `merge`

```
    } else if (not_list.empty()) {
        // merge duplicated TermQueryNode children
        std::vector<std::unique_ptr<QueryNode>> or_list_tmp;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `meta_info`

```
import :status;
import :meta_info;
import :column_index_reader;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `milli`

```
        auto end_time = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::duration<float, std...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `minimum_should_match`

```
import :blockmax_wand_iterator;
import :minimum_should_match_iterator;
import :parse_fulltext_options;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `minimum_should_match_iterator`

```
import :blockmax_wand_iterator;
import :minimum_should_match_iterator;
import :parse_fulltext_options;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `more`

```
// invalid query: "A and ((not B) or C)" : subexpression "(not B) or C" is invalid
// here it is equivalent to "(A and_not B) or (A and C)", but it is...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `move`

```
        }
        LOG_DEBUG(std::move(oss).str());
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `msm_bar`

```
    auto GetIterResultT = [&params, &sub_doc_iters, &keyword_iters]<typename T>() -> std::unique_ptr<DocIterator> {
        const u32 msm_bar = keywor...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `msm_iter`

```
            }
            auto msm_iter = std::make_unique<T>(std::move(sub_doc_iters));
            if (keyword_iters.empty()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `must`

```
import :keyword_iterator;
import :must_first_iterator;
import :batch_or_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `must_first_iterator`

```
import :keyword_iterator;
import :must_first_iterator;
import :batch_or_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## N

### `NOT`

```
        }
        case QueryNodeType::NOT: {
            RecoverableError(Status::SyntaxError("Invalid query statement: NotQueryNode should not be on ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `NotQueryNode`

```
        case QueryNodeType::NOT: {
            RecoverableError(Status::SyntaxError("Invalid query statement: NotQueryNode should not be on the top le...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `need`

```
        case QueryNodeType::KEYWORD: {
            // no need to optimize
            optimized_root = std::move(root);
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `new`

```
    }
    auto new_not_node = std::make_unique<NotQueryNode>(); // new node, weight is reset to 1.0
    auto &new_not_list = new_not_node->children_;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `new_not_list`

```
    auto new_not_node = std::make_unique<NotQueryNode>(); // new node, weight is reset to 1.0
    auto &new_not_list = new_not_node->children_;
    fo...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `new_not_node`

```
    }
    auto new_not_node = std::make_unique<NotQueryNode>(); // new node, weight is reset to 1.0
    auto &new_not_list = new_not_node->children_;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `next`

```
                not_list.insert(not_list.end(),
                                std::make_move_iterator(std::next(and_not_node.children_.begin())),
  ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `next_params`

```
    sub_doc_iters.reserve(children_.size());
    const auto next_params = params.RemoveMSM();
    for (auto &child : children_) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `next_prefix`

```
    os << '\n';
    const std::string next_prefix = prefix + (is_final ? "    " : "│   ");
    for (u32 i = 0; i + 1 < children_.size(); ++i) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `node`

```

module infinity_core:query_node.impl;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `non`

```
    } else {
        RecoverableError(Status::SyntaxError("Invalid query statement: OrQueryNode should not have both not child and non-not child"));
 ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `not`

```
import :and_iterator;
import :and_not_iterator;
import :or_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `not_child`

```
        auto and_node = std::make_unique<AndQueryNode>(); // new node, weight is reset to 1.0
        for (auto &not_child : not_list) {
            a...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `not_child_node`

```
        for (auto &not_child : not_list) {
            auto &not_child_node = static_cast<NotQueryNode &>(*not_child);
            if (not_child_node....
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `not_list`

```
    auto new_not_node = std::make_unique<NotQueryNode>(); // new node, weight is reset to 1.0
    auto &new_not_list = new_not_node->children_;
    fo...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `not_node`

```
    }
    auto new_not_node = std::make_unique<NotQueryNode>(); // new node, weight is reset to 1.0
    auto &new_not_list = new_not_node->children_;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `not_term_iters`

```
        std::vector<std::unique_ptr<DocIterator>> term_iters;
        std::vector<std::unique_ptr<DocIterator>> not_term_iters = std::move(keyword_ite...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `now`

```
    if (SHOULD_LOG_DEBUG()) {
        start_time = std::chrono::high_resolution_clock::now();
        std::ostringstream oss;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `nullptr`

```
        RecoverableError(Status::SyntaxError("Invalid query statement: OrQueryNode should not have both not child and non-not child"));
        return...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `numeric_limits`

```
        if (topn < 5u) {
            return std::numeric_limits<u32>::max();
        }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## O

### `OptimizeInPlaceInner`

```
            default: {
                UnrecoverableError("OptimizeInPlaceInner: Unexpected case!");
                break;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `OptionFlag`

```
    bool fetch_position = false;
    auto option_flag = column_index_reader->GetOptionFlag();
    if (option_flag & OptionFlag::of_position_list) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `OrIterator`

```
        } else if (params.minimum_should_match <= msm_bar) {
            if constexpr (std::is_same_v<T, OrIterator>) {
                sub_doc_iters....
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `OrQueryNode`

```
            case QueryNodeType::OR: {
                auto &or_node = static_cast<OrQueryNode &>(*child);
                for (auto &or_child : or_nod...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `of_position_list`

```
    auto option_flag = column_index_reader->GetOptionFlag();
    if (option_flag & OptionFlag::of_position_list) {
        fetch_position = true;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `only`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `only_child`

```
    bool all_are_term_or_phrase = true; // describe sub_doc_iters
    const QueryNode *only_child = nullptr;
    const auto next_params = params.Remov...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `operator`

```
            case EarlyTermAlgo::kBMW: {
                return GetIterResultT.template operator()<BlockMaxWandIterator>();
            }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `optimization`

```
// 3. children of "or" can only be term, "and" or "and_not", because "or" will be optimized, and "not" is either optimized or not allowed
// 4. "and_n...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `optimize`

```

// optimize: from leaf to root, replace tree node in place

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `optimized`

```

// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `optimized_node`

```
        // reuse the "and" rule to optimize
        // optimized_node possible type: "and", "and_not"
        auto optimized_node = and_node->InnerGet...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `optimized_root`

```
    }
    std::unique_ptr<QueryNode> optimized_root;
    if (!root) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `option_flag`

```
    bool fetch_position = false;
    auto option_flag = column_index_reader->GetOptionFlag();
    if (option_flag & OptionFlag::of_position_list) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `or_child`

```
                auto &or_node = static_cast<OrQueryNode &>(*child);
                for (auto &or_child : or_node.children_) {
                    new...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `or_iterator`

```
import :and_not_iterator;
import :or_iterator;
import :term_doc_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `or_list`

```
    }
    std::vector<std::unique_ptr<QueryNode>> or_list;
    std::vector<std::unique_ptr<QueryNode>> not_list;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `or_list_tmp`

```
        // merge duplicated TermQueryNode children
        std::vector<std::unique_ptr<QueryNode>> or_list_tmp;
        for (auto &child1 : or_list) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `or_node`

```
            case QueryNodeType::OR: {
                auto &or_node = static_cast<OrQueryNode &>(*child);
                for (auto &or_child : or_nod...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `order`

```
// 2. deal with "and":
// rule for "and" (in execute order)
// 2.1. for all children,
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `oss`

```
        start_time = std::chrono::high_resolution_clock::now();
        std::ostringstream oss;
        oss << "Query tree before optimization:\n";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `ostream`

```

void TermQueryNode::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `ostringstream`

```
        start_time = std::chrono::high_resolution_clock::now();
        std::ostringstream oss;
        oss << "Query tree before optimization:\n";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `other`

```
// 4. "and_not" does not exist in parser output, it is generated during optimization
//    "and_not": first child can be term, "and", "or", other chil...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `output`

```
// 3. children of "or" can only be term, "and" or "and_not", because "or" will be optimized, and "not" is either optimized or not allowed
// 4. "and_n...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## P

### `PHRASE`

```
        case QueryNodeType::TERM:
        case QueryNodeType::PHRASE:
        case QueryNodeType::KEYWORD: {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `PREFIX_TERM`

```
            return "PHRASE";
        case QueryNodeType::PREFIX_TERM:
            return "PREFIX_TERM";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `PhraseDocIterator`

```
    }
    auto search = std::make_unique<PhraseDocIterator>(std::move(posting_iterators), GetWeight(), slop_, params.ft_similarity);
    search->terms...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `PhraseQueryNode`

```

std::unique_ptr<DocIterator> PhraseQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReader *column_index_reader ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `PostingIterator`

```
    }
    std::vector<std::unique_ptr<PostingIterator>> posting_iterators;
    for (auto &term : terms_) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `PrintTree`

```
        if (root) {
            root->PrintTree(oss);
        } else {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `PushDownWeight`

```
    // push down the weight to the leaf term node
    root->PushDownWeight();
    // optimize the query tree
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `params`

```
// create search iterator
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReade...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `parent`

```

// 1. deal with "not": "not" must finally combine with parent "and" and turn into "and_not"
// properties of "not":
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `parse_fulltext_options`

```
import :minimum_should_match_iterator;
import :parse_fulltext_options;
import :keyword_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `parser`

```
// 3. children of "or" can only be term, "and" or "and_not", because "or" will be optimized, and "not" is either optimized or not allowed
// 4. "and_n...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `phrase`

```
import :term_doc_iterator;
import :phrase_doc_iterator;
import :blockmax_wand_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `phrase_doc_iterator`

```
import :term_doc_iterator;
import :phrase_doc_iterator;
import :blockmax_wand_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `place`

```

// optimize: from leaf to root, replace tree node in place

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `position_`

```
                    if (term_query_node1->term_ == term_query_node2->term_ && term_query_node1->column_ == term_query_node2->column_ &&
              ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `possible`

```
        // reuse the "and" rule to optimize
        // optimized_node possible type: "and", "and_not"
        auto optimized_node = and_node->InnerGet...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `posting_iterator`

```
import :column_index_reader;
import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `posting_iterators`

```
    }
    std::vector<std::unique_ptr<PostingIterator>> posting_iterators;
    for (auto &term : terms_) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `prefer`

```
                if (params.topn) {
                    // always prefer BMW
                    choose_algo = EarlyTermAlgo::kBMW;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `prefix`

```

void TermQueryNode::PrintTree(std::ostream &os, const std::string &prefix, const bool is_final) const {
    os << prefix;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `print`

```

// print tree

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `properties`

```
// 1. deal with "not": "not" must finally combine with parent "and" and turn into "and_not"
// properties of "not":
// 1.1. parent of "not" cannot be ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `property`

```

// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `push`

```
    }
    // push down the weight to the leaf term node
    root->PushDownWeight();
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `push_back`

```
void TermQueryNode::GetQueryColumnsTerms(std::vector<std::string> &columns, std::vector<std::string> &terms) const {
    columns.push_back(column_);
 ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## Q

### `Query`

```
//    "and_not": first child can be term, "and", "or", other children form a list of "not"
void QueryNode::FilterOptimizeQueryTree() { UnrecoverableEr...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `QueryNode`

```
//    "and_not": first child can be term, "and", "or", other children form a list of "not"
void QueryNode::FilterOptimizeQueryTree() { UnrecoverableEr...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `QueryNodeType`

```
std::unique_ptr<QueryNode> QueryNode::GetOptimizedQueryTree(std::unique_ptr<QueryNode> root) {
    if (root->GetType() == QueryNodeType::FILTER) {
   ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `QueryNodeTypeToString`

```

std::string QueryNodeTypeToString(const QueryNodeType type) {
    switch (type) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `query`

```

module infinity_core:query_node.impl;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `query_node`

```

module infinity_core:query_node.impl;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## R

### `RankFeatureDocIterator`

```
    }
    auto search = std::make_unique<RankFeatureDocIterator>(std::move(posting_iterator), column_, boost_);
    search->term_ptr_ = &term_;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `RankFeatureQueryNode`

```

std::unique_ptr<DocIterator> RankFeatureQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
    ColumnIndexReader *column_index_re...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `RankFeaturesDocIterator`

```
    } else {
        return std::make_unique<RankFeaturesDocIterator>(std::move(sub_doc_iters));
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `RankFeaturesQueryNode`

```

std::unique_ptr<QueryNode> RankFeaturesQueryNode::InnerGetNewOptimizedQueryTree() {
    UnrecoverableError("OptimizeInPlaceInner: Unexpected case! Ra...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `RecoverableError`

```
    if (!root) {
        RecoverableError(Status::SyntaxError("Invalid query statement: Empty query tree"));
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `RemoveMSM`

```
    sub_doc_iters.reserve(children_.size());
    const auto next_params = params.RemoveMSM();
    for (auto &child : children_) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `rank_feature_doc_iterator`

```
import :blockmax_leaf_iterator;
import :rank_feature_doc_iterator;
import :rank_features_doc_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `rank_features_doc_iterator`

```
import :rank_feature_doc_iterator;
import :rank_features_doc_iterator;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `reach`

```
//    "and_not": first child can be term, "and", "or", other children form a list of "not"
void QueryNode::FilterOptimizeQueryTree() { UnrecoverableEr...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `rebuild`

```
            } else {
                // rebuild "or" from "not" children list
                // the new "or" node is optimized
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `reconstructed`

```
        // at least 2 children
        // build "not" of (child and ...), here child can be term, "and", "and_not" or "or" (reconstructed from "not" c...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `recursively`

```
            case QueryNodeType::OR: {
                // recursively optimize
                child = static_cast<MultiQueryNode *>(child.get())->GetN...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `replace`

```

// optimize: from leaf to root, replace tree node in place

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `reserve`

```
    std::vector<std::unique_ptr<DocIterator>> sub_doc_iters;
    sub_doc_iters.reserve(children_.size());
    const auto next_params = params.RemoveMS...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `reset`

```
    }
    auto new_not_node = std::make_unique<NotQueryNode>(); // new node, weight is reset to 1.0
    auto &new_not_list = new_not_node->children_;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `result`

```
//      if a child is "and_not", move first child to "and list" (flatten it if it is an "and"), other children to "not list"
// 2.2. build result:
// ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `return`

```
        root->FilterOptimizeQueryTree();
        return root;
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `reuse`

```
        }
        // reuse the "and" rule to optimize
        // optimized_node possible type: "and", "and_not"
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `root`

```

// optimize: from leaf to root, replace tree node in place

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `rule`

```
// 2. deal with "and":
// rule for "and" (in execute order)
// 2.1. for all children,
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## S

### `SHOULD_LOG_DEBUG`

```
    std::chrono::time_point<std::chrono::high_resolution_clock> start_time{};
    if (SHOULD_LOG_DEBUG()) {
        start_time = std::chrono::high_res...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `SUBSTRING_TERM`

```
            return "SUFFIX_TERM";
        case QueryNodeType::SUBSTRING_TERM:
            return "SUBSTRING_TERM";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `SUFFIX_TERM`

```
            return "PREFIX_TERM";
        case QueryNodeType::SUFFIX_TERM:
            return "SUFFIX_TERM";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `Should`

```
//    "and_not": first child can be term, "and", "or", other children form a list of "not"
void QueryNode::FilterOptimizeQueryTree() { UnrecoverableEr...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `Status`

```
    if (!root) {
        RecoverableError(Status::SyntaxError("Invalid query statement: Empty query tree"));
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `SyntaxError`

```
    if (!root) {
        RecoverableError(Status::SyntaxError("Invalid query statement: Empty query tree"));
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `search`

```

// create search iterator
std::unique_ptr<DocIterator> TermQueryNode::CreateSearch(const CreateSearchParams params, bool) const {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `should`

```
import :blockmax_wand_iterator;
import :minimum_should_match_iterator;
import :parse_fulltext_options;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `simple`

```
// invalid query: "A and ((not B) or C)" : subexpression "(not B) or C" is invalid
// here it is equivalent to "(A and_not B) or (A and C)", but it is...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `size`

```
std::unique_ptr<QueryNode> AndQueryNode::InnerGetNewOptimizedQueryTree() {
    if (children_.size() < 2) {
        UnrecoverableError("Invalid query s...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `slop`

```
    }
    auto search = std::make_unique<PhraseDocIterator>(std::move(posting_iterators), GetWeight(), slop_, params.ft_similarity);
    search->terms...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `slop_`

```
    }
    auto search = std::make_unique<PhraseDocIterator>(std::move(posting_iterators), GetWeight(), slop_, params.ft_similarity);
    search->terms...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `start_time`

```
    }
    std::chrono::time_point<std::chrono::high_resolution_clock> start_time{};
    if (SHOULD_LOG_DEBUG()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `statement`

```
    if (!root) {
        RecoverableError(Status::SyntaxError("Invalid query statement: Empty query tree"));
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `static_cast`

```
        case QueryNodeType::OR: {
            optimized_root = static_cast<MultiQueryNode *>(root.get())->GetNewOptimizedQueryTree();
            if (...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `status`

```
import :query_node;
import :status;
import :meta_info;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `str`

```
        start_time = std::chrono::high_resolution_clock::now();
        std::ostringstream oss;
        oss << "Query tree before optimization:\n";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `string`

```
        start_time = std::chrono::high_resolution_clock::now();
        std::ostringstream oss;
        oss << "Query tree before optimization:\n";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `sub_doc_iters`

```
std::unique_ptr<DocIterator> AndQueryNode::CreateSearch(const CreateSearchParams params, const bool is_top_level) const {
    std::vector<std::unique_...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `subexpression`

```
// invalid query: "A or (not B)" : can't generate "and_not"
// invalid query: "A and ((not B) or C)" : subexpression "(not B) or C" is invalid
// here...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `switch`

```
    // optimize the query tree
    switch (root->GetType()) {
        case QueryNodeType::TERM:
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## T

### `TERM`

```
    switch (root->GetType()) {
        case QueryNodeType::TERM:
        case QueryNodeType::PHRASE:
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `TODO`

```
                }
                /* TODO: now always use BMW
                if ((params.topn == 0u || sub_doc_iters.size() > term_num_threshold(para...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `TermDocIterator`

```
    }
    auto search = std::make_unique<TermDocIterator>(std::move(posting_iterator), column_, GetWeight(), params.ft_similarity);
    search->term_p...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `TermQueryNode`

```
    } else if (not_list.empty()) {
        // merge duplicated TermQueryNode children
        std::vector<std::unique_ptr<QueryNode>> or_list_tmp;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `tdi`

```
            if (iter->GetType() == DocIteratorType::kTermDocIterator) {
                const auto tdi = static_cast<const TermDocIterator *>(iter.get...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `template`

```
            case EarlyTermAlgo::kBMW: {
                return GetIterResultT.template operator()<BlockMaxWandIterator>();
            }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term`

```
import :or_iterator;
import :term_doc_iterator;
import :phrase_doc_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_`

```
import :or_iterator;
import :term_doc_iterator;
import :phrase_doc_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_children_need_batch`

```
    };
    auto term_children_need_batch = [&sub_doc_iters]() -> bool {
        u64 total_df = 0u;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_cnt`

```
    auto column_length_reader = std::make_unique<FullTextColumnLengthReader>(column_index_reader);
    auto [doc_cnt, term_cnt] = column_length_reader...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_doc_iterator`

```
import :or_iterator;
import :term_doc_iterator;
import :phrase_doc_iterator;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_iters`

```
        params.ft_similarity == FulltextSimilarity::kBM25 && term_children_need_batch()) {
        // term_iters will be non-empty
        std::vector...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_num_threshold`

```
    };
    [[maybe_unused]] auto term_num_threshold = [](const u32 topn) -> u32 {
        if (topn < 5u) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_ptr_`

```
    auto search = std::make_unique<TermDocIterator>(std::move(posting_iterator), column_, GetWeight(), params.ft_similarity);
    search->term_ptr_ = ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_query_node1`

```
            }
            TermQueryNode *term_query_node1 = static_cast<TermQueryNode *>(child1.get());
            bool duplicated = false;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `term_query_node2`

```
                if (child2->GetType() == QueryNodeType::TERM) {
                    TermQueryNode *term_query_node2 = static_cast<TermQueryNode *>(chi...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `terms`

```
    std::vector<std::unique_ptr<PostingIterator>> posting_iterators;
    for (auto &term : terms_) {
        auto posting_iterator = column_index_read...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `terms_`

```
    std::vector<std::unique_ptr<PostingIterator>> posting_iterators;
    for (auto &term : terms_) {
        auto posting_iterator = column_index_read...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `terms_ptr_`

```
    auto search = std::make_unique<PhraseDocIterator>(std::move(posting_iterators), GetWeight(), slop_, params.ft_similarity);
    search->terms_ptr_ ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `the`

```
// 2. children of "and" can only be term or "or", because "and", "not", "and_not" will be optimized
// 3. children of "or" can only be term, "and" or ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `then`

```
// 1.1. parent of "not" cannot be "not"
// 1.2. if parent is "and", then "not" should be combined with "and" and turn into "and_not"
// 1.3. if parent...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `this`

```
// invalid query: "A and ((not B) or C)" : subexpression "(not B) or C" is invalid
// here it is equivalent to "(A and_not B) or (A and C)", but it is...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `time`

```
    }
    std::chrono::time_point<std::chrono::high_resolution_clock> start_time{};
    if (SHOULD_LOG_DEBUG()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `time_point`

```
    }
    std::chrono::time_point<std::chrono::high_resolution_clock> start_time{};
    if (SHOULD_LOG_DEBUG()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `top`

```
        case QueryNodeType::NOT: {
            RecoverableError(Status::SyntaxError("Invalid query statement: NotQueryNode should not be on the top le...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `topn`

```
    };
    [[maybe_unused]] auto term_num_threshold = [](const u32 topn) -> u32 {
        if (topn < 5u) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `total_df`

```
    auto term_children_need_batch = [&sub_doc_iters]() -> bool {
        u64 total_df = 0u;
        u64 df_sum = 0u;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `tree`

```

// optimize: from leaf to root, replace tree node in place

```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `true`

```
                        term_query_node2->weight_ += term_query_node1->weight_;
                        duplicated = true;
                        bre...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `turn`

```
        root->FilterOptimizeQueryTree();
        return root;
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `turned`

```
// 1.2. if parent is "and", then "not" should be combined with "and" and turn into "and_not"
// 1.3. if parent is "or", then the children of parent "o...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `type`

```
        // reuse the "and" rule to optimize
        // optimized_node possible type: "and", "and_not"
        auto optimized_node = and_node->InnerGet...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `type_`

```
    os << (is_final ? "└──" : "├──");
    os << QueryNodeTypeToString(type_);
    os << " (weight: " << weight_ << ")";
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `typename`

```
    }
    auto GetIterResultT = [&params, &sub_doc_iters, &keyword_iters]<typename T>() -> std::unique_ptr<DocIterator> {
        const u32 msm_bar = ...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## U

### `Unexpected`

```
        case QueryNodeType::AND_NOT: {
            UnrecoverableError("Unexpected AndNotQueryNode from parser output");
            break;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `UnrecoverableError`

```
//    "and_not": first child can be term, "and", "or", other children form a list of "not"
void QueryNode::FilterOptimizeQueryTree() { UnrecoverableEr...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `u32`

```
    const auto next_params = params.RemoveMSM();
    for (u32 i = 1; i < children_.size(); ++i) {
        auto iter = children_[i]->CreateSearch(next_...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `u64`

```
    auto term_children_need_batch = [&sub_doc_iters]() -> bool {
        u64 total_df = 0u;
        u64 df_sum = 0u;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `uint32_t`

```

uint32_t MultiQueryNode::LeafCount() const {
    switch (GetType()) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<QueryNode> QueryNode::GetOptimizedQueryTree(std::unique_ptr<QueryNode> root) {
    if (root->GetType() == QueryNodeType::FILTER) {
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `use`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `using`

```
            } else if (params.minimum_should_match < sub_doc_iters.size()) {
                using MSM_T = std::conditional_t<std::is_same_v<T, OrIter...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## V

### `valid`

```
    if (!root) {
        RecoverableError(Status::SyntaxError("Invalid query statement: Empty query tree"));
    }
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `vector`

```
    }
    std::vector<std::unique_ptr<QueryNode>> and_list;
    std::vector<std::unique_ptr<QueryNode>> not_list;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `void`

```
//    "and_not": first child can be term, "and", "or", other children form a list of "not"
void QueryNode::FilterOptimizeQueryTree() { UnrecoverableEr...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


## W

### `WAND`

```
        // 0 or 1
        // no need for WAND
        all_are_term_or_phrase = false;
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `weight`

```
    }
    // push down the weight to the leaf term node
    root->PushDownWeight();
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `weight_`

```
                        term_query_node1->position_ == term_query_node2->position_) {
                        term_query_node2->weight_ += term_query_...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `will`

```
// expected property of optimized node:
// 1. children of "not" can only be term, "and" or "and_not", because "not" is not allowed, and "or" will be f...
```

[↑ Back to docs](query_node_impl_cpp_docs.md)

### `with`

```

// 1. deal with "not": "not" must finally combine with parent "and" and turn into "and_not"
// properties of "not":
```

[↑ Back to docs](query_node_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
