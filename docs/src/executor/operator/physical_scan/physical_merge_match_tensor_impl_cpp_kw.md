# Keywords Index: physical_merge_match_tensor_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_merge_match_tensor_impl.cpp`
**Total Keywords:** 243

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Add`

```
        if (cache_result_ && cache_mgr != nullptr) {
            AddCache(query_context, cache_mgr, operator_state->data_block_array_);
        }
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `AddCache`

```
        if (cache_result_ && cache_mgr != nullptr) {
            AddCache(query_context, cache_mgr, operator_state->data_block_array_);
        }
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `AppendWith`

```
                auto [_, block_idx, block_offset] = new_result_ids[id];
                block_to_append->AppendWith(get_block_ptr(block_idx), block_of...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `accumulate`

```
    u32 input_result_count =
        std::accumulate(input_data_block_array.begin(), input_data_block_array.end(), 0, [](u32 sum, const auto &data_blo...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `assume`

```
        const u32 middle_block_cnt = middle_data_block_array.size();
        // assume that middle and input are both valid
        auto choose_middle...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `auto`

```
bool PhysicalMergeMatchTensor::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_tensor_op_state = static_ca...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `BaseExpression`

```
                                                   std::shared_ptr<MatchTensorExpression> match_tensor_expr,
                                         ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `BaseTableRef`

```
                                                   const u64 table_index,
                                                   std::shared_ptr<BaseTable...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `BeginTS`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `base_table_ref`

```
                                                   const u64 table_index,
                                                   std::shared_ptr<BaseTable...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `base_table_ref_`

```
    : PhysicalOperator(PhysicalOperatorType::kMergeMatchTensor, std::move(left), nullptr, id, load_metas, cache_result), table_index_(table_index),
  ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `begin`

```
    u32 input_result_count =
        std::accumulate(input_data_block_array.begin(), input_data_block_array.end(), 0, [](u32 sum, const auto &data_blo...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `begin_ts`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `block`

```
import :default_values;
import :data_block;
import :value;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `block_id`

```
    u32 left_row_cnt_ = 0;
    u32 block_id_ = 0;
    u32 block_offset_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `block_id_`

```
    u32 left_row_cnt_ = 0;
    u32 block_id_ = 0;
    u32 block_offset_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `block_idx`

```
            for (u32 id = start_id; id < end_id; ++id) {
                auto [_, block_idx, block_offset] = new_result_ids[id];
                block...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `block_offset`

```
    u32 block_id_ = 0;
    u32 block_offset_ = 0;
    VectorBlockRawIndex() = default;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `block_offset_`

```
    u32 block_id_ = 0;
    u32 block_offset_ = 0;
    VectorBlockRawIndex() = default;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `block_to_append`

```
        for (u32 block_id = 0; block_id < new_result_block_cnt; ++block_id) {
            auto block_to_append = DataBlock::MakeUniquePtr();
         ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `bool`

```
    }
    explicit operator bool() const { return left_row_cnt_ > 0; }
};
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `both`

```
        const u32 middle_block_cnt = middle_data_block_array.size();
        // assume that middle and input are both valid
        auto choose_middle...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `buffer_manager`

```
import :infinity_exception;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `CachedMatchTensorScan`

```
    }
    auto cached_node = std::make_unique<CachedMatchTensorScan>(query_ts, this);
    bool success = cache_mgr->AddCache(std::move(cached_node), s...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Clone`

```
    for (size_t i = 0; i < output_data_blocks.size(); ++i) {
        data_blocks[i] = output_data_blocks[i]->Clone();
    }
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `cache`

```
import :column_vector;
import :cached_match_scan;
import :result_cache_manager;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `cache_mgr`

```

        ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
        if (cache_result_ && cache_mgr != nullptr) {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `cache_result`

```
                                                   std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                                ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `cache_result_`

```
        ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
        if (cache_result_ && cache_mgr != nullptr) {
       ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `cached_match_scan`

```
import :column_vector;
import :cached_match_scan;
import :result_cache_manager;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `cached_node`

```
    }
    auto cached_node = std::make_unique<CachedMatchTensorScan>(query_ts, this);
    bool success = cache_mgr->AddCache(std::move(cached_node), s...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `choose_middle`

```
        // assume that middle and input are both valid
        auto choose_middle = [&](const VectorBlockRawIndex &middle, const VectorBlockRawIndex &...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `clear`

```
    }
    input_data_block_array.clear();
    if (operator_state->input_complete_) {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `column_vector`

```
import :value;
import :column_vector;
import :cached_match_scan;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `column_vectors`

```
                const float *middle_val_ptr =
                    reinterpret_cast<const float *>(middle_data_block_array[middle.block_id_]->column_ve...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `complete`

```
    auto *merge_match_tensor_op_state = static_cast<MergeMatchTensorOperatorState *>(operator_state);
    if (merge_match_tensor_op_state->input_compl...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `const`

```
    }
    explicit operator bool() const { return left_row_cnt_ > 0; }
};
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
            --left_row_cnt_;
            if (++block_offset_ == DEFAULT_BLOCK_CAPACITY) {
                ++block_id_;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `DataBlock`

```
        // 2. update middle_data_block_array
        std::vector<std::unique_ptr<DataBlock>> new_middle_data_block_array;
        new_middle_data_bloc...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `data`

```
import :default_values;
import :data_block;
import :value;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `data_block`

```
import :default_values;
import :data_block;
import :value;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `data_block_array_`

```
void PhysicalMergeMatchTensor::ExecuteInner(QueryContext *query_context, MergeMatchTensorOperatorState *operator_state) const {
    auto &output_data_...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `data_blocks`

```
    }
    auto &input_data_block_array = operator_state->input_data_blocks_;
    if (input_data_block_array.empty()) {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `default`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `default_values`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalMergeMatchTensor::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_tensor_op_state = static_c...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `ExecuteInner`

```
    }
    ExecuteInner(query_context, merge_match_tensor_op_state);
    return true;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Expected`

```
size_t PhysicalMergeMatchTensor::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchTensor?");
    return 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `else`

```
        middle_result_count = input_result_count;
    } else {
        // merge sort by score, and keep topn
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `empty`

```
    auto &output_data_block_array = operator_state->data_block_array_;
    if (!output_data_block_array.empty()) {
        UnrecoverableError("output ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `end`

```
    u32 input_result_count =
        std::accumulate(input_data_block_array.begin(), input_data_block_array.end(), 0, [](u32 sum, const auto &data_blo...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `end_id`

```
            const u32 start_id = block_id * DEFAULT_BLOCK_CAPACITY;
            const u32 end_id = std::min(new_result_cnt, start_id + u32(DEFAULT_BLO...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `explicit`

```
    }
    explicit operator bool() const { return left_row_cnt_ > 0; }
};
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## F

### `Finalize`

```
            }
            block_to_append->Finalize();
            new_middle_data_block_array.push_back(std::move(block_to_append));
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `failed`

```
    if (!success) {
        LOG_WARN(fmt::format("Add cache failed for query: {}", begin_ts));
    } else {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `false`

```
            if (!middle) {
                return false;
            } else if (!input) {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `filter_expression`

```
                                                   std::shared_ptr<MatchTensorExpression> match_tensor_expr,
                                         ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `filter_expression_`

```
    : PhysicalOperator(PhysicalOperatorType::kMergeMatchTensor, std::move(left), nullptr, id, load_metas, cache_result), table_index_(table_index),
  ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `first`

```
    if (middle_data_block_array.empty()) {
        // first input
        middle_data_block_array = std::move(input_data_block_array);
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `float`

```
            } else {
                const float *middle_val_ptr =
                    reinterpret_cast<const float *>(middle_data_block_array[middle....
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `fmt`

```
    if (!success) {
        LOG_WARN(fmt::format("Add cache failed for query: {}", begin_ts));
    } else {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `format`

```
    if (!success) {
        LOG_WARN(fmt::format("Add cache failed for query: {}", begin_ts));
    } else {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## G

### `GetNewTxn`

```
                                        const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) const {
    NewTxn *new_txn = query_context...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `GetOutputTypes`

```
    }
    const auto output_type_ptr = GetOutputTypes();
    const u32 score_column_idx = output_type_ptr->size() - 2;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `get`

```
        };
        // 1. get merged topn ids
        auto new_result_ids = std::make_unique_for_overwrite<VectorBlockRawIndex[]>(new_result_cnt);
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `get_block_ptr`

```
        new_middle_data_block_array.reserve(new_result_block_cnt);
        auto get_block_ptr = [&](const u32 block_id) -> DataBlock * {
            i...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Init`

```

void PhysicalMergeMatchTensor::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Input`

```
    if (merge_match_tensor_op_state->input_complete_) {
        LOG_TRACE("PhysicalMergeMatchTensor::Input is complete");
    }
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `ids`

```
        };
        // 1. get merged topn ids
        auto new_result_ids = std::make_unique_for_overwrite<VectorBlockRawIndex[]>(new_result_cnt);
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `import`

```

import :physical_merge_match_tensor;
import :query_context;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `index_options`

```
                                                   const u32 topn,
                                                   const std::shared_ptr<MatchTenso...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `index_options_`

```
      base_table_ref_(std::move(base_table_ref)), match_tensor_expr_(std::move(match_tensor_expr)), filter_expression_(std::move(filter_expression)),
...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_merge_match_tensor.impl;

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_merge_match_tensor.impl;

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :buffer_manager;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `input`

```
    auto *merge_match_tensor_op_state = static_cast<MergeMatchTensorOperatorState *>(operator_state);
    if (merge_match_tensor_op_state->input_compl...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `input_complete_`

```
    auto *merge_match_tensor_op_state = static_cast<MergeMatchTensorOperatorState *>(operator_state);
    if (merge_match_tensor_op_state->input_compl...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `input_data_block_array`

```
    }
    auto &input_data_block_array = operator_state->input_data_blocks_;
    if (input_data_block_array.empty()) {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `input_data_blocks_`

```
    }
    auto &input_data_block_array = operator_state->input_data_blocks_;
    if (input_data_block_array.empty()) {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `input_id`

```
        {
            VectorBlockRawIndex middle_id(middle_result_count, 0, 0), input_id(input_result_count, middle_block_cnt, 0);
            for (u3...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `input_result_count`

```
    auto &middle_result_count = operator_state->middle_result_count_;
    u32 input_result_count =
        std::accumulate(input_data_block_array.begi...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `input_val_ptr`

```
                    reinterpret_cast<const float *>(middle_data_block_array[middle.block_id_]->column_vectors[score_column_idx]->data());
            ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `keep`

```
    } else {
        // merge sort by score, and keep topn
        const u32 topn = topn_;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `LOG_INFO`

```
    } else {
        LOG_INFO(fmt::format("Add cache success for query: {}", begin_ts));
    }
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (merge_match_tensor_op_state->input_complete_) {
        LOG_TRACE("PhysicalMergeMatchTensor::Input is complete");
    }
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (!success) {
        LOG_WARN(fmt::format("Add cache failed for query: {}", begin_ts));
    } else {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `LoadMeta`

```
                                                   const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                                ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `left`

```
struct VectorBlockRawIndex {
    u32 left_row_cnt_ = 0;
    u32 block_id_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `left_row_cnt`

```
struct VectorBlockRawIndex {
    u32 left_row_cnt_ = 0;
    u32 block_id_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `left_row_cnt_`

```
struct VectorBlockRawIndex {
    u32 left_row_cnt_ = 0;
    u32 block_id_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `load_metas`

```
                                                   const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                                ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `logger`

```
import :operator_state;
import :logger;
import :status;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```
        for (u32 block_id = 0; block_id < new_result_block_cnt; ++block_id) {
            auto block_to_append = DataBlock::MakeUniquePtr();
         ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `MatchTensorExpression`

```
                                                   std::shared_ptr<BaseTableRef> base_table_ref,
                                                   st...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `MatchTensorScanIndexOptions`

```
                                                   const u32 topn,
                                                   const std::shared_ptr<MatchTenso...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `MergeMatchTensorOperatorState`

```
bool PhysicalMergeMatchTensor::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_tensor_op_state = static_ca...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `make_unique`

```
        // 1. get merged topn ids
        auto new_result_ids = std::make_unique_for_overwrite<VectorBlockRawIndex[]>(new_result_cnt);
        {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
        // 1. get merged topn ids
        auto new_result_ids = std::make_unique_for_overwrite<VectorBlockRawIndex[]>(new_result_cnt);
        {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `match_tensor_expr`

```
                                                   std::shared_ptr<BaseTableRef> base_table_ref,
                                                   st...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `match_tensor_expr_`

```
    : PhysicalOperator(PhysicalOperatorType::kMergeMatchTensor, std::move(left), nullptr, id, load_metas, cache_result), table_index_(table_index),
  ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `max_commit_ts_`

```
    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
    std::vector...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `merge`

```

module infinity_core:physical_merge_match_tensor.impl;

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `merge_match_tensor_op_state`

```
bool PhysicalMergeMatchTensor::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_tensor_op_state = static_ca...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `merged`

```
        };
        // 1. get merged topn ids
        auto new_result_ids = std::make_unique_for_overwrite<VectorBlockRawIndex[]>(new_result_cnt);
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `meta_info`

```
import :result_cache_manager;
import :meta_info;
import :new_txn;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `middle`

```
    const u32 score_column_idx = output_type_ptr->size() - 2;
    auto &middle_data_block_array = operator_state->middle_sorted_data_blocks_;
    auto...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `middle_block_cnt`

```
        const u32 new_result_block_cnt = (new_result_cnt + DEFAULT_BLOCK_CAPACITY - 1) / DEFAULT_BLOCK_CAPACITY;
        const u32 middle_block_cnt = ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `middle_data_block_array`

```
    const u32 score_column_idx = output_type_ptr->size() - 2;
    auto &middle_data_block_array = operator_state->middle_sorted_data_blocks_;
    auto...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `middle_id`

```
        {
            VectorBlockRawIndex middle_id(middle_result_count, 0, 0), input_id(input_result_count, middle_block_cnt, 0);
            for (u3...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `middle_result_count`

```
    auto &middle_data_block_array = operator_state->middle_sorted_data_blocks_;
    auto &middle_result_count = operator_state->middle_result_count_;
...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `middle_result_count_`

```
    auto &middle_data_block_array = operator_state->middle_sorted_data_blocks_;
    auto &middle_result_count = operator_state->middle_result_count_;
...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `middle_sorted_data_blocks_`

```
    const u32 score_column_idx = output_type_ptr->size() - 2;
    auto &middle_data_block_array = operator_state->middle_sorted_data_blocks_;
    auto...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `middle_val_ptr`

```
            } else {
                const float *middle_val_ptr =
                    reinterpret_cast<const float *>(middle_data_block_array[middle....
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `min`

```
        const u32 topn = topn_;
        const u32 new_result_cnt = std::min(topn, input_result_count + middle_result_count);
        const u32 new_res...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_merge_match_tensor.impl;

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `move`

```
                                                   bool cache_result)
    : PhysicalOperator(PhysicalOperatorType::kMergeMatchTensor, std::move(left),...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## N

### `NewTxn`

```
                                        const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) const {
    NewTxn *new_txn = query_context...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Not`

```
size_t PhysicalMergeMatchTensor::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchTensor?");
    return 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `new_middle_data_block_array`

```
        // 2. update middle_data_block_array
        std::vector<std::unique_ptr<DataBlock>> new_middle_data_block_array;
        new_middle_data_bloc...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `new_result_block_cnt`

```
        const u32 new_result_cnt = std::min(topn, input_result_count + middle_result_count);
        const u32 new_result_block_cnt = (new_result_cnt ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `new_result_cnt`

```
        const u32 topn = topn_;
        const u32 new_result_cnt = std::min(topn, input_result_count + middle_result_count);
        const u32 new_res...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `new_result_ids`

```
        // 1. get merged topn ids
        auto new_result_ids = std::make_unique_for_overwrite<VectorBlockRawIndex[]>(new_result_cnt);
        {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `new_txn`

```
import :meta_info;
import :new_txn;

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `nullptr`

```
                                                   bool cache_result)
    : PhysicalOperator(PhysicalOperatorType::kMergeMatchTensor, std::move(left),...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMergeMatchTensor::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_tensor_op_state = static_c...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `operator`

```
import :query_context;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :logger;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `output`

```
void PhysicalMergeMatchTensor::ExecuteInner(QueryContext *query_context, MergeMatchTensorOperatorState *operator_state) const {
    auto &output_data_...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `output_data_block_array`

```
void PhysicalMergeMatchTensor::ExecuteInner(QueryContext *query_context, MergeMatchTensorOperatorState *operator_state) const {
    auto &output_data_...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `output_data_blocks`

```
                                        ResultCacheManager *cache_mgr,
                                        const std::vector<std::unique_ptr<DataB...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `output_type_ptr`

```
    }
    const auto output_type_ptr = GetOutputTypes();
    const u32 score_column_idx = output_type_ptr->size() - 2;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## P

### `PhysicalMergeMatchTensor`

```

PhysicalMergeMatchTensor::PhysicalMergeMatchTensor(const u64 id,
                                                   std::unique_ptr<PhysicalOperator>...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `PhysicalOperator`

```
PhysicalMergeMatchTensor::PhysicalMergeMatchTensor(const u64 id,
                                                   std::unique_ptr<PhysicalOperator> ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                                   bool cache_result)
    : PhysicalOperator(PhysicalOperatorType::kMergeMatchTensor, std::move(left),...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `physical_merge_match_tensor`

```

module infinity_core:physical_merge_match_tensor.impl;

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `physical_operator_type`

```
import :query_context;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `provide`

```
        if (output_data_block_array.empty()) {
            // provide an empty data block
            auto data_block = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `push_back`

```
            block_to_append->Finalize();
            new_middle_data_block_array.push_back(std::move(block_to_append));
        }
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalMergeMatchTensor::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `query`

```
import :physical_merge_match_tensor;
import :query_context;
import :physical_operator_type;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `query_context`

```
import :physical_merge_match_tensor;
import :query_context;
import :physical_operator_type;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `query_ts`

```
    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
    std::vector...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## R

### `ResultCacheManager`

```

        ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
        if (cache_result_ && cache_mgr != nullptr) {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `reinterpret_cast`

```
                const float *middle_val_ptr =
                    reinterpret_cast<const float *>(middle_data_block_array[middle.block_id_]->column_ve...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `result_cache_manager`

```
import :cached_match_scan;
import :result_cache_manager;
import :meta_info;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `return`

```
        }
        return *this;
    }
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `row_count`

```
        std::accumulate(input_data_block_array.begin(), input_data_block_array.end(), 0, [](u32 sum, const auto &data_block) -> u32 {
            retu...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `SetComplete`

```
        }
        operator_state->SetComplete();

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `score`

```
    const auto output_type_ptr = GetOutputTypes();
    const u32 score_column_idx = output_type_ptr->size() - 2;
    auto &middle_data_block_array = o...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `score_column_idx`

```
    const auto output_type_ptr = GetOutputTypes();
    const u32 score_column_idx = output_type_ptr->size() - 2;
    auto &middle_data_block_array = o...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `shared_ptr`

```
                                                   const u64 table_index,
                                                   std::shared_ptr<BaseTable...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `size`

```

size_t PhysicalMergeMatchTensor::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchTensor?");
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `size_t`

```

size_t PhysicalMergeMatchTensor::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchTensor?");
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `sort`

```
    const u32 score_column_idx = output_type_ptr->size() - 2;
    auto &middle_data_block_array = operator_state->middle_sorted_data_blocks_;
    auto...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `start_id`

```
            block_to_append->Init(*output_type_ptr);
            const u32 start_id = block_id * DEFAULT_BLOCK_CAPACITY;
            const u32 end_id ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalMergeMatchTensor::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *merge_match_tensor_op_state = static_ca...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `status`

```
import :logger;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `std`

```
PhysicalMergeMatchTensor::PhysicalMergeMatchTensor(const u64 id,
                                                   std::unique_ptr<PhysicalOperator> ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `storage`

```

        ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
        if (cache_result_ && cache_mgr != nullptr) {
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `struct`

```

struct VectorBlockRawIndex {
    u32 left_row_cnt_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `success`

```
    auto cached_node = std::make_unique<CachedMatchTensorScan>(query_ts, this);
    bool success = cache_mgr->AddCache(std::move(cached_node), std::mo...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `sum`

```
    u32 input_result_count =
        std::accumulate(input_data_block_array.begin(), input_data_block_array.end(), 0, [](u32 sum, const auto &data_blo...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## T

### `TaskletCount`

```

size_t PhysicalMergeMatchTensor::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchTensor?");
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `table_index`

```
                                                   std::unique_ptr<PhysicalOperator> left,
                                                   const u6...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `table_index_`

```
                                                   bool cache_result)
    : PhysicalOperator(PhysicalOperatorType::kMergeMatchTensor, std::move(left),...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `table_info`

```

    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `table_info_`

```

    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `that`

```
        const u32 middle_block_cnt = middle_data_block_array.size();
        // assume that middle and input are both valid
        auto choose_middle...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `topn`

```
                                                   std::shared_ptr<BaseExpression> filter_expression,
                                                ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `topn_`

```
      base_table_ref_(std::move(base_table_ref)), match_tensor_expr_(std::move(match_tensor_expr)), filter_expression_(std::move(filter_expression)),
...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `total_i`

```
            VectorBlockRawIndex middle_id(middle_result_count, 0, 0), input_id(input_result_count, middle_block_cnt, 0);
            for (u32 total_i ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `true`

```
    ExecuteInner(query_context, merge_match_tensor_op_state);
    return true;
}
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `UnrecoverableError`

```
size_t PhysicalMergeMatchTensor::TaskletCount() {
    UnrecoverableError("Not Expected: TaskletCount of PhysicalMergeMatchTensor?");
    return 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `u32`

```
struct VectorBlockRawIndex {
    u32 left_row_cnt_ = 0;
    u32 block_id_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `u64`

```

PhysicalMergeMatchTensor::PhysicalMergeMatchTensor(const u64 id,
                                                   std::unique_ptr<PhysicalOperator>...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `unique_ptr`

```
PhysicalMergeMatchTensor::PhysicalMergeMatchTensor(const u64 id,
                                                   std::unique_ptr<PhysicalOperator> ...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `update`

```
        }
        // 2. update middle_data_block_array
        std::vector<std::unique_ptr<DataBlock>> new_middle_data_block_array;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## V

### `VectorBlockRawIndex`

```

struct VectorBlockRawIndex {
    u32 left_row_cnt_ = 0;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `valid`

```
        const u32 middle_block_cnt = middle_data_block_array.size();
        // assume that middle and input are both valid
        auto choose_middle...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `value`

```
import :buffer_manager;
import :default_values;
import :data_block;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `vector`

```
import :value;
import :column_vector;
import :cached_match_scan;
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `void`

```

void PhysicalMergeMatchTensor::Init(QueryContext *query_context) { left()->Init(query_context); }

```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_merge_match_tensor_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
