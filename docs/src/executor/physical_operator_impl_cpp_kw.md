# Keywords Index: physical_operator_impl.cpp

**Source:** `src/executor/physical_operator_impl.cpp`
**Total Keywords:** 252

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `AddOutputJobInfo`

```
                output_to_data_block_helper
                    .AddOutputJobInfo(segment_id, block_id, load_metas[k].binding_.column_idx, block_offse...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `After`

```
    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const au...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `auto`

```

    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `BaseTableRef`

```
                                 OperatorState *operator_state,
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableR...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `BeginTS`

```
    }
    //    TxnTimeStamp begin_ts = query_context->GetTxn()->BeginTS();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `BlockEntry`

```
    auto cache_block_id = std::numeric_limits<BlockID>::max();
    // BlockEntry *cache_block_entry = nullptr;
    BlockMeta *cached_block_meta = null...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `BlockID`

```
    auto cache_segment_id = std::numeric_limits<SegmentID>::max();
    auto cache_block_id = std::numeric_limits<BlockID>::max();
    // BlockEntry *c...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `BlockIndex`

```
void OutputToDataBlockHelper::OutputToDataBlock(BufferManager *buffer_mgr,
                                                const BlockIndex *block_ind...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `BlockMeta`

```
    // BlockEntry *cache_block_entry = nullptr;
    BlockMeta *cached_block_meta = nullptr;
    size_t cached_block_row_cnt = 0;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `BufferManager`

```

void OutputToDataBlockHelper::OutputToDataBlock(BufferManager *buffer_mgr,
                                                const BlockIndex *block_in...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `base_table_ref`

```
import :query_context;
import :base_table_ref;
import :infinity_exception;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `begin`

```
    }
    //    TxnTimeStamp begin_ts = query_context->GetTxn()->BeginTS();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `begin_ts`

```
    }
    //    TxnTimeStamp begin_ts = query_context->GetTxn()->BeginTS();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `binding_`

```
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const auto table_refs_it = table_refs.find(load_me...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `block_id`

```
            u32 segment_offset = row_id.segment_offset_;
            u16 block_id = segment_offset / DEFAULT_BLOCK_CAPACITY;
            u16 block_off...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `block_index`

```
import :buffer_manager;
import :block_index;
import :block_meta;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `block_index_`

```
    output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(),
                                                  table_...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `block_meta`

```
import :block_index;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `block_offset`

```
            u16 block_id = segment_offset / DEFAULT_BLOCK_CAPACITY;
            u16 block_offset = segment_offset % DEFAULT_BLOCK_CAPACITY;
          ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `buffer_manager`

```
import :cached_match;
import :buffer_manager;
import :block_index;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `buffer_mgr`

```

void OutputToDataBlockHelper::OutputToDataBlock(BufferManager *buffer_mgr,
                                                const BlockIndex *block_in...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `ColumnID`

```
    size_t cached_block_row_cnt = 0;
    auto cache_column_id = std::numeric_limits<ColumnID>::max();
    ColumnVector cache_column_vector;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `ColumnMeta`

```
            // LOG_TRACE(fmt::format("Get column vector from segment_id: {}, block_id: {}, column_id: {}", segment_id, block_id, column_id));
        ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `ColumnVector`

```

        // Filling ColumnVector
        for (size_t j = 0; j < load_column_count; ++j) {
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `ColumnVectorMode`

```
                                        cached_block_row_cnt,
                                        ColumnVectorMode::kReadOnly,
                   ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `ColumnVectorType`

```
            auto column_vector_type =
                (load_metas[j].type_->type() == LogicalType::kBoolean) ? ColumnVectorType::kCompactBit : ColumnV...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `cache_block_entry`

```
    auto cache_block_id = std::numeric_limits<BlockID>::max();
    // BlockEntry *cache_block_entry = nullptr;
    BlockMeta *cached_block_meta = null...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `cache_block_id`

```
    auto cache_segment_id = std::numeric_limits<SegmentID>::max();
    auto cache_block_id = std::numeric_limits<BlockID>::max();
    // BlockEntry *c...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `cache_column_id`

```
    size_t cached_block_row_cnt = 0;
    auto cache_column_id = std::numeric_limits<ColumnID>::max();
    ColumnVector cache_column_vector;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `cache_column_vector`

```
    auto cache_column_id = std::numeric_limits<ColumnID>::max();
    ColumnVector cache_column_vector;
    std::vector<std::pair<SegmentID, BlockID>> ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `cache_segment_id`

```

    auto cache_segment_id = std::numeric_limits<SegmentID>::max();
    auto cache_block_id = std::numeric_limits<BlockID>::max();
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `cached_block_meta`

```
    // BlockEntry *cache_block_entry = nullptr;
    BlockMeta *cached_block_meta = nullptr;
    size_t cached_block_row_cnt = 0;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `cached_block_row_cnt`

```
    BlockMeta *cached_block_meta = nullptr;
    size_t cached_block_row_cnt = 0;
    auto cache_column_id = std::numeric_limits<ColumnID>::max();
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `cached_match`

```
import :data_block;
import :cached_match;
import :buffer_manager;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `capacity`

```
        u16 row_count = input_block->row_count();
        size_t capacity = input_block->capacity();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `clear`

```
    }
    output_job_infos.clear();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column`

```
import :operator_state;
import :column_vector;
import :query_context;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column_count`

```
        auto input_block = operator_state->prev_op_state_->data_block_array_[i].get();
        size_t load_column_count = load_metas_->size();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column_id`

```

        auto row_column_id = input_block->column_count() - 1;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column_idx`

```
                output_to_data_block_helper
                    .AddOutputJobInfo(segment_id, block_id, load_metas[k].binding_.column_idx, block_offse...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :new_catalog;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column_name_`

```
        for (auto &load_meta : *ptr) {
            output_names->insert(output_names->begin() + load_meta.index_, load_meta.column_name_);
        }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column_vector`

```
import :operator_state;
import :column_vector;
import :query_context;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column_vector_type`

```
            std::shared_ptr<ColumnVector> column_vector = ColumnVector::Make(load_metas[j].type_);
            auto column_vector_type =
             ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `column_vectors`

```
        auto val_for_update = cache_column_vector.GetValueByIndex(block_offset);
        output_data_blocks[output_block_id]->column_vectors[output_co...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `columnar`

```
    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const au...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `const`

```

std::string PhysicalOperator::GetName() const { return PhysicalOperatorToString(operator_type_); }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `continue`

```
                segment_block_ids_without_blockmeta.emplace_back(segment_id, block_id);
                continue;
            }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
            u32 segment_offset = row_id.segment_offset_;
            u16 block_id = segment_offset / DEFAULT_BLOCK_CAPACITY;
            u16 block_off...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `DataBlock`

```

    OutputToDataBlockHelper output_to_data_block_helper;
    for (size_t i = 0; i < operator_state->prev_op_state_->data_block_array_.size(); ++i) {
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalCommonFunctionUsingLoadMeta::GetOutputTypes(const PhysicalOperator &op) {
    auto pr...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `data_block`

```
import :logger;
import :data_block;
import :cached_match;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `data_block_array_`

```
    OutputToDataBlockHelper output_to_data_block_helper;
    for (size_t i = 0; i < operator_state->prev_op_state_->data_block_array_.size(); ++i) {
 ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `default_values`

```
import :physical_operator_type;
import :default_values;
import :operator_state;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `different`

```
    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const au...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## E

### `each`

```
    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const au...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `else`

```
                cache_column_id = std::numeric_limits<ColumnID>::max();
            } else {
                segment_block_ids_without_blockmeta.empla...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `emplace_back`

```
            } else {
                segment_block_ids_without_blockmeta.emplace_back(segment_id, block_id);
                continue;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `empty`

```
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) {
    if (load_metas_.get() == nullptr || load...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `end`

```
    const auto table_refs_it = table_refs.find(load_metas[0].binding_.table_idx);
    if (table_refs_it == table_refs.end()) {
        UnrecoverableEr...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## F

### `FIXME`

```
    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const au...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `Filling`

```

        // Filling ColumnVector
        for (size_t j = 0; j < load_column_count; ++j) {
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `Finalize`

```
            column_vector->Initialize(column_vector_type, capacity);
            column_vector->Finalize(row_count);
            input_block->InsertVe...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `find`

```
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const auto table_refs_it = table_refs.find(load_me...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `first`

```
        for (auto &segment_block_id : segment_block_ids_without_blockmeta) {
            oss << fmt::format("({}, {}) ", segment_block_id.first, segme...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `fmt`

```
        if (column_id != cache_column_id) {
            // LOG_TRACE(fmt::format("Get column vector from segment_id: {}, block_id: {}, column_id: {}",...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `format`

```
        if (column_id != cache_column_id) {
            // LOG_TRACE(fmt::format("Get column vector from segment_id: {}, block_id: {}, column_id: {}",...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `found`

```
    if (table_refs_it == table_refs.end()) {
        UnrecoverableError("TableRef not found");
    }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `from`

```
        if (column_id != cache_column_id) {
            // LOG_TRACE(fmt::format("Get column vector from segment_id: {}, block_id: {}, column_id: {}",...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## G

### `Get`

```

std::string PhysicalOperator::GetName() const { return PhysicalOperatorToString(operator_type_); }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetBlockMeta`

```
            cache_block_id = block_id;
            cached_block_meta = block_index->GetBlockMeta(segment_id, block_id);
            if (cached_block_m...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetColumnVector`

```
            ColumnMeta column_meta(column_id, *cached_block_meta);
            NewCatalog::GetColumnVector(column_meta,
                              ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetName`

```

std::string PhysicalOperator::GetName() const { return PhysicalOperatorToString(operator_type_); }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(const PhysicalOperator &op) {
    auto prev_output_name...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalCommonFunctionUsingLoadMeta::GetOutputTypes(const PhysicalOperator &op) {
    auto pr...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetRowCnt1`

```
            if (cached_block_meta != nullptr) {
                std::tie(cached_block_row_cnt, status) = cached_block_meta->GetRowCnt1();
            ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetTxn`

```
    }
    //    TxnTimeStamp begin_ts = query_context->GetTxn()->BeginTS();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetValue`

```
            // If late materialization needs to be optional, then this needs to be modified
            RowID row_id = input_block->GetValue(row_colum...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `GetValueByIndex`

```
        }
        auto val_for_update = cache_column_vector.GetValueByIndex(block_offset);
        output_data_blocks[output_block_id]->column_vectors...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `get`

```
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) {
    if (load_metas_.get() == nullptr || load...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `get_column_def`

```
            NewCatalog::GetColumnVector(column_meta,
                                        column_meta.get_column_def(),
                           ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `Initialize`

```
                (load_metas[j].type_->type() == LogicalType::kBoolean) ? ColumnVectorType::kCompactBit : ColumnVectorType::kFlat;
            column_v...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `InputLoad`

```

void PhysicalOperator::InputLoad(QueryContext *query_context,
                                 OperatorState *operator_state,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `InsertVector`

```
            column_vector->Finalize(row_count);
            input_block->InsertVector(column_vector, load_metas[j].index_);
        }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `import`

```

import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `include`

```

#include <string>
#include <vector>
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `index_`

```
            column_vector->Finalize(row_count);
            input_block->InsertVector(column_vector, load_metas[j].index_);
        }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_operator.impl;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_operator.impl;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `infinity_exception`

```
import :base_table_ref;
import :infinity_exception;
import :result_cache_manager;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `input_block`

```
    for (size_t i = 0; i < operator_state->prev_op_state_->data_block_array_.size(); ++i) {
        auto input_block = operator_state->prev_op_state_-...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `insert`

```
        for (auto &load_meta : *ptr) {
            output_names->insert(output_names->begin() + load_meta.index_, load_meta.column_name_);
        }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `LOG_TRACE`

```
        if (column_id != cache_column_id) {
            // LOG_TRACE(fmt::format("Get column vector from segment_id: {}, block_id: {}, column_id: {}",...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `LOG_WARN`

```
        }
        LOG_WARN(fmt::format("BlockMeta not found. (segment_id, block_id): [ {}]", oss.str()));
    }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `LoadMetas`

```
    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const au...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `LogicalType`

```
            auto column_vector_type =
                (load_metas[j].type_->type() == LogicalType::kBoolean) ? ColumnVectorType::kCompactBit : ColumnV...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `late`

```
        for (size_t j = 0; j < row_count; ++j) {
            // If late materialization needs to be optional, then this needs to be modified
         ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `left`

```
std::shared_ptr<std::vector<std::string>> PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(const PhysicalOperator &op) {
    auto prev_output_names...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `load_column_count`

```
        auto input_block = operator_state->prev_op_state_->data_block_array_[i].get();
        size_t load_column_count = load_metas_->size();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `load_meta`

```
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) {
    if (load_metas_.get() == nullptr || load...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `load_metas`

```
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) {
    if (load_metas_.get() == nullptr || load...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `load_metas_`

```
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) {
    if (load_metas_.get() == nullptr || load...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `logger`

```
import :result_cache_manager;
import :logger;
import :data_block;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## M

### `Make`

```
        for (size_t j = 0; j < load_column_count; ++j) {
            std::shared_ptr<ColumnVector> column_vector = ColumnVector::Make(load_metas[j].ty...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `make_shared`

```
    auto prev_output_names = op.left()->GetOutputNames();
    auto output_names = std::make_shared<std::vector<std::string>>(*prev_output_names);
    ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `materialization`

```
        for (size_t j = 0; j < row_count; ++j) {
            // If late materialization needs to be optional, then this needs to be modified
         ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `max`

```

    auto cache_segment_id = std::numeric_limits<SegmentID>::max();
    auto cache_block_id = std::numeric_limits<BlockID>::max();
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `modified`

```
        for (size_t j = 0; j < row_count; ++j) {
            // If late materialization needs to be optional, then this needs to be modified
         ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## N

### `NewCatalog`

```
            ColumnMeta column_meta(column_id, *cached_block_meta);
            NewCatalog::GetColumnVector(column_meta,
                              ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `needs`

```
        for (size_t j = 0; j < row_count; ++j) {
            // If late materialization needs to be optional, then this needs to be modified
         ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `new_catalog`

```
import :column_meta;
import :new_catalog;
import :status;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `nullptr`

```
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableRef>> &table_refs) {
    if (load_metas_.get() == nullptr || load...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `numeric_limits`

```

    auto cache_segment_id = std::numeric_limits<SegmentID>::max();
    auto cache_block_id = std::numeric_limits<BlockID>::max();
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## O

### `OperatorState`

```
void PhysicalOperator::InputLoad(QueryContext *query_context,
                                 OperatorState *operator_state,
                        ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `OutputToDataBlock`

```

    OutputToDataBlockHelper output_to_data_block_helper;
    for (size_t i = 0; i < operator_state->prev_op_state_->data_block_array_.size(); ++i) {
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `OutputToDataBlockHelper`

```

    OutputToDataBlockHelper output_to_data_block_helper;
    for (size_t i = 0; i < operator_state->prev_op_state_->data_block_array_.size(); ++i) {
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `operator_state`

```
import :default_values;
import :operator_state;
import :column_vector;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `operator_type_`

```

std::string PhysicalOperator::GetName() const { return PhysicalOperatorToString(operator_type_); }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `optional`

```
        for (size_t j = 0; j < row_count; ++j) {
            // If late materialization needs to be optional, then this needs to be modified
         ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `oss`

```
    if (segment_block_ids_without_blockmeta.size() > 0) {
        std::ostringstream oss;
        for (auto &segment_block_id : segment_block_ids_with...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `ostringstream`

```
    if (segment_block_ids_without_blockmeta.size() > 0) {
        std::ostringstream oss;
        for (auto &segment_block_id : segment_block_ids_with...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `output_block_id`

```
    std::vector<std::pair<SegmentID, BlockID>> segment_block_ids_without_blockmeta;
    for (const auto [segment_id, block_id, column_id, block_offset...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `output_column_id`

```
    std::vector<std::pair<SegmentID, BlockID>> segment_block_ids_without_blockmeta;
    for (const auto [segment_id, block_id, column_id, block_offset...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `output_data_blocks`

```
                                                const BlockIndex *block_index,
                                                const std::vector<std::...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `output_job_infos`

```
                                                const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) {
    std::sort(output_job_infos.be...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `output_names`

```
std::shared_ptr<std::vector<std::string>> PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(const PhysicalOperator &op) {
    auto prev_output_names...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `output_row_id`

```
    std::vector<std::pair<SegmentID, BlockID>> segment_block_ids_without_blockmeta;
    for (const auto [segment_id, block_id, column_id, block_offset...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `output_to_data_block_helper`

```

    OutputToDataBlockHelper output_to_data_block_helper;
    for (size_t i = 0; i < operator_state->prev_op_state_->data_block_array_.size(); ++i) {
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `output_types`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalCommonFunctionUsingLoadMeta::GetOutputTypes(const PhysicalOperator &op) {
    auto pre...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## P

### `PhysicalCommonFunctionUsingLoadMeta`

```

std::shared_ptr<std::vector<std::string>> PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(const PhysicalOperator &op) {
    auto prev_output_name...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `PhysicalOperator`

```

size_t PhysicalOperator::TaskletCount() { return 1; }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `PhysicalOperatorToString`

```

std::string PhysicalOperator::GetName() const { return PhysicalOperatorToString(operator_type_); }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `pair`

```
    ColumnVector cache_column_vector;
    std::vector<std::pair<SegmentID, BlockID>> segment_block_ids_without_blockmeta;
    for (const auto [segment...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `physical_operator`

```

module infinity_core:physical_operator.impl;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :default_values;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `prev_op_state_`

```
    OutputToDataBlockHelper output_to_data_block_helper;
    for (size_t i = 0; i < operator_state->prev_op_state_->data_block_array_.size(); ++i) {
 ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `prev_output_names`

```
std::shared_ptr<std::vector<std::string>> PhysicalCommonFunctionUsingLoadMeta::GetOutputNames(const PhysicalOperator &op) {
    auto prev_output_names...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `prev_output_types`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalCommonFunctionUsingLoadMeta::GetOutputTypes(const PhysicalOperator &op) {
    auto pre...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `ptr`

```
                                 OperatorState *operator_state,
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableR...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalOperator::InputLoad(QueryContext *query_context,
                                 OperatorState *operator_state,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `query_context`

```
import :column_vector;
import :query_context;
import :base_table_ref;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                if (!status.ok()) {
                    RecoverableError(status);
                }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `RowID`

```
            // If late materialization needs to be optional, then this needs to be modified
            RowID row_id = input_block->GetValue(row_colum...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `reading`

```
    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const au...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `result_cache_manager`

```
import :infinity_exception;
import :result_cache_manager;
import :logger;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `return`

```

size_t PhysicalOperator::TaskletCount() { return 1; }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `row`

```

        u16 row_count = input_block->row_count();
        size_t capacity = input_block->capacity();
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `row_column_id`

```

        auto row_column_id = input_block->column_count() - 1;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `row_count`

```

        u16 row_count = input_block->row_count();
        size_t capacity = input_block->capacity();
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `row_id`

```
            // If late materialization needs to be optional, then this needs to be modified
            RowID row_id = input_block->GetValue(row_colum...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `SegmentID`

```

    auto cache_segment_id = std::numeric_limits<SegmentID>::max();
    auto cache_block_id = std::numeric_limits<BlockID>::max();
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `SetValueByIndex`

```
        auto val_for_update = cache_column_vector.GetValueByIndex(block_offset);
        output_data_blocks[output_block_id]->column_vectors[output_co...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `Status`

```

    Status status;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `second`

```
    }
    const auto *table_ref = table_refs_it->second.get();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `segment_block_id`

```
    ColumnVector cache_column_vector;
    std::vector<std::pair<SegmentID, BlockID>> segment_block_ids_without_blockmeta;
    for (const auto [segment...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `segment_block_ids_without_blockmeta`

```
    ColumnVector cache_column_vector;
    std::vector<std::pair<SegmentID, BlockID>> segment_block_ids_without_blockmeta;
    for (const auto [segment...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `segment_id`

```
            RowID row_id = input_block->GetValue(row_column_id, j).value_.row;
            u32 segment_id = row_id.segment_id_;
            u32 segmen...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `segment_id_`

```
            RowID row_id = input_block->GetValue(row_column_id, j).value_.row;
            u32 segment_id = row_id.segment_id_;
            u32 segmen...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `segment_offset`

```
            u32 segment_id = row_id.segment_id_;
            u32 segment_offset = row_id.segment_offset_;
            u16 block_id = segment_offset / ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `segment_offset_`

```
            u32 segment_id = row_id.segment_id_;
            u32 segment_offset = row_id.segment_offset_;
            u16 block_id = segment_offset / ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `shared_ptr`

```
                                 OperatorState *operator_state,
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableR...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `size`

```

size_t PhysicalOperator::TaskletCount() { return 1; }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `size_t`

```

size_t PhysicalOperator::TaskletCount() { return 1; }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `sort`

```
                                                const std::vector<std::unique_ptr<DataBlock>> &output_data_blocks) {
    std::sort(output_job_infos.be...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `status`

```
import :new_catalog;
import :status;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `storage`

```
    }
    output_to_data_block_helper.OutputToDataBlock(query_context->storage()->buffer_manager(),
                                                  ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `string`

```

#include <string>
#include <vector>
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `supported`

```
    auto load_metas = *load_metas_.get();
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const au...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## T

### `TableRef`

```
                                 OperatorState *operator_state,
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableR...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `TaskletCount`

```

size_t PhysicalOperator::TaskletCount() { return 1; }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    }
    //    TxnTimeStamp begin_ts = query_context->GetTxn()->BeginTS();

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `table_idx`

```
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const auto table_refs_it = table_refs.find(load_me...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `table_ref`

```
import :query_context;
import :base_table_ref;
import :infinity_exception;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `table_refs`

```
                                 OperatorState *operator_state,
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableR...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `table_refs_it`

```
    // FIXME: After columnar reading is supported, use a different table_ref for each LoadMetas
    const auto table_refs_it = table_refs.find(load_me...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `then`

```
        for (size_t j = 0; j < row_count; ++j) {
            // If late materialization needs to be optional, then this needs to be modified
         ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `tie`

```
            if (cached_block_meta != nullptr) {
                std::tie(cached_block_row_cnt, status) = cached_block_meta->GetRowCnt1();
            ...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :default_values;
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `type_`

```

std::string PhysicalOperator::GetName() const { return PhysicalOperatorToString(operator_type_); }

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (table_refs_it == table_refs.end()) {
        UnrecoverableError("TableRef not found");
    }
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `u16`

```

        u16 row_count = input_block->row_count();
        size_t capacity = input_block->capacity();
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `u32`

```
            RowID row_id = input_block->GetValue(row_column_id, j).value_.row;
            u32 segment_id = row_id.segment_id_;
            u32 segmen...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `unique_ptr`

```
                                                const BlockIndex *block_index,
                                                const std::vector<std::...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `unordered_map`

```
                                 OperatorState *operator_state,
                                 std::unordered_map<size_t, std::shared_ptr<BaseTableR...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `val_for_update`

```
        }
        auto val_for_update = cache_column_vector.GetValueByIndex(block_offset);
        output_data_blocks[output_block_id]->column_vectors...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `value_`

```
            // If late materialization needs to be optional, then this needs to be modified
            RowID row_id = input_block->GetValue(row_colum...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `void`

```

void PhysicalOperator::InputLoad(QueryContext *query_context,
                                 OperatorState *operator_state,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_operator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
