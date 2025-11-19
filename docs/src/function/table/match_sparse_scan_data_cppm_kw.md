# Keywords Index: match_sparse_scan_data.cppm

**Source:** `src/function/table/match_sparse_scan_data.cppm`
**Total Keywords:** 147

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `bool`

```
    using IndexT = IndexType;
    using DataT = bool; // not used

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `break`

```
                dist_func_ = SparseIPDistance<DataType, IndexType, ResultType>;
                break;
            }
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `Calculate`

```

    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `case`

```
        switch (metric_type) {
            case SparseMetricType::kInnerProduct: {
                dist_func_ = SparseIPDistance<DataType, IndexType, ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `class`

```

export class SparseDistanceBase {
public:
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `const`

```

    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `current_block_ids_idx_`

```

    u32 current_block_ids_idx_ = 0;
    u32 current_segment_ids_idx_ = 0;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `current_segment_ids_idx_`

```
    u32 current_block_ids_idx_ = 0;
    u32 current_segment_ids_idx_ = 0;
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## D

### `DataBlock`

```
                                const std::shared_ptr<std::vector<SegmentID>> &segment_ids)
        : global_block_ids_(global_block_ids), segment_ids...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `DataT`

```

export template <typename DataType, typename IndexType, typename ResultType = DataType>
class SparseDistance : public SparseDistanceBase {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `DataType`

```

export template <typename DataType, typename IndexType, typename ResultType = DataType>
class SparseDistance : public SparseDistanceBase {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `DistFunc`

```
public:
    using DistFunc =
        ResultType (*)(const DataType *data, const IndexType *index, size_t nnz, const DataType *data2, const IndexType *...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `data`

```

export module infinity_core:match_sparse_scan_function_data;

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `data2`

```

    ResultType Calculate(const DataType *data, const IndexType *index, size_t nnz, const DataType *data2, const IndexType *index2, size_t nnz2) {
   ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `data_`

```
import :merge_knn;
import :data_block;
import :match_sparse_expression;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `data_block`

```
import :merge_knn;
import :data_block;
import :match_sparse_expression;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `default`

```
    // other
    virtual ~SparseDistanceBase() = default;
};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `dist_func_`

```
            case SparseMetricType::kInnerProduct: {
                dist_func_ = SparseIPDistance<DataType, IndexType, ResultType>;
                br...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `evaluated_`

```

    bool evaluated_ = false;
    std::shared_ptr<DataBlock> query_data_{};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `export`

```

export module infinity_core:match_sparse_scan_function_data;

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## F

### `false`

```

    bool evaluated_ = false;
    std::shared_ptr<DataBlock> query_data_{};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `fmt`

```
            default: {
                UnrecoverableError(fmt::format("SparseMetricType: {} is not supported.", (i8)metric_type));
            }
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `format`

```
            default: {
                UnrecoverableError(fmt::format("SparseMetricType: {} is not supported.", (i8)metric_type));
            }
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## G

### `GlobalBlockID`

```

    MatchSparseScanFunctionData(const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids,
                                const std::share...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `global_block_id`

```
import :table_function_data;
import :global_block_id;
import :merge_knn;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `global_block_ids`

```

    MatchSparseScanFunctionData(const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids,
                                const std::share...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `global_block_ids_`

```
                                const std::shared_ptr<std::vector<SegmentID>> &segment_ids)
        : global_block_ids_(global_block_ids), segment_ids...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `IndexT`

```

export template <typename DataType, typename IndexType, typename ResultType = DataType>
class SparseDistance : public SparseDistanceBase {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `IndexType`

```

export template <typename DataType, typename IndexType, typename ResultType = DataType>
class SparseDistance : public SparseDistanceBase {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `import`

```

import :table_function_data;
import :global_block_id;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `index`

```

    ResultType Calculate(const DataType *data, const IndexType *index, size_t nnz, const DataType *data2, const IndexType *index2, size_t nnz2) {
   ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `index1`

```

    ResultType Calculate(const IndexType *index1, size_t nnz1, const IndexType *index2, size_t nnz2) {
        return dist_func_(index1, nnz1, index2...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `index2`

```

    ResultType Calculate(const DataType *data, const IndexType *index, size_t nnz, const DataType *data2, const IndexType *index2, size_t nnz2) {
   ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `indices_`

```
    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec1...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `infinity`

```

export module infinity_core:match_sparse_scan_function_data;

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:match_sparse_scan_function_data;

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `infinity_exception`

```
import :match_sparse_expression;
import :infinity_exception;
import :knn_result_handler;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `knn_result_handler`

```
import :infinity_exception;
import :knn_result_handler;
import :sparse_vector_distance;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## M

### `Make`

```
                                const std::shared_ptr<std::vector<SegmentID>> &segment_ids)
        : global_block_ids_(global_block_ids), segment_ids...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `MatchSparseScanFunctionData`

```

export class MatchSparseScanFunctionData : public TableFunctionData {
public:
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `MergeKnnBase`

```
    u32 current_segment_ids_idx_ = 0;
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    std::unique_ptr<SparseDistanceBase> sparse_distance_{};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `MergeSparseFunctionData`

```

export class MergeSparseFunctionData : public TableFunctionData {
public:
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `match_sparse_expr`

```
import :data_block;
import :match_sparse_expression;
import :infinity_exception;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `match_sparse_expression`

```
import :data_block;
import :match_sparse_expression;
import :infinity_exception;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `match_sparse_scan_function_data`

```

export module infinity_core:match_sparse_scan_function_data;

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `merge_knn`

```
import :global_block_id;
import :merge_knn;
import :data_block;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `merge_knn_base_`

```
    u32 current_segment_ids_idx_ = 0;
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    std::unique_ptr<SparseDistanceBase> sparse_distance_{};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `metric_type`

```

    SparseDistance(SparseMetricType metric_type) {
        switch (metric_type) {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `module`

```

export module infinity_core:match_sparse_scan_function_data;

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `nnz`

```
    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec1...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `nnz1`

```

    ResultType Calculate(const IndexType *index1, size_t nnz1, const IndexType *index2, size_t nnz2) {
        return dist_func_(index1, nnz1, index2...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `nnz2`

```

    ResultType Calculate(const DataType *data, const IndexType *index, size_t nnz, const DataType *data2, const IndexType *index2, size_t nnz2) {
   ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `nnz_`

```
    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec1...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `other`

```
public:
    // other
    virtual ~SparseDistanceBase() = default;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `public`

```
export class SparseDistanceBase {
public:
    // other
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## Q

### `query_data_`

```
                                const std::shared_ptr<std::vector<SegmentID>> &segment_ids)
        : global_block_ids_(global_block_ids), segment_ids...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## R

### `ResultType`

```

export template <typename DataType, typename IndexType, typename ResultType = DataType>
class SparseDistance : public SparseDistanceBase {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `raw1`

```
public:
    using DistFunc = ResultType (*)(const IndexType *raw1, size_t nnz1, const IndexType *raw2, size_t nnz2);

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `raw2`

```
public:
    using DistFunc = ResultType (*)(const IndexType *raw1, size_t nnz1, const IndexType *raw2, size_t nnz2);

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `return`

```
    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec1...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `SegmentID`

```
    MatchSparseScanFunctionData(const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids,
                                const std::shared...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `SparseBitDistance`

```
export template <typename IndexType, typename ResultType = IndexType>
class SparseBitDistance : public SparseDistanceBase {
public:
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `SparseBitIPDistance`

```
            case SparseMetricType::kInnerProduct: {
                dist_func_ = SparseBitIPDistance<IndexType, ResultType>;
                break;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `SparseDistance`

```

export class SparseDistanceBase {
public:
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `SparseDistanceBase`

```

export class SparseDistanceBase {
public:
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `SparseIPDistance`

```
            case SparseMetricType::kInnerProduct: {
                dist_func_ = SparseIPDistance<DataType, IndexType, ResultType>;
                br...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `SparseMetricType`

```

    SparseDistance(SparseMetricType metric_type) {
        switch (metric_type) {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `SparseVecRef`

```

    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `segment_ids`

```
    MatchSparseScanFunctionData(const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids,
                                const std::shared...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `segment_ids_`

```
                                const std::shared_ptr<std::vector<SegmentID>> &segment_ids)
        : global_block_ids_(global_block_ids), segment_ids...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `shared_ptr`

```

    MatchSparseScanFunctionData(const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids,
                                const std::share...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `size_t`

```

    ResultType Calculate(const DataType *data, const IndexType *index, size_t nnz, const DataType *data2, const IndexType *index2, size_t nnz2) {
   ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `sparse_distance_`

```
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    std::unique_ptr<SparseDistanceBase> sparse_distance_{};
};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `sparse_util`

```
import :sparse_vector_distance;
import :sparse_util;

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `sparse_vector_distance`

```
import :knn_result_handler;
import :sparse_vector_distance;
import :sparse_util;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `std`

```

    MatchSparseScanFunctionData(const std::shared_ptr<std::vector<GlobalBlockID>> &global_block_ids,
                                const std::share...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `supported`

```
            default: {
                UnrecoverableError(fmt::format("SparseMetricType: {} is not supported.", (i8)metric_type));
            }
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `switch`

```
    SparseDistance(SparseMetricType metric_type) {
        switch (metric_type) {
            case SparseMetricType::kInnerProduct: {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## T

### `TableFunctionData`

```

export class MatchSparseScanFunctionData : public TableFunctionData {
public:
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `table_function_data`

```

import :table_function_data;
import :global_block_id;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `template`

```

export template <typename DataType, typename IndexType, typename ResultType = DataType>
class SparseDistance : public SparseDistanceBase {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `typename`

```

export template <typename DataType, typename IndexType, typename ResultType = DataType>
class SparseDistance : public SparseDistanceBase {
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `UnrecoverableError`

```
            default: {
                UnrecoverableError(fmt::format("SparseMetricType: {} is not supported.", (i8)metric_type));
            }
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `u32`

```

    u32 current_block_ids_idx_ = 0;
    u32 current_segment_ids_idx_ = 0;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `unique_ptr`

```
    u32 current_segment_ids_idx_ = 0;
    std::unique_ptr<MergeKnnBase> merge_knn_base_{};
    std::unique_ptr<SparseDistanceBase> sparse_distance_{};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `used`

```
    using IndexT = IndexType;
    using DataT = bool; // not used

```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `using`

```
public:
    using IndexT = IndexType;
    using DataT = DataType;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `vec1`

```

    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `vec2`

```

    ResultType Calculate(const SparseVecRef<DataType, IndexType> &vec1, const SparseVecRef<DataType, IndexType> &vec2) {
        return Calculate(vec...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `vector`

```
import :knn_result_handler;
import :sparse_vector_distance;
import :sparse_util;
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `virtual`

```
    // other
    virtual ~SparseDistanceBase() = default;
};
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](match_sparse_scan_data_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
