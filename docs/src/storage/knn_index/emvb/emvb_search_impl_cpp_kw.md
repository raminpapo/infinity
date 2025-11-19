# Keywords Index: emvb_search_impl.cpp

**Source:** `src/storage/knn_index/emvb/emvb_search_impl.cpp`
**Total Keywords:** 316

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `Add`

```
                const auto idx = filtered_centroid_ids[j];
                result_handler.Add(score_start_ptr[idx], idx);
            }
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `added`

```
                if (doc_id >= n_docs_) {
                    // new added doc
                    break;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `aligned_alloc`

```
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multiple of 32
    auto ptr = std::aligned_alloc(32, alloc_bytes)...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `alloc_bytes`

```
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multiple of 32
 ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `argmax`

```
            // find the closest centroid
            const u32 argmax = std::distance(score_start_ptr, std::max_element(score_start_ptr, score_start_p...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `array`

```
inline f32 SimpleGetMaxSimScoreOfDoc(const f32 *centroid_distances, const u32 doclen) {
    std::array<f32, FIXED_QUERY_TOKEN_NUM> maxs;
    std::copy...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `auto`

```
// For avx
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multi...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `avx`

```

// For avx
auto Get256AlignedF32Array(const u32 elem_num) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `Bitmask`

```
                                                                                                                  const f32 thresh_query,
            ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `BitmaskFilter`

```
    if (const bool use_bitmask = !bitmask.IsAllTrue(); use_bitmask) {
        BitmaskFilter<SegmentOffset> filter(bitmask);
        filter_doc(filter)...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `BlockIndex`

```
                                                                                                                  const u32 start_segment_offset,
    ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `begin`

```
        result.second = std::make_unique_for_overwrite<u32[]>(candidate_documents.size());
        std::copy(candidate_documents.begin(), candidate_do...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `begin_ts`

```
                                                                                                                  const BlockIndex *block_index,
     ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `bitmask`

```
                                                                                                                  const f32 thresh_query,
            ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `bitset`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const f32 th) const {
    std::vector<std::...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `block_index`

```
import :roaring_bitmap;
import :block_index;
import :knn_filter;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `bool`

```
    std::unordered_set<u32> remove_dup_cid;
    std::vector<bool> doc_visited(n_docs_);
    std::vector<u32> candidate_docs;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `break`

```
                    // new added doc
                    break;
                }
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `buffer_`

```
struct ReuseableBuffer {
    T *buffer_ = nullptr;
    u32 capacity_ = 0;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `buffer_centroids`

```
        const auto embedding_id_ptr = embedding_id_buffer.GetPtr();
        // auto buffer_centroids = embedding_id_ptr
        std::array<f32, FIXED_...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `candidate_docs`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `candidate_docs_filtered`

```
    auto [candidate_docs, centroid_q_token_sim] = find_candidate_docs(query_token_centroids_scores.get(), real_nprobe, thresh);
    std::vector<u32> c...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `candidate_documents`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_hit_frequency(std::vector<u32> candidate_documents,
             ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `capacity_`

```
    T *buffer_ = nullptr;
    u32 capacity_ = 0;
    ~ReuseableBuffer() { delete[] buffer_; }
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroid`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroid_distances`

```
    const auto doc_offset = doc_offsets_[doc_id];
    auto centroid_distances = Get256AlignedF32Array(doclen * FIXED_QUERY_TOKEN_NUM);
    auto dst_st...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroid_id`

```
    // TODO: reuse space?
    auto filtered_centroid_ids = std::make_unique_for_overwrite<u32[]>(n_centroids_ + 8);
    std::vector<u32> closest_centr...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroid_id_assignments`

```
        for (u32 i = 0; i < doclen; ++i) {
            const auto cid = centroid_id_assignments_[doc_offset + i];
            mask |= centroid_q_token...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroid_id_assignments_`

```
        for (u32 i = 0; i < doclen; ++i) {
            const auto cid = centroid_id_assignments_[doc_offset + i];
            mask |= centroid_q_token...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroid_q_token_sim`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const f32 th) const {
    std::vector<std::...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroid_scores`

```
            const auto doc_id = selected_docs[i];
            auto centroid_scores = compute_ip_of_vectors_in_doc_with_centroids(doc_id, centroids_sco...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroids_data`

```
                                              const u32 *centroid_id_assignments,
                                              const f32 *centroids_d...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroids_data_`

```
    : embedding_dimension_(embedding_dimension), n_docs_(n_docs), n_centroids_(n_centroids), doc_lens_(doc_lens), doc_offsets_(doc_offsets),
      cen...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroids_scores`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroids_scores_transposed`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_ip_of_vectors_in_doc_with_centroids(const u32 doc_id, const f32 *...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroids_to_docid`

```
        if (const auto [_, success] = remove_dup_cid.insert(cid); success) {
            const auto [docid_shared, size] = centroids_to_docid_[cid].Ge...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `centroids_to_docid_`

```
        if (const auto [_, success] = remove_dup_cid.insert(cid); success) {
            const auto [docid_shared, size] = centroids_to_docid_[cid].Ge...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `cid`

```
    }
    std::unordered_set<u32> remove_dup_cid;
    std::vector<bool> doc_visited(n_docs_);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `class`

```

extern template class EMVBSharedVec<u32>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `closest`

```
    auto filtered_centroid_ids = std::make_unique_for_overwrite<u32[]>(n_centroids_ + 8);
    std::vector<u32> closest_centroids_ids;
    closest_cent...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `closest_centroids_ids`

```
    auto filtered_centroid_ids = std::make_unique_for_overwrite<u32[]>(n_centroids_ + 8);
    std::vector<u32> closest_centroids_ids;
    closest_cent...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `compute_hit_frequency`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_hit_frequency(std::vector<u32> candidate_documents,
             ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `compute_ip_of_vectors_in_doc_with_centroids`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_ip_of_vectors_in_doc_with_centroids(const u32 doc_id, const f32 *...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `compute_topk_documents_selected`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_topk_documents_selected(const f32 *query_ptr,
                   ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `consider`

```
    static_assert(std::is_same_v<decltype(query_res), std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>>>);
    // consider start_segment...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `const`

```
// For avx
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multi...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `copy_embedding_id_ptr`

```
                auto distances_ptr_end = distances_ptr;
                for (auto copy_embedding_id_ptr = embedding_id_ptr; copy_embedding_id_ptr < em...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `copy_n`

```
        const auto src_start = centroids_scores_transposed + centroid_id * FIXED_QUERY_TOKEN_NUM;
        std::copy_n(src_start, FIXED_QUERY_TOKEN_NUM...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `count`

```
        }
        result_handler.Add(mask.count(), doc_id);
    }
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## D

### `decltype`

```

using UniquePtrF32Aligned = std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `defined`

```

#if defined(__AVX2__)
template <u32 FIXED_QUERY_TOKEN_NUM, typename IndexSequence>
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `delete`

```
    u32 capacity_ = 0;
    ~ReuseableBuffer() { delete[] buffer_; }
    void Resize(const u32 num) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `distance`

```
            // find the closest centroid
            const u32 argmax = std::distance(score_start_ptr, std::max_element(score_start_ptr, score_start_p...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `distances_buffer`

```
    ReuseableBuffer<u32> embedding_id_buffer;
    ReuseableBuffer256Aligned<f32> distances_buffer;
    ReuseableBuffer256Aligned<f32> residual_distanc...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `distances_ptr`

```
        distances_buffer.Resize(doclen);
        const auto distances_ptr = distances_buffer.GetPtr();
        embedding_id_buffer.Resize(doclen + 8);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `distances_ptr_end`

```
            if (embedding_id_ptr_end > embedding_id_ptr) [[likely]] {
                auto distances_ptr_end = distances_ptr;
                for (aut...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_id`

```
            for (u32 i = 0; i < size; ++i) {
                const auto doc_id = docid_ptr[i];
                if (doc_id >= n_docs_) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_ids`

```
    // consider start_segment_offset
    auto &[doc_num, scores, doc_ids] = query_res;
    for (u32 i = 0; i < doc_num; ++i) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_lens`

```
    for (const auto doc_id : candidate_documents) {
        const auto doclen = doc_lens_[doc_id];
        const auto doc_offset = doc_offsets_[doc_id...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_lens_`

```
    for (const auto doc_id : candidate_documents) {
        const auto doclen = doc_lens_[doc_id];
        const auto doc_offset = doc_offsets_[doc_id...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_num`

```
    // consider start_segment_offset
    auto &[doc_num, scores, doc_ids] = query_res;
    for (u32 i = 0; i < doc_num; ++i) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_offset`

```
        const auto doclen = doc_lens_[doc_id];
        const auto doc_offset = doc_offsets_[doc_id];
        std::bitset<FIXED_QUERY_TOKEN_NUM> mask; ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_offsets`

```
        const auto doclen = doc_lens_[doc_id];
        const auto doc_offset = doc_offsets_[doc_id];
        std::bitset<FIXED_QUERY_TOKEN_NUM> mask; ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_offsets_`

```
        const auto doclen = doc_lens_[doc_id];
        const auto doc_offset = doc_offsets_[doc_id];
        std::bitset<FIXED_QUERY_TOKEN_NUM> mask; ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doc_visited`

```
    std::unordered_set<u32> remove_dup_cid;
    std::vector<bool> doc_visited(n_docs_);
    std::vector<u32> candidate_docs;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `docid`

```
        if (const auto [_, success] = remove_dup_cid.insert(cid); success) {
            const auto [docid_shared, size] = centroids_to_docid_[cid].Ge...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `docid_ptr`

```
            const auto [docid_shared, size] = centroids_to_docid_[cid].GetData();
            const auto docid_ptr = docid_shared.get();
            f...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `docid_shared`

```
        if (const auto [_, success] = remove_dup_cid.insert(cid); success) {
            const auto [docid_shared, size] = centroids_to_docid_[cid].Ge...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `doclen`

```
    for (const auto doc_id : candidate_documents) {
        const auto doclen = doc_lens_[doc_id];
        const auto doc_offset = doc_offsets_[doc_id...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `docs_centroid_scores_ptr`

```
    ResultHandler result_handler(k);
    auto &[selected_num, docs_centroid_scores_ptr] = selected_docs_centroid_scores;
    ReuseableBuffer<u32> embe...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `documents`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_hit_frequency(std::vector<u32> candidate_documents,
             ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `dst_start`

```
    auto centroid_distances = Get256AlignedF32Array(doclen * FIXED_QUERY_TOKEN_NUM);
    auto dst_start = centroid_distances.get();
    for (u32 j = 0...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## E

### `EMVBProductQuantizer`

```
                                              const EMVBSharedVec<u32> *centroids_to_docid,
                                              const EMVBPr...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `EMVBReservoirResultHandler`

```
            // now result_id_n > nprobe
            using ResultHandler = EMVBReservoirResultHandler<f32, u32>;
            ResultHandler result_handl...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `EMVBSearch`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `EMVBSharedVec`

```

extern template class EMVBSharedVec<u32>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `EndSort`

```
    }
    result_handler.EndSort();
    return std::make_tuple(result_handler.GetSize(), result_handler.GetDistancePtr(), result_handler.GetIdPtr());
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `EndWithoutSort`

```
            }
            result_handler.EndWithoutSort();
            const u32 result_cnt = result_handler.GetSize();
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `elem_num`

```
// For avx
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multi...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `else`

```
            closest_centroids_ids.push_back(argmax);
        } else if (result_id_n <= nprobe) {
            closest_centroids_ids.insert(closest_cent...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `embedding_dimension`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
EMVBSearch<FIXED_QUERY_TOKEN_NUM>::EMVBSearch(const u32 embedding_dimension,
                                    ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `embedding_dimension_`

```
                                              const EMVBProductQuantizer *product_quantizer)
    : embedding_dimension_(embedding_dimension), n_docs_(...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `embedding_id`

```
    auto &[selected_num, docs_centroid_scores_ptr] = selected_docs_centroid_scores;
    ReuseableBuffer<u32> embedding_id_buffer;
    ReuseableBuffer2...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `embedding_id_buffer`

```
    auto &[selected_num, docs_centroid_scores_ptr] = selected_docs_centroid_scores;
    ReuseableBuffer<u32> embedding_id_buffer;
    ReuseableBuffer2...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `embedding_id_ptr`

```
        embedding_id_buffer.Resize(doclen + 8);
        const auto embedding_id_ptr = embedding_id_buffer.GetPtr();
        // auto buffer_centroids =...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `embedding_id_ptr_end`

```
            }
            const auto embedding_id_ptr_end = filter_scores_output_ids_func_ptr(embedding_id_ptr, th, distances_ptr, doclen);
          ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `emvb_product_quantization`

```
import :mlas_matrix_multiply;
import :emvb_product_quantization;
import :emvb_shared_vec;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `emvb_result_handler`

```
import :emvb_search;
import :emvb_result_handler;
import :simd_init;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `emvb_search`

```

module infinity_core:emvb_search.impl;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `emvb_shared_vec`

```
import :emvb_product_quantization;
import :emvb_shared_vec;
import :infinity_exception;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `emvb_simd_funcs`

```
import :simd_init;
import :emvb_simd_funcs;
import :mlas_matrix_multiply;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `end`

```
        const auto score_start_ptr = centroids_scores + i * n_centroids_;
        const auto filtered_end = filter_scores_output_ids_func_ptr(filtered...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `endif`

```
};
#endif

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `exhausitive`

```
            } else {
                // exhausitive search
                residual_distances_buffer.Resize(doclen);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `extern`

```

extern template class EMVBSharedVec<u32>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## F

### `FIXED_QUERY_TOKEN_NUM`

```

template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `For`

```

// For avx
auto Get256AlignedF32Array(const u32 elem_num) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `f32`

```

using UniquePtrF32Aligned = std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `few`

```
    if (n_doc_to_score >= candidate_documents.size()) [[unlikely]] {
        // too few documents
        std::pair<u32, std::unique_ptr<u32[]>> resul...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `filter`

```
import :block_index;
import :knn_filter;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `filter_doc`

```
    std::vector<u32> candidate_docs_filtered;
    auto filter_doc = [&candidate_docs_filtered, &candidate_docs, start_segment_offset](auto &&filter) {...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `filter_scores_output_ids_func_ptr`

```
        const auto score_start_ptr = centroids_scores + i * n_centroids_;
        const auto filtered_end = filter_scores_output_ids_func_ptr(filtered...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `filtered_centroid_ids`

```
    // TODO: reuse space?
    auto filtered_centroid_ids = std::make_unique_for_overwrite<u32[]>(n_centroids_ + 8);
    std::vector<u32> closest_centr...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `filtered_end`

```
        const auto score_start_ptr = centroids_scores + i * n_centroids_;
        const auto filtered_end = filter_scores_output_ids_func_ptr(filtered...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `find`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `find_candidate_docs`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `free`

```

using UniquePtrF32Aligned = std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `from`

```

// return docid: start from 0
template <u32 FIXED_QUERY_TOKEN_NUM>
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## G

### `Get`

```
// For avx
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multi...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `Get256AlignedF32Array`

```
// For avx
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multi...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetData`

```
        if (const auto [_, success] = remove_dup_cid.insert(cid); success) {
            const auto [docid_shared, size] = centroids_to_docid_[cid].Ge...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetDistancePtr`

```
    result_handler.EndSort();
    return std::make_tuple(result_handler.GetSize(), result_handler.GetDistancePtr(), result_handler.GetIdPtr());
}
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetIPDistanceTable`

```
                                                                        const f32 th) const {
    const auto residual_pq_ip_table = product_quantizer_...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetIdPtr`

```
            assert(result_cnt == nprobe);
            auto idx_result = result_handler.GetIdPtr();
            closest_centroids_ids.insert(closest_ce...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetMaxSim32Width`

```
    static f32 Get(const f32 *centroid_distances, const u32 doclen) {
        return (GetMaxSim32Width<FIXED_QUERY_TOKEN_NUM, I * 32>(centroid_distanc...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetMaxSimScoreOfDoc`

```
    requires((FIXED_QUERY_TOKEN_NUM % 32 == 0) && (FIXED_QUERY_TOKEN_NUM > 0))
struct GetMaxSimScoreOfDoc {
    static f32 Get(const f32 *centroid_dis...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetMaxSimSumUp`

```
template <u32 FIXED_QUERY_TOKEN_NUM, typename IndexSequence>
struct GetMaxSimSumUp;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetMultipleIPDistance`

```
                const auto residual_distances_ptr = residual_distances_buffer.GetPtr();
                product_quantizer_->GetMultipleIPDistance(doc_...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetPtr`

```
    }
    T *GetPtr() const { return buffer_; }
};
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetQueryResult`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
std::tuple<u32, std::unique_ptr<f32[]>, std::unique_ptr<u32[]>> EMVBSearch<FIXED_QUERY_TOKEN_NUM>::GetQueryResult...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetSingleIPDistance`

```
                    const auto embedding_id = *copy_embedding_id_ptr;
                    *distances_ptr_end = distances_ptr[embedding_id] + product_q...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `GetSize`

```
            result_handler.EndWithoutSort();
            const u32 result_cnt = result_handler.GetSize();
            assert(result_cnt == nprobe);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `get`

```
        const auto score_start_ptr = centroids_scores + i * n_centroids_;
        const auto filtered_end = filter_scores_output_ids_func_ptr(filtered...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `IndexSequence`

```
#if defined(__AVX2__)
template <u32 FIXED_QUERY_TOKEN_NUM, typename IndexSequence>
struct GetMaxSimSumUp;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `IsAVX2Supported`

```
#if defined(__AVX2__)
    if (IsAVX2Supported()) {
        for (u32 i = 0; i < selected_cnt; ++i) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `IsAllTrue`

```
    };
    if (const bool use_bitmask = !bitmask.IsAllTrue(); use_bitmask) {
        BitmaskFilter<SegmentOffset> filter(bitmask);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `idx`

```
            for (u32 j = 0; j < result_id_n; ++j) {
                const auto idx = filtered_centroid_ids[j];
                result_handler.Add(scor...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `idx_result`

```
            assert(result_cnt == nprobe);
            auto idx_result = result_handler.GetIdPtr();
            closest_centroids_ids.insert(closest_ce...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `import`

```

import :emvb_search;
import :emvb_result_handler;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `index_sequence`

```
template <u32 FIXED_QUERY_TOKEN_NUM, std::size_t... I>
struct GetMaxSimSumUp<FIXED_QUERY_TOKEN_NUM, std::index_sequence<I...>> {
    static f32 Get(co...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:emvb_search.impl;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:emvb_search.impl;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `infinity_exception`

```
import :emvb_shared_vec;
import :infinity_exception;
import :roaring_bitmap;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `inline`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
inline f32 SimpleGetMaxSimScoreOfDoc(const f32 *centroid_distances, const u32 doclen) {
    std::array<f32, FIXED...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `insert`

```
        } else if (result_id_n <= nprobe) {
            closest_centroids_ids.insert(closest_centroids_ids.end(), filtered_centroid_ids.get(), filtere...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `is_same_v`

```
                                                              auto centroid_q_token_sim) const {
    static_assert(std::is_same_v<typename decltype(ce...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `knn_filter`

```
import :block_index;
import :knn_filter;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `likely`

```
    static_assert(std::is_same_v<typename decltype(centroid_q_token_sim)::value_type, std::bitset<FIXED_QUERY_TOKEN_NUM>>);
    if (n_doc_to_score >= ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `longer`

```
    TransposeMatrix(query_token_centroids_scores.get(), centroids_scores_transposed.get(), FIXED_QUERY_TOKEN_NUM, n_centroids_);
    // release memory...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `lowest`

```
                                                          residual_distances_ptr);
                f32 max_val = std::numeric_limits<f32>::lowest();
 ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## M

### `make_index_sequence`

```
    static f32 Get(const f32 *centroid_distances, const u32 doclen) {
        return GetMaxSimSumUp<FIXED_QUERY_TOKEN_NUM, std::make_index_sequence<FI...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `make_pair`

```
    }
    return std::make_pair(std::move(candidate_docs), std::move(centroid_q_token_sim));
}
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `make_tuple`

```
    result_handler.EndSort();
    return std::make_tuple(result_handler.GetSize(), result_handler.GetDistancePtr(), result_handler.GetIdPtr());
}
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
    // TODO: reuse space?
    auto filtered_centroid_ids = std::make_unique_for_overwrite<u32[]>(n_centroids_ + 8);
    std::vector<u32> closest_centr...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `mask`

```
        const auto doc_offset = doc_offsets_[doc_id];
        std::bitset<FIXED_QUERY_TOKEN_NUM> mask; // query token mask of this doc
        for (u3...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `max`

```
            // find the closest centroid
            const u32 argmax = std::distance(score_start_ptr, std::max_element(score_start_ptr, score_start_p...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `max_element`

```
            // find the closest centroid
            const u32 argmax = std::distance(score_start_ptr, std::max_element(score_start_ptr, score_start_p...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `max_val`

```
                                                          residual_distances_ptr);
                f32 max_val = std::numeric_limits<f32>::lowest();
 ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `maxs`

```
inline f32 SimpleGetMaxSimScoreOfDoc(const f32 *centroid_distances, const u32 doclen) {
    std::array<f32, FIXED_QUERY_TOKEN_NUM> maxs;
    std::copy...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `memory`

```
    if (!ptr) {
        UnrecoverableError("Out of memory!");
    }
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `min`

```
                                                   query_token_centroids_scores.get());
    const u32 real_nprobe = std::min(n_centroids_, nprobe);
  ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `mlas_matrix_multiply`

```
import :emvb_simd_funcs;
import :mlas_matrix_multiply;
import :emvb_product_quantization;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `move`

```
    }
    std::unordered_set<u32> remove_dup_cid;
    std::vector<bool> doc_visited(n_docs_);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `multiple`

```
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multiple of 32
 ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## N

### `n_centroids`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const f32 th) const {
    std::vector<std::...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `n_centroids_`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const f32 th) const {
    std::vector<std::...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `n_doc_to_score`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_hit_frequency(std::vector<u32> candidate_documents,
                                                  ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `n_docs`

```
    std::unordered_set<u32> remove_dup_cid;
    std::vector<bool> doc_visited(n_docs_);
    std::vector<u32> candidate_docs;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `n_docs_`

```
    std::unordered_set<u32> remove_dup_cid;
    std::vector<bool> doc_visited(n_docs_);
    std::vector<u32> candidate_docs;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `need`

```
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multiple of 32
 ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `needed`

```
    TransposeMatrix(query_token_centroids_scores.get(), centroids_scores_transposed.get(), FIXED_QUERY_TOKEN_NUM, n_centroids_);
    // release memory...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `new`

```
                if (doc_id >= n_docs_) {
                    // new added doc
                    break;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `now`

```
        } else {
            // now result_id_n > nprobe
            using ResultHandler = EMVBReservoirResultHandler<f32, u32>;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `nprobe`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `nullptr`

```
        // too few documents
        std::pair<u32, std::unique_ptr<u32[]>> result(candidate_documents.size(), nullptr);
        result.second = std::...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `num`

```
// For avx
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multi...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `numeric_limits`

```
                                                          residual_distances_ptr);
                f32 max_val = std::numeric_limits<f32>::lowest();
 ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## O

### `Out`

```
    if (!ptr) {
        UnrecoverableError("Out of memory!");
    }
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `out_second_stage`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::second_stage_filtering(auto selected_cnt_and_docs,
                                                           ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## P

### `pair`

```
    }
    return std::make_pair(std::move(candidate_docs), std::move(centroid_q_token_sim));
}
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `product_quantizer`

```
                                                                        const f32 th) const {
    const auto residual_pq_ip_table = product_quantizer_...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `product_quantizer_`

```
                                                                        const f32 th) const {
    const auto residual_pq_ip_table = product_quantizer_...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `ptr`

```

using UniquePtrF32Aligned = std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `push_back`

```
            const u32 argmax = std::distance(score_start_ptr, std::max_element(score_start_ptr, score_start_ptr + n_centroids_));
            closest_...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## Q

### `query`

```
        const auto doc_offset = doc_offsets_[doc_id];
        std::bitset<FIXED_QUERY_TOKEN_NUM> mask; // query token mask of this doc
        for (u3...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `query_ptr`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_topk_documents_selected(const f32 *query_ptr,
                   ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `query_res`

```
        second_stage_filtering(std::move(selected_cnt_and_docs), out_second_stage, std::move(query_token_centroids_scores));
    auto query_res = comp...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `query_token_centroids_scores`

```
                                                               const u32 out_second_stage,
                                                           ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `query_token_id`

```
        std::array<f32, FIXED_QUERY_TOKEN_NUM> maxs = {};
        for (u32 query_token_id = 0; query_token_id < FIXED_QUERY_TOKEN_NUM; ++query_token_i...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## R

### `Resize`

```
    ~ReuseableBuffer() { delete[] buffer_; }
    void Resize(const u32 num) {
        if (num > capacity_) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `ResultHandler`

```
            // now result_id_n > nprobe
            using ResultHandler = EMVBReservoirResultHandler<f32, u32>;
            ResultHandler result_handl...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `ReuseableBuffer`

```
template <typename T>
struct ReuseableBuffer {
    T *buffer_ = nullptr;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `ReuseableBuffer256Aligned`

```
template <typename T>
struct ReuseableBuffer256Aligned {
    T *buffer_ = nullptr;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `real_nprobe`

```
                                                   query_token_centroids_scores.get());
    const u32 real_nprobe = std::min(n_centroids_, nprobe);
  ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `reduce`

```
    }
    return std::reduce(maxs.begin(), maxs.end());
}
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `release`

```
    TransposeMatrix(query_token_centroids_scores.get(), centroids_scores_transposed.get(), FIXED_QUERY_TOKEN_NUM, n_centroids_);
    // release memory...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `remove_dup_cid`

```
    }
    std::unordered_set<u32> remove_dup_cid;
    std::vector<bool> doc_visited(n_docs_);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `requires`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
    requires((FIXED_QUERY_TOKEN_NUM % 32 == 0) && (FIXED_QUERY_TOKEN_NUM > 0))
struct GetMaxSimScoreOfDoc {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `reset`

```
    // release memory no longer needed
    query_token_centroids_scores.reset();
    using ResultHandler = EMVBReservoirResultHandler<f32, std::pair<u...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `residual_distances_buffer`

```
    ReuseableBuffer256Aligned<f32> distances_buffer;
    ReuseableBuffer256Aligned<f32> residual_distances_buffer;
    for (u32 selected_i = 0; select...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `residual_distances_ptr`

```
                residual_distances_buffer.Resize(doclen);
                const auto residual_distances_ptr = residual_distances_buffer.GetPtr();
    ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `residual_pq_ip_table`

```
                                                                        const f32 th) const {
    const auto residual_pq_ip_table = product_quantizer_...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `result`

```
import :emvb_search;
import :emvb_result_handler;
import :simd_init;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `result_cnt`

```
            result_handler.EndWithoutSort();
            const u32 result_cnt = result_handler.GetSize();
            assert(result_cnt == nprobe);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `result_handler`

```
import :emvb_search;
import :emvb_result_handler;
import :simd_init;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `result_id_n`

```
        const auto filtered_end = filter_scores_output_ids_func_ptr(filtered_centroid_ids.get(), th, score_start_ptr, n_centroids_);
        const u32...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `return`

```
    UniquePtrF32Aligned result(static_cast<f32 *>(ptr));
    return result;
}
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `reuse`

```
    std::vector<std::bitset<FIXED_QUERY_TOKEN_NUM>> centroid_q_token_sim(n_centroids_);
    // TODO: reuse space?
    auto filtered_centroid_ids = std...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `roaring_bitmap`

```
import :infinity_exception;
import :roaring_bitmap;
import :block_index;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `SegmentOffset`

```
    if (const bool use_bitmask = !bitmask.IsAllTrue(); use_bitmask) {
        BitmaskFilter<SegmentOffset> filter(bitmask);
        filter_doc(filter)...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `SimpleGetMaxSimScoreOfDoc`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
inline f32 SimpleGetMaxSimScoreOfDoc(const f32 *centroid_distances, const u32 doclen) {
    std::array<f32, FIXED...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `score`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `score_start_ptr`

```
    for (u32 i = 0; i < FIXED_QUERY_TOKEN_NUM; ++i) {
        const auto score_start_ptr = centroids_scores + i * n_centroids_;
        const auto fil...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `scores`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `search`

```

module infinity_core:emvb_search.impl;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `second`

```
        std::pair<u32, std::unique_ptr<u32[]>> result(candidate_documents.size(), nullptr);
        result.second = std::make_unique_for_overwrite<u32...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `second_stage_filtering`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::second_stage_filtering(auto selected_cnt_and_docs,
                      ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `selected_cnt`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::second_stage_filtering(auto selected_cnt_and_docs,
                      ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `selected_cnt_and_docs`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::second_stage_filtering(auto selected_cnt_and_docs,
                      ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `selected_docs`

```
    static_assert(std::is_same_v<decltype(query_token_centroids_scores), UniquePtrF32Aligned>);
    const auto &[selected_cnt, selected_docs] = select...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `selected_docs_centroid_scores`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_topk_documents_selected(const f32 *query_ptr,
                                                        ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `selected_i`

```
    ReuseableBuffer256Aligned<f32> residual_distances_buffer;
    for (u32 selected_i = 0; selected_i < selected_num; ++selected_i) {
        const au...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `selected_num`

```
    ResultHandler result_handler(k);
    auto &[selected_num, docs_centroid_scores_ptr] = selected_docs_centroid_scores;
    ReuseableBuffer<u32> embe...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `set`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const f32 th) const {
    std::vector<std::...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `simd_init`

```
import :emvb_result_handler;
import :simd_init;
import :emvb_simd_funcs;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `size`

```
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multiple of 32
 ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `size_t`

```

template <u32 FIXED_QUERY_TOKEN_NUM, std::size_t... I>
struct GetMaxSimSumUp<FIXED_QUERY_TOKEN_NUM, std::index_sequence<I...>> {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `sizeof`

```
auto Get256AlignedF32Array(const u32 elem_num) {
    const u32 alloc_bytes = (elem_num * sizeof(f32) + 31u) & (~(31u)); // need to be multiple of 32
 ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `src_start`

```
        const auto centroid_id = centroid_id_assignments_[doc_offset + j];
        const auto src_start = centroids_scores_transposed + centroid_id * ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `start`

```
    for (u32 i = 0; i < FIXED_QUERY_TOKEN_NUM; ++i) {
        const auto score_start_ptr = centroids_scores + i * n_centroids_;
        const auto fil...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `start_segment_offset`

```

// return docid: start from start_segment_offset
template <u32 FIXED_QUERY_TOKEN_NUM>
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `static`

```
    }
    UniquePtrF32Aligned result(static_cast<f32 *>(ptr));
    return result;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `static_assert`

```
                                                              auto centroid_q_token_sim) const {
    static_assert(std::is_same_v<typename decltype(ce...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `static_cast`

```
    }
    UniquePtrF32Aligned result(static_cast<f32 *>(ptr));
    return result;
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `struct`

```
template <u32 FIXED_QUERY_TOKEN_NUM, typename IndexSequence>
struct GetMaxSimSumUp;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `success`

```
    for (const auto &cid : closest_centroids_ids) {
        if (const auto [_, success] = remove_dup_cid.insert(cid); success) {
            const aut...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `sum_v`

```
                for (size_t j = 0; j < doclen; j++) {
                    const f32 sum_v = distances_ptr[j] + residual_distances_ptr[j];
            ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## T

### `TODO`

```
    std::vector<std::bitset<FIXED_QUERY_TOKEN_NUM>> centroid_q_token_sim(n_centroids_);
    // TODO: reuse space?
    auto filtered_centroid_ids = std...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `TransposeMatrix`

```
    auto centroids_scores_transposed = std::make_unique_for_overwrite<f32[]>(FIXED_QUERY_TOKEN_NUM * n_centroids_);
    TransposeMatrix(query_token_ce...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `TxnTimeStamp`

```
                                                                                                                  const BlockIndex *block_index,
     ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `template`

```

extern template class EMVBSharedVec<u32>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `thresh`

```
                                                                                                                  const u32 nprobe,
                  ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `thresh_query`

```
                                                                                                                  const u32 k,
                       ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `token`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const f32 th) const {
    std::vector<std::...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `too`

```
    if (n_doc_to_score >= candidate_documents.size()) [[unlikely]] {
        // too few documents
        std::pair<u32, std::unique_ptr<u32[]>> resul...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `transpose`

```
template <u32 FIXED_QUERY_TOKEN_NUM>
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::compute_ip_of_vectors_in_doc_with_centroids(const u32 doc_id, const f32 *...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `true`

```
                    candidate_docs.push_back(doc_id);
                    doc_visited[doc_id] = true;
                }
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `tuple`

```
    result_handler.EndSort();
    return std::make_tuple(result_handler.GetSize(), result_handler.GetDistancePtr(), result_handler.GetIdPtr());
}
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `typename`

```
                                                              auto centroid_q_token_sim) const {
    static_assert(std::is_same_v<typename decltype(ce...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## U

### `UniquePtrF32Aligned`

```

using UniquePtrF32Aligned = std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!ptr) {
        UnrecoverableError("Out of memory!");
    }
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `u32`

```

extern template class EMVBSharedVec<u32>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `unique_ptr`

```

using UniquePtrF32Aligned = std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `unlikely`

```
    static_assert(std::is_same_v<typename decltype(centroid_q_token_sim)::value_type, std::bitset<FIXED_QUERY_TOKEN_NUM>>);
    if (n_doc_to_score >= ...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `unordered_set`

```
    }
    std::unordered_set<u32> remove_dup_cid;
    std::vector<bool> doc_visited(n_docs_);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `use_bitmask`

```
    };
    if (const bool use_bitmask = !bitmask.IsAllTrue(); use_bitmask) {
        BitmaskFilter<SegmentOffset> filter(bitmask);
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `using`

```

using UniquePtrF32Aligned = std::unique_ptr<f32[], decltype([](f32 *p) { std::free(p); })>;

```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `value_type`

```
                                                              auto centroid_q_token_sim) const {
    static_assert(std::is_same_v<typename decltype(ce...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `vector`

```
auto EMVBSearch<FIXED_QUERY_TOKEN_NUM>::find_candidate_docs(const f32 *centroids_scores, const u32 nprobe, const f32 th) const {
    std::vector<std::...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `void`

```
    ~ReuseableBuffer() { delete[] buffer_; }
    void Resize(const u32 num) {
        if (num > capacity_) {
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](emvb_search_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
