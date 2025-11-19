# Keywords Index: knn_flat_l2_blas_reservoir.cppm

**Source:** `src/storage/knn_index/knn_flat/knn_flat_l2_blas_reservoir.cppm`
**Total Keywords:** 179

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `AddResults`

```
                }
                result_handler_->AddResults(i0, i1, j0, j1, ip_block_.get(), segment_id, segment_offset_start);
            }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `actual`

```
                    j1 = base_count;
                /* compute the actual dot products */
                {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `Begin`

```

    void Begin() final {
        if (begin_ || this->query_count_ == 0) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `Bitmask`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id, Bitmask &bitmask) final {
        if (bitmask.IsAllTrue()) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `base`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) final {
        if (!begin_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `base_count`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) final {
        if (!begin_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `begin`

```
    void Begin() final {
        if (begin_ || this->query_count_ == 0) {
            return;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `begin_`

```
    void Begin() final {
        if (begin_ || this->query_count_ == 0) {
            return;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `bitmask`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id, Bitmask &bitmask) final {
        if (bitmask.IsAllTrue()) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `block`

```

        // block sizes
        const size_t bs_x = DISTANCE_COMPUTE_BLAS_QUERY_BS;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `block_id`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) final {
        if (!begin_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `bool`

```
    const DistType *queries_{};
    bool begin_{false};

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `bs_x`

```
        // block sizes
        const size_t bs_x = DISTANCE_COMPUTE_BLAS_QUERY_BS;
        const size_t bs_y = DISTANCE_COMPUTE_BLAS_DATABASE_BS;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `bs_y`

```
        const size_t bs_x = DISTANCE_COMPUTE_BLAS_QUERY_BS;
        const size_t bs_y = DISTANCE_COMPUTE_BLAS_DATABASE_BS;
        // const size_t bs_...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `CompareMax`

```

    using ResultHandler = ReservoirResultHandler<CompareMax<DistType, RowID>>;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `can`

```

                        // negative values can occur for identical vectors
                        // due to roundoff errors
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `class`

```
export template <typename DistType>
class KnnFlatL2BlasReservoir final : public KnnDistance<DistType> {

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `compute`

```
                    j1 = base_count;
                /* compute the actual dot products */
                {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `const`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
        const size_t bs_y = DISTANCE_COMPUTE_BLAS_DATABASE_BS;
        u32 segment_offset_start = block_id * DEFAULT_BLOCK_CAPACITY;
        for (size...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `DISTANCE_COMPUTE_BLAS_DATABASE_BS`

```
        const size_t bs_x = DISTANCE_COMPUTE_BLAS_QUERY_BS;
        const size_t bs_y = DISTANCE_COMPUTE_BLAS_DATABASE_BS;
        // const size_t bs_...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `DISTANCE_COMPUTE_BLAS_QUERY_BS`

```
        // block sizes
        const size_t bs_x = DISTANCE_COMPUTE_BLAS_QUERY_BS;
        const size_t bs_y = DISTANCE_COMPUTE_BLAS_DATABASE_BS;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `DistType`

```

export template <typename DistType>
class KnnFlatL2BlasReservoir final : public KnnDistance<DistType> {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;
import :vector_distance;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `deprecated_knn_distance`

```
import :knn_result_handler;
import :deprecated_knn_distance;
import :mlas_matrix_multiply;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `deprecated_knn_flat_l2_blas_reservoir`

```

export module infinity_core:deprecated_knn_flat_l2_blas_reservoir;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `dimension`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `dimension_`

```

        L2NormsSquares(x_norms_.get(), queries_, this->dimension_, this->query_count_);

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `distance_array_`

```
        id_array_ = std::make_unique_for_overwrite<RowID[]>(topk * query_count);
        distance_array_ = std::make_unique_for_overwrite<DistType[]>(...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `dot`

```
                    j1 = base_count;
                /* compute the actual dot products */
                {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `due`

```
                        // negative values can occur for identical vectors
                        // due to roundoff errors
                        i...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## E

### `EmbeddingDataType`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `End`

```

    void End() final {
        if (!begin_)
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `elem_data_type`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `else`

```
                            *ip_line = dis;
                        } else {
                            *ip_line = std::numeric_limits<DistType>::max...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `errors`

```
                        // negative values can occur for identical vectors
                        // due to roundoff errors
                        i...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `exceeds`

```
        if (idx >= this->query_count_) {
            UnrecoverableError("Query index exceeds the limit");
        }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `explicit`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `export`

```

export module infinity_core:deprecated_knn_flat_l2_blas_reservoir;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## F

### `f32`

```

template class KnnFlatL2BlasReservoir<f32>;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `false`

```

        begin_ = false;
    }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `final`

```
export template <typename DistType>
class KnnFlatL2BlasReservoir final : public KnnDistance<DistType> {

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## G

### `GetDistanceByIdx`

```

    [[nodiscard]] inline DistType *GetDistanceByIdx(u64 idx) const final {
        if (idx >= this->query_count_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `GetDistances`

```

    [[nodiscard]] inline DistType *GetDistances() const final { return distance_array_.get(); }

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `GetIDByIdx`

```

    [[nodiscard]] inline RowID *GetIDByIdx(u64 idx) const final {
        if (idx >= this->query_count_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `GetIDs`

```

    [[nodiscard]] inline RowID *GetIDs() const final { return id_array_.get(); }

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `get`

```

        result_handler_ = std::make_unique<ResultHandler>(query_count, topk, distance_array_.get(), id_array_.get());
    }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `IsAllTrue`

```
    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id, Bitmask &bitmask) final {
        if (bitmask.IsAllTrue()) {
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `IsTrue`

```
                    for (size_t j = j0; j < j1; j++) {
                        if (bitmask.IsTrue(segment_offset_start + j)) {
                       ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `i64`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `id_array_`

```
        : KnnDistance<DistType>(KnnDistanceAlgoType::kKnnFlatL2BlasReservoir, elem_data_type, query_count, dimension, topk), queries_(queries) {
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `identical`

```

                        // negative values can occur for identical vectors
                        // due to roundoff errors
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `idx`

```

    [[nodiscard]] inline DistType *GetDistanceByIdx(u64 idx) const final {
        if (idx >= this->query_count_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `import`

```

import :knn_result_handler;
import :deprecated_knn_distance;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `index`

```
        if (idx >= this->query_count_) {
            UnrecoverableError("Query index exceeds the limit");
        }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `infinity`

```

export module infinity_core:deprecated_knn_flat_l2_blas_reservoir;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:deprecated_knn_flat_l2_blas_reservoir;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `inline`

```

    [[nodiscard]] inline DistType *GetDistances() const final { return distance_array_.get(); }

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `int`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `ip_block_`

```

        ip_block_ = std::make_unique_for_overwrite<DistType[]>(bs_x * bs_y);
        x_norms_ = std::make_unique_for_overwrite<DistType[]>(this->quer...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `ip_line`

```
                for (size_t i = i0; i < i1; i++) {
                    DistType *ip_line = ip_block_.get() + (i - i0) * (j1 - j0);

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `isn`

```
        if (!begin_) {
            UnrecoverableError("KnnFlatL2BlasReservoir isn't begin");
        }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `KnnDistance`

```
export template <typename DistType>
class KnnFlatL2BlasReservoir final : public KnnDistance<DistType> {

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `KnnDistanceAlgoType`

```
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
        : Knn...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `KnnFlatL2BlasReservoir`

```
export template <typename DistType>
class KnnFlatL2BlasReservoir final : public KnnDistance<DistType> {

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `knn_expr`

```

import knn_expr;
import internal_types;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `knn_result_handler`

```

import :knn_result_handler;
import :deprecated_knn_distance;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## L

### `L2NormsSquares`

```

        L2NormsSquares(x_norms_.get(), queries_, this->dimension_, this->query_count_);

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `logger`

```
import :roaring_bitmap;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## M

### `make_unique`

```
        : KnnDistance<DistType>(KnnDistanceAlgoType::kKnnFlatL2BlasReservoir, elem_data_type, query_count, dimension, topk), queries_(queries) {
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `make_unique_for_overwrite`

```
        : KnnDistance<DistType>(KnnDistanceAlgoType::kKnnFlatL2BlasReservoir, elem_data_type, query_count, dimension, topk), queries_(queries) {
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `max`

```
                        } else {
                            *ip_line = std::numeric_limits<DistType>::max();
                        }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `mlas_matrix_multiply`

```
import :deprecated_knn_distance;
import :mlas_matrix_multiply;
import :roaring_bitmap;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `module`

```

export module infinity_core:deprecated_knn_flat_l2_blas_reservoir;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `negative`

```

                        // negative values can occur for identical vectors
                        // due to roundoff errors
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline DistType *GetDistances() const final { return distance_array_.get(); }

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `numeric_limits`

```
                        } else {
                            *ip_line = std::numeric_limits<DistType>::max();
                        }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `nxi`

```
                {
                    int nyi = j1 - j0, nxi = i1 - i0, di = this->dimension_;
                    matrixA_multiply_transpose_matrixB_...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `nyi`

```
                {
                    int nyi = j1 - j0, nxi = i1 - i0, di = this->dimension_;
                    matrixA_multiply_transpose_matrixB_...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `occur`

```

                        // negative values can occur for identical vectors
                        // due to roundoff errors
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `private`

```

private:
    std::unique_ptr<RowID[]> id_array_{};
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `products`

```
                    j1 = base_count;
                /* compute the actual dot products */
                {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `public`

```
export template <typename DistType>
class KnnFlatL2BlasReservoir final : public KnnDistance<DistType> {

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## Q

### `Query`

```
        if (idx >= this->query_count_) {
            UnrecoverableError("Query index exceeds the limit");
        }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `queries`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `queries_`

```
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
        : Knn...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `query_count`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `query_count_`

```
    void Begin() final {
        if (begin_ || this->query_count_ == 0) {
            return;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## R

### `ReservoirResultHandler`

```

    using ResultHandler = ReservoirResultHandler<CompareMax<DistType, RowID>>;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `ResultHandler`

```

    using ResultHandler = ReservoirResultHandler<CompareMax<DistType, RowID>>;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `RowID`

```

    using ResultHandler = ReservoirResultHandler<CompareMax<DistType, RowID>>;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `result_handler_`

```

        result_handler_ = std::make_unique<ResultHandler>(query_count, topk, distance_array_.get(), id_array_.get());
    }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `return`

```
        if (begin_ || this->query_count_ == 0) {
            return;
        }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `roaring_bitmap`

```
import :mlas_matrix_multiply;
import :roaring_bitmap;
import :logger;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `roundoff`

```
                        // negative values can occur for identical vectors
                        // due to roundoff errors
                        i...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## S

### `Search`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) final {
        if (!begin_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `segment_id`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) final {
        if (!begin_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `segment_offset_start`

```
        const size_t bs_y = DISTANCE_COMPUTE_BLAS_DATABASE_BS;
        u32 segment_offset_start = block_id * DEFAULT_BLOCK_CAPACITY;
        for (size...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `size_t`

```
        // block sizes
        const size_t bs_x = DISTANCE_COMPUTE_BLAS_QUERY_BS;
        const size_t bs_y = DISTANCE_COMPUTE_BLAS_DATABASE_BS;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `sizes`

```

        // block sizes
        const size_t bs_x = DISTANCE_COMPUTE_BLAS_QUERY_BS;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `std`

```
        : KnnDistance<DistType>(KnnDistanceAlgoType::kKnnFlatL2BlasReservoir, elem_data_type, query_count, dimension, topk), queries_(queries) {
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## T

### `template`

```

export template <typename DistType>
class KnnFlatL2BlasReservoir final : public KnnDistance<DistType> {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `top_k_`

```
        }
        return distance_array_.get() + idx * this->top_k_;
    }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `topk`

```
public:
    explicit KnnFlatL2BlasReservoir(const DistType *queries, i64 query_count, i64 topk, i64 dimension, EmbeddingDataType elem_data_type)
     ...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `total_base_count_`

```

        this->total_base_count_ += base_count;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `true`

```
        result_handler_->Begin();
        begin_ = true;
    }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `typename`

```

export template <typename DistType>
class KnnFlatL2BlasReservoir final : public KnnDistance<DistType> {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `UnrecoverableError`

```
        if (!begin_) {
            UnrecoverableError("KnnFlatL2BlasReservoir isn't begin");
        }
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `u16`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) final {
        if (!begin_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `u32`

```

    void Search(const DistType *base, u16 base_count, u32 segment_id, u16 block_id) final {
        if (!begin_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `u64`

```

    [[nodiscard]] inline DistType *GetDistanceByIdx(u64 idx) const final {
        if (idx >= this->query_count_) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `unique_ptr`

```
private:
    std::unique_ptr<RowID[]> id_array_{};
    std::unique_ptr<DistType[]> distance_array_{};
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `using`

```

    using ResultHandler = ReservoirResultHandler<CompareMax<DistType, RowID>>;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `values`

```
import :infinity_exception;
import :default_values;
import :vector_distance;
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `vector_distance`

```
import :default_values;
import :vector_distance;

```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `vectors`

```

                        // negative values can occur for identical vectors
                        // due to roundoff errors
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `void`

```

    void Begin() final {
        if (begin_ || this->query_count_ == 0) {
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## X

### `x_norms_`

```
        ip_block_ = std::make_unique_for_overwrite<DistType[]>(bs_x * bs_y);
        x_norms_ = std::make_unique_for_overwrite<DistType[]>(this->query...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `y_norms_`

```

        y_norms_ = std::make_unique_for_overwrite<DistType[]>(base_count);
        L2NormsSquares(y_norms_.get(), base, this->dimension_, base_count)...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_blas_reservoir_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
