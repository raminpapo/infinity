# Keywords Index: product_quantizer_impl.cpp

**Source:** `src/storage/knn_index/emvb/product_quantizer_impl.cpp`
**Total Keywords:** 302

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Add`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::AddEmbeddings(const f32 *embe...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `AddEmbeddings`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::AddEmbeddings(const f32 *embe...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Append`

```
        }
        file_handle.Append(centroids_v.data(), subspace_centroid_data_size * sizeof(typename std::decay_t<decltype(centroids_v)>::value_type...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `array`

```
            buffer_ptr += subspace_centroid_num_;
            std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> &encoded_target = *copy_output_iter;
   ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `auto`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `avg`

```
            LOG_INFO(fmt::format("OPQ encode_decode error: {}", rotate_error));
            LOG_INFO(fmt::format("OPQ encode_decode error avg: {}", ro...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `begin`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
std::unique_ptr<f32[]> PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::DecodeEmbedd...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `bigger`

```
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) {
    auto error_msg = fmt::format("...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `bits`

```

std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQ(const u32 pq_subspace_num, const u32 pq_subspace_bits, const u32 embedding_dimension) {
    if (embe...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `block`

```
    if constexpr (false) {
        // TODO: Fix svd, and remove this code block.
        matrixA_multiply_matrixB_output_to_C(embedding_data,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `buffer`

```
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *embedding_data, const u32 embedding_num, auto output_iter) const {
    const ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `buffer_ptr`

```
        const auto &c_norm_data = subspace_centroid_norms_neg_half[j];
        const f32 *buffer_ptr = buffer.get();
        auto copy_output_iter = o...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `CblasNoTrans`

```
    for (u32 j = 0; j < SUBSPACE_NUM; ++j) {
        MlasGemm(CblasNoTrans,
                 CblasTrans,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `CblasTrans`

```
        MlasGemm(CblasNoTrans,
                 CblasTrans,
                 embedding_num,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `c_norm_data`

```
        // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (x*y - 0.5*y^2))
        const auto &c_norm_data...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `centroid`

```
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *embedding_data, const u32 embedding_num, auto output_iter) const {
    const ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `centroid_cnt_result`

```
        // k-means
        const auto centroid_cnt_result = GetKMeansCentroids(MetricType::kMetricL2,
                                                ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `centroid_data`

```
PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::PQ(const u32 subspace_dimension) : subspace_dimension_(subspace_dimension) {
    const u32 subspace_centroid_...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `centroid_id`

```
    }
    for (const auto centroid_id : *encoded_embedding_ptr_) {
        result += ip_table[centroid_id * query_num];
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `centroids`

```
                 dimension_,
                 subspace_centroids_[j].data(),
                 subspace_dimension_,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `centroids_v`

```
    const u32 subspace_centroid_data_size = subspace_centroid_num_ * subspace_dimension_;
    for (auto &centroids_v : subspace_centroids_) {
        ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `chrono`

```
    for (u32 i = 0; i < 6; ++i) {
        const auto time_0 = std::chrono::high_resolution_clock::now();
        matrixA_multiply_matrixB_output_to_C(...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `code`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `compute`

```
        }
        // compute norms
        auto &norms = this->subspace_centroid_norms_neg_half[i];
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `const`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `constexpr`

```
    const auto encoded_transformed = std::make_unique_for_overwrite<std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>[]>(embedding_num);
    if constexp...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `copy_dst`

```
        const f32 *copy_src = embedding_data + i * subspace_dimension_;
        f32 *copy_dst = part_train_data.get();
        for (u32 j = 0; j < emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `copy_ip_table`

```
    for (u32 i = 0; i < embedding_num; ++i) {
        auto copy_ip_table = ip_table;
        f32 result_i = 0.0f;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `copy_n`

```
            const auto src_from = subspace_centroids_[j].data() + encoded_embedding[j] * subspace_dimension_;
            std::copy_n(src_from, subspa...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `copy_output_iter`

```
        const f32 *buffer_ptr = buffer.get();
        auto copy_output_iter = output_iter;
        for (u32 i = 0; i < embedding_num; ++i) {
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `copy_src`

```
        // copy subspace data
        const f32 *copy_src = embedding_data + i * subspace_dimension_;
        f32 *copy_dst = part_train_data.get();
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `current_max_subspace_num`

```

constexpr u32 current_max_subspace_num = 128;

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## D

### `DecodeEmbedding`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
std::unique_ptr<f32[]> PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::DecodeEmbedd...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `data`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `decay_t`

```
        }
        file_handle.Append(centroids_v.data(), subspace_centroid_data_size * sizeof(typename std::decay_t<decltype(centroids_v)>::value_type...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `decltype`

```
        }
        file_handle.Append(centroids_v.data(), subspace_centroid_data_size * sizeof(typename std::decay_t<decltype(centroids_v)>::value_type...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `decoded_encoded`

```
            PQ_BASE::EncodeEmbedding(transformed_embedding.get(), embedding_num, encoded_transformed.get());
            const auto decoded_encoded = ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `decoded_encoded_final`

```
        PQ_BASE::EncodeEmbedding(transformed_embedding.get(), embedding_num, encoded_transformed.get());
        const auto decoded_encoded_final = PQ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `diff`

```
        PQ_BASE::Train(transformed_embedding.get(), embedding_num, iter_cnt);
        // diff
        {
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `dimension`

```
    const auto buffer = std::make_unique_for_overwrite<f32[]>(embedding_num * subspace_centroid_num_);
    const f32 *part_embedding = embedding_data;...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `dimension_`

```
    const auto buffer = std::make_unique_for_overwrite<f32[]>(embedding_num * subspace_centroid_num_);
    const f32 *part_embedding = embedding_data;...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `distance`

```
import :kmeans_partition;
import :vector_distance;
import :index_base;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `duration`

```
            std::ostringstream oss;
            oss << "OPQ loop: " << i << ", train time: " << std::chrono::duration_cast<std::chrono::duration<float...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `duration_cast`

```
            std::ostringstream oss;
            oss << "OPQ loop: " << i << ", train time: " << std::chrono::duration_cast<std::chrono::duration<float...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## E

### `EMVBProductQuantizer`

```
template <std::unsigned_integral T>
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `EMVBSVDSolve`

```
        //  TODO: verify svd
        EMVBSVDSolve(this->dimension_, square_for_svd.get(), svd_u.get(), svd_v.get());
        // update matrix R
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `EncodeEmbedding`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `eigen_svd`

```
import :local_file_handle;
import :eigen_svd;

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `element_type`

```
    // save matrix R
    file_handle.Append(matrix_R_.get(), this->dimension_ * this->dimension_ * sizeof(typename decltype(matrix_R_)::element_type))...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `embedding`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `embedding_data`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `embedding_dimension`

```

std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQ(const u32 pq_subspace_num, const u32 pq_subspace_bits, const u32 embedding_dimension) {
    if (embe...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `embedding_id`

```
    std::unique_lock lock(this->rw_mutex_);
    const u32 old_embedding_cnt = this->next_embedding_id_;
    const u32 next_end = old_embedding_cnt + e...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `embedding_num`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `embedding_offset`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::GetMultipleIPDistance(const u3...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `emvb_product_quantization`

```

import :emvb_product_quantization;
import :mlas_matrix_multiply;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encode_decode`

```
            const auto rotate_error = L2Distance<f32>(transformed_embedding.get(), decoded_encoded.get(), embedding_num * this->dimension_);
         ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded`

```
            buffer_ptr += subspace_centroid_num_;
            std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> &encoded_target = *copy_output_iter;
   ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_buffer`

```
    // step 2. use PQ encoder
    const auto encoded_buffer = std::make_unique_for_overwrite<std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>[]>(embedd...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_embedding`

```
    for (u32 i = 0; i < embedding_num; ++i) {
        const std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> &encoded_embedding = *input_iter_begin;
  ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_embedding_data`

```
    this->next_embedding_id_ = next_end;
    this->encoded_embedding_data_.resize(next_end);
    auto encoded_embedding_output_iter = this->encoded_em...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_embedding_data_`

```
    this->next_embedding_id_ = next_end;
    this->encoded_embedding_data_.resize(next_end);
    auto encoded_embedding_output_iter = this->encoded_em...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_embedding_data_size`

```
    }
    const u32 encoded_embedding_data_size = this->encoded_embedding_data_.size();
    if (encoded_embedding_data_size != this->next_embedding_id...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_embedding_output_iter`

```
    this->encoded_embedding_data_.resize(next_end);
    auto encoded_embedding_output_iter = this->encoded_embedding_data_.begin() + old_embedding_cnt...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_embedding_ptr_`

```
    const u32 stride = subspace_centroid_num_ * query_num;
    const std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> *encoded_embedding_ptr_ = nullptr...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_embedding_ptrs`

```
    using PtrT = const std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> *;
    const auto encoded_embedding_ptrs = std::make_unique_for_overwrite<PtrT[...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_target`

```
            buffer_ptr += subspace_centroid_num_;
            std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> &encoded_target = *copy_output_iter;
   ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoded_transformed`

```
    const auto transformed_embedding = std::make_unique_for_overwrite<f32[]>(embedding_num * this->dimension_);
    const auto encoded_transformed = s...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `encoder`

```
    matrixA_multiply_matrixB_output_to_C(embedding_data, matrix_R_.get(), embedding_num, this->dimension_, this->dimension_, input_buffer.get());
    ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `equal`

```
                const auto error_info =
                    fmt::format("centroids size {} not equal to expected size {}", subspace_centroids_[i].size...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `equivalently`

```
        part_embedding += subspace_dimension_;
        // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `error`

```
        if (centroid_cnt_result != subspace_centroid_num_) {
            const auto error_info = fmt::format("KMeans failed to find {} centroids for s...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `error_info`

```
        if (centroid_cnt_result != subspace_centroid_num_) {
            const auto error_info = fmt::format("KMeans failed to find {} centroids for s...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `error_msg`

```
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) {
    auto error_msg = fmt::format("...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `every`

```
        part_embedding += subspace_dimension_;
        // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `expected`

```
                const auto error_info =
                    fmt::format("centroids size {} not equal to expected size {}", subspace_centroids_[i].size...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## F

### `Fix`

```
    if constexpr (false) {
        // TODO: Fix svd, and remove this code block.
        matrixA_multiply_matrixB_output_to_C(embedding_data,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `f32`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `failed`

```
        if (centroid_cnt_result != subspace_centroid_num_) {
            const auto error_info = fmt::format("KMeans failed to find {} centroids for s...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `false`

```
    const auto encoded_transformed = std::make_unique_for_overwrite<std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>[]>(embedding_num);
    if constexp...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `file_handle`

```
import :infinity_exception;
import :local_file_handle;
import :eigen_svd;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `fill_n`

```
    // step 1. set R to I
    std::fill_n(matrix_R_.get(), this->dimension_ * this->dimension_, 0.0f);
    for (u32 i = 0; i < this->dimension_; ++i) ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `final`

```
        PQ_BASE::EncodeEmbedding(transformed_embedding.get(), embedding_num, encoded_transformed.get());
        const auto decoded_encoded_final = PQ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `find`

```
        part_embedding += subspace_dimension_;
        // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `float`

```
            std::ostringstream oss;
            oss << "OPQ loop: " << i << ", train time: " << std::chrono::duration_cast<std::chrono::duration<float...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `fmt`

```
        if (centroid_cnt_result != subspace_centroid_num_) {
            const auto error_info = fmt::format("KMeans failed to find {} centroids for s...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `format`

```
        if (centroid_cnt_result != subspace_centroid_num_) {
            const auto error_info = fmt::format("KMeans failed to find {} centroids for s...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## G

### `GetEMVBOPQ`

```
template <std::unsigned_integral T>
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `GetEMVBOPQT`

```
template <std::unsigned_integral T>
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `GetEMVBOPQT_Helper`

```
template <std::unsigned_integral T>
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `GetIPDistanceTable`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
std::unique_ptr<f32[]> OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::GetIPDistan...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `GetKMeansCentroids`

```
        // k-means
        const auto centroid_cnt_result = GetKMeansCentroids(MetricType::kMetricL2,
                                                ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `GetMultipleIPDistance`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::GetMultipleIPDistance(const u3...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `GetSingleIPDistance`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
f32 PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::GetSingleIPDistance(const u32 e...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `get`

```
                 0.0f,
                 buffer.get(),
                 subspace_centroid_num_,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## H

### `high_resolution_clock`

```
    for (u32 i = 0; i < 6; ++i) {
        const auto time_0 = std::chrono::high_resolution_clock::now();
        matrixA_multiply_matrixB_output_to_C(...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `import`

```

import :emvb_product_quantization;
import :mlas_matrix_multiply;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `inc`

```

#include "inc/mlas.h"

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `include`

```

#include "inc/mlas.h"

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `index_base`

```
import :vector_distance;
import :index_base;
import :logger;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:product_quantizer.impl;

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:product_quantizer.impl;

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :local_file_handle;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `inner`

```
                                                             q_buffer.get());
    // step 2. compute the inner products
    const f32 *subspace_query_...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `input_buffer`

```
    // step 1. rotate by R
    const auto input_buffer = std::make_unique_for_overwrite<f32[]>(embedding_num * this->dimension_);
    matrixA_multiply...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `input_iter_begin`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
std::unique_ptr<f32[]> PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::DecodeEmbedd...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `instantiation`

```
    auto error_msg = fmt::format("requested pq_subspace_num {} bigger than max value: {}.", pq_subspace_num, current_max_subspace_num);
    error_msg ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `ip_table`

```
                                                                 const u32 query_num,
                                                                ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `iter_cnt`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Train(const f32 *embedding_dat...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `KMeans`

```
        // k-means
        const auto centroid_cnt_result = GetKMeansCentroids(MetricType::kMetricL2,
                                                ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `kmeans_partition`

```
import :mlas_matrix_multiply;
import :kmeans_partition;
import :vector_distance;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## L

### `L2Distance`

```
            const auto decoded_encoded = PQ_BASE::DecodeEmbedding(encoded_transformed.get(), embedding_num); // embedding_num * dimension_
           ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `L2Norm`

```
        for (u32 j = 0; j < subspace_centroid_num_; ++j) {
            norms[j] = -0.5f * L2NormSquare<f32, f32, u32>(centroid_data, subspace_dimensio...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `L2NormSquare`

```
        for (u32 j = 0; j < subspace_centroid_num_; ++j) {
            norms[j] = -0.5f * L2NormSquare<f32, f32, u32>(centroid_data, subspace_dimensio...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `LOG_ERROR`

```
    error_msg += " Please Add instantiation of OPQ with a bigger SUBSPACE_NUM value.";
    LOG_ERROR(error_msg);
    return nullptr;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `LOG_INFO`

```
            const auto rotate_error = L2Distance<f32>(transformed_embedding.get(), decoded_encoded.get(), embedding_num * this->dimension_);
         ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Load`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Load(LocalFileHandle &file_ha...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `LocalFileHandle`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Save(LocalFileHandle &file_ha...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `load`

```
    }
    // load matrix R
    file_handle.Read(matrix_R_.get(), this->dimension_ * this->dimension_ * sizeof(typename decltype(matrix_R_)::element_ty...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `local_file_handle`

```
import :infinity_exception;
import :local_file_handle;
import :eigen_svd;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `lock`

```
void OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Train(const f32 *embedding_data, const u32 embedding_num, const u32 iter_cnt) {
    std::unique_lock lo...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `logger`

```
import :index_base;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `loop`

```
    auto old_R = std::make_unique_for_overwrite<f32[]>(this->dimension_ * this->dimension_);
    const u32 loop_short = std::min<u32>(3, (iter_cnt + 1...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `loop_long`

```
    const u32 loop_middle = std::max<u32>(3, (iter_cnt + 1) / 2);
    const u32 loop_long = iter_cnt;
    for (u32 i = 0; i < 6; ++i) {
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `loop_middle`

```
    const u32 loop_short = std::min<u32>(3, (iter_cnt + 1) / 2);
    const u32 loop_middle = std::max<u32>(3, (iter_cnt + 1) / 2);
    const u32 loop_...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `loop_short`

```
    auto old_R = std::make_unique_for_overwrite<f32[]>(this->dimension_ * this->dimension_);
    const u32 loop_short = std::min<u32>(3, (iter_cnt + 1...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `lowest`

```
        for (u32 i = 0; i < embedding_num; ++i) {
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
            u32 max_id = 0;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## M

### `MetricType`

```
        // k-means
        const auto centroid_cnt_result = GetKMeansCentroids(MetricType::kMetricL2,
                                                ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `MlasGemm`

```
    for (u32 j = 0; j < SUBSPACE_NUM; ++j) {
        MlasGemm(CblasNoTrans,
                 CblasTrans,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `make_unique`

```
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *embedding_data, const u32 embedding_num, auto output_iter) const {
    const ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *embedding_data, const u32 embedding_num, auto output_iter) const {
    const ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `matrix`

```
import :emvb_product_quantization;
import :mlas_matrix_multiply;
import :kmeans_partition;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `max`

```
        part_embedding += subspace_dimension_;
        // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `max_id`

```
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
            u32 max_id = 0;
            for (u32 k = 0; k < subspace_centroid_n...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `max_neg_distance`

```
        for (u32 i = 0; i < embedding_num; ++i) {
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
            u32 max_id = 0;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `means`

```
import :mlas_matrix_multiply;
import :kmeans_partition;
import :vector_distance;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `milli`

```
            std::ostringstream oss;
            oss << "OPQ loop: " << i << ", train time: " << std::chrono::duration_cast<std::chrono::duration<float...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `min`

```
        part_embedding += subspace_dimension_;
        // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `mlas`

```

#include "inc/mlas.h"

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `mlas_matrix_multiply`

```
import :emvb_product_quantization;
import :mlas_matrix_multiply;
import :kmeans_partition;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `move`

```
    if constexpr (false) {
        // TODO: Fix svd, and remove this code block.
        matrixA_multiply_matrixB_output_to_C(embedding_data,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `multiple`

```
    if (embedding_dimension % pq_subspace_num != 0) {
        const auto error_info = fmt::format("embedding dimension {} is not a multiple of subspac...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `neg_distance`

```
        for (u32 i = 0; i < embedding_num; ++i) {
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
            u32 max_id = 0;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `next_embedding_id_`

```
    std::unique_lock lock(this->rw_mutex_);
    const u32 old_embedding_cnt = this->next_embedding_id_;
    const u32 next_end = old_embedding_cnt + e...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `next_end`

```
    const u32 old_embedding_cnt = this->next_embedding_id_;
    const u32 next_end = old_embedding_cnt + embedding_num;
    this->next_embedding_id_ =...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `norms`

```
        // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (x*y - 0.5*y^2))
        const auto &c_norm_data...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `norms_v`

```
    }
    for (const auto &norms_v : this->subspace_centroid_norms_neg_half) {
        file_handle.Append(norms_v.data(), norms_v.size() * sizeof(type...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `now`

```
    for (u32 i = 0; i < 6; ++i) {
        const auto time_0 = std::chrono::high_resolution_clock::now();
        matrixA_multiply_matrixB_output_to_C(...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `nullptr`

```
                 subspace_centroid_num_,
                 nullptr);
        part_embedding += subspace_dimension_;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `num`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `number`

```
    if (embedding_dimension % pq_subspace_num != 0) {
        const auto error_info = fmt::format("embedding dimension {} is not a multiple of subspac...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `numeric_limits`

```
        for (u32 i = 0; i < embedding_num; ++i) {
            f32 max_neg_distance = std::numeric_limits<f32>::lowest();
            u32 max_id = 0;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## O

### `OPQ`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::OPQ(const u32 subspace_dimension) ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `old`

```
    const auto svd_v = std::make_unique_for_overwrite<f32[]>(this->dimension_ * this->dimension_);
    auto old_R = std::make_unique_for_overwrite<f32...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `old_embedding_cnt`

```
    std::unique_lock lock(this->rw_mutex_);
    const u32 old_embedding_cnt = this->next_embedding_id_;
    const u32 next_end = old_embedding_cnt + e...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `oss`

```
        {
            std::ostringstream oss;
            oss << "OPQ loop: " << i << ", train time: " << std::chrono::duration_cast<std::chrono::dura...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `ostringstream`

```
        {
            std::ostringstream oss;
            oss << "OPQ loop: " << i << ", train time: " << std::chrono::duration_cast<std::chrono::dura...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `output_iter`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `output_ptr`

```
    auto result = std::make_unique_for_overwrite<f32[]>(embedding_num * dimension_);
    auto output_ptr = result.get();
    for (u32 i = 0; i < embed...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `output_stride`

```
    f32 *output_ptr = result.get();
    const u32 output_stride = this->subspace_centroid_num_ * query_num;
    for (u32 i = 0; i < SUBSPACE_NUM; ++i)...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## P

### `PQ_BASE`

```
                                             transformed_embedding.get());
        PQ_BASE::Train(transformed_embedding.get(), embedding_num, iter_cnt...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Please`

```
    auto error_msg = fmt::format("requested pq_subspace_num {} bigger than max value: {}.", pq_subspace_num, current_max_subspace_num);
    error_msg ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `PtrT`

```
    const u32 stride = subspace_centroid_num_ * query_num;
    using PtrT = const std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> *;
    const auto en...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `part_embedding`

```
    const auto buffer = std::make_unique_for_overwrite<f32[]>(embedding_num * subspace_centroid_num_);
    const f32 *part_embedding = embedding_data;...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `part_train_data`

```
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Train(const f32 *embedding_data, const u32 embedding_num, const u32 iter_cnt) {
    const auto part_trai...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `pq_subspace_bits`

```

std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQ(const u32 pq_subspace_num, const u32 pq_subspace_bits, const u32 embedding_dimension) {
    if (embe...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `pq_subspace_num`

```
template <std::unsigned_integral T>
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `product_quantizer`

```

module infinity_core:product_quantizer.impl;

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `products`

```
                                                             q_buffer.get());
    // step 2. compute the inner products
    const f32 *subspace_query_...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## Q

### `q_buffer`

```
    // step 1. rotate by R
    const auto q_buffer = std::make_unique_for_overwrite<f32[]>(this->dimension_ * query_num);
    transpose_matrixA_multip...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `query_data`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
std::unique_ptr<f32[]> OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::GetIPDistan...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `query_id`

```
f32 PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::GetSingleIPDistance(const u32 embedding_id,
                                                             ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `query_num`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
std::unique_ptr<f32[]> OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::GetIPDistan...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## R

### `R_diff`

```
        {
            const auto R_diff = L2Distance<f32>(old_R.get(), matrix_R_.get(), this->dimension_ * this->dimension_);
            LOG_INFO(fmt...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Read`

```
        centroids_v.resize(subspace_centroid_data_size);
        file_handle.Read(centroids_v.data(), subspace_centroid_data_size * sizeof(typename st...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `remove`

```
    if constexpr (false) {
        // TODO: Fix svd, and remove this code block.
        matrixA_multiply_matrixB_output_to_C(embedding_data,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `requested`

```
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) {
    auto error_msg = fmt::format("...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `resize`

```
    for (auto &centroids_v : subspace_centroids_) {
        centroids_v.resize(subspace_centroid_data_size);
    }
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `result`

```
std::unique_ptr<f32[]> PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::DecodeEmbedding(auto input_iter_begin, const u32 embedding_num) const {
    auto resul...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `result_i`

```
        auto copy_ip_table = ip_table;
        f32 result_i = 0.0f;
        for (const auto centroid_id : *encoded_embedding_ptrs[i]) {
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `rotate`

```
            const auto decoded_encoded = PQ_BASE::DecodeEmbedding(encoded_transformed.get(), embedding_num); // embedding_num * dimension_
           ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `rotate_error`

```
            const auto decoded_encoded = PQ_BASE::DecodeEmbedding(encoded_transformed.get(), embedding_num); // embedding_num * dimension_
           ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `rotate_error_final`

```
        const auto decoded_encoded_final = PQ_BASE::DecodeEmbedding(encoded_transformed.get(), embedding_num); // embedding_num * dimension_
        c...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `rw_mutex_`

```
void OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Train(const f32 *embedding_data, const u32 embedding_num, const u32 iter_cnt) {
    std::unique_lock lo...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## S

### `SUBSPACE_CENTROID_TAG`

```

template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *em...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `SUBSPACE_NUM`

```

template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *em...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Save`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Save(LocalFileHandle &file_ha...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `save`

```
    PQ_BASE::EncodeEmbedding(input_buffer.get(), embedding_num, encoded_buffer.get());
    // step 3. save encoded data
    std::unique_lock lock(this...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `set`

```
    std::unique_lock lock(this->rw_mutex_);
    // step 1. set R to I
    std::fill_n(matrix_R_.get(), this->dimension_ * this->dimension_, 0.0f);
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `shared_lock`

```
    {
        std::shared_lock lock(this->rw_mutex_);
    }
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `size`

```
    const auto buffer = std::make_unique_for_overwrite<f32[]>(embedding_num * subspace_centroid_num_);
    const f32 *part_embedding = embedding_data;...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `sizeof`

```
        }
        file_handle.Append(centroids_v.data(), subspace_centroid_data_size * sizeof(typename std::decay_t<decltype(centroids_v)>::value_type...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `square_for_svd`

```
    }
    const auto square_for_svd = std::make_unique_for_overwrite<f32[]>(this->dimension_ * this->dimension_);
    const auto svd_u = std::make_uni...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `src_from`

```
        for (u32 j = 0; j < SUBSPACE_NUM; ++j) {
            const auto src_from = subspace_centroids_[j].data() + encoded_embedding[j] * subspace_dim...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `step`

```
    std::unique_lock lock(this->rw_mutex_);
    // step 1. set R to I
    std::fill_n(matrix_R_.get(), this->dimension_ * this->dimension_, 0.0f);
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `stride`

```
    const auto buffer = std::make_unique_for_overwrite<f32[]>(embedding_num * subspace_centroid_num_);
    const f32 *part_embedding = embedding_data;...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace`

```
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *embedding_data, const u32 embedding_num, auto output_iter) const {
    const ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace_centroid_data_size`

```
PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::PQ(const u32 subspace_dimension) : subspace_dimension_(subspace_dimension) {
    const u32 subspace_centroid_...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace_centroid_norms_neg_half`

```
        // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (x*y - 0.5*y^2))
        const auto &c_norm_data...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace_centroid_num_`

```
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *embedding_data, const u32 embedding_num, auto output_iter) const {
    const ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace_centroids_`

```
                 dimension_,
                 subspace_centroids_[j].data(),
                 subspace_dimension_,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace_dimension`

```
    const auto buffer = std::make_unique_for_overwrite<f32[]>(embedding_num * subspace_centroid_num_);
    const f32 *part_embedding = embedding_data;...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace_dimension_`

```
    const auto buffer = std::make_unique_for_overwrite<f32[]>(embedding_num * subspace_centroid_num_);
    const f32 *part_embedding = embedding_data;...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace_query_ptr`

```
    // step 2. compute the inner products
    const f32 *subspace_query_ptr = q_buffer.get();
    const u32 subspace_query_stride = this->subspace_dim...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `subspace_query_stride`

```
    const f32 *subspace_query_ptr = q_buffer.get();
    const u32 subspace_query_stride = this->subspace_dimension_ * query_num;
    f32 *output_ptr =...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `support`

```
    if (pq_subspace_num < I) {
        auto error_info = fmt::format("unsupported pq subspace num: {}", pq_subspace_num);
        error_info += " Plea...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `svd`

```
import :local_file_handle;
import :eigen_svd;

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `svd_u`

```
    const auto square_for_svd = std::make_unique_for_overwrite<f32[]>(this->dimension_ * this->dimension_);
    const auto svd_u = std::make_unique_fo...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `svd_v`

```
    const auto svd_u = std::make_unique_for_overwrite<f32[]>(this->dimension_ * this->dimension_);
    const auto svd_v = std::make_unique_for_overwri...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `swap`

```
        // update matrix R
        std::swap(old_R, matrix_R_);
        matrixA_multiply_transpose_matrixB_output_to_C(svd_u.get(),
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## T

### `TODO`

```
    if constexpr (false) {
        // TODO: Fix svd, and remove this code block.
        matrixA_multiply_matrixB_output_to_C(embedding_data,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `Train`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Train(const f32 *embedding_dat...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `template`

```

template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *em...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `than`

```
std::unique_ptr<EMVBProductQuantizer> GetEMVBOPQT_Helper(const u32 pq_subspace_num, const u32 subspace_dimension) {
    auto error_msg = fmt::format("...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `time`

```
    }
    // step 2. train R for iter_cnt times
    const auto transformed_embedding = std::make_unique_for_overwrite<f32[]>(embedding_num * this->dim...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `time_0`

```
    for (u32 i = 0; i < 6; ++i) {
        const auto time_0 = std::chrono::high_resolution_clock::now();
        matrixA_multiply_matrixB_output_to_C(...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `time_1`

```
        PQ_BASE::Train(transformed_embedding.get(), embedding_num, train_iter_cnt);
        const auto time_1 = std::chrono::high_resolution_clock::no...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `time_2`

```
        }
        const auto time_2 = std::chrono::high_resolution_clock::now();
        {
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `time_3`

```
                                                       matrix_R_.get());
        const auto time_3 = std::chrono::high_resolution_clock::now();
      ...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `times`

```
    }
    // step 2. train R for iter_cnt times
    const auto transformed_embedding = std::make_unique_for_overwrite<f32[]>(embedding_num * this->dim...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `train`

```
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Train(const f32 *embedding_data, const u32 embedding_num, const u32 iter_cnt) {
    const auto part_trai...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `train_iter_cnt`

```
                                             transformed_embedding.get());
        const u32 train_iter_cnt = i < 3 ? loop_short : (i < 5 ? loop_middl...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `transform`

```
    // step 2. train R for iter_cnt times
    const auto transformed_embedding = std::make_unique_for_overwrite<f32[]>(embedding_num * this->dimension...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `transformed_embedding`

```
    // step 2. train R for iter_cnt times
    const auto transformed_embedding = std::make_unique_for_overwrite<f32[]>(embedding_num * this->dimension...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `typename`

```
        }
        file_handle.Append(centroids_v.data(), subspace_centroid_data_size * sizeof(typename std::decay_t<decltype(centroids_v)>::value_type...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `UnrecoverableError`

```
            const auto error_info = fmt::format("KMeans failed to find {} centroids for subspace", subspace_centroid_num_);
            UnrecoverableE...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `u16`

```
    if (pq_subspace_bits == 16) {
        return GetEMVBOPQT<u16>(pq_subspace_num, subspace_dimension);
    }
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `u32`

```

template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *em...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `unique_lock`

```
void OPQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::Train(const f32 *embedding_data, const u32 embedding_num, const u32 iter_cnt) {
    std::unique_lock lo...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `unique_ptr`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
std::unique_ptr<f32[]> PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::DecodeEmbedd...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `unsigned_integral`

```

template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *em...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `unsupported`

```
    if (pq_subspace_num < I) {
        auto error_info = fmt::format("unsupported pq subspace num: {}", pq_subspace_num);
        error_info += " Plea...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `update`

```
        }
        // update R
        PQ_BASE::EncodeEmbedding(transformed_embedding.get(), embedding_num, encoded_transformed.get());
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `using`

```
    const u32 stride = subspace_centroid_num_ * query_num;
    using PtrT = const std::array<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM> *;
    const auto en...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `value`

```
        }
        file_handle.Append(centroids_v.data(), subspace_centroid_data_size * sizeof(typename std::decay_t<decltype(centroids_v)>::value_type...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `value_type`

```
        }
        file_handle.Append(centroids_v.data(), subspace_centroid_data_size * sizeof(typename std::decay_t<decltype(centroids_v)>::value_type...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `vector_distance`

```
import :kmeans_partition;
import :vector_distance;
import :index_base;
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `verify`

```
                                                       square_for_svd.get());
        //  TODO: verify svd
        EMVBSVDSolve(this->dimension_, squa...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `void`

```
template <std::unsigned_integral SUBSPACE_CENTROID_TAG, u32 SUBSPACE_NUM>
void PQ<SUBSPACE_CENTROID_TAG, SUBSPACE_NUM>::EncodeEmbedding(const f32 *emb...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)

### `your`

```
        auto error_info = fmt::format("unsupported pq subspace num: {}", pq_subspace_num);
        error_info += " Please Add instantiation of OPQ wit...
```

[↑ Back to docs](product_quantizer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
