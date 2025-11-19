# Keywords Index: physical_index_scan_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_index_scan_impl.cpp`
**Total Keywords:** 280

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `AddCache`

```
        if (cache_result_ && cache_mgr != nullptr) {
            AddCache(query_context, cache_mgr, output_data_blocks);
        }
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Already`

```
    if (next_idx >= segment_ids.size()) {
        // Already finished
        index_scan_operator_state->SetComplete();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `AppendValueByPtr`

```
                RowID row_id(segment_id, segment_offset);
                output_block_ptr->AppendValueByPtr(0, reinterpret_cast<char *>(&row_id));
  ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `add_row_id`

```
                                     std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                                     const ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `add_row_id_`

```
      fast_rough_filter_evaluator_(std::move(fast_rough_filter_evaluator)), output_names_(std::move(output_names)),
      output_types_(std::move(outp...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `after`

```
            // skip this segment
            LOG_TRACE(fmt::format("IndexScan: job number: {}, segment_ids.size(): {}, skipped after FastRoughFilter",...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `all`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalIndexScan::PlanBlockEntries(i64) const {
    UnrecoverableError("PhysicalIndexScan::P...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `append_data_block`

```
        // 1. prepare first output_data_block
        auto append_data_block = [&] {
            auto data_block = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `array`

```

    auto &output_data_blocks = index_scan_operator_state->data_block_array_;
    auto &segment_ids = *(index_scan_operator_state->segment_ids_);
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `auto`

```
    for (u32 i = 0; i < parallel_count; ++i) {
        auto segment_ids = std::make_unique<std::vector<SegmentID>>();
        u32 segment_num = segmen...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `BaseExpression`

```
                                     std::shared_ptr<BaseTableRef> base_table_ref,
                                     std::shared_ptr<BaseExpression...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `BaseTableRef`

```
PhysicalIndexScan::PhysicalIndexScan(const u64 id,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
                ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `BeginTS`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Bitmask`

```
    // output result
    auto OutputBitmaskResult = [&](const Bitmask &result, SegmentOffset segment_row_count) {
        std::vector<std::shared_ptr<...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `back`

```
    }
    if (!(add_row_id_ ? (output_types_->size() == 1 && output_types_->back()->type() == LogicalType::kRowID) : (output_types_->size() == 0))) {
...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `base_table_ref`

```
PhysicalIndexScan::PhysicalIndexScan(const u64 id,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
                ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `base_table_ref_`

```
std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = bas...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `before`

```
    }
    // check before execute
    if (next_idx >= segment_ids.size()) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `begin_ts`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `block`

```
import :logger;
import :data_block;
import :secondary_index_in_mem;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `block_capacity`

```
        output_types.emplace_back(std::make_shared<DataType>(LogicalType::kRowID));
        constexpr u32 block_capacity = DEFAULT_BLOCK_CAPACITY;
   ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `block_index`

```
import :result_cache_manager;
import :block_index;
import :status;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `block_index_`

```
std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = bas...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `bool`

```
                                     std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                                     const ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `buffer_handle`

```
import :default_values;
import :buffer_handle;
import :infinity_exception;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Cannot`

```
    if (auto iter = segment_block_index_.find(segment_id); iter == segment_block_index_.end()) {
        UnrecoverableError(fmt::format("Cannot find S...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `CheckRowsVisible`

```
        // Remove deleted rows from the result
        // segment_entry->CheckRowsVisible(result_elem, begin_ts);
        status = NewCatalog::CheckSe...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `CheckSegmentRowsVisible`

```
        // segment_entry->CheckRowsVisible(result_elem, begin_ts);
        status = NewCatalog::CheckSegmentRowsVisible(*segment_meta, begin_ts, commi...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `CommitTS`

```
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `CountTrue`

```
        constexpr u32 block_capacity = DEFAULT_BLOCK_CAPACITY;
        const u32 selected_row_num = result.CountTrue();
        // 1. prepare first ou...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `cache_mgr`

```

        ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
        if (cache_result_ && cache_mgr != nullptr) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `cache_result`

```
                                     const bool add_row_id,
                                     bool cache_result)
    : PhysicalScanBase(id, Physica...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `cache_result_`

```
        ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
        if (cache_result_ && cache_mgr != nullptr) {
       ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `call`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalIndexScan::PlanBlockEntries(i64) const {
    UnrecoverableError("PhysicalIndexScan::P...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `called`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalIndexScan::PlanBlockEntries(i64) const {
    UnrecoverableError("PhysicalIndexScan::P...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `char`

```
                RowID row_id(segment_id, segment_offset);
                output_block_ptr->AppendValueByPtr(0, reinterpret_cast<char *>(&row_id));
  ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `check`

```
      output_types_(std::move(output_types)), add_row_id_(add_row_id) {
    // check last output column
    if (output_types_->size() != output_names_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `column`

```
      output_types_(std::move(output_types)), add_row_id_(add_row_id) {
    // check last output column
    if (output_types_->size() != output_names_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `commit_ts`

```
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `const`

```

PhysicalIndexScan::PhysicalIndexScan(const u64 id,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `constexpr`

```
        output_types.emplace_back(std::make_shared<DataType>(LogicalType::kRowID));
        constexpr u32 block_capacity = DEFAULT_BLOCK_CAPACITY;
   ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
        output_types.emplace_back(std::make_shared<DataType>(LogicalType::kRowID));
        constexpr u32 block_capacity = DEFAULT_BLOCK_CAPACITY;
   ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `DataBlock`

```
        auto append_data_block = [&] {
            auto data_block = DataBlock::MakeUniquePtr();
            data_block->Init(output_types);
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `DataType`

```
                                     std::shared_ptr<std::vector<std::string>> output_names,
                                     std::shared_ptr<std:...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `data`

```
import :logger;
import :data_block;
import :secondary_index_in_mem;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `data_block`

```
import :logger;
import :data_block;
import :secondary_index_in_mem;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `data_block_array_`

```

    auto &output_data_blocks = index_scan_operator_state->data_block_array_;
    auto &segment_ids = *(index_scan_operator_state->segment_ids_);
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import row_id;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `default_values`

```
import :operator_state;
import :default_values;
import :buffer_handle;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `delete_filter`

```
        // 2. output
        // delete_filter: return false if the row is deleted
        u32 output_rows = 0;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `deleted`

```
        // 2. output
        // delete_filter: return false if the row is deleted
        u32 output_rows = 0;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `done`

```
        // update next_idx
        // check if jobs are all done
        if (++next_idx >= segment_ids.size()) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## E

### `Evaluate`

```
    if (status.ok()) {
        if (fast_rough_filter_evaluator_ and !fast_rough_filter_evaluator_->Evaluate(begin_ts, *segment_filter)) {
            ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Execute`

```
    if (!add_row_id_) {
        UnrecoverableError("ExecuteInternal(): add_row_id_ should be true.");
    }
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `ExecuteInternal`

```
    if (!add_row_id_) {
        UnrecoverableError("ExecuteInternal(): add_row_id_ should be true.");
    }
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `else`

```
        UnrecoverableError(fmt::format("Cannot find SegmentMeta for segment id: {}", segment_id));
    } else {
        segment_meta = iter->second.se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `emplace_back`

```
        for (u32 j = 0; j < segment_num; ++j) {
            segment_ids->emplace_back(next_segment_id++);
        }
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `empty`

```
    auto &next_idx = index_scan_operator_state->next_idx_;
    if (!output_data_blocks.empty()) {
        UnrecoverableError("Index scan output data b...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `end`

```
        // 1. prepare first output_data_block
        auto append_data_block = [&] {
            auto data_block = DataBlock::MakeUniquePtr();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `error`

```
    if (next_segment_id != total_segment_num) {
        UnrecoverableError("PhysicalIndexScan::PlanSegments(): segment number error.");
    }
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `execute`

```
    }
    // check before execute
    if (next_idx >= segment_ids.size()) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `expect`

```
        };
        // some operator expect at least one input block
        append_data_block();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## F

### `FastRoughFilter`

```
                                     std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                                     std::unique_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `FastRoughFilterEvaluator`

```
                                     std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                                     std::unique_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Finalize`

```
                if (output_block_row_id == block_capacity) {
                    output_block_ptr->Finalize();
                    append_data_block()...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Finished`

```
        if (++next_idx >= segment_ids.size()) {
            // Finished
            index_scan_operator_state->SetComplete();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `false`

```
        // 2. output
        // delete_filter: return false if the row is deleted
        u32 output_rows = 0;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `fast_rough_filter`

```
import :secondary_index_in_mem;
import :fast_rough_filter;
import :roaring_bitmap;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `fast_rough_filter_evaluator`

```
                                     std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                                     std::unique_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `fast_rough_filter_evaluator_`

```
      index_filter_(std::move(index_filter)), index_filter_evaluator_(std::move(index_filter_evaluator)),
      fast_rough_filter_evaluator_(std::move...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `filter_value_type_classification`

```
import :roaring_bitmap;
import :filter_value_type_classification;
import :physical_scan_base;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `find`

```
    const auto &segment_block_index_ = base_table_ref_->block_index_->new_segment_block_index_;
    if (auto iter = segment_block_index_.find(segment_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `finished`

```
    if (next_idx >= segment_ids.size()) {
        // Already finished
        index_scan_operator_state->SetComplete();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `first`

```
        const u32 selected_row_num = result.CountTrue();
        // 1. prepare first output_data_block
        auto append_data_block = [&] {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `fmt`

```
        }
        LOG_TRACE(fmt::format("IndexScan: Output rows: {}", output_rows));
        // update next_idx
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `format`

```
        }
        LOG_TRACE(fmt::format("IndexScan: Output rows: {}", output_rows));
        // update next_idx
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `from`

```
    if (result_elem.CountTrue() > 0) {
        // Remove deleted rows from the result
        // segment_entry->CheckRowsVisible(result_elem, begin_ts...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## G

### `GetFastRoughFilter`

```
    std::shared_ptr<FastRoughFilter> segment_filter;
    Status status = segment_meta->GetFastRoughFilter(segment_filter);
    if (status.ok()) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `GetNewTxn`

```
void PhysicalIndexScan::ExecuteInternal(QueryContext *query_context, IndexScanOperatorState *index_scan_operator_state) const {
    NewTxn *new_txn = ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `GlobalBlockID`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalIndexScan::PlanBlockEntries(i64) const {
    UnrecoverableError("PhysicalIndexScan::...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `get`

```
    }
    // get the segment id to solve
    auto segment_id = segment_ids[next_idx];
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Index`

```

PhysicalIndexScan::PhysicalIndexScan(const u64 id,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `IndexFilterEvaluator`

```
                                     std::shared_ptr<BaseExpression> index_filter,
                                     std::unique_ptr<IndexFilterEva...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `IndexScan`

```

PhysicalIndexScan::PhysicalIndexScan(const u64 id,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `IndexScanOperatorState`

```
bool PhysicalIndexScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto index_scan_operator_state = static_cast<IndexSc...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Init`

```

void PhysicalIndexScan::Init(QueryContext *query_context) {
    // check add_row_id_
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `i64`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalIndexScan::PlanBlockEntries(i64) const {
    UnrecoverableError("PhysicalIndexScan::...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `import`

```

import :physical_index_scan;
import :query_context;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `index_filter`

```
                                     std::shared_ptr<BaseTableRef> base_table_ref,
                                     std::shared_ptr<BaseExpression...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `index_filter_`

```
                                     std::shared_ptr<BaseExpression> index_filter,
                                     std::unique_ptr<IndexFilterEva...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `index_filter_evaluator`

```
                                     std::shared_ptr<BaseExpression> index_filter,
                                     std::unique_ptr<IndexFilterEva...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `index_filter_evaluator_`

```
    : PhysicalScanBase(id, PhysicalOperatorType::kIndexScan, nullptr, nullptr, 0, std::move(base_table_ref), std::move(load_metas), cache_result),
   ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `index_scan_operator_state`

```
bool PhysicalIndexScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto index_scan_operator_state = static_cast<IndexSc...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_index_scan.impl;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_index_scan.impl;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `infinity_exception`

```
import :buffer_handle;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `input`

```
        };
        // some operator expect at least one input block
        append_data_block();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `iter`

```
    const auto &segment_block_index_ = base_table_ref_->block_index_->new_segment_block_index_;
    if (auto iter = segment_block_index_.find(segment_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## J

### `job`

```
        // update next_idx
        // check if jobs are all done
        if (++next_idx >= segment_ids.size()) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `jobs`

```
        // update next_idx
        // check if jobs are all done
        if (++next_idx >= segment_ids.size()) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `LOG_TRACE`

```
        }
        LOG_TRACE(fmt::format("IndexScan: Output rows: {}", output_rows));
        // update next_idx
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `LoadMeta`

```
                                     std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                                     std...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `LogicalType`

```
    }
    if (!(add_row_id_ ? (output_types_->size() == 1 && output_types_->back()->type() == LogicalType::kRowID) : (output_types_->size() == 0))) {
...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `last`

```
      output_types_(std::move(output_types)), add_row_id_(add_row_id) {
    // check last output column
    if (output_types_->size() != output_names_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `least`

```
        };
        // some operator expect at least one input block
        append_data_block();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `load_metas`

```
                                     std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                                     std...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :data_block;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```
        auto append_data_block = [&] {
            auto data_block = DataBlock::MakeUniquePtr();
            data_block->Init(output_types);
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `make_shared`

```
        std::vector<std::shared_ptr<DataType>> output_types;
        output_types.emplace_back(std::make_shared<DataType>(LogicalType::kRowID));
     ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `make_unique`

```
    for (u32 i = 0; i < parallel_count; ++i) {
        auto segment_ids = std::make_unique<std::vector<SegmentID>>();
        u32 segment_num = segmen...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `mismatch`

```
    if (output_types_->size() != output_names_->size()) {
        UnrecoverableError("PhysicalIndexScan::PhysicalIndexScan(): output_names_ mismatch w...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `move`

```
                                     bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kIndexScan, nullptr, nullptr, 0, std::move(ba...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## N

### `NewCatalog`

```
        // segment_entry->CheckRowsVisible(result_elem, begin_ts);
        status = NewCatalog::CheckSegmentRowsVisible(*segment_meta, begin_ts, commi...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `NewTxn`

```
void PhysicalIndexScan::ExecuteInternal(QueryContext *query_context, IndexScanOperatorState *index_scan_operator_state) const {
    NewTxn *new_txn = ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `new_catalog`

```
import :status;
import :new_catalog;
import :new_txn;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `new_segment_block_index_`

```
    SegmentOffset segment_row_count = 0;
    const auto &segment_block_index_ = base_table_ref_->block_index_->new_segment_block_index_;
    if (auto ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn;
import :segment_meta;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `next_idx`

```
    auto &segment_ids = *(index_scan_operator_state->segment_ids_);
    auto &next_idx = index_scan_operator_state->next_idx_;
    if (!output_data_bl...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `next_idx_`

```
    auto &segment_ids = *(index_scan_operator_state->segment_ids_);
    auto &next_idx = index_scan_operator_state->next_idx_;
    if (!output_data_bl...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `next_segment_id`

```
    const u32 segment_num_remainder = total_segment_num % parallel_count;
    SegmentID next_segment_id = 0;
    std::vector<std::unique_ptr<std::vect...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `nullptr`

```
                                     bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kIndexScan, nullptr, nullptr, 0, std::move(ba...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `num`

```
std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = bas...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `number`

```
    if (next_segment_id != total_segment_num) {
        UnrecoverableError("PhysicalIndexScan::PlanSegments(): segment number error.");
    }
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalIndexScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto index_scan_operator_state = static_cast<IndexS...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Output`

```
    // output result
    auto OutputBitmaskResult = [&](const Bitmask &result, SegmentOffset segment_row_count) {
        std::vector<std::shared_ptr<...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `OutputBitmaskResult`

```
    // output result
    auto OutputBitmaskResult = [&](const Bitmask &result, SegmentOffset segment_row_count) {
        std::vector<std::shared_ptr<...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `one`

```
    auto index_scan_operator_state = static_cast<IndexScanOperatorState *>(operator_state);
    // solve one segment in one call
    ExecuteInternal(q...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `operator`

```
import :query_context;
import :operator_state;
import :default_values;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :default_values;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `out`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     std::shared_ptr<std::vect...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     std::shared_ptr<std::vect...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_block_ptr`

```
            u32 output_block_row_id = 0;
            DataBlock *output_block_ptr = output_data_blocks.back().get();
            result.RoaringBitmapAp...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_block_row_id`

```
        {
            u32 output_block_row_id = 0;
            DataBlock *output_block_ptr = output_data_blocks.back().get();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_data_block`

```

    auto &output_data_blocks = index_scan_operator_state->data_block_array_;
    auto &segment_ids = *(index_scan_operator_state->segment_ids_);
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_data_blocks`

```

    auto &output_data_blocks = index_scan_operator_state->data_block_array_;
    auto &segment_ids = *(index_scan_operator_state->segment_ids_);
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_names`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     std::shared_ptr<std::vect...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_names_`

```
      index_filter_(std::move(index_filter)), index_filter_evaluator_(std::move(index_filter_evaluator)),
      fast_rough_filter_evaluator_(std::move...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_rows`

```
        // delete_filter: return false if the row is deleted
        u32 output_rows = 0;
        {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_types`

```
                                     std::shared_ptr<std::vector<std::string>> output_names,
                                     std::shared_ptr<std:...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `output_types_`

```
      fast_rough_filter_evaluator_(std::move(fast_rough_filter_evaluator)), output_names_(std::move(output_names)),
      output_types_(std::move(outp...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## P

### `PhysicalIndexScan`

```

PhysicalIndexScan::PhysicalIndexScan(const u64 id,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                     bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kIndexScan, nullptr, nullptr, 0, std::move(ba...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `PhysicalScanBase`

```
                                     bool cache_result)
    : PhysicalScanBase(id, PhysicalOperatorType::kIndexScan, nullptr, nullptr, 0, std::move(ba...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `PlanBlockEntries`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalIndexScan::PlanBlockEntries(i64) const {
    UnrecoverableError("PhysicalIndexScan::...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `PlanSegments`

```

std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = ba...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `parallel_count`

```

std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = ba...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `physical_index_scan`

```

module infinity_core:physical_index_scan.impl;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `physical_scan_base`

```
import :filter_value_type_classification;
import :physical_scan_base;
import :result_cache_manager;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `prepare`

```
        const u32 selected_row_num = result.CountTrue();
        // 1. prepare first output_data_block
        auto append_data_block = [&] {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalIndexScan::Init(QueryContext *query_context) {
    // check add_row_id_
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `query_context`

```
import :physical_index_scan;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## R

### `Remove`

```
    if (result_elem.CountTrue() > 0) {
        // Remove deleted rows from the result
        // segment_entry->CheckRowsVisible(result_elem, begin_ts...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `ResultCacheManager`

```

        ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
        if (cache_result_ && cache_mgr != nullptr) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `RoaringBitmapApplyFunc`

```
            DataBlock *output_block_ptr = output_data_blocks.back().get();
            result.RoaringBitmapApplyFunc([&](const u32 segment_offset) -> ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `RowID`

```
    }
    if (!(add_row_id_ ? (output_types_->size() == 1 && output_types_->back()->type() == LogicalType::kRowID) : (output_types_->size() == 0))) {
...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `range`

```
                if (segment_offset >= segment_row_count) [[unlikely]] {
                    UnrecoverableError("IndexScan: Output segment_offset out o...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `reinterpret_cast`

```
                RowID row_id(segment_id, segment_offset);
                output_block_ptr->AppendValueByPtr(0, reinterpret_cast<char *>(&row_id));
  ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `result`

```
import :physical_scan_base;
import :result_cache_manager;
import :block_index;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `result_cache_manager`

```
import :physical_scan_base;
import :result_cache_manager;
import :block_index;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `result_elem`

```

    Bitmask result_elem = index_filter_evaluator_->Evaluate(segment_id, segment_row_count);
    if (result_elem.CountTrue() > 0) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `result_empty`

```
            LOG_TRACE(fmt::format("IndexScan: job number: {}, segment_ids.size(): {}, skipped after FastRoughFilter", next_idx, segment_ids.size()));
...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `return`

```
    UnrecoverableError("PhysicalIndexScan::PlanBlockEntries(): should not be called.");
    return {};
}
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :fast_rough_filter;
import :roaring_bitmap;
import :filter_value_type_classification;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `row`

```
import data_type;
import row_id;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `row_id`

```
import data_type;
import row_id;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `rows`

```
        // delete_filter: return false if the row is deleted
        u32 output_rows = 0;
        {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `SegmentCount`

```
std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = bas...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `SegmentID`

```

std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = ba...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `SegmentMeta`

```

    SegmentMeta *segment_meta = nullptr;
    SegmentOffset segment_row_count = 0;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `SegmentOffset`

```
    // output result
    auto OutputBitmaskResult = [&](const Bitmask &result, SegmentOffset segment_row_count) {
        std::vector<std::shared_ptr<...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `SetAllFalse`

```
            Bitmask result_empty(segment_row_count);
            result_empty.SetAllFalse();
            OutputBitmaskResult(result_empty, segment_row...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `SetComplete`

```
        // Already finished
        index_scan_operator_state->SetComplete();
        return;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `Status`

```
    std::shared_ptr<FastRoughFilter> segment_filter;
    Status status = segment_meta->GetFastRoughFilter(segment_filter);
    if (status.ok()) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `scan`

```

module infinity_core:physical_index_scan.impl;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `second`

```
import :data_block;
import :secondary_index_in_mem;
import :fast_rough_filter;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `secondary_index_in_mem`

```
import :data_block;
import :secondary_index_in_mem;
import :fast_rough_filter;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment`

```
import :new_txn;
import :segment_meta;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_block_index_`

```
    SegmentOffset segment_row_count = 0;
    const auto &segment_block_index_ = base_table_ref_->block_index_->new_segment_block_index_;
    if (auto ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_entry`

```
        // Remove deleted rows from the result
        // segment_entry->CheckRowsVisible(result_elem, begin_ts);
        status = NewCatalog::CheckSe...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_filter`

```
    // check FastRoughFilter
    std::shared_ptr<FastRoughFilter> segment_filter;
    Status status = segment_meta->GetFastRoughFilter(segment_filter)...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_id`

```
    const u32 segment_num_remainder = total_segment_num % parallel_count;
    SegmentID next_segment_id = 0;
    std::vector<std::unique_ptr<std::vect...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_ids`

```
    for (u32 i = 0; i < parallel_count; ++i) {
        auto segment_ids = std::make_unique<std::vector<SegmentID>>();
        u32 segment_num = segmen...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_ids_`

```
    auto &output_data_blocks = index_scan_operator_state->data_block_array_;
    auto &segment_ids = *(index_scan_operator_state->segment_ids_);
    a...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_meta`

```
import :new_txn;
import :segment_meta;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_meta_`

```
    } else {
        segment_meta = iter->second.segment_meta_.get();
        segment_row_count = iter->second.segment_offset();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_num`

```
std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = bas...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_num_per_tasklet`

```
    const u32 total_segment_num = base_table_ref_->block_index_->SegmentCount();
    const u32 segment_num_per_tasklet = total_segment_num / parallel_...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_num_remainder`

```
    const u32 segment_num_per_tasklet = total_segment_num / parallel_count;
    const u32 segment_num_remainder = total_segment_num % parallel_count;
...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_offset`

```
            DataBlock *output_block_ptr = output_data_blocks.back().get();
            result.RoaringBitmapApplyFunc([&](const u32 segment_offset) -> ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `segment_row_count`

```
    // output result
    auto OutputBitmaskResult = [&](const Bitmask &result, SegmentOffset segment_row_count) {
        std::vector<std::shared_ptr<...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `selected_row_num`

```
        constexpr u32 block_capacity = DEFAULT_BLOCK_CAPACITY;
        const u32 selected_row_num = result.CountTrue();
        // 1. prepare first ou...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `shared_ptr`

```
PhysicalIndexScan::PhysicalIndexScan(const u64 id,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
                ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `should`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalIndexScan::PlanBlockEntries(i64) const {
    UnrecoverableError("PhysicalIndexScan::P...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `size`

```
    // check last output column
    if (output_types_->size() != output_names_->size()) {
        UnrecoverableError("PhysicalIndexScan::PhysicalIndex...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `size_t`

```

size_t PhysicalIndexScan::TaskletCount() { return base_table_ref_->block_index_->SegmentCount(); }

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `skip`

```
        if (fast_rough_filter_evaluator_ and !fast_rough_filter_evaluator_->Evaluate(begin_ts, *segment_filter)) {
            // skip this segment
  ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `skipped`

```
            // skip this segment
            LOG_TRACE(fmt::format("IndexScan: job number: {}, segment_ids.size(): {}, skipped after FastRoughFilter",...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `solve`

```
    auto index_scan_operator_state = static_cast<IndexScanOperatorState *>(operator_state);
    // solve one segment in one call
    ExecuteInternal(q...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `some`

```
        };
        // some operator expect at least one input block
        append_data_block();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalIndexScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto index_scan_operator_state = static_cast<IndexSc...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `status`

```
import :block_index;
import :status;
import :new_catalog;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `storage`

```

        ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
        if (cache_result_ && cache_mgr != nullptr) {
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `string`

```
                                     std::shared_ptr<std::vector<LoadMeta>> load_metas,
                                     std::shared_ptr<std::vect...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## T

### `TaskletCount`

```

size_t PhysicalIndexScan::TaskletCount() { return base_table_ref_->block_index_->SegmentCount(); }

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `total_segment_num`

```
std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = bas...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `true`

```
    if (!add_row_id_) {
        UnrecoverableError("ExecuteInternal(): add_row_id_ should be true.");
    }
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `type`

```
import :roaring_bitmap;
import :filter_value_type_classification;
import :physical_scan_base;
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (output_types_->size() != output_names_->size()) {
        UnrecoverableError("PhysicalIndexScan::PhysicalIndexScan(): output_names_ mismatch w...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `u32`

```

std::vector<std::unique_ptr<std::vector<SegmentID>>> PhysicalIndexScan::PlanSegments(u32 parallel_count) const {
    const u32 total_segment_num = ba...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `u64`

```

PhysicalIndexScan::PhysicalIndexScan(const u64 id,
                                     std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `unique_ptr`

```
                                     std::shared_ptr<BaseExpression> index_filter,
                                     std::unique_ptr<IndexFilterEva...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `unlikely`

```
            result.RoaringBitmapApplyFunc([&](const u32 segment_offset) -> bool {
                if (segment_offset >= segment_row_count) [[unlikely]...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `update`

```
        LOG_TRACE(fmt::format("IndexScan: Output rows: {}", output_rows));
        // update next_idx
        // check if jobs are all done
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `vector`

```
                                     std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                                     std...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `void`

```

void PhysicalIndexScan::Init(QueryContext *query_context) {
    // check add_row_id_
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_index_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
