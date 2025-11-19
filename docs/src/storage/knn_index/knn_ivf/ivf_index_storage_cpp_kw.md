# Keywords Index: ivf_index_storage.cpp

**Source:** `src/storage/knn_index/knn_ivf/ivf_index_storage.cpp`
**Total Keywords:** 225

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `AddEmbedding`

```

void IVF_Index_Storage::AddEmbedding(const SegmentOffset segment_offset, const void *embedding_ptr) {
    if (column_logical_type_ != LogicalType::kE...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `AddEmbeddingBatch`

```

void IVF_Index_Storage::AddEmbeddingBatch(const SegmentOffset start_segment_offset, const void *embedding_ptr, const u32 embedding_num) {
    if (col...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `AddEmbeddingBatchT`

```
        [start_segment_offset, embedding_ptr, embedding_num, this]<EmbeddingDataType embedding_data_type> {
            return AddEmbeddingBatchT<embe...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `AddEmbeddingT`

```
        [segment_offset, embedding_ptr, this]<EmbeddingDataType embedding_data_type> {
            return AddEmbeddingT<embedding_data_type>(segment_o...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `AddMultiVector`

```

void IVF_Index_Storage::AddMultiVector(const SegmentOffset segment_offset, const void *multi_vector_ptr, const u32 embedding_num) {
    if (column_lo...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `AddMultiVectorT`

```
        [segment_offset, multi_vector_ptr, embedding_num, this]<EmbeddingDataType embedding_data_type> {
            return AddMultiVectorT<embedding_...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Append`

```
void IVF_Centroids_Storage::Save(LocalFileHandle &file_handle) const {
    file_handle.Append(&embedding_dimension_, sizeof(embedding_dimension_));
  ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `AppendOneEmbeddingWithStat`

```
    for (u32 i = 0; i < embedding_num; ++i) {
        ivf_parts_storage_->AppendOneEmbeddingWithStat(part_ids[i],
                                    ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `ApplyEmbeddingDataTypeToFunc`

```
    }
    return ApplyEmbeddingDataTypeToFunc(
        embedding_data_type_,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `add_result_func`

```
                                    const std::function<bool(SegmentOffset)> &satisfy_filter_func,
                                    const std::func...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `auto`

```
    file_handle.Append(&centroids_num_, sizeof(centroids_num_));
    const auto data_bytes = centroids_num_ * embedding_dimension_ * sizeof(f32);
    ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `begin`

```
            nprobe_result.resize(centroids_num);
            std::iota(nprobe_result.begin(), nprobe_result.end(), static_cast<u32>(0));
            s...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `bool`

```
                                    u32 nprobe,
                                    const std::function<bool(SegmentOffset)> &satisfy_filter_func,
   ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `break`

```
            }
            break;
        }
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Column`

```
    if (column_logical_type_ != LogicalType::kEmbedding) [[unlikely]] {
        UnrecoverableError("Column is not embedding type");
    }
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `case`

```
    switch (knn_distance->dist_type_) {
        case KnnDistanceType::kInnerProduct:
        case KnnDistanceType::kL2: {
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `centroid_data`

```
                for (u32 i = 0; i < centroids_num_; ++i) {
                    f32 *centroid_data = normalized_centroids_data_cache_.data() + i * embe...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `centroid_dists`

```
            } else {
                const auto centroid_dists = std::make_unique_for_overwrite<f32[]>(nprobe);
                search_top_k_with_dis(...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `centroid_option_`

```
                                                  0,
                                                  ivf_option_.centroid_option_.min_points_per_cen...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `centroids_data`

```

IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddi...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `centroids_data_`

```
IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddin...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `centroids_num`

```

IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddi...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `centroids_num_`

```
IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddin...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `centroids_num_ratio_`

```
                                                  ivf_option_.centroid_option_.max_points_per_centroid_,
                                             ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `column_logical_type`

```
    assert(ivf_option() == mem_data.ivf_option());
    assert(column_logical_type() == mem_data.column_logical_type());
    assert(embedding_data_type...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `column_logical_type_`

```
                                     const u32 embedding_dimension)
    : ivf_option_(ivf_option), column_logical_type_(column_logical_type), embeddin...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `column_vector`

```
import :index_ivf;
import :column_vector;
import :kmeans_partition;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `const`

```

IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddi...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## D

### `data`

```
import :column_vector;
import :knn_scan_data;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `data_bytes`

```
    file_handle.Append(&centroids_num_, sizeof(centroids_num_));
    const auto data_bytes = centroids_num_ * embedding_dimension_ * sizeof(f32);
    ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `default`

```
        }
        default: {
            RecoverableError(
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `dimension`

```

IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddi...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `dist_type_`

```
std::pair<u32, const f32 *> IVF_Centroids_Storage::GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const {
    switch (knn_distance->di...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `distance`

```
import :ivf_index_util_func;
import :vector_distance;
import :mlas_matrix_multiply;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `does`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## E

### `EmbeddingDataType`

```
                                     const LogicalType column_logical_type,
                                     const EmbeddingDataType embedding_dat...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `EmbeddingDataTypeToCppTypeT`

```
            return AddEmbeddingT<embedding_data_type>(segment_offset,
                                                      static_cast<const Embeddin...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `else`

```
                search_top_1_without_dis<f32>(dimension, 1, query_f32_ptr, centroids_num, centroids_data, nprobe_result.data());
            } else {
...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding`

```

IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddi...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding_count_`

```
    file_handle.Append(&row_count_, sizeof(row_count_));
    file_handle.Append(&embedding_count_, sizeof(embedding_count_));
    ivf_centroids_storag...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding_data_type`

```
    ivf_parts_storage_ =
        IVF_Parts_Storage::Make(embedding_dimension_, ivf_centroids_storage_.centroids_num(), embedding_data_type_, ivf_optio...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding_data_type_`

```
    ivf_parts_storage_ =
        IVF_Parts_Storage::Make(embedding_dimension_, ivf_centroids_storage_.centroids_num(), embedding_data_type_, ivf_optio...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding_dimension`

```

IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddi...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding_dimension_`

```
IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddin...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding_f32_ptr`

```
    assert(ivf_centroids_storage_.centroids_num() == ivf_parts_storage_->centroids_num());
    const auto [embedding_f32_ptr, _] = GetF32Ptr(embedding...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding_num`

```

void IVF_Index_Storage::Train(const u32 training_embedding_num, const f32 *training_data, const u32 expect_centroid_num) {
    std::vector<f32> outpu...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `embedding_ptr`

```

void IVF_Index_Storage::AddEmbedding(const SegmentOffset segment_offset, const void *embedding_ptr) {
    if (column_logical_type_ != LogicalType::kE...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `empty`

```
        case KnnDistanceType::kCosine: {
            if (normalized_centroids_data_cache_.empty()) {
                normalized_centroids_data_cache_ ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `end`

```
void IVF_Centroids_Storage::Save(LocalFileHandle &file_handle) const {
    file_handle.Append(&embedding_dimension_, sizeof(embedding_dimension_));
  ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `expect_centroid_num`

```

void IVF_Index_Storage::Train(const u32 training_embedding_num, const f32 *training_data, const u32 expect_centroid_num) {
    std::vector<f32> outpu...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## F

### `f32`

```

IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddi...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `false`

```
                                      centroid_dists.get(),
                                      false);
            }
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `file_handle`

```

void IVF_Centroids_Storage::Save(LocalFileHandle &file_handle) const {
    file_handle.Append(&embedding_dimension_, sizeof(embedding_dimension_));
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `fmt`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `format`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `function`

```
                                    u32 nprobe,
                                    const std::function<bool(SegmentOffset)> &satisfy_filter_func,
   ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## G

### `GetCentroidDataForMetric`

```

std::pair<u32, const f32 *> IVF_Centroids_Storage::GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const {
    switch (knn_distance->d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `GetF32Ptr`

```
    assert(ivf_centroids_storage_.centroids_num() == ivf_parts_storage_->centroids_num());
    const auto [embedding_f32_ptr, _] = GetF32Ptr(embedding...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `GetKMeansCentroids`

```
    std::vector<f32> output_centroids;
    const auto partition_num = GetKMeansCentroids(ivf_option_.metric_,
                                        ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `GetMemData`

```

void IVF_Index_Storage::GetMemData(IVF_Index_Storage &&mem_data) {
    assert(ivf_option() == mem_data.ivf_option());
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `get`

```
                                      nprobe_result.data(),
                                      centroid_dists.get(),
                              ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## I

### `IVF`

```

// IVF_Centroids_Storage

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `IVF_Centroids_Storage`

```

// IVF_Centroids_Storage

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `IVF_Index_Storage`

```

// IVF_Index_Storage

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `IVF_Parts_Storage`

```
    ivf_parts_storage_ =
        IVF_Parts_Storage::Make(embedding_dimension_, ivf_centroids_storage_.centroids_num(), embedding_data_type_, ivf_optio...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `IndexIVFOption`

```

IVF_Index_Storage::IVF_Index_Storage(const IndexIVFOption &ivf_option,
                                     const LogicalType column_logical_type,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `import`

```

import :infinity_exception;
import :status;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `index_ivf`

```
import :logger;
import :index_ivf;
import :column_vector;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `infinity`

```

module infinity_core;

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `infinity_core`

```

module infinity_core;

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :status;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;
import logical_type;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `iota`

```
            nprobe_result.resize(centroids_num);
            std::iota(nprobe_result.begin(), nprobe_result.end(), static_cast<u32>(0));
            s...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `ip_result`

```
        case KnnDistanceType::kInnerProduct: {
            const auto ip_result = std::make_unique_for_overwrite<f32[]>(centroids_num);
            ma...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `ivf_centroids_storage_`

```

size_t IVF_Index_Storage::MemoryUsed() const { return ivf_centroids_storage_.MemoryUsed() + ivf_parts_storage_->MemoryUsed(); }

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `ivf_index_util_func`

```
import :knn_scan_data;
import :ivf_index_util_func;
import :vector_distance;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `ivf_option`

```
    ivf_parts_storage_ =
        IVF_Parts_Storage::Make(embedding_dimension_, ivf_centroids_storage_.centroids_num(), embedding_data_type_, ivf_optio...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `ivf_option_`

```
    ivf_parts_storage_ =
        IVF_Parts_Storage::Make(embedding_dimension_, ivf_centroids_storage_.centroids_num(), embedding_data_type_, ivf_optio...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `ivf_parts_storage_`

```

size_t IVF_Index_Storage::MemoryUsed() const { return ivf_centroids_storage_.MemoryUsed() + ivf_parts_storage_->MemoryUsed(); }

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `KnnDistanceBase1`

```

std::pair<u32, const f32 *> IVF_Centroids_Storage::GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const {
    switch (knn_distance->d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `KnnDistanceType`

```
    switch (knn_distance->dist_type_) {
        case KnnDistanceType::kInnerProduct:
        case KnnDistanceType::kL2: {
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `KnnDistanceType2Str`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `KnnExpr`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `kmeans_partition`

```
import :column_vector;
import :kmeans_partition;
import :search_top_1;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `knn_distance`

```

std::pair<u32, const f32 *> IVF_Centroids_Storage::GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const {
    switch (knn_distance->d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `knn_expr`

```

import knn_expr;
import internal_types;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `knn_scan_data`

```
import :column_vector;
import :knn_scan_data;
import :ivf_index_util_func;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## L

### `L2NormSquare`

```
                    f32 *centroid_data = normalized_centroids_data_cache_.data() + i * embedding_dimension_;
                    const f32 l2_rev = 1....
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Load`

```

void IVF_Centroids_Storage::Load(LocalFileHandle &file_handle) {
    file_handle.Read(&embedding_dimension_, sizeof(embedding_dimension_));
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `LocalFileHandle`

```

void IVF_Centroids_Storage::Save(LocalFileHandle &file_handle) const {
    file_handle.Append(&embedding_dimension_, sizeof(embedding_dimension_));
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `LogicalType`

```
IVF_Index_Storage::IVF_Index_Storage(const IndexIVFOption &ivf_option,
                                     const LogicalType column_logical_type,
   ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `l2_rev`

```
                    f32 *centroid_data = normalized_centroids_data_cache_.data() + i * embedding_dimension_;
                    const f32 l2_rev = 1....
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :index_ivf;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `logical_type`

```
import internal_types;
import logical_type;
import data_type;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## M

### `Make`

```
    ivf_parts_storage_ =
        IVF_Parts_Storage::Make(embedding_dimension_, ivf_centroids_storage_.centroids_num(), embedding_data_type_, ivf_optio...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `MemoryUsed`

```

size_t IVF_Index_Storage::MemoryUsed() const { return ivf_centroids_storage_.MemoryUsed() + ivf_parts_storage_->MemoryUsed(); }

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `make_unique_for_overwrite`

```
            } else {
                const auto centroid_dists = std::make_unique_for_overwrite<f32[]>(nprobe);
                search_top_k_with_dis(...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `max`

```
                                                  ivf_option_.centroid_option_.min_points_per_centroid_,
                                             ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `max_points_per_centroid_`

```
                                                  ivf_option_.centroid_option_.min_points_per_centroid_,
                                             ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `mem_data`

```

void IVF_Index_Storage::GetMemData(IVF_Index_Storage &&mem_data) {
    assert(ivf_option() == mem_data.ivf_option());
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `metric`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `metric_`

```
    std::vector<f32> output_centroids;
    const auto partition_num = GetKMeansCentroids(ivf_option_.metric_,
                                        ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `min`

```
                                                  0,
                                                  ivf_option_.centroid_option_.min_points_per_cen...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `min_points_per_centroid_`

```
                                                  0,
                                                  ivf_option_.centroid_option_.min_points_per_cen...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `mlas_matrix_multiply`

```
import :vector_distance;
import :mlas_matrix_multiply;

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `move`

```
IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddin...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `multi`

```
import :vector_distance;
import :mlas_matrix_multiply;

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `multi_vector_ptr`

```

void IVF_Index_Storage::AddMultiVector(const SegmentOffset segment_offset, const void *multi_vector_ptr, const u32 embedding_num) {
    if (column_lo...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## N

### `NotSupport`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `normalized_centroids_data_cache_`

```
        case KnnDistanceType::kCosine: {
            if (normalized_centroids_data_cache_.empty()) {
                normalized_centroids_data_cache_ ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `now`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `nprobe`

```
                                    const EmbeddingDataType query_element_type,
                                    u32 nprobe,
                      ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `nprobe_result`

```
        [] { return std::pair<const f32 *, std::unique_ptr<f32[]>>(); });
    std::vector<u32> nprobe_result;
    switch (knn_distance->dist_type_) {
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `nth_element`

```
            std::iota(nprobe_result.begin(), nprobe_result.end(), static_cast<u32>(0));
            std::nth_element(nprobe_result.begin(), nprobe_res...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `numeric_limits`

```
    const auto [embedding_f32_ptr, _] = GetF32Ptr(embedding_ptr, embedding_num * embedding_dimension_);
    auto part_ids = std::vector<u32>(embedding...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `output_centroids`

```
void IVF_Index_Storage::Train(const u32 training_embedding_num, const f32 *training_data, const u32 expect_centroid_num) {
    std::vector<f32> output...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## P

### `pair`

```

std::pair<u32, const f32 *> IVF_Centroids_Storage::GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const {
    switch (knn_distance->d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `part_ids`

```
    const auto [embedding_f32_ptr, _] = GetF32Ptr(embedding_ptr, embedding_num * embedding_dimension_);
    auto part_ids = std::vector<u32>(embedding...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `partition_num`

```
    std::vector<f32> output_centroids;
    const auto partition_num = GetKMeansCentroids(ivf_option_.metric_,
                                        ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## Q

### `query_element_type`

```
                                    const void *query_ptr,
                                    const EmbeddingDataType query_element_type,
           ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `query_f32_ptr`

```
    nprobe = std::min<u32>(nprobe, centroids_num);
    auto [query_f32_ptr, _] = ApplyEmbeddingDataTypeToFunc(
        query_element_type,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `query_ptr`

```
void IVF_Index_Storage::SearchIndex(const KnnDistanceBase1 *knn_distance,
                                    const void *query_ptr,
                 ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## R

### `Read`

```
void IVF_Centroids_Storage::Load(LocalFileHandle &file_handle) {
    file_handle.Read(&embedding_dimension_, sizeof(embedding_dimension_));
    file_h...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `RecoverableError`

```
        default: {
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDis...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `resize`

```
    const auto vec_size = centroids_num_ * embedding_dimension_;
    centroids_data_.resize(vec_size);
    file_handle.Read(centroids_data_.data(), ve...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `return`

```
        case KnnDistanceType::kL2: {
            return {centroids_num_, data()};
        }
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `row_count_`

```
void IVF_Index_Storage::Save(LocalFileHandle &file_handle) const {
    file_handle.Append(&row_count_, sizeof(row_count_));
    file_handle.Append(&em...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## S

### `Save`

```

void IVF_Centroids_Storage::Save(LocalFileHandle &file_handle) const {
    file_handle.Append(&embedding_dimension_, sizeof(embedding_dimension_));
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `SearchIndex`

```

void IVF_Index_Storage::SearchIndex(const KnnDistanceBase1 *knn_distance,
                                    const void *query_ptr,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `SegmentOffset`

```

void IVF_Index_Storage::AddEmbedding(const SegmentOffset segment_offset, const void *embedding_ptr) {
    if (column_logical_type_ != LogicalType::kE...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Status`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `satisfy_filter_func`

```
                                    u32 nprobe,
                                    const std::function<bool(SegmentOffset)> &satisfy_filter_func,
   ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `search_top_1`

```
import :kmeans_partition;
import :search_top_1;
import :search_top_k;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `search_top_1_without_dis`

```
    auto part_ids = std::vector<u32>(embedding_num, std::numeric_limits<u32>::max());
    search_top_1_without_dis<f32>(embedding_dimension_,
        ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `search_top_k`

```
import :search_top_1;
import :search_top_k;
import :column_vector;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `search_top_k_with_dis`

```
                const auto centroid_dists = std::make_unique_for_overwrite<f32[]>(nprobe);
                search_top_k_with_dis(nprobe,
             ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `segment_offset`

```

void IVF_Index_Storage::AddEmbedding(const SegmentOffset segment_offset, const void *embedding_ptr) {
    if (column_logical_type_ != LogicalType::kE...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `segment_offset_ptr`

```

void IVF_Index_Storage::AddEmbeddingBatch(const SegmentOffset *segment_offset_ptr, const void *embedding_ptr, const u32 embedding_num) {
    if (colu...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `size`

```
    : embedding_dimension_(embedding_dimension), centroids_num_(centroids_num), centroids_data_(std::move(centroids_data)) {
    assert(centroids_data...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `size_t`

```

size_t IVF_Index_Storage::MemoryUsed() const { return ivf_centroids_storage_.MemoryUsed() + ivf_parts_storage_->MemoryUsed(); }

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `sizeof`

```
void IVF_Centroids_Storage::Save(LocalFileHandle &file_handle) const {
    file_handle.Append(&embedding_dimension_, sizeof(embedding_dimension_));
  ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `sqrt`

```
                    f32 *centroid_data = normalized_centroids_data_cache_.data() + i * embedding_dimension_;
                    const f32 l2_rev = 1....
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `start_segment_offset`

```

void IVF_Index_Storage::AddEmbeddingBatch(const SegmentOffset start_segment_offset, const void *embedding_ptr, const u32 embedding_num) {
    if (col...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `static_cast`

```
            return AddEmbeddingT<embedding_data_type>(segment_offset,
                                                      static_cast<const Embeddin...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :logger;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `storage_option_`

```
    ivf_parts_storage_ =
        IVF_Parts_Storage::Make(embedding_dimension_, ivf_centroids_storage_.centroids_num(), embedding_data_type_, ivf_optio...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `support`

```
            RecoverableError(
                Status::NotSupport(fmt::format("IVF does not support {} metric now.", KnnExpr::KnnDistanceType2Str(knn_d...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `switch`

```
std::pair<u32, const f32 *> IVF_Centroids_Storage::GetCentroidDataForMetric(const KnnDistanceBase1 *knn_distance) const {
    switch (knn_distance->di...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## T

### `Train`

```

void IVF_Index_Storage::Train(const u32 training_embedding_num, const f32 *training_data, const u32 expect_centroid_num) {
    std::vector<f32> outpu...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `template`

```

template <EmbeddingDataType embedding_data_type>
void IVF_Index_Storage::AddEmbeddingT(const SegmentOffset segment_offset, const EmbeddingDataTypeToC...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `training_data`

```

void IVF_Index_Storage::Train(const u32 training_embedding_num, const f32 *training_data, const u32 expect_centroid_num) {
    std::vector<f32> outpu...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `training_embedding_num`

```

void IVF_Index_Storage::Train(const u32 training_embedding_num, const f32 *training_data, const u32 expect_centroid_num) {
    std::vector<f32> outpu...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `type`

```
import knn_expr;
import internal_types;
import logical_type;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `UnrecoverableError`

```
    if (column_logical_type_ != LogicalType::kEmbedding) [[unlikely]] {
        UnrecoverableError("Column is not embedding type");
    }
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `Unsupported`

```
        default: {
            UnrecoverableError("Unsupported distance type");
        }
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `u32`

```

IVF_Centroids_Storage::IVF_Centroids_Storage(const u32 embedding_dimension, const u32 centroids_num, std::vector<f32> &&centroids_data)
    : embeddi...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `unique_ptr`

```
        },
        [] { return std::pair<const f32 *, std::unique_ptr<f32[]>>(); });
    std::vector<u32> nprobe_result;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `unlikely`

```
void IVF_Index_Storage::AddEmbedding(const SegmentOffset segment_offset, const void *embedding_ptr) {
    if (column_logical_type_ != LogicalType::kEm...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `vec_size`

```
    file_handle.Read(&centroids_num_, sizeof(centroids_num_));
    const auto vec_size = centroids_num_ * embedding_dimension_;
    centroids_data_.re...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `vector`

```
import :index_ivf;
import :column_vector;
import :kmeans_partition;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `vector_distance`

```
import :ivf_index_util_func;
import :vector_distance;
import :mlas_matrix_multiply;
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `void`

```

void IVF_Centroids_Storage::Save(LocalFileHandle &file_handle) const {
    file_handle.Append(&embedding_dimension_, sizeof(embedding_dimension_));
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ivf_index_storage_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
