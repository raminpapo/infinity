# Keywords Index: kmeans_partition.cppm

**Source:** `src/storage/knn_index/knn_ivf/kmeans_partition.cppm`
**Total Keywords:** 270

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Assign`

```
    f32 previous_total_distance = std::numeric_limits<f32>::max();
    // Assign each vector to a partition
    std::vector<u32> training_data_partiti...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `add`

```

            // add distance to this_iter_distance
            this_iter_distance += std::reduce(partition_element_distance.begin(), partition_element...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `all`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `assign`

```
        f32 this_iter_distance = 0;
        // First : assign each training vector to a partition
        {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `assigned`

```

        // In the next loop, training data will be re-assigned to partitions.
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `auto`

```
            // search top 1
            auto search_top_1_with_dis = GetSIMD_FUNCTIONS().SearchTop1WithDisF32U32_func_ptr_;
            search_top_1_w...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `begin`

```
    std::vector<u32> permutation(vector_count);
    std::iota(permutation.begin(), permutation.end(), static_cast<u32>(0));
    for (u32 i = 0; i < ra...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `break`

```
        case MetricType::kMetricInnerProduct: {
            break;
        }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `CentroidType`

```
// normalize centroids
template <typename CentroidType>
inline void NormalizeCentroids(const u32 dimension, const u32 partition_num, CentroidType *cen...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `CentroidsOutputType`

```
constexpr int default_iteration_max = 10;
export template <typename ElemType, typename CentroidsOutputType>
[[nodiscard]] u32 GetKMeansCentroids(const...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `CentroidsType`

```

// CentroidsType: the type to calculate centroids
// partition_num: the number of partitions, default to sqrt(vector_count)
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Clear`

```
                                  partition_element_distance.data());
            // Clear partition_element_count
            memset(partition_elemen...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `calculate`

```

// CentroidsType: the type to calculate centroids
// partition_num: the number of partitions, default to sqrt(vector_count)
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `can`

```
    if (vectors_ptr == nullptr) {
        UnrecoverableError("vectors_ptr cannot be nullptr");
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `cannot`

```
    if (vectors_ptr == nullptr) {
        UnrecoverableError("vectors_ptr cannot be nullptr");
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `case`

```
    switch (metric) {
        case MetricType::kMetricL2:
        case MetricType::kMetricCosine:
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `centroid`

```

// normalize centroids
template <typename CentroidType>
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `centroid_pos_i`

```
                auto vector_pos_i = training_data + i * dimension;
                auto centroid_pos_i = centroids + training_data_partition_id[i] * d...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `centroids`

```

// normalize centroids
template <typename CentroidType>
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `centroids_destructor`

```
    CentroidsType *centroids = nullptr;
    std::unique_ptr<CentroidsType[]> centroids_destructor;
    if constexpr (std::is_same_v<CentroidsOutputTyp...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `centroids_num_ratio`

```
                                     u32 max_points_per_centroid = 256,
                                     float centroids_num_ratio = 1.0f) {
    u...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `centroids_output`

```
                                     const ElemType *vectors_ptr,
                                     std::vector<CentroidsOutputType> &centroids_out...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `centroids_output_vector`

```
                                     const ElemType *vectors_ptr,
                                     std::vector<CentroidsOutputType> &centroids_out...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `change`

```
                    memcpy(centroids + i * dimension, centroids + max_partition_id * dimension, dimension * sizeof(CentroidsType));
                  ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `che`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `choose`

```
    // If input vectors are too few, warning and use all vectors to train.
    // If input vectors are too many, randomly choose some vectors to train...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `chosen`

```
    {
        // If training vectors are randomly chosen, centroids can be copied from training data.
        // Otherwise, centroids need to be rando...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `cnt`

```
                for (u32 i = 0; i < partition_num; ++i) {
                    if (const auto cnt = partition_element_count[i]; cnt > 0) {
            ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `condition`

```

        // TODO:stop condition?
        if (metric == MetricType::kMetricL2 && this_iter_distance >= previous_total_distance)
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `const`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `constexpr`

```
// iteration_max: the max iteration count, default to 10
constexpr int default_iteration_max = 10;
export template <typename ElemType, typename Centro...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `copied`

```
    {
        // If training vectors are randomly chosen, centroids can be copied from training data.
        // Otherwise, centroids need to be rando...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `count`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## D

### `Dimension`

```
    if (dimension <= 0 || vector_count <= 0) {
        UnrecoverableError("Dimension and vector_count must be positive");
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Distance`

```
        CentroidType *centroid = centroids + i * dimension;
        const f32 square = IPDistance<f32>(centroid, centroid, dimension);
        if (squ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `data`

```
    centroids_output_vector.resize(dimension * partition_num);
    CentroidsOutputType *centroids_output = centroids_output_vector.data();
    Centroi...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `default`

```
// CentroidsType: the type to calculate centroids
// partition_num: the number of partitions, default to sqrt(vector_count)
// iteration_max: the max ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `default_iteration_max`

```
// iteration_max: the max iteration count, default to 10
constexpr int default_iteration_max = 10;
export template <typename ElemType, typename Centro...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `dimension`

```
template <typename CentroidType>
inline void NormalizeCentroids(const u32 dimension, const u32 partition_num, CentroidType *centroids) {
    for (u32 ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `distance`

```
import :index_base;
import :vector_distance;
import :logger;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `div`

```
        if (square > 0) {
            f32 div = 1.0f / sqrt(square);
            for (u32 j = 0; j < dimension; ++j) {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `divide`

```
            }
            // For L2 metric, divide the count. If there is no vector in a partition, the centroid of this partition will not be updated...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## E

### `ElemType`

```
constexpr int default_iteration_max = 10;
export template <typename ElemType, typename CentroidsOutputType>
[[nodiscard]] u32 GetKMeansCentroids(const...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `each`

```
    f32 previous_total_distance = std::numeric_limits<f32>::max();
    // Assign each vector to a partition
    std::vector<u32> training_data_partiti...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `elemtype_training_data`

```

    const ElemType *elemtype_training_data = vectors_ptr;
    // Release temporary random training data when out of scope
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `else`

```
        centroids = centroids_output;
    } else {
        centroids_destructor = std::make_unique<CentroidsType[]>(dimension * partition_num);
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `end`

```
    std::vector<u32> permutation(vector_count);
    std::iota(permutation.begin(), permutation.end(), static_cast<u32>(0));
    for (u32 i = 0; i < ra...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `epsilon`

```
                    // slightly change che i and max_partition_id centroid vector
                    constexpr f32 epsilon = 1 / 1024.0;
            ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `every`

```
        //  Now sort the centroids by the number of vectors in each partition.
        //  For every vacant partition, split the partition with the mo...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `export`

```

export module infinity_core:kmeans_partition;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## F

### `First`

```
        f32 this_iter_distance = 0;
        // First : assign each training vector to a partition
        {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `For`

```
            }
            // For L2 metric, divide the count. If there is no vector in a partition, the centroid of this partition will not be updated...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `f32`

```
        CentroidType *centroid = centroids + i * dimension;
        const f32 square = IPDistance<f32>(centroid, centroid, dimension);
        if (squ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `few`

```

    // If input vectors are too few, warning and use all vectors to train.
    // If input vectors are too many, randomly choose some vectors to trai...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `find`

```
                if (partition_element_count[i] == 0) {
                    // find the partition with the most vectors
                    u32 max_par...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `float`

```
                                     u32 max_points_per_centroid = 256,
                                     float centroids_num_ratio = 1.0f) {
    u...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `from`

```
    {
        // If training vectors are randomly chosen, centroids can be copied from training data.
        // Otherwise, centroids need to be rando...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## G

### `GetKMeansCentroids`

```
export template <typename ElemType, typename CentroidsOutputType>
[[nodiscard]] u32 GetKMeansCentroids(const MetricType metric,
                      ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `GetSIMD_FUNCTIONS`

```
            // search top 1
            auto search_top_1_with_dis = GetSIMD_FUNCTIONS().SearchTop1WithDisF32U32_func_ptr_;
            search_top_1_w...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `gen`

```
    std::random_device rd;
    std::mt19937 gen(rd());
    std::vector<u32> permutation(vector_count);
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `generate`

```
    for (u32 i = 0; i < random_num; ++i) {
        // generate j in range [i, vector_count)
        std::uniform_int_distribution<u32> dis(i, vector_c...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `generated`

```
        // If training vectors are randomly chosen, centroids can be copied from training data.
        // Otherwise, centroids need to be randomly ge...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `get`

```
        centroids_destructor = std::make_unique<CentroidsType[]>(dimension * partition_num);
        centroids = centroids_destructor.get();
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `greater`

```
    if (partition_num > vector_count) {
        UnrecoverableError("partition_num cannot be greater than vector_count");
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## H

### `How`

```
        // Third: split partitions when needed
        // TODO: When to split? How?
        //  Now sort the centroids by the number of vectors in eac...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## I

### `IPDistance`

```
        CentroidType *centroid = centroids + i * dimension;
        const f32 square = IPDistance<f32>(centroid, centroid, dimension);
        if (squ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Initializing`

```

    // Initializing centroids
    {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Iteration`

```

    // Iteration
    for (u32 iter = 1; iter <= iteration_max; ++iter) {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `implemented`

```
        case MetricType::kInvalid: {
            UnrecoverableError("Metric type not implemented");
        }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `import`

```

import :infinity_exception;
import :index_base;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `increased`

```
        if (partition_num <= 0) {
            LOG_WARN("GetKMeansCentroids: partition_num too small, maybe centroids_num_ratio should be increased.");...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `index_base`

```
import :infinity_exception;
import :index_base;
import :vector_distance;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `infinity`

```

export module infinity_core:kmeans_partition;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:kmeans_partition;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;
import :index_base;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `info`

```

    // Record some information
    f32 previous_total_distance = std::numeric_limits<f32>::max();
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `information`

```

    // Record some information
    f32 previous_total_distance = std::numeric_limits<f32>::max();
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `inline`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `inner`

```
        }
        // normalize centroids if inner product metric is used
        if (metric == MetricType::kMetricInnerProduct || metric == MetricType...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `input`

```

    // If input vectors are too few, warning and use all vectors to train.
    // If input vectors are too many, randomly choose some vectors to trai...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `int`

```
        // generate j in range [i, vector_count)
        std::uniform_int_distribution<u32> dis(i, vector_count - 1);
        if (const u32 j = dis(ge...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `inv`

```
                    if (const auto cnt = partition_element_count[i]; cnt > 0) {
                        const f32 inv = 1.0f / static_cast<f32>(cnt);
...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `iota`

```
    std::vector<u32> permutation(vector_count);
    std::iota(permutation.begin(), permutation.end(), static_cast<u32>(0));
    for (u32 i = 0; i < ra...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `is_same_v`

```
    std::unique_ptr<CentroidsType[]> centroids_destructor;
    if constexpr (std::is_same_v<CentroidsOutputType, CentroidsType>) {
        centroids =...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `iter`

```
// partition_num: the number of partitions, default to sqrt(vector_count)
// iteration_max: the max iteration count, default to 10
constexpr int defau...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `iteration`

```
// partition_num: the number of partitions, default to sqrt(vector_count)
// iteration_max: the max iteration count, default to 10
constexpr int defau...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `iteration_max`

```
// partition_num: the number of partitions, default to sqrt(vector_count)
// iteration_max: the max iteration count, default to 10
constexpr int defau...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `kmeans_partition`

```

export module infinity_core:kmeans_partition;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `LOG_TRACE`

```
        if (u32 min_num = min_points_per_centroid * partition_num; vector_count < min_num) {
            LOG_TRACE("GetKMeansCentroids: warning : too ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `LOG_WARN`

```
        if (partition_num <= 0) {
            LOG_WARN("GetKMeansCentroids: partition_num too small, maybe centroids_num_ratio should be increased.");...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `logger`

```
import :vector_distance;
import :logger;
import :simd_functions;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `loop`

```

        // In the next loop, training data will be re-assigned to partitions.
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## M

### `Metric`

```
export template <typename ElemType, typename CentroidsOutputType>
[[nodiscard]] u32 GetKMeansCentroids(const MetricType metric,
                      ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `MetricType`

```
export template <typename ElemType, typename CentroidsOutputType>
[[nodiscard]] u32 GetKMeansCentroids(const MetricType metric,
                      ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `make_unique`

```
    } else {
        centroids_destructor = std::make_unique<CentroidsType[]>(dimension * partition_num);
        centroids = centroids_destructor.get...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `many`

```
    // If input vectors are too few, warning and use all vectors to train.
    // If input vectors are too many, randomly choose some vectors to train...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `max`

```
// partition_num: the number of partitions, default to sqrt(vector_count)
// iteration_max: the max iteration count, default to 10
constexpr int defau...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `max_num`

```
        }
        if (u32 max_num = max_points_per_centroid * partition_num; vector_count > max_num) {
            LOG_TRACE("GetKMeansCentroids: warn...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `max_partition_element_count`

```
                    u32 max_partition_id = 0;
                    u32 max_partition_element_count = 0;
                    for (u32 j = 0; j < partiti...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `max_partition_id`

```
                    // find the partition with the most vectors
                    u32 max_partition_id = 0;
                    u32 max_partition_el...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `max_points_per_centroid`

```
                                     u32 min_points_per_centroid = 32,
                                     u32 max_points_per_centroid = 256,
       ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `maybe`

```
        if (partition_num <= 0) {
            LOG_WARN("GetKMeansCentroids: partition_num too small, maybe centroids_num_ratio should be increased.");...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `memcpy`

```
                for (u32 i = 0; i < training_data_num; ++i) {
                    memcpy(random_elemtype_training_data_destructor.get() + i * dimensio...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `memset`

```
            // Clear partition_element_count
            memset(partition_element_count.data(), 0, sizeof(u32) * partition_num);
            // calcul...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `metric`

```
export template <typename ElemType, typename CentroidsOutputType>
[[nodiscard]] u32 GetKMeansCentroids(const MetricType metric,
                      ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `min_num`

```
    {
        if (u32 min_num = min_points_per_centroid * partition_num; vector_count < min_num) {
            LOG_TRACE("GetKMeansCentroids: warning ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `min_points_per_centroid`

```
                                     u32 iteration_max = 0,
                                     u32 min_points_per_centroid = 32,
                   ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `minus_epsilon`

```
                    constexpr f32 plus_epsilon = 1 + epsilon;
                    constexpr f32 minus_epsilon = 1 - epsilon;
                    for (...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `module`

```

export module infinity_core:kmeans_partition;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `more`

```
        if (u32 max_num = max_points_per_centroid * partition_num; vector_count > max_num) {
            LOG_TRACE("GetKMeansCentroids: warning : too ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `most`

```
        //  Now sort the centroids by the number of vectors in each partition.
        //  For every vacant partition, split the partition with the mo...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `mt19937`

```
    std::random_device rd;
    std::mt19937 gen(rd());
    std::vector<u32> permutation(vector_count);
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `must`

```
    if (dimension <= 0 || vector_count <= 0) {
        UnrecoverableError("Dimension and vector_count must be positive");
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## N

### `NormalizeCentroids`

```
template <typename CentroidType>
inline void NormalizeCentroids(const u32 dimension, const u32 partition_num, CentroidType *centroids) {
    for (u32 ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Now`

```
        // TODO: When to split? How?
        //  Now sort the centroids by the number of vectors in each partition.
        //  For every vacant parti...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `need`

```
        // If training vectors are randomly chosen, centroids can be copied from training data.
        // Otherwise, centroids need to be randomly ge...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `needed`

```

        // Third: split partitions when needed
        // TODO: When to split? How?
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `next`

```

        // In the next loop, training data will be re-assigned to partitions.
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `nodiscard`

```
export template <typename ElemType, typename CentroidsOutputType>
[[nodiscard]] u32 GetKMeansCentroids(const MetricType metric,
                      ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `normalize`

```

// normalize centroids
template <typename CentroidType>
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `nullptr`

```
    }
    if (vectors_ptr == nullptr) {
        UnrecoverableError("vectors_ptr cannot be nullptr");
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `number`

```
// CentroidsType: the type to calculate centroids
// partition_num: the number of partitions, default to sqrt(vector_count)
// iteration_max: the max ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `numeric_limits`

```
    // Record some information
    f32 previous_total_distance = std::numeric_limits<f32>::max();
    // Assign each vector to a partition
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## O

### `Otherwise`

```
        // If training vectors are randomly chosen, centroids can be copied from training data.
        // Otherwise, centroids need to be randomly ge...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Output`

```
constexpr int default_iteration_max = 10;
export template <typename ElemType, typename CentroidsOutputType>
[[nodiscard]] u32 GetKMeansCentroids(const...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `old`

```

    std::unique_ptr<CentroidsType[]> training_data_holder;
    const CentroidsType *training_data = nullptr;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `out`

```
                                     const ElemType *vectors_ptr,
                                     std::vector<CentroidsOutputType> &centroids_out...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## P

### `partition`

```

export module infinity_core:kmeans_partition;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `partition_element_count`

```
    // Record the number of vectors in each partition
    std::vector<u32> partition_element_count(partition_num);

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `partition_element_distance`

```
    // Distance
    std::vector<f32> partition_element_distance(training_data_num);
    // Record the number of vectors in each partition
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `partition_num`

```
template <typename CentroidType>
inline void NormalizeCentroids(const u32 dimension, const u32 partition_num, CentroidType *centroids) {
    for (u32 ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `partitions`

```
// CentroidsType: the type to calculate centroids
// partition_num: the number of partitions, default to sqrt(vector_count)
// iteration_max: the max ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `permutation`

```
    std::mt19937 gen(rd());
    std::vector<u32> permutation(vector_count);
    std::iota(permutation.begin(), permutation.end(), static_cast<u32>(0))...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `plus_epsilon`

```
                    constexpr f32 epsilon = 1 / 1024.0;
                    constexpr f32 plus_epsilon = 1 + epsilon;
                    constexpr f3...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `positive`

```
    if (dimension <= 0 || vector_count <= 0) {
        UnrecoverableError("Dimension and vector_count must be positive");
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `previous_total_distance`

```
    // Record some information
    f32 previous_total_distance = std::numeric_limits<f32>::max();
    // Assign each vector to a partition
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `product`

```
        }
        // normalize centroids if inner product metric is used
        if (metric == MetricType::kMetricInnerProduct || metric == MetricType...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## R

### `RandomPermutatePartially`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Record`

```

    // Record some information
    f32 previous_total_distance = std::numeric_limits<f32>::max();
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Release`

```
    const ElemType *elemtype_training_data = vectors_ptr;
    // Release temporary random training data when out of scope
    std::unique_ptr<ElemType...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `random`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `random_device`

```
    }
    std::random_device rd;
    std::mt19937 gen(rd());
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `random_elemtype_training_data_destructor`

```
    // Release temporary random training data when out of scope
    std::unique_ptr<ElemType[]> random_elemtype_training_data_destructor;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `random_ids`

```
            {
                std::vector<u32> random_ids = RandomPermutatePartially(vector_count, training_data_num);
                random_elemtype...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `random_num`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `randomly`

```
    // If input vectors are too few, warning and use all vectors to train.
    // If input vectors are too many, randomly choose some vectors to train...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `range`

```
    for (u32 i = 0; i < random_num; ++i) {
        // generate j in range [i, vector_count)
        std::uniform_int_distribution<u32> dis(i, vector_c...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `reduce`

```
            // add distance to this_iter_distance
            this_iter_distance += std::reduce(partition_element_distance.begin(), partition_element_...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `resize`

```
    }
    centroids_output_vector.resize(dimension * partition_num);
    CentroidsOutputType *centroids_output = centroids_output_vector.data();
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `results`

```

    // Output results if typeof(centroids_output) != typeof(centroids)
    if constexpr (!std::is_same_v<CentroidsOutputType, CentroidsType>) {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `return`

```
    }
    return permutation;
}
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## S

### `SearchTop1WithDisF32U32_func_ptr_`

```
            // search top 1
            auto search_top_1_with_dis = GetSIMD_FUNCTIONS().SearchTop1WithDisF32U32_func_ptr_;
            search_top_1_w...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Second`

```
        }
        // Second : update centroids
        {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Sum`

```
            memset(centroids, 0, sizeof(CentroidsType) * partition_num * dimension);
            // Sum
            for (u32 i = 0; i < training_data_...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `scope`

```
    const ElemType *elemtype_training_data = vectors_ptr;
    // Release temporary random training data when out of scope
    std::unique_ptr<ElemType...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `search`

```
        {
            // search top 1
            auto search_top_1_with_dis = GetSIMD_FUNCTIONS().SearchTop1WithDisF32U32_func_ptr_;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `search_top_1_with_dis`

```
            // search top 1
            auto search_top_1_with_dis = GetSIMD_FUNCTIONS().SearchTop1WithDisF32U32_func_ptr_;
            search_top_1_w...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `should`

```
        if (partition_num <= 0) {
            LOG_WARN("GetKMeansCentroids: partition_num too small, maybe centroids_num_ratio should be increased.");...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `simd_functions`

```
import :logger;
import :simd_functions;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `sizeof`

```
                           vectors_ptr + random_ids[i] * dimension,
                           dimension * sizeof(ElemType));
                }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `slightly`

```
                    memcpy(centroids + i * dimension, centroids + max_partition_id * dimension, dimension * sizeof(CentroidsType));
                  ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `small`

```
        if (partition_num <= 0) {
            LOG_WARN("GetKMeansCentroids: partition_num too small, maybe centroids_num_ratio should be increased.");...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `some`

```
    // If input vectors are too few, warning and use all vectors to train.
    // If input vectors are too many, randomly choose some vectors to train...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `sort`

```
        // TODO: When to split? How?
        //  Now sort the centroids by the number of vectors in each partition.
        //  For every vacant parti...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `split`

```

        // Third: split partitions when needed
        // TODO: When to split? How?
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `sqrt`

```
        if (square > 0) {
            f32 div = 1.0f / sqrt(square);
            for (u32 j = 0; j < dimension; ++j) {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `square`

```
        CentroidType *centroid = centroids + i * dimension;
        const f32 square = IPDistance<f32>(centroid, centroid, dimension);
        if (squ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `static_cast`

```
    std::vector<u32> permutation(vector_count);
    std::iota(permutation.begin(), permutation.end(), static_cast<u32>(0));
    for (u32 i = 0; i < ra...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `stop`

```

        // TODO:stop condition?
        if (metric == MetricType::kMetricL2 && this_iter_distance >= previous_total_distance)
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `swap`

```
        if (const u32 j = dis(gen); i != j) {
            // swap vectors[i] and vectors[j]
            std::swap(permutation[i], permutation[j]);
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `switch`

```
    using CentroidsType = f32;
    switch (metric) {
        case MetricType::kMetricL2:
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## T

### `TODO`

```
        // Third: split partitions when needed
        // TODO: When to split? How?
        //  Now sort the centroids by the number of vectors in eac...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `Third`

```

        // Third: split partitions when needed
        // TODO: When to split? How?
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `template`

```
// normalize centroids
template <typename CentroidType>
inline void NormalizeCentroids(const u32 dimension, const u32 partition_num, CentroidType *cen...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `temporary`

```
    const ElemType *elemtype_training_data = vectors_ptr;
    // Release temporary random training data when out of scope
    std::unique_ptr<ElemType...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `than`

```
    if (partition_num > vector_count) {
        UnrecoverableError("partition_num cannot be greater than vector_count");
    }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `there`

```
            }
            // For L2 metric, divide the count. If there is no vector in a partition, the centroid of this partition will not be updated...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `this_iter_distance`

```
        // info
        f32 this_iter_distance = 0;
        // First : assign each training vector to a partition
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `too`

```
        if (partition_num <= 0) {
            LOG_WARN("GetKMeansCentroids: partition_num too small, maybe centroids_num_ratio should be increased.");...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `top`

```
        {
            // search top 1
            auto search_top_1_with_dis = GetSIMD_FUNCTIONS().SearchTop1WithDisF32U32_func_ptr_;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `train`

```

    u32 training_data_num = vector_count;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `training`

```

    u32 training_data_num = vector_count;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `training_data`

```

    u32 training_data_num = vector_count;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `training_data_holder`

```

    std::unique_ptr<CentroidsType[]> training_data_holder;
    const CentroidsType *training_data = nullptr;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `training_data_num`

```

    u32 training_data_num = vector_count;

```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `training_data_partition_id`

```
    // Assign each vector to a partition
    std::vector<u32> training_data_partition_id(training_data_num);
    // Distance
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `type`

```
// normalize centroids
template <typename CentroidType>
inline void NormalizeCentroids(const u32 dimension, const u32 partition_num, CentroidType *cen...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `typename`

```
// normalize centroids
template <typename CentroidType>
inline void NormalizeCentroids(const u32 dimension, const u32 partition_num, CentroidType *cen...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `typeof`

```

    // Output results if typeof(centroids_output) != typeof(centroids)
    if constexpr (!std::is_same_v<CentroidsOutputType, CentroidsType>) {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `UnrecoverableError`

```
        case MetricType::kInvalid: {
            UnrecoverableError("Metric type not implemented");
        }
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `u32`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `uniform_int_distribution`

```
        // generate j in range [i, vector_count)
        std::uniform_int_distribution<u32> dis(i, vector_count - 1);
        if (const u32 j = dis(ge...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `unique_ptr`

```
    CentroidsType *centroids = nullptr;
    std::unique_ptr<CentroidsType[]> centroids_destructor;
    if constexpr (std::is_same_v<CentroidsOutputTyp...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `update`

```
        }
        // Second : update centroids
        {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `updated`

```
            }
            // For L2 metric, divide the count. If there is no vector in a partition, the centroid of this partition will not be updated...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `used`

```
        }
        // normalize centroids if inner product metric is used
        if (metric == MetricType::kMetricInnerProduct || metric == MetricType...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `using`

```
                                     float centroids_num_ratio = 1.0f) {
    using CentroidsType = f32;
    switch (metric) {
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `vacant`

```
        //  Now sort the centroids by the number of vectors in each partition.
        //  For every vacant partition, split the partition with the mo...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `vector`

```
import :index_base;
import :vector_distance;
import :logger;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `vector_count`

```

inline std::vector<u32> RandomPermutatePartially(const u32 vector_count, u32 random_num = 0) {
    if (random_num == 0 || random_num > vector_count) ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `vector_distance`

```
import :index_base;
import :vector_distance;
import :logger;
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `vector_pos_i`

```
            for (u32 i = 0; i < training_data_num; ++i) {
                auto vector_pos_i = training_data + i * dimension;
                auto cent...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `vectors`

```
        if (const u32 j = dis(gen); i != j) {
            // swap vectors[i] and vectors[j]
            std::swap(permutation[i], permutation[j]);
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `vectors_ptr`

```
                                     const u32 vector_count,
                                     const ElemType *vectors_ptr,
                       ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `void`

```
template <typename CentroidType>
inline void NormalizeCentroids(const u32 dimension, const u32 partition_num, CentroidType *centroids) {
    for (u32 ...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `When`

```
        // Third: split partitions when needed
        // TODO: When to split? How?
        //  Now sort the centroids by the number of vectors in eac...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `warning`

```

    // If input vectors are too few, warning and use all vectors to train.
    // If input vectors are too many, randomly choose some vectors to trai...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `when`

```
    const ElemType *elemtype_training_data = vectors_ptr;
    // Release temporary random training data when out of scope
    std::unique_ptr<ElemType...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `will`

```
            }
            // For L2 metric, divide the count. If there is no vector in a partition, the centroid of this partition will not be updated...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kmeans_partition_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
