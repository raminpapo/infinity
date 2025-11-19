# Keywords Index: emvb_index_impl.cpp

**Source:** `src/storage/knn_index/emvb/emvb_index_impl.cpp`
**Total Keywords:** 426

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Add`

```
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(block_offset);
            AddOneDocEmbeddings(reinterpret_cast<const f32 *>(r...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `AddEmbeddings`

```
    // step 3. add residuals to product quantizer
    product_quantizer_->AddEmbeddings(residuals.get(), embedding_num);
    // finally, update count
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `AddOneDocEmbeddings`

```
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(block_offset);
            AddOneDocEmbeddings(reinterpret_cast<const f32 *>(r...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Append`

```
    const u32 size = val.size();
    file_handle.Append(&size, sizeof(size));
    file_handle.Append(val.data(), size * sizeof(T));
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `access`

```
    }
    // access snapshot of index data
    const u32 n_docs = n_docs_.load(std::memory_order_acquire);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `add`

```
    }
    // add data
    {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `after`

```
                                 query_embedding_num);
    error_msg += fmt::format(" Embeddings after {} will not be used for search.", current_max_q...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `all_embedding_pos`

```
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedding_pos;
    {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `allocate`

```
    }
    // allocate space for centroids
    centroids_data_.resize(static_cast<u64>(n_centroids_) * embedding_dimension_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `always`

```
      residual_pq_subspace_bits_(residual_pq_subspace_bits) {
    // now always use OPQ
    product_quantizer_ = GetEMVBOPQ(residual_pq_subspace_num, ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `argument`

```
                                                 const f32 threshold_final) const {
    // template argument should be in ascending order
    // keep ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ascending`

```
                                                 const f32 threshold_final) const {
    // template argument should be in ascending order
    // keep ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `assign`

```
    doc_offsets_.PushBack(old_total_embeddings);
    // step 2. assign to centroids
    const auto centroid_id_assignments = std::make_unique_for_over...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `assignment`

```
    // step 2. assign to centroids
    const auto centroid_id_assignments = std::make_unique_for_overwrite<u32[]>(embedding_num);
    const auto resid...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `auto`

```
void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) {...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `avg`

```
            const auto total_add_time = std::chrono::duration_cast<std::chrono::duration<float, std::milli>>(time_5 - time_4);
            const auto ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `avg_add_time`

```
            const auto total_add_time = std::chrono::duration_cast<std::chrono::duration<float, std::milli>>(time_5 - time_4);
            const auto ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Bitmask`

```
// return id: offset in the segment
EMVBQueryResultType EMVBIndex::SearchWithBitmask(const f32 *query_ptr,
                                           ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `BlockID`

```
        // read the segment to get total embedding count
        BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
        BlockOffset...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `BlockIndex`

```
                                                 Bitmask &bitmask,
                                                 const BlockIndex *block_index,
   ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `BlockMeta`

```

        BlockMeta block_meta(block_id, segment_meta);
        ColumnMeta column_meta(column_id, block_meta);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `BlockOffset`

```
        BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
        BlockOffset block_offset = start_segment_offset % DEFAULT_BLOCK_CAPA...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `BuildEMVBIndex`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `back_inserter`

```
            std::mt19937 gen(rd());
            std::ranges::sample(all_embedding_pos, std::back_inserter(sample_result), training_embedding_num, gen)...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `base_rowid`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `begin_ts`

```
                                                 const BlockIndex *block_index,
                                                 const TxnTimeStamp be...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `bigger`

```
    error_msg += fmt::format(" Embeddings after {} will not be used for search.", current_max_query_token_num);
    error_msg += " Please Add instanti...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `bitmask`

```
                                                 const u32 top_n,
                                                 Bitmask &bitmask,
                 ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `block_id`

```
        // read the segment to get total embedding count
        BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
        BlockOffset...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `block_index`

```
import :default_values;
import :block_index;
import :new_catalog;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `block_offset`

```
        BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
        BlockOffset block_offset = start_segment_offset % DEFAULT_BLOCK_CAPA...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `block_row_count`

```
        ColumnVector column_vector;
        u32 block_row_count = std::min(DEFAULT_BLOCK_CAPACITY, i64(start_segment_offset + row_count - block_id * D...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `both`

```
    }
    // train both centroids and residual product quantizer
    // step 1. train centroids
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `buffer_manager`

```
import :column_vector;
import :buffer_manager;
import :default_values;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ColumnDef`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ColumnID`

```
    const SegmentOffset start_segment_offset = base_rowid.segment_offset_;
    const ColumnID column_id = column_def->id();
    u64 embedding_count = ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ColumnMeta`

```
        BlockMeta block_meta(block_id, segment_meta);
        ColumnMeta column_meta(column_id, block_meta);
        ColumnVector column_vector;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ColumnVector`

```
        ColumnMeta column_meta(column_id, block_meta);
        ColumnVector column_vector;
        u32 block_row_count = std::min(DEFAULT_BLOCK_CAPACI...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ColumnVectorMode`

```
        Status status =
            NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `calculate`

```
        std::ostringstream oss;
        oss << "EMVBIndex::Train: Finish calculate residuals, time cost: "
            << std::chrono::duration_cast<s...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `calculation`

```
                                              const u32 top_k,            // step 3, final topk, refine score by residual pq
                         ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `call`

```
        }
        // call train
        Train(centroid_count, training_data.get(), training_embedding_num, 20);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `can`

```
    std::unique_lock lock(rw_mutex_);
    // only one thread can add doc to the index at the same time
    // step 1. doc - embedding info
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `candidate`

```

// the two thresholds are for every (query embedding, candidate embedding) pair
// candidate embeddings are centroids
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `candidates`

```
                                              const u32 query_embedding_num,
                                              const u32 centroid_nprobe, ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid`

```
    }
    // prepare centroid count
    const u64 sqrt_embedding_num = std::sqrt(embedding_count);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_count`

```
    const u64 sqrt_embedding_num = std::sqrt(embedding_count);
    const u64 centroid_count_before_8 = std::min<u64>(sqrt_embedding_num, embedding_cou...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_count_before_8`

```
    const u64 sqrt_embedding_num = std::sqrt(embedding_count);
    const u64 centroid_count_before_8 = std::min<u64>(sqrt_embedding_num, embedding_cou...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_data`

```
    {
        const f32 *centroid_data = centroids_data_.data();
        for (u32 i = 0; i < n_centroids_; ++i) {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_id`

```
    // step 2. assign to centroids
    const auto centroid_id_assignments = std::make_unique_for_overwrite<u32[]>(embedding_num);
    const auto resid...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_id_assignments`

```
    // step 2. assign to centroids
    const auto centroid_id_assignments = std::make_unique_for_overwrite<u32[]>(embedding_num);
    const auto resid...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_id_assignments_`

```
    }
    centroid_id_assignments_.PushBack(centroid_id_assignments.get(), centroid_id_assignments.get() + embedding_num);
    for (u32 i = 0; i < emb...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_id_assignments_snapshot`

```
    const auto doc_offsets_snapshot = doc_offsets_.GetData();
    const auto centroid_id_assignments_snapshot = centroid_id_assignments_.GetData();
  ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_norms_neg_half_`

```
    centroids_data_.resize(static_cast<u64>(n_centroids_) * embedding_dimension_);
    centroid_norms_neg_half_.resize(n_centroids_);
    centroids_to...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroid_nprobe`

```
                                                 const TxnTimeStamp begin_ts,
                                                 const u32 centroid_npro...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroids`

```
    }
    n_centroids_ = static_cast<u32>(centroid_count);
    const auto least_training_data_num = ExpectLeastTrainingDataNum();
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroids_data_`

```
    // allocate space for centroids
    centroids_data_.resize(static_cast<u64>(n_centroids_) * embedding_dimension_);
    centroid_norms_neg_half_.re...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroids_data_ptr`

```
            }
            const f32 *centroids_data_ptr = centroids_data_.data() + max_id * embedding_dimension_;
            for (u32 j = 0; j < embe...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroids_num`

```

void EMVBIndex::Train(const u32 centroids_num, const f32 *embedding_data, const u64 embedding_num, const u32 iter_cnt) {
    // set n_centroids_
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `centroids_to_docid_`

```
    centroid_norms_neg_half_.resize(n_centroids_);
    centroids_to_docid_ = std::make_unique<EMVBSharedVec<u32>[]>(n_centroids_);
    // check traini...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `check`

```
    n_centroids_ = centroids_num;
    // check n_centroids_
    if (((n_centroids_ % 8) != 0) || (n_centroids_ == 0)) {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `chrono`

```
void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) {...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `chunk_offset`

```
            }
            const auto [embedding_num, chunk_offset] = tensor_ptr[block_offset];
            embedding_count += embedding_num;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `class`

```

extern template class EMVBSharedVec<u32>;
extern template class EMVBSearch<32>;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import internal_types;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `column_id`

```
    const SegmentOffset start_segment_offset = base_rowid.segment_offset_;
    const ColumnID column_id = column_def->id();
    u64 embedding_count = ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :kv_store;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `column_vector`

```
import :infinity_exception;
import :column_vector;
import :buffer_manager;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `consistent`

```
    // template argument should be in ascending order
    // keep consistent with emvb_search.cpp
    return query_token_num_helper<32, 64, 96, 128, 1...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `const`

```

EMVBIndex::EMVBIndex(const u32 start_segment_offset,
                     const u32 embedding_dimension,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `constexpr`

```

constexpr u32 current_max_query_token_num = 256;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `copy_n`

```
                auto [raw_data, embedding_num] = column_vector.GetTensorRaw(block_offset);
                std::copy_n(reinterpret_cast<const f32 *>(r...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `cost`

```
        oss << "EMVBIndex::BuildEMVBIndex: Read segment data, total row count: " << row_count << ", total embedding count: " << embedding_count
      ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `count`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `cpp`

```
    // template argument should be in ascending order
    // keep consistent with emvb_search.cpp
    return query_token_num_helper<32, 64, 96, 128, 1...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `current_max_query_token_num`

```

constexpr u32 current_max_query_token_num = 256;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
        // read the segment to get total embedding count
        BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
        BlockOffset...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `DeSerialize`

```
template <typename T>
void DeSerialize(LocalFileHandle &file_handle, std::vector<T> &val) {
    u32 size = 0;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `data`

```

        const TensorT *tensor_ptr = reinterpret_cast<const TensorT *>(column_vector.data());
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `decltype`

```
    if (query_embedding_num <= I) {
        return GetQueryResultT<I>(query_ptr, query_embedding_num, std::forward<decltype(query_args)>(query_args).....
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `default_values`

```
import :buffer_manager;
import :default_values;
import :block_index;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `define`

```
    // move data
#define MOVE_MEMBER(member) member = std::move(other.member)
    MOVE_MEMBER(n_centroids_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `deque`

```
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedding_pos;
    {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `dist_ptr`

```
            u64 max_id = 0;
            const f32 *dist_ptr = dist_table.get() + i * n_centroids_;
            for (u32 k = 0; k < n_centroids_; ++k) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `dist_table`

```
        // distance: for every embedding, e * c - 0.5 * c^2, find max
        const auto dist_table = std::make_unique_for_overwrite<f32[]>(embedding_...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `distance`

```
import :mlas_matrix_multiply;
import :vector_distance;
import :emvb_product_quantization;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `doc`

```
    std::shared_lock lock(rw_mutex_);
    return n_docs_;
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `doc_lens_`

```
    const u32 old_total_embeddings = n_total_embeddings_;
    doc_lens_.PushBack(embedding_num);
    doc_offsets_.PushBack(old_total_embeddings);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `doc_lens_snapshot`

```
    const u32 n_docs = n_docs_.load(std::memory_order_acquire);
    const auto doc_lens_snapshot = doc_lens_.GetData();
    const auto doc_offsets_sna...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `doc_offsets_`

```
    doc_lens_.PushBack(embedding_num);
    doc_offsets_.PushBack(old_total_embeddings);
    // step 2. assign to centroids
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `doc_offsets_snapshot`

```
    const auto doc_lens_snapshot = doc_lens_.GetData();
    const auto doc_offsets_snapshot = doc_offsets_.GetData();
    const auto centroid_id_assig...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `duration`

```
        oss << "EMVBIndex::BuildEMVBIndex: Read segment data, total row count: " << row_count << ", total embedding count: " << embedding_count
      ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `duration_cast`

```
        oss << "EMVBIndex::BuildEMVBIndex: Read segment data, total row count: " << row_count << ", total embedding count: " << embedding_count
      ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## E

### `EMVBIndex`

```

EMVBIndex::EMVBIndex(const u32 start_segment_offset,
                     const u32 embedding_dimension,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `EMVBQueryResultType`

```
// return id: offset in the segment
EMVBQueryResultType EMVBIndex::SearchWithBitmask(const f32 *query_ptr,
                                           ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `EMVBSearch`

```
extern template class EMVBSharedVec<u32>;
extern template class EMVBSearch<32>;
extern template class EMVBSearch<64>;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `EMVBSharedVec`

```

extern template class EMVBSharedVec<u32>;
extern template class EMVBSearch<32>;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Embeddings`

```
            auto [raw_data, embedding_num] = column_vector.GetTensorRaw(block_offset);
            AddOneDocEmbeddings(reinterpret_cast<const f32 *>(r...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ExpectLeastTrainingDataNum`

```
    n_centroids_ = static_cast<u32>(centroid_count);
    const auto least_training_data_num = ExpectLeastTrainingDataNum();
    if (embedding_count < ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `element_num`

```

void Serialize(LocalFileHandle &file_handle, const EMVBSharedVec<u32> &val, const u32 expect_element_num) {
    const auto [shared_u32_ptr, size] = v...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `embedding`

```
EMVBIndex::EMVBIndex(const u32 start_segment_offset,
                     const u32 embedding_dimension,
                     const u32 residual_pq_su...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `embedding_count`

```
    const ColumnID column_id = column_def->id();
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedding_pos;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `embedding_data`

```

void EMVBIndex::Train(const u32 centroids_num, const f32 *embedding_data, const u64 embedding_num, const u32 iter_cnt) {
    // set n_centroids_
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `embedding_data_ptr`

```
        for (u64 i = 0; i < embedding_num; ++i) {
            const f32 *embedding_data_ptr = embedding_data + i * embedding_dimension_;
            f...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `embedding_dimension`

```
EMVBIndex::EMVBIndex(const u32 start_segment_offset,
                     const u32 embedding_dimension,
                     const u32 residual_pq_su...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `embedding_dimension_`

```
                     const u32 residual_pq_subspace_bits)
    : start_segment_offset_(start_segment_offset), embedding_dimension_(embedding_dimension)...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `embedding_num`

```
            }
            const auto [embedding_num, chunk_offset] = tensor_ptr[block_offset];
            embedding_count += embedding_num;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `embeddings`

```
    std::shared_lock lock(rw_mutex_);
    return n_total_embeddings_;
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `emplace_back`

```
            for (u32 j = 0; j < embedding_num; ++j) {
                all_embedding_pos.emplace_back(i, j);
            }
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `emvb_index`

```

module infinity_core:emvb_index.impl;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `emvb_product_quantization`

```
import :vector_distance;
import :emvb_product_quantization;
import :emvb_search;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `emvb_search`

```
import :emvb_product_quantization;
import :emvb_search;
import :kmeans_partition;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `error_msg`

```
        if (const SegmentID segment_id = segment_meta.segment_id(); segment_id != expected_segment_id) {
            const auto error_msg = fmt::forma...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `every`

```
    {
        // distance: for every embedding, e * c - 0.5 * c^2, find max
        const auto dist_table = std::make_unique_for_overwrite<f32[]>(embe...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `exceeds`

```
    if (centroid_count > std::numeric_limits<u32>::max()) {
        const auto error_msg = "EMVBIndex::BuildEMVBIndex: centroid_count exceeds u32 limi...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `execute`

```
    const auto centroid_id_assignments_snapshot = centroid_id_assignments_.GetData();
    // execute search
    EMVBSearch<FIXED_QUERY_TOKEN_NUM> sear...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `exhaustive`

```
// unqualified pairs will not be scored
// but if nothing is left, an exhaustive search will be performed

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `expect`

```
    {
        const SegmentID expected_segment_id = base_rowid.segment_id_;
        if (const SegmentID segment_id = segment_meta.segment_id(); segmen...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `expect_element_num`

```

void Serialize(LocalFileHandle &file_handle, const EMVBSharedVec<u32> &val, const u32 expect_element_num) {
    const auto [shared_u32_ptr, size] = v...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `expected_segment_id`

```
    {
        const SegmentID expected_segment_id = base_rowid.segment_id_;
        if (const SegmentID segment_id = segment_meta.segment_id(); segmen...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `extend`

```
EMVBQueryResultType EMVBIndex::GetQueryResultT(const f32 *query_ptr, const u32 query_embedding_num, auto &&...query_args) const {
    std::unique_ptr<...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `extended_query_ptr`

```
EMVBQueryResultType EMVBIndex::GetQueryResultT(const f32 *query_ptr, const u32 query_embedding_num, auto &&...query_args) const {
    std::unique_ptr<...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `extern`

```

extern template class EMVBSharedVec<u32>;
extern template class EMVBSearch<32>;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## F

### `FIXED_QUERY_TOKEN_NUM`

```
    error_msg += fmt::format(" Embeddings after {} will not be used for search.", current_max_query_token_num);
    error_msg += " Please Add instanti...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Finish`

```
        std::ostringstream oss;
        oss << "EMVBIndex::Train: Finish train centroids, time cost: "
            << std::chrono::duration_cast<std::...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `f32`

```
        const auto training_embedding_num = std::min<u64>(embedding_count, 8ul * least_training_data_num);
        const auto training_data = std::mak...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `failed`

```
        if (!status.ok()) {
            UnrecoverableError("EMVBIndex::BuildEMVBIndex: GetColumnVector failed!");
        }
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `file_handle`

```
template <typename T>
void Serialize(LocalFileHandle &file_handle, const std::vector<T> &val) {
    const u32 size = val.size();
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `fill_n`

```
        std::copy_n(query_ptr, query_embedding_num * embedding_dimension_, extended_query_ptr.get());
        std::fill_n(extended_query_ptr.get() + q...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `final`

```
    product_quantizer_->AddEmbeddings(residuals.get(), embedding_num);
    // finally, update count
    n_total_embeddings_ += embedding_num;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `finally`

```
    product_quantizer_->AddEmbeddings(residuals.get(), embedding_num);
    // finally, update count
    n_total_embeddings_ += embedding_num;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `find`

```
    {
        // distance: for every embedding, e * c - 0.5 * c^2, find max
        const auto dist_table = std::make_unique_for_overwrite<f32[]>(embe...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `first`

```
                                                 const u32 centroid_nprobe,
                                                 const f32 threshold_first...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `float`

```
        oss << "EMVBIndex::BuildEMVBIndex: Read segment data, total row count: " << row_count << ", total embedding count: " << embedding_count
      ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `fmt`

```
        if (const SegmentID segment_id = segment_meta.segment_id(); segment_id != expected_segment_id) {
            const auto error_msg = fmt::forma...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `format`

```
        if (const SegmentID segment_id = segment_meta.segment_id(); segment_id != expected_segment_id) {
            const auto error_msg = fmt::forma...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `forward`

```
    if (query_embedding_num <= I) {
        return GetQueryResultT<I>(query_ptr, query_embedding_num, std::forward<decltype(query_args)>(query_args).....
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `from`

```

// return id: offset from start_segment_offset_
EMVBQueryResultType EMVBIndex::GetQueryResult(const f32 *query_ptr,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## G

### `GetColumnVector`

```
        Status status =
            NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `GetData`

```
    const u32 n_docs = n_docs_.load(std::memory_order_acquire);
    const auto doc_lens_snapshot = doc_lens_.GetData();
    const auto doc_offsets_sna...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `GetDocNum`

```

u32 EMVBIndex::GetDocNum() const {
    std::shared_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `GetEMVBOPQ`

```
    // now always use OPQ
    product_quantizer_ = GetEMVBOPQ(residual_pq_subspace_num, residual_pq_subspace_bits, embedding_dimension);
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `GetKMeansCentroids`

```
        const auto result_centroid_num =
            GetKMeansCentroids(MetricType::kMetricL2, embedding_dimension_, embedding_num, embedding_data, ce...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `GetQueryResult`

```
// return id: offset from start_segment_offset_
EMVBQueryResultType EMVBIndex::GetQueryResult(const f32 *query_ptr,
                                  ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `GetQueryResultT`

```
    if (query_embedding_num <= I) {
        return GetQueryResultT<I>(query_ptr, query_embedding_num, std::forward<decltype(query_args)>(query_args).....
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `GetTensorRaw`

```
                }
                auto [raw_data, embedding_num] = column_vector.GetTensorRaw(block_offset);
                std::copy_n(reinterpret_c...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `GetTotalEmbeddingNum`

```

u32 EMVBIndex::GetTotalEmbeddingNum() const {
    std::shared_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `gen`

```
            std::random_device rd;
            std::mt19937 gen(rd());
            std::ranges::sample(all_embedding_pos, std::back_inserter(sample_re...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `get`

```
    {
        // read the segment to get total embedding count
        BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `get_column_def`

```
        Status status =
            NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `got`

```
        if (const SegmentID segment_id = segment_meta.segment_id(); segment_id != expected_segment_id) {
            const auto error_msg = fmt::forma...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `greater`

```
    if (embedding_num == 0) {
        const auto error_msg = "EMVBIndex::AddOneDocEmbeddings: embedding_num must be greater than 0.";
        Unrecove...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## H

### `high_resolution_clock`

```
void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) {...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `hit`

```
                                              const f32 threshold_first,  // step 1, threshold for query - centroid score
                            ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `i64`

```
        ColumnVector column_vector;
        u32 block_row_count = std::min(DEFAULT_BLOCK_CAPACITY, i64(start_segment_offset + row_count - block_id * D...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `import`

```

import :emvb_index;
import :mlas_matrix_multiply;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `index`

```

module infinity_core:emvb_index.impl;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `index_base`

```
import :kmeans_partition;
import :index_base;
import :status;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:emvb_index.impl;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:emvb_index.impl;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :column_vector;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `info`

```
    // only one thread can add doc to the index at the same time
    // step 1. doc - embedding info
    const u32 old_doc_num = n_docs_;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `instantiation`

```
    error_msg += fmt::format(" Embeddings after {} will not be used for search.", current_max_query_token_num);
    error_msg += " Please Add instanti...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `instead`

```
        const auto error_msg =
            fmt::format("EMVBIndex::BuildEMVBIndex: embedding_count must be at least {}, got {} instead.", least_traini...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `internal_types`

```
import column_def;
import internal_types;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `iter_cnt`

```

void EMVBIndex::Train(const u32 centroids_num, const f32 *embedding_data, const u64 embedding_num, const u32 iter_cnt) {
    // set n_centroids_
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `KMeans`

```
        const auto result_centroid_num =
            GetKMeansCentroids(MetricType::kMetricL2, embedding_dimension_, embedding_num, embedding_data, ce...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `keep`

```
    // template argument should be in ascending order
    // keep consistent with emvb_search.cpp
    return query_token_num_helper<32, 64, 96, 128, 1...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `kmeans_partition`

```
import :emvb_search;
import :kmeans_partition;
import :index_base;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `kv_store`

```
import :column_meta;
import :kv_store;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## L

### `L2NormSquare`

```
        for (u32 i = 0; i < n_centroids_; ++i) {
            centroid_norms_neg_half_[i] = -0.5f * L2NormSquare<f32, f32, u32>(centroid_data, embeddin...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `LOG_ERROR`

```
        const auto error_msg = "EMVBIndex::BuildEMVBIndex: centroid_count exceeds u32 limit!";
        LOG_ERROR(error_msg);
        UnrecoverableErro...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `LOG_INFO`

```
            << ", total time cost: " << std::chrono::duration_cast<std::chrono::duration<float, std::milli>>(time_1 - time_0);
        LOG_INFO(std::m...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `LOG_TRACE`

```
        }
        LOG_TRACE(fmt::format("EMVBIndex::Train: KMeans got {} centroids.", result_centroid_num));
    }
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Load`

```
    // read product quantizer
    product_quantizer_->Load(file_handle);
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `LocalFileHandle`

```
template <typename T>
void Serialize(LocalFileHandle &file_handle, const std::vector<T> &val) {
    const u32 size = val.size();
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `least`

```
    n_centroids_ = static_cast<u32>(centroid_count);
    const auto least_training_data_num = ExpectLeastTrainingDataNum();
    if (embedding_count < ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `least_num`

```
    // check training data num
    if (const auto least_num = ExpectLeastTrainingDataNum(); embedding_num < least_num) {
        const auto error_msg ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `least_training_data_num`

```
    n_centroids_ = static_cast<u32>(centroid_count);
    const auto least_training_data_num = ExpectLeastTrainingDataNum();
    if (embedding_count < ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `left`

```
// unqualified pairs will not be scored
// but if nothing is left, an exhaustive search will be performed

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `load`

```
    // access snapshot of index data
    const u32 n_docs = n_docs_.load(std::memory_order_acquire);
    const auto doc_lens_snapshot = doc_lens_.GetD...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `lock`

```
import :default_values;
import :block_index;
import :new_catalog;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `lowest`

```
            f32 *output_ptr = residuals.get() + i * embedding_dimension_;
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
     ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## M

### `MOVE_MEMBER`

```
    // move data
#define MOVE_MEMBER(member) member = std::move(other.member)
    MOVE_MEMBER(n_centroids_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `MetricType`

```
        const auto result_centroid_num =
            GetKMeansCentroids(MetricType::kMetricL2, embedding_dimension_, embedding_num, embedding_data, ce...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `make_unique`

```
        const auto training_embedding_num = std::min<u64>(embedding_count, 8ul * least_training_data_num);
        const auto training_data = std::mak...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
        const auto training_embedding_num = std::min<u64>(embedding_count, 8ul * least_training_data_num);
        const auto training_data = std::mak...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `max`

```
    // prepare training data
    if (centroid_count > std::numeric_limits<u32>::max()) {
        const auto error_msg = "EMVBIndex::BuildEMVBIndex: ce...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `max_id`

```
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
            u64 max_id = 0;
            const f32 *dist_ptr = dist_table.get() ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `max_neg_distance`

```
            f32 *output_ptr = residuals.get() + i * embedding_dimension_;
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
     ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `maxsim`

```
                                              const u32 top_k,            // step 3, final topk, refine score by residual pq
                         ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `member`

```
    // move data
#define MOVE_MEMBER(member) member = std::move(other.member)
    MOVE_MEMBER(n_centroids_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `memory_order_acquire`

```
    // access snapshot of index data
    const u32 n_docs = n_docs_.load(std::memory_order_acquire);
    const auto doc_lens_snapshot = doc_lens_.GetD...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `milli`

```
        oss << "EMVBIndex::BuildEMVBIndex: Read segment data, total row count: " << row_count << ", total embedding count: " << embedding_count
      ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `min`

```
        ColumnVector column_vector;
        u32 block_row_count = std::min(DEFAULT_BLOCK_CAPACITY, i64(start_segment_offset + row_count - block_id * D...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `mismatch`

```
        if (const SegmentID segment_id = segment_meta.segment_id(); segment_id != expected_segment_id) {
            const auto error_msg = fmt::forma...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `mlas_matrix_multiply`

```
import :emvb_index;
import :mlas_matrix_multiply;
import :vector_distance;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `module`

```

module infinity_core:emvb_index.impl;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `move`

```
            << ", total time cost: " << std::chrono::duration_cast<std::chrono::duration<float, std::milli>>(time_1 - time_0);
        LOG_INFO(std::m...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `mt19937`

```
            std::random_device rd;
            std::mt19937 gen(rd());
            std::ranges::sample(all_embedding_pos, std::back_inserter(sample_re...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `multiple`

```
    if (((n_centroids_ % 8) != 0) || (n_centroids_ == 0)) {
        const auto error_msg = fmt::format("EMVBIndex::Train: n_centroids_ must be a multi...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `must`

```
        const auto error_msg =
            fmt::format("EMVBIndex::BuildEMVBIndex: embedding_count must be at least {}, got {} instead.", least_traini...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## N

### `NewCatalog`

```
        Status status =
            NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `n_centroids_`

```
    }
    n_centroids_ = static_cast<u32>(centroid_count);
    const auto least_training_data_num = ExpectLeastTrainingDataNum();
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `n_doc_to_score`

```
                                                 const f32 threshold_first,
                                                 const u32 n_doc_to_score,...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `n_docs`

```
    std::shared_lock lock(rw_mutex_);
    return n_docs_;
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `n_docs_`

```
    std::shared_lock lock(rw_mutex_);
    return n_docs_;
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `n_total_embeddings_`

```
    std::shared_lock lock(rw_mutex_);
    return n_total_embeddings_;
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `nearest`

```
                                              const u32 n_doc_to_score,   // topn by centroids hit count
                                             ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `need`

```

// need embedding num:
// 1. (32 ~ 256) * n_centroids_ for centroids
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `neg_distance`

```
            f32 *output_ptr = residuals.get() + i * embedding_dimension_;
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
     ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `new_block_id`

```
                block_offset = new_segment_offset % DEFAULT_BLOCK_CAPACITY;
                if (const BlockID new_block_id = new_segment_offset / DEFA...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `new_catalog`

```
import :block_index;
import :new_catalog;
import :segment_meta;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `new_segment_offset`

```
            {
                const SegmentOffset new_segment_offset = start_segment_offset + i;
                block_offset = new_segment_offset % D...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `nothing`

```
// unqualified pairs will not be scored
// but if nothing is left, an exhaustive search will be performed

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `now`

```
      residual_pq_subspace_bits_(residual_pq_subspace_bits) {
    // now always use OPQ
    product_quantizer_ = GetEMVBOPQ(residual_pq_subspace_num, ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `num`

```
                     const u32 embedding_dimension,
                     const u32 residual_pq_subspace_num,
                     const u32 residual_p...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `numeric_limits`

```
    // prepare training data
    if (centroid_count > std::numeric_limits<u32>::max()) {
        const auto error_msg = "EMVBIndex::BuildEMVBIndex: ce...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## O

### `OPQ`

```
      residual_pq_subspace_bits_(residual_pq_subspace_bits) {
    // now always use OPQ
    product_quantizer_ = GetEMVBOPQ(residual_pq_subspace_num, ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `offset`

```

EMVBIndex::EMVBIndex(const u32 start_segment_offset,
                     const u32 embedding_dimension,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `old_doc_num`

```
    // step 1. doc - embedding info
    const u32 old_doc_num = n_docs_;
    const u32 old_total_embeddings = n_total_embeddings_;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `old_size`

```
void DeSerialize(LocalFileHandle &file_handle, EMVBSharedVec<u32> &val, const u32 expect_element_num) {
    if (const auto [_, old_size] = val.GetData...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `old_total_embeddings`

```
    const u32 old_doc_num = n_docs_;
    const u32 old_total_embeddings = n_total_embeddings_;
    doc_lens_.PushBack(embedding_num);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `one`

```
    std::unique_lock lock(rw_mutex_);
    // only one thread can add doc to the index at the same time
    // step 1. doc - embedding info
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `only`

```
    std::unique_lock lock(rw_mutex_);
    // only one thread can add doc to the index at the same time
    // step 1. doc - embedding info
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `operator`

```

EMVBIndex &EMVBIndex::operator=(EMVBIndex &&other) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `order`

```
                                                 const f32 threshold_final) const {
    // template argument should be in ascending order
    // keep ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `oss`

```
    {
        std::ostringstream oss;
        oss << "EMVBIndex::BuildEMVBIndex: Read segment data, total row count: " << row_count << ", total embedd...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ostringstream`

```
    {
        std::ostringstream oss;
        oss << "EMVBIndex::BuildEMVBIndex: Read segment data, total row count: " << row_count << ", total embedd...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `other`

```

EMVBIndex &EMVBIndex::operator=(EMVBIndex &&other) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `other_n_docs`

```
    MOVE_MEMBER(centroid_norms_neg_half_);
    const u32 other_n_docs = other.n_docs_;
    n_docs_ = other_n_docs;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `out_second_stage`

```
                                                 const u32 n_doc_to_score,
                                                 const u32 out_second_stage...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `output_ptr`

```
            const f32 *embedding_data_ptr = embedding_data + i * embedding_dimension_;
            f32 *output_ptr = residuals.get() + i * embedding_d...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## P

### `Please`

```
    error_msg += fmt::format(" Embeddings after {} will not be used for search.", current_max_query_token_num);
    error_msg += " Please Add instanti...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Prepare`

```
            std::ostringstream oss;
            oss << "EMVBIndex::BuildEMVBIndex: Prepare training data, training embedding num: " << training_embedd...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `PushBack`

```
    const u32 old_total_embeddings = n_total_embeddings_;
    doc_lens_.PushBack(embedding_num);
    doc_offsets_.PushBack(old_total_embeddings);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `PushBackIfDifferentFromLast`

```
        const u32 centroid_id = centroid_id_assignments[i];
        centroids_to_docid_[centroid_id].PushBackIfDifferentFromLast(old_doc_num);
    }
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `pair`

```
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedding_pos;
    {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `pairs`

```
// candidate embeddings are centroids
// unqualified pairs will not be scored
// but if nothing is left, an exhaustive search will be performed
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `performed`

```
// unqualified pairs will not be scored
// but if nothing is left, an exhaustive search will be performed

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `prepare`

```
    }
    // prepare centroid count
    const u64 sqrt_embedding_num = std::sqrt(embedding_count);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `product`

```
import :vector_distance;
import :emvb_product_quantization;
import :emvb_search;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `product_quantizer_`

```
    // now always use OPQ
    product_quantizer_ = GetEMVBOPQ(residual_pq_subspace_num, residual_pq_subspace_bits, embedding_dimension);
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## Q

### `quantizer`

```
    // now always use OPQ
    product_quantizer_ = GetEMVBOPQ(residual_pq_subspace_num, residual_pq_subspace_bits, embedding_dimension);
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `query`

```
// return id: offset in the segment
EMVBQueryResultType EMVBIndex::SearchWithBitmask(const f32 *query_ptr,
                                           ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `query_args`

```
template <u32 I, u32... J>
EMVBQueryResultType EMVBIndex::query_token_num_helper(const f32 *query_ptr, u32 query_embedding_num, auto &&...query_args) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `query_embedding_num`

```
EMVBQueryResultType EMVBIndex::SearchWithBitmask(const f32 *query_ptr,
                                                 const u32 query_embedding_num,...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `query_ptr`

```
// return id: offset in the segment
EMVBQueryResultType EMVBIndex::SearchWithBitmask(const f32 *query_ptr,
                                           ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `query_ptr_to_use`

```
    std::unique_ptr<f32[]> extended_query_ptr;
    const f32 *query_ptr_to_use = query_ptr;
    // extend query to FIXED_QUERY_TOKEN_NUM
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `query_token_num_helper`

```
    // keep consistent with emvb_search.cpp
    return query_token_num_helper<32, 64, 96, 128, 160, 192, 224, 256>(query_ptr,
                        ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## R

### `Read`

```
        Status status =
            NewCatalog::GetColumnVector(column_meta, column_meta.get_column_def(), block_row_count, ColumnVectorMode::kReadOnl...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ReadIndexInner`

```

void EMVBIndex::ReadIndexInner(LocalFileHandle &file_handle) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `RowID`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `random_device`

```
            sample_result.reserve(training_embedding_num);
            std::random_device rd;
            std::mt19937 gen(rd());
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `ranges`

```
            std::mt19937 gen(rd());
            std::ranges::sample(all_embedding_pos, std::back_inserter(sample_result), training_embedding_num, gen)...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `raw_data`

```
                }
                auto [raw_data, embedding_num] = column_vector.GetTensorRaw(block_offset);
                std::copy_n(reinterpret_c...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `read`

```
    {
        // read the segment to get total embedding count
        BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `reduce`

```
                                              const u32 top_k,            // step 3, final topk, refine score by residual pq
                         ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `refine`

```
                                              const u32 out_second_stage, // step 2, topn, use nearest centroid score as embedding score
             ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `reinterpret_cast`

```

        const TensorT *tensor_ptr = reinterpret_cast<const TensorT *>(column_vector.data());
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `residual`

```
                     const u32 embedding_dimension,
                     const u32 residual_pq_subspace_num,
                     const u32 residual_p...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `residual_pq_subspace_bits`

```
                     const u32 residual_pq_subspace_num,
                     const u32 residual_pq_subspace_bits)
    : start_segment_offset_(start_s...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `residual_pq_subspace_bits_`

```
    : start_segment_offset_(start_segment_offset), embedding_dimension_(embedding_dimension), residual_pq_subspace_num_(residual_pq_subspace_num),
   ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `residual_pq_subspace_num`

```
                     const u32 embedding_dimension,
                     const u32 residual_pq_subspace_num,
                     const u32 residual_p...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `residual_pq_subspace_num_`

```
                     const u32 residual_pq_subspace_bits)
    : start_segment_offset_(start_segment_offset), embedding_dimension_(embedding_dimension)...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `residuals`

```
    }
    // step 2. get residuals
    const auto residuals = std::make_unique_for_overwrite<f32[]>(embedding_num * embedding_dimension_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `resize`

```
    // allocate space for centroids
    centroids_data_.resize(static_cast<u64>(n_centroids_) * embedding_dimension_);
    centroid_norms_neg_half_.re...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `result_centroid_num`

```
    {
        const auto result_centroid_num =
            GetKMeansCentroids(MetricType::kMetricL2, embedding_dimension_, embedding_num, embedding_da...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `return`

```
    std::shared_lock lock(rw_mutex_);
    return n_docs_;
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `row`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `row_count`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `rw_mutex_`

```
u32 EMVBIndex::GetDocNum() const {
    std::shared_lock lock(rw_mutex_);
    return n_docs_;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## S

### `Save`

```

void EMVBIndex::SaveIndexInner(LocalFileHandle &file_handle) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `SaveIndexInner`

```

void EMVBIndex::SaveIndexInner(LocalFileHandle &file_handle) {
    std::unique_lock lock(rw_mutex_);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `SearchWithBitmask`

```
// return id: offset in the segment
EMVBQueryResultType EMVBIndex::SearchWithBitmask(const f32 *query_ptr,
                                           ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `SegmentID`

```
    {
        const SegmentID expected_segment_id = base_rowid.segment_id_;
        if (const SegmentID segment_id = segment_meta.segment_id(); segmen...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `SegmentMeta`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `SegmentOffset`

```
    }
    const SegmentOffset start_segment_offset = base_rowid.segment_offset_;
    const ColumnID column_id = column_def->id();
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Serialize`

```
template <typename T>
void Serialize(LocalFileHandle &file_handle, const std::vector<T> &val) {
    const u32 size = val.size();
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Status`

```
        u32 block_row_count = std::min(DEFAULT_BLOCK_CAPACITY, i64(start_segment_offset + row_count - block_id * DEFAULT_BLOCK_CAPACITY));
        Sta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `same`

```
    std::unique_lock lock(rw_mutex_);
    // only one thread can add doc to the index at the same time
    // step 1. doc - embedding info
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `sample`

```
        {
            std::vector<std::pair<u32, u32>> sample_result;
            sample_result.reserve(training_embedding_num);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `sample_id`

```
            for (u64 i = 0; i < training_embedding_num; ++i) {
                const auto [sample_row, sample_id] = sample_result[i];
                ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `sample_result`

```
        {
            std::vector<std::pair<u32, u32>> sample_result;
            sample_result.reserve(training_embedding_num);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `sample_row`

```
            for (u64 i = 0; i < training_embedding_num; ++i) {
                const auto [sample_row, sample_id] = sample_result[i];
                ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `samples`

```
            if (sample_result.size() != training_embedding_num) {
                const auto error_msg = fmt::format("EMVBIndex::BuildEMVBIndex: sampl...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `score`

```
                                                 const f32 threshold_first,
                                                 const u32 n_doc_to_score,...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `scored`

```
// candidate embeddings are centroids
// unqualified pairs will not be scored
// but if nothing is left, an exhaustive search will be performed
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `search`

```
import :emvb_product_quantization;
import :emvb_search;
import :kmeans_partition;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `search_helper`

```
    // execute search
    EMVBSearch<FIXED_QUERY_TOKEN_NUM> search_helper(embedding_dimension_,
                                                    n_...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `segment`

```
import :new_catalog;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `segment_id`

```
    {
        const SegmentID expected_segment_id = base_rowid.segment_id_;
        if (const SegmentID segment_id = segment_meta.segment_id(); segmen...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `segment_id_`

```
    {
        const SegmentID expected_segment_id = base_rowid.segment_id_;
        if (const SegmentID segment_id = segment_meta.segment_id(); segmen...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `segment_meta`

```
import :new_catalog;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `segment_offset_`

```
                     const u32 residual_pq_subspace_bits)
    : start_segment_offset_(start_segment_offset), embedding_dimension_(embedding_dimension)...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `set`

```

EMVBIndex::EMVBIndex(const u32 start_segment_offset,
                     const u32 embedding_dimension,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `shared_lock`

```
u32 EMVBIndex::GetDocNum() const {
    std::shared_lock lock(rw_mutex_);
    return n_docs_;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `shared_ptr`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `shared_u32_ptr`

```
void Serialize(LocalFileHandle &file_handle, const EMVBSharedVec<u32> &val, const u32 expect_element_num) {
    const auto [shared_u32_ptr, size] = va...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `should`

```
                                                 const f32 threshold_final) const {
    // template argument should be in ascending order
    // keep ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `size`

```
            std::ranges::sample(all_embedding_pos, std::back_inserter(sample_result), training_embedding_num, gen);
            if (sample_result.size...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `sizeof`

```
    const u32 size = val.size();
    file_handle.Append(&size, sizeof(size));
    file_handle.Append(val.data(), size * sizeof(T));
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `snapshot`

```
    }
    // access snapshot of index data
    const u32 n_docs = n_docs_.load(std::memory_order_acquire);
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `sqrt`

```
    // prepare centroid count
    const u64 sqrt_embedding_num = std::sqrt(embedding_count);
    const u64 centroid_count_before_8 = std::min<u64>(sqr...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `sqrt_embedding_num`

```
    // prepare centroid count
    const u64 sqrt_embedding_num = std::sqrt(embedding_count);
    const u64 centroid_count_before_8 = std::min<u64>(sqr...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `start_segment_offset`

```

EMVBIndex::EMVBIndex(const u32 start_segment_offset,
                     const u32 embedding_dimension,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `start_segment_offset_`

```
                     const u32 residual_pq_subspace_bits)
    : start_segment_offset_(start_segment_offset), embedding_dimension_(embedding_dimension)...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `static_cast`

```
    }
    n_centroids_ = static_cast<u32>(centroid_count);
    const auto least_training_data_num = ExpectLeastTrainingDataNum();
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `status`

```
import :index_base;
import :status;
import :logger;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `step`

```
    // train both centroids and residual product quantizer
    // step 1. train centroids
    const auto time_0 = std::chrono::high_resolution_clock::...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## T

### `TensorT`

```

        const TensorT *tensor_ptr = reinterpret_cast<const TensorT *>(column_vector.data());
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `Train`

```
    n_centroids_ = static_cast<u32>(centroid_count);
    const auto least_training_data_num = ExpectLeastTrainingDataNum();
    if (embedding_count < ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                                                 const BlockIndex *block_index,
                                                 const TxnTimeStamp be...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `template`

```

extern template class EMVBSharedVec<u32>;
extern template class EMVBSearch<32>;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `tensor_ptr`

```

        const TensorT *tensor_ptr = reinterpret_cast<const TensorT *>(column_vector.data());
        for (u32 i = 0; i < row_count; ++i) {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `than`

```
    if (embedding_num == 0) {
        const auto error_msg = "EMVBIndex::AddOneDocEmbeddings: embedding_num must be greater than 0.";
        Unrecove...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `thread`

```
    std::unique_lock lock(rw_mutex_);
    // only one thread can add doc to the index at the same time
    // step 1. doc - embedding info
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `threshold`

```
                                                 const u32 centroid_nprobe,
                                                 const f32 threshold_first...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `threshold_final`

```
                                                 const u32 out_second_stage,
                                                 const f32 threshold_fina...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `threshold_first`

```
                                                 const u32 centroid_nprobe,
                                                 const f32 threshold_first...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `thresholds`

```

// the two thresholds are for every (query embedding, candidate embedding) pair
// candidate embeddings are centroids
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `time`

```
void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) {...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `time_0`

```
void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) {...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `time_1`

```
    }
    const auto time_1 = std::chrono::high_resolution_clock::now();
    {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `time_2`

```
        }
        const auto time_2 = std::chrono::high_resolution_clock::now();
        {
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `time_3`

```
        Train(centroid_count, training_data.get(), training_embedding_num, 20);
        const auto time_3 = std::chrono::high_resolution_clock::now();...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `time_4`

```
    {
        const auto time_4 = std::chrono::high_resolution_clock::now();
        BlockID block_id = start_segment_offset / DEFAULT_BLOCK_CAPACITY;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `time_5`

```
        {
            const auto time_5 = std::chrono::high_resolution_clock::now();
            const auto total_add_time = std::chrono::duration_cas...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `tmp_buffer`

```
    }
    const auto tmp_buffer = std::make_unique_for_overwrite<u32[]>(expect_element_num);
    file_handle.Read(tmp_buffer.get(), expect_element_num...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `tmp_u32`

```
        // check start_segment_offset_, embedding_dimension_, residual_pq_subspace_num_, residual_pq_subspace_bits_
        u32 tmp_u32 = 0;
        f...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `top_k`

```
                                              const u32 out_second_stage, // step 2, topn, use nearest centroid score as embedding score
             ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `top_n`

```
                                                 const u32 query_embedding_num,
                                                 const u32 top_n,
    ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `topk`

```
                                              const u32 out_second_stage, // step 2, topn, use nearest centroid score as embedding score
             ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `topn`

```
                                              const f32 threshold_first,  // step 1, threshold for query - centroid score
                            ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `total`

```
    std::shared_lock lock(rw_mutex_);
    return n_total_embeddings_;
}
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `total_add_time`

```
            const auto time_5 = std::chrono::high_resolution_clock::now();
            const auto total_add_time = std::chrono::duration_cast<std::chr...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `train`

```
    const u64 centroid_count = (centroid_count_before_8 + 7ul) & (~(7ul));
    // prepare training data
    if (centroid_count > std::numeric_limits<u...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `training`

```
    const u64 centroid_count = (centroid_count_before_8 + 7ul) & (~(7ul));
    // prepare training data
    if (centroid_count > std::numeric_limits<u...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `training_data`

```
    n_centroids_ = static_cast<u32>(centroid_count);
    const auto least_training_data_num = ExpectLeastTrainingDataNum();
    if (embedding_count < ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `training_embedding_num`

```
    {
        const auto training_embedding_num = std::min<u64>(embedding_count, 8ul * least_training_data_num);
        const auto training_data = st...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `two`

```

// the two thresholds are for every (query embedding, candidate embedding) pair
// candidate embeddings are centroids
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `typename`

```

template <typename>
EMVBQueryResultType EMVBIndex::query_token_num_helper(const f32 *query_ptr, u32 query_embedding_num, auto &&...query_args) const ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `UnrecoverableError`

```
            const auto error_msg = fmt::format("EMVBIndex::BuildEMVBIndex: segment_id mismatch: expect {}, got {}.", expected_segment_id, segment_id);...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `u32`

```

extern template class EMVBSharedVec<u32>;
extern template class EMVBSearch<32>;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `u64`

```
    const ColumnID column_id = column_def->id();
    u64 embedding_count = 0;
    std::deque<std::pair<u32, u32>> all_embedding_pos;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `unique_lock`

```
    }
    std::unique_lock lock(rw_mutex_);
    // only one thread can add doc to the index at the same time
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `unique_ptr`

```
EMVBQueryResultType EMVBIndex::GetQueryResultT(const f32 *query_ptr, const u32 query_embedding_num, auto &&...query_args) const {
    std::unique_ptr<...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `unqualified`

```
// candidate embeddings are centroids
// unqualified pairs will not be scored
// but if nothing is left, an exhaustive search will be performed
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `update`

```
    product_quantizer_->AddEmbeddings(residuals.get(), embedding_num);
    // finally, update count
    n_total_embeddings_ += embedding_num;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `used`

```
                                 query_embedding_num);
    error_msg += fmt::format(" Embeddings after {} will not be used for search.", current_max_q...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `val`

```
import :buffer_manager;
import :default_values;
import :block_index;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `vals`

```
    std::unique_lock lock(rw_mutex_);
    // check const vals
    if (start_segment_offset_ != other.start_segment_offset_ || embedding_dimension_ != ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `value`

```
import :buffer_manager;
import :default_values;
import :block_index;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `vector`

```
import :mlas_matrix_multiply;
import :vector_distance;
import :emvb_product_quantization;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `vector_distance`

```
import :mlas_matrix_multiply;
import :vector_distance;
import :emvb_product_quantization;
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `void`

```

void EMVBIndex::BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def) ...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `will`

```
// candidate embeddings are centroids
// unqualified pairs will not be scored
// but if nothing is left, an exhaustive search will be performed
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `write`

```
        const auto training_embedding_num = std::min<u64>(embedding_count, 8ul * least_training_data_num);
        const auto training_data = std::mak...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
