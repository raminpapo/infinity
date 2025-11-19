# Keywords Index: new_txn_data_impl.cpp

**Source:** `src/storage/new_txn/new_txn_data_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `APPEND`

```
    std::string operation_msg =
        fmt::format("APPEND table {}.{} (db_id: {}, table_id: {})", db_name, table_name, db_meta->db_id_str(), table_m...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddColumnsData`

```
Status
NewTxn::AddColumnsData(TableMeta &table_meta, const std::vector<std::shared_ptr<ColumnDef>> &column_defs, const std::vector<u32> &column_idx_li...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddColumnsDataInBlock`

```
        BlockMeta block_meta(block_id, segment_meta);
        status = this->AddColumnsDataInBlock(block_meta, column_defs, column_idx_list, default_v...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddColumnsDataInSegment`

```
        SegmentMeta segment_meta(segment_id, table_meta);
        status = this->AddColumnsDataInSegment(segment_meta, column_defs, column_idx_list, d...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddNewBlock1`

```

        status = NewCatalog::AddNewBlock1(*new_segment_meta_, commit_ts_, block_meta_);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddNewBlockColumn`

```
        std::optional<ColumnMeta> column_meta;
        status = NewCatalog::AddNewBlockColumn(block_meta, column_idx, column_def, column_meta);
      ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddNewBlockWithID`

```
            // Create buffer objects for block and all columns
            status = NewCatalog::AddNewBlockWithID(*segment_meta, commit_ts, block_meta...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddNewSegmentWithID`

```
    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewCa...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddOperation`

```
        fmt::format("APPEND table {}.{} (db_id: {}, table_id: {})", db_name, table_name, db_meta->db_id_str(), table_meta->table_id_str());
    txn_co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AddSegmentVersion`

```
        segment_info.row_count_ = segment_row_cnts[segment_idx];
        status = this->AddSegmentVersion(segment_info, *segment_metas[segment_idx]);
...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AllocateBufferObject`

```

        buffer_obj = buffer_mgr->AllocateBufferObject(std::move(file_worker1));

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Append`

```

Status NewTxn::Append(const std::string &db_name, const std::string &table_name, const std::shared_ptr<DataBlock> &input_block) {
    this->CheckTxn(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AppendInBlock`

```

Status NewTxn::AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset) {
   ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AppendInColumn`

```
            ColumnMeta column_meta(column_idx, block_meta);
            status = this->AppendInColumn(column_meta, block_offset, append_rows, column_v...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AppendIndex`

```
        for (auto &table_index_meta : table_index_metas) {
            status = this->AppendIndex(*table_index_meta, range);
            if (!status.o...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AppendInner`

```

    return AppendInner(db_name, table_name, table_key, *table_meta, input_block);
}
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AppendTxnStore`

```
    }
    base_txn_store_ = std::make_shared<AppendTxnStore>();
    auto *append_txn_store = static_cast<AppendTxnStore *>(base_txn_store_.get());
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AppendValue`

```
        for (size_t j = 0; j < block_row_count; ++j) {
            column_vector.AppendValue(default_value);
        }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `AppendWith`

```
    }
    dest_vec.AppendWith(column_vector, source_offset, append_rows);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ApplySegmentIDs`

```
    try {
        segment_ids = system_cache->ApplySegmentIDs(db_id, table_id, segment_count);
    } catch (const std::exception &e) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Attempt`

```
    if (input_block->column_count() != column_count) {
        std::string err_msg = fmt::format("Attempt to insert different column count data block ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `actual`

```
            if (segment_info.block_infos_.size() != compact_state.block_row_cnts_.size()) {
                UnrecoverableError(fmt::format("Block row ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `after`

```
    append_txn_store->input_block_ = input_block;
    // append_txn_store->row_ranges_ will be populated after conflict check

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `aligned`

```

    // ensure append_cmd->row_ranges_ be block aligned
    std::vector<std::pair<RowID, u64>> append_ranges;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `all`

```

// This function is called when block is locked
Status
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `already`

```
        if (commit_ts == commit_ts_from_kv) {
            LOG_WARN(fmt::format("Skipping replay import: Segment {} already exists in table {} of datab...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `append`

```
    base_txn_store_ = std::make_shared<AppendTxnStore>();
    auto *append_txn_store = static_cast<AppendTxnStore *>(base_txn_store_.get());
    appen...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `append_cmd`

```

Status NewTxn::CommitBottomAppend(WalCmdAppendV2 *append_cmd) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `append_ranges`

```
    // ensure append_cmd->row_ranges_ be block aligned
    std::vector<std::pair<RowID, u64>> append_ranges;
    auto calc_block_room = [](RowID row_i...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `append_rows`

```

Status NewTxn::AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset) {
   ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `append_size`

```
        }
        size_t append_size = 0;
        while (true) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `append_txn_store`

```
    base_txn_store_ = std::make_shared<AppendTxnStore>();
    auto *append_txn_store = static_cast<AppendTxnStore *>(base_txn_store_.get());
    appen...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `apply`

```
    }
    LOG_TRACE(fmt::format("Import: apply segment id starting at: {}, count {}", segment_ids[0], segment_count));

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `auto`

```

                auto [data_size, status2] = column_meta.GetColumnSize(cur_block_row_cnt_, column_meta.get_column_def());
                if (!status2...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `avoid`

```
    // It's debatable which is better. For now, we will keep the
    // behavior unchanged in order to avoid a breaking change to users.
    if (segme...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BLOCK_OFFSET_MASK`

```
    std::vector<std::pair<RowID, u64>> append_ranges;
    auto calc_block_room = [](RowID row_id) -> u64 { return BLOCK_OFFSET_MASK - (row_id.segment_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BLOCK_OFFSET_SHIFT`

```
        SegmentID segment_id = range.first.segment_id_;
        BlockID block_id = range.first.segment_offset_ >> BLOCK_OFFSET_SHIFT;
        u64 bloc...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BaseExpression`

```
            BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *column_type);
            std::shared_ptr<BaseExpression> cast_expr =...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Block`

```

    Status NextBlock() {
        Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BlockID`

```

        std::vector<BlockID> *block_ids_ptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BlockLock`

```

    std::shared_ptr<BlockLock> block_lock;
    {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BlockMeta`

```
    std::optional<SegmentMeta> new_segment_meta_{};
    std::optional<BlockMeta> block_meta_{};

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BlockOffset`

```
    size_t segment_row_cnt_{};
    BlockOffset cur_block_row_cnt_{};
    std::vector<ColumnVector> column_vectors_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BlockVersion`

```
        BufferHandle buffer_handle = version_buffer->Load();
        auto *block_version = reinterpret_cast<BlockVersion *>(buffer_handle.GetDataMut()...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BoundCastFunc`

```
        } else {
            BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *column_type);
            std::shared_ptr<BaseExpres...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BufferHandle`

```
        // append in version file.
        BufferHandle buffer_handle = version_buffer->Load();
        auto *block_version = reinterpret_cast<BlockVe...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BufferManager`

```
        // Change type and status of buffer object of the import data files
        BufferManager *buffer_mgr = InfinityContext::instance().storage()-...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BufferManagerError`

```
        if (version_buffer == nullptr) {
            return Status::BufferManagerError(fmt::format("Get version buffer failed: {}", version_filepath))...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BufferObj`

```
                ColumnMeta column_meta(i, *block_meta_);
                BufferObj *buffer_obj = nullptr;
                BufferObj *outline_buffer_ob...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BuildFastRoughFilterTask`

```

    BuildFastRoughFilterTask::ExecuteOnNewSealedSegment(&segment_meta);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `BuildValueExpr`

```
        std::shared_ptr<ConstantExpr> default_expr = column_def->default_value();
        auto expr = tmp_binder.BuildValueExpr(*default_expr, nullptr...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `back`

```
        if (block_meta_) {
            block_row_cnts_.push_back(cur_block_row_cnt_);
            segment_row_cnt_ += cur_block_row_cnt_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `base_expression`

```
import :build_fast_rough_filter_task;
import :base_expression;
import :cast_expression;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `base_memindex`

```
import :mem_index;
import :base_memindex;
import :emvb_index_in_mem;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `base_txn_store`

```
import :expression_evaluator;
import :base_txn_store;
import :catalog_cache;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `base_txn_store_`

```
    // Put the data into local txn store
    if (base_txn_store_ != nullptr) {
        return Status::UnexpectedError("txn store is not null");
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `begin`

```
    Status status;
    TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
    std::string import_tmp_dir = "import" + std::to_string(TxnID());
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `begin_row_id`

```
    for (const std::pair<RowID, u64> &range : append_cmd->row_ranges_) {
        RowID begin_row_id = range.first;
        u64 block_room = calc_block...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `begin_ts`

```
    Status status;
    TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
    std::string import_tmp_dir = "import" + std::to_string(TxnID());
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `begin_ts_`

```
    Status status;
    TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
    std::string import_tmp_dir = "import" + std::to_string(TxnID());
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `behavior`

```
    // It's debatable which is better. For now, we will keep the
    // behavior unchanged in order to avoid a breaking change to users.
    if (segme...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `better`

```
    // "IMPORT 0 Rows" instead of throwing an exception.
    // It's debatable which is better. For now, we will keep the
    // behavior unchanged in...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `bg_task`

```
import :kv_code;
import :bg_task;
import :dump_index_process;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `blk_`

```
        // Rename the data block
        std::string old_block_dir = fmt::format("db_{}/tbl_{}/seg_{}/blk_{}", db_meta->db_id_str(), table_meta.table_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block`

```
import :version_file_worker;
import :block_version;
import :buffer_handle;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_`

```
import :version_file_worker;
import :block_version;
import :buffer_handle;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_capacity`

```
            append_size = std::min(static_cast<size_t>(range.second - range.first),
                                   compact_state.block_meta_->bloc...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_cnt`

```

    size_t block_cnt = block_row_cnts.size();
    size_t segment_count =
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_dir`

```
        // Rename the data block
        std::string old_block_dir = fmt::format("db_{}/tbl_{}/seg_{}/blk_{}", db_meta->db_id_str(), table_meta.table_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_dir_ptr`

```
Status NewTxn::AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset) {
    ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_id`

```
    std::vector<std::vector<size_t>> block_row_cnts_in_seg(segment_count);
    for (size_t input_block_idx = 0; input_block_idx < block_cnt; ++input_b...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_id_`

```
    for (const WalBlockInfo &block_info : segment_info.block_infos_) {
        BlockID block_id = block_info.block_id_;
        status = segment_meta....
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_ids`

```

        std::vector<BlockID> *block_ids_ptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_ids_ptr`

```

        std::vector<BlockID> *block_ids_ptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_idx`

```
    std::vector<std::vector<size_t>> block_row_cnts_in_seg(segment_count);
    for (size_t input_block_idx = 0; input_block_idx < block_cnt; ++input_b...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_info`

```
        for (size_t i = 0; i < block_row_cnts_in_seg[segment_idx].size(); ++i) {
            segment_info.block_infos_[i].row_count_ = block_row_cnts_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_infos_`

```
        for (size_t i = 0; i < block_row_cnts_in_seg[segment_idx].size(); ++i) {
            segment_info.block_infos_[i].row_count_ = block_row_cnts_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_lock`

```

    std::shared_ptr<BlockLock> block_lock;
    {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_map`

```
    DeleteState &undo_delete_state = txn_table_store->undo_delete_state();
    for (const auto &[segment_id, block_map] : delete_state.rows_) {
      ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_meta`

```
import :column_meta;
import :block_meta;
import :segment_meta;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_meta_`

```

        if (block_meta_) {
            block_row_cnts_.push_back(cur_block_row_cnt_);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_offset`

```

Status NewTxn::AppendInBlock(BlockMeta &block_meta, size_t block_offset, size_t append_rows, const DataBlock *input_block, size_t input_offset) {
   ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_offset_end`

```

    size_t block_row_cnt = range_state.block_offset_end();

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_offsets`

```

Status NewTxn::DeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, std::vector<BlockOffset> &undo_block_offsets) {
  ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_room`

```
    std::vector<std::pair<RowID, u64>> append_ranges;
    auto calc_block_room = [](RowID row_id) -> u64 { return BLOCK_OFFSET_MASK - (row_id.segment_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_row_cnt`

```
        if (block_meta_) {
            block_row_cnts_.push_back(cur_block_row_cnt_);
            segment_row_cnt_ += cur_block_row_cnt_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_row_cnts`

```
        if (block_meta_) {
            block_row_cnts_.push_back(cur_block_row_cnt_);
            segment_row_cnt_ += cur_block_row_cnt_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_row_cnts_`

```
        if (block_meta_) {
            block_row_cnts_.push_back(cur_block_row_cnt_);
            segment_row_cnt_ += cur_block_row_cnt_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_row_cnts_in_seg`

```
    std::vector<size_t> segment_row_cnts(segment_count, 0);
    std::vector<std::vector<size_t>> block_row_cnts_in_seg(segment_count);
    for (size_t...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_row_count`

```
                                     const std::vector<Value> &default_values) {
    auto [block_row_count, status] = block_meta.GetRowCnt1();
    if ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_status`

```
    auto drop_columns_in_segment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
        if (...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `block_version`

```
import :version_file_worker;
import :block_version;
import :buffer_handle;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `blocks`

```

Status NewTxn::Import(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<DataBlock>> &input_blocks) {
    S...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `bool`

```

Status NewTxn::CheckTableIfDelete(TableMeta &table_meta, bool &has_delete) {
    TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `bound_cast_func`

```
import :cast_function;
import :bound_cast_func;
import :expression_state;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `break`

```
    // It's debatable which is better. For now, we will keep the
    // behavior unchanged in order to avoid a breaking change to users.
    if (segme...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `breaking`

```
    // It's debatable which is better. For now, we will keep the
    // behavior unchanged in order to avoid a breaking change to users.
    if (segme...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `buffer`

```
import :default_values;
import :buffer_obj;
import :infinity_exception;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `buffer_`

```
import :default_values;
import :buffer_obj;
import :infinity_exception;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `buffer_handle`

```
import :block_version;
import :buffer_handle;
import :vector_buffer;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `buffer_manager`

```
        // Change type and status of buffer object of the import data files
        BufferManager *buffer_mgr = InfinityContext::instance().storage()-...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `buffer_mgr`

```
        // Change type and status of buffer object of the import data files
        BufferManager *buffer_mgr = InfinityContext::instance().storage()-...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `buffer_obj`

```
import :default_values;
import :buffer_obj;
import :infinity_exception;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `buffer_type`

```

        VectorBufferType buffer_type = ColumnVector::GetVectorBufferType(*col_def->type());
        if (buffer_type == VectorBufferType::kVarBuffer) ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `build`

```
import :db_meta;
import :build_fast_rough_filter_task;
import :base_expression;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `build_fast_rough_filter_task`

```
import :db_meta;
import :build_fast_rough_filter_task;
import :base_expression;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CastExpression`

```
            BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *column_type);
            std::shared_ptr<BaseExpression> cast_expr =...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CastFunction`

```
        } else {
            BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *column_type);
            std::shared_ptr<BaseExpres...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CatalogError`

```
    if (delete_cmd->db_id_ != db_meta->db_id_str() || delete_cmd->table_id_ != table_meta->table_id_str()) {
        return Status::CatalogError(fmt::...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CatalogTableSegmentKey`

```
Status NewTxn::ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::string segment_id_key = KeyEncode::CatalogTable...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Change`

```

        // Change type and status of buffer object of the import data files
        BufferManager *buffer_mgr = InfinityContext::instance().storage()...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ChangeBufferObjectState`

```
            if (import_file.ends_with(".col") || import_file.ends_with("_out")) {
                buffer_mgr->ChangeBufferObjectState(import_file);
  ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CheckSegments`

```
    TableMeta &table_meta = *table_meta_opt;
    status = table_meta.CheckSegments(segment_ids);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CheckTableIfDelete`

```

Status NewTxn::CheckTableIfDelete(TableMeta &table_meta, bool &has_delete) {
    TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CheckTxn`

```
Status NewTxn::Import(const std::string &db_name, const std::string &table_name, const std::vector<size_t> &block_row_cnts) {
    this->CheckTxn(db_na...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CheckpointOption`

```

Status NewTxn::CheckpointTable(TableMeta &table_meta, const CheckpointOption &option, CheckpointTxnStore *ckp_txn_store) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CheckpointTable`

```

Status NewTxn::CheckpointTable(TableMeta &table_meta, const CheckpointOption &option, CheckpointTxnStore *ckp_txn_store) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CheckpointTxnStore`

```

Status NewTxn::CheckpointTable(TableMeta &table_meta, const CheckpointOption &option, CheckpointTxnStore *ckp_txn_store) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Column`

```
        }
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = table_meta.Get...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ColumnCountMismatch`

```

        return Status::ColumnCountMismatch(err_msg);
    }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ColumnDef`

```
        }
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = table_meta.Get...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ColumnID`

```
            segment_row_cnt_ += cur_block_row_cnt_;
            for (ColumnID i = 0; i < column_cnt_; ++i) {
                ColumnMeta column_meta(i,...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ColumnMeta`

```
        for (size_t i = 0; i < column_cnt_; ++i) {
            ColumnMeta column_meta(i, *block_meta_);
            status = NewCatalog::GetColumnVect...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ColumnVector`

```
            ColumnMeta column_meta(i, *block_meta_);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), 0, Co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ColumnVectorMode`

```
            ColumnMeta column_meta(i, *block_meta_);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), 0, Co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ColumnVectorType`

```
            std::shared_ptr<ColumnVector> output_column_vector = ColumnVector::Make(column_type);
            output_column_vector->Initialize(ColumnV...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CommitAppend`

```

        block_version->CommitAppend(save_ts, commit_ts);
        version_buffer->Save(VersionFileWorkerSaveCtx(commit_ts));
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CommitBlock`

```
        BlockID block_id = block_info.block_id_;
        status = segment_meta.CommitBlock(block_id, commit_ts);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CommitBottomAppend`

```

Status NewTxn::CommitBottomAppend(WalCmdAppendV2 *append_cmd) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CommitCheckpointTableData`

```

Status NewTxn::CommitCheckpointTableData(TableMeta &table_meta, TxnTimeStamp checkpoint_ts) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CommitSegment`

```

    Status status = table_meta.CommitSegment(segment_info.segment_id_, commit_ts);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CommitSegmentVersion`

```

    status = this->CommitSegmentVersion(segment_info, segment_meta);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CommitTS`

```
        std::unique_lock<std::shared_mutex> lock(block_lock->mtx_);
        block_lock->max_ts_ = this->CommitTS();
    }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Compact`

```

struct NewTxnCompactState {
    NewTxnCompactState() = default;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CompactBlock`

```
            BlockMeta block_meta(block_id, segment_meta);
            status = this->CompactBlock(block_meta, compact_state);
            if (!status....
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CompactTxnStore`

```

        base_txn_store_ = std::make_shared<CompactTxnStore>();
        CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(base_txn_s...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ConstantExpr`

```
        }
        std::shared_ptr<ConstantExpr> default_expr = column_def->default_value();
        auto expr = tmp_binder.BuildValueExpr(*default_exp...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Create`

```
            std::shared_ptr<BaseExpression> cast_expr = std::make_shared<CastExpression>(cast, expr, *column_type);
            std::shared_ptr<Expres...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CreateSnapshotFile`

```
    {
        auto CreateSnapshotFile = [&](const std::string &file) -> Status {
            if (pm != nullptr) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CreateSnapshotMetadataJSON`

```

        nlohmann::json json_res = table_snapshot_info->CreateSnapshotMetadataJSON();
        std::string json_string = json_res.dump();
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CreateState`

```
            std::shared_ptr<BaseExpression> cast_expr = std::make_shared<CastExpression>(cast, expr, *column_type);
            std::shared_ptr<Expres...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CreateTableSnapshotFile`

```

Status NewTxn::CreateTableSnapshotFile(TableMeta &table_meta, const SnapshotOption &option, CheckpointTxnStore *ckp_txn_store) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CreateTableSnapshotTxnStore`

```
    }
    CreateTableSnapshotTxnStore *create_txn_store = static_cast<CreateTableSnapshotTxnStore *>(base_txn_store_.get());
    table_snapshot_info->...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `CurrentObjFinalize`

```
        PersistResultHandler handler(pm);
        PersistWriteResult result = pm->CurrentObjFinalize();
        handler.HandleWriteResult(result);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `calc_block_room`

```
    std::vector<std::pair<RowID, u64>> append_ranges;
    auto calc_block_room = [](RowID row_id) -> u64 { return BLOCK_OFFSET_MASK - (row_id.segment_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `called`

```

// This function is called when block is locked
Status
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `cast`

```
import :base_expression;
import :cast_expression;
import :value_expression;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `cast_expr`

```
import :base_expression;
import :cast_expression;
import :value_expression;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `cast_expression`

```
import :base_expression;
import :cast_expression;
import :value_expression;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `cast_function`

```
import :expression_binder;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `catalog_cache`

```
import :base_txn_store;
import :catalog_cache;
import :kv_code;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `catch`

```
        segment_ids = system_cache->ApplySegmentIDs(db_id, table_id, segment_count);
    } catch (const std::exception &e) {
        return Status::Un...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `cause`

```
    } catch (const std::exception &e) {
        return Status::UnexpectedError(fmt::format("Database: {} or db is dropped: {}, cause: ", db_name, tabl...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `change`

```
    // It's debatable which is better. For now, we will keep the
    // behavior unchanged in order to avoid a breaking change to users.
    if (segme...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `char`

```
                auto file_size = obj_addr.part_size_;
                auto buffer = std::make_unique<char[]>(file_size);
                auto [nread, ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `check`

```
    append_txn_store->input_block_ = input_block;
    // append_txn_store->row_ranges_ will be populated after conflict check

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `checkpoint`

```
                std::shared_lock<std::shared_mutex> lock(block_lock->mtx_);
                if (block_lock->checkpoint_ts_ < std::min(option.checkpoin...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `checkpoint_ts`

```
                std::shared_lock<std::shared_mutex> lock(block_lock->mtx_);
                if (block_lock->checkpoint_ts_ < std::min(option.checkpoin...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `checkpoint_ts_`

```
                std::shared_lock<std::shared_mutex> lock(block_lock->mtx_);
                if (block_lock->checkpoint_ts_ < std::min(option.checkpoin...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `chrono`

```

    auto data_start_time = std::chrono::high_resolution_clock::now();

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ckp_txn_store`

```

Status NewTxn::CheckpointTable(TableMeta &table_meta, const CheckpointOption &option, CheckpointTxnStore *ckp_txn_store) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `clear`

```

        column_vectors_.clear();
        column_vectors_.resize(column_cnt_);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `cmds_`

```
    auto wal_command = static_pointer_cast<WalCmd>(delete_command);
    wal_entry_->cmds_.push_back(wal_command);
    txn_context_ptr_->AddOperation(s...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `cnt`

```
        }
        state.column_cnt_ = column_defs_ptr->size();

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `col`

```
import :data_access_state;
import :column_meta;
import :block_meta;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `col_`

```
    {
        auto [col_defs, col_def_status] = table_meta.GetColumnDefs();
        if (!col_def_status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `col_def`

```
    {
        auto [col_defs, col_def_status] = table_meta.GetColumnDefs();
        if (!col_def_status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `col_def_status`

```
    {
        auto [col_defs, col_def_status] = table_meta.GetColumnDefs();
        if (!col_def_status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `col_defs`

```
    {
        auto [col_defs, col_def_status] = table_meta.GetColumnDefs();
        if (!col_def_status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `col_filename`

```
        ColumnID column_id = col_def->id();
        std::shared_ptr<std::string> col_filename = std::make_shared<std::string>(fmt::format("{}.col", co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `col_id`

```
    std::vector<std::shared_ptr<DataType>> column_types;
    for (size_t col_id = 0; col_id < column_count; ++col_id) {
        column_types.emplace_b...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column`

```
import :data_access_state;
import :column_meta;
import :block_meta;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_cnt`

```
        }
        state.column_cnt_ = column_defs_ptr->size();

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_cnt_`

```
        }
        state.column_cnt_ = column_defs_ptr->size();

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_count`

```
    }
    size_t column_count = column_defs->size();

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import row_id;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_defs`

```
        }
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = table_meta.Get...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_defs_`

```
        }
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = table_meta.Get...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_defs_ptr`

```
        }
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = table_meta.Get...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_id`

```
        // append in column file
        for (size_t column_idx = 0; column_idx < input_block->column_count(); ++column_idx) {
            const Colum...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_ids`

```

Status NewTxn::DropColumnsData(TableMeta &table_meta, const std::vector<ColumnID> &column_ids) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_idx`

```
        // append in column file
        for (size_t column_idx = 0; column_idx < input_block->column_count(); ++column_idx) {
            const Colum...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_idx_list`

```
Status
NewTxn::AddColumnsData(TableMeta &table_meta, const std::vector<std::shared_ptr<ColumnDef>> &column_defs, const std::vector<u32> &column_idx_li...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_meta`

```
import :data_access_state;
import :column_meta;
import :block_meta;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_type`

```
    for (size_t i = 0; i < input_blocks.size(); ++i) {
        std::vector<std::shared_ptr<DataType>> column_types;
        block_row_cnts.emplace_bac...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_types`

```
    for (size_t i = 0; i < input_blocks.size(); ++i) {
        std::vector<std::shared_ptr<DataType>> column_types;
        block_row_cnts.emplace_bac...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_vector`

```

        column_vectors_.clear();
        column_vectors_.resize(column_cnt_);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_vectors`

```

        column_vectors_.clear();
        column_vectors_.resize(column_cnt_);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `column_vectors_`

```

        column_vectors_.clear();
        column_vectors_.resize(column_cnt_);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `columns`

```

    auto drop_columns_in_block = [&](BlockMeta &block_meta) {
        TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `commit`

```

    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `commit_ts`

```

    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `commit_ts_`

```

        status = NewCatalog::AddNewBlock1(*new_segment_meta_, commit_ts_, block_meta_);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `commit_ts_from_kv`

```
    if (status.ok()) {
        TxnTimeStamp commit_ts_from_kv = std::stoull(commit_ts_str);
        if (commit_ts == commit_ts_from_kv) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `commit_ts_str`

```
    std::string segment_id_key = KeyEncode::CatalogTableSegmentKey(import_cmd->db_id_, import_cmd->table_id_, import_cmd->segment_info_.segment_id_);
...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `compact`

```

    //    LOG_INFO(fmt::format("Start to compact segment ids: {}", segment_ids.size()));
    LOG_INFO(fmt::format("Compact db_name: {}, table_name: {...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `compact_cmd`

```

Status NewTxn::ReplayCompact(WalCmdCompactV2 *compact_cmd, TxnTimeStamp commit_ts, i64 txn_id) {

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `compact_command`

```
        }
        auto compact_command = std::make_shared<WalCmdCompactV2>(db_name,
                                                                 d...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `compact_state`

```
    LOG_TRACE(fmt::format("Compact: apply segment id: {}", new_segment_ids[0]));
    NewTxnCompactState compact_state;
    status = NewTxnCompactState...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `compact_txn_store`

```
        base_txn_store_ = std::make_shared<CompactTxnStore>();
        CompactTxnStore *compact_txn_store = static_cast<CompactTxnStore *>(base_txn_st...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `config`

```
    std::string import_tmp_dir = "import" + std::to_string(TxnID());
    std::string import_tmp_path = InfinityContext::instance().config()->TempDir()...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `conflict`

```
    append_txn_store->input_block_ = input_block;
    // append_txn_store->row_ranges_ will be populated after conflict check

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `const`

```
import row_id;
import constant_expr;
import data_type;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `constant_expr`

```
import row_id;
import constant_expr;
import data_type;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `continue`

```
            offset = range.second;
            continue;
        }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `copied_row_cnt`

```
    std::optional<BlockMeta> block_meta;
    size_t copied_row_cnt = 0;
    std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `count`

```
        std::vector<std::shared_ptr<DataType>> column_types;
        block_row_cnts.emplace_back(input_blocks[i]->row_count());
        status = Write...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `create_timestamp`

```
    std::string table_key;
    TxnTimeStamp create_timestamp;
    status = GetTableMeta(db_name, table_name, db_meta, table_meta_opt, create_timestamp...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `create_txn_store`

```
    }
    CreateTableSnapshotTxnStore *create_txn_store = static_cast<CreateTableSnapshotTxnStore *>(base_txn_store_.get());
    table_snapshot_info->...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `created`

```
    }
    // TODO: check if the removed segments and segment indexes are created.
    if (skip_cmd) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ctx`

```

                VersionFileWorkerSaveCtx ctx(option.checkpoint_ts_);
                version_buffer->SaveSnapshot(table_snapshot_info, use_memory, ct...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `cur_block_row_cnt_`

```
        if (block_meta_) {
            block_row_cnts_.push_back(cur_block_row_cnt_);
            segment_row_cnt_ += cur_block_row_cnt_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## D

### `DBMeta`

```

    std::shared_ptr<DBMeta> db_meta;
    std::shared_ptr<TableMeta> table_meta_opt;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DEFAULT_BLOCK_CAPACITY`

```
        if (col_def->type()->type() == LogicalType::kBoolean) {
            total_data_size = (DEFAULT_BLOCK_CAPACITY + 7) / 8;
        } else {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DEFAULT_BLOCK_PER_SEGMENT`

```
    size_t segment_count =
        block_cnt % DEFAULT_BLOCK_PER_SEGMENT == 0 ? block_cnt / DEFAULT_BLOCK_PER_SEGMENT : block_cnt / DEFAULT_BLOCK_PER_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DEFAULT_SEGMENT_CAPACITY`

```
        // If reach the end of segment, set it to sealed and build fast rough filter
        if (range.first.segment_offset_ + range.second == DEFAULT...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DataBlock`

```

Status NewTxn::Import(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<DataBlock>> &input_blocks) {
    S...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DataDir`

```
        std::string new_block_dir = *block_meta->GetBlockDir();
        std::string new_block_path = InfinityContext::instance().config()->DataDir() +...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DataFileWorker`

```
            fmt::format("db_{}/tbl_{}/seg_{}/blk_{}", table_info->db_id_, table_info->table_id_, segment_idx, block_idx));
        auto file_worker1 =...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DataType`

```
    for (size_t i = 0; i < input_blocks.size(); ++i) {
        std::vector<std::shared_ptr<DataType>> column_types;
        block_row_cnts.emplace_bac...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DataTypeMismatch`

```
            LOG_ERROR(fmt::format("Attempt to insert different type data into transaction table store"));
            return Status::DataTypeMismatch(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Database`

```
    } catch (const std::exception &e) {
        return Status::UnexpectedError(fmt::format("Database: {} or db is dropped: {}, cause: ", db_name, tabl...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DeferFn`

```

                DeferFn defer_fn([&]() {
                    auto res = pm->PutObjCache(file);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DelUnsealedSegmentID`

```
        if (range.first.segment_offset_ + range.second == DEFAULT_SEGMENT_CAPACITY) {
            table_meta.DelUnsealedSegmentID();
            Build...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Delete`

```

Status NewTxn::Delete(const std::string &db_name, const std::string &table_name, const std::vector<RowID> &row_ids) {
    this->CheckTxn(db_name);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DeleteInBlock`

```

Status NewTxn::DeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, std::vector<BlockOffset> &undo_block_offsets) {
  ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DeleteInner`

```

    return DeleteInner(db_name, table_name, *table_meta_opt, row_ids);
}
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DeleteState`

```
    }
    DeleteState &delete_state = txn_table_store->delete_state();
    DeleteState &undo_delete_state = txn_table_store->undo_delete_state();
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DeleteTxnStore`

```
    if (base_txn_store_ == nullptr) {
        base_txn_store_ = std::make_shared<DeleteTxnStore>();
        DeleteTxnStore *delete_txn_store = static_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DropBlockColumnKey`

```
            auto ts_str = std::to_string(commit_ts);
            kv_instance_->Put(KeyEncode::DropBlockColumnKey(block_meta.segment_meta().table_meta(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DropColumnsData`

```

Status NewTxn::DropColumnsData(TableMeta &table_meta, const std::vector<ColumnID> &column_ids) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DropSegmentIndexKey`

```
                    auto ts_str = std::to_string(commit_ts);
                    kv_instance_->Put(KeyEncode::DropSegmentIndexKey(db_id_str, table_id_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DropSegmentKey`

```
        auto ts_str = std::to_string(commit_ts);
        kv_instance_->Put(KeyEncode::DropSegmentKey(db_id_str, table_id_str, segment_id), ts_str);
  ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DumpIndexCause`

```
                                         segment_row_cnt,
                                         DumpIndexCause::kImport);
            if (!status.o...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `DumpMemIndexTask`

```
                const std::string &index_name = (*index_name_strs)[i];
                std::shared_ptr<DumpMemIndexTask> dump_index_task = std::make_s...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data`

```

module infinity_core:new_txn_data.impl;

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data_access_state`

```
import :wal_entry;
import :data_access_state;
import :column_meta;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data_dir`

```
    PersistenceManager *pm = InfinityContext::instance().persistence_manager();
    std::string data_dir = InfinityContext::instance().config()->DataD...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data_duration`

```
    auto data_end_time = std::chrono::high_resolution_clock::now();
    auto data_duration = std::chrono::duration_cast<std::chrono::milliseconds>(dat...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data_end_time`

```

    auto data_end_time = std::chrono::high_resolution_clock::now();
    auto data_duration = std::chrono::duration_cast<std::chrono::milliseconds>(da...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data_file_worker`

```
import :infinity_context;
import :data_file_worker;
import :var_file_worker;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data_size`

```

                auto [data_size, status2] = column_meta.GetColumnSize(cur_block_row_cnt_, column_meta.get_column_def());
                if (!status2...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data_start_time`

```

    auto data_start_time = std::chrono::high_resolution_clock::now();

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `data_type`

```
import constant_expr;
import data_type;

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `database`

```
        if (commit_ts == commit_ts_from_kv) {
            LOG_WARN(fmt::format("Skipping replay import: Segment {} already exists in table {} of datab...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `db_`

```
import :meta_key;
import :db_meta;
import :build_fast_rough_filter_task;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `db_id`

```

    u64 db_id = std::stoull(table_meta.db_id_str());
    u64 table_id = std::stoull(table_meta.table_id_str());
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `db_id_`

```

    u64 db_id = std::stoull(table_meta.db_id_str());
    u64 table_id = std::stoull(table_meta.table_id_str());
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `db_id_str`

```

    u64 db_id = std::stoull(table_meta.db_id_str());
    u64 table_id = std::stoull(table_meta.table_id_str());
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `db_id_str_`

```
    import_txn_store->db_name_ = db_name;
    import_txn_store->db_id_str_ = table_meta.db_id_str();
    import_txn_store->table_name_ = table_name;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `db_meta`

```
import :meta_key;
import :db_meta;
import :build_fast_rough_filter_task;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `db_name`

```

Status NewTxn::Import(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<DataBlock>> &input_blocks) {
    S...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `db_name_`

```
    ImportTxnStore *import_txn_store = static_cast<ImportTxnStore *>(base_txn_store_.get());
    import_txn_store->db_name_ = db_name;
    import_txn_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `debatable`

```
    // "IMPORT 0 Rows" instead of throwing an exception.
    // It's debatable which is better. For now, we will keep the
    // behavior unchanged in...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `default`

```
import :kv_store;
import :default_values;
import :buffer_obj;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `default_expr`

```
        }
        std::shared_ptr<ConstantExpr> default_expr = column_def->default_value();
        auto expr = tmp_binder.BuildValueExpr(*default_exp...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `default_value`

```
import :kv_store;
import :default_values;
import :buffer_obj;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `default_values`

```
import :kv_store;
import :default_values;
import :buffer_obj;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `defer_fn`

```

                DeferFn defer_fn([&]() {
                    auto res = pm->PutObjCache(file);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `delete`

```
        base_txn_store_ = std::make_shared<DeleteTxnStore>();
        DeleteTxnStore *delete_txn_store = static_cast<DeleteTxnStore *>(base_txn_store_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `delete_cmd`

```

Status NewTxn::ReplayDelete(WalCmdDeleteV2 *delete_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `delete_command`

```
Status NewTxn::DeleteInner(const std::string &db_name, const std::string &table_name, TableMeta &table_meta, const std::vector<RowID> &row_ids) {
    ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `delete_state`

```
    }
    DeleteState &delete_state = txn_table_store->delete_state();
    DeleteState &undo_delete_state = txn_table_store->undo_delete_state();
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `delete_status`

```
    NewTxnTableStore1 *txn_table_store = txn_store_.GetNewTxnTableStore1(db_id_str, table_id_str);
    Status delete_status = txn_table_store->Delete(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `delete_txn_store`

```
        base_txn_store_ = std::make_shared<DeleteTxnStore>();
        DeleteTxnStore *delete_txn_store = static_cast<DeleteTxnStore *>(base_txn_store_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `deprecated_ids`

```

    const std::vector<SegmentID> &deprecated_ids = compact_cmd->deprecated_segment_ids_;

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `deprecated_segment_ids`

```
        compact_txn_store->segment_infos_ = segment_infos;
        compact_txn_store->deprecated_segment_ids_ = segment_ids;
        compact_txn_store...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `deprecated_segment_ids_`

```
        compact_txn_store->segment_infos_ = segment_infos;
        compact_txn_store->deprecated_segment_ids_ = segment_ids;
        compact_txn_store...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `dest_offset`

```
Status
NewTxn::AppendInColumn(ColumnMeta &column_meta, size_t dest_offset, size_t append_rows, const ColumnVector &column_vector, size_t source_offset...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `dest_path`

```
                std::string src_path = old_block_path + "/" + file_name;
                std::string dest_path = new_block_path + "/" + file_name;

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `dest_vec`

```
NewTxn::AppendInColumn(ColumnMeta &column_meta, size_t dest_offset, size_t append_rows, const ColumnVector &column_vector, size_t source_offset) {
   ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `different`

```
                                  txn_id));
            return Status::UnexpectedError("Segment already exists with different commit timestamp");
    ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `directory`

```
        std::vector<std::string> import_file_paths{};
        for (const auto &entry : std::filesystem::directory_iterator(old_block_path)) {
        ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `directory_iterator`

```
        std::vector<std::string> import_file_paths{};
        for (const auto &entry : std::filesystem::directory_iterator(old_block_path)) {
        ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `disk`

```
    if (pm != nullptr) {
        // When all data and index is write to disk, try to finalize the
        PersistResultHandler handler(pm);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `drop_columns_in_block`

```

    auto drop_columns_in_block = [&](BlockMeta &block_meta) {
        TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `drop_columns_in_segment`

```

    auto drop_columns_in_segment = [&](SegmentMeta &segment_meta) {
        auto [block_ids, block_status] = segment_meta.GetBlockIDs1();
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `dropped`

```
    } catch (const std::exception &e) {
        return Status::UnexpectedError(fmt::format("Database: {} or db is dropped: {}, cause: ", db_name, tabl...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `dump`

```
import :bg_task;
import :dump_index_process;
import :mem_index;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `dump_index_process`

```
import :bg_task;
import :dump_index_process;
import :mem_index;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `dump_index_processor`

```
                // Trigger dump index processor to dump mem index for new sealed segment
                auto *dump_index_processor = InfinityContext:...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `dump_index_task`

```
                const std::string &index_name = (*index_name_strs)[i];
                std::shared_ptr<DumpMemIndexTask> dump_index_task = std::make_s...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `duration_cast`

```
    auto data_end_time = std::chrono::high_resolution_clock::now();
    auto data_duration = std::chrono::duration_cast<std::chrono::milliseconds>(dat...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## E

### `Ensure`

```
    if (VarBufferManager *var_buffer_mgr = dest_vec.buffer_->var_buffer_mgr(); var_buffer_mgr != nullptr) {
        //     Ensure buffer obj is loaded...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Execute`

```
            evaluator.Init(nullptr);
            evaluator.Execute(cast_expr, expr_state, output_column_vector);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ExecuteOnNewSealedSegment`

```

    BuildFastRoughFilterTask::ExecuteOnNewSealedSegment(&segment_meta);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Exists`

```

    if (VirtualStore::Exists(import_tmp_path)) {
        Status remove_status = VirtualStore::RemoveDirectory(import_tmp_path);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ExpressionBinder`

```
    std::vector<Value> default_values;
    ExpressionBinder tmp_binder(nullptr);
    for (const auto &column_def : column_defs) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ExpressionEvaluator`

```
            output_column_vector->Initialize(ColumnVectorType::kConstant, 1);
            ExpressionEvaluator evaluator;
            evaluator.Init(nu...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ExpressionState`

```
            std::shared_ptr<BaseExpression> cast_expr = std::make_shared<CastExpression>(cast, expr, *column_type);
            std::shared_ptr<Expres...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `else`

```
            }
        } else {
            Status rename_status = VirtualStore::Rename(old_block_path, new_block_path);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `emplace`

```
        std::vector<std::shared_ptr<DataType>> column_types;
        block_row_cnts.emplace_back(input_blocks[i]->row_count());
        status = Write...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `emplace_back`

```
        std::vector<std::shared_ptr<DataType>> column_types;
        block_row_cnts.emplace_back(input_blocks[i]->row_count());
        status = Write...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `empty`

```
    this->CheckTxn(db_name);
    if (segment_ids.empty()) {
        return Status::UnexpectedError("No segment is given in compact operation");
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `emvb_index_in_mem`

```
import :base_memindex;
import :emvb_index_in_mem;
import :txn_context;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `end`

```
        for (auto &import_file : import_file_paths) {
            if (import_file.ends_with(".col") || import_file.ends_with("_out")) {
              ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ends_with`

```
        for (auto &import_file : import_file_paths) {
            if (import_file.ends_with(".col") || import_file.ends_with("_out")) {
              ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ensure`

```

    // ensure append_cmd->row_ranges_ be block aligned
    std::vector<std::pair<RowID, u64>> append_ranges;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `entries_`

```
                }
                ckp_txn_store->entries_.emplace_back(flush_data_entry);
            }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `entry`

```
import :var_buffer;
import :wal_entry;
import :data_access_state;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `err_msg`

```
    if (input_block->column_count() != column_count) {
        std::string err_msg = fmt::format("Attempt to insert different column count data block ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `evaluator`

```
import :expression_state;
import :expression_evaluator;
import :base_txn_store;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `exception`

```
import :buffer_obj;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `existing`

```
        }
        LOG_DEBUG(fmt::format("CommitBottomAppend block {}, existing row cnt {}, new row cnt {}", block_id, block_row_cnt, range.second));

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## F

### `FIXME`

```
        }
        block_lock->max_ts_ = std::max(block_lock->max_ts_, commit_ts); // FIXME: remove max_ts, undo delete should not revert max_ts
    }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Failed`

```
        if (!remove_status.ok()) {
            LOG_WARN(fmt::format("Failed to remove import temp directory: {}", import_tmp_path));
        }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Fake`

```

    // Fake commit timestamp, in prepare commit phase, it will be replaced by real commit timestamp
    TxnTimeStamp fake_commit_ts = txn_context_ptr...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `FileAccessMode`

```

                auto [read_handle, read_open_status] = VirtualStore::Open(read_path, FileAccessMode::kRead);
                if (!read_open_status.ok...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Finalize`

```

    Status FinalizeBlock() {
        if (block_meta_) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `FinalizeBlock`

```

    Status FinalizeBlock() {
        if (block_meta_) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Finalized`

```

    if (!input_block->Finalized()) {
        UnrecoverableError("Attempt to import unfinalized data block");
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `FlushColumnFiles`

```
            if (flush_column) {
                status = FlushColumnFiles(block_meta, option.checkpoint_ts_);
                if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `FlushDataEntry`

```
            } else {
                auto flush_data_entry = std::make_shared<FlushDataEntry>(table_meta.db_id_str(), table_meta.table_id_str(), segme...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `FlushVersionFile`

```
            if (flush_version) {
                status = FlushVersionFile(block_meta, option.checkpoint_ts_);
                if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `For`

```
    // "IMPORT 0 Rows" instead of throwing an exception.
    // It's debatable which is better. For now, we will keep the
    // behavior unchanged in...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## G

### `Get`

```
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = table_meta.GetColumnDefs...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetBlockDir`

```
        std::string old_block_path = InfinityContext::instance().config()->TempDir() + "/" + import_tmp_dir + "/" + old_block_dir;
        std::string...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetBlockIDs1`

```
        std::vector<BlockID> *block_ids_ptr;
        std::tie(block_ids_ptr, status) = segment_meta.GetBlockIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetBlockLock`

```
    {
        status = block_meta.GetBlockLock(block_lock);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetBlockVisibleRange`

```
    TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
    auto status = NewCatalog::GetBlockVisibleRange(block_meta, begin_ts, commit_ts, range_s...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetBoundFunc`

```
        } else {
            BoundCastFunc cast = CastFunction::GetBoundFunc(value_expr->Type(), *column_type);
            std::shared_ptr<BaseExpres...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetBufferObject`

```
        BufferManager *buffer_mgr = InfinityContext::instance().storage()->buffer_manager();
        version_buffer = buffer_mgr->GetBufferObject(vers...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetColumnBuffer`

```

                Status status = column_meta.GetColumnBuffer(buffer_obj, outline_buffer_obj);
                if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetColumnDefs`

```
        std::shared_ptr<std::vector<std::shared_ptr<ColumnDef>>> column_defs_ptr;
        std::tie(column_defs_ptr, status) = table_meta.GetColumnDefs...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetColumnSize`

```

                auto [data_size, status2] = column_meta.GetColumnSize(cur_block_row_cnt_, column_meta.get_column_def());
                if (!status2...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetColumnVector`

```
            ColumnMeta column_meta(i, *block_meta_);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), 0, Co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetDBTableName`

```

    auto [db_name, table_name] = table_meta.GetDBTableName();
    std::tie(table_snapshot_info, status) = table_meta.MapMetaToSnapShotInfo(db_name, t...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetDataMut`

```
        BufferHandle buffer_handle = version_buffer->Load();
        auto *block_version = reinterpret_cast<BlockVersion *>(buffer_handle.GetDataMut()...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetFilePath`

```
        if (object_paths != nullptr) {
            std::string file_path1 = file_worker1->GetFilePath();
            object_paths->push_back(file_path...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetFirstDeleteTS`

```
            TxnTimeStamp first_delete_ts = 0;
            Status status = segment_meta->GetFirstDeleteTS(first_delete_ts);
            if (!status.ok(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetIndexFiles`

```

        std::vector<std::string> index_files = table_snapshot_info->GetIndexFiles();
        for (const auto &index_file : index_files) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetIndexIDs`

```
    std::vector<std::string> *index_names_ptr = nullptr;
    status = table_meta.GetIndexIDs(index_id_strs_ptr, &index_names_ptr);
    if (!status.ok(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetNewTxnTableStore1`

```

    NewTxnTableStore1 *txn_table_store = txn_store_.GetNewTxnTableStore1(db_id_str, table_id_str);
    Status delete_status = txn_table_store->Delete...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetObjCache`

```
                PersistResultHandler pm_handler(pm);
                PersistReadResult result = pm->GetObjCache(file);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetObjPath`

```

                std::string read_path = pm->GetObjPath(obj_addr.obj_key_);
                std::string write_path = fmt::format("{}/{}/{}", snapshot_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetParentPath`

```

                std::string write_dir = VirtualStore::GetParentPath(write_path);
                if (!VirtualStore::Exists(write_dir)) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetRowCnt1`

```
                                     const std::vector<Value> &default_values) {
    auto [block_row_count, status] = block_meta.GetRowCnt1();
    if ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetSegmentIDs1`

```
        std::vector<SegmentID> *segment_ids_ptr = nullptr;
        std::tie(segment_ids_ptr, status) = table_meta.GetSegmentIDs1();
        if (!statu...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_index_meta.GetSegmentIndexIDs1();...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetSystemCachePtr`

```
    u64 table_id = std::stoull(table_meta.table_id_str());
    SystemCache *system_cache = txn_mgr_->GetSystemCachePtr();
    std::vector<SegmentID> s...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetTableInfo`

```

    auto [table_info, status2] = GetTableInfo(db_name, table_name);
    if (!status2.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetTableMeta`

```
    TxnTimeStamp create_timestamp;
    status = GetTableMeta(db_name, table_name, db_meta, table_meta_opt, create_timestamp, &table_key);
    if (!sta...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetValue`

```
        if (value_expr->Type() == *column_type) {
            default_values.push_back(value_expr->GetValue());
        } else {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetValueByIndex`

```

            default_values.push_back(output_column_vector->GetValueByIndex(0));
        }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetVectorBufferType`

```

        VectorBufferType buffer_type = ColumnVector::GetVectorBufferType(*col_def->type());
        if (buffer_type == VectorBufferType::kVarBuffer) ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `GetVersionBuffer`

```
    std::shared_ptr<std::string> block_dir_ptr = block_meta.GetBlockDir();
    auto [version_buffer, status] = block_meta.GetVersionBuffer();
    if (...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## H

### `HandleReadResult`

```

                const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
                if (!obj_addr.Valid()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `HandleWriteResult`

```
                PersistWriteResult persist_result = pm->Persist(dest_path, src_path);
                handler.HandleWriteResult(persist_result);
     ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## I

### `IMPORT`

```
    // If the number of input blocks is 0, infinity would output
    // "IMPORT 0 Rows" instead of throwing an exception.
    // It's debatable which ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Import`

```

Status NewTxn::Import(const std::string &db_name, const std::string &table_name, const std::vector<std::shared_ptr<DataBlock>> &input_blocks) {
    S...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ImportTxnStore`

```

    base_txn_store_ = std::make_shared<ImportTxnStore>();
    ImportTxnStore *import_txn_store = static_cast<ImportTxnStore *>(base_txn_store_.get())...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `InfinityContext`

```
    std::string import_tmp_dir = "import" + std::to_string(TxnID());
    std::string import_tmp_path = InfinityContext::instance().config()->TempDir()...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Init`

```
            std::shared_ptr<ColumnVector> output_column_vector = ColumnVector::Make(column_type);
            output_column_vector->Initialize(ColumnV...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Initialize`

```
            std::shared_ptr<ColumnVector> output_column_vector = ColumnVector::Make(column_type);
            output_column_vector->Initialize(ColumnV...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `IsReplay`

```
    std::vector<std::string> *index_name_strs = nullptr;
    if (!this->IsReplay()) {
        std::vector<std::string> *index_id_strs = nullptr;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `KeyEncode`

```
Status NewTxn::ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::string segment_id_key = KeyEncode::CatalogTable...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `LOG_DEBUG`

```

    LOG_DEBUG("NewTxn::CommitBottomAppend begin");
    for (const std::pair<RowID, u64> &range : append_ranges) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `LOG_ERROR`

```
        } else {
            LOG_ERROR(fmt::format("Replay import: Segment {} already exists in table {} of database {} with commit ts {}, but replayi...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `LOG_INFO`

```

    //    LOG_INFO(fmt::format("Start to compact segment ids: {}", segment_ids.size()));
    LOG_INFO(fmt::format("Compact db_name: {}, table_name: {...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `LOG_TRACE`

```
    }
    LOG_TRACE(fmt::format("Import: apply segment id starting at: {}, count {}", segment_ids[0], segment_count));

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `LOG_WARN`

```
        if (!remove_status.ok()) {
            LOG_WARN(fmt::format("Failed to remove import temp directory: {}", import_tmp_path));
        }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Load`

```
            TableMeta &table_meta = *table_meta_opt;
            status = NewCatalog::LoadImportedOrCompactedSegment(table_meta, segment_info, fake_co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `LoadFlushedSegment2`

```

    status = NewCatalog::LoadFlushedSegment2(table_meta, segment_info, fake_commit_ts);
    if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `LoadImportedOrCompactedSegment`

```
            TableMeta &table_meta = *table_meta_opt;
            status = NewCatalog::LoadImportedOrCompactedSegment(table_meta, segment_info, fake_co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `LogicalType`

```
        size_t total_data_size = 0;
        if (col_def->type()->type() == LogicalType::kBoolean) {
            total_data_size = (DEFAULT_BLOCK_CAPAC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## M

### `Make`

```

    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `MakeDirectory`

```
                if (!VirtualStore::Exists(write_dir)) {
                    VirtualStore::MakeDirectory(write_dir);
                }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `MapMetaToSnapShotInfo`

```
    auto [db_name, table_name] = table_meta.GetDBTableName();
    std::tie(table_snapshot_info, status) = table_meta.MapMetaToSnapShotInfo(db_name, ta...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## N

### `NewCatalog`

```
    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewCa...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `NewTxn`

```

struct NewTxnCompactState {
    NewTxnCompactState() = default;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `NewTxnCompactState`

```

struct NewTxnCompactState {
    NewTxnCompactState() = default;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `NewTxnGetVisibleRangeState`

```
Status NewTxn::CompactBlock(BlockMeta &block_meta, NewTxnCompactState &compact_state) {
    NewTxnGetVisibleRangeState range_state;
    TxnTimeStamp b...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `NewTxnTableStore1`

```

    NewTxnTableStore1 *txn_table_store = txn_store_.GetNewTxnTableStore1(db_id_str, table_id_str);
    Status delete_status = txn_table_store->Delete...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Next`

```

    Status NextBlock() {
        Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `NextBlock`

```

    Status NextBlock() {
        Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Not`

```
        if (!column_def->default_value()) {
            return Status::NotSupport(fmt::format("Column {} has no default value", column_def->name()));
...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `NotSupport`

```
        if (!column_def->default_value()) {
            return Status::NotSupport(fmt::format("Column {} has no default value", column_def->name()));
...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## O

### `ObjAddr`

```

                const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
                if (!obj_addr.Valid()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Open`

```

                auto [read_handle, read_open_status] = VirtualStore::Open(read_path, FileAccessMode::kRead);
                if (!read_open_status.ok...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## P

### `PATH`

```
    {
        std::string version_filepath = InfinityContext::instance().config()->DataDir() + "/" + *block_dir_ptr + "/" + std::string(BlockVersion::...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Persist`

```

        PersistenceManager *pm = InfinityContext::instance().persistence_manager();
        if (pm != nullptr) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PersistReadResult`

```
                PersistResultHandler pm_handler(pm);
                PersistReadResult result = pm->GetObjCache(file);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PersistResultHandler`

```
        if (pm != nullptr) {
            PersistResultHandler handler(pm);
            for (const auto &entry : std::filesystem::directory_iterator(ol...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PersistWriteResult`

```

                PersistWriteResult persist_result = pm->Persist(dest_path, src_path);
                handler.HandleWriteResult(persist_result);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PersistenceManager`

```

        PersistenceManager *pm = InfinityContext::instance().persistence_manager();
        if (pm != nullptr) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PopulateIndex`

```
            size_t segment_row_cnt = segment_row_cnts[segment_idx];
            status = this->PopulateIndex(db_name,
                                ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PrepareCommitCompact`

```

    return PrepareCommitCompact(compact_cmd);
}
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PrepareCommitDelete`

```

    return PrepareCommitDelete(delete_cmd);
}
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PrepareCommitImport`

```

Status NewTxn::PrepareCommitImport(WalCmdImportV2 *import_cmd) {
    TxnTimeStamp commit_ts = txn_context_ptr_->commit_ts_;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PrepareCommitReplayImport`

```

    return PrepareCommitReplayImport(import_cmd);
}
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Print`

```

Status NewTxn::PrintVersionInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, bool ignore_invisible) {
    std::shared_ptr...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PrintVersionInBlock`

```

Status NewTxn::PrintVersionInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets, bool ignore_invisible) {
    std::shared_ptr...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Put`

```

    // Put the data into local txn store
    if (base_txn_store_ != nullptr) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `PutObjCache`

```
                DeferFn defer_fn([&]() {
                    auto res = pm->PutObjCache(file);
                    pm_handler.HandleWriteResult(res);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## R

### `Read`

```
            ColumnMeta column_meta(i, *block_meta_);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), 0, Co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Refactor`

```
            {
                // TODO: Refactor min_ts_ and max_ts_ to per-column-ts
                std::shared_lock<std::shared_mutex> lock(block_lo...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `RemoveDirectory`

```
    if (VirtualStore::Exists(import_tmp_path)) {
        Status remove_status = VirtualStore::RemoveDirectory(import_tmp_path);
        if (!remove_st...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `RemoveSegmentIDs1`

```
        }
        status = table_meta.RemoveSegmentIDs1(compact_cmd->deprecated_segment_ids_);
        if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `RemoveSegmentIndexIDs`

```
            }
            status = table_index_meta.RemoveSegmentIndexIDs(deprecated_ids);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Rename`

```

        // Rename the data block
        std::string old_block_dir = fmt::format("db_{}/tbl_{}/seg_{}/blk_{}", db_meta->db_id_str(), table_meta.table...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Replay`

```

Status NewTxn::ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::string segment_id_key = KeyEncode::CatalogTabl...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ReplayCompact`

```

Status NewTxn::ReplayCompact(WalCmdCompactV2 *compact_cmd, TxnTimeStamp commit_ts, i64 txn_id) {

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ReplayDelete`

```

Status NewTxn::ReplayDelete(WalCmdDeleteV2 *delete_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ReplayImport`

```

Status NewTxn::ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::string segment_id_key = KeyEncode::CatalogTabl...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `RollbackDelete`

```

Status NewTxn::RollbackDeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets) {
    std::shared_ptr<std::string> block_d...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `RollbackDeleteInBlock`

```

Status NewTxn::RollbackDeleteInBlock(BlockMeta &block_meta, const std::vector<BlockOffset> &block_offsets) {
    std::shared_ptr<std::string> block_d...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `RowID`

```

Status NewTxn::Delete(const std::string &db_name, const std::string &table_name, const std::vector<RowID> &row_ids) {
    this->CheckTxn(db_name);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Rows`

```
    // If the number of input blocks is 0, infinity would output
    // "IMPORT 0 Rows" instead of throwing an exception.
    // It's debatable which ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## S

### `Save`

```

                buffer_obj->Save();
                if (outline_buffer_obj) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SaveSnapshot`

```
                VersionFileWorkerSaveCtx ctx(option.checkpoint_ts_);
                version_buffer->SaveSnapshot(table_snapshot_info, use_memory, ctx...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Saving`

```
    auto data_duration = std::chrono::duration_cast<std::chrono::milliseconds>(data_end_time - data_start_time);
    LOG_TRACE(fmt::format("Saving dat...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Seek`

```

                auto seek_status = read_handle->Seek(obj_addr.part_offset_);
                if (!seek_status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Segment`

```

    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SegmentID`

```

    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SegmentMeta`

```

    std::optional<SegmentMeta> new_segment_meta_{};
    std::optional<BlockMeta> block_meta_{};
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SetDBTableName`

```
    TableMeta table_meta(db_id_str, table_id_str, table_name, this);
    table_meta.SetDBTableName(db_name, table_name);
    std::optional<SegmentMeta...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SetDataSize`

```
                }
                buffer_obj->SetDataSize(data_size);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SetFirstDeleteTS`

```
            if (first_delete_ts == UNCOMMIT_TS) {
                status = segment_meta->SetFirstDeleteTS(commit_ts);
                if (!status.ok()...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SetToCatalog`

```

        col->SetToCatalog(buffer_obj, outline_buffer_obj, ColumnVectorMode::kReadWrite);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SetUnsealedSegmentID`

```
            }
            table_meta.SetUnsealedSegmentID(segment_id);
            if (!status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Size`

```

                auto [data_size, status2] = column_meta.GetColumnSize(cur_block_row_cnt_, column_meta.get_column_def());
                if (!status2...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Skipping`

```
        if (commit_ts == commit_ts_from_kv) {
            LOG_WARN(fmt::format("Skipping replay import: Segment {} already exists in table {} of datab...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SnapshotDir`

```
    std::string data_dir = InfinityContext::instance().config()->DataDir();
    std::string snapshot_dir = InfinityContext::instance().config()->Snaps...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SnapshotOption`

```

Status NewTxn::CreateTableSnapshotFile(TableMeta &table_meta, const SnapshotOption &option, CheckpointTxnStore *ckp_txn_store) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Start`

```

    //    LOG_INFO(fmt::format("Start to compact segment ids: {}", segment_ids.size()));
    LOG_INFO(fmt::format("Compact db_name: {}, table_name: {...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Status`

```

    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Submit`

```
                auto *dump_index_processor = InfinityContext::instance().storage()->dump_index_processor();
                dump_index_processor->Subm...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Sync`

```
                }
                write_handle->Sync();
            } else {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `SystemCache`

```
    u64 table_id = std::stoull(table_meta.table_id_str());
    SystemCache *system_cache = txn_mgr_->GetSystemCachePtr();
    std::vector<SegmentID> s...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## T

### `TODO`

```
    }
    // TODO: check if the removed segments and segment indexes are created.
    if (skip_cmd) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TableIndexMeta`

```
        const std::string &index_name = (*index_names_ptr)[i];
        TableIndexMeta table_index_meta(index_id_str, index_name, table_meta);

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TableInfo`

```

Status NewTxn::Append(const TableInfo &table_info, const std::shared_ptr<DataBlock> &input_block) {
    return Append(*table_info.db_name_, *table_in...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TableMeta`

```

    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TableSnapshotInfo`

```
    Status status;
    std::shared_ptr<TableSnapshotInfo> table_snapshot_info;

```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TempDir`

```
    std::string import_tmp_dir = "import" + std::to_string(TxnID());
    std::string import_tmp_path = InfinityContext::instance().config()->TempDir()...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `This`

```

// This function is called when block is locked
Status
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ToMmap`

```
                bool to_mmap = false;
                status = TryToMmap(block_meta, option.checkpoint_ts_, &to_mmap);
                if (!status.ok(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ToString`

```
            LOG_ERROR(fmt::format("Attempt to insert different type data into transaction table store"));
            return Status::DataTypeMismatch(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TotalSize`

```
        //     Ensure buffer obj is loaded.
        size_t _ = var_buffer_mgr->TotalSize();
    }
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Trigger`

```
                std::shared_ptr<DumpMemIndexTask> dump_index_task = std::make_shared<DumpMemIndexTask>(db_name, table_name, index_name, segment_id);
 ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TryToMmap`

```
                bool to_mmap = false;
                status = TryToMmap(block_meta, option.checkpoint_ts_, &to_mmap);
                if (!status.ok(...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TxnID`

```
    TxnTimeStamp begin_ts = txn_context_ptr_->begin_ts_;
    std::string import_tmp_dir = "import" + std::to_string(TxnID());
    std::string import_t...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `TxnTimeStamp`

```

    static Status Make(TableMeta &table_meta, TxnTimeStamp commit_ts, NewTxnCompactState &state, SegmentID segment_id) {
        Status status = NewC...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Type`

```
    for (size_t i = 0; i < input_blocks.size(); ++i) {
        std::vector<std::shared_ptr<DataType>> column_types;
        block_row_cnts.emplace_bac...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## U

### `UNCOMMIT_TS`

```
            }
            if (first_delete_ts == UNCOMMIT_TS) {
                status = segment_meta->SetFirstDeleteTS(commit_ts);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `UPDATE`

```
    std::string operation_msg =
        fmt::format("UPDATE table {}.{} (db_id: {}, table_id: {})", db_name, table_name, db_meta->db_id_str(), table_m...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `UnexpectedError`

```
    } catch (const std::exception &e) {
        return Status::UnexpectedError(fmt::format("Database: {} or db is dropped: {}, cause: ", db_name, tabl...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (segment_info.block_infos_.size() != compact_state.block_row_cnts_.size()) {
                UnrecoverableError(fmt::format("Block row ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Update`

```

Status NewTxn::Update(const std::string &db_name,
                      const std::string &table_name,
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `UpdateTxnStore`

```
    if (base_txn_store_ == nullptr) {
        base_txn_store_ = std::make_shared<UpdateTxnStore>();
        UpdateTxnStore *update_txn_store = static_...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## V

### `Valid`

```
                const ObjAddr &obj_addr = pm_handler.HandleReadResult(result);
                if (!obj_addr.Valid()) {
                    LOG_INFO(f...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Value`

```

    std::vector<Value> default_values;
    ExpressionBinder tmp_binder(nullptr);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `ValueExpression`

```
        auto expr = tmp_binder.BuildValueExpr(*default_expr, nullptr, 0, false);
        auto *value_expr = static_cast<ValueExpression *>(expr.get())...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `VarBufferManager`

```

    if (VarBufferManager *var_buffer_mgr = dest_vec.buffer_->var_buffer_mgr(); var_buffer_mgr != nullptr) {
        //     Ensure buffer obj is loade...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `VarFileWorker`

```
            std::shared_ptr<std::string> outline_filename = std::make_shared<std::string>(fmt::format("col_{}_out", column_id));
            auto file...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `VectorBufferType`

```

        VectorBufferType buffer_type = ColumnVector::GetVectorBufferType(*col_def->type());
        if (buffer_type == VectorBufferType::kVarBuffer) ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `VersionFileWorkerSaveCtx`

```

                VersionFileWorkerSaveCtx ctx(option.checkpoint_ts_);
                version_buffer->SaveSnapshot(table_snapshot_info, use_memory, ct...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `VirtualStore`

```
        } else {
            Status rename_status = VirtualStore::Rename(old_block_path, new_block_path);
            if (!rename_status.ok()) {
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WalBlockInfo`

```
            for (size_t i = 0; i < segment_info.block_infos_.size(); ++i) {
                WalBlockInfo &block_info = segment_info.block_infos_[i];
 ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WalCmd`

```

Status NewTxn::ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::string segment_id_key = KeyEncode::CatalogTabl...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WalCmdAppendV2`

```

Status NewTxn::CommitBottomAppend(WalCmdAppendV2 *append_cmd) {
    Status status;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WalCmdCompactV2`

```
        }
        auto compact_command = std::make_shared<WalCmdCompactV2>(db_name,
                                                                 d...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WalCmdDeleteV2`

```

Status NewTxn::ReplayDelete(WalCmdDeleteV2 *delete_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::shared_ptr<DBMeta> db_meta;
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WalCmdImportV2`

```

Status NewTxn::ReplayImport(WalCmdImportV2 *import_cmd, TxnTimeStamp commit_ts, i64 txn_id) {
    std::string segment_id_key = KeyEncode::CatalogTabl...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WalSegmentInfo`

```

    std::vector<WalSegmentInfo> segment_infos;
    segment_infos.reserve(segment_count);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `When`

```
    if (pm != nullptr) {
        // When all data and index is write to disk, try to finalize the
        PersistResultHandler handler(pm);
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Write`

```
            ColumnMeta column_meta(i, *block_meta_);
            status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), 0, Co...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `WriteDataBlockToFile`

```
        block_row_cnts.emplace_back(input_blocks[i]->row_count());
        status = WriteDataBlockToFile(db_name, table_name, input_blocks[i], i);
   ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)

### `Writing`

```
    u32 row_cnt = input_block->row_count();
    LOG_INFO(fmt::format("Writing block {}, row_count: {}", input_block_idx, row_cnt));
    size_t segment...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


## _

### `_out`

```
        for (auto &import_file : import_file_paths) {
            if (import_file.ends_with(".col") || import_file.ends_with("_out")) {
              ...
```

[↑ Back to docs](new_txn_data_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
