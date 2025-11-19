# Keywords Index: ivf_index_storage_parts_impl.cpp

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_storage_parts_impl.cpp`
**Total Keywords:** 459

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Append`

```
    virtual void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `AppendCodes`

```
    virtual void ExtractCodes(u32 idx, u32 *output_codes) const = 0;
    virtual void AppendCodes(const u32 *input_codes) = 0;
};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `AppendOneEmbedding`

```

    virtual void AppendOneEmbedding(const void *embedding_ptr,
                                    SegmentOffset segment_offset,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ApplyEmbeddingDataTypeToFunc`

```
                [part_id, embedding_dimension, embedding_data_type]<EmbeddingDataType plain_data_type>() -> std::unique_ptr<IVF_Part_Storage> {
      ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `a_mult_b_plus_c_minus_x_2`

```
                const auto b_plus_c_minus_x = std::make_unique_for_overwrite<f32[]>(dimension);
                const auto a_mult_b_plus_c_minus_x_2 =...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `a_ptr`

```
    const f32 *x_ptr_ = nullptr;
    const f32 *a_ptr_ = nullptr;
    f32 x_l2_ = 0.0f;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `a_ptr_`

```
    const f32 *x_ptr_ = nullptr;
    const f32 *a_ptr_ = nullptr;
    f32 x_l2_ = 0.0f;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `a_square`

```
    std::unique_ptr<f32[]> x_mult_a_;
    std::unique_ptr<f32[]> a_square_;
    f32 get_x_l2() {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `a_square_`

```
    std::unique_ptr<f32[]> x_mult_a_;
    std::unique_ptr<f32[]> a_square_;
    f32 get_x_l2() {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `access_pos`

```
        for (u32 i = 0; i < subspace_num_; ++i) {
            const auto access_pos = read_pos >> 1;
            output_codes[i] = ((read_pos & 1) ? (...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `add_result_func`

```
                             const std::function<bool(SegmentOffset)> &satisfy_filter_func,
                             const std::function<void(f32,...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `all`

```
// r = a * n + b (*: Hadamard product), v = c + r + e
// common a, b for all residuals
// n in [0, 15) or [0, 255)
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `auto`

```
    }
    const auto &get_x_mult_a() {
        if (!x_mult_a_) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `BFloat16T`

```
            case EmbeddingDataType::kElemBFloat16: {
                row_memory_cost_ += sizeof(BFloat16T) * embedding_dimension;
                brea...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `BaseT`

```
class IVF_Parts_Storage_T final : public IVF_Parts_Storage_Info<t> {
    using BaseT = IVF_Parts_Storage_Info<t>;
    static_assert(std::derived_from<...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `b_plus_c_minus_x`

```
                const auto &a_square = context.get_a_square();
                const auto b_plus_c_minus_x = std::make_unique_for_overwrite<f32[]>(dim...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `b_plus_c_minus_x_l2`

```
                }
                const auto b_plus_c_minus_x_l2 = L2NormSquare<f32>(b_plus_c_minus_x.get(), dimension);
                for (u32 i = ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `b_ptr`

```
        const auto a_ptr = ivf_parts_storage.data_a();
        const auto b_ptr = ivf_parts_storage.data_b();
        const auto c_ptr = ivf_index_sto...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `begin`

```
                }
                std::copy(subspace_centroids_v.begin(), subspace_centroids_v.end(), output_centroids_data);
            }
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `better`

```
                // dot(v, v) = dot(c + b, c + b) + dot(a^2, n^2) + 2 * dot ((c + b) * a, n) + 2 * dot(v, e) + dot(e, e)
                // Sift1M show...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `bigger`

```
std::unique_ptr<PQ_Code_Storage> GetPQCodeStorageT(const u32 subspace_num, const u32 subspace_bits) {
    UnrecoverableError(fmt::format("Invalid subs...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `biggest`

```
        for (u32 i = 0; i < embedding_dimension(); ++i) {
            std::priority_queue<f32> min_heap;                                   // biggest ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `bits`

```
class IVF_Parts_Storage_Info<IndexIVFStorageOption::Type::kScalarQuantization> : public IVF_Parts_Storage {
    const u32 sq_bits_ = 0; // 4 or 8
    ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `bool`

```
                             EmbeddingDataType query_element_type,
                             const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `break`

```
                row_memory_cost_ += sizeof(i8) * embedding_dimension;
                break;
            }
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `byte`

```
        row_memory_cost_ = sizeof(SegmentOffset);
        // subspace_centroid_bits_ in [4, 8) -> 0.5 byte per subspace
        if (subspace_centroid_...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `byte_pos`

```
        const auto half_read_pos = idx * subspace_num_ * 3;
        auto byte_pos = half_read_pos >> 1;
        bool is_odd = half_read_pos & 1;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ColumnEmbeddingElementT`

```
    static_assert(IsAnyOf<StorageDataT, i8, u8, f32, Float16T, BFloat16T>);
    using ColumnEmbeddingElementT = EmbeddingDataTypeToCppTypeT<src_embedd...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `c_norm_data`

```
            // find max id (for every embedding, find centroid with min l2 distance, and equivalently max (x*y - 0.5*y^2))
            const auto *c_n...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `c_plus_b`

```
                // dot(x, v) = dot(x, c + b) + dot((x * a), n) + dot(v, e)
                const auto c_plus_b = std::make_unique_for_overwrite<f32[]>...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `c_plus_b_l2`

```
                const auto dot_x_c_b = IPDistance<f32>(x_ptr, c_plus_b.get(), dimension);
                const auto c_plus_b_l2 = L2NormSquare<f32>(c...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `c_plus_b_mult_a_2`

```
                const auto c_plus_b = std::make_unique_for_overwrite<f32[]>(dimension);
                const auto c_plus_b_mult_a_2 = std::make_uniqu...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `c_ptr`

```
            auto v_ptr = data_.data() + i * embedding_dimension();
            auto [calc_ptr, _] = GetSearchCalcPtr<QueryDataType>(v_ptr, embedding_d...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `calc_ptr`

```
            auto v_ptr = data_.data() + i * embedding_dimension();
            auto [calc_ptr, _] = GetSearchCalcPtr<QueryDataType>(v_ptr, embedding_d...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `case`

```
        switch (ivf_storage_option.plain_storage_data_type_) {
            case EmbeddingDataType::kElemInt8: {
                row_memory_cost_ += si...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroid`

```
                                    SegmentOffset segment_offset,
                                    const IVF_Centroids_Storage *ivf_centroids_stora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroid_cnt_result`

```
                // k-means
                const auto centroid_cnt_result = GetKMeansCentroids(MetricType::kMetricL2,
                                ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroid_data`

```
                }
                if (const u32 subspace_centroid_data_size = real_subspace_centroid_num_ * subspace_dimension_;
                    s...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroid_ip_table`

```
                }
                const auto centroid_ip_table = ivf_parts_storage.GetIPTable(centroid_data);
                const auto encoded_codes...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroid_l2`

```
                const auto query_l2 = context.get_x_l2();
                const auto centroid_l2 = L2NormSquare<f32>(centroid_data, dimension);
      ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroid_norms_neg_half`

```
    // (-0.5 * norm) for each centroid
    std::unique_ptr<f32[]> centroid_norms_neg_half = std::make_unique_for_overwrite<f32[]>(centroids_num);
    ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroid_norms_neg_half_`

```
    {
        // prepare centroid_norms_neg_half_
        const f32 *centroids_data_ptr = centroids_data;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroids`

```
                                    SegmentOffset segment_offset,
                                    const IVF_Centroids_Storage *ivf_centroids_stora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroids_data`

```
    auto residuals = std::make_unique_for_overwrite<f32[]>(training_embedding_num * embedding_dimension);
    const f32 *centroids_data = ivf_centroid...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroids_data_ptr`

```
        // prepare centroid_norms_neg_half_
        const f32 *centroids_data_ptr = centroids_data;
        for (u32 i = 0; i < centroids_num; ++i) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `centroids_num`

```
    IVF_Parts_Storage_Info(const u32 embedding_dimension,
                           const u32 centroids_num,
                           const Embeddi...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `class`

```

class IVF_Part_Storage {
    const u32 part_id_ = std::numeric_limits<u32>::max();
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `code`

```

    void EncodeResidual(const f32 *residual, u32 *encode_output) const {
        const auto xy_buffer = std::make_unique_for_overwrite<f32[]>(real_su...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `column_vector`

```
import :index_ivf;
import :column_vector;
import :kmeans_partition;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `common`

```
// r = a * n + b (*: Hadamard product), v = c + r + e
// common a, b for all residuals
// n in [0, 15) or [0, 255)
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `common_vec_a_`

```
    const u32 sq_bits_ = 0; // 4 or 8
    std::vector<f32> common_vec_a_;
    std::vector<f32> common_vec_b_;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `common_vec_b_`

```
    std::vector<f32> common_vec_a_;
    std::vector<f32> common_vec_b_;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `compute`

```
            }
            // compute norms
            const f32 *centroid_data = output_centroids_data;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `consider`

```
                // dot(v, v) = dot(c + b, c + b) + dot(a^2, n^2) + 2 * dot ((c + b) * a, n) + 2 * dot(v, e) + dot(e, e)
                // Sift1M show...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `const`

```
    u32 dim_ = 0;
    const f32 *x_ptr_ = nullptr;
    const f32 *a_ptr_ = nullptr;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `const_cast`

```
#define NON_CONST_VERSION_MEMBER_FUNC(func_name)                                                                                                     \...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `consteval`

```
                    [part_id, embedding_dimension]<EmbeddingDataType src_embedding_data_type>() -> std::unique_ptr<IVF_Part_Storage> {
               ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `constexpr`

```
        const auto *src_embedding_data = static_cast<const ColumnEmbeddingElementT *>(embedding_ptr);
        if constexpr (std::is_same_v<StorageData...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `context`

```
                             const std::function<void(f32, SegmentOffset)> &add_result_func,
                             SearchIndexPartsReuseContext...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `continue`

```
            if (!satisfy_filter_func(segment_offset)) {
                continue;
            }
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `copy_dst`

```
                const f32 *copy_src = residual_data + i * subspace_dimension_;
                f32 *copy_dst = part_train_data.get();
                ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `copy_n`

```
                for (u32 j = 0; j < training_embedding_num; ++j) {
                    std::copy_n(copy_src, subspace_dimension_, copy_dst);
         ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `copy_src`

```
                // copy subspace data
                const f32 *copy_src = residual_data + i * subspace_dimension_;
                f32 *copy_dst = p...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## D

### `data`

```
import :column_vector;
import :knn_scan_data;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `data_`

```
import logical_type;
import data_type;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `data_a`

```

    const f32 *data_a() const { return common_vec_a_.data(); }
    const f32 *data_b() const { return common_vec_b_.data(); }
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `data_b`

```
    const f32 *data_a() const { return common_vec_a_.data(); }
    const f32 *data_b() const { return common_vec_b_.data(); }

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `decltype`

```
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert(std::is_same_v<SegmentOffset, typename decltype(embedding_s...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `default`

```
    explicit IVF_Part_Storage(const u32 part_id) : part_id_(part_id) {}
    virtual ~IVF_Part_Storage() = default;
    static std::unique_ptr<IVF_Part...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `define`

```

#define NON_CONST_VERSION_MEMBER_FUNC(func_name)                                                                                                     ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `derived_from`

```
    using BaseT = IVF_Parts_Storage_Info<t>;
    static_assert(std::derived_from<BaseT, IVF_Parts_Storage>);

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dim_`

```
    std::unique_ptr<f32[]> pq_query_ip_table_;
    u32 dim_ = 0;
    const f32 *x_ptr_ = nullptr;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dimension`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dist_func`

```
        }
        auto dist_func = knn_distance_1->dist_func_;
        const auto total_embedding_num = embedding_num();
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dist_func_`

```
        }
        auto dist_func = knn_distance_1->dist_func_;
        const auto total_embedding_num = embedding_num();
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dist_ptr`

```
        u64 max_id = 0;
        const f32 *dist_ptr = dist_table.get() + i * centroids_num;
        for (u32 k = 0; k < centroids_num; ++k) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dist_table`

```
    // distance: for every embedding, e * c - 0.5 * c^2, find max
    const auto dist_table = std::make_unique_for_overwrite<f32[]>(training_embedding...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dist_type_`

```
        context.a_ptr_ = a_ptr;
        switch (knn_distance->dist_type_) {
            case KnnDistanceType::kInnerProduct: {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `distance`

```
import :mlas_matrix_multiply;
import :vector_distance;
import :index_base;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `does`

```
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", KnnExpr::KnnDistanceTyp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dot`

```
// query x, centroid c
// dot(x, v) = dot(x, (c + r + e)) = dot(x, c + b) + dot((x * a), n) + dot(v, e)
// dot(v, v) = dot(c + b + a * n + e, v) = dot...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dot_v_e_`

```
    std::vector<u8> sq_data_{};
    std::vector<f32> dot_v_e_{};

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dot_x_c_b`

```
                }
                const auto dot_x_c_b = IPDistance<f32>(x_ptr, c_plus_b.get(), dimension);
                const auto &x_mult_a = con...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `dynamic_cast`

```
        using QueryDataType = EmbeddingDataTypeToCppTypeT<query_element_type>;
        auto knn_distance_1 = dynamic_cast<const KnnDistance1<QueryData...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `EmbeddingDataTypeToCppTypeT`

```
class IVF_Part_Storage_Plain final : public IVF_Part_Storage {
    using StorageDataT = EmbeddingDataTypeToCppTypeT<plain_data_type>;
    static_asser...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `EncodeResidual`

```

    void EncodeResidual(const f32 *residual, u32 *encode_output) const {
        const auto xy_buffer = std::make_unique_for_overwrite<f32[]>(real_su...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ExtractCodes`

```
    virtual void Load(LocalFileHandle &file_handle) = 0;
    virtual void ExtractCodes(u32 idx, u32 *output_codes) const = 0;
    virtual void AppendC...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `each`

```
    const f32 *centroids_data = ivf_centroids_storage->data();
    // (-0.5 * norm) for each centroid
    std::unique_ptr<f32[]> centroid_norms_neg_ha...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `element_cnt`

```
        IVF_Part_Storage::Save(file_handle);
        const u32 element_cnt = embedding_num() * embedding_dimension();
        assert(element_cnt == da...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `else`

```
            row_memory_cost_ += subspace_num_ / 2;
        } else if (subspace_centroid_bits_ >= 8 && subspace_centroid_bits_ < 12) {
            row_...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding`

```
protected:
    u32 embedding_num_ = 0;
    std::vector<SegmentOffset> embedding_segment_offsets_ = {};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_data_ptr`

```
    for (u32 i = 0; i < training_embedding_num; ++i) {
        const f32 *embedding_data_ptr = training_data + i * embedding_dimension;
        f32 *o...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_data_type`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_dim`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_dimension`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_dimension_`

```

    const u32 embedding_dimension_ = 0;
    std::vector<StorageDataT> data_{};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_index`

```
    u32 embedding_num() const { return embedding_num_; }
    SegmentOffset embedding_segment_offset(const u32 embedding_index) const { return embeddin...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_num`

```
protected:
    u32 embedding_num_ = 0;
    std::vector<SegmentOffset> embedding_segment_offsets_ = {};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_num_`

```
protected:
    u32 embedding_num_ = 0;
    std::vector<SegmentOffset> embedding_segment_offsets_ = {};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_ptr`

```

    virtual void AppendOneEmbedding(const void *embedding_ptr,
                                    SegmentOffset segment_offset,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_segment_offset`

```
    u32 embedding_num_ = 0;
    std::vector<SegmentOffset> embedding_segment_offsets_ = {};

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_segment_offsets_`

```
    u32 embedding_num_ = 0;
    std::vector<SegmentOffset> embedding_segment_offsets_ = {};

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `embedding_sq_bytes_`

```
    const u32 embedding_dimension_ = 0;
    const u32 embedding_sq_bytes_ = (sq_bits == 8) ? embedding_dimension_ : ((embedding_dimension_ + 1) / 2);
...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `encode_output`

```

    void EncodeResidual(const f32 *residual, u32 *encode_output) const {
        const auto xy_buffer = std::make_unique_for_overwrite<f32[]>(real_su...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `encoded_codes`

```
        const auto residual = std::make_unique_for_overwrite<f32[]>(dimension);
        const auto encoded_codes = std::make_unique_for_overwrite<u32[...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `end`

```
    virtual void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `equal`

```
                    UnrecoverableError(
                        fmt::format("centroids size {} not equal to expected size {}", subspace_centroids_v.si...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `equivalently`

```
                                                           xy_buffer.get());
            // find max id (for every embedding, find centroid with min l...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `error_v`

```
        std::vector<u8> encode_output(embedding_sq_bytes_);
        std::vector<f32> error_v(embedding_dimension_);
        const auto *ivf_parts_stor...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `every`

```
    }
    // distance: for every embedding, e * c - 0.5 * c^2, find max
    const auto dist_table = std::make_unique_for_overwrite<f32[]>(training_emb...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `exclude_num_each_end`

```
            GetTrainingResidual(training_embedding_num, training_data, ivf_centroids_storage, embedding_dimension(), centroids_num());
        const a...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `expect`

```
    const u32 subspace_centroid_bits_ = 0;
    const u32 expect_subspace_centroid_num_ = 1u << subspace_centroid_bits_;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `expect_subspace_centroid_num_`

```
    const u32 subspace_centroid_bits_ = 0;
    const u32 expect_subspace_centroid_num_ = 1u << subspace_centroid_bits_;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `expected`

```
                    UnrecoverableError(
                        fmt::format("centroids size {} not equal to expected size {}", subspace_centroids_v.si...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `explicit`

```
public:
    explicit IVF_Part_Storage(const u32 part_id) : part_id_(part_id) {}
    virtual ~IVF_Part_Storage() = default;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## F

### `Float16T`

```
            case EmbeddingDataType::kElemFloat16: {
                row_memory_cost_ += sizeof(Float16T) * embedding_dimension;
                break;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `f32`

```
struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
    u32 dim_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `f64`

```
    using ColumnEmbeddingElementT = EmbeddingDataTypeToCppTypeT<src_embedding_data_type>;
    static_assert(IsAnyOf<ColumnEmbeddingElementT, i8, u8, f...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `failed`

```
                if (centroid_cnt_result != real_subspace_centroid_num_) {
                    UnrecoverableError(fmt::format("KMeans failed to find {}...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `file_handle`

```

    virtual void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `final`

```
    void Load(LocalFileHandle &file_handle) override {}
    void Train(const u32 training_embedding_num, const f32 *training_data, const IVF_Centroids...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `find`

```
    }
    // distance: for every embedding, e * c - 0.5 * c^2, find max
    const auto dist_table = std::make_unique_for_overwrite<f32[]>(training_emb...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `fmt`

```
                if (centroid_cnt_result != real_subspace_centroid_num_) {
                    UnrecoverableError(fmt::format("KMeans failed to find {}...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `format`

```
                if (centroid_cnt_result != real_subspace_centroid_num_) {
                    UnrecoverableError(fmt::format("KMeans failed to find {}...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `func_name`

```

#define NON_CONST_VERSION_MEMBER_FUNC(func_name)                                                                                                     ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `function`

```
                             EmbeddingDataType query_element_type,
                             const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## G

### `GetF32Ptr`

```
        const auto *src_embedding_data = static_cast<const ColumnEmbeddingElementT *>(embedding_ptr);
        const auto [src_embedding_f32, _] = GetF...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetIPTable`

```

    std::unique_ptr<f32[]> GetIPTable(const f32 *query) const {
        auto ip_table = std::make_unique_for_overwrite<f32[]>(subspace_num_ * real_su...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetKMeansCentroids`

```
                // k-means
                const auto centroid_cnt_result = GetKMeansCentroids(MetricType::kMetricL2,
                                ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetPQCodeStorage`

```
template <typename = void>
std::unique_ptr<PQ_Code_Storage> GetPQCodeStorageT(const u32 subspace_num, const u32 subspace_bits) {
    UnrecoverableErro...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetPQCodeStorageT`

```
template <typename = void>
std::unique_ptr<PQ_Code_Storage> GetPQCodeStorageT(const u32 subspace_num, const u32 subspace_bits) {
    UnrecoverableErro...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetPQResult`

```
            const auto subspace_bits = ivf_storage_option.product_quantization_subspace_bits_;
            auto GetPQResult = [part_id, subspace_num, ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetPartsStorageT`

```
                                                           const IndexIVFStorageOption &ivf_storage_option) {
    auto GetPartsStorageT = [&]<IndexIVF...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetPlainResult`

```
        case IndexIVFStorageOption::Type::kPlain: {
            auto GetPlainResult =
                [part_id, embedding_dimension, embedding_data_ty...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetSQResult`

```
            const auto sq_bits = ivf_storage_option.scalar_quantization_bits_;
            auto GetSQResult =
                [part_id, embedding_dime...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetSearchCalcPtr`

```
            auto v_ptr = data_.data() + i * embedding_dimension();
            auto [calc_ptr, _] = GetSearchCalcPtr<QueryDataType>(v_ptr, embedding_d...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `GetTrainingResidual`

```

std::unique_ptr<f32[]> GetTrainingResidual(const u32 training_embedding_num,
                                           const f32 *training_data,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `get`

```
    std::unique_ptr<f32[]> a_square_;
    f32 get_x_l2() {
        if (x_l2_ == 0.0f) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `get_a_square`

```
    }
    const auto &get_a_square() {
        if (!a_square_) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `get_x_l2`

```
    std::unique_ptr<f32[]> a_square_;
    f32 get_x_l2() {
        if (x_l2_ == 0.0f) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `get_x_mult_a`

```
    }
    const auto &get_x_mult_a() {
        if (!x_mult_a_) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `greater`

```
            std::priority_queue<f32> min_heap;                                   // biggest on top
            std::priority_queue<f32, std::vector<f3...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## H

### `Hadamard`

```
// quantize with middle 99% range
// r = a * n + b (*: Hadamard product), v = c + r + e
// common a, b for all residuals
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `half_read_pos`

```
    void ExtractCodes(const u32 idx, u32 *output_codes) const override {
        const auto half_read_pos = idx * subspace_num_ * 3;
        auto byte...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `half_write_pos`

```
        storage_.resize(((last_code_id_ + subspace_num_) * 3 + 1) / 2);
        const auto half_write_pos = last_code_id_ * 3;
        auto byte_pos =...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## I

### `IPDistance`

```
        }
        const auto v_e_ip = IPDistance<f32>(src_embedding_f32, error_v.data(), embedding_dimension_);
        dot_v_e_.push_back(v_e_ip);
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF`

```

class IVF_Part_Storage {
    const u32 part_id_ = std::numeric_limits<u32>::max();
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVFPQ`

```
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFPQ does not support {} metric now.", KnnExpr::KnnDistanceTyp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVFSQ`

```
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", KnnExpr::KnnDistanceTyp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Centroids_Storage`

```
                                    SegmentOffset segment_offset,
                                    const IVF_Centroids_Storage *ivf_centroids_stora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Index_Storage`

```

    virtual void SearchIndex(const IVF_Index_Storage *ivf_index_storage,
                             const KnnDistanceBase1 *knn_distance,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Part_Storage`

```

class IVF_Part_Storage {
    const u32 part_id_ = std::numeric_limits<u32>::max();
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Part_Storage_PQ`

```
template <EmbeddingDataType src_embedding_data_type>
class IVF_Part_Storage_PQ final : public IVF_Part_Storage {
    using ColumnEmbeddingElementT = E...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Part_Storage_Plain`

```
template <EmbeddingDataType plain_data_type, EmbeddingDataType src_embedding_data_type>
class IVF_Part_Storage_Plain final : public IVF_Part_Storage {...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Part_Storage_SQ`

```
template <u32 sq_bits, EmbeddingDataType src_embedding_data_type>
class IVF_Part_Storage_SQ final : public IVF_Part_Storage {
    static_assert(sq_bit...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Parts_Storage`

```
                                    const IVF_Centroids_Storage *ivf_centroids_storage,
                                    const IVF_Parts_Storage *i...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Parts_Storage_Info`

```
template <IndexIVFStorageOption::Type t>
class IVF_Parts_Storage_Info;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IVF_Parts_Storage_T`

```
template <IndexIVFStorageOption::Type t>
class IVF_Parts_Storage_T final : public IVF_Parts_Storage_Info<t> {
    using BaseT = IVF_Parts_Storage_Info...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IncreaseMemoryUsage`

```
          common_vec_a_(embedding_dimension), common_vec_b_(embedding_dimension) {
        IncreaseMemoryUsage(sizeof(f32) * 2 * embedding_dimension);...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IndexIVFStorageOption`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Invalid`

```
            default:
                UnrecoverableError("Invalid IVF plain_data_type");
                break;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `IsAnyOf`

```
    using StorageDataT = EmbeddingDataTypeToCppTypeT<plain_data_type>;
    static_assert(IsAnyOf<StorageDataT, i8, u8, f32, Float16T, BFloat16T>);
   ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `idx`

```
    virtual void Load(LocalFileHandle &file_handle) = 0;
    virtual void ExtractCodes(u32 idx, u32 *output_codes) const = 0;
    virtual void AppendC...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `import`

```

import :ivf_index_storage;
import :infinity_exception;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `index_base`

```
import :vector_distance;
import :index_base;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `index_ivf`

```
import :status;
import :index_ivf;
import :column_vector;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ivf_index_storage_parts.impl;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ivf_index_storage_parts.impl;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `infinity_exception`

```
import :ivf_index_storage;
import :infinity_exception;
import :status;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `inline`

```

    static inline u32 sq_decode(const u8 *sq_data, const u32 pos)
        requires(sq_bits == 8)
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `input_code`

```
    virtual void ExtractCodes(u32 idx, u32 *output_codes) const = 0;
    virtual void AppendCodes(const u32 *input_codes) = 0;
};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `input_codes`

```
    virtual void ExtractCodes(u32 idx, u32 *output_codes) const = 0;
    virtual void AppendCodes(const u32 *input_codes) = 0;
};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `insert`

```
        if constexpr (std::is_same_v<StorageDataT, ColumnEmbeddingElementT>) {
            data_.insert(data_.end(), src_embedding_data, src_embedding...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;
import logical_type;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ip_table`

```
struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
    u32 dim_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `is_odd`

```
        auto byte_pos = half_read_pos >> 1;
        bool is_odd = half_read_pos & 1;
        for (u32 i = 0; i < subspace_num_; ++i) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `is_same_v`

```
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert(std::is_same_v<SegmentOffset, typename decltype(embedding_s...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_centroids_storage`

```
                                    SegmentOffset segment_offset,
                                    const IVF_Centroids_Storage *ivf_centroids_stora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_index_storage`

```

module infinity_core:ivf_index_storage_parts.impl;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_index_storage_parts`

```

module infinity_core:ivf_index_storage_parts.impl;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_index_util_func`

```
import :knn_scan_data;
import :ivf_index_util_func;
import :mlas_matrix_multiply;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_part_storage`

```

    std::vector<std::unique_ptr<IVF_Part_Storage>> ivf_part_storages_ = {};

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_part_storages_`

```

    std::vector<std::unique_ptr<IVF_Part_Storage>> ivf_part_storages_ = {};

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_parts_storage`

```
                                    const IVF_Centroids_Storage *ivf_centroids_storage,
                                    const IVF_Parts_Storage *i...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_parts_storage_info`

```
        std::vector<f32> error_v(embedding_dimension_);
        const auto *ivf_parts_storage_info =
            dynamic_cast<const IVF_Parts_Storage_...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ivf_storage_option`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `KMeans`

```
                // k-means
                const auto centroid_cnt_result = GetKMeansCentroids(MetricType::kMetricL2,
                                ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `KnnDistance1`

```
        using QueryDataType = EmbeddingDataTypeToCppTypeT<query_element_type>;
        auto knn_distance_1 = dynamic_cast<const KnnDistance1<QueryData...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `KnnDistanceBase1`

```
    virtual void SearchIndex(const IVF_Index_Storage *ivf_index_storage,
                             const KnnDistanceBase1 *knn_distance,
          ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `KnnDistanceType`

```
        switch (knn_distance->dist_type_) {
            case KnnDistanceType::kInnerProduct: {
                // dot(x, v) = dot(x, c + b) + dot((x *...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `KnnDistanceType2Str`

```
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", KnnExpr::KnnDistanceTyp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `KnnExpr`

```
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", KnnExpr::KnnDistanceTyp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `kmeans_partition`

```
import :column_vector;
import :kmeans_partition;
import :search_top_1;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `knn_distance`

```
    virtual void SearchIndex(const IVF_Index_Storage *ivf_index_storage,
                             const KnnDistanceBase1 *knn_distance,
          ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `knn_distance_1`

```
        using QueryDataType = EmbeddingDataTypeToCppTypeT<query_element_type>;
        auto knn_distance_1 = dynamic_cast<const KnnDistance1<QueryData...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `knn_expr`

```

import knn_expr;
import internal_types;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `knn_scan_data`

```
import :column_vector;
import :knn_scan_data;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## L

### `L2NormSquare`

```
        if (x_l2_ == 0.0f) {
            x_l2_ = L2NormSquare<f32>(x_ptr_, dim_);
        }
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Load`

```

    virtual void Load(LocalFileHandle &file_handle) {
        file_handle.Read(&embedding_num_, sizeof(embedding_num_));
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `LocalFileHandle`

```

    virtual void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `last_code_id_`

```
struct PQ_Code_StorageB : PQ_Code_Storage {
    u64 last_code_id_ = 0;
    std::vector<T> storage_{};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `lowest`

```
        f32 *output_ptr = residuals.get() + i * embedding_dimension;
        f32 max_neg_distance = std::numeric_limits<f32>::lowest();
        u64 ma...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## M

### `Make`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `MetricType`

```
                // k-means
                const auto centroid_cnt_result = GetKMeansCentroids(MetricType::kMetricL2,
                                ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `make_unique`

```
        if (!x_mult_a_) {
            x_mult_a_ = std::make_unique_for_overwrite<f32[]>(dim_);
            for (u32 i = 0; i < dim_; ++i) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `make_unique_for_overwrite`

```
        if (!x_mult_a_) {
            x_mult_a_ = std::make_unique_for_overwrite<f32[]>(dim_);
            for (u32 i = 0; i < dim_; ++i) {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `max`

```
class IVF_Part_Storage {
    const u32 part_id_ = std::numeric_limits<u32>::max();

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `max_heap`

```
            std::priority_queue<f32> min_heap;                                   // biggest on top
            std::priority_queue<f32, std::vector<f3...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `max_id`

```
        f32 max_neg_distance = std::numeric_limits<f32>::lowest();
        u64 max_id = 0;
        const f32 *dist_ptr = dist_table.get() + i * centro...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `max_neg_distance`

```
        f32 *output_ptr = residuals.get() + i * embedding_dimension;
        f32 max_neg_distance = std::numeric_limits<f32>::lowest();
        u64 ma...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `means`

```
import :column_vector;
import :kmeans_partition;
import :search_top_1;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `metric`

```
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", KnnExpr::KnnDistanceTyp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `middle`

```

// quantize with middle 99% range
// r = a * n + b (*: Hadamard product), v = c + r + e
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `min`

```
            GetTrainingResidual(training_embedding_num, training_data, ivf_centroids_storage, embedding_dimension(), centroids_num());
        const a...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `min_heap`

```
        for (u32 i = 0; i < embedding_dimension(); ++i) {
            std::priority_queue<f32> min_heap;                                   // biggest ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `mlas_matrix_multiply`

```
import :ivf_index_util_func;
import :mlas_matrix_multiply;
import :vector_distance;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## N

### `NON_CONST_VERSION_MEMBER_FUNC`

```

#define NON_CONST_VERSION_MEMBER_FUNC(func_name)                                                                                                     ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `n_f`

```
            u32 n = {};
            if (const f32 n_f = std::round((residual_i - b) / (a > 0.0f ? a : 1.0f)); n_f < sq_encode_start) {
               ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `neg_distance`

```
        f32 *output_ptr = residuals.get() + i * embedding_dimension;
        f32 max_neg_distance = std::numeric_limits<f32>::lowest();
        u64 ma...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `nodiscard`

```

    [[nodiscard]] u32 embedding_dimension() const { return embedding_dimension_; }

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `norm`

```
    const f32 *centroids_data = ivf_centroids_storage->data();
    // (-0.5 * norm) for each centroid
    std::unique_ptr<f32[]> centroid_norms_neg_ha...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `norms`

```
    // (-0.5 * norm) for each centroid
    std::unique_ptr<f32[]> centroid_norms_neg_half = std::make_unique_for_overwrite<f32[]>(centroids_num);
    ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `not_i8_u8`

```
                    [part_id, embedding_dimension]<EmbeddingDataType src_embedding_data_type>() -> std::unique_ptr<IVF_Part_Storage> {
               ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `now`

```
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", KnnExpr::KnnDistanceTyp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `nullptr`

```
    u32 dim_ = 0;
    const f32 *x_ptr_ = nullptr;
    const f32 *a_ptr_ = nullptr;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `number`

```
std::unique_ptr<PQ_Code_Storage> GetPQCodeStorageT(const u32 subspace_num, const u32 subspace_bits) {
    UnrecoverableError(fmt::format("Invalid subs...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `numeric_limits`

```
class IVF_Part_Storage {
    const u32 part_id_ = std::numeric_limits<u32>::max();

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `operator`

```
        case IndexIVFStorageOption::Type::kPlain: {
            return GetPartsStorageT.template operator()<IndexIVFStorageOption::Type::kPlain>();
  ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `output_centroid_norms_neg_half`

```
            auto *const output_centroids_data = subspace_centroids_data_at_subspace(i);
            auto *const output_centroid_norms_neg_half = subsp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `output_centroids_data`

```
        for (u32 i = 0; i < subspace_num_; ++i) {
            auto *const output_centroids_data = subspace_centroids_data_at_subspace(i);
            ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `output_codes`

```
    virtual void Load(LocalFileHandle &file_handle) = 0;
    virtual void ExtractCodes(u32 idx, u32 *output_codes) const = 0;
    virtual void AppendC...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `output_ptr`

```
        const f32 *embedding_data_ptr = training_data + i * embedding_dimension;
        f32 *output_ptr = residuals.get() + i * embedding_dimension;
...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `override`

```
    }
    ~IVF_Parts_Storage_Info() override = default;
    void Save(LocalFileHandle &file_handle) const override {}
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## P

### `PQ_Code_Storage`

```
// PQ storage
struct PQ_Code_Storage {
    const u64 subspace_num_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `PQ_Code_StorageB`

```
template <std::unsigned_integral T>
struct PQ_Code_StorageB : PQ_Code_Storage {
    u64 last_code_id_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `PQ_Code_StorageT`

```
template <u32 storage_bits>
struct PQ_Code_StorageT;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Plain`

```
template <>
class IVF_Parts_Storage_Info<IndexIVFStorageOption::Type::kPlain> : public IVF_Parts_Storage {
public:
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `pack_16`

```
        for (u32 i = 0; i < subspace_num_; ++i) {
            const auto pack_16 = (static_cast<u32>(storage_[byte_pos]) | (static_cast<u32>(storage_[...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `part_id`

```
class IVF_Part_Storage {
    const u32 part_id_ = std::numeric_limits<u32>::max();

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `part_id_`

```
class IVF_Part_Storage {
    const u32 part_id_ = std::numeric_limits<u32>::max();

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `part_ids`

```

    void SearchIndex(const std::vector<u32> &part_ids,
                     const IVF_Index_Storage *ivf_index_storage,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `part_train_data`

```
        subspace_centroid_norms_neg_half_ = std::make_unique_for_overwrite<f32[]>(real_subspace_centroid_num_ * subspace_num_);
        const auto par...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `plain_data_type`

```
            default:
                UnrecoverableError("Invalid IVF plain_data_type");
                break;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `plain_storage_data_type_`

```
        row_memory_cost_ = sizeof(SegmentOffset);
        switch (ivf_storage_option.plain_storage_data_type_) {
            case EmbeddingDataType::k...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `pop`

```
                if (x < min_heap.top()) {
                    min_heap.pop();
                    min_heap.push(x);
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `pos`

```
    const auto dist_table = std::make_unique_for_overwrite<f32[]>(training_embedding_num * centroids_num);
    matrixA_multiply_transpose_matrixB_outp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `pq_code_storage_`

```
    const u32 subspace_bits_ = 0;
    std::unique_ptr<PQ_Code_Storage> pq_code_storage_ = GetPQCodeStorage(subspace_num_, subspace_bits_);

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `pq_query_ip_table_`

```
struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
    u32 dim_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `prepare`

```
    {
        // prepare centroid_norms_neg_half_
        const f32 *centroids_data_ptr = centroids_data;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `priority_queue`

```
        for (u32 i = 0; i < embedding_dimension(); ++i) {
            std::priority_queue<f32> min_heap;                                   // biggest ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `product`

```
// quantize with middle 99% range
// r = a * n + b (*: Hadamard product), v = c + r + e
// common a, b for all residuals
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `product_quantization_subspace_bits_`

```
        : IVF_Parts_Storage(embedding_dim, centroids_num), subspace_num_(ivf_storage_option.product_quantization_subspace_num_),
          subspace_ce...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `product_quantization_subspace_num_`

```
                           const IndexIVFStorageOption &ivf_storage_option)
        : IVF_Parts_Storage(embedding_dim, centroids_num), subspace_num_(i...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `protected`

```

protected:
    u32 embedding_num_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `public`

```

public:
    explicit IVF_Part_Storage(const u32 part_id) : part_id_(part_id) {}
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `push`

```
                const f32 x = *residual_data;
                min_heap.push(x);
                max_heap.push(x);
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `push_back`

```
                if constexpr (std::is_same_v<f64, ColumnEmbeddingElementT>) {
                    data_.push_back(static_cast<StorageDataT>(static_cas...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## Q

### `Query`

```
            } else {
                UnrecoverableError("Invalid Query EmbeddingDataType");
            }
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `QueryDataType`

```
                      const std::function<void(f32, SegmentOffset)> &add_result_func) const {
        using QueryDataType = EmbeddingDataTypeToCppType...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `quantization`

```
                           const IndexIVFStorageOption &ivf_storage_option)
        : IVF_Parts_Storage(embedding_dimension, centroids_num), sq_bits_(...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `quantize`

```

// quantize with middle 99% range
// r = a * n + b (*: Hadamard product), v = c + r + e
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `query`

```
struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
    u32 dim_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `query_centroid_ip`

```
            case KnnDistanceType::kInnerProduct: {
                const auto query_centroid_ip = IPDistance<f32>(query_f32, centroid_data, dimension)...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `query_element_type`

```
                             const void *query_ptr,
                             EmbeddingDataType query_element_type,
                             co...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `query_f32`

```
        const auto dimension = ivf_index_storage->embedding_dimension();
        const auto [query_f32, _] = GetF32Ptr(query_ptr, dimension);
        ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `query_ip_table`

```
struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
    u32 dim_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `query_l2`

```
            case KnnDistanceType::kCosine: {
                const auto query_l2 = context.get_x_l2();
                const auto centroid_l2 = L2Norm...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `query_ptr`

```
                             const KnnDistanceBase1 *knn_distance,
                             const void *query_ptr,
                             Em...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## R

### `Read`

```
    virtual void Load(LocalFileHandle &file_handle) {
        file_handle.Read(&embedding_num_, sizeof(embedding_num_));
        embedding_segment_off...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `RecoverableError`

```
            default: {
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `ReturnT`

```
                     SearchIndexPartsReuseContext &) const override {
        auto ReturnT = [&]<EmbeddingDataType query_element_type> {
            i...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `range`

```

// quantize with middle 99% range
// r = a * n + b (*: Hadamard product), v = c + r + e
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `range_end`

```
            const f32 range_start = min_heap.top();
            const f32 range_end = max_heap.top();
            assert(range_start <= range_end);
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `range_parts`

```
            assert(range_start <= range_end);
            const u32 range_parts = 1u << sq_bits_;
            const f32 range_stride = (range_end - ra...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `range_start`

```
            }
            const f32 range_start = min_heap.top();
            const f32 range_end = max_heap.top();
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `range_stride`

```
            const u32 range_parts = 1u << sq_bits_;
            const f32 range_stride = (range_end - range_start) / range_parts;
            common_v...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `read_pos`

```
    void ExtractCodes(const u32 idx, u32 *output_codes) const override {
        auto read_pos = idx * subspace_num_;
        for (u32 i = 0; i < subs...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `real_subspace_centroid_num`

```

    u32 real_subspace_centroid_num_ = 0;
    // centroids for each subspace, size: subspace_dimension_ * real_subspace_centroid_num_ * subspace_num_
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `real_subspace_centroid_num_`

```

    u32 real_subspace_centroid_num_ = 0;
    // centroids for each subspace, size: subspace_dimension_ * real_subspace_centroid_num_ * subspace_num_
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `requires`

```
    static inline u32 sq_decode(const u8 *sq_data, const u32 pos)
        requires(sq_bits == 8)
    {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `residual`

```
                                           const u32 centroids_num) {
    auto residuals = std::make_unique_for_overwrite<f32[]>(training_embedding_nu...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `residual_data`

```
            std::priority_queue<f32, std::vector<f32>, std::greater<>> max_heap; // smallest on top
            const f32 *residual_data = residuals.g...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `residual_i`

```
        for (u32 i = 0; i < embedding_dimension_; ++i) {
            const f32 residual_i = src_embedding_f32[i] - centroid_data[i];
            const...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `residual_ip_table`

```
                const auto residual_query_l2 = L2NormSquare<f32>(residual_query.get(), dimension);
                const auto residual_ip_table = ivf_...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `residual_query`

```
            case KnnDistanceType::kL2: {
                const auto residual_query = std::make_unique_for_overwrite<f32[]>(dimension);
               ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `residual_query_l2`

```
                }
                const auto residual_query_l2 = L2NormSquare<f32>(residual_query.get(), dimension);
                const auto residu...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `residuals`

```
                                           const u32 centroids_num) {
    auto residuals = std::make_unique_for_overwrite<f32[]>(training_embedding_nu...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `resize`

```
        file_handle.Read(&embedding_num_, sizeof(embedding_num_));
        embedding_segment_offsets_.resize(embedding_num_);
        file_handle.Read...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `return`

```
        }
        return x_l2_;
    }
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `round`

```
            u32 n = {};
            if (const f32 n_f = std::round((residual_i - b) / (a > 0.0f ? a : 1.0f)); n_f < sq_encode_start) {
               ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `row_memory_cost_`

```
        : IVF_Parts_Storage(embedding_dimension, centroids_num) {
        row_memory_cost_ = sizeof(SegmentOffset);
        switch (ivf_storage_option...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## S

### `Save`

```

    virtual void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `SearchIndex`

```

struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `SearchIndexPartsReuseContext`

```

struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `SearchIndexT`

```
                           (query_element_type == EmbeddingDataType::kElemInt8 || query_element_type == EmbeddingDataType::kElemUInt8))) {
           ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `SegmentOffset`

```
    u32 embedding_num_ = 0;
    std::vector<SegmentOffset> embedding_segment_offsets_ = {};

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Sift1M`

```
                // dot(v, v) = dot(c + b, c + b) + dot(a^2, n^2) + 2 * dot ((c + b) * a, n) + 2 * dot(v, e) + dot(e, e)
                // Sift1M show...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Status`

```
            default: {
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `StorageDataT`

```
class IVF_Part_Storage_Plain final : public IVF_Part_Storage {
    using StorageDataT = EmbeddingDataTypeToCppTypeT<plain_data_type>;
    static_asser...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `SyntaxError`

```
            default: {
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `satisfy_filter_func`

```
                             EmbeddingDataType query_element_type,
                             const std::function<bool(SegmentOffset)> &satisfy_filt...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `scalar`

```
                           const IndexIVFStorageOption &ivf_storage_option)
        : IVF_Parts_Storage(embedding_dimension, centroids_num), sq_bits_(...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `scalar_quantization_bits_`

```
                           const IndexIVFStorageOption &ivf_storage_option)
        : IVF_Parts_Storage(embedding_dimension, centroids_num), sq_bits_(...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `search_top_1`

```
import :kmeans_partition;
import :search_top_1;
import :search_top_k;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `search_top_k`

```
import :search_top_1;
import :search_top_k;
import :column_vector;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `see`

```
        assert(sq_bits_ == 4 || sq_bits_ == 8);
        // see IVF_Part_Storage
        row_memory_cost_ = sizeof(SegmentOffset) + sizeof(f32);
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `segment_offset`

```
    u32 embedding_num_ = 0;
    std::vector<SegmentOffset> embedding_segment_offsets_ = {};

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `shows`

```
                // dot(v, v) = dot(c + b, c + b) + dot(a^2, n^2) + 2 * dot ((c + b) * a, n) + 2 * dot(v, e) + dot(e, e)
                // Sift1M show...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `size`

```
    virtual void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sizeof`

```
    virtual void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `smallest`

```
            std::priority_queue<f32> min_heap;                                   // biggest on top
            std::priority_queue<f32, std::vector<f3...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sq_bits`

```
class IVF_Parts_Storage_Info<IndexIVFStorageOption::Type::kScalarQuantization> : public IVF_Parts_Storage {
    const u32 sq_bits_ = 0; // 4 or 8
    ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sq_bits_`

```
class IVF_Parts_Storage_Info<IndexIVFStorageOption::Type::kScalarQuantization> : public IVF_Parts_Storage {
    const u32 sq_bits_ = 0; // 4 or 8
    ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sq_data`

```
    const u32 embedding_sq_bytes_ = (sq_bits == 8) ? embedding_dimension_ : ((embedding_dimension_ + 1) / 2);
    std::vector<u8> sq_data_{};
    std:...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sq_data_`

```
    const u32 embedding_sq_bytes_ = (sq_bits == 8) ? embedding_dimension_ : ((embedding_dimension_ + 1) / 2);
    std::vector<u8> sq_data_{};
    std:...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sq_decode`

```

    static inline u32 sq_decode(const u8 *sq_data, const u32 pos)
        requires(sq_bits == 8)
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sq_encode_end`

```
    static constexpr u32 sq_encode_start = 0;
    static constexpr u32 sq_encode_end = (1u << sq_bits) - 1u;
    using ColumnEmbeddingElementT = Embed...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sq_encode_start`

```
    static_assert(sq_bits == 4 || sq_bits == 8);
    static constexpr u32 sq_encode_start = 0;
    static constexpr u32 sq_encode_end = (1u << sq_bits...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `sqrt`

```
                    }
                    const f32 d = x_v_ip / std::sqrt(x_l2 * v_l2);
                    add_result_func(d, segment_offset);
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `src_embedding_data`

```
// Plain storage
template <EmbeddingDataType plain_data_type, EmbeddingDataType src_embedding_data_type>
class IVF_Part_Storage_Plain final : public I...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `src_embedding_data_type`

```
// Plain storage
template <EmbeddingDataType plain_data_type, EmbeddingDataType src_embedding_data_type>
class IVF_Part_Storage_Plain final : public I...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `src_embedding_f32`

```
        const auto *src_embedding_data = static_cast<const ColumnEmbeddingElementT *>(embedding_ptr);
        const auto [src_embedding_f32, _] = GetF...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `static`

```
    virtual ~IVF_Part_Storage() = default;
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataTy...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `static_assert`

```
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert(std::is_same_v<SegmentOffset, typename decltype(embedding_s...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `static_cast`

```
                            const IVF_Parts_Storage *) override {
        const auto *src_embedding_data = static_cast<const ColumnEmbeddingElementT *...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :index_ivf;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `storage`

```

module infinity_core:ivf_index_storage_parts.impl;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `storage_`

```

module infinity_core:ivf_index_storage_parts.impl;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `storage_bits`

```

template <u32 storage_bits>
struct PQ_Code_StorageT;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `storage_size`

```
        file_handle.Append(&last_code_id_, sizeof(last_code_id_));
        const u32 storage_size = storage_.size();
        file_handle.Append(&stora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `struct`

```

struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace`

```
class IVF_Parts_Storage_Info<IndexIVFStorageOption::Type::kProductQuantization> : public IVF_Parts_Storage {
    const u32 subspace_num_ = 0;
    cons...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_bits`

```
        : IVF_Parts_Storage(embedding_dim, centroids_num), subspace_num_(ivf_storage_option.product_quantization_subspace_num_),
          subspace_ce...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_bits_`

```
        : IVF_Parts_Storage(embedding_dim, centroids_num), subspace_num_(ivf_storage_option.product_quantization_subspace_num_),
          subspace_ce...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_centroid_bits_`

```
    const u32 subspace_dimension_ = embedding_dimension() / subspace_num_;
    const u32 subspace_centroid_bits_ = 0;
    const u32 expect_subspace_ce...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_centroid_data_size`

```
                }
                if (const u32 subspace_centroid_data_size = real_subspace_centroid_num_ * subspace_dimension_;
                    s...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_centroid_norms_neg_half_`

```
    // size: real_subspace_centroid_num_ * subspace_num_
    std::unique_ptr<f32[]> subspace_centroid_norms_neg_half_ = {};

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_centroid_norms_neg_half_at_subspace`

```

    const f32 *subspace_centroid_norms_neg_half_at_subspace(const u32 subspace_id) const {
        return subspace_centroid_norms_neg_half_.get() + s...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_centroids_data_`

```
    // centroids for each subspace, size: subspace_dimension_ * real_subspace_centroid_num_ * subspace_num_
    std::unique_ptr<f32[]> subspace_centro...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_centroids_data_at_subspace`

```

    const f32 *subspace_centroids_data_at_subspace(const u32 subspace_id) const {
        return subspace_centroids_data_.get() + subspace_id * subsp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_centroids_v`

```
        const auto part_train_data = std::make_unique_for_overwrite<f32[]>(training_embedding_num * subspace_dimension_);
        std::vector<f32> sub...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_dimension_`

```
    const u32 subspace_num_ = 0;
    const u32 subspace_dimension_ = embedding_dimension() / subspace_num_;
    const u32 subspace_centroid_bits_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_id`

```

    const f32 *subspace_centroids_data_at_subspace(const u32 subspace_id) const {
        return subspace_centroids_data_.get() + subspace_id * subsp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_num`

```
class IVF_Parts_Storage_Info<IndexIVFStorageOption::Type::kProductQuantization> : public IVF_Parts_Storage {
    const u32 subspace_num_ = 0;
    cons...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `subspace_num_`

```
class IVF_Parts_Storage_Info<IndexIVFStorageOption::Type::kProductQuantization> : public IVF_Parts_Storage {
    const u32 subspace_num_ = 0;
    cons...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `support`

```
                RecoverableError(Status::SyntaxError(
                    fmt::format("IVFSQ does not support {} metric now.", KnnExpr::KnnDistanceTyp...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `switch`

```
        row_memory_cost_ = sizeof(SegmentOffset);
        switch (ivf_storage_option.plain_storage_data_type_) {
            case EmbeddingDataType::k...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## T

### `Train`

```
    void Load(LocalFileHandle &file_handle) override {}
    void Train(const u32 training_embedding_num, const f32 *training_data, const IVF_Centroids...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `TrainResidual`

```
        // train residuals
        TrainResidual(training_embedding_num, residuals.get());
    }
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Type`

```
    static std::unique_ptr<IVF_Part_Storage>
    Make(u32 part_id, u32 embedding_dimension, EmbeddingDataType embedding_data_type, const IndexIVFStora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `target_l2`

```
                    f32 ip = query_centroid_ip;
                    f32 target_l2 = centroid_l2 * 0.5f;
                    for (u32 j = 0; j < subspa...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `template`

```

template <IndexIVFStorageOption::Type t>
class IVF_Parts_Storage_Info;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `than`

```
std::unique_ptr<PQ_Code_Storage> GetPQCodeStorageT(const u32 subspace_num, const u32 subspace_bits) {
    UnrecoverableError(fmt::format("Invalid subs...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `that`

```
                // dot(v, v) = dot(c + b, c + b) + dot(a^2, n^2) + 2 * dot ((c + b) * a, n) + 2 * dot(v, e) + dot(e, e)
                // Sift1M show...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `top`

```
import :kmeans_partition;
import :search_top_1;
import :search_top_k;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `total_embedding_num`

```
        auto dist_func = knn_distance_1->dist_func_;
        const auto total_embedding_num = embedding_num();
        for (u32 i = 0; i < total_embed...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `train`

```
    void Load(LocalFileHandle &file_handle) override {}
    void Train(const u32 training_embedding_num, const f32 *training_data, const IVF_Centroids...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `training_data`

```
    void Load(LocalFileHandle &file_handle) override {}
    void Train(const u32 training_embedding_num, const f32 *training_data, const IVF_Centroids...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `training_embedding_num`

```
    void Load(LocalFileHandle &file_handle) override {}
    void Train(const u32 training_embedding_num, const f32 *training_data, const IVF_Centroids...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `type`

```
import knn_expr;
import internal_types;
import logical_type;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `type_`

```
        row_memory_cost_ = sizeof(SegmentOffset);
        switch (ivf_storage_option.plain_storage_data_type_) {
            case EmbeddingDataType::k...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `typename`

```
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert(std::is_same_v<SegmentOffset, typename decltype(embedding_s...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `UnrecoverableError`

```
            default:
                UnrecoverableError("Invalid IVF plain_data_type");
                break;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `Unsupported`

```
                default: {
                    UnrecoverableError("Unsupported embedding data type for IVFSQ.");
                    return {};
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `u16`

```
template <>
struct PQ_Code_StorageT<16> final : PQ_Code_StorageB<u16> {
    using PQ_Code_StorageB<u16>::PQ_Code_StorageB;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `u32`

```
    std::unique_ptr<f32[]> pq_query_ip_table_;
    u32 dim_ = 0;
    const f32 *x_ptr_ = nullptr;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `u64`

```
        f32 max_neg_distance = std::numeric_limits<f32>::lowest();
        u64 max_id = 0;
        const f32 *dist_ptr = dist_table.get() + i * centro...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `u8`

```
    using StorageDataT = EmbeddingDataTypeToCppTypeT<plain_data_type>;
    static_assert(IsAnyOf<StorageDataT, i8, u8, f32, Float16T, BFloat16T>);
   ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `unique_ptr`

```
struct SearchIndexPartsReuseContext {
    std::unique_ptr<f32[]> pq_query_ip_table_;
    u32 dim_ = 0;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `unlikely`

```
        auto knn_distance_1 = dynamic_cast<const KnnDistance1<QueryDataType, f32> *>(knn_distance);
        if (!knn_distance_1) [[unlikely]] {
      ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `unsigned_integral`

```

template <std::unsigned_integral T>
struct PQ_Code_StorageB : PQ_Code_Storage {
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `using`

```
class IVF_Parts_Storage_T final : public IVF_Parts_Storage_Info<t> {
    using BaseT = IVF_Parts_Storage_Info<t>;
    static_assert(std::derived_from<...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `v_e_ip`

```
        }
        const auto v_e_ip = IPDistance<f32>(src_embedding_f32, error_v.data(), embedding_dimension_);
        dot_v_e_.push_back(v_e_ip);
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `v_l2`

```
                    f32 x_v_ip = dot_x_c_b;
                    f32 v_l2 = c_plus_b_l2;
                    const u8 *sq_data = sq_data_.data() + i * ...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `v_ptr`

```
            }
            auto v_ptr = data_.data() + i * embedding_dimension();
            auto [calc_ptr, _] = GetSearchCalcPtr<QueryDataType>(v_pt...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `value_type`

```
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
        static_assert(std::is_same_v<SegmentOffset, typename decltype(embedding_s...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `vector`

```
import :index_ivf;
import :column_vector;
import :kmeans_partition;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `vector_distance`

```
import :mlas_matrix_multiply;
import :vector_distance;
import :index_base;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `virtual`

```
    explicit IVF_Part_Storage(const u32 part_id) : part_id_(part_id) {}
    virtual ~IVF_Part_Storage() = default;
    static std::unique_ptr<IVF_Part...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `void`

```

    virtual void Save(LocalFileHandle &file_handle) const {
        file_handle.Append(&embedding_num_, sizeof(embedding_num_));
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `write_16`

```
        for (u32 i = 0; i < subspace_num_; ++i) {
            const auto write_16 = is_odd ? (input_codes[i] << 4) : input_codes[i];
            stora...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `write_pos`

```
        storage_.resize((last_code_id_ + subspace_num_ + 1) / 2);
        auto write_pos = last_code_id_;
        for (u32 i = 0; i < subspace_num_; +...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## X

### `x_l2`

```
    const f32 *a_ptr_ = nullptr;
    f32 x_l2_ = 0.0f;
    std::unique_ptr<f32[]> x_mult_a_;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `x_l2_`

```
    const f32 *a_ptr_ = nullptr;
    f32 x_l2_ = 0.0f;
    std::unique_ptr<f32[]> x_mult_a_;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `x_mult_a`

```
    f32 x_l2_ = 0.0f;
    std::unique_ptr<f32[]> x_mult_a_;
    std::unique_ptr<f32[]> a_square_;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `x_mult_a_`

```
    f32 x_l2_ = 0.0f;
    std::unique_ptr<f32[]> x_mult_a_;
    std::unique_ptr<f32[]> a_square_;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `x_ptr`

```
    u32 dim_ = 0;
    const f32 *x_ptr_ = nullptr;
    const f32 *a_ptr_ = nullptr;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `x_ptr_`

```
    u32 dim_ = 0;
    const f32 *x_ptr_ = nullptr;
    const f32 *a_ptr_ = nullptr;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `x_v_ip`

```
                    }
                    f32 x_v_ip = dot_x_c_b;
                    f32 v_l2 = c_plus_b_l2;
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `xy_buffer`

```
    void EncodeResidual(const f32 *residual, u32 *encode_output) const {
        const auto xy_buffer = std::make_unique_for_overwrite<f32[]>(real_sub...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_parts_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
