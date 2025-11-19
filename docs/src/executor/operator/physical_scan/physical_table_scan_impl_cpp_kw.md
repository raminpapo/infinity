# Keywords Index: physical_table_scan_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_table_scan_impl.cpp`
**Total Keywords:** 265

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `AppendWith`

```
                    u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY + visible_range.first;
                    output_ptr->column_vectors[outpu...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `add_row_id_`

```
std::shared_ptr<std::vector<std::string>> PhysicalTableScan::GetOutputNames() const {
    if (!add_row_id_)
        return base_table_ref_->column_nam...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `after`

```
                    // skip this block
                    LOG_TRACE(fmt::format("TableScan: block_ids_idx: {}, block_ids.size(): {}, skipped after ap...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `alias_`

```

std::string PhysicalTableScan::table_alias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `all`

```
    if (block_ids_idx >= block_ids_count) {
        // No data or all data is read
        table_scan_operator_state->SetComplete();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `already`

```

        // write_size = already read size = already write size
        write_capacity -= write_size;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `anything`

```

    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `apply`

```
                    // skip this block
                    LOG_TRACE(fmt::format("TableScan: block_ids_idx: {}, block_ids.size(): {}, skipped after ap...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `array`

```
void PhysicalTableScan::ExecuteInternal(QueryContext *query_context, TableScanOperatorState *table_scan_operator_state) {
    if (!table_scan_operator...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `assume`

```

    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `auto`

```
bool PhysicalTableScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *table_scan_operator_state = static_cast<TableS...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `available_capacity`

```
    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity()...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `BeginTS`

```

    TxnTimeStamp begin_ts = query_context->GetNewTxn()->BeginTS();
    TxnTimeStamp commit_ts = query_context->GetNewTxn()->CommitTS();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `BlockCount`

```

size_t PhysicalTableScan::BlockEntryCount() const { return base_table_ref_->block_index_->BlockCount(); }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `BlockEntryCount`

```

size_t PhysicalTableScan::BlockEntryCount() const { return base_table_ref_->block_index_->BlockCount(); }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `BlockIndex`

```
    TableScanFunctionData *table_scan_function_data_ptr = table_scan_operator_state->table_scan_function_data_.get();
    const BlockIndex *block_inde...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `BlockMeta`

```

        BlockMeta *current_block_meta = block_index->GetBlockMeta(segment_id, block_id);

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `BlockOffset`

```

        std::pair<BlockOffset, BlockOffset> visible_range;
        bool has_next = range_state->Next(visible_range);
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `back`

```
    for (auto &name : *base_table_ref_->column_names_)
        dst->emplace_back(name);
    dst->emplace_back(COLUMN_NAME_ROW_ID);
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `base_table_ref`

```
import :table_scan_function_data;
import :base_table_ref;
import :block_index;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `base_table_ref_`

```
    if (!add_row_id_)
        return base_table_ref_->column_names_;
    auto dst = std::make_shared<std::vector<std::string>>();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `begin_ts`

```

    TxnTimeStamp begin_ts = query_context->GetNewTxn()->BeginTS();
    TxnTimeStamp commit_ts = query_context->GetNewTxn()->CommitTS();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block`

```
import :operator_state;
import :global_block_id;
import :data_block;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_filter`

```
            // new block, check FastRoughFilter
            std::shared_ptr<FastRoughFilter> block_filter;
            status = current_block_meta->Ge...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_id`

```
import :operator_state;
import :global_block_id;
import :data_block;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_id_`

```
        for (auto &global_block_id : *block_ids) {
            out += fmt::format("({},{}) ", global_block_id.segment_id_, global_block_id.block_id_);...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_ids`

```
    const BlockIndex *block_index = table_scan_function_data_ptr->block_index_;
    std::vector<GlobalBlockID> *block_ids = table_scan_function_data_p...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_ids_count`

```
    u64 &block_ids_idx = table_scan_function_data_ptr->current_block_ids_idx_;
    size_t block_ids_count = block_ids->size();
    if (block_ids_idx >...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_ids_idx`

```
    const std::vector<size_t> &column_ids = table_scan_function_data_ptr->column_ids_;
    u64 &block_ids_idx = table_scan_function_data_ptr->current_...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_index`

```
import :base_table_ref;
import :block_index;
import :default_values;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_index_`

```

size_t PhysicalTableScan::BlockEntryCount() const { return base_table_ref_->block_index_->BlockCount(); }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_meta`

```
import :new_txn;
import :block_meta;
import :new_catalog;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `block_offset_end`

```
                    ColumnMeta column_meta(column_id, *current_block_meta);
                    size_t row_cnt = range_state->block_offset_end();
    ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `bool`

```

bool PhysicalTableScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *table_scan_operator_state = static_cast<Table...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `break`

```
            // output is full
            break;
        }
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## C

### `COLUMN_IDENTIFIER_CREATE`

```
                }
                case COLUMN_IDENTIFIER_CREATE: {
                    Status status = NewCatalog::GetCreateTSVector(*current_block_me...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_DELETE`

```
                }
                case COLUMN_IDENTIFIER_DELETE: {
                    Status status = NewCatalog::GetDeleteTSVector(*current_block_me...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_ROW_ID`

```
    column_ids_ = base_table_ref_->column_ids_;
    column_ids_.push_back(COLUMN_IDENTIFIER_ROW_ID);
    return column_ids_;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `COLUMN_NAME_ROW_ID`

```
        dst->emplace_back(name);
    dst->emplace_back(COLUMN_NAME_ROW_ID);
    return dst;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `ColumnIDs`

```

std::vector<size_t> &PhysicalTableScan::ColumnIDs() const {
    if (!add_row_id_)
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `ColumnMeta`

```
                    ColumnVector column_vector;
                    ColumnMeta column_meta(column_id, *current_block_meta);
                    size_t...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `ColumnVector`

```
                default: {
                    ColumnVector column_vector;
                    ColumnMeta column_meta(column_id, *current_block_meta);
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `ColumnVectorMode`

```
                    Status status =
                        NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_cnt, ColumnVect...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `CommitTS`

```
    TxnTimeStamp begin_ts = query_context->GetNewTxn()->BeginTS();
    TxnTimeStamp commit_ts = query_context->GetNewTxn()->CommitTS();

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `case`

```
            switch (column_id) {
                case COLUMN_IDENTIFIER_ROW_ID: {
                    u32 segment_offset = block_id * DEFAULT_BLOCK_CA...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `check`

```

            // new block, check FastRoughFilter
            std::shared_ptr<FastRoughFilter> block_filter;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `column_id`

```
    if (!add_row_id_)
        return base_table_ref_->column_ids_;
    if (!column_ids_.empty())
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `column_ids`

```
    if (!add_row_id_)
        return base_table_ref_->column_ids_;
    if (!column_ids_.empty())
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `column_ids_`

```
    if (!add_row_id_)
        return base_table_ref_->column_ids_;
    if (!column_ids_.empty())
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `column_meta`

```
import :new_catalog;
import :column_meta;
import :status;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `column_names_`

```
    if (!add_row_id_)
        return base_table_ref_->column_names_;
    auto dst = std::make_shared<std::vector<std::string>>();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `column_types_`

```
    if (!add_row_id_)
        return base_table_ref_->column_types_;
    auto dst = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `column_vector`

```
import :logger;
import :column_vector;
import :meta_info;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `column_vectors`

```
                    u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY + visible_range.first;
                    output_ptr->column_vectors[outpu...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `commit_ts`

```
    TxnTimeStamp begin_ts = query_context->GetNewTxn()->BeginTS();
    TxnTimeStamp commit_ts = query_context->GetNewTxn()->CommitTS();

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<std::vector<std::string>> PhysicalTableScan::GetOutputNames() const {
    if (!add_row_id_)
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `continue`

```
                    ++block_ids_idx;
                    continue;
                } else {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `current`

```
    const std::vector<size_t> &column_ids = table_scan_function_data_ptr->column_ids_;
    u64 &block_ids_idx = table_scan_function_data_ptr->current_...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `current_block_ids_idx_`

```
    const std::vector<size_t> &column_ids = table_scan_function_data_ptr->column_ids_;
    u64 &block_ids_idx = table_scan_function_data_ptr->current_...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `current_block_meta`

```

        BlockMeta *current_block_meta = block_index->GetBlockMeta(segment_id, block_id);

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
                case COLUMN_IDENTIFIER_ROW_ID: {
                    u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY + visible_range.first;
   ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `DataBlock`

```

    table_scan_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
    DataBlock *output_ptr = table_scan_operator_state->dat...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalTableScan::GetOutputTypes() const {
    if (!add_row_id_)
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `data`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `data_block`

```
import :global_block_id;
import :data_block;
import :table_scan_function_data;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `data_block_array_`

```
void PhysicalTableScan::ExecuteInternal(QueryContext *query_context, TableScanOperatorState *table_scan_operator_state) {
    if (!table_scan_operator...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import row_id;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `default`

```
import :block_index;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `default_values`

```
import :block_index;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `dst`

```
        return base_table_ref_->column_names_;
    auto dst = std::make_shared<std::vector<std::string>>();
    dst->reserve(base_table_ref_->column_n...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## E

### `Evaluate`

```
            if (status.ok()) {
                if (fast_rough_filter_evaluator_ and !fast_rough_filter_evaluator_->Evaluate(begin_ts, *block_filter)) ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalTableScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *table_scan_operator_state = static_cast<Table...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `ExecuteInternal`

```
    auto *table_scan_operator_state = static_cast<TableScanOperatorState *>(operator_state);
    ExecuteInternal(query_context, table_scan_operator_st...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `else`

```
                    continue;
                } else {
                    LOG_TRACE(fmt::format("TableScan: block_ids_idx: {}, block_ids.size(): {}, ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `emplace_back`

```
    for (auto &name : *base_table_ref_->column_names_)
        dst->emplace_back(name);
    dst->emplace_back(COLUMN_NAME_ROW_ID);
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `empty`

```
        return base_table_ref_->column_ids_;
    if (!column_ids_.empty())
        return column_ids_;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `endif`

```
    }
#endif

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## F

### `FastRoughFilter`

```

            // new block, check FastRoughFilter
            std::shared_ptr<FastRoughFilter> block_filter;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Finalize`

```

    output_ptr->Finalize();
}
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `fast_rough_filter_evaluator_`

```
            if (status.ok()) {
                if (fast_rough_filter_evaluator_ and !fast_rough_filter_evaluator_->Evaluate(begin_ts, *block_filter)) ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `first`

```
        bool has_next = range_state->Next(visible_range);
        if (!has_next || visible_range.first == visible_range.second) {
            // we ha...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `fmt`

```
        for (auto &global_block_id : *block_ids) {
            out += fmt::format("({},{}) ", global_block_id.segment_id_, global_block_id.block_id_);...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `format`

```
        for (auto &global_block_id : *block_ids) {
            out += fmt::format("({},{}) ", global_block_id.segment_id_, global_block_id.block_id_);...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `fresh`

```

    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `from`

```
        if (!has_next || visible_range.first == visible_range.second) {
            // we have read all data from current block, move to next block
  ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `full`

```
        if (write_capacity == 0) {
            // output is full
            break;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## G

### `GetBlockMeta`

```

        BlockMeta *current_block_meta = block_index->GetBlockMeta(segment_id, block_id);

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GetBlockVisibleRange`

```
            range_state = NewTxnGetVisibleRangeState();
            Status status = NewCatalog::GetBlockVisibleRange(*current_block_meta, begin_ts, co...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GetColumnVector`

```
                    Status status =
                        NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_cnt, ColumnVect...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GetCreateTSVector`

```
                case COLUMN_IDENTIFIER_CREATE: {
                    Status status = NewCatalog::GetCreateTSVector(*current_block_meta,
              ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GetDeleteTSVector`

```
                case COLUMN_IDENTIFIER_DELETE: {
                    Status status = NewCatalog::GetDeleteTSVector(*current_block_meta,
              ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GetFastRoughFilter`

```
            std::shared_ptr<FastRoughFilter> block_filter;
            status = current_block_meta->GetFastRoughFilter(block_filter);
            if (...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GetNewTxn`

```

    TxnTimeStamp begin_ts = query_context->GetNewTxn()->BeginTS();
    TxnTimeStamp commit_ts = query_context->GetNewTxn()->CommitTS();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalTableScan::GetOutputNames() const {
    if (!add_row_id_)
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalTableScan::GetOutputTypes() const {
    if (!add_row_id_)
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `GlobalBlockID`

```
    const BlockIndex *block_index = table_scan_function_data_ptr->block_index_;
    std::vector<GlobalBlockID> *block_ids = table_scan_function_data_p...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `get`

```
    table_scan_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
    DataBlock *output_ptr = table_scan_operator_state->data...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `get_column_def`

```
                    Status status =
                        NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_cnt, ColumnVect...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `get_visible_range_state_`

```

        std::optional<NewTxnGetVisibleRangeState> &range_state = table_scan_function_data_ptr->get_visible_range_state_;
        if (!range_state) {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `global_block_id`

```
import :operator_state;
import :global_block_id;
import :data_block;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `global_block_ids_`

```
    const BlockIndex *block_index = table_scan_function_data_ptr->block_index_;
    std::vector<GlobalBlockID> *block_ids = table_scan_function_data_p...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## H

### `Here`

```

    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `has`

```
#ifdef INFINITY_DEBUG
    // This part has performance issue
    {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `has_next`

```
        std::pair<BlockOffset, BlockOffset> visible_range;
        bool has_next = range_state->Next(visible_range);
        if (!has_next || visible_...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `have`

```

    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```

#ifdef INFINITY_DEBUG
    // This part has performance issue
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Init`

```

void PhysicalTableScan::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `ifdef`

```

#ifdef INFINITY_DEBUG
    // This part has performance issue
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `import`

```

import :physical_table_scan;
import :query_context;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_table_scan.impl;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_table_scan.impl;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `into`

```

    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `issue`

```
#ifdef INFINITY_DEBUG
    // This part has performance issue
    {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `LOG_TRACE`

```
        }
        LOG_TRACE(fmt::format("TableScan: block_ids: {}", out));
    }
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `LogicalType`

```
        dst->emplace_back(type);
    dst->emplace_back(std::make_shared<DataType>(LogicalType::kRowID));
    return dst;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :column_vector;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `logical_type`

```
import row_id;
import logical_type;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## M

### `MakeUniquePtr`

```

    table_scan_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
    DataBlock *output_ptr = table_scan_operator_state->dat...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `make_shared`

```
        return base_table_ref_->column_names_;
    auto dst = std::make_shared<std::vector<std::string>>();
    dst->reserve(base_table_ref_->column_n...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `meta_info`

```
import :column_vector;
import :meta_info;
import :new_txn;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `min`

```

        auto write_size = std::min(write_capacity, size_t(visible_range.second - visible_range.first));
        size_t output_column_id{0};
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_table_scan.impl;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `move`

```
        if (!has_next || visible_range.first == visible_range.second) {
            // we have read all data from current block, move to next block
  ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## N

### `NewCatalog`

```
            range_state = NewTxnGetVisibleRangeState();
            Status status = NewCatalog::GetBlockVisibleRange(*current_block_meta, begin_ts, co...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```

        std::optional<NewTxnGetVisibleRangeState> &range_state = table_scan_function_data_ptr->get_visible_range_state_;
        if (!range_state) {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Next`

```
        std::pair<BlockOffset, BlockOffset> visible_range;
        bool has_next = range_state->Next(visible_range);
        if (!has_next || visible_...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `never`

```

    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `new`

```
import :meta_info;
import :new_txn;
import :block_meta;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `new_catalog`

```
import :block_meta;
import :new_catalog;
import :column_meta;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `new_txn`

```
import :meta_info;
import :new_txn;
import :block_meta;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `next`

```
        std::pair<BlockOffset, BlockOffset> visible_range;
        bool has_next = range_state->Next(visible_range);
        if (!has_next || visible_...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalTableScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *table_scan_operator_state = static_cast<Table...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :global_block_id;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `optional`

```

        std::optional<NewTxnGetVisibleRangeState> &range_state = table_scan_function_data_ptr->get_visible_range_state_;
        if (!range_state) {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `out`

```
    if (!table_scan_operator_state->data_block_array_.empty()) {
        UnrecoverableError("Table scan output data block array should be empty");
   ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `output`

```
    if (!table_scan_operator_state->data_block_array_.empty()) {
        UnrecoverableError("Table scan output data block array should be empty");
   ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `output_column_id`

```
        auto write_size = std::min(write_capacity, size_t(visible_range.second - visible_range.first));
        size_t output_column_id{0};
        fo...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `output_ptr`

```
    table_scan_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
    DataBlock *output_ptr = table_scan_operator_state->data...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## P

### `PhysicalTableScan`

```

void PhysicalTableScan::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `pair`

```

        std::pair<BlockOffset, BlockOffset> visible_range;
        bool has_next = range_state->Next(visible_range);
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `part`

```
import std;
import third_party;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `performance`

```
#ifdef INFINITY_DEBUG
    // This part has performance issue
    {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `physical_table_scan`

```

module infinity_core:physical_table_scan.impl;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `push_back`

```
    column_ids_ = base_table_ref_->column_ids_;
    column_ids_.push_back(COLUMN_IDENTIFIER_ROW_ID);
    return column_ids_;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalTableScan::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `query_context`

```
import :physical_table_scan;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            if (!status.ok()) {
                RecoverableError(status);
            }
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `RowID`

```
        dst->emplace_back(type);
    dst->emplace_back(std::make_shared<DataType>(LogicalType::kRowID));
    return dst;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `range_state`

```

        std::optional<NewTxnGetVisibleRangeState> &range_state = table_scan_function_data_ptr->get_visible_range_state_;
        if (!range_state) {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `read`

```
    if (block_ids_idx >= block_ids_count) {
        // No data or all data is read
        table_scan_operator_state->SetComplete();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `reset`

```
            ++block_ids_idx;
            range_state.reset();
            continue;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `return`

```
    ExecuteInternal(query_context, table_scan_operator_state);
    return true;
}
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `row_cnt`

```
                    ColumnMeta column_meta(column_id, *current_block_meta);
                    size_t row_cnt = range_state->block_offset_end();
    ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `row_id`

```
import data_type;
import row_id;
import logical_type;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `SetBlockOffsetBegin`

```
        write_capacity -= write_size;
        range_state->SetBlockOffsetBegin(visible_range.first + write_size);
    }
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `SetComplete`

```
        // No data or all data is read
        table_scan_operator_state->SetComplete();
        return;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Status`

```
            range_state = NewTxnGetVisibleRangeState();
            Status status = NewCatalog::GetBlockVisibleRange(*current_block_meta, begin_ts, co...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `scan`

```

module infinity_core:physical_table_scan.impl;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `second`

```
        bool has_next = range_state->Next(visible_range);
        if (!has_next || visible_range.first == visible_range.second) {
            // we ha...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `segment_id`

```
        for (auto &global_block_id : *block_ids) {
            out += fmt::format("({},{}) ", global_block_id.segment_id_, global_block_id.block_id_);...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `segment_id_`

```
        for (auto &global_block_id : *block_ids) {
            out += fmt::format("({},{}) ", global_block_id.segment_id_, global_block_id.block_id_);...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `segment_offset`

```
                case COLUMN_IDENTIFIER_ROW_ID: {
                    u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY + visible_range.first;
   ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::vector<std::string>> PhysicalTableScan::GetOutputNames() const {
    if (!add_row_id_)
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `should`

```
    if (!table_scan_operator_state->data_block_array_.empty()) {
        UnrecoverableError("Table scan output data block array should be empty");
   ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `size`

```
    auto dst = std::make_shared<std::vector<std::string>>();
    dst->reserve(base_table_ref_->column_names_->size() + 1);
    for (auto &name : *base...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `size_t`

```

size_t PhysicalTableScan::BlockEntryCount() const { return base_table_ref_->block_index_->BlockCount(); }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `skip`

```
                if (fast_rough_filter_evaluator_ and !fast_rough_filter_evaluator_->Evaluate(begin_ts, *block_filter)) {
                    // skip t...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `skipped`

```
                    // skip this block
                    LOG_TRACE(fmt::format("TableScan: block_ids_idx: {}, block_ids.size(): {}, skipped after ap...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalTableScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *table_scan_operator_state = static_cast<TableS...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `status`

```
import :column_meta;
import :status;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> PhysicalTableScan::GetOutputNames() const {
    if (!add_row_id_)
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `switch`

```
        for (auto column_id : column_ids) {
            switch (column_id) {
                case COLUMN_IDENTIFIER_ROW_ID: {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## T

### `TODO`

```
        if (!range_state) {
            // TODO
            range_state = NewTxnGetVisibleRangeState();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `Table`

```

void PhysicalTableScan::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `TableIndex`

```

u64 PhysicalTableScan::TableIndex() const { return base_table_ref_->table_index_; }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `TableScan`

```

void PhysicalTableScan::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `TableScanFunctionData`

```

    TableScanFunctionData *table_scan_function_data_ptr = table_scan_operator_state->table_scan_function_data_.get();
    const BlockIndex *block_ind...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `TableScanOperatorState`

```
bool PhysicalTableScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *table_scan_operator_state = static_cast<TableS...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `This`

```
#ifdef INFINITY_DEBUG
    // This part has performance issue
    {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `TxnTimeStamp`

```

    TxnTimeStamp begin_ts = query_context->GetNewTxn()->BeginTS();
    TxnTimeStamp commit_ts = query_context->GetNewTxn()->CommitTS();
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `table_alias`

```

std::string PhysicalTableScan::table_alias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `table_index_`

```

u64 PhysicalTableScan::TableIndex() const { return base_table_ref_->table_index_; }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `table_scan_function_data`

```
import :data_block;
import :table_scan_function_data;
import :base_table_ref;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `table_scan_function_data_`

```

    TableScanFunctionData *table_scan_function_data_ptr = table_scan_operator_state->table_scan_function_data_.get();
    const BlockIndex *block_ind...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `table_scan_function_data_ptr`

```

    TableScanFunctionData *table_scan_function_data_ptr = table_scan_operator_state->table_scan_function_data_.get();
    const BlockIndex *block_ind...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `table_scan_operator_state`

```
bool PhysicalTableScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *table_scan_operator_state = static_cast<TableS...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `true`

```
    ExecuteInternal(query_context, table_scan_operator_state);
    return true;
}
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!table_scan_operator_state->data_block_array_.empty()) {
        UnrecoverableError("Table scan output data block array should be empty");
   ...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `u16`

```
        u32 segment_id = block_ids->at(block_ids_idx).segment_id_;
        u16 block_id = block_ids->at(block_ids_idx).block_id_;

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `u32`

```
    while (block_ids_idx < block_ids_count) {
        u32 segment_id = block_ids->at(block_ids_idx).segment_id_;
        u16 block_id = block_ids->at(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `u64`

```

u64 PhysicalTableScan::TableIndex() const { return base_table_ref_->table_index_; }

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `vector`

```
import :logger;
import :column_vector;
import :meta_info;
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `visible_range`

```

        std::optional<NewTxnGetVisibleRangeState> &range_state = table_scan_function_data_ptr->get_visible_range_state_;
        if (!range_state) {
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `void`

```

void PhysicalTableScan::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `while`

```
    auto write_capacity = output_ptr->available_capacity();
    while (block_ids_idx < block_ids_count) {
        u32 segment_id = block_ids->at(block...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `write`

```
    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity()...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `write_capacity`

```
    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity()...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `write_size`

```

        auto write_size = std::min(write_capacity, size_t(visible_range.second - visible_range.first));
        size_t output_column_id{0};
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `written`

```

    // Here we assume output is a fresh data block, we have never written anything into it.
    auto write_capacity = output_ptr->available_capacity(...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_table_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
