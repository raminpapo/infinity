# Keywords Index: emvb_search.cppm

**Source:** `src/storage/knn_index/emvb/emvb_search.cppm`
**Total Keywords:** 169

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `alignment`

```
// REQUIREMENTS:
// FIXED_QUERY_TOKEN_NUM % 8 == 0, to simplify alignment
// FIXED_QUERY_TOKEN_NUM % 32 == 0, to simplify avx
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `all`

```
    const u32 *doc_lens_;                           // array of document lengths
    const u32 *doc_offsets_;                        // start offsets ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `array`

```
    const u32 n_centroids_;                         // number of centroids
    const u32 *doc_lens_;                           // array of document le...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `assignments`

```
    const u32 *doc_offsets_;                        // start offsets of each document in all the embeddings
    const u32 *centroid_id_assignments_;  ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `auto`

```
private:
    auto find_candidate_docs(const f32 *centroids_scores, u32 nprobe, f32 th) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `avx`

```
// FIXED_QUERY_TOKEN_NUM % 8 == 0, to simplify alignment
// FIXED_QUERY_TOKEN_NUM % 32 == 0, to simplify avx
// n_centroids % 8 == 0, to simplify alig...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `Bitmask`

```
                                                                                   f32 thresh_query,
                                                 ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `BlockIndex`

```
class EMVBProductQuantizer;
struct BlockIndex;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `begin_ts`

```
                                                                                   const BlockIndex *block_index,
                                    ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `belonging`

```
    const f32 *centroids_data_;                     // centroids data
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `bitmask`

```
                                                                                   f32 thresh_query,
                                                 ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `block_index`

```
                                                                                   u32 start_segment_offset,
                                         ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `candidate_documents`

```

    auto compute_hit_frequency(std::vector<u32> candidate_documents, u32 n_doc_to_score, auto centroid_q_token_sim) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroid`

```
// FIXED_QUERY_TOKEN_NUM % 32 == 0, to simplify avx
// n_centroids % 8 == 0, to simplify alignment

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroid_id_assignments`

```
    const u32 *doc_offsets_;                        // start offsets of each document in all the embeddings
    const u32 *centroid_id_assignments_;  ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroid_id_assignments_`

```
    const u32 *doc_offsets_;                        // start offsets of each document in all the embeddings
    const u32 *centroid_id_assignments_;  ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroid_q_token_sim`

```

    auto compute_hit_frequency(std::vector<u32> candidate_documents, u32 n_doc_to_score, auto centroid_q_token_sim) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroids`

```
// FIXED_QUERY_TOKEN_NUM % 32 == 0, to simplify avx
// n_centroids % 8 == 0, to simplify alignment

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroids_data`

```
    const u32 *centroid_id_assignments_;            // centroid id assignments for each embedding
    const f32 *centroids_data_;                     ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroids_data_`

```
    const u32 *centroid_id_assignments_;            // centroid id assignments for each embedding
    const f32 *centroids_data_;                     ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroids_scores`

```
private:
    auto find_candidate_docs(const f32 *centroids_scores, u32 nprobe, f32 th) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroids_scores_transposed`

```

    auto compute_ip_of_vectors_in_doc_with_centroids(u32 doc_id, const f32 *centroids_scores_transposed) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroids_to_docid`

```
    const f32 *centroids_data_;                     // centroids data
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `centroids_to_docid_`

```
    const f32 *centroids_data_;                     // centroids data
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `class`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `collection`

```
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                              // number of do...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `compute_hit_frequency`

```

    auto compute_hit_frequency(std::vector<u32> candidate_documents, u32 n_doc_to_score, auto centroid_q_token_sim) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `compute_ip_of_vectors_in_doc_with_centroids`

```

    auto compute_ip_of_vectors_in_doc_with_centroids(u32 doc_id, const f32 *centroids_scores_transposed) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `compute_topk_documents_selected`

```

    auto compute_topk_documents_selected(const f32 *query_ptr, auto selected_docs_centroid_scores, u32 k, f32 th) const;
};
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `const`

```
    // info of the index
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                    ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## D

### `data`

```
    const u32 *centroid_id_assignments_;            // centroid id assignments for each embedding
    const f32 *centroids_data_;                     ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `dimension`

```
    // info of the index
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                    ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `doc_id`

```

    auto compute_ip_of_vectors_in_doc_with_centroids(u32 doc_id, const f32 *centroids_scores_transposed) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `doc_lens`

```
    const u32 n_centroids_;                         // number of centroids
    const u32 *doc_lens_;                           // array of document le...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `doc_lens_`

```
    const u32 n_centroids_;                         // number of centroids
    const u32 *doc_lens_;                           // array of document le...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `doc_offsets`

```
    const u32 *doc_lens_;                           // array of document lengths
    const u32 *doc_offsets_;                        // start offsets ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `doc_offsets_`

```
    const u32 *doc_lens_;                           // array of document lengths
    const u32 *doc_offsets_;                        // start offsets ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `docid`

```
    const f32 *centroids_data_;                     // centroids data
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `docids`

```
    const f32 *centroids_data_;                     // centroids data
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `document`

```
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                              // number of do...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `documents`

```
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                              // number of do...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## E

### `EMVBProductQuantizer`

```
extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
struct BlockIndex;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `EMVBSearch`

```
export template <u32 FIXED_QUERY_TOKEN_NUM>
class EMVBSearch {
    static_assert(FIXED_QUERY_TOKEN_NUM % 32 == 0, "FIXED_QUERY_TOKEN_NUM must be a mul...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `EMVBSharedVec`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `each`

```
    const u32 *doc_lens_;                           // array of document lengths
    const u32 *doc_offsets_;                        // start offsets ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `embedding`

```
    // info of the index
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                    ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `embedding_dimension`

```
    // info of the index
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                    ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `embedding_dimension_`

```
    // info of the index
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                    ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `embeddings`

```
    // info of the index
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                    ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `emvb_search`

```

export module infinity_core:emvb_search;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `emvb_shared_vec`

```

import :emvb_shared_vec;
import :simd_init;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `entire`

```
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                              // number of do...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `export`

```

export module infinity_core:emvb_search;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `extern`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## F

### `FIXED_QUERY_TOKEN_NUM`

```
// REQUIREMENTS:
// FIXED_QUERY_TOKEN_NUM % 8 == 0, to simplify alignment
// FIXED_QUERY_TOKEN_NUM % 32 == 0, to simplify avx
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `FilterScoresOutputIdsFuncType`

```
    const EMVBProductQuantizer *product_quantizer_; // product quantizer for residuals of the embeddings
    FilterScoresOutputIdsFuncType filter_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `FilterScoresOutputIds_func_ptr_`

```
    const EMVBProductQuantizer *product_quantizer_; // product quantizer for residuals of the embeddings
    FilterScoresOutputIdsFuncType filter_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `f32`

```
    const u32 *centroid_id_assignments_;            // centroid id assignments for each embedding
    const f32 *centroids_data_;                     ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `filter_scores_output_ids_func_ptr`

```
    const EMVBProductQuantizer *product_quantizer_; // product quantizer for residuals of the embeddings
    FilterScoresOutputIdsFuncType filter_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `find_candidate_docs`

```
private:
    auto find_candidate_docs(const f32 *centroids_scores, u32 nprobe, f32 th) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `from`

```

    // return docid: start from 0
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## G

### `GetQueryResult`

```
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 nprobe, f32 thresh, u32 n_doc_to_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `GetSIMD_FUNCTIONS`

```
    const EMVBProductQuantizer *product_quantizer_; // product quantizer for residuals of the embeddings
    FilterScoresOutputIdsFuncType filter_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `import`

```

import :emvb_shared_vec;
import :simd_init;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `index`

```
    static_assert(FIXED_QUERY_TOKEN_NUM % 32 == 0, "FIXED_QUERY_TOKEN_NUM must be a multiple of 32");
    // info of the index
    const u32 embedding...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `infinity`

```

export module infinity_core:emvb_search;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:emvb_search;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `info`

```
    static_assert(FIXED_QUERY_TOKEN_NUM % 32 == 0, "FIXED_QUERY_TOKEN_NUM must be a multiple of 32");
    // info of the index
    const u32 embedding...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `lengths`

```
    const u32 n_centroids_;                         // number of centroids
    const u32 *doc_lens_;                           // array of document le...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_search_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `module`

```

export module infinity_core:emvb_search;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `multiple`

```
class EMVBSearch {
    static_assert(FIXED_QUERY_TOKEN_NUM % 32 == 0, "FIXED_QUERY_TOKEN_NUM must be a multiple of 32");
    // info of the index
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `must`

```
class EMVBSearch {
    static_assert(FIXED_QUERY_TOKEN_NUM % 32 == 0, "FIXED_QUERY_TOKEN_NUM must be a multiple of 32");
    // info of the index
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## N

### `n_centroids`

```
// FIXED_QUERY_TOKEN_NUM % 32 == 0, to simplify avx
// n_centroids % 8 == 0, to simplify alignment

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `n_centroids_`

```
    const u32 n_docs_;                              // number of documents in the entire collection
    const u32 n_centroids_;                       ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `n_doc_to_score`

```
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 nprobe, f32 thresh, u32 n_doc_to_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `n_docs`

```
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                              // number of do...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `n_docs_`

```
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                              // number of do...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `need`

```
               u32 n_docs,
               u32 n_centroids, // need to be a multiple of 8
               const u32 *doc_lens,
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `nprobe`

```
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 nprobe, f32 thresh, u32 n_doc_to_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `number`

```
    const u32 embedding_dimension_;                 // dimension of the embeddings
    const u32 n_docs_;                              // number of do...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `offsets`

```
    const u32 *doc_lens_;                           // array of document lengths
    const u32 *doc_offsets_;                        // start offsets ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `out_second_stage`

```
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 nprobe, f32 thresh, u32 n_doc_to_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `private`

```

private:
    auto find_candidate_docs(const f32 *centroids_scores, u32 nprobe, f32 th) const;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `product`

```
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each centroid
    const EMVBProductQuantizer *product_quantizer_; // produc...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `product_quantizer`

```
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each centroid
    const EMVBProductQuantizer *product_quantizer_; // produc...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `product_quantizer_`

```
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each centroid
    const EMVBProductQuantizer *product_quantizer_; // produc...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `public`

```

public:
    EMVBSearch(u32 embedding_dimension,
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## Q

### `quantizer`

```
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each centroid
    const EMVBProductQuantizer *product_quantizer_; // produc...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `query_ptr`

```
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 nprobe, f32 thresh, u32 n_doc_to_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `query_token_centroids_scores`

```

    auto second_stage_filtering(auto selected_cnt_and_docs, u32 out_second_stage, auto query_token_centroids_scores) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)


## R

### `REQUIREMENTS`

```

// REQUIREMENTS:
// FIXED_QUERY_TOKEN_NUM % 8 == 0, to simplify alignment
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `residuals`

```
    const EMVBSharedVec<u32> *centroids_to_docid_;  // docids belonging to each centroid
    const EMVBProductQuantizer *product_quantizer_; // produc...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `return`

```

    // return docid: start from 0
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `roaring_bitmap`

```
import :simd_functions;
import :roaring_bitmap;

```

[↑ Back to docs](emvb_search_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `second_stage_filtering`

```

    auto second_stage_filtering(auto selected_cnt_and_docs, u32 out_second_stage, auto query_token_centroids_scores) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `selected_cnt_and_docs`

```

    auto second_stage_filtering(auto selected_cnt_and_docs, u32 out_second_stage, auto query_token_centroids_scores) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `selected_docs_centroid_scores`

```

    auto compute_topk_documents_selected(const f32 *query_ptr, auto selected_docs_centroid_scores, u32 k, f32 th) const;
};
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `simd_functions`

```
import :simd_init;
import :simd_functions;
import :roaring_bitmap;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `simd_init`

```
import :emvb_shared_vec;
import :simd_init;
import :simd_functions;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `simplify`

```
// REQUIREMENTS:
// FIXED_QUERY_TOKEN_NUM % 8 == 0, to simplify alignment
// FIXED_QUERY_TOKEN_NUM % 32 == 0, to simplify avx
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `start`

```
    const u32 *doc_lens_;                           // array of document lengths
    const u32 *doc_offsets_;                        // start offsets ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `start_segment_offset`

```

    // return docid: start from start_segment_offset
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>> GetQueryResult(const f32 *qu...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `static_assert`

```
class EMVBSearch {
    static_assert(FIXED_QUERY_TOKEN_NUM % 32 == 0, "FIXED_QUERY_TOKEN_NUM must be a multiple of 32");
    // info of the index
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `std`

```
    // return docid: start from 0
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 npr...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `struct`

```
class EMVBProductQuantizer;
struct BlockIndex;

```

[↑ Back to docs](emvb_search_cppm_docs.md)


## T

### `TxnTimeStamp`

```
                                                                                   const BlockIndex *block_index,
                                    ...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `template`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `thresh`

```
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 nprobe, f32 thresh, u32 n_doc_to_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `thresh_query`

```
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 nprobe, f32 thresh, u32 n_doc_to_scor...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `tuple`

```
    // return docid: start from 0
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 npr...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `u32`

```

extern template class EMVBSharedVec<u32>;
class EMVBProductQuantizer;
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `unique_ptr`

```
    // return docid: start from 0
    std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>
    GetQueryResult(const f32 *query_ptr, u32 npr...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `vector`

```

    auto compute_hit_frequency(std::vector<u32> candidate_documents, u32 n_doc_to_score, auto centroid_q_token_sim) const;

```

[↑ Back to docs](emvb_search_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_search_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
