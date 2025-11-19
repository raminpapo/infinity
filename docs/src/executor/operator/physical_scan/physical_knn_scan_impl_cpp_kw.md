# Keywords Index: physical_knn_scan_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_knn_scan_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `AlwaysTrue`

```
        bool use_bitmask = false;
        if (common_query_filter_->AlwaysTrue()) {
            has_some_result = true;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `AppendFilter`

```
                    SegmentOffset max_segment_offset = block_index->GetSegmentOffset(segment_id);
                    AppendFilter filter(max_segment_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `abort`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `actual`

```
                real_knn_query_elem_type_ = embedding_info->Type();
                real_query_embedding_dimension_ = embedding_info->Dimension(); // ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `after`

```
            if (auto it = common_query_filter_->filter_result_.find(segment_id); it != common_query_filter_->filter_result_.end()) {
                L...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `alias_`

```

std::string PhysicalKnnScan::TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `aligned`

```
                case EmbeddingDataType::kElemBFloat16: {
                    // cast to aligned f32
                    new_query_embedding_type = Emb...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `aligned_ptr`

```
    if (new_query_embedding_type != EmbeddingDataType::kElemInvalid) {
        const auto aligned_ptr =
            GetAlignedCast(src_knn_expr.query_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `alignment`

```
            // use the old query embedding
            // no need for alignment
            break;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `all`

```
        case EmbeddingDataType::kElemBit:
            [[fallthrough]];
        case EmbeddingDataType::kElemUInt8:
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `also`

```
        case EmbeddingDataType::kElemBFloat16: {
            // expect query embedding to be also float type
            switch (src_query_embedding_t...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `always`

```
void PhysicalKnnScan::ExecuteInternalByColumnDataTypeAndQueryDataType(QueryContext *query_context, KnnScanOperatorState *knn_scan_operator_state) {
  ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `apply`

```
    // check column basic embedding data type and query embedding data type
    // apply necessary cast
    const auto src_query_embedding_type = src_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `arguments`

```
    auto *knn_expr = knn_expression_.get();
    const auto *column_expr = static_cast<const ColumnExpression *>(knn_expr->arguments()[0].get());
    c...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `auto`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BFloat16T`

```
        case EmbeddingDataType::kElemBFloat16: {
            return ExecuteInternalByColumnDataType<t, BFloat16T>(query_context, knn_scan_operator_sta...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BaseTableRef`

```
PhysicalKnnScan::PhysicalKnnScan(u64 id,
                                 std::shared_ptr<BaseTableRef> base_table_ref,
                              ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Begin`

```
    auto *new_txn = query_context->GetNewTxn();
    auto begin_ts = new_txn->BeginTS();
    auto commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BeginTS`

```
    auto *new_txn = query_context->GetNewTxn();
    auto begin_ts = new_txn->BeginTS();
    auto commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Bitmask`

```
            }
            Bitmask bitmask;
            if (this->CalculateFilterBitmask(segment_id, block_id, row_count, bitmask)) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BitmaskFilter`

```
            if (use_bitmask) {
                BitmaskFilter<SegmentOffset> filter(bitmask);
                if (with_lock) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BlockCount`

```

size_t PhysicalKnnScan::BlockEntryCount() const { return base_table_ref_->block_index_->BlockCount(); }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BlockEntryCount`

```

size_t PhysicalKnnScan::BlockEntryCount() const { return base_table_ref_->block_index_->BlockCount(); }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BlockID`

```
            ColumnMeta column_meta(knn_column_id, *block_meta);
            BlockID block_id = block_meta->block_id();
            SegmentID segment_i...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BlockIndex`

```
    // Generate task set: index segment and no index block
    BlockIndex *block_index = base_table_ref_->block_index_.get();
    for (const auto &[se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BlockMeta`

```

    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndex...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BlockOffset`

```
                              SegmentOffset segment_offset,
                              BlockOffset block_offset);

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BlockScanTaskCount`

```

size_t PhysicalKnnScan::BlockScanTaskCount() const {
    const u32 block_cnt = block_column_entries_size_;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BruteForceBlockScan`

```
template <LogicalType t, typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
struct BruteForceBlockScan;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `BufferObj`

```
                        ChunkIndexMeta chunk_index_meta(chunk_id, *segment_index_meta);
                        BufferObj *index_buffer = nullptr;
   ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `base`

```
import :knn_expression;
import :physical_filter_scan_base;
import :logger;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `base_table_ref`

```
PhysicalKnnScan::PhysicalKnnScan(u64 id,
                                 std::shared_ptr<BaseTableRef> base_table_ref,
                              ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `base_table_ref_`

```

// TableInfo *PhysicalKnnScan::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `basic`

```
auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `begin`

```
            LOG_TRACE(fmt::format("Use index: {}", knn_expression_->using_index_));
            auto iter = std::find(index_names_ptr->begin(), index_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `begin_ts`

```
    auto *new_txn = query_context->GetNewTxn();
    auto begin_ts = new_txn->BeginTS();
    auto commit_ts = new_txn->CommitTS();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `binding`

```
    auto *column_expr = static_cast<ColumnExpression *>(knn_expr->arguments()[0].get());
    return column_expr->binding().column_idx;
}
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `bitmask`

```
            }
            Bitmask bitmask;
            if (this->CalculateFilterBitmask(segment_id, block_id, row_count, bitmask)) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block`

```
import :logger;
import :block_index;
import :knn_scan_data;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_cnt`

```
size_t PhysicalKnnScan::BlockScanTaskCount() const {
    const u32 block_cnt = block_column_entries_size_;
    if (block_cnt <= 0)
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_column_entries_size_`

```
size_t PhysicalKnnScan::BlockScanTaskCount() const {
    const u32 block_cnt = block_column_entries_size_;
    if (block_cnt <= 0)
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_column_idx`

```
    std::unique_ptr<ColumnDataType[]> buffer_ptr_for_cast;
    if (u64 block_column_idx =
            knn_scan_function_data->execute_block_scan_job_ ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_id`

```
    if (u64 block_column_idx =
            knn_scan_function_data->execute_block_scan_job_ ? knn_scan_shared_data->current_block_idx_++ : std::numeric...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_index`

```
import :logger;
import :block_index;
import :knn_scan_data;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_index_`

```

    TableMeta *table_meta = base_table_ref_->block_index_->table_meta_.get();

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_map`

```
        } else {
            const auto &block_map = segment_info.block_map();
            for (const auto &block_meta : block_map) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_metas_`

```

    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndex...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_n`

```
    size_t brute_task_n = 1;
    for (const auto &[block_n, job_n] : block_parallel_options_) {
        if (block_cnt < block_n) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_offset`

```
                              SegmentOffset segment_offset,
                              BlockOffset block_offset);

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `block_parallel_options_`

```
    // 1. [50, 100), 2 thread
    block_parallel_options_.emplace_back(50, 2);
    // 2. [100, +Inf), 3 threads
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `bool`

```

bool PhysicalKnnScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *knn_scan_operator_state = static_cast<KnnScanOp...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `break`

```
            // no need for alignment
            break;
        }
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `brute`

```
void PhysicalKnnScan::InitBlockParallelOption() {
    // TODO: Set brute force block parallel option
    // 0. [0, 50), 1 thread
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `brute_task_n`

```
        return 0;
    size_t brute_task_n = 1;
    for (const auto &[block_n, job_n] : block_parallel_options_) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `buffer_manager`

```
import :column_expression;
import :buffer_manager;
import :merge_knn;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `buffer_obj`

```
import :knn_result_handler;
import :buffer_obj;
import :data_block;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `buffer_ptr_for_cast`

```

    std::unique_ptr<ColumnDataType[]> buffer_ptr_for_cast;
    if (u64 block_column_idx =
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `CalculateFilterBitmask`

```
            Bitmask bitmask;
            if (this->CalculateFilterBitmask(segment_id, block_id, row_count, bitmask)) {
                status = NewCat...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Cannot`

```
            // TODO: not supported yet
            RecoverableError(Status::NotSupport(fmt::format("Cannot query on column with basic embedding data t...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Cast`

```
        const auto aligned_ptr =
            GetAlignedCast(src_knn_expr.query_embedding_.ptr, src_knn_expr.dimension_, src_query_embedding_type, new_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Check`

```
    column_embedding_dimension_ = embedding_type_info->Dimension();
    // Check if we need to evaluate a function expression (e.g., FDE) to generate ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ChunkID`

```
        auto get_chunks = [&segment_index_meta] {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
            if (!stat...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ChunkIndexMeta`

```
                    for (ChunkID chunk_id : *chunk_ids_ptr) {
                        ChunkIndexMeta chunk_index_meta(chunk_id, *segment_index_meta);
...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Column`

```
    auto *knn_expr = knn_expression_.get();
    const auto *column_expr = static_cast<const ColumnExpression *>(knn_expr->arguments()[0].get());
    c...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnDataT`

```
        case EmbeddingDataType::kElemUInt8: {
            return ExecuteInternalByColumnDataType<t, u8>(query_context, knn_scan_operator_state);
     ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnDataType`

```
        case EmbeddingDataType::kElemUInt8: {
            return ExecuteInternalByColumnDataType<t, u8>(query_context, knn_scan_operator_state);
     ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnExpression`

```
    auto *knn_expr = knn_expression_.get();
    const auto *column_expr = static_cast<const ColumnExpression *>(knn_expr->arguments()[0].get());
    c...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnID`

```

std::vector<size_t> &PhysicalKnnScan::ColumnIDs() const { return base_table_ref_->column_ids_; }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnIDs`

```

std::vector<size_t> &PhysicalKnnScan::ColumnIDs() const { return base_table_ref_->column_ids_; }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnMeta`

```
            BlockMeta *block_meta = knn_scan_shared_data->block_metas_->at(block_column_idx);
            ColumnMeta column_meta(knn_column_id, *block...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnNotExist`

```
                LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
                RecoverableError(Status::ColumnNotExist(inde...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnVector`

```
        // Create output column vector for function result
        std::shared_ptr<ColumnVector> output_column = ColumnVector::Make(std::make_shared<D...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ColumnVectorMode`

```
                status =
                    NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kRead...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `CommitTS`

```
    auto begin_ts = new_txn->BeginTS();
    auto commit_ts = new_txn->CommitTS();

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `CommonQueryFilter`

```
                                 std::shared_ptr<KnnExpression> knn_expression,
                                 const std::shared_ptr<CommonQueryFilt...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Compare`

```
        case KnnDistanceType::kHamming: {
            return ExecuteInternalByColumnDataTypeAndQueryDataType<t, ColumnDataT, CompareMax, f32>(query_co...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `CompareMax`

```
        case KnnDistanceType::kHamming: {
            return ExecuteInternalByColumnDataTypeAndQueryDataType<t, ColumnDataT, CompareMax, f32>(query_co...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `CompareMin`

```
        case KnnDistanceType::kInnerProduct: {
            return ExecuteInternalByColumnDataTypeAndQueryDataType<t, ColumnDataT, CompareMin, f32>(que...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Complete`

```
        LOG_TRACE(fmt::format("KnnScan: {} task finished", knn_scan_function_data->task_id_));
        // all task Complete

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Create`

```

        // Create expression evaluator without input data block (for constant expressions)
        ExpressionEvaluator evaluator;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `CreateState`

```
        // Create expression state for the function
        std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateState(function_expr);...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `called`

```
void PhysicalKnnScan::PlanWithIndex(QueryContext *query_context) { // TODO: return base entry vector
    InitBlockParallelOption();                   ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `case`

```
    switch (column_embedding_type) {
        case EmbeddingDataType::kElemBit:
            [[fallthrough]];
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `cast`

```
    // check column basic embedding data type and query embedding data type
    // apply necessary cast
    const auto src_query_embedding_type = src_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `char`

```
                auto embedding_info = static_cast<const EmbeddingInfo *>(embedding_value.type().type_info().get());
                std::span<char> em...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `check`

```
auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `chunk`

```

        auto get_chunks = [&segment_index_meta] {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `chunk_id`

```
        auto get_chunks = [&segment_index_meta] {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
            if (!stat...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `chunk_ids_ptr`

```
        auto get_chunks = [&segment_index_meta] {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
            if (!stat...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `chunk_index_meta`

```
                    for (ChunkID chunk_id : *chunk_ids_ptr) {
                        ChunkIndexMeta chunk_index_meta(chunk_id, *segment_index_meta);
...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column`

```
import :infinity_exception;
import :column_expression;
import :buffer_manager;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_data_type`

```
    const auto *column_expr = static_cast<const ColumnExpression *>(knn_expr->arguments()[0].get());
    const auto column_data_type = column_expr->Ty...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_defs_`

```
    size_t knn_column_id = GetColumnID();
    auto &knn_column_name = base_table_ref_->table_info_->column_defs_[knn_column_id]->name();

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_elem_type`

```
    const auto *embedding_type_info = static_cast<const EmbeddingInfo *>(column_data_type.type_info().get());
    const auto column_elem_type = embedd...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_elem_type_`

```
    const auto column_elem_type = embedding_type_info->Type();
    column_elem_type_ = column_elem_type;
    column_embedding_dimension_ = embedding_t...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_embedding_dimension_`

```
    column_elem_type_ = column_elem_type;
    column_embedding_dimension_ = embedding_type_info->Dimension();
    // Check if we need to evaluate a fu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_embedding_type`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_expr`

```
import :infinity_exception;
import :column_expression;
import :buffer_manager;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_expression`

```
import :infinity_exception;
import :column_expression;
import :buffer_manager;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_ids_`

```

std::vector<size_t> &PhysicalKnnScan::ColumnIDs() const { return base_table_ref_->column_ids_; }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_idx`

```
    auto *column_expr = static_cast<ColumnExpression *>(knn_expr->arguments()[0].get());
    return column_expr->binding().column_idx;
}
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_logical_type_`

```
            // support knn
            column_logical_type_ = column_data_type.type();
            break;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :mem_index;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_name`

```
    size_t knn_column_id = GetColumnID();
    auto &knn_column_name = base_table_ref_->table_info_->column_defs_[knn_column_id]->name();

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `column_vector`

```
                              const u32 embedding_dim,
                              const ColumnVector &column_vector,
                              ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `commit_ts`

```
    auto begin_ts = new_txn->BeginTS();
    auto commit_ts = new_txn->CommitTS();

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `common_query_filter`

```
                                 std::shared_ptr<KnnExpression> knn_expression,
                                 const std::shared_ptr<CommonQueryFilt...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `common_query_filter_`

```

    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `const`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `constant`

```

        // Create expression evaluator without input data block (for constant expressions)
        ExpressionEvaluator evaluator;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `constexpr`

```
    Status status;
    if constexpr (!(IsAnyOf<ColumnDataType, u8, i8, f32>)) {
        UnrecoverableError("Invalid data type");
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `continue`

```
                    // knn_column_id isn't in this table index
                    continue;
                }
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `could`

```

    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    bool is_rabitq = false;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `create_index_info`

```

import create_index_info;
import knn_expr;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `current_block_idx_`

```
    if (u64 block_column_idx =
            knn_scan_function_data->execute_block_scan_job_ ? knn_scan_shared_data->current_block_idx_++ : std::numeric...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `current_index_idx_`

```
        } while (block_column_idx < brute_task_n);
    } else if (u64 index_idx = knn_scan_shared_data->current_index_idx_++; index_idx < index_task_n...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
                SegmentOffset segment_offset = unique_row_ids[i].segment_offset_;
                BlockID block_id = segment_offset / DEFAULT_BLOCK_CA...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `DataType`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Dimension`

```
    column_elem_type_ = column_elem_type;
    column_embedding_dimension_ = embedding_type_info->Dimension();
    // Check if we need to evaluate a fu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `DistanceDataType`

```

template <LogicalType t, typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
struct BruteForceBlockScan;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `d_ptr`

```
    if (new_query_embedding_type != EmbeddingDataType::kElemInvalid) {
        const auto aligned_ptr =
            GetAlignedCast(src_knn_expr.query_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `data`

```
import :block_index;
import :knn_scan_data;
import :knn_filter;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `data_block`

```
import :buffer_obj;
import :data_block;
import :index_hnsw;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `data_ptr`

```
                } else {
                    const auto data_ptr =
                        reinterpret_cast<const ColumnDataType *>(column_vector.data...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `data_span`

```
    const ColumnDataType *query_ptr = knn_query_ptr;
    const auto [data_span, embedding_num] = column_vector.GetMultiVectorRaw(block_offset);
    Di...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `data_type_size_`

```
                    const auto data_ptr =
                        reinterpret_cast<const ColumnDataType *>(column_vector.data() + block_offset * colum...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `db_row_id`

```
                    DistanceDataType result_dist = dist_func->dist_func_(knn_query_ptr, data_ptr, embedding_dim);
                    const RowID db_r...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `deallocation`

```
                real_query_embedding_dimension_ = embedding_info->Dimension(); // Store actual dimension
                // Store the embedding data t...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `decay_t`

```
            const auto new_dist = dist_func->dist_func_(query_ptr, target_ptr, embedding_dim);
            static_assert(std::is_same_v<decltype(resul...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `decltype`

```
    }
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, EmbeddingDataType> result = {nullptr,
                        ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `default`

```
                }
                default: {
                    RecoverableError(
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `dimension`

```
import :value;
import :fixed_dimensional_encoding;
import :function_expression;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `dimension_`

```
        const auto aligned_ptr =
            GetAlignedCast(src_knn_expr.query_embedding_.ptr, src_knn_expr.dimension_, src_query_embedding_type, new_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `dist_func`

```
void MultiVectorSearchOneLine(MergeKnn<ColumnDataType, C, DistanceDataType> *merge_heap,
                              KnnDistance1<ColumnDataType, Di...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `dist_func_`

```
                        reinterpret_cast<const ColumnDataType *>(column_vector.data() + block_offset * column_vector.data_type_size_);
               ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `distance`

```
    const auto query_elem_type = knn_scan_operator_state->knn_scan_function_data_->knn_scan_shared_data_->query_elem_type_;
    const auto query_dist_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `dists`

```
        size_t query_n = knn_scan_shared_data->query_count_;
        std::vector<char *> result_dists_list;
        std::vector<RowID *> row_ids_list;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `doesn`

```
                RecoverableError(
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with colu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `dynamic`

```

    auto dist_func = dynamic_cast<KnnDistance1<ColumnDataType, DistanceDataType> *>(knn_scan_function_data->knn_distance_.get());
    auto merge_heap...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `dynamic_cast`

```

    auto dist_func = dynamic_cast<KnnDistance1<ColumnDataType, DistanceDataType> *>(knn_scan_function_data->knn_distance_.get());
    auto merge_heap...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
            UnrecoverableError(
                fmt::format("KnnScan: Execute(): Invalid embedding data type {}.", EmbeddingT::EmbeddingDataType2Strin...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `EmbeddingDataTypeToString`

```
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with column basic embedding type {}.",
    ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `EmbeddingInfo`

```
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with column basic embedding type {}.",
    ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `EmbeddingT`

```
            UnrecoverableError(
                fmt::format("KnnScan: Execute(): Invalid embedding data type {}.", EmbeddingT::EmbeddingDataType2Strin...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `End`

```
                    }
                    auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();
                    auto row_ids ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `EndWithoutSort`

```
                    }
                    auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();
                    auto row_ids ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Evaluate`

```

        // Evaluate the function expression
        evaluator.Execute(function_expr, expr_state, output_column);
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Execute`

```
        // Evaluate the function expression
        evaluator.Execute(function_expr, expr_state, output_column);

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ExecuteHnswSearch`

```
                    is_rabitq = index_hnsw->encode_type_ == HnswEncodeType::kRabitq;
                    ExecuteHnswSearch<t, ColumnDataType, C, Dista...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ExecuteInternalByColumnDataType`

```
        case EmbeddingDataType::kElemUInt8: {
            return ExecuteInternalByColumnDataType<t, u8>(query_context, knn_scan_operator_state);
     ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ExecuteInternalByColumnDataTypeAndQueryDataType`

```
        case KnnDistanceType::kHamming: {
            return ExecuteInternalByColumnDataTypeAndQueryDataType<t, ColumnDataT, CompareMax, f32>(query_co...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ExecuteInternalByColumnLogicalType`

```
        case LogicalType::kEmbedding: {
            ExecuteInternalByColumnLogicalType<LogicalType::kEmbedding>(query_context, knn_scan_operator_state...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ExpressionEvaluator`

```
        // Create expression evaluator without input data block (for constant expressions)
        ExpressionEvaluator evaluator;
        evaluator.In...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ExpressionState`

```
        // Create expression state for the function
        std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateState(function_expr);...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Extract`

```

        // Extract the embedding result
        if (output_column->Size() > 0) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ef_`

```

// TableInfo *PhysicalKnnScan::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `else`

```
                function_query_embedding_holder_ = embedding_value;
            } else {
                RecoverableError(Status::SyntaxError("Functio...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `embedding`

```
import knn_expr;
import embedding_info;
import logical_type;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `embedding_data`

```
    // apply necessary cast
    const auto src_query_embedding_type = src_knn_expr.embedding_data_type_;
    auto new_query_embedding_type = Embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `embedding_data_type_`

```
    // apply necessary cast
    const auto src_query_embedding_type = src_knn_expr.embedding_data_type_;
    auto new_query_embedding_type = Embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `embedding_dim`

```
    column_elem_type_ = column_elem_type;
    column_embedding_dimension_ = embedding_type_info->Dimension();
    // Check if we need to evaluate a fu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `embedding_info`

```
import knn_expr;
import embedding_info;
import logical_type;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `embedding_num`

```
    const ColumnDataType *query_ptr = knn_query_ptr;
    const auto [data_span, embedding_num] = column_vector.GetMultiVectorRaw(block_offset);
    Di...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `embedding_type_info`

```
    }
    const auto *embedding_type_info = static_cast<const EmbeddingInfo *>(column_data_type.type_info().get());
    const auto column_elem_type = ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `embedding_value`

```
        if (output_column->Size() > 0) {
            Value embedding_value = output_column->GetValueByIndex(0);
            if (embedding_value.type()...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `emplace_back`

```
    // 1. [50, 100), 2 thread
    block_parallel_options_.emplace_back(50, 2);
    // 2. [100, +Inf), 3 threads
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `empty`

```

        if (knn_expression_->using_index_.empty()) {
            LOG_TRACE("Try to find a index to use");
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `encode_type_`

```
                    const auto *index_hnsw = static_cast<const IndexHnsw *>(index_base);
                    is_rabitq = index_hnsw->encode_type_ == H...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `end`

```
            LOG_TRACE(fmt::format("Use index: {}", knn_expression_->using_index_));
            auto iter = std::find(index_names_ptr->begin(), index_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `entry`

```

void PhysicalKnnScan::PlanWithIndex(QueryContext *query_context) { // TODO: return base entry vector
    InitBlockParallelOption();                  ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `err`

```
    const auto query_dist_type = knn_scan_operator_state->knn_scan_function_data_->knn_scan_shared_data_->knn_distance_type_;
    auto knn_distance_er...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `evaluate`

```
    column_embedding_dimension_ = embedding_type_info->Dimension();
    // Check if we need to evaluate a function expression (e.g., FDE) to generate ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `evaluator`

```
import :infinity_type;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `execute_block_scan_job_`

```
    if (u64 block_column_idx =
            knn_scan_function_data->execute_block_scan_job_ ? knn_scan_shared_data->current_block_idx_++ : std::numeric...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `expect`

```
        case EmbeddingDataType::kElemInt8: {
            // expect query embedding to be the same type
            if (src_query_embedding_type != col...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `expr_state`

```
        // Create expression state for the function
        std::shared_ptr<ExpressionState> expr_state = ExpressionState::CreateState(function_expr);...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `expression`

```
import :physical_operator_type;
import :knn_expression;
import :physical_filter_scan_base;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `expression_evaluator`

```
import :infinity_type;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `expression_state`

```
import :expression_evaluator;
import :expression_state;
import :value;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `expressions`

```

        // Create expression evaluator without input data block (for constant expressions)
        ExpressionEvaluator evaluator;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `extracted`

```

// HNSW search function extracted for reuse
template <LogicalType t, typename ColumnDataType, template <typename, typename> typename C, typename Dist...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## F

### `FDE`

```
    column_embedding_dimension_ = embedding_type_info->Dimension();
    // Check if we need to evaluate a function expression (e.g., FDE) to generate ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `FIXME`

```
                }
                // FIXME:
                case KnnDistanceType::kCosine:
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Fill`

```
        }
        // Fill the segment with index
        if (table_index_meta_) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Float16T`

```
        case EmbeddingDataType::kElemFloat16: {
            return ExecuteInternalByColumnDataType<t, Float16T>(query_context, knn_scan_operator_state...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `For`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Function`

```
    if (knn_expr->arguments().size() > 1) {
        // Function expression case - evaluate the function to get query embedding
        auto function_e...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `f32`

```
                case EmbeddingDataType::kElemBFloat16: {
                    // cast to aligned f32
                    new_query_embedding_type = Emb...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `f64`

```
        case EmbeddingDataType::kElemDouble: {
            return ExecuteInternalByColumnDataType<t, f64>(query_context, knn_scan_operator_state);
   ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `fallthrough`

```
        case EmbeddingDataType::kElemBit:
            [[fallthrough]];
        case EmbeddingDataType::kElemUInt8:
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `false`

```
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    bool is_rabitq = false;
    auto merge_heap_hnsw = dy...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `filter`

```
import :knn_expression;
import :physical_filter_scan_base;
import :logger;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `filter_result_`

```
        } else {
            if (auto it = common_query_filter_->filter_result_.find(segment_id); it != common_query_filter_->filter_result_.end()) {
...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `find`

```
        if (knn_expression_->using_index_.empty()) {
            LOG_TRACE("Try to find a index to use");
            for (size_t i = 0; i < index_id_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `finish`

```
        // brute force
        // TODO: now will try to finish all block scan job in the task
        do {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `finished`

```
    if (knn_scan_shared_data->current_index_idx_ >= index_task_n && knn_scan_shared_data->current_block_idx_ >= brute_task_n) {
        LOG_TRACE(fmt:...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `first`

```
            GetAlignedCast(src_knn_expr.query_embedding_.ptr, src_knn_expr.dimension_, src_query_embedding_type, new_query_embedding_type);
        re...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `fixed_dimensional_encoding`

```
import :value;
import :fixed_dimensional_encoding;
import :function_expression;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `float`

```
        case EmbeddingDataType::kElemBFloat16: {
            // expect query embedding to be also float type
            switch (src_query_embedding_t...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `fmt`

```
                RecoverableError(
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with colu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `force`

```
void PhysicalKnnScan::InitBlockParallelOption() {
    // TODO: Set brute force block parallel option
    // 0. [0, 50), 1 thread
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `format`

```
                RecoverableError(
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with colu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `found`

```
                // knn_column_id isn't in this table index
                LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
 ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `free`

```
    }
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, EmbeddingDataType> result = {nullptr,
                        ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `function`

```
import :fixed_dimensional_encoding;
import :function_expression;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `function_expr`

```
import :fixed_dimensional_encoding;
import :function_expression;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `function_expression`

```
import :fixed_dimensional_encoding;
import :function_expression;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `function_query_embedding_holder_`

```
                // Store the embedding data to prevent deallocation
                function_query_embedding_holder_ = embedding_value;
            } ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## G

### `Generate`

```

    // Generate task set: index segment and no index block
    BlockIndex *block_index = base_table_ref_->block_index_.get();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetAlignedCast`

```
        const auto aligned_ptr =
            GetAlignedCast(src_knn_expr.query_embedding_.ptr, src_knn_expr.dimension_, src_query_embedding_type, new_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetChunkIDs1`

```
        auto get_chunks = [&segment_index_meta] {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
            if (!stat...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetColumnID`

```

size_t PhysicalKnnScan::GetColumnID() const {
    auto *knn_expr = knn_expression_.get();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetColumnVector`

```
                status =
                    NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kRead...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetData`

```
                        auto index_handle = index_buffer->Load();
                        const auto *ivf_chunk = static_cast<const IVFIndexInChunk *>...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetDistances`

```
            auto ids = merge_heap_hnsw->GetIDs();
            auto dists = merge_heap_hnsw->GetDistances();
            for (u32 i = 0; i < result_n; ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetDistancesByIdx`

```

        result_dists_list.emplace_back(reinterpret_cast<char *>(merge_heap->GetDistancesByIdx(0)));
        row_ids_list.emplace_back(merge_heap->Get...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetEmbedding`

```
                auto embedding_info = static_cast<const EmbeddingInfo *>(embedding_value.type().type_info().get());
                std::span<char> em...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetHnswIndex`

```
    if (mem_index) {
        std::shared_ptr<HnswIndexInMem> memory_hnsw_index = mem_index->GetHnswIndex();
        if (memory_hnsw_index) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetIDs`

```
            auto result_n = merge_heap_hnsw->GetSize();
            auto ids = merge_heap_hnsw->GetIDs();
            auto dists = merge_heap_hnsw->Ge...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetIDsByIdx`

```
        result_dists_list.emplace_back(reinterpret_cast<char *>(merge_heap->GetDistancesByIdx(0)));
        row_ids_list.emplace_back(merge_heap->GetI...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetIVFIndex`

```
                    if (mem_index) {
                        std::shared_ptr<IVFIndexInMem> memory_ivf_index = mem_index->GetIVFIndex();
             ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetIVFSearchHandler`

```
                    auto ivf_result_handler =
                        GetIVFSearchHandler<t, C, DistanceDataType>(ivf_search_params, use_bitmask, bitm...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetIndexBase`

```
                std::shared_ptr<IndexBase> index_base;
                std::tie(index_base, status) = it->GetIndexBase();
                if (!status....
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetIndexBuffer`

```
                        BufferObj *index_buffer = nullptr;
                        status = chunk_index_meta.GetIndexBuffer(index_buffer);
           ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetIndexIDs`

```
        std::vector<std::string> *index_names_ptr = nullptr;
        auto status = table_meta->GetIndexIDs(index_id_strs_ptr, &index_names_ptr);
     ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetKnnExprForCalculation`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetMemIndex`

```
            }
            std::shared_ptr<MemIndex> mem_index = segment_index_meta->GetMemIndex();
            return std::make_tuple(chunk_ids_ptr, m...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetMultiVectorRaw`

```
    const ColumnDataType *query_ptr = knn_query_ptr;
    const auto [data_span, embedding_num] = column_vector.GetMultiVectorRaw(block_offset);
    Di...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetNewTxn`

```
    size_t brute_task_n = knn_scan_shared_data->block_metas_->size();
    auto *new_txn = query_context->GetNewTxn();
    auto begin_ts = new_txn->Beg...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetRowCnt1`

```
            SegmentID segment_id = block_meta->segment_meta().segment_id();
            auto [row_count, status] = block_meta->GetRowCnt1();
         ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_index_meta_->GetSegmentIndexIDs1(...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetSegmentOffset`

```
                case IndexType::kIVF: {
                    const SegmentOffset max_segment_offset = block_index->GetSegmentOffset(segment_id);
      ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetSize`

```
        } else {
            auto result_n = merge_heap_hnsw->GetSize();
            auto ids = merge_heap_hnsw->GetIDs();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetUniqueIDs`

```
            merge_heap_hnsw->EndWithoutSort();
            std::vector<RowID> unique_row_ids = merge_heap_hnsw->GetUniqueIDs();
            for (size_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `GetValueByIndex`

```
        if (output_column->Size() > 0) {
            Value embedding_value = output_column->GetValueByIndex(0);
            if (embedding_value.type()...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `generate`

```
    column_embedding_dimension_ = embedding_type_info->Dimension();
    // Check if we need to evaluate a function expression (e.g., FDE) to generate ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `get`

```
void PhysicalKnnScan::Init(QueryContext *query_context) {
    auto *knn_expr = knn_expression_.get();
    const auto *column_expr = static_cast<const ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `get_chunks`

```

        auto get_chunks = [&segment_index_meta] {
            auto [chunk_ids_ptr, status] = segment_index_meta->GetChunkIDs1();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `get_column_def`

```
                status =
                    NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), row_count, ColumnVectorMode::kRead...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## H

### `HNSW`

```

    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    bool is_rabitq = false;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `HnswEncodeType`

```
                    const auto *index_hnsw = static_cast<const IndexHnsw *>(index_base);
                    is_rabitq = index_hnsw->encode_type_ == H...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `HnswHandlerPtr`

```

    auto hnsw_search = [&](const HnswHandlerPtr hnsw_handler, bool with_lock) {
        KnnSearchOption search_option;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `HnswIndexInMem`

```
    if (mem_index) {
        std::shared_ptr<HnswIndexInMem> memory_hnsw_index = mem_index->GetHnswIndex();
        if (memory_hnsw_index) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `has_some_result`

```

        bool has_some_result = false;
        Bitmask bitmask;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `have`

```
               new_query_embedding_type != EmbeddingDataType::kElemInvalid) {
        // have new query ptr
        const auto new_query_embedding_ptr...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `hnsw_alg`

```
import :physical_match_tensor_scan;
import :hnsw_alg;
import :ivf_index_data_in_mem;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `hnsw_handler`

```
import :status;
import :hnsw_handler;
import :physical_match_tensor_scan;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `hnsw_search`

```

    auto hnsw_search = [&](const HnswHandlerPtr hnsw_handler, bool with_lock) {
        KnnSearchOption search_option;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## I

### `IDs`

```

std::vector<size_t> &PhysicalKnnScan::ColumnIDs() const { return base_table_ref_->column_ids_; }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IVFIndexInChunk`

```
                        auto index_handle = index_buffer->Load();
                        const auto *ivf_chunk = static_cast<const IVFIndexInChunk *>...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IVFIndexInMem`

```
                    if (mem_index) {
                        std::shared_ptr<IVFIndexInMem> memory_ivf_index = mem_index->GetIVFIndex();
             ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IVF_Search_Params`

```
                    const SegmentOffset max_segment_offset = block_index->GetSegmentOffset(segment_id);
                    const auto ivf_search_para...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IndexBase`

```

                std::shared_ptr<IndexBase> index_base;
                std::tie(index_base, status) = it->GetIndexBase();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IndexHnsw`

```
                case IndexType::kHnsw: {
                    const auto *index_hnsw = static_cast<const IndexHnsw *>(index_base);
                    ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IndexNotExist`

```
            if (iter == index_names_ptr->end()) {
                RecoverableError(Status::IndexNotExist(knn_expression_->using_index_));
            ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IndexType`

```
                // check index type
                if (auto index_type = index_base->index_type_; index_type != IndexType::kIVF and index_type != Ind...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Inf`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Init`

```

void PhysicalKnnScan::Init(QueryContext *query_context) {
    auto *knn_expr = knn_expression_.get();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `InitBlockParallelOption`

```

void PhysicalKnnScan::InitBlockParallelOption() {
    // TODO: Set brute force block parallel option
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `InitialValue`

```
    for (size_t i = 0; i < query_count; i++) {
        auto query_dist = Compare::InitialValue();
        const ColumnDataType *target_ptr = reinterpr...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Initialize`

```
        std::shared_ptr<ColumnVector> output_column = ColumnVector::Make(std::make_shared<DataType>(function_expr->Type()));
        output_column->In...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Invalid`

```
    const auto src_query_embedding_type = src_knn_expr.embedding_data_type_;
    auto new_query_embedding_type = EmbeddingDataType::kElemInvalid;
    ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `InvalidIndexType`

```
            if (auto index_type = index_base->index_type_; index_type != IndexType::kIVF and index_type != IndexType::kHnsw) {
                Recover...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IsAllTrue`

```
                has_some_result = true;
                use_bitmask = !bitmask.IsAllTrue();
            }
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IsAnyOf`

```
void PhysicalKnnScan::ExecuteInternalByColumnDataType(QueryContext *query_context, KnnScanOperatorState *knn_scan_operator_state) {
    static_assert(...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `IsTrue`

```
        for (BlockOffset row_id = 0; row_id < row_count; ++row_id) {
            if (bitmask.IsTrue(row_id)) {
                SegmentOffset segment_o...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `i64`

```
        merge_heap->End();
        i64 result_n = merge_heap->GetSize();

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ids`

```

std::vector<size_t> &PhysicalKnnScan::ColumnIDs() const { return base_table_ref_->column_ids_; }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ignore_index_`

```

    if (knn_expression_->ignore_index_) {
        LOG_TRACE("Not use index"); // No index need to check
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `implemented`

```
    auto knn_distance_error = [query_dist_type] {
        RecoverableError(Status::NotSupport(fmt::format("Not implemented KNN distance: {}", KnnExpre...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `import`

```

import :physical_knn_scan;
import :operator_state;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index`

```
import :logger;
import :block_index;
import :knn_scan_data;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_base`

```

                std::shared_ptr<IndexBase> index_base;
                std::tie(index_base, status) = it->GetIndexBase();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_base_ptr`

```
            const IndexBase *index_base;
            std::shared_ptr<IndexBase> index_base_ptr;
            std::tie(index_base_ptr, status) = segment...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_buffer`

```
                        ChunkIndexMeta chunk_index_meta(chunk_id, *segment_index_meta);
                        BufferObj *index_buffer = nullptr;
   ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_entries_size_`

```
size_t PhysicalKnnScan::TaskletCount() {
    u32 tasklet_count = BlockScanTaskCount() + index_entries_size_;
    if (tasklet_count <= 0) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_entry_map`

```

    std::set<SegmentID> index_entry_map;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_handle`

```
                        }
                        auto index_handle = index_buffer->Load();
                        const auto *ivf_chunk = static_cas...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_hnsw`

```
import :data_block;
import :index_hnsw;
import :status;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_id_strs_ptr`

```
    } else {
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_idx`

```
        } while (block_column_idx < brute_task_n);
    } else if (u64 index_idx = knn_scan_shared_data->current_index_idx_++; index_idx < index_task_n...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_names_ptr`

```
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
        auto status = tabl...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_task_n`

```

    size_t index_task_n = knn_scan_shared_data->segment_index_metas_->size();
    size_t brute_task_n = knn_scan_shared_data->block_metas_->size();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_type`

```
                // check index type
                if (auto index_type = index_base->index_type_; index_type != IndexType::kIVF and index_type != Ind...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `index_type_`

```
                // check index type
                if (auto index_type = index_base->index_type_; index_type != IndexType::kIVF and index_type != Ind...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_knn_scan.impl;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_knn_scan.impl;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `infinity_exception`

```
import :knn_filter;
import :infinity_exception;
import :column_expression;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `infinity_type`

```
import :mlas_matrix_multiply;
import :infinity_type;
import :expression_evaluator;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `input`

```

        // Create expression evaluator without input data block (for constant expressions)
        ExpressionEvaluator evaluator;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `insert`

```
            }
            index_entry_map.insert(segment_ids_ptr->begin(), segment_ids_ptr->end());
        }
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `instead`

```
        }
        // Create a copy of the chunk IDs instead of transferring ownership of the original pointer
        return {std::make_unique<std::ve...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `invalid`

```
            if (auto index_type = index_base->index_type_; index_type != IndexType::kIVF and index_type != IndexType::kHnsw) {
                Recover...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `is_rabitq`

```
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    bool is_rabitq = false;
    auto merge_heap_hnsw = dy...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `is_same_v`

```
    // knn expr output data type is always f32
    static_assert(std::is_same_v<DistanceDataType, f32>);

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `isn`

```
                if (index_base->column_name() != knn_column_name) {
                    // knn_column_id isn't in this table index
                   ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `iter`

```
            LOG_TRACE(fmt::format("Use index: {}", knn_expression_->using_index_));
            auto iter = std::find(index_names_ptr->begin(), index_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ivf_chunk`

```
                        auto index_handle = index_buffer->Load();
                        const auto *ivf_chunk = static_cast<const IVFIndexInChunk *>...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ivf_index_data`

```
import :hnsw_alg;
import :ivf_index_data_in_mem;
import :ivf_index_data;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ivf_index_data_in_mem`

```
import :hnsw_alg;
import :ivf_index_data_in_mem;
import :ivf_index_data;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ivf_index_search`

```
import :ivf_index_data;
import :ivf_index_search;
import :new_txn;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ivf_result_handler`

```
                    const auto ivf_search_params = IVF_Search_Params::Make(knn_scan_function_data);
                    auto ivf_result_handler =
    ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ivf_search_params`

```
                    const SegmentOffset max_segment_offset = block_index->GetSegmentOffset(segment_id);
                    const auto ivf_search_para...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## J

### `job`

```
    size_t brute_task_n = 1;
    for (const auto &[block_n, job_n] : block_parallel_options_) {
        if (block_cnt < block_n) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `job_n`

```
    size_t brute_task_n = 1;
    for (const auto &[block_n, job_n] : block_parallel_options_) {
        if (block_cnt < block_n) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `KNN`

```
    auto knn_distance_error = [query_dist_type] {
        RecoverableError(Status::NotSupport(fmt::format("Not implemented KNN distance: {}", KnnExpre...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `KnnDistance1`

```
void MultiVectorSearchOneLine(MergeKnn<ColumnDataType, C, DistanceDataType> *merge_heap,
                              KnnDistance1<ColumnDataType, Di...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `KnnDistanceType`

```
    auto knn_distance_error = [query_dist_type] {
        RecoverableError(Status::NotSupport(fmt::format("Not implemented KNN distance: {}", KnnExpre...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `KnnDistanceType2Str`

```
    auto knn_distance_error = [query_dist_type] {
        RecoverableError(Status::NotSupport(fmt::format("Not implemented KNN distance: {}", KnnExpre...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `KnnExpression`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `KnnScan`

```

PhysicalKnnScan::PhysicalKnnScan(u64 id,
                                 std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `KnnScanOperatorState`

```
bool PhysicalKnnScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *knn_scan_operator_state = static_cast<KnnScanOpe...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `KnnSearchOption`

```
    auto hnsw_search = [&](const HnswHandlerPtr hnsw_handler, bool with_lock) {
        KnnSearchOption search_option;
        search_option.column_lo...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn`

```

module infinity_core:physical_knn_scan.impl;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_column_id`

```

    size_t knn_column_id = GetColumnID();
    auto &knn_column_name = base_table_ref_->table_info_->column_defs_[knn_column_id]->name();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_column_name`

```
    size_t knn_column_id = GetColumnID();
    auto &knn_column_name = base_table_ref_->table_info_->column_defs_[knn_column_id]->name();

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_distance_`

```
    const auto query_elem_type = knn_scan_operator_state->knn_scan_function_data_->knn_scan_shared_data_->query_elem_type_;
    const auto query_dist_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_distance_error`

```
    const auto query_dist_type = knn_scan_operator_state->knn_scan_function_data_->knn_scan_shared_data_->knn_distance_type_;
    auto knn_distance_er...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_distance_type_`

```
    const auto query_elem_type = knn_scan_operator_state->knn_scan_function_data_->knn_scan_shared_data_->query_elem_type_;
    const auto query_dist_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_expr`

```
import :physical_operator_type;
import :knn_expression;
import :physical_filter_scan_base;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_expression`

```
import :physical_operator_type;
import :knn_expression;
import :physical_filter_scan_base;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_expression_`

```
    : PhysicalFilterScanBase(id, PhysicalOperatorType::kKnnScan, nullptr, nullptr, knn_table_index, base_table_ref, common_query_filter, load_metas),
...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_filter`

```
import :knn_scan_data;
import :knn_filter;
import :infinity_exception;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_query_ptr`

```
                              KnnDistance1<ColumnDataType, DistanceDataType> *dist_func,
                              const ColumnDataType *knn_query...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_result_handler`

```
import :merge_knn;
import :knn_result_handler;
import :buffer_obj;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_scan_data`

```
import :block_index;
import :knn_scan_data;
import :knn_filter;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_scan_function_data`

```
    static_assert(IsAnyOf<ColumnDataT, u8, i8, f32, f64, Float16T, BFloat16T>, "Unexpected ColumnDataT type.");
    const auto query_elem_type = knn_s...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_scan_function_data_`

```
    static_assert(IsAnyOf<ColumnDataT, u8, i8, f32, f64, Float16T, BFloat16T>, "Unexpected ColumnDataT type.");
    const auto query_elem_type = knn_s...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_scan_operator_state`

```
bool PhysicalKnnScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *knn_scan_operator_state = static_cast<KnnScanOpe...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_scan_shared_data`

```
    static_assert(IsAnyOf<ColumnDataT, u8, i8, f32, f64, Float16T, BFloat16T>, "Unexpected ColumnDataT type.");
    const auto query_elem_type = knn_s...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_scan_shared_data_`

```
    static_assert(IsAnyOf<ColumnDataT, u8, i8, f32, f64, Float16T, BFloat16T>, "Unexpected ColumnDataT type.");
    const auto query_elem_type = knn_s...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `knn_table_index`

```
                                 std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                                 u64 knn_table_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `LOG_ERROR`

```
                // knn_column_id isn't in this table index
                LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
 ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `LOG_TRACE`

```
    if (knn_expression_->ignore_index_) {
        LOG_TRACE("Not use index"); // No index need to check
    } else {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Load`

```
                                 u64 knn_table_index,
                                 std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : Physic...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `LoadMeta`

```
                                 u64 knn_table_index,
                                 std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : Physic...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `LogicalType`

```
    switch (column_data_type.type()) {
        case LogicalType::kEmbedding:
            [[fallthrough]];
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `LogicalType2Str`

```
        default: {
            UnrecoverableError(fmt::format("KnnScan: Execute(): Invalid column logical type {}.", LogicalType2Str(column_logical_ty...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `l_ptr`

```
            std::unique_ptr<DistanceDataType[]> d_ptr = nullptr;
            std::unique_ptr<SegmentOffset[]> l_ptr = nullptr;
            if (use_bit...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `larger`

```

    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    bool is_rabitq = false;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `load_metas`

```
                                 u64 knn_table_index,
                                 std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : Physic...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `logger`

```
import :physical_filter_scan_base;
import :logger;
import :block_index;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `logical`

```
import embedding_info;
import logical_type;
import internal_types;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;
import internal_types;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## M

### `Make`

```
        // Create output column vector for function result
        std::shared_ptr<ColumnVector> output_column = ColumnVector::Make(std::make_shared<D...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `MemIndex`

```
            }
            std::shared_ptr<MemIndex> mem_index = segment_index_meta->GetMemIndex();
            return std::make_tuple(chunk_ids_ptr, m...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `MergeKnn`

```
template <typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
void MultiVectorSearchOneLine(MergeKnn<ColumnD...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `MultiVectorSearchOneLine`

```
template <typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
void MultiVectorSearchOneLine(MergeKnn<ColumnD...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `make_shared`

```
        // Create output column vector for function result
        std::shared_ptr<ColumnVector> output_column = ColumnVector::Make(std::make_shared<D...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `make_tuple`

```
            std::shared_ptr<MemIndex> mem_index = segment_index_meta->GetMemIndex();
            return std::make_tuple(chunk_ids_ptr, mem_index);
   ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `make_unique`

```

    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndex...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
                    auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();
                    auto row_ids = std::make_unique_for...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `match`

```
import :hnsw_handler;
import :physical_match_tensor_scan;
import :hnsw_alg;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `max`

```

    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    bool is_rabitq = false;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `max_segment_offset`

```
                case IndexType::kIVF: {
                    const SegmentOffset max_segment_offset = block_index->GetSegmentOffset(segment_id);
      ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `maxsim`

```

    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    bool is_rabitq = false;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `mem_index`

```
import :column_meta;
import :mem_index;
import :mlas_matrix_multiply;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `memory_hnsw_index`

```
    if (mem_index) {
        std::shared_ptr<HnswIndexInMem> memory_hnsw_index = mem_index->GetHnswIndex();
        if (memory_hnsw_index) {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `memory_ivf_index`

```
                    if (mem_index) {
                        std::shared_ptr<IVFIndexInMem> memory_ivf_index = mem_index->GetIVFIndex();
             ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `merge_heap`

```
template <typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
void MultiVectorSearchOneLine(MergeKnn<ColumnD...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `merge_heap_hnsw`

```
    bool is_rabitq = false;
    auto merge_heap_hnsw = dynamic_cast<MergeKnn<ColumnDataType, C, DistanceDataType> *>(knn_scan_function_data->merge_knn...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `merge_knn`

```
import :buffer_manager;
import :merge_knn;
import :knn_result_handler;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `merge_knn_base_`

```
    auto dist_func = dynamic_cast<KnnDistance1<ColumnDataType, DistanceDataType> *>(knn_scan_function_data->knn_distance_.get());
    auto merge_heap ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `merge_knn_base_hnsw_`

```
    bool is_rabitq = false;
    auto merge_heap_hnsw = dynamic_cast<MergeKnn<ColumnDataType, C, DistanceDataType> *>(knn_scan_function_data->merge_knn...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `mismatch`

```
            } else if (result_n != static_cast<i64>(result_n1)) {
                UnrecoverableError("KnnScan: result_n mismatch");
            }
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `mlas_matrix_multiply`

```
import :mem_index;
import :mlas_matrix_multiply;
import :infinity_type;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_knn_scan.impl;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `move`

```
    : PhysicalFilterScanBase(id, PhysicalOperatorType::kKnnScan, nullptr, nullptr, knn_table_index, base_table_ref, common_query_filter, load_metas),
...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `multivector`

```

    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    bool is_rabitq = false;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `must`

```
            } else {
                RecoverableError(Status::SyntaxError("Function must return embedding type"));
            }
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## N

### `NewCatalog`

```
            if (this->CalculateFilterBitmask(segment_id, block_id, row_count, bitmask)) {
                status = NewCatalog::SetBlockDeleteBitmask(*...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Not`

```
                RecoverableError(
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with colu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `NotSupport`

```
                RecoverableError(
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with colu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `necessary`

```
    // check column basic embedding data type and query embedding data type
    // apply necessary cast
    const auto src_query_embedding_type = src_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `need`

```
            // use the old query embedding
            // no need for alignment
            break;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `new`

```
import :ivf_index_search;
import :new_txn;
import :table_index_meta;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `new_dist`

```
        for (u32 j = 0; j < embedding_num; ++j) {
            const auto new_dist = dist_func->dist_func_(query_ptr, target_ptr, embedding_dim);
     ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `new_query_embedding_ptr`

```
        }
    } else if (auto [new_query_embedding_ptr, new_query_embedding_type] = GetKnnExprForCalculation(*knn_expr, column_elem_type);
           ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `new_query_embedding_ptr_`

```
        // have new query ptr
        const auto new_query_embedding_ptr_ = new_query_embedding_ptr.release();
        real_knn_query_embedding_holder...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `new_query_embedding_type`

```
    const auto src_query_embedding_type = src_knn_expr.embedding_data_type_;
    auto new_query_embedding_type = EmbeddingDataType::kElemInvalid;
    ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `new_segment_block_index_`

```
    BlockIndex *block_index = base_table_ref_->block_index_.get();
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_in...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `new_txn`

```
import :ivf_index_search;
import :new_txn;
import :table_index_meta;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `next`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `non`

```
                if (auto index_type = index_base->index_type_; index_type != IndexType::kIVF and index_type != IndexType::kHnsw) {
                   ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `now`

```
        // brute force
        // TODO: now will try to finish all block scan job in the task
        do {
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `nullptr`

```
    }
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, EmbeddingDataType> result = {nullptr,
                        ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `numeric_limits`

```
    if (u64 block_column_idx =
            knn_scan_function_data->execute_block_scan_job_ ? knn_scan_shared_data->current_block_idx_++ : std::numeric...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalKnnScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *knn_scan_operator_state = static_cast<KnnScanOp...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `offset_ptr`

```
                    }
                    auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();
                    auto row_ids ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `old`

```
            }
            // use the old query embedding
            // no need for alignment
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `operator_state`

```
import :physical_knn_scan;
import :operator_state;
import :physical_operator_type;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `opt_param`

```
        search_option.column_logical_type_ = t;
        for (const auto &opt_param : knn_scan_shared_data->opt_params_) {
            if (opt_param.pa...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `opt_params_`

```
        search_option.column_logical_type_ = t;
        for (const auto &opt_param : knn_scan_shared_data->opt_params_) {
            if (opt_param.pa...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `option`

```
void PhysicalKnnScan::InitBlockParallelOption() {
    // TODO: Set brute force block parallel option
    // 0. [0, 50), 1 thread
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `original`

```
        }
        // Create a copy of the chunk IDs instead of transferring ownership of the original pointer
        return {std::make_unique<std::ve...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `output`

```
                                 const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                                 std::shared_ptr<std::...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `output_column`

```
        // Create output column vector for function result
        std::shared_ptr<ColumnVector> output_column = ColumnVector::Make(std::make_shared<D...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `output_names`

```
                                 const std::shared_ptr<CommonQueryFilter> &common_query_filter,
                                 std::shared_ptr<std::...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `output_names_`

```
    : PhysicalFilterScanBase(id, PhysicalOperatorType::kKnnScan, nullptr, nullptr, knn_table_index, base_table_ref, common_query_filter, load_metas),
...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `output_types`

```
                                 std::shared_ptr<std::vector<std::string>> output_names,
                                 std::shared_ptr<std::vector<...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `output_types_`

```
    : PhysicalFilterScanBase(id, PhysicalOperatorType::kKnnScan, nullptr, nullptr, knn_table_index, base_table_ref, common_query_filter, load_metas),
...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ownership`

```
        }
        // Create a copy of the chunk IDs instead of transferring ownership of the original pointer
        return {std::make_unique<std::ve...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## P

### `PhysicalFilterScanBase`

```
                                 std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalFilterScanBase(id, PhysicalOperatorType::kKnnScan, n...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `PhysicalKnnScan`

```

PhysicalKnnScan::PhysicalKnnScan(u64 id,
                                 std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
                                 std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalFilterScanBase(id, PhysicalOperatorType::kKnnScan, n...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `PlanWithIndex`

```

void PhysicalKnnScan::PlanWithIndex(QueryContext *query_context) { // TODO: return base entry vector
    InitBlockParallelOption();                  ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `pair`

```
    }
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, EmbeddingDataType> result = {nullptr,
                        ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `parallel`

```
void PhysicalKnnScan::InitBlockParallelOption() {
    // TODO: Set brute force block parallel option
    // 0. [0, 50), 1 thread
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `param_name_`

```
        for (const auto &opt_param : knn_scan_shared_data->opt_params_) {
            if (opt_param.param_name_ == "ef") {
                u64 ef = st...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `param_value_`

```
            if (opt_param.param_name_ == "ef") {
                u64 ef = std::stoull(opt_param.param_value_);
                search_option.ef_ = ef;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `physical`

```

module infinity_core:physical_knn_scan.impl;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `physical_filter_scan_base`

```
import :knn_expression;
import :physical_filter_scan_base;
import :logger;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `physical_knn_scan`

```

module infinity_core:physical_knn_scan.impl;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `physical_match_tensor_scan`

```
import :hnsw_handler;
import :physical_match_tensor_scan;
import :hnsw_alg;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `physical_operator_type`

```
import :operator_state;
import :physical_operator_type;
import :knn_expression;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## Q

### `Query`

```
                RecoverableError(
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with colu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `QueryContext`

```

void PhysicalKnnScan::Init(QueryContext *query_context) {
    auto *knn_expr = knn_expression_.get();
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            if (src_query_embedding_type != column_embedding_type) {
                RecoverableError(
                    Status::NotSupport(fmt::for...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `RowID`

```
                    auto [result_n, d_ptr, offset_ptr] = ivf_result_handler->EndWithoutSort();
                    auto row_ids = std::make_unique_for...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## S

### `Search`

```
template <typename ColumnDataType, template <typename, typename> typename C, typename DistanceDataType>
void MultiVectorSearchOneLine(MergeKnn<ColumnD...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SearchIndex`

```
                    std::tie(result_n1, d_ptr, l_ptr) =
                        hnsw_handler->SearchIndex<DistanceDataType, SegmentOffset, BitmaskFilt...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SegmentEntry`

```
        if (auto iter = segment_index_hashmap.find(segment_id); iter == segment_index_hashmap.end()) {
            UnrecoverableError(fmt::format("Can...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SegmentID`

```

    std::set<SegmentID> index_entry_map;

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndexM...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SegmentMeta`

```
                TableMeta *table_meta = base_table_ref_->block_index_->table_meta_.get();
                SegmentMeta segment_meta(segment_id, *table_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SegmentOffset`

```
                              SegmentID segment_id,
                              SegmentOffset segment_offset,
                              BlockOff...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Set`

```
void PhysicalKnnScan::InitBlockParallelOption() {
    // TODO: Set brute force block parallel option
    // 0. [0, 50), 1 thread
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SetBlockDeleteBitmask`

```
            if (this->CalculateFilterBitmask(segment_id, block_id, row_count, bitmask)) {
                status = NewCatalog::SetBlockDeleteBitmask(*...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SetComplete`

```
        this->SetOutput(result_dists_list, row_ids_list, sizeof(DistanceDataType), result_n, query_context, knn_scan_operator_state);
        knn_scan...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SetOutput`

```

        this->SetOutput(result_dists_list, row_ids_list, sizeof(DistanceDataType), result_n, query_context, knn_scan_operator_state);
        knn_sca...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Size`

```
        // Extract the embedding result
        if (output_column->Size() > 0) {
            Value embedding_value = output_column->GetValueByIndex(0)...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Skipping`

```
                if (auto index_type = index_base->index_type_; index_type != IndexType::kIVF and index_type != IndexType::kHnsw) {
                   ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Status`

```
                RecoverableError(
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with colu...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Store`

```
                real_knn_query_elem_type_ = embedding_info->Type();
                real_query_embedding_dimension_ = embedding_info->Dimension(); // ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `SyntaxError`

```
            } else {
                RecoverableError(Status::SyntaxError("Function must return embedding type"));
            }
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## T

### `TODO`

```
        case EmbeddingDataType::kElemInt64: {
            // TODO: not supported yet
            RecoverableError(Status::NotSupport(fmt::format("Cann...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `TableAlias`

```

std::string PhysicalKnnScan::TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `TableInfo`

```

// TableInfo *PhysicalKnnScan::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `TableMeta`

```

    TableMeta *table_meta = base_table_ref_->block_index_->table_meta_.get();

```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `TaskletCount`

```

size_t PhysicalKnnScan::TaskletCount() {
    u32 tasklet_count = BlockScanTaskCount() + index_entries_size_;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `The`

```
        // Function expression case - evaluate the function to get query embedding
        auto function_expr = knn_expr->arguments()[1]; // The FDE f...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `ToString`

```
                    Status::NotSupport(fmt::format("Query embedding with data type: {} which doesn't match with column basic embedding type {}.",
    ...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Try`

```
        if (knn_expression_->using_index_.empty()) {
            LOG_TRACE("Try to find a index to use");
            for (size_t i = 0; i < index_id_...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `TryFinishBuild`

```

    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Type`

```

auto GetKnnExprForCalculation(const KnnExpression &src_knn_expr, const EmbeddingDataType column_embedding_type) {
    // check column basic embedding...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## U

### `Unexpected`

```
void PhysicalKnnScan::ExecuteInternalByColumnDataType(QueryContext *query_context, KnnScanOperatorState *knn_scan_operator_state) {
    static_assert(...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case EmbeddingDataType::kElemInvalid: {
            UnrecoverableError("Invalid embedding data type");
            break;
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Use`

```
        real_knn_query_elem_type_ = new_query_embedding_type;
        real_query_embedding_dimension_ = knn_expr->dimension_; // Use KnnExpression dim...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## V

### `Value`

```
        if (output_column->Size() > 0) {
            Value embedding_value = output_column->GetValueByIndex(0);
            if (embedding_value.type()...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_knn_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
