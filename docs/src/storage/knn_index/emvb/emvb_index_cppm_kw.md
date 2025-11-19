# Keywords Index: emvb_index.cppm

**Source:** `src/storage/knn_index/emvb/emvb_index.cppm`
**Total Keywords:** 241

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `AddOneDocEmbeddings`

```

    void AddOneDocEmbeddings(const f32 *embedding_data, u32 embedding_num);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `after`

```
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() before use
// after training, the index is append only
export class EMV...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `all`

```
    EMVBSharedVec<u32> doc_lens_;                              // array of document lengths
    EMVBSharedVec<u32> doc_offsets_;                      ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `append`

```
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() before use
// after training, the index is append only
export class EMV...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `array`

```
    u32 n_total_embeddings_ = 0;                               // number of embeddings in the entire collection
    EMVBSharedVec<u32> doc_lens_;     ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `assignments`

```
    EMVBSharedVec<u32> doc_offsets_;                           // start offsets of each document in all the embeddings
    EMVBSharedVec<u32> centroid...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `atomic_uint32_t`

```
    std::vector<f32> centroid_norms_neg_half_;                 // (-0.5 * norm) for each centroid
    std::atomic_uint32_t n_docs_ = 0;               ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `auto`

```
    template <u32 I, u32... J>
    EMVBQueryResultType query_token_num_helper(const f32 *query_ptr, u32 query_embedding_num, auto &&...query_args) con...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `Bitmask`

```
    // return id: offset in the segment
    EMVBQueryResultType SearchWithBitmask(const f32 *query_ptr,
                                          u32 ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `BlockIndex`

```
class BufferManager;
struct BlockIndex;
class NewTxn;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `BufferManager`

```
class LocalFileHandle;
class BufferManager;
struct BlockIndex;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `BuildEMVBIndex`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `base_rowid`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `before`

```
// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befor...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `begin_ts`

```
                                          const BlockIndex *block_index,
                                          TxnTimeStamp begin_ts,
            ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `belonging`

```
    EMVBSharedVec<u32> centroid_id_assignments_;               // centroid id assignments for each embedding
    std::unique_ptr<EMVBSharedVec<u32>[]>...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `bitmask`

```
                                          u32 top_n,
                                          Bitmask &bitmask,
                                     ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `bits`

```
    const u32 residual_pq_subspace_num_ = 0;                   // number of subspaces in the residual product quantizer
    const u32 residual_pq_subs...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `block_index`

```
                                          Bitmask &bitmask,
                                          const BlockIndex *block_index,
                 ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `ColumnDef`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `calculation`

```
                                       u32 top_k,            // step 3, final topk, refine score by residual pq
                                      ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `candidate`

```
    // return id: offset from start_segment_offset_
    // the two thresholds are for every (query embedding, candidate embedding) pair
    // candida...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `candidates`

```
                                       u32 query_embedding_num,
                                       u32 centroid_nprobe,  // step 1, centroid candi...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `centroid`

```

// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befo...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `centroid_id_assignments_`

```
    EMVBSharedVec<u32> doc_offsets_;                           // start offsets of each document in all the embeddings
    EMVBSharedVec<u32> centroid...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `centroid_norms_neg_half_`

```
    std::vector<f32> centroids_data_;                          // centroids data
    std::vector<f32> centroid_norms_neg_half_;                 // (-0...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `centroid_nprobe`

```
                                          TxnTimeStamp begin_ts,
                                          u32 centroid_nprobe,
                      ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `centroids`

```

// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befo...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `centroids_data_`

```
    u32 n_centroids_ = 0;                                      // number of centroids, need to be a multiple of 8
    std::vector<f32> centroids_data_...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `centroids_num`

```

    void Train(u32 centroids_num, const f32 *embedding_data, u64 embedding_num, u32 iter_cnt = 20);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `centroids_to_docid_`

```
    EMVBSharedVec<u32> centroid_id_assignments_;               // centroid id assignments for each embedding
    std::unique_ptr<EMVBSharedVec<u32>[]>...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `class`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `collection`

```
    std::vector<f32> centroid_norms_neg_half_;                 // (-0.5 * norm) for each centroid
    std::atomic_uint32_t n_docs_ = 0;               ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `column_def`

```

import column_def;
import row_id;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `const`

```
export class EMVBIndex {
    const u32 start_segment_offset_ = 0;                       // start offset of the index in the segment
    const u32 embe...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `count`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `created`

```

// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befo...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## D

### `data`

```
    u32 n_centroids_ = 0;                                      // number of centroids, need to be a multiple of 8
    std::vector<f32> centroids_data_...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `dimension`

```

// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befo...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `doc`

```
    std::vector<f32> centroid_norms_neg_half_;                 // (-0.5 * norm) for each centroid
    std::atomic_uint32_t n_docs_ = 0;               ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `doc_lens_`

```
    u32 n_total_embeddings_ = 0;                               // number of embeddings in the entire collection
    EMVBSharedVec<u32> doc_lens_;     ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `doc_offsets_`

```
    EMVBSharedVec<u32> doc_lens_;                              // array of document lengths
    EMVBSharedVec<u32> doc_offsets_;                      ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `docids`

```
    EMVBSharedVec<u32> centroid_id_assignments_;               // centroid id assignments for each embedding
    std::unique_ptr<EMVBSharedVec<u32>[]>...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `document`

```
    std::vector<f32> centroid_norms_neg_half_;                 // (-0.5 * norm) for each centroid
    std::atomic_uint32_t n_docs_ = 0;               ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `documents`

```
    std::vector<f32> centroid_norms_neg_half_;                 // (-0.5 * norm) for each centroid
    std::atomic_uint32_t n_docs_ = 0;               ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `dump`

```

    EMVBIndex &operator=(EMVBIndex &&other); // used only in memindex dump

```

[↑ Back to docs](emvb_index_cppm_docs.md)


## E

### `EMVBIndex`

```
// after training, the index is append only
export class EMVBIndex {
    const u32 start_segment_offset_ = 0;                       // start offset of...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `EMVBProductQuantizer`

```
extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
class LocalFileHandle;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `EMVBQueryResultType`

```

using EMVBQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `EMVBSharedVec`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `ExpectLeastTrainingDataNum`

```
// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befor...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `each`

```
    const u32 residual_pq_subspace_num_ = 0;                   // number of subspaces in the residual product quantizer
    const u32 residual_pq_subs...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `embedding`

```

// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befo...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `embedding_data`

```

    void Train(u32 centroids_num, const f32 *embedding_data, u64 embedding_num, u32 iter_cnt = 20);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `embedding_dimension`

```
    const u32 start_segment_offset_ = 0;                       // start offset of the index in the segment
    const u32 embedding_dimension_ = 0;    ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `embedding_dimension_`

```
    const u32 start_segment_offset_ = 0;                       // start offset of the index in the segment
    const u32 embedding_dimension_ = 0;    ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `embedding_num`

```

    void Train(u32 centroids_num, const f32 *embedding_data, u64 embedding_num, u32 iter_cnt = 20);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `embeddings`

```
// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befor...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `emvb_index`

```

export module infinity_core:emvb_index;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `emvb_shared_vec`

```

import :emvb_shared_vec;
import :roaring_bitmap;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `entire`

```
    std::vector<f32> centroid_norms_neg_half_;                 // (-0.5 * norm) for each centroid
    std::atomic_uint32_t n_docs_ = 0;               ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `every`

```
    // return id: offset from start_segment_offset_
    // the two thresholds are for every (query embedding, candidate embedding) pair
    // candida...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `exhaustive`

```
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be performed
    EMVBQueryResultType GetQueryResu...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `export`

```

export module infinity_core:emvb_index;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `extern`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## F

### `FIXED_QUERY_TOKEN_NUM`

```

    template <u32 FIXED_QUERY_TOKEN_NUM>
    EMVBQueryResultType GetQueryResultT(const f32 *query_ptr, u32 query_embedding_num, auto &&...query_args)...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `f32`

```

using EMVBQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `file_handle`

```

    void SaveIndexInner(LocalFileHandle &file_handle);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `file_handler`

```

    void ReadIndexInner(LocalFileHandle &file_handler);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `final`

```
                                          u32 out_second_stage,
                                          f32 threshold_final) const;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `fixed`

```

// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befo...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `from`

```

    // return id: offset from start_segment_offset_
    // the two thresholds are for every (query embedding, candidate embedding) pair
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## G

### `GetDocNum`

```

    u32 GetDocNum() const;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `GetQueryResult`

```
    // but if nothing is left, an exhaustive search will be performed
    EMVBQueryResultType GetQueryResult(const f32 *query_ptr,
                   ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `GetQueryResultT`

```
    template <u32 FIXED_QUERY_TOKEN_NUM>
    EMVBQueryResultType GetQueryResultT(const f32 *query_ptr, u32 query_embedding_num, auto &&...query_args) ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `GetTotalEmbeddingNum`

```

    u32 GetTotalEmbeddingNum() const;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## H

### `hit`

```
                                       f32 threshold_first,  // step 1, threshold for query - centroid score
                                       u3...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `import`

```

import :emvb_shared_vec;
import :roaring_bitmap;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `index`

```

export module infinity_core:emvb_index;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `infinity`

```

export module infinity_core:emvb_index;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:emvb_index;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `iter_cnt`

```

    void Train(u32 centroids_num, const f32 *embedding_data, u64 embedding_num, u32 iter_cnt = 20);

```

[↑ Back to docs](emvb_index_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `LocalFileHandle`

```
class EMVBProductQuantizer;
class LocalFileHandle;
class BufferManager;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `left`

```
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be performed
    EMVBQueryResultType GetQueryResu...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `lengths`

```
    u32 n_total_embeddings_ = 0;                               // number of embeddings in the entire collection
    EMVBSharedVec<u32> doc_lens_;     ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_index_cppm_docs.md)


## M

### `maxsim`

```
                                       u32 top_k,            // step 3, final topk, refine score by residual pq
                                      ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `memindex`

```

    EMVBIndex &operator=(EMVBIndex &&other); // used only in memindex dump

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `module`

```

export module infinity_core:emvb_index;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `multiple`

```
    const u32 residual_pq_subspace_bits_ = 0;                  // number of bits for each centroid representation in the residual product quantizer
  ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `mutable`

```
    std::unique_ptr<EMVBProductQuantizer> product_quantizer_;  // product quantizer for residuals of the embeddings
    mutable std::shared_mutex rw_m...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `mutex`

```
    std::unique_ptr<EMVBProductQuantizer> product_quantizer_;  // product quantizer for residuals of the embeddings
    mutable std::shared_mutex rw_m...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## N

### `NewTxn`

```
struct BlockIndex;
class NewTxn;
class SegmentMeta;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `n_centroids_`

```
    const u32 residual_pq_subspace_bits_ = 0;                  // number of bits for each centroid representation in the residual product quantizer
  ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `n_doc_to_score`

```
                                          f32 threshold_first,
                                          u32 n_doc_to_score,
                         ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `n_docs_`

```
    std::vector<f32> centroid_norms_neg_half_;                 // (-0.5 * norm) for each centroid
    std::atomic_uint32_t n_docs_ = 0;               ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `n_total_embeddings_`

```
    std::atomic_uint32_t n_docs_ = 0;                          // number of documents in the entire collection
    u32 n_total_embeddings_ = 0;       ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `nearest`

```
                                       u32 n_doc_to_score,   // topn by centroids hit count
                                       u32 out_second_stag...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `need`

```
    const u32 residual_pq_subspace_bits_ = 0;                  // number of bits for each centroid representation in the residual product quantizer
  ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `nodiscard`

```
private:
    [[nodiscard]] u64 ExpectLeastTrainingDataNum() const;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `norm`

```
    std::vector<f32> centroids_data_;                          // centroids data
    std::vector<f32> centroid_norms_neg_half_;                 // (-0...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `nothing`

```
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be performed
    EMVBQueryResultType GetQueryResu...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `number`

```

// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befo...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `offset`

```
export class EMVBIndex {
    const u32 start_segment_offset_ = 0;                       // start offset of the index in the segment
    const u32 embe...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `offsets`

```
    EMVBSharedVec<u32> doc_lens_;                              // array of document lengths
    EMVBSharedVec<u32> doc_offsets_;                      ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `one`

```
    std::unique_ptr<EMVBProductQuantizer> product_quantizer_;  // product quantizer for residuals of the embeddings
    mutable std::shared_mutex rw_m...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `only`

```
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() before use
// after training, the index is append only
export class EMV...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `operator`

```

    EMVBIndex &operator=(EMVBIndex &&other); // used only in memindex dump

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `other`

```

    EMVBIndex &operator=(EMVBIndex &&other); // used only in memindex dump

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `out_second_stage`

```
                                          u32 n_doc_to_score,
                                          u32 out_second_stage,
                        ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## P

### `pair`

```
    // return id: offset from start_segment_offset_
    // the two thresholds are for every (query embedding, candidate embedding) pair
    // candida...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `pairs`

```
    // candidate embeddings are centroids
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be perf...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `performed`

```
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be performed
    EMVBQueryResultType GetQueryResu...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `private`

```

private:
    [[nodiscard]] u64 ExpectLeastTrainingDataNum() const;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `product`

```
    const u32 embedding_dimension_ = 0;                        // dimension of the embeddings
    const u32 residual_pq_subspace_num_ = 0;            ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `product_quantizer_`

```
    std::unique_ptr<EMVBSharedVec<u32>[]> centroids_to_docid_; // docids belonging to each centroid
    std::unique_ptr<EMVBProductQuantizer> product_...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `public`

```

public:
    EMVBIndex(u32 start_segment_offset, u32 embedding_dimension, u32 residual_pq_subspace_num, u32 residual_pq_subspace_bits);
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## Q

### `quantizer`

```
    const u32 embedding_dimension_ = 0;                        // dimension of the embeddings
    const u32 residual_pq_subspace_num_ = 0;            ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `query`

```
    // return id: offset in the segment
    EMVBQueryResultType SearchWithBitmask(const f32 *query_ptr,
                                          u32 ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `query_args`

```
    template <u32 I, u32... J>
    EMVBQueryResultType query_token_num_helper(const f32 *query_ptr, u32 query_embedding_num, auto &&...query_args) con...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `query_embedding_num`

```
    EMVBQueryResultType SearchWithBitmask(const f32 *query_ptr,
                                          u32 query_embedding_num,
                   ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `query_ptr`

```
    // return id: offset in the segment
    EMVBQueryResultType SearchWithBitmask(const f32 *query_ptr,
                                          u32 ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `query_token_num_helper`

```
    template <u32 I, u32... J>
    EMVBQueryResultType query_token_num_helper(const f32 *query_ptr, u32 query_embedding_num, auto &&...query_args) con...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## R

### `ReadIndexInner`

```

    void ReadIndexInner(LocalFileHandle &file_handler);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `RowID`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `reduce`

```
                                       u32 top_k,            // step 3, final topk, refine score by residual pq
                                      ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `refine`

```
                                       u32 out_second_stage, // step 2, topn, use nearest centroid score as embedding score
                          ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `representation`

```
    const u32 residual_pq_subspace_num_ = 0;                   // number of subspaces in the residual product quantizer
    const u32 residual_pq_subs...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `residual`

```
    const u32 embedding_dimension_ = 0;                        // dimension of the embeddings
    const u32 residual_pq_subspace_num_ = 0;            ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `residual_pq_subspace_bits`

```
    const u32 residual_pq_subspace_num_ = 0;                   // number of subspaces in the residual product quantizer
    const u32 residual_pq_subs...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `residual_pq_subspace_bits_`

```
    const u32 residual_pq_subspace_num_ = 0;                   // number of subspaces in the residual product quantizer
    const u32 residual_pq_subs...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `residual_pq_subspace_num`

```
    const u32 embedding_dimension_ = 0;                        // dimension of the embeddings
    const u32 residual_pq_subspace_num_ = 0;            ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `residual_pq_subspace_num_`

```
    const u32 embedding_dimension_ = 0;                        // dimension of the embeddings
    const u32 residual_pq_subspace_num_ = 0;            ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `residuals`

```
    std::unique_ptr<EMVBSharedVec<u32>[]> centroids_to_docid_; // docids belonging to each centroid
    std::unique_ptr<EMVBProductQuantizer> product_...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `return`

```

    // return id: offset in the segment
    EMVBQueryResultType SearchWithBitmask(const f32 *query_ptr,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `roaring_bitmap`

```
import :emvb_shared_vec;
import :roaring_bitmap;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `row_count`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `row_id`

```
import column_def;
import row_id;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `rw_mutex_`

```
    std::unique_ptr<EMVBProductQuantizer> product_quantizer_;  // product quantizer for residuals of the embeddings
    mutable std::shared_mutex rw_m...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## S

### `SaveIndexInner`

```

    void SaveIndexInner(LocalFileHandle &file_handle);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `SearchWithBitmask`

```
    // return id: offset in the segment
    EMVBQueryResultType SearchWithBitmask(const f32 *query_ptr,
                                          u32 ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `SegmentMeta`

```
class NewTxn;
class SegmentMeta;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `score`

```
                                          f32 threshold_first,
                                          u32 n_doc_to_score,
                         ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `scored`

```
    // candidate embeddings are centroids
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be perf...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `search`

```
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be performed
    EMVBQueryResultType GetQueryResu...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `segment`

```
export class EMVBIndex {
    const u32 start_segment_offset_ = 0;                       // start offset of the index in the segment
    const u32 embe...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `segment_meta`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `shared_mutex`

```
    std::unique_ptr<EMVBProductQuantizer> product_quantizer_;  // product quantizer for residuals of the embeddings
    mutable std::shared_mutex rw_m...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `shared_ptr`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `should`

```
// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befor...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `start`

```
export class EMVBIndex {
    const u32 start_segment_offset_ = 0;                       // start offset of the index in the segment
    const u32 embe...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `start_segment_offset`

```
export class EMVBIndex {
    const u32 start_segment_offset_ = 0;                       // start offset of the index in the segment
    const u32 embe...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `start_segment_offset_`

```
export class EMVBIndex {
    const u32 start_segment_offset_ = 0;                       // start offset of the index in the segment
    const u32 embe...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `std`

```

using EMVBQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `step`

```
                                       u32 query_embedding_num,
                                       u32 centroid_nprobe,  // step 1, centroid candi...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `struct`

```
class BufferManager;
struct BlockIndex;
class NewTxn;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `subspaces`

```
    const u32 embedding_dimension_ = 0;                        // dimension of the embeddings
    const u32 residual_pq_subspace_num_ = 0;            ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## T

### `Train`

```
// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befor...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `TxnTimeStamp`

```
                                          const BlockIndex *block_index,
                                          TxnTimeStamp begin_ts,
            ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `template`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `than`

```
// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befor...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `threshold`

```
                                          u32 centroid_nprobe,
                                          f32 threshold_first,
                        ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `threshold_final`

```
                                          u32 out_second_stage,
                                          f32 threshold_final) const;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `threshold_first`

```
                                          u32 centroid_nprobe,
                                          f32 threshold_first,
                        ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `thresholds`

```
    // return id: offset from start_segment_offset_
    // the two thresholds are for every (query embedding, candidate embedding) pair
    // candida...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `top_k`

```
                                       u32 out_second_stage, // step 2, topn, use nearest centroid score as embedding score
                          ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `top_n`

```
                                          u32 query_embedding_num,
                                          u32 top_n,
                              ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `topk`

```
                                       u32 out_second_stage, // step 2, topn, use nearest centroid score as embedding score
                          ...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `topn`

```
                                       f32 threshold_first,  // step 1, threshold for query - centroid score
                                       u3...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `trained`

```
// created with fixed embedding dimension and number of centroids
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() befor...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `training`

```
// should be trained with embeddings no less than ExpectLeastTrainingDataNum() before use
// after training, the index is append only
export class EMV...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `tuple`

```

using EMVBQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `two`

```
    // return id: offset from start_segment_offset_
    // the two thresholds are for every (query embedding, candidate embedding) pair
    // candida...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `typename`

```

    template <typename = void>
    EMVBQueryResultType query_token_num_helper(const f32 *query_ptr, u32 query_embedding_num, auto &&...query_args) co...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `u32`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `u64`

```

    void Train(u32 centroids_num, const f32 *embedding_data, u64 embedding_num, u32 iter_cnt = 20);

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `unique_ptr`

```

using EMVBQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `unqualified`

```
    // candidate embeddings are centroids
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be perf...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `used`

```

    EMVBIndex &operator=(EMVBIndex &&other); // used only in memindex dump

```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `using`

```

using EMVBQueryResultType = std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>;

```

[↑ Back to docs](emvb_index_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `vector`

```
    u32 n_centroids_ = 0;                                      // number of centroids, need to be a multiple of 8
    std::vector<f32> centroids_data_...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `void`

```

    void BuildEMVBIndex(const RowID base_rowid, const u32 row_count, SegmentMeta &segment_meta, const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](emvb_index_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `will`

```
    // candidate embeddings are centroids
    // unqualified pairs will not be scored
    // but if nothing is left, an exhaustive search will be perf...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_index_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_index_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
