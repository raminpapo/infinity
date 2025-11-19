# Keywords Index: knn_scan_data_impl.cpp

**Source:** `src/function/table/knn_scan_data_impl.cpp`
**Total Keywords:** 189

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `BaseTableRef`

```

KnnScanSharedData::KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                                     std::unique_ptr<std::vector<BlockM...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `BlockMeta`

```
KnnScanSharedData::KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                                     std::unique_ptr<std::vector<BlockMe...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `base_expression`

```
import :column_vector;
import :base_expression;
import :expression_state;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `bigger`

```

    // Use bigger topK for multivector HNSW retrieve
    i64 hnsw_topk = 10 * knn_scan_shared_data_->topk_;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `block_meta`

```
import :segment_index_meta;
import :block_meta;

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `block_metas`

```
KnnScanSharedData::KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                                     std::unique_ptr<std::vector<BlockMe...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `block_metas_`

```
                                     KnnDistanceType knn_distance_type)
    : table_ref_(table_ref), block_metas_(std::move(block_metas)), table_index...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `bool`

```

KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `break`

```
            dist_func_ = GetSIMD_FUNCTIONS().L2Distance_func_ptr_;
            break;
        }
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `CosineDistance_func_ptr_`

```
        case KnnDistanceType::kCosine: {
            dist_func_ = GetSIMD_FUNCTIONS().CosineDistance_func_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `case`

```
    switch (embedding_type) {
        case EmbeddingDataType::kElemFloat:
            return InitDistanceBase<f32, f32>(distance_type);
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :base_expression;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `const`

```

f32 hnsw_u8l2_f32_wrapper(const u8 *v1, const u8 *v2, size_t dim) { return static_cast<f32>(GetSIMD_FUNCTIONS().HNSW_U8L2_ptr_(v1, v2, dim)); }
f32 h...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `current_parallel_idx`

```

KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## D

### `DistDataType`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `data_block`

```
import :vector_distance;
import :data_block;
import :column_vector;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import knn_expr;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `default`

```

KnnScanSharedData::~KnnScanSharedData() = default;

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `dim`

```
                                     i64 topk,
                                     i64 query_dimension,
                                     i64 quer...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `dist_func_`

```
        case KnnDistanceType::kL2: {
            dist_func_ = GetSIMD_FUNCTIONS().L2Distance_func_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `dist_type`

```
template <>
void KnnDistance1<f32, f32>::InitKnnDistance1(KnnDistanceType dist_type) {
    switch (dist_type) {
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `distance_type`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
    retur...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## E

### `EmbeddingDataType`

```
                                     void *query_embedding,
                                     EmbeddingDataType elem_type,
                        ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `EmbeddingDataType2String`

```
            Status status = Status::NotSupport(
                fmt::format("Query EmbeddingDataType: {} is not support.", EmbeddingType::EmbeddingDat...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `EmbeddingType`

```
            Status status = Status::NotSupport(
                fmt::format("Query EmbeddingDataType: {} is not support.", EmbeddingType::EmbeddingDat...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `elem_type`

```
                                     void *query_embedding,
                                     EmbeddingDataType elem_type,
                        ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `embedding_type`

```

std::unique_ptr<KnnDistanceBase1> KnnDistanceBase1::Make(EmbeddingDataType embedding_type, KnnDistanceType distance_type) {
    switch (embedding_typ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `execute_block_scan_job`

```

KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `execute_block_scan_job_`

```
KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared_...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `expression_state`

```
import :base_expression;
import :expression_state;
import :status;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## F

### `f32`

```
        case EmbeddingDataType::kElemFloat:
            return InitDistanceBase<f32, f32>(distance_type);
        case EmbeddingDataType::kElemUInt8:
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `fmt`

```
            Status status = Status::NotSupport(
                fmt::format("Query EmbeddingDataType: {} is not support.", EmbeddingType::EmbeddingDat...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `format`

```
            Status status = Status::NotSupport(
                fmt::format("Query EmbeddingDataType: {} is not support.", EmbeddingType::EmbeddingDat...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## G

### `GetSIMD_FUNCTIONS`

```
        case KnnDistanceType::kL2: {
            dist_func_ = GetSIMD_FUNCTIONS().L2Distance_func_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## H

### `HNSW`

```
        case KnnDistanceType::kL2: {
            dist_func_ = GetSIMD_FUNCTIONS().HNSW_U8L2_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `HNSW_I8Cos_ptr_`

```
        case KnnDistanceType::kCosine: {
            dist_func_ = GetSIMD_FUNCTIONS().HNSW_I8Cos_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `HNSW_I8IP_ptr_`

```
        case KnnDistanceType::kInnerProduct: {
            dist_func_ = GetSIMD_FUNCTIONS().HNSW_I8IP_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `HNSW_I8L2_ptr_`

```
        case KnnDistanceType::kL2: {
            dist_func_ = GetSIMD_FUNCTIONS().HNSW_I8L2_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `HNSW_U8Cos_ptr_`

```
        case KnnDistanceType::kCosine: {
            dist_func_ = GetSIMD_FUNCTIONS().HNSW_U8Cos_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `HNSW_U8IP_ptr_`

```
        case KnnDistanceType::kInnerProduct: {
            dist_func_ = GetSIMD_FUNCTIONS().HNSW_U8IP_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `HNSW_U8L2_ptr_`

```
        case KnnDistanceType::kL2: {
            dist_func_ = GetSIMD_FUNCTIONS().HNSW_U8L2_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `HammingDistance_func_ptr_`

```
        case KnnDistanceType::kHamming: {
            dist_func_ = GetSIMD_FUNCTIONS().HammingDistance_func_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `hnsw_i8ip_f32_wrapper`

```
f32 hnsw_i8l2_f32_wrapper(const i8 *v1, const i8 *v2, size_t dim) { return static_cast<f32>(GetSIMD_FUNCTIONS().HNSW_I8L2_ptr_(v1, v2, dim)); }
f32 hn...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `hnsw_i8l2_f32_wrapper`

```

f32 hnsw_i8l2_f32_wrapper(const i8 *v1, const i8 *v2, size_t dim) { return static_cast<f32>(GetSIMD_FUNCTIONS().HNSW_I8L2_ptr_(v1, v2, dim)); }
f32 h...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `hnsw_topk`

```
    // Use bigger topK for multivector HNSW retrieve
    i64 hnsw_topk = 10 * knn_scan_shared_data_->topk_;
    std::swap(knn_scan_shared_data_->topk_...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `hnsw_u8ip_f32_wrapper`

```
f32 hnsw_u8l2_f32_wrapper(const u8 *v1, const u8 *v2, size_t dim) { return static_cast<f32>(GetSIMD_FUNCTIONS().HNSW_U8L2_ptr_(v1, v2, dim)); }
f32 hn...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `hnsw_u8l2_f32_wrapper`

```

f32 hnsw_u8l2_f32_wrapper(const u8 *v1, const u8 *v2, size_t dim) { return static_cast<f32>(GetSIMD_FUNCTIONS().HNSW_U8L2_ptr_(v1, v2, dim)); }
f32 h...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## I

### `IPDistance_func_ptr_`

```
        case KnnDistanceType::kInnerProduct: {
            dist_func_ = GetSIMD_FUNCTIONS().IPDistance_func_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `InitDistanceBase`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
    retur...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `InitKnnDistance1`

```
template <>
void KnnDistance1<f32, f32>::InitKnnDistance1(KnnDistanceType dist_type) {
    switch (dist_type) {
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `InitParameter`

```
                                     std::unique_ptr<std::vector<std::shared_ptr<SegmentIndexMeta>>> segment_index_metas,
                            ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `i32`

```
        default: {
            Status status = Status::NotSupport(fmt::format("KnnDistanceType: {} is not support.", (i32)dist_type));
            Rec...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `i64`

```
                                     std::vector<InitParameter> opt_params,
                                     i64 topk,
                           ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `i8`

```
        case EmbeddingDataType::kElemInt8:
            return InitDistanceBase<i8, f32>(distance_type);
        case EmbeddingDataType::kElemBit:
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `import`

```

import :knn_scan_data;
import :infinity_exception;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:knn_scan_data.impl;

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:knn_scan_data.impl;

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `infinity_exception`

```
import :knn_scan_data;
import :infinity_exception;
import :merge_knn;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `KnnDistance1`

```
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
    return std::make_unique<KnnDistance1<QueryDataType, DistDataTy...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `KnnDistanceBase1`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
    retur...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `KnnDistanceType`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
    retur...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `KnnScanFunctionData`

```

KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `KnnScanSharedData`

```

KnnScanSharedData::KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                                     std::unique_ptr<std::vector<BlockM...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `knn_distance_`

```
                                     EmbeddingDataType elem_type,
                                     KnnDistanceType knn_distance_type)
    : table_...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `knn_distance_type`

```
                                     EmbeddingDataType elem_type,
                                     KnnDistanceType knn_distance_type)
    : table_...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `knn_distance_type_`

```
      segment_index_metas_(std::move(segment_index_metas)), opt_params_(std::move(opt_params)), topk_(topk), query_dimension_(query_dimension),
      ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `knn_expr`

```
import data_type;
import knn_expr;
import statement_common;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `knn_result_handler`

```
import :merge_knn;
import :knn_result_handler;
import :vector_distance;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `knn_scan_data`

```

module infinity_core:knn_scan_data.impl;

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `knn_scan_shared_data_`

```
KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared_...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## L

### `L2Distance_func_ptr_`

```
        case KnnDistanceType::kL2: {
            dist_func_ = GetSIMD_FUNCTIONS().L2Distance_func_ptr_;
            break;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :simd_functions;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## M

### `Make`

```

std::unique_ptr<KnnDistanceBase1> KnnDistanceBase1::Make(EmbeddingDataType embedding_type, KnnDistanceType distance_type) {
    switch (embedding_typ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `MergeKnnBase`

```
    : knn_scan_shared_data_(shared_data), task_id_(current_parallel_idx), execute_block_scan_job_(execute_block_scan_job) {
    merge_knn_base_ = Merg...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `make_unique`

```
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
    return std::make_unique<KnnDistance1<QueryDataType, DistDataTy...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `merge_knn`

```
import :infinity_exception;
import :merge_knn;
import :knn_result_handler;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `merge_knn_base_`

```
    : knn_scan_shared_data_(shared_data), task_id_(current_parallel_idx), execute_block_scan_job_(execute_block_scan_job) {
    merge_knn_base_ = Merg...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `merge_knn_base_hnsw_`

```
    std::swap(knn_scan_shared_data_->topk_, hnsw_topk);
    merge_knn_base_hnsw_ = MergeKnnBase::Make(knn_scan_shared_data_);
    std::swap(knn_scan_s...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `module`

```

module infinity_core:knn_scan_data.impl;

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `move`

```
                                     KnnDistanceType knn_distance_type)
    : table_ref_(table_ref), block_metas_(std::move(block_metas)), table_index...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `multivector`

```

    // Use bigger topK for multivector HNSW retrieve
    i64 hnsw_topk = 10 * knn_scan_shared_data_->topk_;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## N

### `NotSupport`

```
        default: {
            Status status = Status::NotSupport(
                fmt::format("Query EmbeddingDataType: {} is not support.", Embeddin...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `nullptr`

```
            RecoverableError(status);
            return nullptr;
        }
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `opt_params`

```
                                     std::unique_ptr<std::vector<std::shared_ptr<SegmentIndexMeta>>> segment_index_metas,
                            ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `opt_params_`

```
    : table_ref_(table_ref), block_metas_(std::move(block_metas)), table_index_meta_(std::move(table_index_meta)),
      segment_index_metas_(std::mov...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## Q

### `Query`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `QueryDataType`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `query_count_`

```
      segment_index_metas_(std::move(segment_index_metas)), opt_params_(std::move(opt_params)), topk_(topk), query_dimension_(query_dimension),
      ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `query_dimension`

```
                                     i64 topk,
                                     i64 query_dimension,
                                     i64 quer...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `query_dimension_`

```
    : table_ref_(table_ref), block_metas_(std::move(block_metas)), table_index_meta_(std::move(table_index_meta)),
      segment_index_metas_(std::mov...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `query_elem_type_`

```
      segment_index_metas_(std::move(segment_index_metas)), opt_params_(std::move(opt_params)), topk_(topk), query_dimension_(query_dimension),
      ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `query_embedding`

```
                                     i64 query_dimension,
                                     i64 query_embedding_count,
                            ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `query_embedding_`

```
                                     i64 query_dimension,
                                     i64 query_embedding_count,
                            ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `query_embedding_count`

```
                                     i64 query_dimension,
                                     i64 query_embedding_count,
                            ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                fmt::format("Query EmbeddingDataType: {} is not support.", EmbeddingType::EmbeddingDataType2String(embedding_type)));
            Reco...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `retrieve`

```

    // Use bigger topK for multivector HNSW retrieve
    i64 hnsw_topk = 10 * knn_scan_shared_data_->topk_;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `return`

```
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
    return std::make_unique<KnnDistance1<QueryDataType, DistDataTy...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
                                     std::shared_ptr<TableIndexMeta> table_index_meta,
                                     std::unique_ptr<std::vecto...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `Status`

```
        default: {
            Status status = Status::NotSupport(
                fmt::format("Query EmbeddingDataType: {} is not support.", Embeddin...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :block_meta;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `segment_index_metas`

```
                                     std::shared_ptr<TableIndexMeta> table_index_meta,
                                     std::unique_ptr<std::vecto...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `segment_index_metas_`

```
    : table_ref_(table_ref), block_metas_(std::move(block_metas)), table_index_meta_(std::move(table_index_meta)),
      segment_index_metas_(std::mov...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `shared_data`

```

KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `shared_ptr`

```

KnnScanSharedData::KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                                     std::unique_ptr<std::vector<BlockM...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `simd_functions`

```
import :logger;
import :simd_functions;
import :table_index_meta;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `size_t`

```

f32 hnsw_u8l2_f32_wrapper(const u8 *v1, const u8 *v2, size_t dim) { return static_cast<f32>(GetSIMD_FUNCTIONS().HNSW_U8L2_ptr_(v1, v2, dim)); }
f32 h...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `statement_common`

```
import knn_expr;
import statement_common;

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `static_cast`

```

f32 hnsw_u8l2_f32_wrapper(const u8 *v1, const u8 *v2, size_t dim) { return static_cast<f32>(GetSIMD_FUNCTIONS().HNSW_U8L2_ptr_(v1, v2, dim)); }
f32 h...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `status`

```
import :expression_state;
import :status;
import :logger;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `support`

```
            Status status = Status::NotSupport(
                fmt::format("Query EmbeddingDataType: {} is not support.", EmbeddingType::EmbeddingDat...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `swap`

```
    i64 hnsw_topk = 10 * knn_scan_shared_data_->topk_;
    std::swap(knn_scan_shared_data_->topk_, hnsw_topk);
    merge_knn_base_hnsw_ = MergeKnnBase...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `switch`

```
std::unique_ptr<KnnDistanceBase1> KnnDistanceBase1::Make(EmbeddingDataType embedding_type, KnnDistanceType distance_type) {
    switch (embedding_type...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## T

### `TableIndexMeta`

```
                                     std::unique_ptr<std::vector<BlockMeta *>> block_metas,
                                     std::shared_ptr<Table...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `table_index_meta`

```
import :simd_functions;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `table_index_meta_`

```
                                     KnnDistanceType knn_distance_type)
    : table_ref_(table_ref), block_metas_(std::move(block_metas)), table_index...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `table_ref`

```

KnnScanSharedData::KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                                     std::unique_ptr<std::vector<BlockM...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `table_ref_`

```
                                     KnnDistanceType knn_distance_type)
    : table_ref_(table_ref), block_metas_(std::move(block_metas)), table_index...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `task_id_`

```
KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared_...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `template`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `topk`

```
                                     std::vector<InitParameter> opt_params,
                                     i64 topk,
                           ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `topk_`

```
    : table_ref_(table_ref), block_metas_(std::move(block_metas)), table_index_meta_(std::move(table_index_meta)),
      segment_index_metas_(std::mov...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `typename`

```

template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `Use`

```

    // Use bigger topK for multivector HNSW retrieve
    i64 hnsw_topk = 10 * knn_scan_shared_data_->topk_;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `u32`

```

KnnScanFunctionData::KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job)
    : knn_scan_shared...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `u8`

```
        case EmbeddingDataType::kElemUInt8:
            return InitDistanceBase<u8, f32>(distance_type);
        case EmbeddingDataType::kElemInt8:
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `unique_ptr`

```
template <typename QueryDataType, typename DistDataType>
std::unique_ptr<KnnDistanceBase1> InitDistanceBase(KnnDistanceType distance_type) {
    retur...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `vector`

```
import :knn_result_handler;
import :vector_distance;
import :data_block;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `vector_distance`

```
import :knn_result_handler;
import :vector_distance;
import :data_block;
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `void`

```
                                     i64 query_embedding_count,
                                     void *query_embedding,
                          ...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
