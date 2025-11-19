# Keywords Index: physical_scan_base_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_scan_base_impl.cpp`
**Total Keywords:** 238

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Add`

```
                size_t column_id = base_table_ref_->column_ids_[i];
                output_to_data_block_helper.AddOutputJobInfo(segment_id, block_id,...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `AddCache`

```
    if (cache_result_ && cache_mgr != nullptr) {
        AddCache(query_context, cache_mgr, operator_state->data_block_array_);
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `AddOutputJobInfo`

```
                size_t column_id = base_table_ref_->column_ids_[i];
                output_to_data_block_helper.AddOutputJobInfo(segment_id, block_id,...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `AppendValueByPtr`

```
            }
            output_block_ptr->AppendValueByPtr(column_n, raw_result_dists + top_idx * result_size);
            output_block_ptr->Append...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `all_block_count`

```

    u64 all_block_count = block_index->BlockCount();
    u64 block_per_task = all_block_count / parallel_count;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `auto`

```
    global_blocks.reserve(all_block_count);
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        for (au...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `BeginTS`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `BlockCount`

```

    u64 all_block_count = block_index->BlockCount();
    u64 block_per_task = all_block_count / parallel_count;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `BlockID`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index =...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `BlockIndex`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index = ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `BlockOffset`

```
            BlockID block_id = segment_offset / DEFAULT_BLOCK_CAPACITY;
            BlockOffset block_offset = segment_offset % DEFAULT_BLOCK_CAPACITY...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `base_table_ref`

```
import :global_block_id;
import :base_table_ref;
import :block_index;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `base_table_ref_`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index = ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `begin_ts`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `block_id`

```
import :physical_operator_type;
import :global_block_id;
import :base_table_ref;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `block_id_in_task`

```

        for (u64 block_id_in_task = 0; block_id_in_task < block_per_task; ++block_id_in_task) {
            task_result->push_back(global_blocks[glob...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `block_index`

```
import :base_table_ref;
import :block_index;
import :data_block;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `block_index_`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index = ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `block_map`

```
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        for (auto &block_meta : segment_info.block_map()) {...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :new_txn;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `block_offset`

```
            BlockID block_id = segment_offset / DEFAULT_BLOCK_CAPACITY;
            BlockOffset block_offset = segment_offset % DEFAULT_BLOCK_CAPACITY...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `block_per_task`

```
    u64 all_block_count = block_index->BlockCount();
    u64 block_per_task = all_block_count / parallel_count;
    u64 residual = all_block_count % p...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `bool`

```
    }
    bool success = cache_mgr->AddCache(std::move(cached_node), std::move(data_blocks));
    if (!success) {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `break`

```
            data_blocks.resize(i);
            break;
        }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `buffer_manager`

```
    output_block_ptr->Finalize();
    output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(), block_index, operator_...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `CachedIndexScan`

```
        case PhysicalOperatorType::kIndexScan: {
            cached_node = std::make_unique<CachedIndexScan>(query_ts, static_cast<const PhysicalIndex...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `CachedKnnScan`

```
        case PhysicalOperatorType::kKnnScan: {
            cached_node = std::make_unique<CachedKnnScan>(query_ts, static_cast<const PhysicalKnnScan *...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `CachedMatchSparseScan`

```
        case PhysicalOperatorType::kMatchSparseScan: {
            cached_node = std::make_unique<CachedMatchSparseScan>(query_ts, static_cast<const P...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `CachedMatchTensorScan`

```
        case PhysicalOperatorType::kMatchTensorScan: {
            cached_node = std::make_unique<CachedMatchTensorScan>(query_ts, static_cast<const P...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `CachedNodeBase`

```
    }
    std::unique_ptr<CachedNodeBase> cached_node;
    switch (operator_type_) {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Clone`

```
    for (size_t i = 0; i < output_data_blocks.size(); ++i) {
        data_blocks[i] = output_data_blocks[i]->Clone();
        if (data_blocks[i].get()...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `cache`

```
import :query_context;
import :cached_node_base;
import :cached_match_scan;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `cache_mgr`

```
    output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(), block_index, operator_state->data_block_array_);
    Res...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `cache_result_`

```
    ResultCacheManager *cache_mgr = query_context->storage()->result_cache_manager();
    if (cache_result_ && cache_mgr != nullptr) {
        AddCach...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `cached_index_scan`

```
import :cached_match_scan;
import :cached_index_scan;
import :physical_knn_scan;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `cached_match_scan`

```
import :cached_node_base;
import :cached_match_scan;
import :cached_index_scan;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `cached_node`

```
import :query_context;
import :cached_node_base;
import :cached_match_scan;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `cached_node_base`

```
import :query_context;
import :cached_node_base;
import :cached_match_scan;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `case`

```
    switch (operator_type_) {
        case PhysicalOperatorType::kKnnScan: {
            cached_node = std::make_unique<CachedKnnScan>(query_ts, stati...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `char`

```

void PhysicalScanBase::SetOutput(const std::vector<char *> &raw_result_dists_list,
                                 const std::vector<RowID *> &row_i...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `column_id`

```

            size_t column_n = base_table_ref_->column_ids_.size();
            for (size_t i = 0; i < column_n; ++i) {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `column_ids_`

```

            size_t column_n = base_table_ref_->column_ids_.size();
            for (size_t i = 0; i < column_n; ++i) {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `column_n`

```

            size_t column_n = base_table_ref_->column_ids_.size();
            for (size_t i = 0; i < column_n; ++i) {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `column_vector`

```
import :logger;
import :column_vector;
import :query_context;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `column_vectors`

```
                output_to_data_block_helper.AddOutputJobInfo(segment_id, block_id, column_id, block_offset, output_block_idx, i, output_block_row_id);...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `const`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index =...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
            operator_state->data_block_array_.emplace_back(std::move(data_block));
            row_idx += DEFAULT_BLOCK_CAPACITY;
        } while (row...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `DataBlock`

```
        do {
            auto data_block = DataBlock::MakeUniquePtr();
            data_block->Init(*GetOutputTypes());
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `data_block`

```
import :block_index;
import :data_block;
import :operator_state;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `data_block_array_`

```
            data_block->Init(*GetOutputTypes());
            operator_state->data_block_array_.emplace_back(std::move(data_block));
            row_id...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `data_blocks`

```
                                ResultCacheManager *cache_mgr,
                                const std::vector<std::unique_ptr<DataBlock>> &output_d...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `default`

```
import :operator_state;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `default_values`

```
import :operator_state;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `else`

```
        LOG_WARN(fmt::format("Add cache failed for query: {}", begin_ts));
    } else {
        LOG_INFO(fmt::format("Add cache success for query: {}"...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `emplace_back`

```
        for (auto &block_meta : segment_info.block_map()) {
            global_blocks.emplace_back(segment_id, block_meta->block_id());
        }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## F

### `Finalize`

```
            if (output_block_row_id == DEFAULT_BLOCK_CAPACITY) {
                output_block_ptr->Finalize();
                ++output_block_idx;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `failed`

```
    if (!success) {
        LOG_WARN(fmt::format("Add cache failed for query: {}", begin_ts));
    } else {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `fmt`

```
    if (query_n != 1u) {
        UnrecoverableError(fmt::format("{}: Unexpected: more than 1 query?", __func__));
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `format`

```
    if (query_n != 1u) {
        UnrecoverableError(fmt::format("{}: Unexpected: more than 1 query?", __func__));
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## G

### `GetBlockIndex`

```

BlockIndex *PhysicalScanBase::GetBlockIndex() const { return base_table_ref_->block_index_.get(); }

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `GetNewTxn`

```
                                const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) const {
    NewTxn *new_txn = query_context->GetNew...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `GetOutputTypes`

```
            auto data_block = DataBlock::MakeUniquePtr();
            data_block->Init(*GetOutputTypes());
            operator_state->data_block_arra...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `GlobalBlockID`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index =...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `get`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index = ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `global_block_id`

```
import :physical_operator_type;
import :global_block_id;
import :base_table_ref;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `global_blocks`

```

    std::vector<GlobalBlockID> global_blocks;
    global_blocks.reserve(all_block_count);
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Init`

```
            auto data_block = DataBlock::MakeUniquePtr();
            data_block->Init(*GetOutputTypes());
            operator_state->data_block_arra...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `i64`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index =...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `import`

```

import :physical_scan_base;
import :physical_operator;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_scan_base.impl;

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_scan_base.impl;

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `LOG_INFO`

```
    } else {
        LOG_INFO(fmt::format("Add cache success for query: {}", begin_ts));
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (!success) {
        LOG_WARN(fmt::format("Add cache failed for query: {}", begin_ts));
    } else {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :column_vector;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```
        do {
            auto data_block = DataBlock::MakeUniquePtr();
            data_block->Init(*GetOutputTypes());
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `make_shared`

```
    for (size_t task_id = 0, global_block_id = 0, residual_idx = 0; (i64)task_id < parallel_count; ++task_id) {
        result[task_id] = std::make_sh...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `make_unique`

```
        case PhysicalOperatorType::kKnnScan: {
            cached_node = std::make_unique<CachedKnnScan>(query_ts, static_cast<const PhysicalKnnScan *...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `max_commit_ts_`

```
    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
    std::vector...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `meta_info`

```
import :physical_index_scan;
import :meta_info;
import :result_cache_manager;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `min`

```
    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
    std::vector...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_scan_base.impl;

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `more`

```
    if (query_n != 1u) {
        UnrecoverableError(fmt::format("{}: Unexpected: more than 1 query?", __func__));
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `move`

```
            data_block->Init(*GetOutputTypes());
            operator_state->data_block_array_.emplace_back(std::move(data_block));
            row_id...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## N

### `NewTxn`

```
                                const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) const {
    NewTxn *new_txn = query_context->GetNew...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `new_segment_block_index_`

```
    global_blocks.reserve(all_block_count);
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        for (au...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `new_txn`

```
import :block_meta;
import :new_txn;

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `nullptr`

```

    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> result(parallel_count, nullptr);
    for (size_t task_id = 0, global_block_id = 0, resid...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## O

### `OperatorState`

```
                                 QueryContext *query_context,
                                 OperatorState *operator_state) const {
    BlockIndex *...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `OutputToDataBlock`

```

    OutputToDataBlockHelper output_to_data_block_helper;
    size_t output_block_row_id = 0;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `OutputToDataBlockHelper`

```

    OutputToDataBlockHelper output_to_data_block_helper;
    size_t output_block_row_id = 0;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `operator`

```
import :physical_scan_base;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `operator_state`

```
import :data_block;
import :operator_state;
import :default_values;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `operator_type_`

```
    std::unique_ptr<CachedNodeBase> cached_node;
    switch (operator_type_) {
        case PhysicalOperatorType::kKnnScan: {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `output_block_idx`

```
    size_t output_block_row_id = 0;
    size_t output_block_idx = 0;
    DataBlock *output_block_ptr = operator_state->data_block_array_[output_block_...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `output_block_ptr`

```
    size_t output_block_idx = 0;
    DataBlock *output_block_ptr = operator_state->data_block_array_[output_block_idx].get();
    for (size_t query_id...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `output_block_row_id`

```
    OutputToDataBlockHelper output_to_data_block_helper;
    size_t output_block_row_id = 0;
    size_t output_block_idx = 0;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `output_data_blocks`

```
                                ResultCacheManager *cache_mgr,
                                const std::vector<std::unique_ptr<DataBlock>> &output_d...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `output_to_data_block_helper`

```

    OutputToDataBlockHelper output_to_data_block_helper;
    size_t output_block_row_id = 0;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## P

### `PhysicalIndexScan`

```
        case PhysicalOperatorType::kIndexScan: {
            cached_node = std::make_unique<CachedIndexScan>(query_ts, static_cast<const PhysicalIndex...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `PhysicalKnnScan`

```
        case PhysicalOperatorType::kKnnScan: {
            cached_node = std::make_unique<CachedKnnScan>(query_ts, static_cast<const PhysicalKnnScan *...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `PhysicalMatchSparseScan`

```
        case PhysicalOperatorType::kMatchSparseScan: {
            cached_node = std::make_unique<CachedMatchSparseScan>(query_ts, static_cast<const P...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `PhysicalMatchTensorScan`

```
        case PhysicalOperatorType::kMatchTensorScan: {
            cached_node = std::make_unique<CachedMatchTensorScan>(query_ts, static_cast<const P...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `PhysicalMergeKnn`

```
        case PhysicalOperatorType::kMergeKnn: {
            cached_node = std::make_unique<CachedKnnScan>(query_ts, static_cast<const PhysicalMergeKnn...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `PhysicalMergeMatchSparse`

```
        case PhysicalOperatorType::kMergeMatchSparse: {
            cached_node = std::make_unique<CachedMatchSparseScan>(query_ts, static_cast<const ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
    switch (operator_type_) {
        case PhysicalOperatorType::kKnnScan: {
            cached_node = std::make_unique<CachedKnnScan>(query_ts, stati...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `PhysicalScanBase`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index =...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `PlanBlockEntries`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index =...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `parallel_count`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index =...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_index_scan`

```
import :physical_merge_match_tensor;
import :physical_index_scan;
import :meta_info;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_knn_scan`

```
import :cached_index_scan;
import :physical_knn_scan;
import :physical_match_sparse_scan;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_match_sparse_scan`

```
import :physical_knn_scan;
import :physical_match_sparse_scan;
import :physical_match_tensor_scan;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_match_tensor_scan`

```
import :physical_match_sparse_scan;
import :physical_match_tensor_scan;
import :physical_merge_knn;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_merge_knn`

```
import :physical_match_tensor_scan;
import :physical_merge_knn;
import :physical_merge_match_sparse;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_merge_match_sparse`

```
import :physical_merge_knn;
import :physical_merge_match_sparse;
import :physical_merge_match_tensor;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_merge_match_tensor`

```
import :physical_merge_match_sparse;
import :physical_merge_match_tensor;
import :physical_index_scan;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_operator`

```
import :physical_scan_base;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :global_block_id;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `physical_scan_base`

```

module infinity_core:physical_scan_base.impl;

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `push_back`

```
        for (u64 block_id_in_task = 0; block_id_in_task < block_per_task; ++block_id_in_task) {
            task_result->push_back(global_blocks[globa...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## Q

### `QueryContext`

```
                                 i64 result_n,
                                 QueryContext *query_context,
                                 Operator...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `query`

```
import :column_vector;
import :query_context;
import :cached_node_base;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `query_context`

```
import :column_vector;
import :query_context;
import :cached_node_base;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `query_idx`

```
    DataBlock *output_block_ptr = operator_state->data_block_array_[output_block_idx].get();
    for (size_t query_idx = 0; query_idx < query_n; ++que...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `query_n`

```
    BlockIndex *block_index = base_table_ref_->block_index_.get();
    size_t query_n = raw_result_dists_list.size();
    if (query_n != 1u) {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `query_ts`

```
    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
    std::vector...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## R

### `ResultCacheManager`

```
    output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(), block_index, operator_state->data_block_array_);
    Res...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `RowID`

```
void PhysicalScanBase::SetOutput(const std::vector<char *> &raw_result_dists_list,
                                 const std::vector<RowID *> &row_id...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `raw_result_dists`

```

void PhysicalScanBase::SetOutput(const std::vector<char *> &raw_result_dists_list,
                                 const std::vector<RowID *> &row_i...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `raw_result_dists_list`

```

void PhysicalScanBase::SetOutput(const std::vector<char *> &raw_result_dists_list,
                                 const std::vector<RowID *> &row_i...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `residual`

```
    u64 block_per_task = all_block_count / parallel_count;
    u64 residual = all_block_count % parallel_count;

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `residual_idx`

```
    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> result(parallel_count, nullptr);
    for (size_t task_id = 0, global_block_id = 0, residu...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `resize`

```
        if (data_blocks[i].get() == nullptr) {
            data_blocks.resize(i);
            break;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `result`

```
import :meta_info;
import :result_cache_manager;
import :table_meta;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `result_cache_manager`

```
import :meta_info;
import :result_cache_manager;
import :table_meta;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `result_n`

```
                                 size_t result_size,
                                 i64 result_n,
                                 QueryContext *que...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `result_size`

```
                                 const std::vector<RowID *> &row_ids_list,
                                 size_t result_size,
                      ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `row_ids`

```
void PhysicalScanBase::SetOutput(const std::vector<char *> &raw_result_dists_list,
                                 const std::vector<RowID *> &row_id...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `row_ids_list`

```
void PhysicalScanBase::SetOutput(const std::vector<char *> &raw_result_dists_list,
                                 const std::vector<RowID *> &row_id...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `row_idx`

```
        size_t total_data_row_count = query_n * result_n;
        size_t row_idx = 0;
        do {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `SegmentID`

```

            SegmentID segment_id = row_ids[top_idx].segment_id_;
            SegmentOffset segment_offset = row_ids[top_idx].segment_offset_;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `SegmentOffset`

```
            SegmentID segment_id = row_ids[top_idx].segment_id_;
            SegmentOffset segment_offset = row_ids[top_idx].segment_offset_;
        ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `SetOutput`

```

void PhysicalScanBase::SetOutput(const std::vector<char *> &raw_result_dists_list,
                                 const std::vector<RowID *> &row_i...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Size`

```
                output_to_data_block_helper.AddOutputJobInfo(segment_id, block_id, column_id, block_offset, output_block_idx, i, output_block_row_id);...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `segment_id`

```
    global_blocks.reserve(all_block_count);
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        for (au...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `segment_id_`

```

            SegmentID segment_id = row_ids[top_idx].segment_id_;
            SegmentOffset segment_offset = row_ids[top_idx].segment_offset_;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `segment_info`

```
    global_blocks.reserve(all_block_count);
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_index_) {
        for (au...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `segment_offset`

```
            SegmentID segment_id = row_ids[top_idx].segment_id_;
            SegmentOffset segment_offset = row_ids[top_idx].segment_offset_;
        ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `segment_offset_`

```
            SegmentID segment_id = row_ids[top_idx].segment_id_;
            SegmentOffset segment_offset = row_ids[top_idx].segment_offset_;
        ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `shared_ptr`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalScanBase::PlanBlockEntries(i64 parallel_count) const {
    BlockIndex *block_index =...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `size`

```
    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> result(parallel_count, nullptr);
    for (size_t task_id = 0, global_block_id = 0, residu...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `size_t`

```
    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> result(parallel_count, nullptr);
    for (size_t task_id = 0, global_block_id = 0, residu...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `static_cast`

```
        case PhysicalOperatorType::kKnnScan: {
            cached_node = std::make_unique<CachedKnnScan>(query_ts, static_cast<const PhysicalKnnScan *...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `storage`

```
    output_block_ptr->Finalize();
    output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(), block_index, operator_...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `success`

```
    }
    bool success = cache_mgr->AddCache(std::move(cached_node), std::move(data_blocks));
    if (!success) {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `switch`

```
    std::unique_ptr<CachedNodeBase> cached_node;
    switch (operator_type_) {
        case PhysicalOperatorType::kKnnScan: {
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## T

### `TaskletCount`

```

size_t PhysicalScanBase::TaskletCount() { return base_table_ref_->block_index_->BlockCount(); }

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `table_info`

```

    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `table_info_`

```

    auto *table_info = base_table_ref_->table_info_.get();
    TxnTimeStamp query_ts = std::min(begin_ts, table_info->max_commit_ts_);
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `table_meta`

```
import :result_cache_manager;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `task_id`

```
    std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> result(parallel_count, nullptr);
    for (size_t task_id = 0, global_block_id = 0, residu...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `task_result`

```
        result[task_id] = std::make_shared<std::vector<GlobalBlockID>>();
        auto &task_result = result[task_id];
        task_result->reserve(bl...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `than`

```
    if (query_n != 1u) {
        UnrecoverableError(fmt::format("{}: Unexpected: more than 1 query?", __func__));
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `top_idx`

```
        RowID *row_ids = row_ids_list[query_idx];
        for (i64 top_idx = 0; top_idx < result_n; ++top_idx) {

```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `total_data_row_count`

```
    {
        size_t total_data_row_count = query_n * result_n;
        size_t row_idx = 0;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :global_block_id;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## U

### `Unexpected`

```
    if (query_n != 1u) {
        UnrecoverableError(fmt::format("{}: Unexpected: more than 1 query?", __func__));
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (query_n != 1u) {
        UnrecoverableError(fmt::format("{}: Unexpected: more than 1 query?", __func__));
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError("Unsupported operator type for cache");
        }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `u64`

```

    u64 all_block_count = block_index->BlockCount();
    u64 block_per_task = all_block_count / parallel_count;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `unique_ptr`

```
                                ResultCacheManager *cache_mgr,
                                const std::vector<std::unique_ptr<DataBlock>> &output_d...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `vector`

```
import :logger;
import :column_vector;
import :query_context;
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `void`

```

void PhysicalScanBase::SetOutput(const std::vector<char *> &raw_result_dists_list,
                                 const std::vector<RowID *> &row_i...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `while`

```
            row_idx += DEFAULT_BLOCK_CAPACITY;
        } while (row_idx < total_data_row_count);
    }
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_scan_base_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
