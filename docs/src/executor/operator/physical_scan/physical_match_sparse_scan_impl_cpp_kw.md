# Keywords Index: physical_match_sparse_scan_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_match_sparse_scan_impl.cpp`
**Total Keywords:** 439

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `AlwaysTrue`

```
        bool use_bitmask = false;
        if (common_query_filter_->AlwaysTrue()) {
            has_some_result = true;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `abort`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `assign`

```
    if (index_index != nullptr && !index_index->new_index_snapshots_.empty()) {
        block_groups.assign(parallel_count, std::make_shared<std::vect...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `auto`

```
    result_names->reserve(column_names.size() + 2);
    for (const auto &name : column_names) {
        result_names->emplace_back(name);
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BMPHandlerPtr`

```
            break;
        auto bmp_search = [&](BMPHandlerPtr bmp_handler, size_t query_id, bool with_lock, const auto &filter) {
            auto qu...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BMPUtil`

```
            auto query = get_ele(query_vector, query_id);
            BmpSearchOptions options = BMPUtil::ParseBmpSearchOptions(match_sparse_expr_->op...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BaseExpression`

```

        std::shared_ptr<BaseExpression> query_expr = match_sparse_expr_->query_sparse_expr_;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BaseTableRef`

```
                                                 u64 table_index,
                                                 std::shared_ptr<BaseTableRef> base_...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Begin`

```
    auto *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BeginTS`

```
    auto *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Bitmask`

```
        ColumnVector column_vector;
        Bitmask bitmask;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BitmaskFilter`

```
        if (use_bitmask) {
            BitmaskFilter<SegmentOffset> filter(bitmask);
            bmp_scan(filter);
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BlockCount`

```
size_t PhysicalMatchSparseScan::TaskletCount() {
    size_t ret = base_table_ref_->block_index_->BlockCount();
    if (base_table_ref_->index_index_.g...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BlockIndex`

```

        const BlockIndex *block_index = base_table_ref_->block_index_.get();
        BlockOffset row_cnt = 0;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BlockMeta`

```

        BlockMeta *block_meta = block_index->GetBlockMeta(segment_id, block_id);
        LOG_DEBUG(fmt::format("MatchSparseScan: segment_id: {}, bloc...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BlockOffset`

```
        const BlockIndex *block_index = base_table_ref_->block_index_.get();
        BlockOffset row_cnt = 0;
        ColumnVector column_vector;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BmpSearchOptions`

```
            auto query = get_ele(query_vector, query_id);
            BmpSearchOptions options = BMPUtil::ParseBmpSearchOptions(match_sparse_expr_->op...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BufferHandle`

```
                }
                BufferHandle index_handle = index_buffer->Load();
                const auto *bmp_handler = reinterpret_cast<const B...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `BufferObj`

```
                ChunkIndexMeta chunk_index_meta(chunk_id, *segment_index_meta);
                BufferObj *index_buffer = nullptr;
                sta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `base_expression`

```
import :expression_state;
import :base_expression;
import :column_vector;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `base_table_ref`

```
import :match_sparse_expression;
import :base_table_ref;
import :block_index;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `base_table_ref_`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    const std::vector<std::string> &column_...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `begin`

```
    } else {
        auto iter = std::find(index_names_ptr->begin(), index_names_ptr->end(), match_sparse_expr_->index_name_);
        if (iter == ind...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `begin_ts`

```
    auto *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `binding`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `bitmask`

```
        ColumnVector column_vector;
        Bitmask bitmask;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `block`

```
import :base_table_ref;
import :block_index;
import :column_expression;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `block_groups`

```
std::vector<std::shared_ptr<std::vector<SegmentID>>>
PhysicalMatchSparseScan::PlanWithIndex(std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> &...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `block_id`

```
import :match_sparse_scan_function_data;
import :global_block_id;
import :bmp_index_file_worker;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `block_ids`

```

    const std::vector<GlobalBlockID> &block_ids = *function_data.global_block_ids_;
    const std::vector<SegmentID> &segment_ids = *function_data.se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `block_ids_idx`

```
    const std::vector<SegmentID> &segment_ids = *function_data.segment_ids_;
    auto &block_ids_idx = function_data.current_block_ids_idx_;
    auto ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `block_index`

```
import :base_table_ref;
import :block_index;
import :column_expression;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `block_index_`

```
size_t PhysicalMatchSparseScan::TaskletCount() {
    size_t ret = base_table_ref_->block_index_->BlockCount();
    if (base_table_ref_->index_index_.g...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :table_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `bmp_handler`

```
import :knn_filter;
import :bmp_handler;
import :status;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `bmp_index`

```
import :global_block_id;
import :bmp_index_file_worker;
import :buffer_handle;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `bmp_index_file_worker`

```
import :global_block_id;
import :bmp_index_file_worker;
import :buffer_handle;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `bmp_scan`

```
        };
        auto bmp_scan = [&](const auto &filter) {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `bmp_search`

```
            break;
        auto bmp_search = [&](BMPHandlerPtr bmp_handler, size_t query_id, bool with_lock, const auto &filter) {
            auto qu...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `bmp_util`

```
import :sparse_util;
import :bmp_util;
import :knn_filter;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `bool`

```

bool PhysicalMatchSparseScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_sparse_scan_state = static_cast<M...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `break`

```
            auto index_snapshot = index_index->Insert(index_name, table_index_meta);
            break;
        }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `buffer_`

```
import :bmp_index_file_worker;
import :buffer_handle;
import :sparse_util;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `buffer_handle`

```
import :bmp_index_file_worker;
import :buffer_handle;
import :sparse_util;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `buffer_obj`

```
import :status;
import :buffer_obj;
import :table_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## C

### `COLUMN_NAME_ROW_ID`

```
    result_names->emplace_back(COLUMN_NAME_SCORE);
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
    return result_names;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `COLUMN_NAME_SCORE`

```
    }
    result_names->emplace_back(COLUMN_NAME_SCORE);
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Calculate`

```
        }
        if (!this->CalculateFilterBitmask(segment_id, block_id, row_cnt, bitmask)) {
            break;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `CalculateFilterBitmask`

```
        }
        if (!this->CalculateFilterBitmask(segment_id, block_id, row_cnt, bitmask)) {
            break;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Cannot`

```
        if (iter == index_snapshot->segment_index_metas_.end()) {
            UnrecoverableError(fmt::format("Cannot find segment index with id: {}", ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ChunkID`

```
        auto bmp_scan = [&](const auto &filter) {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
            if (!stat...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ChunkIndexMeta`

```
            for (ChunkID chunk_id : *chunk_ids_ptr) {
                ChunkIndexMeta chunk_index_meta(chunk_id, *segment_index_meta);
                ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Column`

```
            // knn_column_id isn't in this table index
            LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
         ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ColumnMeta`

```

        ColumnMeta column_meta(search_column_id_, *block_meta);
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ColumnNotExist`

```
            LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
            Status error_status = Status::ColumnNotExist(index_b...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ColumnVector`

```

    const ColumnVector &query_vector = *function_data.query_data_->column_vectors[0];

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ColumnVectorMode`

```
        ColumnMeta column_meta(search_column_id_, *block_meta);
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def()...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `CommitTS`

```
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
    if (!common_query_filter_->TryFinishBuild()) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `CommonQueryFilter`

```
                                                 std::shared_ptr<MatchSparseExpression> match_sparse_expression,
                                     ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `CompareMin`

```
        case SparseMetricType::kInnerProduct: {
            ExecuteInner<DataType, IdxType, CompareMin>(query_context, operator_state);
            br...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `CreateState`

```
        query_data->Init(output_types);
        std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateState(query_expr);
        evalua...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `case`

```
    switch (const auto *sparse_info = static_cast<const SparseInfo *>(column_type.type_info().get()); sparse_info->DataType()) {
        case Embeddin...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `char`

```

        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `check`

```
        }
        // check index type
        if (auto index_type = index_base->index_type_; index_type != IndexType::kBMP) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `chunk_id`

```
        auto bmp_scan = [&](const auto &filter) {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
            if (!stat...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `chunk_ids_ptr`

```
        auto bmp_scan = [&](const auto &filter) {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
            if (!stat...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :segment_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_defs_`

```
    size_t search_column_id = match_sparse_expr_->column_expr_->binding().column_idx;
    auto &search_column_name = base_table_ref_->table_info_->col...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_expr_`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_expression`

```
import :block_index;
import :column_expression;
import :common_query_filter;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_idx`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_meta`

```
import :new_catalog;
import :column_meta;
import :mem_index;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_name`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    const std::vector<std::string> &column_...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_names`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    const std::vector<std::string> &column_...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_names_`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    const std::vector<std::string> &column_...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_type`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result_types = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    const std::...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_types`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result_types = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    const std::...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_types_`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result_types = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    const std::...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_vector`

```
import :base_expression;
import :column_vector;
import :data_block;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `column_vectors`

```
        std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateState(query_expr);
        evaluator.Execute(query_expr, expr_state, quer...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `commit_ts`

```
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
    if (!common_query_filter_->TryFinishBuild()) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `common_query_filter`

```
import :column_expression;
import :common_query_filter;
import :default_values;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `common_query_filter_`

```
    TxnTimeStamp commit_ts = new_txn->CommitTS();
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next tim...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `const`

```
                                                 std::shared_ptr<MatchSparseExpression> match_sparse_expression,
                                     ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `constexpr`

```
    auto *merge_heap = static_cast<MergeHeap *>(function_data.merge_knn_base_.get());
    if constexpr (std::is_same_v<DataT, bool>) {
        using D...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `continue`

```
            if (index_base->column_name() != search_column_name) {
                continue;
            }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `count`

```
PhysicalMatchSparseScan::PlanWithIndex(std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> &block_groups,
                                       ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `create_index_info`

```
import logical_type;
import create_index_info;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `current_block_ids_idx_`

```
    const std::vector<SegmentID> &segment_ids = *function_data.segment_ids_;
    auto &block_ids_idx = function_data.current_block_ids_idx_;
    auto ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `current_segment_ids_idx_`

```
    auto &block_ids_idx = function_data.current_block_ids_idx_;
    auto &segment_ids_idx = function_data.current_segment_ids_idx_;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
                ResultType d = dist_func->Calculate(query_sparse, sparse);
                RowID row_id(segment_id, block_id * DEFAULT_BLOCK_CAPACITY ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `DataBlock`

```
    MatchSparseScanFunctionData &function_data = match_sparse_scan_state->match_sparse_scan_function_data_;
    std::shared_ptr<DataBlock> query_data ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `DataT`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalMatchSparseScan::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalMatchSparseScan::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `DistFunc`

```
    if constexpr (std::is_same_v<DataT, bool>) {
        using DistFuncT = SparseBitDistance<IdxType, ResultType>;
        auto *dist_func = static_ca...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `DistFuncT`

```
    if constexpr (std::is_same_v<DataT, bool>) {
        using DistFuncT = SparseBitDistance<IdxType, ResultType>;
        auto *dist_func = static_ca...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `data`

```
import :default_values;
import :match_sparse_scan_function_data;
import :logger;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `data_block`

```
import :column_vector;
import :data_block;
import :knn_result_handler;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `default`

```
import :common_query_filter;
import :default_values;
import :match_sparse_scan_function_data;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `default_values`

```
import :common_query_filter;
import :default_values;
import :match_sparse_scan_function_data;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `dist_func`

```
        using DistFuncT = SparseBitDistance<IdxType, ResultType>;
        auto *dist_func = static_cast<DistFuncT *>(function_data.sparse_distance_.ge...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `dist_func_ptr`

```

        auto dist_func_ptr = std::make_unique<DistFunc>(match_sparse_expr_->metric_type_);
        dist_func = dist_func_ptr.get();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `double`

```
        case EmbeddingDataType::kElemDouble: {
            ExecuteInner<double>(query_context, match_sparse_scan_state, sparse_info, match_sparse_expr...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    switch (const auto *sparse_info = static_cast<const SparseInfo *>(column_type.type_info().get()); sparse_info->DataType()) {
        case Embeddin...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
        default: {
            std::string embedding_str = EmbeddingType::EmbeddingDataType2String(sparse_info->IndexType());
            Unrecoverabl...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `EmbeddingType`

```
        default: {
            std::string embedding_str = EmbeddingType::EmbeddingDataType2String(sparse_info->IndexType());
            Unrecoverabl...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `End`

```
        LOG_DEBUG(fmt::format("MatchSparseScan: {} task finished", block_ids_idx));
        merge_heap->End();
        i64 result_n = merge_heap->GetS...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalMatchSparseScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_sparse_scan_state = static_cast<M...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ExecuteInner`

```
        case EmbeddingDataType::kElemBit: {
            ExecuteInner<bool>(query_context, match_sparse_scan_state, sparse_info, match_sparse_expr_->me...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ExecuteInnerT`

```

        ExecuteInnerT<DistFuncT, MergeHeap, ResultType>(dist_func, merge_heap, query_context, match_sparse_scan_state);
    } else {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ExpressionEvaluator`

```
    if (!function_data.evaluated_) {
        ExpressionEvaluator evaluator;
        evaluator.Init(nullptr);
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ExpressionState`

```
        query_data->Init(output_types);
        std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateState(query_expr);
        evalua...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ele`

```

    auto get_ele = [](const ColumnVector &column_vector, size_t idx) -> SparseVecRef<typename DistFunc::DataT, typename DistFunc::IndexT> {
        c...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `else`

```
        }
    } else {
        auto iter = std::find(index_names_ptr->begin(), index_names_ptr->end(), match_sparse_expr_->index_name_);
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `embedding_str`

```
        default: {
            std::string embedding_str = EmbeddingType::EmbeddingDataType2String(sparse_info->IndexType());
            Unrecoverabl...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `emplace_back`

```
    for (const auto &name : column_names) {
        result_names->emplace_back(name);
    }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `empty`

```
        const auto &index_snapshots = base_table_ref_->index_index_->new_index_snapshots_vec_;
        if (!index_snapshots.empty()) {
            if ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `end`

```
    } else {
        auto iter = std::find(index_names_ptr->begin(), index_names_ptr->end(), match_sparse_expr_->index_name_);
        if (iter == ind...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `error_status`

```
            LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
            Status error_status = Status::ColumnNotExist(index_b...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `evaluated_`

```

    if (!function_data.evaluated_) {
        ExpressionEvaluator evaluator;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `evaluator`

```
import :infinity_exception;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `expr_state`

```
        query_data->Init(output_types);
        std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateState(query_expr);
        evalua...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `expression_evaluator`

```
import :infinity_exception;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `expression_state`

```
import :expression_evaluator;
import :expression_state;
import :base_expression;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## F

### `false`

```

        bool has_some_result = false;
        Bitmask bitmask;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `file_offset`

```
        const auto *ele = reinterpret_cast<const SparseT *>(column_vector.data()) + idx;
        const auto &[nnz, file_offset] = *ele;
        return...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `filter`

```
import :column_expression;
import :common_query_filter;
import :default_values;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `filter_result_`

```
        } else {
            if (auto it = common_query_filter_->filter_result_.find(segment_id); it != common_query_filter_->filter_result_.end()) {
...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `find`

```
    } else {
        auto iter = std::find(index_names_ptr->begin(), index_names_ptr->end(), match_sparse_expr_->index_name_);
        if (iter == ind...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `finished`

```
    if (block_ids_idx == block_ids.size() && segment_ids_idx == segment_ids.size()) {
        LOG_DEBUG(fmt::format("MatchSparseScan: {} task finished...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `float`

```
        case EmbeddingDataType::kElemFloat: {
            ExecuteInner<float>(query_context, match_sparse_scan_state, sparse_info, match_sparse_expr_-...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `fmt`

```
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping non-knn index....
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `format`

```
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping non-knn index....
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `found`

```
            // knn_column_id isn't in this table index
            LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
         ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `function_data`

```
import :default_values;
import :match_sparse_scan_function_data;
import :logger;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## G

### `GetBMPIndex`

```
            if (auto mem_index = segment_index_meta->GetMemIndex()) {
                auto bmp_index = mem_index->GetBMPIndex();
                if (b...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetBlockMeta`

```

        BlockMeta *block_meta = block_index->GetBlockMeta(segment_id, block_id);
        LOG_DEBUG(fmt::format("MatchSparseScan: segment_id: {}, bloc...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetChunkIDs1`

```
        auto bmp_scan = [&](const auto &filter) {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
            if (!stat...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetColumnVector`

```
        ColumnMeta column_meta(search_column_id_, *block_meta);
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def()...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetData`

```
                BufferHandle index_handle = index_buffer->Load();
                const auto *bmp_handler = reinterpret_cast<const BMPHandlerPtr *>(in...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetDistancesByIdx`

```
        for (size_t query_id = 0; query_id < query_n; ++query_id) {
            result_dists_list.push_back(reinterpret_cast<char *>(merge_heap->GetDi...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetIDsByIdx`

```
            result_dists_list.push_back(reinterpret_cast<char *>(merge_heap->GetDistancesByIdx(query_id)));
            row_ids_list.push_back(merge_h...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetIndexBase`

```
            std::shared_ptr<IndexBase> index_base;
            std::tie(index_base, status) = table_index_meta->GetIndexBase();
            if (!statu...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetIndexBuffer`

```
                BufferObj *index_buffer = nullptr;
                status = chunk_index_meta.GetIndexBuffer(index_buffer);
                if (!status...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetIndexIDs`

```
    std::vector<std::string> *index_names_ptr = nullptr;
    auto status = table_meta->GetIndexIDs(index_id_strs_ptr, &index_names_ptr);
    if (!stat...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetKnnThreshold`

```
    if (merge_heap == nullptr) {
        const auto knn_threshold = GetKnnThreshold(match_sparse_expr_->opt_params_);
        auto merge_knn_ptr = std...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetMemIndex`

```
            }
            if (auto mem_index = segment_index_meta->GetMemIndex()) {
                auto bmp_index = mem_index->GetBMPIndex();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetNewTxn`

```
    Status status;
    auto *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalMatchSparseScan::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_name...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalMatchSparseScan::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetRowCnt1`

```

        std::tie(row_cnt, status) = block_meta->GetRowCnt1();
        if (!status.ok()) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetSize`

```
        merge_heap->End();
        i64 result_n = merge_heap->GetSize();

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GetSparse`

```
        const auto &[nnz, file_offset] = *ele;
        return column_vector.buffer_->template GetSparse<typename DistFunc::DataT, typename DistFunc::I...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `GlobalBlockID`

```
std::vector<std::shared_ptr<std::vector<SegmentID>>>
PhysicalMatchSparseScan::PlanWithIndex(std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> &...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `get`

```
    size_t ret = base_table_ref_->block_index_->BlockCount();
    if (base_table_ref_->index_index_.get() != nullptr) {
        const auto &index_snap...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `get_column_def`

```
        ColumnMeta column_meta(search_column_id_, *block_meta);
        status = NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def()...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `get_ele`

```

    auto get_ele = [](const ColumnVector &column_vector, size_t idx) -> SparseVecRef<typename DistFunc::DataT, typename DistFunc::IndexT> {
        c...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `global_block_id`

```
import :match_sparse_scan_function_data;
import :global_block_id;
import :bmp_index_file_worker;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `global_block_ids_`

```

    const std::vector<GlobalBlockID> &block_ids = *function_data.global_block_ids_;
    const std::vector<SegmentID> &segment_ids = *function_data.se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `group_idx`

```
        block_groups.assign(parallel_count, std::make_shared<std::vector<GlobalBlockID>>());
        size_t group_idx = 0;
        for (const auto &[i...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## H

### `has_some_result`

```

        bool has_some_result = false;
        Bitmask bitmask;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## I

### `IdxType`

```

template <typename DataType, typename IdxType>
void PhysicalMatchSparseScan::ExecuteInner(QueryContext *query_context,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `IndexBase`

```

            std::shared_ptr<IndexBase> index_base;
            std::tie(index_base, status) = table_index_meta->GetIndexBase();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `IndexIndex`

```
            if (base_table_ref_->index_index_.get() == nullptr) {
                base_table_ref_->index_index_ = std::make_shared<IndexIndex>();
    ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `IndexNotExist`

```
        if (iter == index_names_ptr->end()) {
            status = Status::IndexNotExist(match_sparse_expr_->index_name_);
            RecoverableErro...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `IndexT`

```
            }
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `IndexType`

```
            }
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Init`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Insert`

```
            IndexIndex *index_index = base_table_ref_->index_index_.get();
            auto index_snapshot = index_index->Insert(index_name, table_ind...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Invalid`

```
        if (auto index_type = index_base->index_type_; index_type != IndexType::kBMP) {
            LOG_ERROR("Invalid index type");
            Statu...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `InvalidIndexType`

```
            LOG_ERROR("Invalid index type");
            Status error_status = Status::InvalidIndexType("invalid index");
            RecoverableError...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `IsAllTrue`

```
                has_some_result = true;
                use_bitmask = !bitmask.IsAllTrue();
            }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `IsTrue`

```
            for (BlockOffset i = 0; i < row_cnt; ++i) {
                if (!bitmask.IsTrue(i)) {
                    continue;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `i16`

```
        case EmbeddingDataType::kElemInt16: {
            ExecuteInner<i16>(query_context, match_sparse_scan_state, sparse_info, match_sparse_expr_->m...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `i32`

```
        case EmbeddingDataType::kElemInt32: {
            ExecuteInner<i32>(query_context, match_sparse_scan_state, sparse_info, match_sparse_expr_->m...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `i64`

```
PhysicalMatchSparseScan::PlanWithIndex(std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> &block_groups,
                                       ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `idx`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `idx_name`

```
        size_t group_idx = 0;
        for (const auto &[idx_name, index_snapshot] : index_index->new_index_snapshots_) {
            for (const auto &...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `implemented`

```
        default: {
            UnrecoverableError("Not implemented yet");
        }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `import`

```

import :physical_match_sparse_scan;
import :query_context;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index`

```
import :base_table_ref;
import :block_index;
import :column_expression;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_base`

```

            std::shared_ptr<IndexBase> index_base;
            std::tie(index_base, status) = table_index_meta->GetIndexBase();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_buffer`

```
                ChunkIndexMeta chunk_index_meta(chunk_id, *segment_index_meta);
                BufferObj *index_buffer = nullptr;
                sta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_handle`

```
                }
                BufferHandle index_handle = index_buffer->Load();
                const auto *bmp_handler = reinterpret_cast<const B...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_id_str`

```

    std::vector<std::string> *index_id_strs_ptr = nullptr;
    std::vector<std::string> *index_names_ptr = nullptr;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_id_strs_ptr`

```

    std::vector<std::string> *index_id_strs_ptr = nullptr;
    std::vector<std::string> *index_names_ptr = nullptr;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_index`

```
    size_t ret = base_table_ref_->block_index_->BlockCount();
    if (base_table_ref_->index_index_.get() != nullptr) {
        const auto &index_snap...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_index_`

```
    size_t ret = base_table_ref_->block_index_->BlockCount();
    if (base_table_ref_->index_index_.get() != nullptr) {
        const auto &index_snap...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_name`

```
    std::vector<std::string> *index_id_strs_ptr = nullptr;
    std::vector<std::string> *index_names_ptr = nullptr;
    auto status = table_meta->GetI...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_name_`

```
    }
    if (match_sparse_expr_->index_name_.empty()) {
        for (size_t i = 0; i < index_id_strs_ptr->size(); ++i) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_names_ptr`

```
    std::vector<std::string> *index_id_strs_ptr = nullptr;
    std::vector<std::string> *index_names_ptr = nullptr;
    auto status = table_meta->GetI...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_snapshot`

```
    if (base_table_ref_->index_index_.get() != nullptr) {
        const auto &index_snapshots = base_table_ref_->index_index_->new_index_snapshots_vec...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_snapshots`

```
    if (base_table_ref_->index_index_.get() != nullptr) {
        const auto &index_snapshots = base_table_ref_->index_index_->new_index_snapshots_vec...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_type`

```
            }
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `index_type_`

```
            }
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_match_sparse_scan.impl;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_match_sparse_scan.impl;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :expression_evaluator;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import logical_type;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `invalid`

```
            LOG_ERROR("Invalid index type");
            Status error_status = Status::InvalidIndexType("invalid index");
            RecoverableError...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `is_same_v`

```
    auto *merge_heap = static_cast<MergeHeap *>(function_data.merge_knn_base_.get());
    if constexpr (std::is_same_v<DataT, bool>) {
        using D...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `isn`

```
        if (index_base->column_name() != search_column_name) {
            // knn_column_id isn't in this table index
            LOG_ERROR(fmt::forma...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `iter`

```
    } else {
        auto iter = std::find(index_names_ptr->begin(), index_names_ptr->end(), match_sparse_expr_->index_name_);
        if (iter == ind...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `KnnScan`

```
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping non-knn index....
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `knn`

```
import :data_block;
import :knn_result_handler;
import :match_sparse_scan_function_data;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `knn_column_id`

```
        if (index_base->column_name() != search_column_name) {
            // knn_column_id isn't in this table index
            LOG_ERROR(fmt::forma...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `knn_filter`

```
import :bmp_util;
import :knn_filter;
import :bmp_handler;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `knn_result_handler`

```
import :data_block;
import :knn_result_handler;
import :match_sparse_scan_function_data;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `knn_threshold`

```
    if (merge_heap == nullptr) {
        const auto knn_threshold = GetKnnThreshold(match_sparse_expr_->opt_params_);
        auto merge_knn_ptr = std...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `LOG_DEBUG`

```
        block_ids_idx++;
        LOG_DEBUG(fmt::format("MatchSparseScan: block {}", task_id));
        const auto [segment_id, block_id] = block_ids[t...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `LOG_ERROR`

```
            // knn_column_id isn't in this table index
            LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
         ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `LOG_TRACE`

```
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping non-knn index....
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Load`

```
                                                 const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                                      ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `LoadMeta`

```
                                                 const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                                      ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `LogicalType`

```
    result_types->emplace_back(std::make_shared<DataType>(match_sparse_expr_->Type()));
    result_types->emplace_back(std::make_shared<DataType>(Logi...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `load_metas`

```
                                                 const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                                      ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `logger`

```
import :match_sparse_scan_function_data;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import create_index_info;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## M

### `MatchSparseExpression`

```
                                                 std::shared_ptr<BaseTableRef> base_table_ref,
                                                 std::s...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `MatchSparseScan`

```

PhysicalMatchSparseScan::PhysicalMatchSparseScan(u64 id,
                                                 u64 table_index,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `MatchSparseScanFunctionData`

```
    auto *match_sparse_scan_state = static_cast<MatchSparseScanOperatorState *>(operator_state);
    MatchSparseScanFunctionData &function_data = matc...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `MatchSparseScanOperatorState`

```
bool PhysicalMatchSparseScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_sparse_scan_state = static_cast<Ma...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `MergeHeap`

```

    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    auto *merge_heap = static_cast<MergeHeap *>(function_data.merge_knn_base_.get());
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `MergeKnn`

```

    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    auto *merge_heap = static_cast<MergeHeap *>(function_data.merge_knn_base_.get());
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Multiple`

```
            if (index_snapshots.size() != 1) {
                UnrecoverableError("Multiple index snapshots are not supported.");
            }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> PhysicalMatchSparseScan::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `make_unique`

```
        const auto knn_threshold = GetKnnThreshold(match_sparse_expr_->opt_params_);
        auto merge_knn_ptr = std::make_unique<MergeHeap>(query_n,...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `match_sparse_expr`

```
import :physical_operator_type;
import :match_sparse_expression;
import :base_table_ref;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `match_sparse_expr_`

```
                             load_metas),
      match_sparse_expr_(std::move(match_sparse_expression)) {}

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `match_sparse_expression`

```
import :physical_operator_type;
import :match_sparse_expression;
import :base_table_ref;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `match_sparse_scan_function_data`

```
import :default_values;
import :match_sparse_scan_function_data;
import :logger;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `match_sparse_scan_function_data_`

```
    auto *match_sparse_scan_state = static_cast<MatchSparseScanOperatorState *>(operator_state);
    MatchSparseScanFunctionData &function_data = matc...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `match_sparse_scan_state`

```
bool PhysicalMatchSparseScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_sparse_scan_state = static_cast<Ma...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `mem_index`

```
import :column_meta;
import :mem_index;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `merge_heap`

```
    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    auto *merge_heap = static_cast<MergeHeap *>(function_data.merge_knn_base_.get());
    i...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `merge_knn_base_`

```
    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    auto *merge_heap = static_cast<MergeHeap *>(function_data.merge_knn_base_.get());
    i...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `merge_knn_ptr`

```
        const auto knn_threshold = GetKnnThreshold(match_sparse_expr_->opt_params_);
        auto merge_knn_ptr = std::make_unique<MergeHeap>(query_n,...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `metric_type`

```
        case EmbeddingDataType::kElemBit: {
            ExecuteInner<bool>(query_context, match_sparse_scan_state, sparse_info, match_sparse_expr_->me...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `metric_type_`

```
        case EmbeddingDataType::kElemBit: {
            ExecuteInner<bool>(query_context, match_sparse_scan_state, sparse_info, match_sparse_expr_->me...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_match_sparse_scan.impl;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `move`

```
                             load_metas),
      match_sparse_expr_(std::move(match_sparse_expression)) {}

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## N

### `NewCatalog`

```
        }
        status = NewCatalog::SetBlockDeleteBitmask(*block_meta, begin_ts, commit_ts, bitmask);
        if (!status.ok()) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `NewIndexSnapshot`

```
        const BlockIndex *block_index = base_table_ref_->block_index_.get();
        NewIndexSnapshot *index_snapshot = index_index->new_index_snapsho...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Not`

```
        if (iter == index_names_ptr->end()) {
            status = Status::IndexNotExist(match_sparse_expr_->index_name_);
            RecoverableErro...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `new_catalog`

```
import :new_txn;
import :new_catalog;
import :column_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `new_index_snapshots_`

```
    if (base_table_ref_->index_index_.get() != nullptr) {
        const auto &index_snapshots = base_table_ref_->index_index_->new_index_snapshots_vec...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `new_index_snapshots_vec_`

```
    if (base_table_ref_->index_index_.get() != nullptr) {
        const auto &index_snapshots = base_table_ref_->index_index_->new_index_snapshots_vec...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `new_segment_block_index_`

```
            if (auto it = common_query_filter_->filter_result_.find(segment_id); it != common_query_filter_->filter_result_.end()) {
                a...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `new_txn`

```
import :table_meta;
import :new_txn;
import :new_catalog;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `next`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `nnz`

```
        const auto *ele = reinterpret_cast<const SparseT *>(column_vector.data()) + idx;
        const auto &[nnz, file_offset] = *ele;
        return...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `non`

```
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping non-knn index....
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `nullptr`

```
                             PhysicalOperatorType::kMatchSparseScan,
                             nullptr,
                             nullptr,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMatchSparseScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_sparse_scan_state = static_cast<M...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `opt_params_`

```
    if (merge_heap == nullptr) {
        const auto knn_threshold = GetKnnThreshold(match_sparse_expr_->opt_params_);
        auto merge_knn_ptr = std...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `options`

```
            auto query = get_ele(query_vector, query_id);
            BmpSearchOptions options = BMPUtil::ParseBmpSearchOptions(match_sparse_expr_->op...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `output_types`

```

        std::vector<std::shared_ptr<DataType>> output_types;
        output_types.push_back(std::make_shared<DataType>(query_expr->Type()));
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## P

### `ParseBmpSearchOptions`

```
            auto query = get_ele(query_vector, query_id);
            BmpSearchOptions options = BMPUtil::ParseBmpSearchOptions(match_sparse_expr_->op...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `PhysicalFilterScanBase`

```
                                                 std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalFilterScanBase(id,
                 ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `PhysicalMatchSparseScan`

```

PhysicalMatchSparseScan::PhysicalMatchSparseScan(u64 id,
                                                 u64 table_index,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
    : PhysicalFilterScanBase(id,
                             PhysicalOperatorType::kMatchSparseScan,
                             nullptr,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `PlanWithIndex`

```

void PhysicalMatchSparseScan::PlanWithIndex(QueryContext *query_context) {
    size_t search_column_id = match_sparse_expr_->column_expr_->binding()....
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `parallel_count`

```
PhysicalMatchSparseScan::PlanWithIndex(std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> &block_groups,
                                       ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `physical_match_sparse_scan`

```

module infinity_core:physical_match_sparse_scan.impl;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :match_sparse_expression;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `push_back`

```
            for (const auto &[segment_id, segment_index_meta] : index_snapshot->segment_index_metas_) {
                segment_groups[group_idx]->pus...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query`

```
import :physical_match_sparse_scan;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_context`

```
import :physical_match_sparse_scan;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_data`

```
    MatchSparseScanFunctionData &function_data = match_sparse_scan_state->match_sparse_scan_function_data_;
    std::shared_ptr<DataBlock> query_data ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_data_`

```
    MatchSparseScanFunctionData &function_data = match_sparse_scan_state->match_sparse_scan_function_data_;
    std::shared_ptr<DataBlock> query_data ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_expr`

```

        std::shared_ptr<BaseExpression> query_expr = match_sparse_expr_->query_sparse_expr_;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_id`

```

        for (size_t query_id = 0; query_id < query_n; ++query_id) {
            auto query_sparse = get_ele(query_vector, query_id);
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_n`

```

    size_t query_n = match_sparse_expr_->query_n_;
    size_t topn = match_sparse_expr_->topn_;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_n_`

```

    size_t query_n = match_sparse_expr_->query_n_;
    size_t topn = match_sparse_expr_->topn_;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_sparse`

```

        std::shared_ptr<BaseExpression> query_expr = match_sparse_expr_->query_sparse_expr_;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_sparse_expr_`

```

        std::shared_ptr<BaseExpression> query_expr = match_sparse_expr_->query_sparse_expr_;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `query_vector`

```

    const ColumnVector &query_vector = *function_data.query_data_->column_vectors[0];

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ResultType`

```

template <typename DataT, typename IdxType, typename ResultType, template <typename, typename> typename C>
void PhysicalMatchSparseScan::ExecuteInner...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `RowID`

```
    result_types->emplace_back(std::make_shared<DataType>(match_sparse_expr_->Type()));
    result_types->emplace_back(std::make_shared<DataType>(Logi...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ready`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `reinterpret_cast`

```
    auto get_ele = [](const ColumnVector &column_vector, size_t idx) -> SparseVecRef<typename DistFunc::DataT, typename DistFunc::IndexT> {
        co...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `result`

```
import :data_block;
import :knn_result_handler;
import :match_sparse_scan_function_data;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `result_dists_list`

```

        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `result_n`

```
std::shared_ptr<std::vector<std::string>> PhysicalMatchSparseScan::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `result_names`

```
std::shared_ptr<std::vector<std::string>> PhysicalMatchSparseScan::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `result_type`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalMatchSparseScan::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `result_types`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalMatchSparseScan::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `ret`

```
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
    return result_names;
}
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `return`

```
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
    return result_names;
}
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `row`

```
        const BlockIndex *block_index = base_table_ref_->block_index_.get();
        BlockOffset row_cnt = 0;
        ColumnVector column_vector;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `row_cnt`

```
        const BlockIndex *block_index = base_table_ref_->block_index_.get();
        BlockOffset row_cnt = 0;
        ColumnVector column_vector;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `row_id`

```
                ResultType d = dist_func->Calculate(query_sparse, sparse);
                RowID row_id(segment_id, block_id * DEFAULT_BLOCK_CAPACITY ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `row_ids_list`

```
        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
        for (size_t query_id = 0; query_id < query_n; ++quer...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## S

### `Search`

```

                merge_heap->Search(query_id, &d, &row_id, 1);
            }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SearchIndex`

```
            options.use_lock_ = with_lock;
            bmp_handler->template SearchIndex<ResultType, DistFunc>(query, topn, options, filter, query_id,...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SegmentID`

```

std::vector<std::shared_ptr<std::vector<SegmentID>>>
PhysicalMatchSparseScan::PlanWithIndex(std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
        }
        SegmentIndexMeta *segment_index_meta = iter->second.get();

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SegmentOffset`

```
        if (use_bitmask) {
            BitmaskFilter<SegmentOffset> filter(bitmask);
            bmp_scan(filter);
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SetBlockDeleteBitmask`

```
        }
        status = NewCatalog::SetBlockDeleteBitmask(*block_meta, begin_ts, commit_ts, bitmask);
        if (!status.ok()) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SetComplete`

```

        match_sparse_scan_state->SetComplete();
    }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SetOutput`

```

        this->SetOutput(result_dists_list, row_ids_list, sizeof(ResultType), result_n, query_context, match_sparse_scan_state);

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Skipping`

```
            if (index_base->index_type_ != IndexType::kBMP) {
                LOG_TRACE(fmt::format("KnnScan: PlanWithIndex(): Skipping non-knn index....
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SparseBitDistance`

```
    if constexpr (std::is_same_v<DataT, bool>) {
        using DistFuncT = SparseBitDistance<IdxType, ResultType>;
        auto *dist_func = static_ca...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SparseDistance`

```
    } else {
        using DistFuncT = SparseDistance<DataT, IdxType, ResultType>;
        auto *dist_func = static_cast<DistFuncT *>(function_data.sp...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SparseInfo`

```
    const auto &column_type = match_sparse_expr_->column_expr_->Type();
    switch (const auto *sparse_info = static_cast<const SparseInfo *>(column_t...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SparseMetricType`

```
                                           const SparseInfo *sparse_info,
                                           const SparseMetricType &metric_ty...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SparseT`

```
    auto get_ele = [](const ColumnVector &column_vector, size_t idx) -> SparseVecRef<typename DistFunc::DataT, typename DistFunc::IndexT> {
        co...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `SparseVecRef`

```

    auto get_ele = [](const ColumnVector &column_vector, size_t idx) -> SparseVecRef<typename DistFunc::DataT, typename DistFunc::IndexT> {
        c...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Status`

```
        if (iter == index_names_ptr->end()) {
            status = Status::IndexNotExist(match_sparse_expr_->index_name_);
            RecoverableErro...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `search_column_id`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `search_column_id_`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `search_column_name`

```
    size_t search_column_id = match_sparse_expr_->column_expr_->binding().column_idx;
    auto &search_column_name = base_table_ref_->table_info_->col...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `second`

```
        }
        SegmentIndexMeta *segment_index_meta = iter->second.get();

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_groups`

```
                                       QueryContext *query_context) {
    std::vector<std::shared_ptr<std::vector<SegmentID>>> segment_groups(parallel...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_id`

```
        for (const auto &[idx_name, index_snapshot] : index_index->new_index_snapshots_) {
            for (const auto &[segment_id, segment_index_met...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_ids`

```
    const std::vector<GlobalBlockID> &block_ids = *function_data.global_block_ids_;
    const std::vector<SegmentID> &segment_ids = *function_data.seg...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_ids_`

```
    const std::vector<GlobalBlockID> &block_ids = *function_data.global_block_ids_;
    const std::vector<SegmentID> &segment_ids = *function_data.seg...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_ids_idx`

```
    auto &block_ids_idx = function_data.current_block_ids_idx_;
    auto &segment_ids_idx = function_data.current_segment_ids_idx_;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_index_metas_`

```
            }
            ret = index_snapshots[0]->segment_index_metas_.size();
        }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_it`

```
            if (auto it = common_query_filter_->filter_result_.find(segment_id); it != common_query_filter_->filter_result_.end()) {
                a...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_meta`

```
import :chunk_index_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_offset`

```
                }
                size_t segment_row_count = segment_it->second.segment_offset();
                bitmask = it->second;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `segment_row_count`

```
                }
                size_t segment_row_count = segment_it->second.segment_offset();
                bitmask = it->second;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `shared_ptr`

```
                                                 u64 table_index,
                                                 std::shared_ptr<BaseTableRef> base_...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `size`

```
    const std::vector<std::string> &column_names = *base_table_ref_->column_names_;
    result_names->reserve(column_names.size() + 2);
    for (const...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `size_t`

```

size_t PhysicalMatchSparseScan::TaskletCount() {
    size_t ret = base_table_ref_->block_index_->BlockCount();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `sizeof`

```

        this->SetOutput(result_dists_list, row_ids_list, sizeof(ResultType), result_n, query_context, match_sparse_scan_state);

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `snapshots`

```
    if (base_table_ref_->index_index_.get() != nullptr) {
        const auto &index_snapshots = base_table_ref_->index_index_->new_index_snapshots_vec...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `sparse`

```

module infinity_core:physical_match_sparse_scan.impl;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `sparse_distance_`

```
        using DistFuncT = SparseBitDistance<IdxType, ResultType>;
        auto *dist_func = static_cast<DistFuncT *>(function_data.sparse_distance_.ge...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `sparse_info`

```
import match_sparse_expr;
import sparse_info;
import internal_types;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `sparse_util`

```
import :buffer_handle;
import :sparse_util;
import :bmp_util;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `static_cast`

```
    }
    if (static_cast<i64>(block_groups.size()) != parallel_count) {
        UnrecoverableError("block_groups.size() != parallel_count");
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `status`

```
import :bmp_handler;
import :status;
import :buffer_obj;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> PhysicalMatchSparseScan::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_name...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `supported`

```
            if (index_snapshots.size() != 1) {
                UnrecoverableError("Multiple index snapshots are not supported.");
            }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `switch`

```
    const auto &column_type = match_sparse_expr_->column_expr_->Type();
    switch (const auto *sparse_info = static_cast<const SparseInfo *>(column_t...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## T

### `TableIndexMeta`

```
            const std::string &index_name = (*index_names_ptr)[i];
            auto table_index_meta = std::make_shared<TableIndexMeta>(index_id_str, ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `TableMeta`

```

    TableMeta *table_meta = table_meta = base_table_ref_->block_index_->table_meta_.get();

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `TaskletCount`

```

size_t PhysicalMatchSparseScan::TaskletCount() {
    size_t ret = base_table_ref_->block_index_->BlockCount();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `TryFinishBuild`

```
    TxnTimeStamp commit_ts = new_txn->CommitTS();
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next tim...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    auto *new_txn = query_context->GetNewTxn();
    TxnTimeStamp begin_ts = new_txn->BeginTS();
    TxnTimeStamp commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `Type`

```
    : PhysicalFilterScanBase(id,
                             PhysicalOperatorType::kMatchSparseScan,
                             nullptr,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `table`

```
import :match_sparse_expression;
import :base_table_ref;
import :block_index;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `table_index`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `table_info_`

```
    size_t search_column_id = match_sparse_expr_->column_expr_->binding().column_idx;
    auto &search_column_name = base_table_ref_->table_info_->col...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `table_meta`

```
import :buffer_obj;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `table_meta_`

```

    TableMeta *table_meta = table_meta = base_table_ref_->block_index_->table_meta_.get();

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `task`

```

    auto task_id = block_ids_idx;
    while (task_id < block_ids.size()) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `task_id`

```

    auto task_id = block_ids_idx;
    while (task_id < block_ids.size()) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `template`

```

template <typename DataType>
void PhysicalMatchSparseScan::ExecuteInner(QueryContext *query_context,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `tie`

```
            std::shared_ptr<IndexBase> index_base;
            std::tie(index_base, status) = table_index_meta->GetIndexBase();
            if (!statu...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `time`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `topn`

```
    size_t query_n = match_sparse_expr_->query_n_;
    size_t topn = match_sparse_expr_->topn_;
    MatchSparseScanFunctionData &function_data = match...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `topn_`

```
    size_t query_n = match_sparse_expr_->query_n_;
    size_t topn = match_sparse_expr_->topn_;
    MatchSparseScanFunctionData &function_data = match...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `true`

```

        function_data.evaluated_ = true;
    }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :match_sparse_expression;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `type_info`

```
    const auto &column_type = match_sparse_expr_->column_expr_->Type();
    switch (const auto *sparse_info = static_cast<const SparseInfo *>(column_t...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `typename`

```

template <typename DataType>
void PhysicalMatchSparseScan::ExecuteInner(QueryContext *query_context,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (index_snapshots.size() != 1) {
                UnrecoverableError("Multiple index snapshots are not supported.");
            }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `u64`

```

PhysicalMatchSparseScan::PhysicalMatchSparseScan(u64 id,
                                                 u64 table_index,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `use_bitmask`

```
        Bitmask bitmask;
        bool use_bitmask = false;
        if (common_query_filter_->AlwaysTrue()) {
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `use_lock_`

```
            BmpSearchOptions options = BMPUtil::ParseBmpSearchOptions(match_sparse_expr_->opt_params_);
            options.use_lock_ = with_lock;
   ...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `using`

```

    using MergeHeap = MergeKnn<ResultType, C, ResultType>;
    auto *merge_heap = static_cast<MergeHeap *>(function_data.merge_knn_base_.get());
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `vector`

```
import :base_expression;
import :column_vector;
import :data_block;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `void`

```

void PhysicalMatchSparseScan::Init(QueryContext *query_context) { search_column_id_ = match_sparse_expr_->column_expr_->binding().column_idx; }

```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `wait`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `while`

```
    auto task_id = block_ids_idx;
    while (task_id < block_ids.size()) {
        block_ids_idx++;
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `with_lock`

```
            break;
        auto bmp_search = [&](BMPHandlerPtr bmp_handler, size_t query_id, bool with_lock, const auto &filter) {
            auto qu...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `yet`

```
        default: {
            UnrecoverableError("Not implemented yet");
        }
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_sparse_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
