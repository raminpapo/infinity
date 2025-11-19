# Keywords Index: sparse_test_util.cppm

**Source:** `src/storage/knn_index/sparse/sparse_test_util.cppm`
**Total Keywords:** 190

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `abs`

```
            }
            if (std::abs(gt_scores[i] - scores[i]) > error_bound || gt_indices[i] != static_cast<i32>(indices[i])) {
                ret...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `auto`

```
        u32 nnz = nrow * ncol * sparsity;
        auto data = std::make_unique<DataType[]>(nnz);
        auto indices = std::make_unique<IdxType[]>(nn...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `BruteForceKnn`

```
                SparseVecRef query = iter.val();
                auto [indices, scores] = SparseTestUtil<DataType, IdxType>::BruteForceKnn(mat, query,...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `begin`

```
                u32 query_id = iter.row_id();
                std::copy(indices.begin(), indices.end(), gt_indices.get() + query_id * topk);
         ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `between`

```
            indptr[nrow] = nnz;
            // get nrow - 1 random number between 0 and nnz
            for (u32 i = 1; i < nrow; ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `bool`

```
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `break`

```
            if (gt_scores[i] == 0.0) {
                break;
            }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `brute`

```
            }
        } else { // brute force, only used in linscan test
            for (auto iter = SparseMatrixIter<DataType, IdxType>(query); iter...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `CheckAccurateKnn`

```
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `CheckApproximateKnn`

```

    static std::pair<u32, u32> CheckApproximateKnn(const i32 *gt_indices,
                                                   const DataType *gt_score...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `check`

```
            std::sort(indptr.get(), indptr.get() + nrow);
            bool check = true;
            for (u32 i = 0; i < nrow; ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `const`

```
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `cout`

```
                           const std::vector<DataType> &scores) {
        std::cout << "Query " << query_id << std::endl;
        std::cout << "Result...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## D

### `DataType`

```

export template <typename DataType, typename IdxType>
struct SparseTestUtil {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `DistanceIP`

```
            u32 row_id = iter.row_id();
            DataType score = SparseVecUtil::DistanceIP(query, vec);
            scores[row_id] = score;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `data`

```
    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max =...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `data_max`

```
    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max =...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `data_min`

```
    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max =...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `dimension`

```
        if (nrow == 0 || ncol == 0) {
            UnrecoverableError("Invalid dimension.");
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `distrib`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `else`

```
            }
        } else { // brute force, only used in linscan test
            for (auto iter = SparseMatrixIter<DataType, IdxType>(query); iter...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `emplace`

```
            }
            gt_set.emplace(gt_indices[i]);
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `end`

```
        for (u32 i = 0; i < indices.size(); ++i) {
            if (gt_set.find(indices[i]) != gt_set.end()) {
                ++hit;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `endl`

```
                           const std::vector<DataType> &scores) {
        std::cout << "Query " << query_id << std::endl;
        std::cout << "Result...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `error_bound`

```
                                 const std::vector<DataType> &scores,
                                 f32 error_bound) {
        if (gt_size < indice...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `export`

```

export module infinity_core:sparse_test_util;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## F

### `f32`

```
                                 const std::vector<DataType> &scores,
                                 f32 error_bound) {
        if (gt_size < indice...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `false`

```
        if (gt_size < indices.size()) {
            return false;
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `find`

```
        for (u32 i = 0; i < indices.size(); ++i) {
            if (gt_set.find(indices[i]) != gt_set.end()) {
                ++hit;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `force`

```
            }
        } else { // brute force, only used in linscan test
            for (auto iter = SparseMatrixIter<DataType, IdxType>(query); iter...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## G

### `GenerateDataset`

```
    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max =...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `GenerateGroundtruth`

```
    static std::pair<std::unique_ptr<i32[]>, std::unique_ptr<DataType[]>>
    GenerateGroundtruth(const SparseMatrix<DataType, IdxType> &mat, const Sp...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `Groundtruth`

```
        std::cout << std::endl;
        std::cout << "Groundtruth:\n";
        for (size_t i = 0; i < gt_size; ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `get`

```
            indptr[nrow] = nnz;
            // get nrow - 1 random number between 0 and nnz
            for (u32 i = 1; i < nrow; ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `gt_indices`

```
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `gt_scores`

```
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
                                 s...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `gt_set`

```
                                                   const std::vector<DataType> &scores) {
        std::unordered_set<u32> gt_set;
        for (size_t ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `gt_size`

```
                                 const DataType *gt_scores,
                                 size_t gt_size,
                                 const st...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## H

### `HasNext`

```
            LinScan<DataType, IdxType> index(mat.ncol_);
            for (auto iter = SparseMatrixIter<DataType, IdxType>(mat); iter.HasNext(); iter.N...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `hit`

```
        }
        u32 hit = 0;
        for (u32 i = 0; i < indices.size(); ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## I

### `IdxType`

```

export template <typename DataType, typename IdxType>
struct SparseTestUtil {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `Inconsistent`

```
        if (mat.ncol_ != query.ncol_) {
            UnrecoverableError("Inconsistent dimension.");
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `Insert`

```
                u32 row_id = iter.row_id();
                index.Insert(vec, row_id);
            }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `Invalid`

```
        if (sparsity < 0.0 || sparsity > 1.0) {
            UnrecoverableError("Invalid sparsity.");
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `i32`

```
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `i64`

```
        auto indices = std::make_unique<IdxType[]>(nnz);
        auto indptr = std::make_unique<i64[]>(nrow + 1);
        {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `import`

```

import :sparse_vector_distance;
import :linscan_alg;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `index`

```
        if (use_linscan) {
            LinScan<DataType, IdxType> index(mat.ncol_);
            for (auto iter = SparseMatrixIter<DataType, IdxType>(m...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `indice`

```
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `indice_set`

```
                assert(end - start <= ncol);
                std::unordered_set<IdxType> indice_set;
                for (i64 j = start; j < end;) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `indices`

```
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `indptr`

```
        auto indices = std::make_unique<IdxType[]>(nnz);
        auto indptr = std::make_unique<i64[]>(nrow + 1);
        {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `infinity`

```

export module infinity_core:sparse_test_util;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:sparse_test_util;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `infinity_exception`

```
import :sparse_util;
import :infinity_exception;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `insert_ok`

```
                    IdxType r = rng() % ncol;
                    if (auto [iter, insert_ok] = indice_set.emplace(r); insert_ok) {
                   ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `iota`

```
        std::vector<u32> indices(mat.nrow_);
        std::iota(indices.begin(), indices.end(), 0);
        u32 result_size = std::min(topk, (u32)mat.n...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `iter`

```
                    IdxType r = rng() % ncol;
                    if (auto [iter, insert_ok] = indice_set.emplace(r); insert_ok) {
                   ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `LinScan`

```
        if (use_linscan) {
            LinScan<DataType, IdxType> index(mat.ncol_);
            for (auto iter = SparseMatrixIter<DataType, IdxType>(m...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `linscan`

```
import :sparse_vector_distance;
import :linscan_alg;
import :sparse_util;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `linscan_alg`

```
import :sparse_vector_distance;
import :linscan_alg;
import :sparse_util;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## M

### `make_unique`

```
        u32 nnz = nrow * ncol * sparsity;
        auto data = std::make_unique<DataType[]>(nnz);
        auto indices = std::make_unique<IdxType[]>(nn...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `mat`

```

    static std::pair<u32, u32> CheckApproximateKnn(const i32 *gt_indices,
                                                   const DataType *gt_score...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `min`

```
    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max =...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `move`

```
        }
        return SparseMatrix<DataType, IdxType>{std::move(data), std::move(indices), std::move(indptr), nrow, ncol, nnz};
    }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `mt19937`

```
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max = 10.0) {
        std::mt19937 rng{std::rand...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## N

### `Next`

```
            LinScan<DataType, IdxType> index(mat.ncol_);
            for (auto iter = SparseMatrixIter<DataType, IdxType>(mat); iter.HasNext(); iter.N...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `ncol`

```
    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max =...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `ncol_`

```
    GenerateGroundtruth(const SparseMatrix<DataType, IdxType> &mat, const SparseMatrix<DataType, IdxType> &query, u32 topk, bool use_linscan = true) {...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `nnz`

```
        }
        u32 nnz = nrow * ncol * sparsity;
        auto data = std::make_unique<DataType[]>(nnz);
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `nrow`

```
    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max =...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `nrow_`

```
        }
        auto gt_indices = std::make_unique<i32[]>(query.nrow_ * topk);
        auto gt_scores = std::make_unique<DataType[]>(query.nrow_ * t...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `number`

```
            indptr[nrow] = nnz;
            // get nrow - 1 random number between 0 and nnz
            for (u32 i = 1; i < nrow; ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `only`

```
            }
        } else { // brute force, only used in linscan test
            for (auto iter = SparseMatrixIter<DataType, IdxType>(query); iter...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## P

### `PrintQuery`

```

    static void PrintQuery(u32 query_id,
                           const i32 *gt_indices,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `pair`

```

    static std::pair<u32, u32> CheckApproximateKnn(const i32 *gt_indices,
                                                   const DataType *gt_score...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `partial_sort`

```
        u32 result_size = std::min(topk, (u32)mat.nrow_);
        std::partial_sort(indices.begin(), indices.begin() + result_size, indices.end(), [&]...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `private`

```

private:
    static std::pair<std::vector<u32>, std::vector<DataType>>
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## Q

### `Query`

```

    static void PrintQuery(u32 query_id,
                           const i32 *gt_indices,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `query`

```

    static void PrintQuery(u32 query_id,
                           const i32 *gt_indices,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `query_id`

```

    static void PrintQuery(u32 query_id,
                           const i32 *gt_indices,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## R

### `Result`

```
        std::cout << "Query " << query_id << std::endl;
        std::cout << "Result:\n";
        for (size_t i = 0; i < indices.size(); ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `random`

```
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max = 10.0) {
        std::mt19937 rng{std::rand...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `random_device`

```
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max = 10.0) {
        std::mt19937 rng{std::rand...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `range`

```
        if (data_min >= data_max) {
            UnrecoverableError("Invalid data range.");
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `resize`

```
        std::partial_sort(indices.begin(), indices.begin() + result_size, indices.end(), [&](u32 i, u32 j) { return scores[i] > scores[j]; });
       ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `result_size`

```
        std::iota(indices.begin(), indices.end(), 0);
        u32 result_size = std::min(topk, (u32)mat.nrow_);
        std::partial_sort(indices.begi...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `return`

```
        if (gt_size < indices.size()) {
            return false;
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `rng`

```
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max = 10.0) {
        std::mt19937 rng{std::rand...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `row_id`

```
                SparseVecRef vec = iter.val();
                u32 row_id = iter.row_id();
                index.Insert(vec, row_id);
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## S

### `SearchBF`

```
                SparseVecRef query = iter.val();
                auto [indices, scores] = index.SearchBF(query, topk);
                u32 query_id = ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `SparseMatrix`

```

    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `SparseMatrixIter`

```
            LinScan<DataType, IdxType> index(mat.ncol_);
            for (auto iter = SparseMatrixIter<DataType, IdxType>(mat); iter.HasNext(); iter.N...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `SparseTestUtil`

```
export template <typename DataType, typename IdxType>
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `SparseVecRef`

```
            for (auto iter = SparseMatrixIter<DataType, IdxType>(mat); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = iter.val();
 ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `SparseVecUtil`

```
            u32 row_id = iter.row_id();
            DataType score = SparseVecUtil::DistanceIP(query, vec);
            scores[row_id] = score;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `score`

```
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
                                 s...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `scores`

```
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
                                 s...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `size`

```
                                 const DataType *gt_scores,
                                 size_t gt_size,
                                 const st...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `size_t`

```
                                 const DataType *gt_scores,
                                 size_t gt_size,
                                 const st...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `sort`

```
            }
            std::sort(indptr.get(), indptr.get() + nrow);
            bool check = true;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `sparse_test_util`

```

export module infinity_core:sparse_test_util;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `sparse_util`

```
import :linscan_alg;
import :sparse_util;
import :infinity_exception;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `sparse_vector_distance`

```

import :sparse_vector_distance;
import :linscan_alg;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `sparsity`

```
    static SparseMatrix<DataType, IdxType>
    GenerateDataset(u32 nrow, u32 ncol, f32 sparsity = 0.01, DataType data_min = -10.0, DataType data_max =...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `start`

```
        {
            i64 start = indptr[0];
            for (u32 i = 0; i < nrow; ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `static`

```
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
                                 const DataType *gt_scores,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `static_cast`

```
            }
            if (std::abs(gt_scores[i] - scores[i]) > error_bound || gt_indices[i] != static_cast<i32>(indices[i])) {
                ret...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `struct`

```
export template <typename DataType, typename IdxType>
struct SparseTestUtil {
    static bool CheckAccurateKnn(const i32 *gt_indices,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## T

### `template`

```

export template <typename DataType, typename IdxType>
struct SparseTestUtil {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `test`

```

export module infinity_core:sparse_test_util;

```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `top_scores`

```
        indices.resize(result_size);
        std::vector<DataType> top_scores(result_size);
        std::transform(indices.begin(), indices.end(), top...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `topk`

```
    static std::pair<std::unique_ptr<i32[]>, std::unique_ptr<DataType[]>>
    GenerateGroundtruth(const SparseMatrix<DataType, IdxType> &mat, const Sp...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `transform`

```
        std::vector<DataType> top_scores(result_size);
        std::transform(indices.begin(), indices.end(), top_scores.begin(), [&](u32 i) { return ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `true`

```
        }
        return true;
    }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `typename`

```

export template <typename DataType, typename IdxType>
struct SparseTestUtil {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `UnrecoverableError`

```
        if (sparsity < 0.0 || sparsity > 1.0) {
            UnrecoverableError("Invalid sparsity.");
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `u32`

```
                                 size_t gt_size,
                                 const std::vector<u32> &indices,
                                 co...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `uniform_real_distribution`

```
        {
            std::uniform_real_distribution<DataType> distrib(data_min, data_max);
            for (u32 i = 0; i < nnz; ++i) {
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `unique_ptr`

```

    static std::pair<std::unique_ptr<i32[]>, std::unique_ptr<DataType[]>>
    GenerateGroundtruth(const SparseMatrix<DataType, IdxType> &mat, const S...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `unordered_set`

```
                                                   const std::vector<DataType> &scores) {
        std::unordered_set<u32> gt_set;
        for (size_t ...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `use_linscan`

```
    static std::pair<std::unique_ptr<i32[]>, std::unique_ptr<DataType[]>>
    GenerateGroundtruth(const SparseMatrix<DataType, IdxType> &mat, const Sp...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `used`

```
            }
        } else { // brute force, only used in linscan test
            for (auto iter = SparseMatrixIter<DataType, IdxType>(query); iter...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `val`

```
        if (sparsity < 0.0 || sparsity > 1.0) {
            UnrecoverableError("Invalid sparsity.");
        }
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `vec`

```

import :sparse_vector_distance;
import :linscan_alg;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `vector`

```

import :sparse_vector_distance;
import :linscan_alg;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `void`

```

    static void PrintQuery(u32 query_id,
                           const i32 *gt_indices,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `while`

```
        }
        while (true) {
            indptr[0] = 0;
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_test_util_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
