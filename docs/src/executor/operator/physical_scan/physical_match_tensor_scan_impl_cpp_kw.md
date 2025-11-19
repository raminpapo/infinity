# Keywords Index: physical_match_tensor_scan_impl.cpp

**Source:** `src/executor/operator/physical_scan/physical_match_tensor_scan_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `AVX512`

```

// For AVX512
inline auto GetAVX512AlignedMemory(const size_t bytes) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `AddResult`

```
                                 for (u32 i = 0; i < result_num; ++i) {
                                     function_data.result_handler_->AddResult(...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `AddTypeList`

```
        case EmbeddingDataType::kElemBit: {
            return ElemTypeDispatch<ExecuteT, AddTypeList<Typelist, TypeList<bool>>>(parameter_pack, extra...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `AlignedMatchTensorExprHolderT`

```

using AlignedMatchTensorExprHolderT =
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, std::unique_ptr<MatchTensorEx...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `AlwaysTrue`

```
        Bitmask segment_bitmask;
        if (common_query_filter_->AlwaysTrue()) {
            has_some_result = true;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Args`

```

template <template <typename...> typename ExecuteT, typename Typelist, typename Params, typename... Args>
void ElemTypeDispatch(Params &parameter_pac...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `abort`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `accept`

```
        case EmbeddingDataType::kElemBit: {
            // accept all query embedding types
            switch (src_query_embedding_type) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `after`

```
                LOG_TRACE(
                    fmt::format("MatchTensorScan: index {}/{} not skipped after common_query_filter", task_job_index, segme...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `aligned`

```
    if (auto [new_search_ptr, new_search_expr] = GetMatchTensorExprForCalculation(*src_match_tensor_expr_, embedding_info->Type()); new_search_ptr) {
...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `aligned_alloc`

```
    const auto alloc_bytes = ((bytes + 63u) & (~static_cast<size_t>(63))) + 128u; // need to be multiple of 64, with extra 128 bytes
    auto ptr = st...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `aligned_ptr`

```
    if (new_query_embedding_type != EmbeddingDataType::kElemInvalid) {
        const auto aligned_ptr = GetAlignedCast(src_match_tensor_expr.query_emb...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `alignment`

```
                    // use the old query embedding
                    // no need for alignment
                    // TODO: hamming distance?
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `alignof`

```
        if (unit_embedding_bytes % 4 == 0) {
            if (reinterpret_cast<uintptr_t>(raw_query_tensor_ptr) % alignof(u32) == 0 &&
                ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `all`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalMatchTensorScan::PlanBlockEntries(i64 parallel_count) const {
    UnrecoverableError...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `alloc_bytes`

```
inline auto GetAVX512AlignedMemory(const size_t bytes) {
    const auto alloc_bytes = ((bytes + 63u) & (~static_cast<size_t>(63))) + 128u; // need to ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `allocated`

```
            }
            // memory allocated by new char[] should be aligned to any basic type
            LOG_ERROR("MaxSimOp<bool, bool> Score: inp...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `also`

```
        case EmbeddingDataType::kElemBFloat16: {
            // expect query embedding to be also float type
            switch (src_query_embedding_t...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `always`

```

                                         // output score will always be float type
                                         CalculateScoreOnColumnVec...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `any`

```

// TODO: how many threads for brute force scan?
size_t PhysicalMatchTensorScan::TaskletCount() {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `apply`

```
    // check column basic embedding data type and query embedding data type
    // apply necessary cast
    if (auto [new_search_ptr, new_search_expr]...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `arguments`

```
        result.first.reset(aligned_ptr);
        result.second = std::make_unique<MatchTensorExpression>(src_match_tensor_expr.arguments(),
          ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `array`

```
    if (const auto l_type = column_type_ptr->type(); l_type != LogicalType::kTensor and l_type != LogicalType::kTensorArray) {
        UnrecoverableEr...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `auto`

```
    result_names->reserve(base_table_ref_->column_names_->size() + 2);
    for (auto &name : *base_table_ref_->column_names_) {
        result_names->...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BFloat16T`

```
template <typename TensorElemT>
    requires(IsAnyOf<TensorElemT, f64, Float16T, BFloat16T>)
struct MaxSimOp<TensorElemT, float> {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BaseTableRef`

```
                                                 const u64 table_index,
                                                 std::shared_ptr<BaseTableRef>...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BeginTS`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    const TxnTimeStamp begin_ts = new_txn->BeginTS();
    const TxnTimeStamp commit_ts = new_txn->Co...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Bitmask`

```
                                  u32 row_count,
                                  const Bitmask &bitmask,
                                  const Mat...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BlockID`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalMatchTensorScan::PlanBlockEntries(i64 parallel_count) const {
    UnrecoverableError...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BlockIndex`

```
    // Generate task set: index segment and no index block
    BlockIndex *block_index = base_table_ref_->block_index_.get();
    for (const auto &[se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BlockMeta`

```

    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndex...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BlockOffset`

```
                                 BlockID block_id = start_offset / DEFAULT_BLOCK_CAPACITY;
                                 BlockOffset block_offset =...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BufferHandle`

```
                }
                BufferHandle index_handle = index_buffer->Load();
                const auto *emvb_index = static_cast<const EMVBInd...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BufferManager`

```
    std::vector<MatchTensorRerankDoc> &rerank_docs_;
    BufferManager *buffer_mgr_;
    const DataType *column_data_type_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `BufferObj`

```
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
                BufferObj *index_buffer = nullptr;
                Stat...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `base_expression`

```
import :expression_state;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `base_table_ref`

```
import :infinity_exception;
import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `base_table_ref_`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    result_names->reserve(base_table_ref_->...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `basic`

```
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_info.get());
    if (embedding_info->Dimension() != src_match_tensor_expr_->t...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `basic_embedding_dimension`

```
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_info.get());
    if (embedding_info->Dimension() != src_match_tensor_expr_->t...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `begin`

```
            LOG_TRACE(fmt::format("Use index: {}", src_match_tensor_expr_->index_name_));
            auto iter = std::find(index_names_ptr->begin(), ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `begin_ts`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    const TxnTimeStamp begin_ts = new_txn->BeginTS();
    const TxnTimeStamp commit_ts = new_txn->Co...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `bf16`

```
// TensorElemT: i8, QueryElemT: i8 (unaligned).
// TensorElemT: f32, f64, f16, bf16, QueryElemT: f32 (aligned).
template <typename TensorElemT, typena...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `bfloat16`

```
// i64 -> i64
// f32, f64, float16, bfloat16 -> f32
void *GetAlignedCast(char *src_embedding_ptr, u32 dimension, EmbeddingDataType src_embedding_data_...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `binding`

```
void PhysicalMatchTensorScan::CheckColumn() {
    search_column_id_ = src_match_tensor_expr_->column_expr_->binding().column_idx;
    const ColumnDef ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `bit`

```
import :filter_value_type_classification;
import :roaring_bitmap;
import :emvb_index_in_mem;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `bitmask`

```
                                  u32 row_count,
                                  const Bitmask &bitmask,
                                  const Mat...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `bitmask_`

```
    const u32 row_count_;
    const Bitmask &bitmask_;
    const MatchTensorExpression &match_tensor_expr_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_bitmask`

```
                                     const u32 row_to_read = std::min<u32>(row_leftover, DEFAULT_BLOCK_CAPACITY - block_offset);
                     ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_id`

```
import :knn_filter;
import :global_block_id;
import :block_index;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_id_`

```
    const SegmentID segment_id_;
    const BlockID block_id_;
    const u32 start_block_offset_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_index`

```
import :global_block_id;
import :block_index;
import :buffer_manager;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_index_`

```

    TableMeta *table_meta = base_table_ref_->block_index_->table_meta_.get();

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_map`

```
        } else {
            const auto &block_map = segment_info.block_map();
            for (const auto &block_meta : block_map) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :table_meta;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_metas_`

```

    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndex...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_offset`

```
                                 BlockID block_id = start_offset / DEFAULT_BLOCK_CAPACITY;
                                 BlockOffset block_offset =...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `block_row_cnt`

```
        ColumnMeta column_meta(column_id, *block_meta);
        auto [block_row_cnt, status] = block_meta->GetRowCnt1();
        if (!status.ok()) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `bool`

```

bool PhysicalMatchTensorScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_tensor_scan_operator_state = stat...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `break`

```
                table_index_meta_ = std::move(table_index_meta);
                break;
            }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `brute`

```
    }
    LOG_TRACE(fmt::format("MatchTensorScan: brute force task: {}, index task: {}", block_metas_->size(), segment_index_metas_->size()));

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `buffer_handle`

```
import :buffer_manager;
import :buffer_handle;
import :match_tensor_scan_function_data;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `buffer_manager`

```
import :block_index;
import :buffer_manager;
import :buffer_handle;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `buffer_mgr`

```
    std::vector<MatchTensorRerankDoc> &rerank_docs_;
    BufferManager *buffer_mgr_;
    const DataType *column_data_type_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `buffer_mgr_`

```
    std::vector<MatchTensorRerankDoc> &rerank_docs_;
    BufferManager *buffer_mgr_;
    const DataType *column_data_type_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `buffer_obj`

```
import :result_cache_manager;
import :buffer_obj;
import :table_meta;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `bytes`

```
                       const u32 basic_embedding_dimension) {
        const auto unit_embedding_bytes = basic_embedding_dimension / 8;
        if (uni...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## C

### `COLUMN_NAME_ROW_ID`

```
    result_names->emplace_back(COLUMN_NAME_SCORE);
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
    return result_names;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `COLUMN_NAME_SCORE`

```
    }
    result_names->emplace_back(COLUMN_NAME_SCORE);
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CalculateFilterBitmask`

```
                                     Bitmask block_bitmask;
                                     if (this->CalculateFilterBitmask(segment_id, block_id...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CalculateFusionMatchTensorRerankerScores`

```

void CalculateFusionMatchTensorRerankerScores(std::vector<MatchTensorRerankDoc> &rerank_docs,
                                              BufferMan...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CalculateScoreOnColumnVector`

```

void CalculateScoreOnColumnVector(ColumnVector &column_vector,
                                  SegmentID segment_id,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CalculateScoreOnColumnVectorT`

```
template <template <typename> typename CalcutateScoreOfRow, typename ColumnElemT, typename QueryElemT>
void CalculateScoreOnColumnVectorT(TensorScanPa...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CalcutateScoreOfRow`

```

template <typename CalcutateScoreOfRowOp>
void ExecuteScanOnColumn(ColumnVector &column_vector,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CalcutateScoreOfRowOp`

```

template <typename CalcutateScoreOfRowOp>
void ExecuteScanOnColumn(ColumnVector &column_vector,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CalcutateScoreOfTensorArrayRow`

```
template <typename Op>
struct CalcutateScoreOfTensorArrayRow {
    static float Execute(ColumnVector &column_vector,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CalcutateScoreOfTensorRow`

```
template <typename Op>
struct CalcutateScoreOfTensorRow {
    static float Execute(ColumnVector &column_vector,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Cannot`

```
        if (auto iter = segment_index_hashmap.find(segment_id); iter == segment_index_hashmap.end()) {
            UnrecoverableError(fmt::format("Can...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CheckColumn`

```

void PhysicalMatchTensorScan::CheckColumn() {
    search_column_id_ = src_match_tensor_expr_->column_expr_->binding().column_idx;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ChunkID`

```
            // TODO: now only have EMVB index
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunkIDs1();
            if (!status.ok...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ChunkIndexMeta`

```
            for (ChunkID chunk_id : *chunk_ids_ptr) {
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
                B...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Column`

```
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn_threshold), index_options_(index_options) {
    sear...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ColumnDef`

```
    search_column_id_ = src_match_tensor_expr_->column_expr_->binding().column_idx;
    const ColumnDef *column_def = base_table_ref_->table_info_->Ge...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ColumnElemT`

```

template <template <typename> typename CalcutateScoreOfRow, typename ColumnElemT, typename QueryElemT>
void CalculateScoreOnColumnVectorT(TensorScanP...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ColumnID`

```
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn_threshold), index_options_(index_options) {
    sear...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ColumnMeta`

```
                                         }
                                         ColumnMeta column_meta(this->search_column_id_, block_meta);
     ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ColumnNotExist`

```
                LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
                Status error_status = Status::ColumnNotExist...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ColumnVector`

```

void CalculateScoreOnColumnVector(ColumnVector &column_vector,
                                  SegmentID segment_id,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ColumnVectorMode`

```
                                                                              row_to_read,
                                                           ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CommitTS`

```
    const TxnTimeStamp begin_ts = new_txn->BeginTS();
    const TxnTimeStamp commit_ts = new_txn->CommitTS();
    if (!common_query_filter_->TryFinish...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `CommonQueryFilter`

```
                                                 std::shared_ptr<MatchTensorExpression> match_tensor_expression,
                                     ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Complete`

```
    } else {
        // all task Complete
        const u32 result_n = function_data.End();
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `calc_match_tensor_aligned_holder_`

```
    if (auto [new_search_ptr, new_search_expr] = GetMatchTensorExprForCalculation(*src_match_tensor_expr_, embedding_info->Type()); new_search_ptr) {
...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `calc_match_tensor_expr_`

```
        calc_match_tensor_aligned_holder_ = std::shared_ptr<void>(new_search_ptr.release(), std::free);
        calc_match_tensor_expr_holder_ = std::...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `calc_match_tensor_expr_holder_`

```
        calc_match_tensor_aligned_holder_ = std::shared_ptr<void>(new_search_ptr.release(), std::free);
        calc_match_tensor_expr_holder_ = std::...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `case`

```
    switch (parameter_pack.match_tensor_expr_.search_method_) {
        case MatchTensorSearchMethod::kMaxSim: {
            return ExecuteScanOnColum...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `cast`

```
    }
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_info.get());
    if (embedding_info->Dimension() != src_match_tensor_ex...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `char`

```
        RowID *result_row_ids = function_data.row_id_result_.get();
        SetOutput(std::vector<char *>{reinterpret_cast<char *>(result_scores)},
  ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `check`

```
    }
    // check column basic embedding data type and query embedding data type
    // apply necessary cast
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `chunk`

```
import :segment_index_meta;
import :chunk_index_meta;
import :segment_meta;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `chunk_id`

```
            // TODO: now only have EMVB index
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunkIDs1();
            if (!status.ok...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `chunk_ids_ptr`

```
            // TODO: now only have EMVB index
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunkIDs1();
            if (!status.ok...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :segment_meta;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `code`

```
                       const u32 basic_embedding_dimension) {
        UnrecoverableError("Unreachable code!");
        return {};
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_data_type`

```
    BufferManager *buffer_mgr_;
    const DataType *column_data_type_;
    const ColumnID column_id_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_data_type_`

```
    BufferManager *buffer_mgr_;
    const DataType *column_data_type_;
    const ColumnID column_id_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_def`

```
import search_options;
import column_def;
import internal_types;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_defs_`

```
    size_t search_column_id = SearchColumnID();
    auto &search_column_name = base_table_ref_->table_info_->column_defs_[search_column_id]->name();

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_elem_type`

```
    TensorScanParameterPack parameter_pack(column_vector, segment_id, block_id, start_offset, row_count, bitmask, match_tensor_expr, function_data);
 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_embedding_type`

```

AlignedMatchTensorExprHolderT GetMatchTensorExprForCalculation(MatchTensorExpression &src_match_tensor_expr, EmbeddingDataType column_embedding_type)...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_expr_`

```
void PhysicalMatchTensorScan::CheckColumn() {
    search_column_id_ = src_match_tensor_expr_->column_expr_->binding().column_idx;
    const ColumnDef ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_expression`

```
import :base_expression;
import :column_expression;
import :match_tensor_expression;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_id`

```
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn_threshold), index_options_(index_options) {
    sear...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_id_`

```
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn_threshold), index_options_(index_options) {
    sear...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_idx`

```
void PhysicalMatchTensorScan::CheckColumn() {
    search_column_id_ = src_match_tensor_expr_->column_expr_->binding().column_idx;
    const ColumnDef ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_meta`

```
import :index_base;
import :column_meta;
import :mem_index;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_name`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    result_names->reserve(base_table_ref_->...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_names_`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    result_names->reserve(base_table_ref_->...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_type_ptr`

```
    const ColumnDef *column_def = base_table_ref_->table_info_->GetColumnDefByIdx(search_column_id_);
    const auto &column_type_ptr = column_def->ty...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_types_`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result_types = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    result_type...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_vec`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :expression_evaluator;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `column_vector_`

```
struct TensorScanParameterPack {
    ColumnVector &column_vector_;
    const SegmentID segment_id_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `commit_ts`

```
    const TxnTimeStamp begin_ts = new_txn->BeginTS();
    const TxnTimeStamp commit_ts = new_txn->CommitTS();
    if (!common_query_filter_->TryFinish...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `common_query_filter`

```
                                                 std::shared_ptr<MatchTensorExpression> match_tensor_expression,
                                     ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `common_query_filter_`

```
    const TxnTimeStamp commit_ts = new_txn->CommitTS();
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for ne...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `const`

```

PhysicalMatchTensorScan::PhysicalMatchTensorScan(const u64 id,
                                                 const u64 table_index,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `continue`

```
                    // search_column_id isn't in this table index
                    continue;
                }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `count`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalMatchTensorScan::PlanBlockEntries(i64 parallel_count) const {
    UnrecoverableError...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `create_index_info`

```
import knn_expr;
import create_index_info;
import match_tensor_expr;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
                                 const auto &[start_offset, total_row_count] = in_mem_result;
                                 BlockID block_id = star...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `DST_T`

```

template <typename SRC_T, typename DST_T>
struct ExecuteCast512Aligned {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `DataType`

```

AlignedMatchTensorExprHolderT GetMatchTensorExprForCalculation(MatchTensorExpression &src_match_tensor_expr, EmbeddingDataType column_embedding_type)...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Dimension`

```
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_info.get());
    if (embedding_info->Dimension() != src_match_tensor_expr_->t...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `data`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `data_block`

```
import :operator_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `data_block_array_`

```
void PhysicalMatchTensorScan::ExecuteInner(QueryContext *query_context, MatchTensorScanOperatorState *operator_state) const {
    if (!operator_state-...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import knn_expr;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `decltype`

```
using AlignedMatchTensorExprHolderT =
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, std::unique_ptr<MatchTensorExp...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `default`

```
import :match_tensor_expression;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `default_values`

```
import :match_tensor_expression;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `delete`

```
    ExecuteCast512AlignedParamPack() = default;
    ExecuteCast512AlignedParamPack(const ExecuteCast512AlignedParamPack &) = delete;
    ExecuteCast51...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `different`

```
                }
                // hamming distance, higher score means more different
                return -static_cast<float>(maxsim_score);
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `dimension`

```
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_info.get());
    if (embedding_info->Dimension() != src_match_tensor_expr_->t...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `dimension_`

```
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_info.get());
    if (embedding_info->Dimension() != src_match_tensor_expr_->t...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `distance`

```
// TensorElemT: bit, QueryElemT: bit (unaligned)
// TODO: hamming distance?
template <>
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `doc`

```
                                                                         index_options_->emvb_threshold_first_,
                                      ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `doesn`

```
            if (src_query_embedding_type != column_embedding_type) {
                UnrecoverableError(fmt::format("Query embedding with data type: {...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `dst_embedding_ptr`

```
        param.result_ptr = result_aligned;
        auto *dst_embedding_ptr = static_cast<DST_T *>(result_aligned);
        for (u32 i = 0; i < param.d...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## E

### `EMVB`

```
                // check index type
                if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `EMVBIndex`

```
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<EMVBIndexInMem> emvb_index_in_mem = me...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `EMVBIndexInMem`

```
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<EMVBIndexInMem> emvb_index_in_mem = me...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ElemTypeDispatch`

```
template <template <typename...> typename ExecuteT, typename Typelist, typename Params>
void ElemTypeDispatch(Params &parameter_pack) {
    ExecuteHel...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `EmbeddingDataType`

```

AlignedMatchTensorExprHolderT GetMatchTensorExprForCalculation(MatchTensorExpression &src_match_tensor_expr, EmbeddingDataType column_embedding_type)...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `EmbeddingDataTypeToString`

```
                UnrecoverableError(fmt::format("Query embedding with data type: {} which doesn't match with column basic embedding type {}.",
        ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `EmbeddingInfo`

```
    }
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_info.get());
    if (embedding_info->Dimension() != src_match_tensor_ex...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `EmbeddingT`

```
                                                                src_match_tensor_expr.dimension_,
                                                    ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `End`

```
        // all task Complete
        const u32 result_n = function_data.End();
        float *result_scores = function_data.score_result_.get();
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalMatchTensorScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_tensor_scan_operator_state = stat...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ExecuteCast512Aligned`

```

struct ExecuteCast512AlignedParamPack {
    char *src_embedding_ptr = nullptr;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ExecuteCast512AlignedParamPack`

```

struct ExecuteCast512AlignedParamPack {
    char *src_embedding_ptr = nullptr;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ExecuteHelper`

```
template <template <typename...> typename T, typename U>
struct ExecuteHelper;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ExecuteInner`

```
    auto *match_tensor_scan_operator_state = static_cast<MatchTensorScanOperatorState *>(operator_state);
    ExecuteInner(query_context, match_tensor...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ExecuteMatchTensorRerankerTypes`

```
template <typename... T>
struct ExecuteMatchTensorRerankerTypes {
    static void Execute(RerankerParameterPack &parameter_pack) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ExecuteMatchTensorScanTypes`

```
template <typename... T>
struct ExecuteMatchTensorScanTypes {
    static void Execute(TensorScanParameterPack &parameter_pack) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ExecuteScanOnColumn`

```
template <typename CalcutateScoreOfRowOp>
void ExecuteScanOnColumn(ColumnVector &column_vector,
                         const SegmentID segment_id,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ExecuteT`

```

template <template <typename...> typename ExecuteT, typename... T>
struct ExecuteHelper<ExecuteT, TypeList<T...>> {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `else`

```
        calc_match_tensor_expr_ = calc_match_tensor_expr_holder_.get();
    } else {
        calc_match_tensor_expr_ = src_match_tensor_expr_.get();
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `embedding`

```
import type_info;
import embedding_info;
import logical_type;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `embedding_data_type_`

```
    auto column_elem_type = static_cast<const EmbeddingInfo *>(parameter_pack.column_vector_.data_type()->type_info().get())->Type();
    auto query_e...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `embedding_info`

```
import type_info;
import embedding_info;
import logical_type;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `embedding_num`

```
                       const char *raw_target_tensor_ptr,
                       const u32 query_embedding_num,
                       const u32 targe...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `emplace_back`

```
    for (auto &name : *base_table_ref_->column_names_) {
        result_names->emplace_back(name);
    }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `empty`

```

        if (src_match_tensor_expr_->index_name_.empty()) {
            LOG_TRACE("Try to find an index to use");
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_centroid_nprobe_`

```
                                                                         begin_ts,
                                                                   ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_index`

```
import :roaring_bitmap;
import :emvb_index_in_mem;
import :emvb_index;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_index_in_mem`

```
import :roaring_bitmap;
import :emvb_index_in_mem;
import :emvb_index;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_out_second_stage_`

```
                                                                         index_options_->emvb_n_doc_to_score_,
                                       ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_n_doc_to_score_`

```
                                                                         index_options_->emvb_threshold_first_,
                                      ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_threshold_final_`

```
                                                                         index_options_->emvb_n_doc_out_second_stage_,
                               ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `emvb_threshold_first_`

```
                                                                         index_options_->emvb_centroid_nprobe_,
                                      ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `end`

```
            LOG_TRACE(fmt::format("Use index: {}", src_match_tensor_expr_->index_name_));
            auto iter = std::find(index_names_ptr->begin(), ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `end_block_offset`

```
    const u32 segment_offset_start = block_id * DEFAULT_BLOCK_CAPACITY;
    const u32 end_block_offset = start_block_offset + row_count;
    for (u32 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `error`

```
    if (search_column_id_ == std::numeric_limits<ColumnID>::max()) {
        UnrecoverableError("Search column id is not set. Init() error.");
    }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `error_status`

```
                LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()));
                Status error_status = Status::ColumnNotExist...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `expect`

```
        case EmbeddingDataType::kElemInt8: {
            // expect query embedding to be the same type
            if (src_query_embedding_type != col...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `expression_evaluator`

```
import :column_vector;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `expression_state`

```
import :expression_evaluator;
import :expression_state;
import :base_expression;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `extra`

```
template <template <typename...> typename ExecuteT, typename Typelist, typename Params, typename... Args>
void ElemTypeDispatch(Params &parameter_pack...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `extra_types`

```
template <template <typename...> typename ExecuteT, typename Typelist, typename Params, typename... Args>
void ElemTypeDispatch(Params &parameter_pack...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## F

### `Fill`

```
        }
        // Fill the segment with index
        if (table_index_meta_) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Float16T`

```
template <typename TensorElemT>
    requires(IsAnyOf<TensorElemT, f64, Float16T, BFloat16T>)
struct MaxSimOp<TensorElemT, float> {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `For`

```

AlignedMatchTensorExprHolderT GetMatchTensorExprForCalculation(MatchTensorExpression &src_match_tensor_expr, EmbeddingDataType column_embedding_type)...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `f16`

```
// TensorElemT: i8, QueryElemT: i8 (unaligned).
// TensorElemT: f32, f64, f16, bf16, QueryElemT: f32 (aligned).
template <typename TensorElemT, typena...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `f32`

```
                                                 const u32 topn,
                                                 const std::optional<f32> knn_thresho...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `f32_bit_ip_func_ptr`

```
                       const u32 basic_embedding_dimension) {
        const auto f32_bit_ip_func_ptr = GetSIMD_FUNCTIONS().MaxSimF32BitIP_func_ptr_;
 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `f64`

```
// TensorElemT: i8, QueryElemT: i8 (unaligned).
// TensorElemT: f32, f64, f16, bf16, QueryElemT: f32 (aligned).
template <typename TensorElemT, typena...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `failed`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("GetRowCnt1 failed: {}", status.message()));
            }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `false`

```

        bool has_some_result = false;
        Bitmask segment_bitmask;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `filter_result_`

```
        } else {
            if (auto it = common_query_filter_->filter_result_.find(segment_id); it != common_query_filter_->filter_result_.end()) {
...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `filter_value_type_classification`

```
import :physical_index_scan;
import :filter_value_type_classification;
import :roaring_bitmap;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `find`

```
        if (src_match_tensor_expr_->index_name_.empty()) {
            LOG_TRACE("Try to find an index to use");
            for (size_t i = 0; i < in...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `finished`

```
    MatchTensorScanFunctionData &function_data = *(operator_state->match_tensor_scan_function_data_);
    if (function_data.finished_) [[unlikely]] {
...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `finished_`

```
    MatchTensorScanFunctionData &function_data = *(operator_state->match_tensor_scan_function_data_);
    if (function_data.finished_) [[unlikely]] {
...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `first`

```
                                                                         index_options_->emvb_centroid_nprobe_,
                                      ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `fix`

```
            if (emvb_index_in_mem) {
                // TODO: fix the parameters
                const auto result = emvb_index_in_mem->SearchWithBitm...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `float`

```

                                         // output score will always be float type
                                         CalculateScoreOnColumnVec...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `float16`

```
// i64 -> i64
// f32, f64, float16, bfloat16 -> f32
void *GetAlignedCast(char *src_embedding_ptr, u32 dimension, EmbeddingDataType src_embedding_data_...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `fmt`

```
    if (const auto l_type = column_type_ptr->type(); l_type != LogicalType::kTensor and l_type != LogicalType::kTensorArray) {
        UnrecoverableEr...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `force`

```
    }
    LOG_TRACE(fmt::format("MatchTensorScan: brute force task: {}, index task: {}", block_metas_->size(), segment_index_metas_->size()));

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `format`

```
    if (const auto l_type = column_type_ptr->type(); l_type != LogicalType::kTensor and l_type != LogicalType::kTensorArray) {
        UnrecoverableEr...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `found`

```
                // search_column_id isn't in this table index
                LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()))...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `free`

```
using AlignedMatchTensorExprHolderT =
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, std::unique_ptr<MatchTensorExp...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `function_data`

```
import :buffer_handle;
import :match_tensor_scan_function_data;
import :mlas_matrix_multiply;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `function_data_`

```
    }
    MatchTensorScanFunctionData &function_data = *(operator_state->match_tensor_scan_function_data_);
    if (function_data.finished_) [[unlikel...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## G

### `Generate`

```

    // Generate task set: index segment and no index block
    BlockIndex *block_index = base_table_ref_->block_index_.get();
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetAVX512AlignedMemory`

```
// For AVX512
inline auto GetAVX512AlignedMemory(const size_t bytes) {
    const auto alloc_bytes = ((bytes + 63u) & (~static_cast<size_t>(63))) + 128...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetAlignedCast`

```
// f32, f64, float16, bfloat16 -> f32
void *GetAlignedCast(char *src_embedding_ptr, u32 dimension, EmbeddingDataType src_embedding_data_type, Embeddin...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetBlockOffset`

```
        SegmentID segment_id = block_meta->segment_meta().segment_id();
        BlockOffset row_count = block_index->GetBlockOffset(segment_id, block_...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetChunkIDs1`

```
            // TODO: now only have EMVB index
            auto [chunk_ids_ptr, status] = segment_index_meta.GetChunkIDs1();
            if (!status.ok...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetColumnDefByIdx`

```
    search_column_id_ = src_match_tensor_expr_->column_expr_->binding().column_idx;
    const ColumnDef *column_def = base_table_ref_->table_info_->Ge...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetColumnVector`

```
                                         ColumnVector column_vector;
                                         status = NewCatalog::GetColumnVector(col...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetData`

```
                BufferHandle index_handle = index_buffer->Load();
                const auto *emvb_index = static_cast<const EMVBIndex *>(index_handle...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetEMVBIndex`

```
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<EMVBIndexInMem> emvb_index_in_mem = me...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetIndexBase`

```
                std::shared_ptr<IndexBase> index_base;
                std::tie(index_base, status) = table_index_meta->GetIndexBase();
              ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetIndexBuffer`

```
                BufferObj *index_buffer = nullptr;
                Status status = chunk_index_meta.GetIndexBuffer(index_buffer);
                if (...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetIndexIDs`

```
        std::vector<std::string> *index_names_ptr = nullptr;
        status = table_meta->GetIndexIDs(index_id_strs_ptr, &index_names_ptr);
        if...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetMatchTensorExprForCalculation`

```

AlignedMatchTensorExprHolderT GetMatchTensorExprForCalculation(MatchTensorExpression &src_match_tensor_expr, EmbeddingDataType column_embedding_type)...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetMemIndex`

```
            }
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<EMVBIndexInMem> emvb_ind...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetNewTxn`

```
    Status status;
    NewTxn *new_txn = query_context->GetNewTxn();
    const TxnTimeStamp begin_ts = new_txn->BeginTS();
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalMatchTensorScan::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_name...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalMatchTensorScan::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetRerankerScore`

```
template <typename CalcutateScoreOfRowOp>
void GetRerankerScore(std::vector<MatchTensorRerankDoc> &rerank_docs,
                      BufferManager *b...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetRowCnt1`

```
            segment_meta = iter->second.segment_meta_.get();
            std::tie(segment_row_count, status) = segment_meta->GetRowCnt1();
           ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetSIMD_FUNCTIONS`

```
                       const u32 basic_embedding_dimension) {
        const auto f32_bit_ip_func_ptr = GetSIMD_FUNCTIONS().MaxSimF32BitIP_func_ptr_;
 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
            std::vector<SegmentID> *segment_ids_ptr = nullptr;
            std::tie(segment_ids_ptr, status) = table_index_meta_->GetSegmentIndexIDs1(...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetTensorArrayRaw`

```
        float maxsim_score = std::numeric_limits<float>::lowest();
        std::vector<std::pair<std::span<const char>, size_t>> tensor_array = column...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GetTensorRaw`

```
                         const u32 basic_embedding_dimension) {
        const auto [raw_data, embedding_num] = column_vector.GetTensorRaw(block_offset...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `GlobalBlockID`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalMatchTensorScan::PlanBlockEntries(i64 parallel_count) const {
    UnrecoverableError...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `get`

```
    }
    const auto *embedding_info = static_cast<const EmbeddingInfo *>(type_info.get());
    if (embedding_info->Dimension() != src_match_tensor_ex...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `get_column_def`

```
                                         status = NewCatalog::GetColumnVector(column_meta,
                                                           ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `global_block_id`

```
import :knn_filter;
import :global_block_id;
import :block_index;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## H

### `HNSW_I8IP_ptr_`

```
                       const u32 basic_embedding_dimension) {
        const auto i8ip_func_ptr = GetSIMD_FUNCTIONS().HNSW_I8IP_ptr_;
        const aut...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `HNSW_U8IP_ptr_`

```
                       const u32 basic_embedding_dimension) {
        const auto u8ip_func_ptr = GetSIMD_FUNCTIONS().HNSW_U8IP_ptr_;
        const aut...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `hamming`

```
// TensorElemT: bit, QueryElemT: bit (unaligned)
// TODO: hamming distance?
template <>
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `has_some_result`

```

        bool has_some_result = false;
        Bitmask segment_bitmask;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `have`

```
                fmt::format("MatchTensorScan: index {}/{} not skipped after common_query_filter", task_job_index, segment_index_metas_->size()));
    ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `higher`

```
                }
                // hamming distance, higher score means more different
                return -static_cast<float>(maxsim_score);
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `how`

```

// TODO: how many threads for brute force scan?
size_t PhysicalMatchTensorScan::TaskletCount() {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `IndexBase`

```

                std::shared_ptr<IndexBase> index_base;
                std::tie(index_base, status) = table_index_meta->GetIndexBase();
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `IndexNotExist`

```
            if (iter == index_names_ptr->end()) {
                Status status = Status::IndexNotExist(src_match_tensor_expr_->index_name_);
        ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `IndexType`

```
                // check index type
                if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Init`

```

void PhysicalMatchTensorScan::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Invalid`

```
            if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                Status error_status = Status::InvalidInde...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `InvalidIndexType`

```
            if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                Status error_status = Status::InvalidInde...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `IsAnyOf`

```
template <typename TensorElemT>
    requires(IsAnyOf<TensorElemT, f64, Float16T, BFloat16T>)
struct MaxSimOp<TensorElemT, float> {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `IsTrue`

```
    for (u32 i = start_block_offset; i < end_block_offset; ++i) {
        if (bitmask.IsTrue(i)) {
            const float maxsim_score =
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `i16`

```
        case EmbeddingDataType::kElemInt16: {
            return ElemTypeDispatch<ExecuteT, AddTypeList<Typelist, TypeList<i16>>>(parameter_pack, extr...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `i32`

```
// TensorElemT: bit, QueryElemT: bit (unaligned).
// TensorElemT: bit, QueryElemT: f32, i32, i64 (aligned).
// TensorElemT: u8, QueryElemT: u8 (unalig...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `i32_bit_ip_func_ptr`

```
                       const u32 basic_embedding_dimension) {
        const auto i32_bit_ip_func_ptr = GetSIMD_FUNCTIONS().MaxSimI32BitIP_func_ptr_;
 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `i64`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalMatchTensorScan::PlanBlockEntries(i64 parallel_count) const {
    UnrecoverableError...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `i64_bit_ip_func_ptr`

```
                       const u32 basic_embedding_dimension) {
        const auto i64_bit_ip_func_ptr = GetSIMD_FUNCTIONS().MaxSimI64BitIP_func_ptr_;
 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `i8`

```
// TensorElemT: u8, QueryElemT: u8 (unaligned).
// TensorElemT: i8, QueryElemT: i8 (unaligned).
// TensorElemT: f32, f64, f16, bf16, QueryElemT: f32 (...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `i8ip_func_ptr`

```
                       const u32 basic_embedding_dimension) {
        const auto i8ip_func_ptr = GetSIMD_FUNCTIONS().HNSW_I8IP_ptr_;
        const aut...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ignore_index_`

```

    if (!src_match_tensor_expr_->ignore_index_) {
        std::vector<std::string> *index_id_strs_ptr = nullptr;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `import`

```

import :physical_match_tensor_scan;
import :query_context;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `in_mem_result`

```
                             },
                             [this, begin_ts, commit_ts, segment_id, &function_data, &segment_meta](const std::pair<u3...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index`

```
import :logger;
import :physical_index_scan;
import :filter_value_type_classification;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_base`

```
import :new_catalog;
import :index_base;
import :column_meta;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_buffer`

```
                ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
                BufferObj *index_buffer = nullptr;
                Stat...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_entry_map`

```

    std::set<SegmentID> index_entry_map;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_handle`

```
                }
                BufferHandle index_handle = index_buffer->Load();
                const auto *emvb_index = static_cast<const EMVBInd...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_id_str`

```
    if (!src_match_tensor_expr_->ignore_index_) {
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *ind...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_id_strs_ptr`

```
    if (!src_match_tensor_expr_->ignore_index_) {
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *ind...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_name_`

```

        if (src_match_tensor_expr_->index_name_.empty()) {
            LOG_TRACE("Try to find an index to use");
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_name_str`

```
                const std::string &index_id_str = (*index_id_strs_ptr)[i];
                const std::string &index_name_str = (*index_names_ptr)[i];
...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_names_ptr`

```
        std::vector<std::string> *index_id_strs_ptr = nullptr;
        std::vector<std::string> *index_names_ptr = nullptr;
        status = table_met...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_options`

```
                                                 const std::optional<f32> knn_threshold,
                                                 const std::s...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_options_`

```
                             std::move(load_metas)),
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_result`

```
                std::visit(
                    Overload{[segment_id, &function_data](const std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u3...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_type`

```
                // check index type
                if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `index_type_`

```
                // check index type
                if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_match_tensor_scan.impl;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_match_tensor_scan.impl;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :base_table_ref;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `inline`

```
// For AVX512
inline auto GetAVX512AlignedMemory(const size_t bytes) {
    const auto alloc_bytes = ((bytes + 63u) & (~static_cast<size_t>(63))) + 128...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `input`

```
            // memory allocated by new char[] should be aligned to any basic type
            LOG_ERROR("MaxSimOp<bool, bool> Score: input tensor is n...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `insert`

```
            }
            index_entry_map.insert(segment_ids_ptr->begin(), segment_ids_ptr->end());
        }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `instead`

```
std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalMatchTensorScan::PlanBlockEntries(i64 parallel_count) const {
    UnrecoverableError(...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `int`

```
import column_def;
import internal_types;
import type_info;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `internal_types`

```
import column_def;
import internal_types;
import type_info;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `invalid`

```
            if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                Status error_status = Status::InvalidInde...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `is_same_v`

```
template <typename SRC_T, typename DST_T>
    requires((std::is_same_v<DST_T, i32> && IsAnyOf<SRC_T, u8, i8, i16, i32>) || (std::is_same_v<DST_T, i64>...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `isn`

```
                if (index_base->column_name() != search_column_name) {
                    // search_column_id isn't in this table index
             ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `iter`

```
            LOG_TRACE(fmt::format("Use index: {}", src_match_tensor_expr_->index_name_));
            auto iter = std::find(index_names_ptr->begin(), ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `knn`

```
import :emvb_index;
import :knn_filter;
import :global_block_id;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `knn_expr`

```
import :simd_functions;
import :knn_expression;
import :result_cache_manager;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `knn_expression`

```
import :simd_functions;
import :knn_expression;
import :result_cache_manager;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `knn_filter`

```
import :emvb_index;
import :knn_filter;
import :global_block_id;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `knn_threshold`

```
                                                 const u32 topn,
                                                 const std::optional<f32> knn_thresho...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `knn_threshold_`

```
                             std::move(load_metas)),
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `LOG_ERROR`

```
                // search_column_id isn't in this table index
                LOG_ERROR(fmt::format("Column {} not found", index_base->column_name()))...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `LOG_TRACE`

```
        if (src_match_tensor_expr_->index_name_.empty()) {
            LOG_TRACE("Try to find an index to use");
            for (size_t i = 0; i < in...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Load`

```
                                                 const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                                  ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `LoadMeta`

```
                                                 const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                                  ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `LogicalType`

```
    result_types->emplace_back(std::make_shared<DataType>(src_match_tensor_expr_->Type()));
    result_types->emplace_back(std::make_shared<DataType>(...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `l_type`

```
import column_def;
import internal_types;
import type_info;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `load_meta`

```
import :base_table_ref;
import :load_meta;
import :status;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `load_metas`

```
                                                 const std::shared_ptr<MatchTensorScanIndexOptions> &index_options,
                                  ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :physical_index_scan;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :filter_value_type_classification;
import :logical_match_tensor_scan;
import :simd_functions;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `lowest`

```
            const auto query_ptr = query_tensor_ptr + query_i * basic_embedding_dimension;
            auto max_score_i = std::numeric_limits<float>::...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## M

### `MatchTensorExpression`

```
using AlignedMatchTensorExprHolderT =
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, std::unique_ptr<MatchTensorExp...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MatchTensorRerankDoc`

```
struct RerankerParameterPack {
    std::vector<MatchTensorRerankDoc> &rerank_docs_;
    BufferManager *buffer_mgr_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MatchTensorScan`

```

PhysicalMatchTensorScan::PhysicalMatchTensorScan(const u64 id,
                                                 const u64 table_index,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MatchTensorScanFunctionData`

```
                                  const MatchTensorExpression &match_tensor_expr,
                                  MatchTensorScanFunctionData &funct...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MatchTensorScanIndexOptions`

```
                                                 const std::optional<f32> knn_threshold,
                                                 const std::s...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MatchTensorScanOperatorState`

```
bool PhysicalMatchTensorScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_tensor_scan_operator_state = stati...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MatchTensorSearchMethod`

```
    switch (parameter_pack.match_tensor_expr_.search_method_) {
        case MatchTensorSearchMethod::kMaxSim: {
            return ExecuteScanOnColum...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MaxSimF32BitIP_func_ptr_`

```
                       const u32 basic_embedding_dimension) {
        const auto f32_bit_ip_func_ptr = GetSIMD_FUNCTIONS().MaxSimF32BitIP_func_ptr_;
 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MaxSimI32BitIP_func_ptr_`

```
                       const u32 basic_embedding_dimension) {
        const auto i32_bit_ip_func_ptr = GetSIMD_FUNCTIONS().MaxSimI32BitIP_func_ptr_;
 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MaxSimI64BitIP_func_ptr_`

```
                       const u32 basic_embedding_dimension) {
        const auto i64_bit_ip_func_ptr = GetSIMD_FUNCTIONS().MaxSimI64BitIP_func_ptr_;
 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MaxSimOp`

```
template <typename TensorElemT, typename QueryElemT>
struct MaxSimOp {
    static float Score(const char *raw_query_tensor_ptr,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `MemIndex`

```
            }
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<EMVBIndexInMem> emvb_ind...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> PhysicalMatchTensorScan::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `make_unique`

```

    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndex...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
                       const u32 basic_embedding_dimension) {
        auto output_ptr = std::make_unique_for_overwrite<float[]>(query_embedding_num * ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `many`

```

// TODO: how many threads for brute force scan?
size_t PhysicalMatchTensorScan::TaskletCount() {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `match`

```

module infinity_core:physical_match_tensor_scan.impl;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_expr`

```
import :column_expression;
import :match_tensor_expression;
import :default_values;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_expr_`

```
                             std::move(load_metas)),
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_expr_ptr`

```
    const auto [new_search_ptr, new_search_expr] = GetMatchTensorExprForCalculation(src_match_tensor_expr, column_elem_type);
    const auto *match_te...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_expression`

```
import :column_expression;
import :match_tensor_expression;
import :default_values;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_scan_function_data`

```
import :buffer_handle;
import :match_tensor_scan_function_data;
import :mlas_matrix_multiply;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_scan_function_data_`

```
    }
    MatchTensorScanFunctionData &function_data = *(operator_state->match_tensor_scan_function_data_);
    if (function_data.finished_) [[unlikel...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `match_tensor_scan_operator_state`

```
bool PhysicalMatchTensorScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_tensor_scan_operator_state = stati...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `max`

```
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn_threshold), index_options_(index_options) {
    sear...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `max_score_i`

```
            const auto query_ptr = query_tensor_ptr + query_i * basic_embedding_dimension;
            auto max_score_i = std::numeric_limits<float>::...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `maxsim_score`

```
                const auto target_tensor_u32_ptr = reinterpret_cast<const u32 *>(raw_target_tensor_ptr);
                u32 maxsim_score = 0;
       ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `means`

```
                }
                // hamming distance, higher score means more different
                return -static_cast<float>(maxsim_score);
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `mem`

```
import :roaring_bitmap;
import :emvb_index_in_mem;
import :emvb_index;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `mem_index`

```
import :column_meta;
import :mem_index;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `memory`

```
            }
            // memory allocated by new char[] should be aligned to any basic type
            LOG_ERROR("MaxSimOp<bool, bool> Score: inp...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("GetRowCnt1 failed: {}", status.message()));
            }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `method`

```
void CalculateScoreOnColumnVectorT(TensorScanParameterPack &parameter_pack) {
    switch (parameter_pack.match_tensor_expr_.search_method_) {
        ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `min`

```
                                 do {
                                     const u32 row_to_read = std::min<u32>(row_leftover, DEFAULT_BLOCK_CAPACITY ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `min_score_i`

```
                    const auto query_ptr = query_tensor_u32_ptr + query_i * u32_cnt;
                    auto min_score_i = std::numeric_limits<u32>::...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `mlas_matrix_multiply`

```
import :match_tensor_scan_function_data;
import :mlas_matrix_multiply;
import :physical_fusion;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_match_tensor_scan.impl;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `more`

```
                }
                // hamming distance, higher score means more different
                return -static_cast<float>(maxsim_score);
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `move`

```
                             table_index,
                             std::move(base_table_ref),
                             common_query_filter,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `multiple`

```
inline auto GetAVX512AlignedMemory(const size_t bytes) {
    const auto alloc_bytes = ((bytes + 63u) & (~static_cast<size_t>(63))) + 128u; // need to ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## N

### `NewCatalog`

```
                                         BlockMeta block_meta(block_id, *segment_meta);
                                         Status status = NewCa...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `NewTxn`

```
    Status status;
    NewTxn *new_txn = query_context->GetNewTxn();
    const TxnTimeStamp begin_ts = new_txn->BeginTS();
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `necessary`

```
    // check column basic embedding data type and query embedding data type
    // apply necessary cast
    if (auto [new_search_ptr, new_search_expr]...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `need`

```
inline auto GetAVX512AlignedMemory(const size_t bytes) {
    const auto alloc_bytes = ((bytes + 63u) & (~static_cast<size_t>(63))) + 128u; // need to ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `new`

```
import :table_meta;
import :new_txn;
import :new_catalog;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `new_catalog`

```
import :new_txn;
import :new_catalog;
import :index_base;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `new_embedding_data_type`

```
// f32, f64, float16, bfloat16 -> f32
void *GetAlignedCast(char *src_embedding_ptr, u32 dimension, EmbeddingDataType src_embedding_data_type, Embeddin...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `new_query_embedding_type`

```
    const auto src_query_embedding_type = src_match_tensor_expr.embedding_data_type_;
    EmbeddingDataType new_query_embedding_type = EmbeddingDataTy...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `new_search_expr`

```
    // apply necessary cast
    if (auto [new_search_ptr, new_search_expr] = GetMatchTensorExprForCalculation(*src_match_tensor_expr_, embedding_info-...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `new_search_ptr`

```
    // apply necessary cast
    if (auto [new_search_ptr, new_search_expr] = GetMatchTensorExprForCalculation(*src_match_tensor_expr_, embedding_info-...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `new_segment_block_index_`

```
    BlockIndex *block_index = base_table_ref_->block_index_.get();
    for (const auto &[segment_id, segment_info] : block_index->new_segment_block_in...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `new_txn`

```
import :table_meta;
import :new_txn;
import :new_catalog;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `next`

```
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for next time
        return;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `non`

```
                if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                    LOG_TRACE(fmt::format("MatchTenso...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `now`

```
                fmt::format("MatchTensorScan: index {}/{} not skipped after common_query_filter", task_job_index, segment_index_metas_->size()));
    ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `nullptr`

```
                             PhysicalOperatorType::kMatchTensorScan,
                             nullptr,
                             nullptr,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `num_of_embedding_in_query_tensor_`

```
                const auto result = emvb_index_in_mem->SearchWithBitmask(reinterpret_cast<const f32 *>(calc_match_tensor_expr_->query_embedding_.ptr),...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `numeric_limits`

```
      src_match_tensor_expr_(std::move(match_tensor_expression)), topn_(topn), knn_threshold_(knn_threshold), index_options_(index_options) {
    sear...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalMatchTensorScan::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *match_tensor_scan_operator_state = stat...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Out`

```

std::shared_ptr<std::vector<std::string>> PhysicalMatchTensorScan::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_name...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Overload`

```
                std::visit(
                    Overload{[segment_id, &function_data](const std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u3...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `old`

```

using AlignedMatchTensorExprHolderT =
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, std::unique_ptr<MatchTensorEx...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `only`

```
                fmt::format("MatchTensorScan: index {}/{} not skipped after common_query_filter", task_job_index, segment_index_metas_->size()));
    ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `operator`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `optional`

```
                                                 const u32 topn,
                                                 const std::optional<f32> knn_thresho...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `optional_filter_`

```
                                                                src_match_tensor_expr.options_text_,
                                                 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `options_text_`

```
                                                                src_match_tensor_expr.tensor_basic_embedding_dimension_,
                             ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `output`

```
    if (!operator_state->data_block_array_.empty()) {
        UnrecoverableError("TensorScan output data block array should be empty");
    }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `output_ptr`

```
                       const u32 basic_embedding_dimension) {
        auto output_ptr = std::make_unique_for_overwrite<float[]>(query_embedding_num * ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## P

### `Params`

```
struct ExecuteHelper<ExecuteT, TypeList<T...>> {
    template <typename Params>
    static void Execute(Params &parameter_pack) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `PhysicalFilterScanBase`

```
                                                 std::shared_ptr<std::vector<LoadMeta>> load_metas)
    : PhysicalFilterScanBase(id,
                 ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `PhysicalMatchTensorScan`

```

PhysicalMatchTensorScan::PhysicalMatchTensorScan(const u64 id,
                                                 const u64 table_index,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
    : PhysicalFilterScanBase(id,
                             PhysicalOperatorType::kMatchTensorScan,
                             nullptr,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `PlanBlockEntries`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalMatchTensorScan::PlanBlockEntries(i64 parallel_count) const {
    UnrecoverableError...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `PlanWithIndex`

```

void PhysicalMatchTensorScan::PlanWithIndex(QueryContext *query_context) {
    Status status;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `pair`

```
using AlignedMatchTensorExprHolderT =
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, std::unique_ptr<MatchTensorExp...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `parallel_count`

```

std::vector<std::shared_ptr<std::vector<GlobalBlockID>>> PhysicalMatchTensorScan::PlanBlockEntries(i64 parallel_count) const {
    UnrecoverableError...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `param`

```
            if (emvb_index_in_mem) {
                // TODO: fix the parameters
                const auto result = emvb_index_in_mem->SearchWithBitm...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `parameter_pack`

```
template <template <typename> typename CalcutateScoreOfRow, typename ColumnElemT, typename QueryElemT>
void CalculateScoreOnColumnVectorT(TensorScanPa...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `parameters`

```
            if (emvb_index_in_mem) {
                // TODO: fix the parameters
                const auto result = emvb_index_in_mem->SearchWithBitm...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `physical_fusion`

```
import :mlas_matrix_multiply;
import :physical_fusion;
import :filter_value_type_classification;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `physical_index_scan`

```
import :logger;
import :physical_index_scan;
import :filter_value_type_classification;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `physical_match_tensor_scan`

```

module infinity_core:physical_match_tensor_scan.impl;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :query_context;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `popcount`

```
                        for (u32 k = 0; k < u32_cnt; ++k) {
                            score_ij += std::popcount(query_ptr[k] ^ target_ptr[k]);
     ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `prepare`

```
                                     }
                                     // prepare next block
                                     row_leftover -=...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ptr`

```
using AlignedMatchTensorExprHolderT =
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, std::unique_ptr<MatchTensorExp...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `push_back`

```
        if (auto iter = index_entry_map.find(segment_id); iter != index_entry_map.end()) {
            segment_index_metas_->push_back(std::make_share...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## Q

### `Query`

```
                                                 std::shared_ptr<MatchTensorExpression> match_tensor_expression,
                                     ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `QueryContext`

```

void PhysicalMatchTensorScan::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `QueryElemT`

```

// TensorElemT: bit, QueryElemT: bit (unaligned).
// TensorElemT: bit, QueryElemT: f32, i32, i64 (aligned).
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `query`

```
import :physical_match_tensor_scan;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `query_context`

```
import :physical_match_tensor_scan;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `query_elem_type`

```
    auto column_elem_type = static_cast<const EmbeddingInfo *>(parameter_pack.column_vector_.data_type()->type_info().get())->Type();
    auto query_e...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `query_embedding_`

```
                // TODO: fix the parameters
                const auto result = emvb_index_in_mem->SearchWithBitmask(reinterpret_cast<const f32 *>(cal...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `query_embedding_num`

```
                       const char *raw_target_tensor_ptr,
                       const u32 query_embedding_num,
                       const u32 targe...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        if (!status.ok()) {
            RecoverableError(status);
        }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `RerankerParameterPack`

```

struct RerankerParameterPack {
    std::vector<MatchTensorRerankDoc> &rerank_docs_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `RerankerScoreT`

```
template <template <typename> typename CalcutateScoreOfRow, typename ColumnElemT, typename QueryElemT>
void RerankerScoreT(RerankerParameterPack &para...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `RowID`

```
    result_types->emplace_back(std::make_shared<DataType>(src_match_tensor_expr_->Type()));
    result_types->emplace_back(std::make_shared<DataType>(...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## S

### `SRC_T`

```

template <typename SRC_T, typename DST_T>
struct ExecuteCast512Aligned {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Score`

```

void CalculateScoreOnColumnVector(ColumnVector &column_vector,
                                  SegmentID segment_id,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Search`

```

ColumnID PhysicalMatchTensorScan::SearchColumnID() const {
    if (search_column_id_ == std::numeric_limits<ColumnID>::max()) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SearchColumnID`

```

ColumnID PhysicalMatchTensorScan::SearchColumnID() const {
    if (search_column_id_ == std::numeric_limits<ColumnID>::max()) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SearchWithBitmask`

```
                // TODO: fix the parameters
                const auto result = emvb_index_in_mem->SearchWithBitmask(reinterpret_cast<const f32 *>(cal...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Segment`

```
    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndexM...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SegmentEntry`

```
        SegmentID segment_id = segment_index_meta.segment_id();
        // SegmentEntry *segment_entry = nullptr;
        SegmentOffset segment_row_co...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SegmentID`

```

    std::set<SegmentID> index_entry_map;

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
    block_metas_ = std::make_unique<std::vector<BlockMeta *>>();
    segment_index_metas_ = std::make_unique<std::vector<std::shared_ptr<SegmentIndexM...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SegmentMeta`

```
        SegmentOffset segment_row_count = 0;
        SegmentMeta *segment_meta = nullptr;
        const auto &segment_index_hashmap = base_table_ref_-...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SegmentOffset`

```
        // SegmentEntry *segment_entry = nullptr;
        SegmentOffset segment_row_count = 0;
        SegmentMeta *segment_meta = nullptr;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SetAllTrue`

```
            has_some_result = true;
            segment_bitmask.SetAllTrue();
        } else {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SetBlockDeleteBitmask`

```
                                         BlockMeta block_meta(block_id, *segment_meta);
                                         Status status = NewCa...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SetComplete`

```
                  operator_state);
        operator_state->SetComplete();
    }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `SetOutput`

```
        RowID *result_row_ids = function_data.row_id_result_.get();
        SetOutput(std::vector<char *>{reinterpret_cast<char *>(result_scores)},
  ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Skipping`

```
                if (auto index_type = index_base->index_type_; index_type != IndexType::kEMVB) {
                    LOG_TRACE(fmt::format("MatchTenso...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Status`

```
void PhysicalMatchTensorScan::PlanWithIndex(QueryContext *query_context) {
    Status status;
    size_t search_column_id = SearchColumnID();
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## T

### `TODO`

```

// TODO: how many threads for brute force scan?
size_t PhysicalMatchTensorScan::TaskletCount() {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TableIndexMeta`

```
                const std::string &index_name_str = (*index_names_ptr)[i];
                auto table_index_meta = std::make_unique<TableIndexMeta>(in...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TableMeta`

```

    TableMeta *table_meta = base_table_ref_->block_index_->table_meta_.get();

```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TaskletCount`

```
// TODO: how many threads for brute force scan?
size_t PhysicalMatchTensorScan::TaskletCount() {
    return (block_metas_ ? block_metas_->size() : 0) ...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Tensor`

```

using AlignedMatchTensorExprHolderT =
    std::pair<std::unique_ptr<void, decltype([](void *ptr) { std::free(ptr); })>, std::unique_ptr<MatchTensorEx...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TensorArray`

```
    const auto &column_type_ptr = column_def->type();
    if (const auto l_type = column_type_ptr->type(); l_type != LogicalType::kTensor and l_type !...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TensorElemT`

```

// TensorElemT: bit, QueryElemT: bit (unaligned).
// TensorElemT: bit, QueryElemT: f32, i32, i64 (aligned).
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TensorScan`

```

PhysicalMatchTensorScan::PhysicalMatchTensorScan(const u64 id,
                                                 const u64 table_index,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TensorScanParameterPack`

```

struct TensorScanParameterPack {
    ColumnVector &column_vector_;
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `ToString`

```
        UnrecoverableError(
            fmt::format("Column {} embedding dimension not match with query {}", column_def->name(), src_match_tensor_expr...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Try`

```
        if (src_match_tensor_expr_->index_name_.empty()) {
            LOG_TRACE("Try to find an index to use");
            for (size_t i = 0; i < in...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TryFinishBuild`

```
    const TxnTimeStamp commit_ts = new_txn->CommitTS();
    if (!common_query_filter_->TryFinishBuild()) {
        // not ready, abort and wait for ne...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TxnTimeStamp`

```
    NewTxn *new_txn = query_context->GetNewTxn();
    const TxnTimeStamp begin_ts = new_txn->BeginTS();
    const TxnTimeStamp commit_ts = new_txn->Co...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Type`

```

AlignedMatchTensorExprHolderT GetMatchTensorExprForCalculation(MatchTensorExpression &src_match_tensor_expr, EmbeddingDataType column_embedding_type)...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TypeInfoType`

```
    const auto &type_info = column_type_ptr->type_info();
    if (type_info->type() != TypeInfoType::kEmbedding) {
        UnrecoverableError(fmt::for...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `TypeList`

```
template <template <typename...> typename ExecuteT, typename... T>
struct ExecuteHelper<ExecuteT, TypeList<T...>> {
    template <typename Params>
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Typelist`

```

template <template <typename...> typename ExecuteT, typename Typelist, typename Params>
void ElemTypeDispatch(Params &parameter_pack) {
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Unreachable`

```
                       const u32 basic_embedding_dimension) {
        UnrecoverableError("Unreachable code!");
        return {};
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (search_column_id_ == std::numeric_limits<ColumnID>::max()) {
        UnrecoverableError("Search column id is not set. Init() error.");
    }
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `Use`

```
        } else {
            LOG_TRACE(fmt::format("Use index: {}", src_match_tensor_expr_->index_name_));
            auto iter = std::find(index_nam...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_match_tensor_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
