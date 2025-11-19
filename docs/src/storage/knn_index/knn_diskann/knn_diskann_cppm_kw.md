# Keywords Index: knn_diskann.cppm

**Source:** `src/storage/knn_index/knn_diskann/knn_diskann.cppm`
**Total Keywords:** 146

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `algo`

```
namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `Begin`

```

    void Begin() {
        if (begin_ || this->query_count_ == 0) {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `begin_`

```
    void Begin() {
        if (begin_ || this->query_count_ == 0) {
            return;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `bool`

```

    [[nodiscard]] static bool CompareDist(const DistType &a, const DistType &b) { return Compare::Compare(b, a); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `Compare`

```
namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `CompareDist`

```

    [[nodiscard]] static bool CompareDist(const DistType &a, const DistType &b) { return Compare::Compare(b, a); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `CreateIndex`

```

    void CreateIndex() {
        // TODO
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `class`

```
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
    using DistType = typename Compare::DistanceType...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `const`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `constexpr`

```

    [[nodiscard]] static constexpr DistType InvalidValue() { return Compare::InitialValue(); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## D

### `DistType`

```
class KnnDiskAnn {
    using DistType = typename Compare::DistanceType;
    using ResultHandler = ReservoirResultHandler<Compare>;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `DistanceType`

```
class KnnDiskAnn {
    using DistType = typename Compare::DistanceType;
    using ResultHandler = ReservoirResultHandler<Compare>;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `deprecated_knn_distance`

```

import :deprecated_knn_distance;
import :infinity_exception;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `dimension`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `diskann_dist_func`

```
import :diskann_index_data;
import :diskann_dist_func;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `diskann_index_data`

```
import :logger;
import :diskann_index_data;
import :diskann_dist_func;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `distance_array_`

```
        id_array_ = std::make_unique_for_overwrite<RowID[]>(top_k * query_count);
        distance_array_ = std::make_unique_for_overwrite<DistType[]>...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## E

### `EmbeddingDataType`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `End`

```

    void End() {
        if (!begin_) {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `EndWithoutSort`

```

    void EndWithoutSort() {
        if (!begin_) {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `elem_data_type`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `exceeds`

```
        if (idx >= this->query_count_) {
            UnrecoverableError("Query index exceeds the limit");
        }
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `explicit`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `export`

```

export module infinity_core:knn_diskann;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## F

### `false`

```
        result_handler_->End();
        begin_ = false;
    }
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## G

### `GetDistanceByIdx`

```

    [[nodiscard]] inline DistType *GetDistanceByIdx(u64 idx) const {
        if (idx >= this->query_count_) {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `GetDistances`

```

    [[nodiscard]] inline DistType *GetDistances() const { return distance_array_.get(); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `GetIDByIdx`

```

    [[nodiscard]] inline RowID *GetIDByIdx(u64 idx) const {
        if (idx >= this->query_count_) {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `GetIDs`

```

    [[nodiscard]] inline RowID *GetIDs() const { return id_array_.get(); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `get`

```
        distance_array_ = std::make_unique_for_overwrite<DistType[]>(top_k * query_count);
        result_handler_ = std::make_unique<ResultHandler>(q...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `InitialValue`

```

    [[nodiscard]] static constexpr DistType InvalidValue() { return Compare::InitialValue(); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `InvalidValue`

```

    [[nodiscard]] static constexpr DistType InvalidValue() { return Compare::InitialValue(); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `id_array_`

```
        : KnnDistance<DistType>(algo, elem_data_type, query_count, dimension, top_k), queries_(queries) {
        id_array_ = std::make_unique_for_ove...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `idx`

```

    [[nodiscard]] inline DistType *GetDistanceByIdx(u64 idx) const {
        if (idx >= this->query_count_) {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `import`

```

import :deprecated_knn_distance;
import :infinity_exception;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `index`

```
import :infinity_exception;
import :index_base;
import :kmeans_partition;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `index_base`

```
import :infinity_exception;
import :index_base;
import :kmeans_partition;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `infinity`

```

export module infinity_core:knn_diskann;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:knn_diskann;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `infinity_exception`

```
import :deprecated_knn_distance;
import :infinity_exception;
import :index_base;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline DistType *GetDistances() const { return distance_array_.get(); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `KnnDiskAnn`

```
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
    using DistType = typename Compare::DistanceType...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `KnnDistance`

```
namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `KnnDistanceAlgoType`

```
namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `kmeans_partition`

```
import :index_base;
import :kmeans_partition;
import :search_top_1;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `knn_diskann`

```

export module infinity_core:knn_diskann;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `knn_expr`

```

import knn_expr;
import internal_types;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `knn_result_handler`

```
import :search_top_k;
import :knn_result_handler;
import :logger;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `logger`

```
import :knn_result_handler;
import :logger;
import :diskann_index_data;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## M

### `MetricType`

```
namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `make_unique`

```
        : KnnDistance<DistType>(algo, elem_data_type, query_count, dimension, top_k), queries_(queries) {
        id_array_ = std::make_unique_for_ove...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `make_unique_for_overwrite`

```
        : KnnDistance<DistType>(algo, elem_data_type, query_count, dimension, top_k), queries_(queries) {
        id_array_ = std::make_unique_for_ove...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `maybe`

```

    size_t query_count_{}; // maybe unused
    size_t top_k_{};       // maybe unused
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `metric`

```
namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `module`

```

export module infinity_core:knn_diskann;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline DistType *GetDistances() const { return distance_array_.get(); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `private`

```

private:
    std::unique_ptr<RowID[]> id_array_{};
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `public`

```

public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## Q

### `Query`

```
        if (idx >= this->query_count_) {
            UnrecoverableError("Query index exceeds the limit");
        }
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `queries`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `queries_`

```
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDistance<Di...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `query_count`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `query_count_`

```
    void Begin() {
        if (begin_ || this->query_count_ == 0) {
            return;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## R

### `ReInitialize`

```

    void ReInitialize() {
        if (begin_ || this->query_count_ == 0) {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `ReservoirResultHandler`

```
    using DistType = typename Compare::DistanceType;
    using ResultHandler = ReservoirResultHandler<Compare>;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `ResultHandler`

```
    using DistType = typename Compare::DistanceType;
    using ResultHandler = ReservoirResultHandler<Compare>;

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `RowID`

```
        : KnnDistance<DistType>(algo, elem_data_type, query_count, dimension, top_k), queries_(queries) {
        id_array_ = std::make_unique_for_ove...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `result_handler_`

```
        distance_array_ = std::make_unique_for_overwrite<DistType[]>(top_k * query_count);
        result_handler_ = std::make_unique<ResultHandler>(q...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `return`

```
        if (begin_ || this->query_count_ == 0) {
            return;
        }
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## S

### `Search`

```

    void Search() {
        // TODO
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `search_top_1`

```
import :kmeans_partition;
import :search_top_1;
import :search_top_k;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `search_top_k`

```
import :search_top_1;
import :search_top_k;
import :knn_result_handler;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `size_t`

```

    size_t query_count_{}; // maybe unused
    size_t top_k_{};       // maybe unused
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `static`

```

    [[nodiscard]] static constexpr DistType InvalidValue() { return Compare::InitialValue(); }

```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `std`

```
        : KnnDistance<DistType>(algo, elem_data_type, query_count, dimension, top_k), queries_(queries) {
        id_array_ = std::make_unique_for_ove...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## T

### `TODO`

```
    void CreateIndex() {
        // TODO
    }
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `template`

```
namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `top_k`

```
import :search_top_1;
import :search_top_k;
import :knn_result_handler;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `top_k_`

```
        }
        return distance_array_.get() + idx * this->top_k_;
    }
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `true`

```
        result_handler_->Begin();
        begin_ = true;
    }
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `typename`

```
namespace infinity {
export template <typename Compare, MetricType metric, KnnDistanceAlgoType algo>
class KnnDiskAnn {
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `UnrecoverableError`

```
        if (idx >= this->query_count_) {
            UnrecoverableError("Query index exceeds the limit");
        }
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `u32`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `u64`

```
public:
    explicit KnnDiskAnn(const DistType *queries, u64 query_count, u32 top_k, u32 dimension, EmbeddingDataType elem_data_type)
        : KnnDis...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `unique_ptr`

```
private:
    std::unique_ptr<RowID[]> id_array_{};
    std::unique_ptr<DistType[]> distance_array_{};
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `unused`

```

    size_t query_count_{}; // maybe unused
    size_t top_k_{};       // maybe unused
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `using`

```
class KnnDiskAnn {
    using DistType = typename Compare::DistanceType;
    using ResultHandler = ReservoirResultHandler<Compare>;
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `void`

```

    void CreateIndex() {
        // TODO
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_diskann_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_diskann_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
