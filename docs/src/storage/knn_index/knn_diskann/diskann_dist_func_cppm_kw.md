# Keywords Index: diskann_dist_func.cppm

**Source:** `src/storage/knn_index/knn_diskann/diskann_dist_func.cppm`
**Total Keywords:** 165

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `alignment_factor_`

```

    size_t GetRequiredAlignment() const { return alignment_factor_; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `auto`

```
        for (u32 i = 0; i < dimension; ++i) {
            auto diff = static_cast<DiffType>(vector1[i] - vector2[i]);
            distance += diff * d...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `bool`

```

    bool PreprocessingRequired() const { return false; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Compare`

```

    f32 Compare(DataType *x, DataType *y, size_t dim) const {
        if (distance_metric_ == DiskAnnMetricType::Cosine) {
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Compute`

```

// Compute the L2 squared norm of vector
export template <typename ElemType = f32, typename DimType = u32>
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `ComputeClosestCenters`

```

export void ComputeClosestCenters(f32 *data,
                                  size_t num_points,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Cosine`

```
namespace infinity {
export enum class DiskAnnMetricType { L2, Cosine, IP, Invalid };

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `CosineDistance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskCosineDistance(const ElemType1 *vecto...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `CosineDistance_func_ptr_`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().CosineDistance_func_ptr_(vect...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `class`

```
namespace infinity {
export enum class DiskAnnMetricType { L2, Cosine, IP, Invalid };

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `closest_centers_ivf`

```
                                  size_t num_centers,
                                  u32 *closest_centers_ivf,
                                  st...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `const`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `constexpr`

```
DiffType DiskL2Distance(const ElemType1 *vector1, const ElemType2 *vector2, const DimType dimension) {
    if constexpr (std::is_same_v<ElemType1, f32...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## D

### `DataType`

```

export template <typename DataType>
class DiskAnnDistance {
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DiffType`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DimType`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DiskAnnDistance`

```
export template <typename DataType>
class DiskAnnDistance {
    using This = DiskAnnDistance<DataType>;
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DiskAnnMetricType`

```
namespace infinity {
export enum class DiskAnnMetricType { L2, Cosine, IP, Invalid };

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DiskComputL2sq`

```
export template <typename ElemType = f32, typename DimType = u32>
void DiskComputL2sq(ElemType *vecs_l2sq, ElemType *data, const DimType dim) {
    ma...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DiskCosineDistance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskCosineDistance(const ElemType1 *vecto...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DiskIPDistance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskIPDistance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DiskL2Distance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `DivRoundUp`

```

export inline u64 DivRoundUp(u64 X, u64 Y) { return (X / Y) + (X % Y != 0); }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `data`

```
export template <typename ElemType = f32, typename DimType = u32>
void DiskComputL2sq(ElemType *vecs_l2sq, ElemType *data, const DimType dim) {
    ma...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `diff`

```
        for (u32 i = 0; i < dimension; ++i) {
            auto diff = static_cast<DiffType>(vector1[i] - vector2[i]);
            distance += diff * d...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `dim`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `dimension`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `diskann_dist_func`

```

export module infinity_core:diskann_dist_func;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `distance`

```
    } else {
        DiffType distance{};
        for (u32 i = 0; i < dimension; ++i) {
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `distance_metric_`

```
public:
    DiskAnnDistance() : distance_metric_(DiskAnnMetricType::Invalid) {};
    DiskAnnDistance(DiskAnnMetricType metric) : distance_metric_(metr...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `dot_product`

```
    } else {
        DiffType dot_product{};
        DiffType norm1{};
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## E

### `ElemType`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `ElemType1`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `ElemType2`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `else`

```
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1, vector2, static_cast<size_t>(dimension));
    } else {
        DiffType distance{};
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `enum`

```
namespace infinity {
export enum class DiskAnnMetricType { L2, Cosine, IP, Invalid };

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `export`

```

export module infinity_core:diskann_dist_func;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## F

### `f32`

```
DiffType DiskL2Distance(const ElemType1 *vector1, const ElemType2 *vector2, const DimType dimension) {
    if constexpr (std::is_same_v<ElemType1, f32...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `false`

```

    bool PreprocessingRequired() const { return false; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## G

### `GetMetric`

```

    DiskAnnMetricType GetMetric() const { return distance_metric_; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `GetRequiredAlignment`

```

    size_t GetRequiredAlignment() const { return alignment_factor_; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `GetSIMD_FUNCTIONS`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## I

### `IPDistance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskIPDistance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `IPDistance_func_ptr_`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().IPDistance_func_ptr_(vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Invalid`

```
namespace infinity {
export enum class DiskAnnMetricType { L2, Cosine, IP, Invalid };

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `import`

```

import :search_top_1;
import :infinity_exception;
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `infinity`

```

export module infinity_core:diskann_dist_func;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:diskann_dist_func;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `infinity_exception`

```
import :search_top_1;
import :infinity_exception;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `inline`

```

export inline u64 RoundUp(u64 X, u64 Y) { return ((X + Y - 1) / Y) * Y; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `invalid`

```
        } else {
            UnrecoverableError("Metric type is invalid");
            return 0;
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `inverted_index`

```
                                  u32 *closest_centers_ivf,
                                  std::vector<size_t> *inverted_index = nullptr) {
    sea...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `is_same_v`

```
DiffType DiskL2Distance(const ElemType1 *vector1, const ElemType2 *vector2, const DimType dimension) {
    if constexpr (std::is_same_v<ElemType1, f32...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## J

### `just`

```
    void PreprocessQuery(const DataType *query_vec, const size_t query_dim, DataType *scratch_query) {
        // preprocessing not required now, just...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## L

### `L2Distance`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `L2Distance_func_ptr_`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## M

### `Make`

```

    static This Make(DiskAnnMetricType metric) { return This(metric); }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `Metric`

```
namespace infinity {
export enum class DiskAnnMetricType { L2, Cosine, IP, Invalid };

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `memcpy`

```
        // preprocessing not required now, just copy the query to scratch_query
        memcpy(scratch_query, query_vec, query_dim * sizeof(DataType))...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `metric`

```
public:
    DiskAnnDistance() : distance_metric_(DiskAnnMetricType::Invalid) {};
    DiskAnnDistance(DiskAnnMetricType metric) : distance_metric_(metr...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `module`

```

export module infinity_core:diskann_dist_func;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export enum class DiskAnnMetricType { L2, Cosine, IP, Invalid };
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `norm`

```
        DiffType dot_product{};
        DiffType norm1{};
        DiffType norm2{};
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `norm1`

```
        DiffType dot_product{};
        DiffType norm1{};
        DiffType norm2{};
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `norm2`

```
        DiffType norm1{};
        DiffType norm2{};
        for (u32 i = 0; i < dimension; ++i) {
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `normalise`

```

        // If preprocessing is required, normalise and copy the query
        // normalizeAndCopy(query_vec, (uint32_t)query_dim, query_scratch);
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `now`

```
    void PreprocessBasePoints(DataType *original_data, const size_t orig_dim, const size_t num_points) {
        // preprocessing not required now
   ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `nullptr`

```
                                  u32 *closest_centers_ivf,
                                  std::vector<size_t> *inverted_index = nullptr) {
    sea...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `num_centers`

```
                                  f32 *pivot_data,
                                  size_t num_centers,
                                  u32 *closes...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `num_points`

```
export void ComputeClosestCenters(f32 *data,
                                  size_t num_points,
                                  size_t dim,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `orig_dim`

```

    void PreprocessBasePoints(DataType *original_data, const size_t orig_dim, const size_t num_points) {
        // preprocessing not required now
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `original_data`

```

    void PreprocessBasePoints(DataType *original_data, const size_t orig_dim, const size_t num_points) {
        // preprocessing not required now
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## P

### `PreprocessBasePoints`

```

    void PreprocessBasePoints(DataType *original_data, const size_t orig_dim, const size_t num_points) {
        // preprocessing not required now
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `PreprocessQuery`

```

    void PreprocessQuery(const DataType *query_vec, const size_t query_dim, DataType *scratch_query) {
        // preprocessing not required now, jus...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `PreprocessingRequired`

```

    bool PreprocessingRequired() const { return false; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `pivot_data`

```
                                  size_t dim,
                                  f32 *pivot_data,
                                  size_t num_centers,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `preprocessing`

```
    void PreprocessBasePoints(DataType *original_data, const size_t orig_dim, const size_t num_points) {
        // preprocessing not required now
   ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `protected`

```

protected:
    DiskAnnMetricType distance_metric_;
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `public`

```

public:
    DiskAnnDistance() : distance_metric_(DiskAnnMetricType::Invalid) {};
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `push_back`

```
        for (size_t i = 0; i < num_points; ++i) {
            inverted_index[closest_centers_ivf[i]].push_back(i);
        }
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## Q

### `query`

```

    void PreprocessQuery(const DataType *query_vec, const size_t query_dim, DataType *scratch_query) {
        // preprocessing not required now, jus...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `query_dim`

```

    void PreprocessQuery(const DataType *query_vec, const size_t query_dim, DataType *scratch_query) {
        // preprocessing not required now, jus...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `query_scratch`

```
        // If preprocessing is required, normalise and copy the query
        // normalizeAndCopy(query_vec, (uint32_t)query_dim, query_scratch);
    ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `query_vec`

```

    void PreprocessQuery(const DataType *query_vec, const size_t query_dim, DataType *scratch_query) {
        // preprocessing not required now, jus...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## R

### `RoundUp`

```

export inline u64 RoundUp(u64 X, u64 Y) { return ((X + Y - 1) / Y) * Y; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `return`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `scratch_query`

```

    void PreprocessQuery(const DataType *query_vec, const size_t query_dim, DataType *scratch_query) {
        // preprocessing not required now, jus...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `search_top_1`

```

import :search_top_1;
import :infinity_exception;
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `search_top_1_without_dis`

```
                                  std::vector<size_t> *inverted_index = nullptr) {
    search_top_1_without_dis<f32, f32, f32, u32>(dim, num_points, d...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `size_t`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `sizeof`

```
        // preprocessing not required now, just copy the query to scratch_query
        memcpy(scratch_query, query_vec, query_dim * sizeof(DataType))...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `sqrt`

```
        }
        return dot_product != 0 ? dot_product / sqrt(norm1 * norm2) : 0;
    }
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `squared`

```

// Compute the L2 squared norm of vector
export template <typename ElemType = f32, typename DimType = u32>
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `static`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `static_cast`

```
    if constexpr (std::is_same_v<ElemType1, f32> && std::is_same_v<ElemType2, f32>) {
        return GetSIMD_FUNCTIONS().L2Distance_func_ptr_(vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## T

### `This`

```
class DiskAnnDistance {
    using This = DiskAnnDistance<DataType>;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `template`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `type`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `typename`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `UnrecoverableError`

```
        } else {
            UnrecoverableError("Metric type is invalid");
            return 0;
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `u32`

```

export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1,...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `u64`

```

export inline u64 RoundUp(u64 X, u64 Y) { return ((X + Y - 1) / Y) * Y; }

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `uint32_t`

```
        // If preprocessing is required, normalise and copy the query
        // normalizeAndCopy(query_vec, (uint32_t)query_dim, query_scratch);
    ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `using`

```
class DiskAnnDistance {
    using This = DiskAnnDistance<DataType>;

```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `vecs_l2sq`

```
export template <typename ElemType = f32, typename DimType = u32>
void DiskComputL2sq(ElemType *vecs_l2sq, ElemType *data, const DimType dim) {
    ma...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `vector`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `vector1`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `vector2`

```
export template <typename DiffType, typename ElemType1, typename ElemType2, typename DimType = u32>
DiffType DiskL2Distance(const ElemType1 *vector1, ...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `void`

```
export template <typename ElemType = f32, typename DimType = u32>
void DiskComputL2sq(ElemType *vecs_l2sq, ElemType *data, const DimType dim) {
    ma...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](diskann_dist_func_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
