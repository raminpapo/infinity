# Keywords Index: knn_scan_data.cppm

**Source:** `src/function/table/knn_scan_data.cppm`
**Total Keywords:** 181

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `atomic_uint64_t`

```

    std::atomic_uint64_t current_block_idx_{0};
    std::atomic_uint64_t current_index_idx_{0};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `BaseTableRef`

```
public:
    KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                      std::unique_ptr<std::vector<BlockMeta *>> block_metas,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `Bitmask`

```

    std::vector<DistType> Calculate(const QueryDataType *datas, size_t data_count, const QueryDataType *query, size_t dim, Bitmask &bitmask) const {
...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `BlockMeta`

```

class BlockMeta;
class TableIndexMeta;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `base_expression`

```
import :column_vector;
import :base_expression;
import :expression_state;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `base_table_ref`

```
import :expression_state;
import :base_table_ref;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `bitmask`

```

    std::vector<DistType> Calculate(const QueryDataType *datas, size_t data_count, const QueryDataType *query, size_t dim, Bitmask &bitmask) const {
...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `block_metas`

```
    KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                      std::unique_ptr<std::vector<BlockMeta *>> block_metas,
          ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `block_metas_`

```

    std::unique_ptr<std::vector<BlockMeta *>> block_metas_{};
    std::shared_ptr<TableIndexMeta> table_index_meta_{};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `bool`

```
public:
    KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `bool_column_`

```
    std::unique_ptr<DataBlock> db_for_filter_{};
    std::shared_ptr<ColumnVector> bool_column_{};
};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `Calculate`

```

    std::vector<DistType> Calculate(const QueryDataType *datas, size_t data_count, const QueryDataType *query, size_t dim) const {
        std::vecto...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `ColumnVector`

```
    std::unique_ptr<DataBlock> db_for_filter_{};
    std::shared_ptr<ColumnVector> bool_column_{};
};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `class`

```

class BlockMeta;
class TableIndexMeta;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :base_expression;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `const`

```
public:
    const std::shared_ptr<BaseTableRef> table_ref_{};

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `could`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `current_block_idx_`

```

    std::atomic_uint64_t current_block_idx_{0};
    std::atomic_uint64_t current_index_idx_{0};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `current_index_idx_`

```
    std::atomic_uint64_t current_block_idx_{0};
    std::atomic_uint64_t current_index_idx_{0};
};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `current_parallel_idx`

```
public:
    KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## D

### `DataBlock`

```
    std::shared_ptr<ExpressionState> filter_state_{};
    std::unique_ptr<DataBlock> db_for_filter_{};
    std::shared_ptr<ColumnVector> bool_column_{...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `DistFunc`

```
public:
    using DistFunc = DistType (*)(const QueryDataType *, const QueryDataType *, size_t);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `DistType`

```

export template <typename QueryDataType, typename DistType>
class KnnDistance1 : public KnnDistanceBase1 {
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `data_block`

```
import :roaring_bitmap;
import :data_block;
import :column_vector;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `data_count`

```

    std::vector<DistType> Calculate(const QueryDataType *datas, size_t data_count, const QueryDataType *query, size_t dim) const {
        std::vecto...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `datas`

```

    std::vector<DistType> Calculate(const QueryDataType *datas, size_t data_count, const QueryDataType *query, size_t dim) const {
        std::vecto...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `db_for_filter_`

```
    std::shared_ptr<ExpressionState> filter_state_{};
    std::unique_ptr<DataBlock> db_for_filter_{};
    std::shared_ptr<ColumnVector> bool_column_{...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `default`

```
    explicit KnnDistanceBase1(const KnnDistanceType dist_type) : dist_type_(dist_type) {}
    virtual ~KnnDistanceBase1() = default;
};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `dim`

```
                      i64 topk,
                      i64 query_dimension,
                      i64 query_embedding_count,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `dist_func_`

```
        for (size_t i = 0; i < data_count; ++i) {
            res[i] = dist_func_(query, datas + i * dim, dim);
        }
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `dist_type`

```

    const KnnDistanceType dist_type_{};
    explicit KnnDistanceBase1(const KnnDistanceType dist_type) : dist_type_(dist_type) {}
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `dist_type_`

```

    const KnnDistanceType dist_type_{};
    explicit KnnDistanceBase1(const KnnDistanceType dist_type) : dist_type_(dist_type) {}
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `distance_type`

```
                      EmbeddingDataType elem_type,
                      KnnDistanceType knn_distance_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## E

### `EmbeddingDataType`

```
                      void *query_embedding,
                      EmbeddingDataType elem_type,
                      KnnDistanceType knn_distance_typ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `ExpressionState`

```

    std::shared_ptr<ExpressionState> filter_state_{};
    std::unique_ptr<DataBlock> db_for_filter_{};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `elem_type`

```
                      void *query_embedding,
                      EmbeddingDataType elem_type,
                      KnnDistanceType knn_distance_typ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `embedding_type`

```
public:
    static std::unique_ptr<KnnDistanceBase1> Make(EmbeddingDataType embedding_type, KnnDistanceType distance_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `execute_block_scan_job`

```
public:
    KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `execute_block_scan_job_`

```
    const u32 task_id_;
    bool execute_block_scan_job_ = false;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `explicit`

```
    const KnnDistanceType dist_type_{};
    explicit KnnDistanceBase1(const KnnDistanceType dist_type) : dist_type_(dist_type) {}
    virtual ~KnnDist...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `export`

```

export module infinity_core:knn_scan_data;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `expression_state`

```
import :base_expression;
import :expression_state;
import :base_table_ref;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## F

### `For`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `f32`

```
template <>
void KnnDistance1<f32, f32>::InitKnnDistance1(KnnDistanceType dist_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `false`

```
    const u32 task_id_;
    bool execute_block_scan_job_ = false;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `filter_state_`

```

    std::shared_ptr<ExpressionState> filter_state_{};
    std::unique_ptr<DataBlock> db_for_filter_{};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `final`

```

export class KnnScanFunctionData final : public TableFunctionData {
public:
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## G

### `global_block_id`

```
import :table_function_data;
import :global_block_id;
import :merge_knn;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## H

### `HNSW`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `InitKnnDistance1`

```
public:
    explicit KnnDistance1(const KnnDistanceType dist_type) : KnnDistanceBase1(dist_type) { InitKnnDistance1(dist_type); }

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `InitParameter`

```
                      std::unique_ptr<std::vector<std::shared_ptr<SegmentIndexMeta>>> segment_index_metas,
                      std::vector<InitParam...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `IsTrue`

```
        for (size_t i = 0; i < data_count; ++i) {
            if (bitmask.IsTrue(i)) {
                res[i] = dist_func_(query, datas + i * dim, dim...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `i32`

```
template <>
void KnnDistance1<u8, i32>::InitKnnDistance1(KnnDistanceType dist_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `i64`

```
                      std::vector<InitParameter> opt_params,
                      i64 topk,
                      i64 query_dimension,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `import`

```

import :table_function_data;
import :global_block_id;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:knn_scan_data;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:knn_scan_data;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `internal_types`

```
import statement_common;
import internal_types;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `KnnDistance1`

```
export template <typename QueryDataType, typename DistType>
class KnnDistance1 : public KnnDistanceBase1 {
public:
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `KnnDistanceBase1`

```

export class KnnDistanceBase1 {
public:
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `KnnDistanceType`

```
                      EmbeddingDataType elem_type,
                      KnnDistanceType knn_distance_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `KnnScanFunctionData`

```

export class KnnScanFunctionData final : public TableFunctionData {
public:
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `KnnScanSharedData`

```

export class KnnScanSharedData {
public:
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `knn_distance_`

```
                      EmbeddingDataType elem_type,
                      KnnDistanceType knn_distance_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `knn_distance_type`

```
                      EmbeddingDataType elem_type,
                      KnnDistanceType knn_distance_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `knn_distance_type_`

```
    const EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
    const KnnDistanceType knn_distance_type_{KnnDistanceType::kInvalid}...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `knn_expr`

```

import knn_expr;
import statement_common;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `knn_scan_data`

```

export module infinity_core:knn_scan_data;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `knn_scan_shared_data_`

```
public:
    KnnScanSharedData *knn_scan_shared_data_;
    const u32 task_id_;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `larger`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## M

### `Make`

```
public:
    static std::unique_ptr<KnnDistanceBase1> Make(EmbeddingDataType embedding_type, KnnDistanceType distance_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `MergeKnnBase`

```

    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `maxsim`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `merge_heap`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `merge_knn`

```
import :global_block_id;
import :merge_knn;
import :roaring_bitmap;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `merge_knn_base_`

```

    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `merge_knn_base_hnsw_`

```
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    std::unique_ptr<MergeKnnBase> merge_knn_base_hnsw_{};...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `module`

```

export module infinity_core:knn_scan_data;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `multivector`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `opt_params`

```
                      std::unique_ptr<std::vector<std::shared_ptr<SegmentIndexMeta>>> segment_index_metas,
                      std::vector<InitParam...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `opt_params_`

```

    const std::vector<InitParameter> opt_params_{};
    i64 topk_{};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `public`

```
export class KnnScanSharedData {
public:
    KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## Q

### `QueryDataType`

```

export template <typename QueryDataType, typename DistType>
class KnnDistance1 : public KnnDistanceBase1 {
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query`

```
                      i64 topk,
                      i64 query_dimension,
                      i64 query_embedding_count,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query_count`

```
    const i64 query_dimension_;
    const u64 query_count_;
    void *const query_embedding_;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query_count_`

```
    const i64 query_dimension_;
    const u64 query_count_;
    void *const query_embedding_;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query_dimension`

```
                      i64 topk,
                      i64 query_dimension,
                      i64 query_embedding_count,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query_dimension_`

```
    i64 topk_{};
    const i64 query_dimension_;
    const u64 query_count_;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query_elem_type_`

```
    void *const query_embedding_;
    const EmbeddingDataType query_elem_type_{EmbeddingDataType::kElemInvalid};
    const KnnDistanceType knn_distanc...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query_embedding`

```
                      i64 query_dimension,
                      i64 query_embedding_count,
                      void *query_embedding,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query_embedding_`

```
                      i64 query_dimension,
                      i64 query_embedding_count,
                      void *query_embedding,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `query_embedding_count`

```
                      i64 query_dimension,
                      i64 query_embedding_count,
                      void *query_embedding,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `return`

```
        }
        return res;
    }
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `roaring_bitmap`

```
import :merge_knn;
import :roaring_bitmap;
import :data_block;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `SegmentIndexMeta`

```
class TableIndexMeta;
class SegmentIndexMeta;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `scan`

```

export module infinity_core:knn_scan_data;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `segment_index_metas`

```
                      std::shared_ptr<TableIndexMeta> table_index_meta,
                      std::unique_ptr<std::vector<std::shared_ptr<SegmentIndex...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `segment_index_metas_`

```
    std::shared_ptr<TableIndexMeta> table_index_meta_{};
    std::unique_ptr<std::vector<std::shared_ptr<SegmentIndexMeta>>> segment_index_metas_{};

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `shared_data`

```
public:
    KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `shared_ptr`

```
public:
    KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                      std::unique_ptr<std::vector<BlockMeta *>> block_metas,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `size_t`

```

    std::vector<DistType> Calculate(const QueryDataType *datas, size_t data_count, const QueryDataType *query, size_t dim) const {
        std::vecto...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `statement_common`

```
import knn_expr;
import statement_common;
import internal_types;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `static`

```
public:
    static std::unique_ptr<KnnDistanceBase1> Make(EmbeddingDataType embedding_type, KnnDistanceType distance_type);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `std`

```
public:
    KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                      std::unique_ptr<std::vector<BlockMeta *>> block_metas,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## T

### `TableFunctionData`

```

export class KnnScanFunctionData final : public TableFunctionData {
public:
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `TableIndexMeta`

```
class BlockMeta;
class TableIndexMeta;
class SegmentIndexMeta;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `table_function_data`

```

import :table_function_data;
import :global_block_id;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `table_index_meta`

```
                      std::unique_ptr<std::vector<BlockMeta *>> block_metas,
                      std::shared_ptr<TableIndexMeta> table_index_meta,
 ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `table_index_meta_`

```
    std::unique_ptr<std::vector<BlockMeta *>> block_metas_{};
    std::shared_ptr<TableIndexMeta> table_index_meta_{};
    std::unique_ptr<std::vector...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `table_ref`

```
import :expression_state;
import :base_table_ref;

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `table_ref_`

```
public:
    const std::shared_ptr<BaseTableRef> table_ref_{};

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `task_id_`

```
    KnnScanSharedData *knn_scan_shared_data_;
    const u32 task_id_;
    bool execute_block_scan_job_ = false;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `template`

```

export template <typename QueryDataType, typename DistType>
class KnnDistance1 : public KnnDistanceBase1 {
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `than`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    // merge_heap for HNSW scan. For multivector maxsim, query_count could be larger than 1.
    ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `topk`

```
                      std::vector<InitParameter> opt_params,
                      i64 topk,
                      i64 query_dimension,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `topk_`

```
    const std::vector<InitParameter> opt_params_{};
    i64 topk_{};
    const i64 query_dimension_;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `typename`

```

export template <typename QueryDataType, typename DistType>
class KnnDistance1 : public KnnDistanceBase1 {
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `u32`

```
public:
    KnnScanFunctionData(KnnScanSharedData *shared_data, u32 current_parallel_idx, bool execute_block_scan_job);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `u64`

```
    const i64 query_dimension_;
    const u64 query_count_;
    void *const query_embedding_;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `unique_ptr`

```
    KnnScanSharedData(std::shared_ptr<BaseTableRef> table_ref,
                      std::unique_ptr<std::vector<BlockMeta *>> block_metas,
          ...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `using`

```
public:
    using DistFunc = DistType (*)(const QueryDataType *, const QueryDataType *, size_t);

```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :base_expression;
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `virtual`

```
    explicit KnnDistanceBase1(const KnnDistanceType dist_type) : dist_type_(dist_type) {}
    virtual ~KnnDistanceBase1() = default;
};
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `void`

```
                      i64 query_embedding_count,
                      void *query_embedding,
                      EmbeddingDataType elem_type,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_scan_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
