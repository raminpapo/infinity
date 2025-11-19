# Keywords Index: common_query_filter_impl.cpp

**Source:** `src/storage/secondary_index/common_query_filter_impl.cpp`
**Total Keywords:** 323

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `AppendWith`

```
            const u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY;
            output->column_vectors[i]->AppendWith(RowID(segment_id, segment_...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `after`

```
        case ExpressionType::kColumn: {
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the leftover_filter after optimizer."...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `always_true_`

```
    }
    always_true_ = original_filter_ == nullptr && !has_delete;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `arguments`

```
    }
    for (const auto &child : expr->arguments()) {
        CollectUsedColumnRef(child.get(), column_should_load);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `auto`

```
        case ExpressionType::kReference: {
            const auto *ref_expr = static_cast<const ReferenceExpression *>(expr);
            column_shoul...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `BaseExpression`

```

void CollectUsedColumnRef(BaseExpression *expr, std::vector<bool> &column_should_load) {
    switch (expr->type()) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `BaseTableRef`

```

CommonQueryFilter::CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn)
...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Begin`

```
    SegmentMeta *segment_meta = segment_index.at(segment_id).segment_meta_.get();
    TxnTimeStamp begin_ts = new_txn_ptr_->BeginTS();
    TxnTimeStam...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `BeginTS`

```
    SegmentMeta *segment_meta = segment_index.at(segment_id).segment_meta_.get();
    TxnTimeStamp begin_ts = new_txn_ptr_->BeginTS();
    TxnTimeStam...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Bitmask`

```

void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `BlockID`

```
                   const std::vector<bool> &column_should_load) {
    const BlockID block_id = block_meta.block_id();
    const SegmentID segment_id =...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `BlockMeta`

```
                   const size_t row_count,
                   BlockMeta &block_meta,
                   const std::vector<size_t> &column_ids,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `back`

```
        for (const auto &[segment_id, _] : segment_index) {
            tasks_.push_back(segment_id);
        }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `base_expression`

```
import :roaring_bitmap;
import :base_expression;
import :base_table_ref;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `base_table_ref`

```
import :base_expression;
import :base_table_ref;
import :block_index;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `base_table_ref_`

```
CommonQueryFilter::CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn)
 ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `begin_ts`

```
    SegmentMeta *segment_meta = segment_index.at(segment_id).segment_meta_.get();
    TxnTimeStamp begin_ts = new_txn_ptr_->BeginTS();
    TxnTimeStam...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `bitmask`

```
                           const size_t count,
                           Bitmask &bitmask,
                           const size_t bitmask_offset) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `bitmask_offset`

```
                           Bitmask &bitmask,
                           const size_t bitmask_offset) {
    input_null_mask->RoaringBitmapApplyFunc([&]...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `block_id`

```
                   const std::vector<bool> &column_should_load) {
    const BlockID block_id = block_meta.block_id();
    const SegmentID segment_id =...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `block_ids_ptr`

```

        auto [block_ids_ptr, status] = segment_meta->GetBlockIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `block_index`

```
import :base_table_ref;
import :block_index;
import :fast_rough_filter;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `block_index_`

```
    : new_txn_ptr_(new_txn), original_filter_(std::move(original_filter)), base_table_ref_(std::move(base_table_ref)) {
    const auto &segment_index ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `block_row_count`

```

            auto [block_row_count, status] = block_meta.GetRowCnt1();
            if (!status.ok()) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `bool`

```
                   const std::vector<size_t> &column_ids,
                   const std::vector<bool> &column_should_load) {
    const BlockID block_id...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `bool_column`

```

void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `bool_column_buffer`

```

void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `break`

```
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the leftover_filter after optimizer.", __func__));
            break;
       ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `buffer_`

```
import :data_block;
import :buffer_manager;
import :expression_evaluator;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `buffer_manager`

```
import :data_block;
import :buffer_manager;
import :expression_evaluator;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `build`

```
    if (segment_index.empty()) {
        finish_build_.test_and_set(std::memory_order_release);
    } else {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## C

### `COLUMN_IDENTIFIER_ROW_ID`

```
    for (size_t i = 0; i < column_ids.size(); ++i) {
        if (const size_t column_id = column_ids[i]; column_id == COLUMN_IDENTIFIER_ROW_ID) {
    ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Check`

```
    bool has_delete = false;
    Status status = new_txn->CheckTableIfDelete(*base_table_ref_->block_index_->table_meta_, has_delete);
    if (!status...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `CheckSegmentRowsVisible`

```
    // Remove deleted rows from the result
    Status status = NewCatalog::CheckSegmentRowsVisible(*segment_meta, begin_ts, commit_ts, result_elem);
 ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `CheckTableIfDelete`

```
    bool has_delete = false;
    Status status = new_txn->CheckTableIfDelete(*base_table_ref_->block_index_->table_meta_, has_delete);
    if (!status...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `CollectUsedColumnRef`

```

void CollectUsedColumnRef(BaseExpression *expr, std::vector<bool> &column_should_load) {
    switch (expr->type()) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ColumnExpression`

```
        case ExpressionType::kColumn: {
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the leftover_filter after optimizer."...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ColumnMeta`

```
        } else if (column_should_load[i]) {
            ColumnMeta column_meta(column_id, block_meta);
            ColumnVector column_vector;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ColumnVector`

```
            ColumnMeta column_meta(column_id, block_meta);
            ColumnVector column_vector;
            Status status =
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ColumnVectorMode`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadO...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ColumnVectorType`

```
            ReadDataBlock(db_for_filter, row_count, block_meta, column_ids, column_should_load);
            bool_column->Initialize(ColumnVectorType:...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `CommitTS`

```
    TxnTimeStamp begin_ts = new_txn_ptr_->BeginTS();
    TxnTimeStamp commit_ts = new_txn_ptr_->CommitTS();
    {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `CommonQueryFilter`

```

CommonQueryFilter::CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn)
...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `CountTrue`

```
    Bitmask result_elem = index_filter_evaluator_->Evaluate(segment_id, segment_row_count);
    if (result_elem.CountTrue() == 0) {
        // empty r...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `CreateState`

```
        size_t segment_row_count_read = 0;
        auto filter_state = ExpressionState::CreateState(leftover_filter_);
        auto db_for_filter_p = ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `case`

```
    switch (expr->type()) {
        case ExpressionType::kColumn: {
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the lefto...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `child`

```
    }
    for (const auto &child : expr->arguments()) {
        CollectUsedColumnRef(child.get(), column_should_load);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `collect`

```
        }
        // collect the base_table_ref columns used in filter
        std::vector<bool> column_should_load(column_ids.size(), false);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column`

```
import :default_values;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_id`

```
                   BlockMeta &block_meta,
                   const std::vector<size_t> &column_ids,
                   const std::vector<bool> &column...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_ids`

```
                   BlockMeta &block_meta,
                   const std::vector<size_t> &column_ids,
                   const std::vector<bool> &column...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_ids_`

```
        std::vector<std::shared_ptr<DataType>> read_column_types = *(base_table_ref_->column_types_);
        std::vector<size_t> column_ids = base_ta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_index`

```
            const auto *ref_expr = static_cast<const ReferenceExpression *>(expr);
            column_should_load[ref_expr->column_index()] = true;
  ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :new_catalog;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_should_load`

```
                   const std::vector<size_t> &column_ids,
                   const std::vector<bool> &column_should_load) {
    const BlockID block_id...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_types_`

```
        auto db_for_filter = db_for_filter_p.get();
        std::vector<std::shared_ptr<DataType>> read_column_types = *(base_table_ref_->column_types...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_vector`

```
import :default_values;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `column_vectors`

```
            const u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY;
            output->column_vectors[i]->AppendWith(RowID(segment_id, segment_...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `columns`

```
        }
        // collect the base_table_ref columns used in filter
        std::vector<bool> column_should_load(column_ids.size(), false);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `commit_ts`

```
    TxnTimeStamp begin_ts = new_txn_ptr_->BeginTS();
    TxnTimeStamp commit_ts = new_txn_ptr_->CommitTS();
    {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `common_query_filter`

```

module infinity_core:common_query_filter.impl;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `const`

```
void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
                   BlockMeta &block_meta,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `count`

```
void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
                   BlockMeta &block_meta,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `current_roaring_iterator_`

```
            doc_id_bitmask_ = &(it->second);
            current_roaring_iterator_ = std::make_unique<RoaringForwardIterator>(doc_id_bitmask_->Begin()...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `current_segment_id_`

```
    }
    if (doc_id.segment_id_ != current_segment_id_) [[unlikely]] {
        const auto it = filter_result_.find(doc_id.segment_id_);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
        if (const size_t column_id = column_ids[i]; column_id == COLUMN_IDENTIFIER_ROW_ID) {
            const u32 segment_offset = block_id * DEFAULT...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `DataBlock`

```

void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `DataType`

```
        auto db_for_filter = db_for_filter_p.get();
        std::vector<std::shared_ptr<DataType>> read_column_types = *(base_table_ref_->column_types...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `data_block`

```
import :filter_expression_push_down;
import :data_block;
import :buffer_manager;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import logical_type;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `db_for_filter`

```
        auto filter_state = ExpressionState::CreateState(leftover_filter_);
        auto db_for_filter_p = std::make_unique<DataBlock>();
        auto...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `db_for_filter_p`

```
        auto filter_state = ExpressionState::CreateState(leftover_filter_);
        auto db_for_filter_p = std::make_unique<DataBlock>();
        auto...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `default`

```
import :expression_evaluator;
import :default_values;
import :column_vector;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `default_values`

```
import :expression_evaluator;
import :default_values;
import :column_vector;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `delete`

```

    bool has_delete = false;
    Status status = new_txn->CheckTableIfDelete(*base_table_ref_->block_index_->table_meta_, has_delete);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `deleted`

```
    }
    // Remove deleted rows from the result
    Status status = NewCatalog::CheckSegmentRowsVisible(*segment_meta, begin_ts, commit_ts, result_el...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `doc_id`

```

bool CommonQueryFilter::PassFilter(RowID doc_id) {
    if (always_true_) [[unlikely]]
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `doc_id_bitmask_`

```
        current_segment_id_ = doc_id.segment_id_;
        doc_id_bitmask_ = &(it->second);
    }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## E

### `End`

```
        current_roaring_iterator_->equalorlarger(doc_id.segment_offset_);
        if (*current_roaring_iterator_ != doc_id_bitmask_->End()) [[likely]]...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `EqualOrLarger`

```

RowID CommonQueryFilter::EqualOrLarger(RowID doc_id) {
    if (always_true_) [[unlikely]]
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Evaluate`

```
        if (status.ok()) {
            if (!fast_rough_filter_evaluator_->Evaluate(begin_ts, *segment_filter)) {
                // skip this segment
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Execute`

```
            expr_evaluator.Init(db_for_filter);
            expr_evaluator.Execute(leftover_filter_, filter_state, bool_column);
            const Vec...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ExpressionEvaluator`

```
        // filter and build bitmask, if filter_expression_ != nullptr
        ExpressionEvaluator expr_evaluator;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ExpressionState`

```
        size_t segment_row_count_read = 0;
        auto filter_state = ExpressionState::CreateState(leftover_filter_);
        auto db_for_filter_p = ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ExpressionType`

```
    switch (expr->type()) {
        case ExpressionType::kColumn: {
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the lefto...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `else`

```
            output->column_vectors[i]->AppendWith(RowID(segment_id, segment_offset), row_count);
        } else if (column_should_load[i]) {
         ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `emplace`

```
        filter_result_count_ += result_count;
        filter_result_.emplace(segment_id, std::move(result_elem));
    }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `empty`

```
    const auto &segment_index = base_table_ref_->block_index_->new_segment_block_index_;
    if (segment_index.empty()) {
        finish_build_.test_a...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `end`

```
            const u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY;
            output->column_vectors[i]->AppendWith(RowID(segment_id, segment_...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `equalorlarger`

```
        }
        current_roaring_iterator_->equalorlarger(doc_id.segment_offset_);
        if (*current_roaring_iterator_ != doc_id_bitmask_->End()) ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `error`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Check table has delete error: {}", status.message()));
    }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `expr_evaluator`

```
        // filter and build bitmask, if filter_expression_ != nullptr
        ExpressionEvaluator expr_evaluator;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `expression_evaluator`

```
import :buffer_manager;
import :expression_evaluator;
import :default_values;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `expression_state`

```
import :vector_buffer;
import :expression_state;
import :expression_type;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `expression_type`

```
import :expression_state;
import :expression_type;
import :reference_expression;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## F

### `FastRoughFilter`

```
    {
        std::shared_ptr<FastRoughFilter> segment_filter;
        Status status = segment_meta->GetFastRoughFilter(segment_filter);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `FilterExpressionPushDown`

```
    finish_build_fast_rough_filter_ = true;
    fast_rough_filter_evaluator_ = FilterExpressionPushDown::PushDownToFastRoughFilter(original_filter_);
...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Finalize`

```
            // no need to load this column
            output->column_vectors[i]->Finalize(row_count);
        }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `false`

```
        if (row_offset >= count) {
            return false;
        }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `fast_rough_filter`

```
import :block_index;
import :fast_rough_filter;
import :filter_value_type_classification;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `fast_rough_filter_evaluator_`

```
        if (status.ok()) {
            if (!fast_rough_filter_evaluator_->Evaluate(begin_ts, *segment_filter)) {
                // skip this segment
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `filter`

```

module infinity_core:common_query_filter.impl;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `filter_expression_`

```
import :physical_index_scan;
import :filter_expression_push_down;
import :data_block;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `filter_expression_push_down`

```
import :physical_index_scan;
import :filter_expression_push_down;
import :data_block;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `filter_result_`

```
        std::lock_guard lock(result_mutex_);
        filter_result_count_ += result_count;
        filter_result_.emplace(segment_id, std::move(result...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `filter_result_count_`

```
        std::lock_guard lock(result_mutex_);
        filter_result_count_ += result_count;
        filter_result_.emplace(segment_id, std::move(result...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `filter_state`

```
        size_t segment_row_count_read = 0;
        auto filter_state = ExpressionState::CreateState(leftover_filter_);
        auto db_for_filter_p = ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `filter_value_type_classification`

```
import :fast_rough_filter;
import :filter_value_type_classification;
import :physical_index_scan;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `find`

```
    if (doc_id.segment_id_ != current_segment_id_) [[unlikely]] {
        const auto it = filter_result_.find(doc_id.segment_id_);
        if (it == f...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `finish_build`

```
    if (segment_index.empty()) {
        finish_build_.test_and_set(std::memory_order_release);
    } else {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `finish_build_`

```
    if (segment_index.empty()) {
        finish_build_.test_and_set(std::memory_order_release);
    } else {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `finish_build_fast_rough_filter_`

```
void CommonQueryFilter::TryApplyFastRoughFilterOptimizer() {
    if (finish_build_fast_rough_filter_) {
        return;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `finish_build_index_filter_`

```
void CommonQueryFilter::TryApplyIndexFilterOptimizer(QueryContext *query_context) {
    if (finish_build_index_filter_) {
        return;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `finished`

```
    if (!finish_build) {
        UnrecoverableError("CommonQueryFilter error: not finished.");
    }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `first`

```
            }
            if (it->first != doc_id.segment_id_) [[unlikely]] {
                doc_id.segment_id_ = it->first;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `fmt`

```
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Check table has delete error: {}", status.message()));
    }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `format`

```
        case ExpressionType::kColumn: {
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the leftover_filter after optimizer."...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `from`

```
    }
    // Remove deleted rows from the result
    Status status = NewCatalog::CheckSegmentRowsVisible(*segment_meta, begin_ts, commit_ts, result_el...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## G

### `GetBlockIDs1`

```

        auto [block_ids_ptr, status] = segment_meta->GetBlockIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `GetColumnVector`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadO...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `GetCompactBit`

```
        }
        if (!(input_bool_column_buffer->GetCompactBit(row_offset))) {
            bitmask.SetFalse(row_offset + bitmask_offset);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `GetFastRoughFilter`

```
        std::shared_ptr<FastRoughFilter> segment_filter;
        Status status = segment_meta->GetFastRoughFilter(segment_filter);
        if (status....
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `GetRowCnt1`

```

            auto [block_row_count, status] = block_meta.GetRowCnt1();
            if (!status.ok()) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `get`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadO...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `get_column_def`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadO...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## H

### `has`

```

    bool has_delete = false;
    Status status = new_txn->CheckTableIfDelete(*base_table_ref_->block_index_->table_meta_, has_delete);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `has_delete`

```

    bool has_delete = false;
    Status status = new_txn->CheckTableIfDelete(*base_table_ref_->block_index_->table_meta_, has_delete);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
                current_segment_id_ = INVALID_SEGMENT_ID;
                return INVALID_ROWID;
            }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `INVALID_SEGMENT_ID`

```
        if (it == filter_result_.end()) [[unlikely]] {
            current_segment_id_ = INVALID_SEGMENT_ID;
            return false;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `InExpression`

```
        case ExpressionType::kIn: {
            auto *in_expr = static_cast<InExpression *>(expr);
            CollectUsedColumnRef(in_expr->left_oper...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `IndexScanFilterExpressionPushDownResult`

```
    finish_build_index_filter_ = true;
    IndexScanFilterExpressionPushDownResult index_scan_solve_result =
        FilterExpressionPushDown::PushDow...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Init`

```
        CollectUsedColumnRef(leftover_filter_.get(), column_should_load);
        db_for_filter->Init(read_column_types);
        auto bool_column = C...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Initialize`

```
            ReadDataBlock(db_for_filter, row_count, block_meta, column_ids, column_should_load);
            bool_column->Initialize(ColumnVectorType:...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `IsTrue`

```
    }
    return doc_id_bitmask_->IsTrue(doc_id.segment_offset_);
}
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `import`

```

import :common_query_filter;
import :roaring_bitmap;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `in_expr`

```
import :reference_expression;
import :in_expression;
import :infinity_exception;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `in_expression`

```
import :reference_expression;
import :in_expression;
import :infinity_exception;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `index_defines`

```
import :logger;
import :index_defines;
import :logger;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `index_filter_`

```
    size_t segment_row_count = segment_index.at(segment_id).segment_offset();
    Bitmask result_elem = index_filter_evaluator_->Evaluate(segment_id, ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `index_filter_evaluator_`

```
    size_t segment_row_count = segment_index.at(segment_id).segment_offset();
    Bitmask result_elem = index_filter_evaluator_->Evaluate(segment_id, ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `index_scan_solve_result`

```
    finish_build_index_filter_ = true;
    IndexScanFilterExpressionPushDownResult index_scan_solve_result =
        FilterExpressionPushDown::PushDow...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:common_query_filter.impl;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:common_query_filter.impl;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `infinity_exception`

```
import :in_expression;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `input_bool_column_buffer`

```

void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `input_null_mask`

```
void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
 ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `LOG_ERROR`

```
        case ExpressionType::kColumn: {
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the leftover_filter after optimizer."...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `LogicalType`

```
        std::vector<size_t> column_ids = base_table_ref_->column_ids_;
        if (read_column_types.empty() || read_column_types.back()->type() != Lo...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `left_operand`

```
            auto *in_expr = static_cast<InExpression *>(expr);
            CollectUsedColumnRef(in_expr->left_operand().get(), column_should_load);
  ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `leftover_filter`

```
        case ExpressionType::kColumn: {
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the leftover_filter after optimizer."...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `leftover_filter_`

```
    }
    if (leftover_filter_) {
        size_t segment_row_count_read = 0;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `likely`

```
bool CommonQueryFilter::PassFilter(RowID doc_id) {
    if (always_true_) [[unlikely]]
        return true;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `load`

```
                   const std::vector<size_t> &column_ids,
                   const std::vector<bool> &column_should_load) {
    const BlockID block_id...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `lock`

```
import :base_table_ref;
import :block_index;
import :fast_rough_filter;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `lock_guard`

```
    if (const auto result_count = result_elem.CountTrue(); result_count) {
        std::lock_guard lock(result_mutex_);
        filter_result_count_ +...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :index_defines;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `lower_bound`

```
        if (doc_id.segment_id_ != current_segment_id_) [[unlikely]] {
            const auto it = filter_result_.lower_bound(doc_id.segment_id_);
    ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## M

### `Make`

```
        db_for_filter->Init(read_column_types);
        auto bool_column = ColumnVector::Make(std::make_shared<infinity::DataType>(LogicalType::kBoole...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `MergeFalseIntoBitmask`

```

void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `make_shared`

```
        if (read_column_types.empty() || read_column_types.back()->type() != LogicalType::kRowID) {
            read_column_types.push_back(std::make_...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `make_unique`

```
        auto filter_state = ExpressionState::CreateState(leftover_filter_);
        auto db_for_filter_p = std::make_unique<DataBlock>();
        auto...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `memory_order_release`

```
    if (segment_index.empty()) {
        finish_build_.test_and_set(std::memory_order_release);
    } else {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `min`

```
            }
            const auto row_count = std::min<size_t>(segment_row_count - segment_row_count_read, block_row_count);
            db_for_fil...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `mismatch`

```
    if (result_elem.count() != segment_row_count) {
        UnrecoverableError(fmt::format("Segment_row_count mismatch: In segment {}: segment_row_cou...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `move`

```
CommonQueryFilter::CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn)
 ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## N

### `NewBuildFilter`

```

void CommonQueryFilter::NewBuildFilter(u32 task_id) {
    const auto &segment_index = base_table_ref_->block_index_->new_segment_block_index_;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `NewCatalog`

```
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kReadO...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `NewTxn`

```

CommonQueryFilter::CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn)
...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `need`

```
        } else {
            // no need to load this column
            output->column_vectors[i]->Finalize(row_count);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `new_catalog`

```
import :column_meta;
import :new_catalog;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `new_segment_block_index_`

```
    : new_txn_ptr_(new_txn), original_filter_(std::move(original_filter)), base_table_ref_(std::move(base_table_ref)) {
    const auto &segment_index ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `new_txn`

```
import :logger;
import :new_txn;
import :status;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `new_txn_ptr_`

```
CommonQueryFilter::CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn)
 ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `null_mask`

```
void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
 ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `nullptr`

```
    }
    always_true_ = original_filter_ == nullptr && !has_delete;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `nulls_ptr_`

```
            const VectorBuffer *bool_column_buffer = bool_column->buffer_.get();
            std::shared_ptr<Bitmask> &null_mask = bool_column->nulls_...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `optimizer`

```
        case ExpressionType::kColumn: {
            LOG_ERROR(std::format("{}: ColumnExpression should not be in the leftover_filter after optimizer."...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `original_filter`

```

CommonQueryFilter::CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn)
...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `original_filter_`

```
CommonQueryFilter::CommonQueryFilter(std::shared_ptr<BaseExpression> original_filter, std::shared_ptr<BaseTableRef> base_table_ref, NewTxn *new_txn)
 ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `output`

```

void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## P

### `PassFilter`

```

bool CommonQueryFilter::PassFilter(RowID doc_id) {
    if (always_true_) [[unlikely]]
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `PushDownToFastRoughFilter`

```
    finish_build_fast_rough_filter_ = true;
    fast_rough_filter_evaluator_ = FilterExpressionPushDown::PushDownToFastRoughFilter(original_filter_);
...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `PushDownToIndexScan`

```
    IndexScanFilterExpressionPushDownResult index_scan_solve_result =
        FilterExpressionPushDown::PushDownToIndexScan(query_context, base_table_...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `physical_index_scan`

```
import :filter_value_type_classification;
import :physical_index_scan;
import :filter_expression_push_down;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `push_back`

```
        for (const auto &[segment_id, _] : segment_index) {
            tasks_.push_back(segment_id);
        }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void CommonQueryFilter::TryApplyIndexFilterOptimizer(QueryContext *query_context) {
    if (finish_build_index_filter_) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `query_context`

```

void CommonQueryFilter::TryApplyIndexFilterOptimizer(QueryContext *query_context) {
    if (finish_build_index_filter_) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## R

### `ReadDataBlock`

```

void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ReferenceExpression`

```
        case ExpressionType::kReference: {
            const auto *ref_expr = static_cast<const ReferenceExpression *>(expr);
            column_shoul...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Remove`

```
    }
    // Remove deleted rows from the result
    Status status = NewCatalog::CheckSegmentRowsVisible(*segment_meta, begin_ts, commit_ts, result_el...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Reset`

```
            const auto row_count = std::min<size_t>(segment_row_count - segment_row_count_read, block_row_count);
            db_for_filter->Reset(row...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `RoaringBitmapApplyFunc`

```
                           const size_t bitmask_offset) {
    input_null_mask->RoaringBitmapApplyFunc([&](const u32 row_offset) -> bool {
        if (...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `RoaringForwardIterator`

```
            doc_id_bitmask_ = &(it->second);
            current_roaring_iterator_ = std::make_unique<RoaringForwardIterator>(doc_id_bitmask_->Begin()...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `RowID`

```
            const u32 segment_offset = block_id * DEFAULT_BLOCK_CAPACITY;
            output->column_vectors[i]->AppendWith(RowID(segment_id, segment_...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `RunOptimize`

```
    }
    result_elem.RunOptimize();
    if (const auto result_count = result_elem.CountTrue(); result_count) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `read_column_types`

```
        auto db_for_filter = db_for_filter_p.get();
        std::vector<std::shared_ptr<DataType>> read_column_types = *(base_table_ref_->column_types...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `ref_expr`

```
        case ExpressionType::kReference: {
            const auto *ref_expr = static_cast<const ReferenceExpression *>(expr);
            column_shoul...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `reference_expression`

```
import :expression_type;
import :reference_expression;
import :in_expression;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `result`

```
    size_t segment_row_count = segment_index.at(segment_id).segment_offset();
    Bitmask result_elem = index_filter_evaluator_->Evaluate(segment_id, ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `result_count`

```
    result_elem.RunOptimize();
    if (const auto result_count = result_elem.CountTrue(); result_count) {
        std::lock_guard lock(result_mutex_);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `result_elem`

```
    size_t segment_row_count = segment_index.at(segment_id).segment_offset();
    Bitmask result_elem = index_filter_evaluator_->Evaluate(segment_id, ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `result_mutex_`

```
    if (const auto result_count = result_elem.CountTrue(); result_count) {
        std::lock_guard lock(result_mutex_);
        filter_result_count_ +...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `return`

```
        if (row_offset >= count) {
            return false;
        }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :common_query_filter;
import :roaring_bitmap;
import :base_expression;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `row_count`

```
void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
                   BlockMeta &block_meta,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `row_offset`

```
                           const size_t bitmask_offset) {
    input_null_mask->RoaringBitmapApplyFunc([&](const u32 row_offset) -> bool {
        if (...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `rows`

```
    }
    // Remove deleted rows from the result
    Status status = NewCatalog::CheckSegmentRowsVisible(*segment_meta, begin_ts, commit_ts, result_el...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `SegmentID`

```
    const BlockID block_id = block_meta.block_id();
    const SegmentID segment_id = block_meta.segment_meta().segment_id();
    for (size_t i = 0; i ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `SegmentMeta`

```
    const SegmentID segment_id = tasks_[task_id];
    SegmentMeta *segment_meta = segment_index.at(segment_id).segment_meta_.get();
    TxnTimeStamp b...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Segment_row_count`

```
    if (result_elem.count() != segment_row_count) {
        UnrecoverableError(fmt::format("Segment_row_count mismatch: In segment {}: segment_row_cou...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `SetFalse`

```
        if (!(input_bool_column_buffer->GetCompactBit(row_offset))) {
            bitmask.SetFalse(row_offset + bitmask_offset);
        }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Status`

```
            ColumnVector column_vector;
            Status status =
                NewCatalog::GetColumnVector(column_meta, column_meta.get_column_de...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `second`

```
        current_segment_id_ = doc_id.segment_id_;
        doc_id_bitmask_ = &(it->second);
    }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_filter`

```
    {
        std::shared_ptr<FastRoughFilter> segment_filter;
        Status status = segment_meta->GetFastRoughFilter(segment_filter);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_id`

```
    const BlockID block_id = block_meta.block_id();
    const SegmentID segment_id = block_meta.segment_meta().segment_id();
    for (size_t i = 0; i ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_id_`

```
    }
    if (doc_id.segment_id_ != current_segment_id_) [[unlikely]] {
        const auto it = filter_result_.find(doc_id.segment_id_);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_index`

```
    : new_txn_ptr_(new_txn), original_filter_(std::move(original_filter)), base_table_ref_(std::move(base_table_ref)) {
    const auto &segment_index ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_meta_`

```
    const SegmentID segment_id = tasks_[task_id];
    SegmentMeta *segment_meta = segment_index.at(segment_id).segment_meta_.get();
    TxnTimeStamp b...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_offset`

```
        if (const size_t column_id = column_ids[i]; column_id == COLUMN_IDENTIFIER_ROW_ID) {
            const u32 segment_offset = block_id * DEFAULT...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_offset_`

```
    }
    return doc_id_bitmask_->IsTrue(doc_id.segment_offset_);
}
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_row_count`

```

    size_t segment_row_count = segment_index.at(segment_id).segment_offset();
    Bitmask result_elem = index_filter_evaluator_->Evaluate(segment_id,...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `segment_row_count_read`

```
    if (leftover_filter_) {
        size_t segment_row_count_read = 0;
        auto filter_state = ExpressionState::CreateState(leftover_filter_);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `shared_ptr`

```
void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
 ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `should`

```
                   const std::vector<size_t> &column_ids,
                   const std::vector<bool> &column_should_load) {
    const BlockID block_id...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `size`

```
void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
                   BlockMeta &block_meta,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `size_t`

```
void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
                   BlockMeta &block_meta,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `skip`

```
            if (!fast_rough_filter_evaluator_->Evaluate(begin_ts, *segment_filter)) {
                // skip this segment
                return;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `static_cast`

```
        case ExpressionType::kReference: {
            const auto *ref_expr = static_cast<const ReferenceExpression *>(expr);
            column_shoul...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `status`

```
import :new_txn;
import :status;
import :table_meta;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `switch`

```
void CollectUsedColumnRef(BaseExpression *expr, std::vector<bool> &column_should_load) {
    switch (expr->type()) {
        case ExpressionType::kCol...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## T

### `TryApplyFastRoughFilterOptimizer`

```

void CommonQueryFilter::TryApplyFastRoughFilterOptimizer() {
    if (finish_build_fast_rough_filter_) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `TryApplyIndexFilterOptimizer`

```

void CommonQueryFilter::TryApplyIndexFilterOptimizer(QueryContext *query_context) {
    if (finish_build_index_filter_) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    SegmentMeta *segment_meta = segment_index.at(segment_id).segment_meta_.get();
    TxnTimeStamp begin_ts = new_txn_ptr_->BeginTS();
    TxnTimeStam...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `table`

```
import :base_expression;
import :base_table_ref;
import :block_index;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `table_meta`

```
import :status;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `table_meta_`

```
    bool has_delete = false;
    Status status = new_txn->CheckTableIfDelete(*base_table_ref_->block_index_->table_meta_, has_delete);
    if (!status...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `task_id`

```

void CommonQueryFilter::NewBuildFilter(u32 task_id) {
    const auto &segment_index = base_table_ref_->block_index_->new_segment_block_index_;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `tasks_`

```
    } else {
        tasks_.reserve(segment_index.size());
        for (const auto &[segment_id, _] : segment_index) {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `test`

```
    if (segment_index.empty()) {
        finish_build_.test_and_set(std::memory_order_release);
    } else {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `test_and_set`

```
    if (segment_index.empty()) {
        finish_build_.test_and_set(std::memory_order_release);
    } else {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `total_task_num_`

```
        }
        total_task_num_ = tasks_.size();
    }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `true`

```
            const auto *ref_expr = static_cast<const ReferenceExpression *>(expr);
            column_should_load[ref_expr->column_index()] = true;
  ...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `type`

```
import :fast_rough_filter;
import :filter_value_type_classification;
import :physical_index_scan;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `u32`

```
        if (const size_t column_id = column_ids[i]; column_id == COLUMN_IDENTIFIER_ROW_ID) {
            const u32 segment_offset = block_id * DEFAULT...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `unlikely`

```
bool CommonQueryFilter::PassFilter(RowID doc_id) {
    if (always_true_) [[unlikely]]
        return true;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `used`

```
        }
        // collect the base_table_ref columns used in filter
        std::vector<bool> column_should_load(column_ids.size(), false);
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## V

### `VectorBuffer`

```

void MergeFalseIntoBitmask(const VectorBuffer *input_bool_column_buffer,
                           const std::shared_ptr<Bitmask> &input_null_mask,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `vector`

```
import :default_values;
import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :expression_state;
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `void`

```

void ReadDataBlock(DataBlock *output,
                   const size_t row_count,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `while`

```
    }
    while (true) {
        if (doc_id.segment_id_ != current_segment_id_) [[unlikely]] {
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_query_filter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
