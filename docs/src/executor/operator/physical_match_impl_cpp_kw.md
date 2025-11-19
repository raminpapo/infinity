# Keywords Index: physical_match_impl.cpp

**Source:** `src/executor/operator/physical_match_impl.cpp`
**Total Keywords:** 411

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ASSERT_FLOAT_EQ`

```

void ASSERT_FLOAT_EQ(const float bar, const u32 i, const float a, const float b) {
    const float diff_percent = std::abs(a - b) / std::max(std::abs...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Add`

```
        }
        if (result_heap.AddResult(iter->Score(), iter->DocID())) {
            // update threshold
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `AddCache`

```
    if (cache_result_ && cache_mgr != nullptr) {
        AddCache(query_context, cache_mgr, output_data_blocks);
    }
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `AddOutputJobInfo`

```
                output_to_data_block_helper
                    .AddOutputJobInfo(segment_id, block_id, column_ids[column_id], block_offset, output_bl...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `AddResult`

```
        }
        if (result_heap.AddResult(iter->Score(), iter->DocID())) {
            // update threshold
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `AppendValue`

```
            Value v = Value::MakeFloat(score_result[output_id]);
            output_block_ptr->column_vectors[column_id++]->AppendValue(v);
          ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `AppendWith`

```
            output_block_ptr->column_vectors[column_id++]->AppendValue(v);
            output_block_ptr->column_vectors[column_id]->AppendWith(row_id,...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `abort`

```
        if (!try_result) {
            // not ready, abort and wait for next time
            return true;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `abs`

```
void ASSERT_FLOAT_EQ(const float bar, const u32 i, const float a, const float b) {
    const float diff_percent = std::abs(a - b) / std::max(std::abs(...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `algo`

```
                                    FullTextQueryContext &context,
                                    const EarlyTermAlgo early_term_algo,
          ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `analyzer`

```
import :logger;
import :analyzer;
import :term;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `analyzer_pool`

```
import :common_analyzer;
import :analyzer_pool;
import :roaring_bitmap;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `append_data_block`

```
    std::vector<std::shared_ptr<DataType>> &OutputTypes = *OutputTypesPtr;
    auto append_data_block = [&]() {
        auto data_block = DataBlock::M...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `arrow_str`

```
std::string PhysicalMatch::ToString(i64 &space) const {
    std::string arrow_str;
    if (space != 0) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `auto`

```
                                    const float score_threshold) {
    auto get_iter = [&query_builder, &context, begin_threshold, score_threshold, fu...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `BM25Params`

```
                             const FulltextSimilarity ft_similarity,
                             const BM25Params &bm25_params,
                     ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `BaseTableRef`

```
PhysicalMatch::PhysicalMatch(const u64 id,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `BeginTS`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Build`

```

QueryIterators CreateQueryIterators(QueryBuilder &query_builder,
                                    FullTextQueryContext &context,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `back`

```
        data_block->Init(OutputTypes);
        output_data_blocks.emplace_back(std::move(data_block));
    };
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `bar`

```

void ASSERT_FLOAT_EQ(const float bar, const u32 i, const float a, const float b) {
    const float diff_percent = std::abs(a - b) / std::max(std::abs...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `base_expression`

```
import :expression_state;
import :base_expression;
import :match_expression;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `base_table_ref`

```
import :value;
import :base_table_ref;
import :block_index;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `base_table_ref_`

```
    // 1. build QueryNode tree
    QueryBuilder query_builder(base_table_ref_->table_info_);
    query_builder.Init(index_reader_);
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `batch`

```
    std::unique_ptr<DocIterator> bmw_iter{};
    std::unique_ptr<DocIterator> batch_iter{};
    std::unique_ptr<DocIterator> naive_iter{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `batch_doc_id`

```
                const auto naive_score = query_iterators.naive_iter->Score();
                const auto batch_doc_id = query_iterators.batch_iter->Do...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `batch_iter`

```
    std::unique_ptr<DocIterator> bmw_iter{};
    std::unique_ptr<DocIterator> batch_iter{};
    std::unique_ptr<DocIterator> naive_iter{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `batch_match_count`

```
                const auto naive_doc_id = query_iterators.naive_iter->DocID();
                const auto batch_match_count = query_iterators.batch_it...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `batch_next`

```
            while (true) {
                const auto batch_next = query_iterators.batch_iter->Next();
                const auto naive_next = query_i...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `batch_score`

```
                }
                const auto batch_score = query_iterators.batch_iter->Score();
                const auto naive_score = query_iterato...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `begin_threshold`

```
                                    const EarlyTermAlgo early_term_algo,
                                    const float begin_threshold,
            ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `begin_threshold_`

```
    full_text_query_context.query_tree_ = std::make_unique<FilterQueryNode>(common_query_filter_.get(), std::move(query_tree_));
    const auto query_...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `begin_ts`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `between`

```
                if (batch_doc_id != naive_doc_id) {
                    LOG_ERROR(fmt::format("doc_id mismatch between batch and naive: {} vs {}", bat...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `block_capacity`

```
        size_t column_n = column_ids.size();
        u32 block_capacity = DEFAULT_BLOCK_CAPACITY;
        u32 output_block_row_id = 0;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `block_id`

```
        OutputToDataBlockHelper output_to_data_block_helper;
        u32 output_block_idx = output_data_blocks.size() - 1;
        std::vector<size_t>...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `block_index`

```
import :base_table_ref;
import :block_index;
import :load_meta;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `block_index_`

```
        output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(),
                                                    ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `block_offset`

```
            u16 block_id = segment_offset / DEFAULT_BLOCK_CAPACITY;
            u16 block_offset = segment_offset % DEFAULT_BLOCK_CAPACITY;
          ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `bm25_params`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `bm25_params_`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `bmw`

```
    // for comparison
    std::unique_ptr<DocIterator> bmw_iter{};
    std::unique_ptr<DocIterator> batch_iter{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `bmw_iter`

```
    // for comparison
    std::unique_ptr<DocIterator> bmw_iter{};
    std::unique_ptr<DocIterator> batch_iter{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `bmw_result`

```
    // compare
    auto bmw_result = GetFTSearchResult(query_iterators.bmw_iter);
    FTSearchResultType naive_result;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `bool`

```

bool PhysicalMatch::ExecuteInner(QueryContext *query_context, OperatorState *operator_state) {
    if (!common_query_filter_) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `both`

```
            if (!query_iterators.batch_iter || !query_iterators.naive_iter) {
                UnrecoverableError("batch_iter and naive_iter should be ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `break`

```
                // ok
                break;
            }
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `buffer_manager`

```
        output_block_ptr->Finalize();
        output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(),
              ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `build`

```
import :query_node;
import :query_builder;
import :doc_iterator;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## C

### `COLUMN_NAME_ROW_ID`

```
    result_names->emplace_back(COLUMN_NAME_SCORE);
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
    return result_names;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `COLUMN_NAME_SCORE`

```
    }
    result_names->emplace_back(COLUMN_NAME_SCORE);
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `CachedMatch`

```
    }
    auto cached_node = std::make_unique<CachedMatch>(query_ts, this);
    bool success = cache_mgr->AddCache(std::move(cached_node), std::move(d...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Clone`

```
    for (size_t i = 0; i < output_data_blocks.size(); ++i) {
        data_blocks[i] = output_data_blocks[i]->Clone();
    }
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `CommonQueryFilter`

```
                             const u32 top_n,
                             const std::shared_ptr<CommonQueryFilter> &common_query_filter,
            ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Conflict`

```
                if (!batch_next || !naive_next) {
                    LOG_ERROR("Conflict: batch_next and naive_next should be both true or both false...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `CreateQueryIterators`

```

QueryIterators CreateQueryIterators(QueryBuilder &query_builder,
                                    FullTextQueryContext &context,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `CreateSearch`

```
        context.early_term_algo_ = algo;
        auto iter = query_builder.CreateSearch(context);
        // iter is nullptr if fulltext index is pres...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `cache`

```
import :parse_fulltext_options;
import :result_cache_manager;
import :cached_match;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `cache_mgr`

```
    operator_state->SetComplete();
    ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
    if (cache_result_ && cach...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `cache_result`

```
    ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
    if (cache_result_ && cache_mgr != nullptr) {
        AddCach...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `cache_result_`

```
    ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
    if (cache_result_ && cache_mgr != nullptr) {
        AddCach...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `cached_match`

```
import :result_cache_manager;
import :cached_match;
import :filter_iterator;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `cached_node`

```
    }
    auto cached_node = std::make_unique<CachedMatch>(query_ts, this);
    bool success = cache_mgr->AddCache(std::move(cached_node), std::move(d...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `case`

```
        switch (algo) {
            case EarlyTermAlgo::kAuto:
            case EarlyTermAlgo::kNaive:
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `chrono`

```
    }
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::n...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_id`

```
        u32 output_block_idx = output_data_blocks.size() - 1;
        std::vector<size_t> &column_ids = base_table_ref_->column_ids_;
        size_t c...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_ids`

```
        u32 output_block_idx = output_data_blocks.size() - 1;
        std::vector<size_t> &column_ids = base_table_ref_->column_ids_;
        size_t c...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_ids_`

```
        u32 output_block_idx = output_data_blocks.size() - 1;
        std::vector<size_t> &column_ids = base_table_ref_->column_ids_;
        size_t c...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_index_reader`

```
import :physical_index_scan;
import :column_index_reader;
import :filter_value_type_classification;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_n`

```
        std::vector<size_t> &column_ids = base_table_ref_->column_ids_;
        size_t column_n = column_ids.size();
        u32 block_capacity = DEFA...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_names_`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    result_names->reserve(base_table_ref_->...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_types_`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result_types = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    result_type...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `column_vectors`

```
                    .AddOutputJobInfo(segment_id, block_id, column_ids[column_id], block_offset, output_block_idx, column_id, output_block_row_id);
  ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `common_analyzer`

```
import :filter_value_type_classification;
import :common_analyzer;
import :analyzer_pool;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `common_query_filter`

```
bool PhysicalMatch::ExecuteInner(QueryContext *query_context, OperatorState *operator_state) {
    if (!common_query_filter_) {
        UnrecoverableE...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `common_query_filter_`

```
bool PhysicalMatch::ExecuteInner(QueryContext *query_context, OperatorState *operator_state) {
    if (!common_query_filter_) {
        UnrecoverableE...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `compare`

```
    }
    // compare
    auto bmw_result = GetFTSearchResult(query_iterators.bmw_iter);
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `comparison`

```
    std::unique_ptr<DocIterator> query_iter{};
    // for comparison
    std::unique_ptr<DocIterator> bmw_iter{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `const`

```
                                    FullTextQueryContext &context,
                                    const EarlyTermAlgo early_term_algo,
          ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `context`

```
import :physical_match;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `count`

```
    struct FTSearchResultType {
        u32 result_count{};
        std::unique_ptr<float[]> score_result{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
        size_t column_n = column_ids.size();
        u32 block_capacity = DEFAULT_BLOCK_CAPACITY;
        u32 output_block_row_id = 0;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `DataBlock`

```

    // 4 populate result DataBlock
    // 4.1 prepare first output_data_block
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `DataType`

```
    auto OutputTypesPtr = GetOutputTypes();
    std::vector<std::shared_ptr<DataType>> &OutputTypes = *OutputTypesPtr;
    auto append_data_block = [&...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Debug`

```
        std::ostringstream oss;
        oss << "Debug Info: result mismatch at " << i << " : a: " << a << ", b: " << b << ", diff_percent: " << diff_p...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `DocID`

```
        }
        if (result_heap.AddResult(iter->Score(), iter->DocID())) {
            // update threshold
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `DocIterator`

```
struct QueryIterators {
    std::unique_ptr<DocIterator> query_iter{};
    // for comparison
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `data`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `data_block_array_`

```
    // 4.1 prepare first output_data_block
    auto &output_data_blocks = operator_state->data_block_array_;
    auto OutputTypesPtr = GetOutputTypes(...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `data_blocks`

```
    // 4.1 prepare first output_data_block
    auto &output_data_blocks = operator_state->data_block_array_;
    auto OutputTypesPtr = GetOutputTypes(...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `data_type`

```
import row_id;
import data_type;

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `default`

```
import :match_expression;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `default_values`

```
import :match_expression;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `diff_percent`

```
void ASSERT_FLOAT_EQ(const float bar, const u32 i, const float a, const float b) {
    const float diff_percent = std::abs(a - b) / std::max(std::abs(...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `doc_id`

```
                const auto naive_score = query_iterators.naive_iter->Score();
                const auto batch_doc_id = query_iterators.batch_iter->Do...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `doc_iterator`

```
import :query_builder;
import :doc_iterator;
import :logger;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `duration`

```
    }
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::n...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## E

### `EarlyTermAlgo`

```
                                    FullTextQueryContext &context,
                                    const EarlyTermAlgo early_term_algo,
          ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Execute`

```

u32 ExecuteFTSearch(DocIterator *iter, FullTextScoreResultHeap &result_heap) {
    u32 loop_cnt = 0;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ExecuteFTSearch`

```

u32 ExecuteFTSearch(DocIterator *iter, FullTextScoreResultHeap &result_heap) {
    u32 loop_cnt = 0;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ExecuteInner`

```

bool PhysicalMatch::ExecuteInner(QueryContext *query_context, OperatorState *operator_state) {
    if (!common_query_filter_) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `early_term_algo`

```
                                    FullTextQueryContext &context,
                                    const EarlyTermAlgo early_term_algo,
          ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `early_term_algo_`

```
        }
        context.early_term_algo_ = algo;
        auto iter = query_builder.CreateSearch(context);
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `else`

```
            }
        } else {
            // LOG_WARN("physical_match: iter is nullptr");
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `emplace_back`

```
        data_block->Init(OutputTypes);
        output_data_blocks.emplace_back(std::move(data_block));
    };
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `end_time`

```
    bool return_value = ExecuteInner(query_context, operator_state);
    auto end_time = std::chrono::high_resolution_clock::now();
    std::chrono::d...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `endl`

```
        std::ostringstream oss;
        oss << "Debug Info: result mismatch at " << i << " : a: " << a << ", b: " << b << ", diff_percent: " << diff_p...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `execute_start_time`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::now();
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `expression_evaluator`

```
import :column_vector;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `expression_state`

```
import :expression_evaluator;
import :expression_state;
import :base_expression;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## F

### `FTSearchResultType`

```
auto ExecuteFTSearch(const QueryIterators &query_iterators, const u32 topn) {
    struct FTSearchResultType {
        u32 result_count{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Filter`

```
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_features_option_, top_n_);
    full_...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `FilterQueryNode`

```
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_features_option_, top_n_);
    full_...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Finalize`

```
            if (output_block_row_id == block_capacity) {
                output_block_ptr->Finalize();
                append_data_block();
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Full`

```
QueryIterators CreateQueryIterators(QueryBuilder &query_builder,
                                    FullTextQueryContext &context,
                  ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `FullTextQueryContext`

```
QueryIterators CreateQueryIterators(QueryBuilder &query_builder,
                                    FullTextQueryContext &context,
                  ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `FullTextScoreResultHeap`

```

u32 ExecuteFTSearch(DocIterator *iter, FullTextScoreResultHeap &result_heap) {
    u32 loop_cnt = 0;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `FulltextSimilarity`

```
                             const f32 score_threshold,
                             const FulltextSimilarity ft_similarity,
                         ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `f32`

```
                             RankFeaturesOption &&rank_features_option,
                             const f32 score_threshold,
                      ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `failed`

```
    if (!success) {
        LOG_WARN(fmt::format("Add cache failed for query: {}", begin_ts));
    } else {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `false`

```
                if (!batch_next || !naive_next) {
                    LOG_ERROR("Conflict: batch_next and naive_next should be both true or both false...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `filter_duration`

```
        auto finish_filter_time = std::chrono::high_resolution_clock::now();
        std::chrono::duration<float, std::milli> filter_duration = finish...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `filter_iterator`

```
import :cached_match;
import :filter_iterator;
import :score_threshold_iterator;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `filter_value_type_classification`

```
import :column_index_reader;
import :filter_value_type_classification;
import :common_analyzer;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `finish_filter_time`

```
        bool try_result = common_query_filter_->TryFinishBuild();
        auto finish_filter_time = std::chrono::high_resolution_clock::now();
       ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `finish_init_query_builder_time`

```
    query_builder.Init(index_reader_);
    const auto finish_init_query_builder_time = std::chrono::high_resolution_clock::now();
    LOG_DEBUG(fmt::f...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `finish_query_builder_time`

```
    const auto query_iterators = CreateQueryIterators(query_builder, full_text_query_context, early_term_algo_, begin_threshold_, score_threshold_);
 ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `finish_query_time`

```
    const auto [result_count, score_result, row_id_result] = ExecuteFTSearch(query_iterators, top_n_);
    auto finish_query_time = std::chrono::high_...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `first`

```
    // 4 populate result DataBlock
    // 4.1 prepare first output_data_block
    auto &output_data_blocks = operator_state->data_block_array_;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `float`

```
                                    const EarlyTermAlgo early_term_algo,
                                    const float begin_threshold,
            ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `fmt`

```
                if (batch_doc_id != naive_doc_id) {
                    LOG_ERROR(fmt::format("doc_id mismatch between batch and naive: {} vs {}", bat...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `format`

```
            case EarlyTermAlgo::kCompare: {
                UnrecoverableError(std::format("{}: Wrong parameter!", function_name));
                br...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ft_similarity`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ft_similarity_`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `full`

```
import :term;
import :fulltext_score_result_heap;
import :physical_index_scan;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `full_text_query_context`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `fulltext`

```
import :term;
import :fulltext_score_result_heap;
import :physical_index_scan;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `fulltext_score_result_heap`

```
import :term;
import :fulltext_score_result_heap;
import :physical_index_scan;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `function_name`

```
                                    const float score_threshold) {
    auto get_iter = [&query_builder, &context, begin_threshold, score_threshold, fu...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## G

### `GetFTSearchResult`

```
    };
    auto GetFTSearchResult = [topn](const std::unique_ptr<DocIterator> &iter) {
        FTSearchResultType result;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `GetNewTxn`

```
                             const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) {
    NewTxn *new_txn = query_context->GetNewTxn();
  ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalMatch::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names = std::m...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `GetOutputTypes`

```
    auto &output_data_blocks = operator_state->data_block_array_;
    auto OutputTypesPtr = GetOutputTypes();
    std::vector<std::shared_ptr<DataType...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `GetResultSize`

```
        result_heap.Sort();
        result.result_count = result_heap.GetResultSize();
        return result;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `GetScoreThreshold`

```
            // update threshold
            iter->UpdateScoreThreshold(result_heap.GetScoreThreshold());
        }
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `get`

```
                                    const float score_threshold) {
    auto get_iter = [&query_builder, &context, begin_threshold, score_threshold, fu...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `get_iter`

```
                                    const float score_threshold) {
    auto get_iter = [&query_builder, &context, begin_threshold, score_threshold, fu...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## H

### `high_resolution_clock`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::now();
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `highlighter`

```
import :knn_filter;
import :highlighter;
import :parse_fulltext_options;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `IndexReader`

```
                             std::shared_ptr<MatchExpression> match_expr,
                             std::shared_ptr<IndexReader> index_reader,
    ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Info`

```
        std::ostringstream oss;
        oss << "Debug Info: result mismatch at " << i << " : a: " << a << ", b: " << b << ", diff_percent: " << diff_p...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Init`

```
    QueryBuilder query_builder(base_table_ref_->table_info_);
    query_builder.Init(index_reader_);
    const auto finish_init_query_builder_time = s...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `i64`

```

std::string PhysicalMatch::ToString(i64 &space) const {
    std::string arrow_str;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `import`

```

import :physical_match;
import :query_context;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `index`

```
import :base_table_ref;
import :block_index;
import :load_meta;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `index_defines`

```
import :status;
import :index_defines;
import :query_node;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `index_reader`

```
import :physical_index_scan;
import :column_index_reader;
import :filter_value_type_classification;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `index_reader_`

```
    QueryBuilder query_builder(base_table_ref_->table_info_);
    query_builder.Init(index_reader_);
    const auto finish_init_query_builder_time = s...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_match.impl;

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_match.impl;

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :value;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `iter`

```
import :query_builder;
import :doc_iterator;
import :logger;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `iterator`

```
import :query_builder;
import :doc_iterator;
import :logger;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `knn_filter`

```
import :roaring_bitmap;
import :knn_filter;
import :highlighter;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `LOG_DEBUG`

```
    if (!iter) {
        LOG_DEBUG("iter is nullptr");
        return loop_cnt;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `LOG_ERROR`

```
        oss << "Debug Info: result mismatch at " << i << " : a: " << a << ", b: " << b << ", diff_percent: " << diff_percent << std::endl;
        LOG...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `LOG_INFO`

```
    } else {
        LOG_INFO(fmt::format("Add cache success for query: {}", begin_ts));
    }
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `LOG_WARN`

```
        } else {
            // LOG_WARN("physical_match: iter is nullptr");
        }
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `LoadMeta`

```
                             const u64 match_table_index,
                             std::shared_ptr<std::vector<LoadMeta>> load_metas,
            ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `LogicalType`

```
    }
    result_types->emplace_back(std::make_shared<DataType>(LogicalType::kFloat));
    result_types->emplace_back(std::make_shared<DataType>(Logic...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `likely`

```
        ++loop_cnt;
        if (!(iter->Next())) [[unlikely]] {
            break;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `load_meta`

```
import :block_index;
import :load_meta;
import :status;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `load_metas`

```
                             const u64 match_table_index,
                             std::shared_ptr<std::vector<LoadMeta>> load_metas,
            ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `logger`

```
import :doc_iterator;
import :logger;
import :analyzer;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import search_options;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `loop_cnt`

```
u32 ExecuteFTSearch(DocIterator *iter, FullTextScoreResultHeap &result_heap) {
    u32 loop_cnt = 0;
    // iter is nullptr if fulltext index is prese...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## M

### `MakeFloat`

```
            }
            Value v = Value::MakeFloat(score_result[output_id]);
            output_block_ptr->column_vectors[column_id++]->AppendValue(...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `MakeUniquePtr`

```
    auto append_data_block = [&]() {
        auto data_block = DataBlock::MakeUniquePtr();
        data_block->Init(OutputTypes);
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `MatchCount`

```
                const auto naive_doc_id = query_iterators.naive_iter->DocID();
                const auto batch_match_count = query_iterators.batch_it...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `MatchExpression`

```
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std::shared_ptr<MatchExpression> match_expr,
 ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `MinimumShouldMatchOption`

```
                             const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                             MinimumShouldMatchOption &&mi...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> PhysicalMatch::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names = std::ma...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `make_unique`

```
            if (score_threshold > 0.0f) {
                auto new_iter = std::make_unique<ScoreThresholdIterator>(std::move(iter), score_threshold);
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
        FTSearchResultType result;
        result.score_result = std::make_unique_for_overwrite<float[]>(topn);
        result.row_id_result = std::ma...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `match`

```

module infinity_core:physical_match.impl;

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `match_expr`

```
import :base_expression;
import :match_expression;
import :default_values;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `match_expr_`

```
    : PhysicalOperator(PhysicalOperatorType::kMatch, nullptr, nullptr, id, std::move(load_metas), cache_result), table_index_(match_table_index),
    ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `match_expression`

```
import :base_expression;
import :match_expression;
import :default_values;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `match_table_index`

```
                             const BM25Params &bm25_params,
                             const u64 match_table_index,
                             std...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `max`

```
        if (iter) {
            iter->UpdateScoreThreshold(std::max(begin_threshold, score_threshold));
            if (score_threshold > 0.0f) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `max_commit_ts_`

```
    TableInfo *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
    std::v...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `maybe_unused`

```
        FullTextScoreResultHeap result_heap(topn, result.score_result.get(), result.row_id_result.get());
        [[maybe_unused]] const auto loop_cnt...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `milli`

```
    }
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::n...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `min`

```
    }
    for (u32 i = 0; i < std::min(bmw_result.result_count, naive_result.result_count); ++i) {
        ASSERT_FLOAT_EQ(1e-4, i, bmw_result.score_r...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `minimum_should_match_option`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `minimum_should_match_option_`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `mismatch`

```
        std::ostringstream oss;
        oss << "Debug Info: result mismatch at " << i << " : a: " << a << ", b: " << b << ", diff_percent: " << diff_p...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `move`

```
            if (score_threshold > 0.0f) {
                auto new_iter = std::make_unique<ScoreThresholdIterator>(std::move(iter), score_threshold);
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## N

### `NewTxn`

```
                             const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) {
    NewTxn *new_txn = query_context->GetNewTxn();
  ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Next`

```
        ++loop_cnt;
        if (!(iter->Next())) [[unlikely]] {
            break;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `naive`

```
    std::unique_ptr<DocIterator> batch_iter{};
    std::unique_ptr<DocIterator> naive_iter{};
};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `naive_doc_id`

```
                const auto batch_doc_id = query_iterators.batch_iter->DocID();
                const auto naive_doc_id = query_iterators.naive_iter->D...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `naive_iter`

```
    std::unique_ptr<DocIterator> batch_iter{};
    std::unique_ptr<DocIterator> naive_iter{};
};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `naive_match_count`

```
                const auto batch_match_count = query_iterators.batch_iter->MatchCount();
                const auto naive_match_count = query_iterator...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `naive_next`

```
                const auto batch_next = query_iterators.batch_iter->Next();
                const auto naive_next = query_iterators.naive_iter->Next()...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `naive_result`

```
    auto bmw_result = GetFTSearchResult(query_iterators.bmw_iter);
    FTSearchResultType naive_result;
    {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `naive_score`

```
                const auto batch_score = query_iterators.batch_iter->Score();
                const auto naive_score = query_iterators.naive_iter->Sco...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `new_iter`

```
            if (score_threshold > 0.0f) {
                auto new_iter = std::make_unique<ScoreThresholdIterator>(std::move(iter), score_threshold);
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `new_txn`

```
import :score_threshold_iterator;
import :new_txn;

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `next`

```
            while (true) {
                const auto batch_next = query_iterators.batch_iter->Next();
                const auto naive_next = query_i...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `now`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::now();
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `nullptr`

```
        auto iter = query_builder.CreateSearch(context);
        // iter is nullptr if fulltext index is present but there's no data
        if (iter)...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMatch::ExecuteInner(QueryContext *query_context, OperatorState *operator_state) {
    if (!common_query_filter_) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Output`

```
    auto &output_data_blocks = operator_state->data_block_array_;
    auto OutputTypesPtr = GetOutputTypes();
    std::vector<std::shared_ptr<DataType...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `OutputToDataBlock`

```
    {
        OutputToDataBlockHelper output_to_data_block_helper;
        u32 output_block_idx = output_data_blocks.size() - 1;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `OutputToDataBlockHelper`

```
    {
        OutputToDataBlockHelper output_to_data_block_helper;
        u32 output_block_idx = output_data_blocks.size() - 1;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `OutputTypes`

```
    auto &output_data_blocks = operator_state->data_block_array_;
    auto OutputTypesPtr = GetOutputTypes();
    std::vector<std::shared_ptr<DataType...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `OutputTypesPtr`

```
    auto &output_data_blocks = operator_state->data_block_array_;
    auto OutputTypesPtr = GetOutputTypes();
    std::vector<std::shared_ptr<DataType...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `oss`

```
    if (diff_percent > bar) {
        std::ostringstream oss;
        oss << "Debug Info: result mismatch at " << i << " : a: " << a << ", b: " << b <...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ostringstream`

```
    if (diff_percent > bar) {
        std::ostringstream oss;
        oss << "Debug Info: result mismatch at " << i << " : a: " << a << ", b: " << b <...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `output`

```
    // 4 populate result DataBlock
    // 4.1 prepare first output_data_block
    auto &output_data_blocks = operator_state->data_block_array_;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `output_block_idx`

```
        OutputToDataBlockHelper output_to_data_block_helper;
        u32 output_block_idx = output_data_blocks.size() - 1;
        std::vector<size_t>...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `output_block_ptr`

```
        u32 output_block_row_id = 0;
        DataBlock *output_block_ptr = output_data_blocks.back().get();

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `output_block_row_id`

```
        u32 block_capacity = DEFAULT_BLOCK_CAPACITY;
        u32 output_block_row_id = 0;
        DataBlock *output_block_ptr = output_data_blocks.bac...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `output_data_block`

```
    // 4 populate result DataBlock
    // 4.1 prepare first output_data_block
    auto &output_data_blocks = operator_state->data_block_array_;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `output_data_blocks`

```
    // 4.1 prepare first output_data_block
    auto &output_data_blocks = operator_state->data_block_array_;
    auto OutputTypesPtr = GetOutputTypes(...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `output_id`

```

        for (u32 output_id = 0; output_id < result_count; ++output_id) {
            if (output_block_row_id == block_capacity) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `output_to_data_block_helper`

```
    {
        OutputToDataBlockHelper output_to_data_block_helper;
        u32 output_block_idx = output_data_blocks.size() - 1;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## P

### `Part`

```
    const auto finish_query_builder_time = std::chrono::high_resolution_clock::now();
    LOG_DEBUG(fmt::format("PhysicalMatch Part 2: Build Query ite...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `PhysicalMatch`

```

bool PhysicalMatch::ExecuteInner(QueryContext *query_context, OperatorState *operator_state) {
    if (!common_query_filter_) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `PhysicalOperator`

```
                             const bool cache_result)
    : PhysicalOperator(PhysicalOperatorType::kMatch, nullptr, nullptr, id, std::move(load_metas)...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                             const bool cache_result)
    : PhysicalOperator(PhysicalOperatorType::kMatch, nullptr, nullptr, id, std::move(load_metas)...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Prepare`

```
        std::chrono::duration<float, std::milli> filter_duration = finish_filter_time - start_time;
        LOG_DEBUG(fmt::format("PhysicalMatch Prepa...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `parameter`

```
            case EarlyTermAlgo::kCompare: {
                UnrecoverableError(std::format("{}: Wrong parameter!", function_name));
                br...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `parse_fulltext_options`

```
import :highlighter;
import :parse_fulltext_options;
import :result_cache_manager;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `physical_index_scan`

```
import :fulltext_score_result_heap;
import :physical_index_scan;
import :column_index_reader;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `physical_match`

```

module infinity_core:physical_match.impl;

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `populate`

```

    // 4 populate result DataBlock
    // 4.1 prepare first output_data_block
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `prepare`

```
    // 4 populate result DataBlock
    // 4.1 prepare first output_data_block
    auto &output_data_blocks = operator_state->data_block_array_;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `present`

```
        auto iter = query_builder.CreateSearch(context);
        // iter is nullptr if fulltext index is present but there's no data
        if (iter)...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## Q

### `Query`

```

struct QueryIterators {
    std::unique_ptr<DocIterator> query_iter{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `QueryBuilder`

```

QueryIterators CreateQueryIterators(QueryBuilder &query_builder,
                                    FullTextQueryContext &context,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `QueryContext`

```
QueryIterators CreateQueryIterators(QueryBuilder &query_builder,
                                    FullTextQueryContext &context,
                  ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `QueryIterators`

```

struct QueryIterators {
    std::unique_ptr<DocIterator> query_iter{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `QueryNode`

```
    const auto execute_start_time = std::chrono::high_resolution_clock::now();
    // 1. build QueryNode tree
    QueryBuilder query_builder(base_tabl...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query`

```
import :physical_match;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query_builder`

```
import :query_node;
import :query_builder;
import :doc_iterator;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query_context`

```
import :physical_match;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query_iter`

```
struct QueryIterators {
    std::unique_ptr<DocIterator> query_iter{};
    // for comparison
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query_iterators`

```
    };
    QueryIterators query_iterators;
    switch (early_term_algo) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query_node`

```
import :index_defines;
import :query_node;
import :query_builder;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query_tree`

```
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_features_option_, top_n_);
    full_...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query_tree_`

```
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_features_option_, top_n_);
    full_...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `query_ts`

```
    TableInfo *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
    std::v...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## R

### `RankFeaturesOption`

```
                             MinimumShouldMatchOption &&minimum_should_match_option,
                             RankFeaturesOption &&rank_features_o...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ResultCacheManager`

```
    operator_state->SetComplete();
    ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
    if (cache_result_ && cach...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `RowID`

```
        std::unique_ptr<float[]> score_result{};
        std::unique_ptr<RowID[]> row_id_result{};
    };
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `rank_features_option`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `rank_features_option_`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ready`

```
        if (!try_result) {
            // not ready, abort and wait for next time
            return true;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `result`

```
import :term;
import :fulltext_score_result_heap;
import :physical_index_scan;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `result_cache_manager`

```
import :parse_fulltext_options;
import :result_cache_manager;
import :cached_match;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `result_count`

```
    struct FTSearchResultType {
        u32 result_count{};
        std::unique_ptr<float[]> score_result{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `result_heap`

```
import :term;
import :fulltext_score_result_heap;
import :physical_index_scan;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `result_names`

```
std::shared_ptr<std::vector<std::string>> PhysicalMatch::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names = std::ma...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `result_types`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalMatch::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<DataTy...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `return`

```
        }
        return iter;
    };
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `return_value`

```
    }
    bool return_value = ExecuteInner(query_context, operator_state);
    auto end_time = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :analyzer_pool;
import :roaring_bitmap;
import :knn_filter;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `row_id`

```
import search_options;
import row_id;
import data_type;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `row_id_result`

```
        std::unique_ptr<float[]> score_result{};
        std::unique_ptr<RowID[]> row_id_result{};
    };
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## S

### `Score`

```
        if (iter) {
            iter->UpdateScoreThreshold(std::max(begin_threshold, score_threshold));
            if (score_threshold > 0.0f) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ScoreThresholdIterator`

```
            if (score_threshold > 0.0f) {
                auto new_iter = std::make_unique<ScoreThresholdIterator>(std::move(iter), score_threshold);
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `SetComplete`

```
    }
    operator_state->SetComplete();
    ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Size`

```
        result_heap.Sort();
        result.result_count = result_heap.GetResultSize();
        return result;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Sort`

```
        [[maybe_unused]] const auto loop_cnt = ExecuteFTSearch(iter.get(), result_heap);
        result_heap.Sort();
        result.result_count = res...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `score`

```
import :term;
import :fulltext_score_result_heap;
import :physical_index_scan;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `score_result`

```
import :term;
import :fulltext_score_result_heap;
import :physical_index_scan;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `score_threshold`

```
import :filter_iterator;
import :score_threshold_iterator;
import :new_txn;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `score_threshold_`

```
import :filter_iterator;
import :score_threshold_iterator;
import :new_txn;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `score_threshold_iterator`

```
import :filter_iterator;
import :score_threshold_iterator;
import :new_txn;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `search`

```
import logical_type;
import search_options;
import row_id;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `search_options`

```
import logical_type;
import search_options;
import row_id;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `segment_id`

```
            const RowID &row_id = row_id_result[output_id];
            u32 segment_id = row_id.segment_id_;
            u32 segment_offset = row_id.s...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `segment_id_`

```
            const RowID &row_id = row_id_result[output_id];
            u32 segment_id = row_id.segment_id_;
            u32 segment_offset = row_id.s...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `segment_offset`

```
            u32 segment_id = row_id.segment_id_;
            u32 segment_offset = row_id.segment_offset_;
            u16 block_id = segment_offset / ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `segment_offset_`

```
            u32 segment_id = row_id.segment_id_;
            u32 segment_offset = row_id.segment_offset_;
            u16 block_id = segment_offset / ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `shared_ptr`

```
    auto OutputTypesPtr = GetOutputTypes();
    std::vector<std::shared_ptr<DataType>> &OutputTypes = *OutputTypesPtr;
    auto append_data_block = [&...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `should`

```
            if (!query_iterators.batch_iter || !query_iterators.naive_iter) {
                UnrecoverableError("batch_iter and naive_iter should be ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `size`

```
        OutputToDataBlockHelper output_to_data_block_helper;
        u32 output_block_idx = output_data_blocks.size() - 1;
        std::vector<size_t>...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `size_t`

```
        u32 output_block_idx = output_data_blocks.size() - 1;
        std::vector<size_t> &column_ids = base_table_ref_->column_ids_;
        size_t c...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `start_time`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::now();
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `static_cast`

```
    LOG_DEBUG(fmt::format("PhysicalMatch 1: Init QueryBuilder time: {} ms",
                          static_cast<TimeDurationType>(finish_init_query_...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `status`

```
import :load_meta;
import :status;
import :index_defines;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `storage`

```
        output_block_ptr->Finalize();
        output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(),
              ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `string`

```
    if (diff_percent > bar) {
        std::ostringstream oss;
        oss << "Debug Info: result mismatch at " << i << " : a: " << a << ", b: " << b <...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `struct`

```

struct QueryIterators {
    std::unique_ptr<DocIterator> query_iter{};
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `success`

```
    auto cached_node = std::make_unique<CachedMatch>(query_ts, this);
    bool success = cache_mgr->AddCache(std::move(cached_node), std::move(data_bl...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `switch`

```
    auto get_iter = [&query_builder, &context, begin_threshold, score_threshold, function_name = __func__](const EarlyTermAlgo algo) {
        switch ...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## T

### `Table`

```
PhysicalMatch::PhysicalMatch(const u64 id,
                             std::shared_ptr<BaseTableRef> base_table_ref,
                             std...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `TableInfo`

```

    TableInfo *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `TimeDurationType`

```
    }
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::n...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `ToString`

```
                if (batch_doc_id != naive_doc_id) {
                    LOG_ERROR(fmt::format("doc_id mismatch between batch and naive: {} vs {}", bat...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `TryFinishBuild`

```
    {
        bool try_result = common_query_filter_->TryFinishBuild();
        auto finish_filter_time = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `table_index_`

```
                             const bool cache_result)
    : PhysicalOperator(PhysicalOperatorType::kMatch, nullptr, nullptr, id, std::move(load_metas)...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `table_info`

```
    // 1. build QueryNode tree
    QueryBuilder query_builder(base_table_ref_->table_info_);
    query_builder.Init(index_reader_);
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `table_info_`

```
    // 1. build QueryNode tree
    QueryBuilder query_builder(base_table_ref_->table_info_);
    query_builder.Init(index_reader_);
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `table_name_`

```
    }
    std::string res = fmt::format("{} Table: {}, {}", arrow_str, *(base_table_ref_->table_info_->table_name_), match_expr_->ToString());
    ret...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `term`

```
import :analyzer;
import :term;
import :fulltext_score_result_heap;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `text`

```
import :physical_match;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `there`

```
        auto iter = query_builder.CreateSearch(context);
        // iter is nullptr if fulltext index is present but there's no data
        if (iter)...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `threshold`

```
import :filter_iterator;
import :score_threshold_iterator;
import :new_txn;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `time`

```
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::now();
...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `top_n`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `top_n_`

```
    // 2 build query iterator
    FullTextQueryContext full_text_query_context(ft_similarity_, bm25_params_, minimum_should_match_option_, rank_featur...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `topn`

```

auto ExecuteFTSearch(const QueryIterators &query_iterators, const u32 topn) {
    struct FTSearchResultType {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `tree`

```
    const auto execute_start_time = std::chrono::high_resolution_clock::now();
    // 1. build QueryNode tree
    QueryBuilder query_builder(base_tabl...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `true`

```
    }
    while (true) {
        ++loop_cnt;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `try_result`

```
    {
        bool try_result = common_query_filter_->TryFinishBuild();
        auto finish_filter_time = std::chrono::high_resolution_clock::now();
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `UnrecoverableError`

```
            case EarlyTermAlgo::kCompare: {
                UnrecoverableError(std::format("{}: Wrong parameter!", function_name));
                br...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `UpdateScoreThreshold`

```
        if (iter) {
            iter->UpdateScoreThreshold(std::max(begin_threshold, score_threshold));
            if (score_threshold > 0.0f) {
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `u16`

```
            u32 segment_offset = row_id.segment_offset_;
            u16 block_id = segment_offset / DEFAULT_BLOCK_CAPACITY;
            u16 block_off...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `u32`

```

void ASSERT_FLOAT_EQ(const float bar, const u32 i, const float a, const float b) {
    const float diff_percent = std::abs(a - b) / std::max(std::abs...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `u64`

```

PhysicalMatch::PhysicalMatch(const u64 id,
                             std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `unique_ptr`

```
struct QueryIterators {
    std::unique_ptr<DocIterator> query_iter{};
    // for comparison
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `unlikely`

```
        ++loop_cnt;
        if (!(iter->Next())) [[unlikely]] {
            break;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `update`

```
        if (result_heap.AddResult(iter->Score(), iter->DocID())) {
            // update threshold
            iter->UpdateScoreThreshold(result_heap....
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `using`

```
    }
    using TimeDurationType = std::chrono::duration<float, std::milli>;
    const auto execute_start_time = std::chrono::high_resolution_clock::n...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## V

### `Value`

```
            }
            Value v = Value::MakeFloat(score_result[output_id]);
            output_block_ptr->column_vectors[column_id++]->AppendValue(...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `value`

```
import :match_expression;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `void`

```

void ASSERT_FLOAT_EQ(const float bar, const u32 i, const float a, const float b) {
    const float diff_percent = std::abs(a - b) / std::max(std::abs...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `Wrong`

```
            case EarlyTermAlgo::kCompare: {
                UnrecoverableError(std::format("{}: Wrong parameter!", function_name));
                br...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `wait`

```
        if (!try_result) {
            // not ready, abort and wait for next time
            return true;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `while`

```
    }
    while (true) {
        ++loop_cnt;
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
