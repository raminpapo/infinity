# Keywords Index: test_linscan_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_sparse/test_linscan_ut.cpp`
**Total Keywords:** 147

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `accuracy`

```

    f32 accuracy_all = 0.9;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `accuracy_all`

```

    f32 accuracy_all = 0.9;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `accurate_scan`

```

TEST_F(LinScanAlgTest, accurate_scan) {
    u32 nrow = 1000;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `approximate_scan`

```

TEST_F(LinScanAlgTest, approximate_scan) {
    u32 nrow = 1000;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `auto`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `avg`

```
    //    std::cout << fmt::format("All accuracy: {}\n", (f32)hit_all / total_all);
    //    std::cout << fmt::format("avg budget: {}\n", (f32)used_b...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `BaseTest`

```

class LinScanAlgTest : public BaseTest {};

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :linscan_alg;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `bool`

```

        bool ck = SparseTestUtil<f32, i32>::CheckAccurateKnn(gt_indices, gt_scores, gt_size, indices, scores, error_bound);
        if (!ck) {
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `budget`

```

    i32 budget = nrow * ncol * sparsity * sparsity;
    u32 candidate_n = topk * 3;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `CheckAccurateKnn`

```

        bool ck = SparseTestUtil<f32, i32>::CheckAccurateKnn(gt_indices, gt_scores, gt_size, indices, scores, error_bound);
        if (!ck) {
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `CheckApproximateKnn`

```

        auto [hit, total] = SparseTestUtil<f32, i32>::CheckApproximateKnn(gt_indices, gt_scores, gt_size, indices, scores);
        hit_all += hit;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `candidate_indices`

```

        auto [candidate_indices, candidate_scores, used_budget] = index.SearchKnn(query, candidate_n, budget);
        //        used_budget_all += u...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `candidate_n`

```
    i32 budget = nrow * ncol * sparsity * sparsity;
    u32 candidate_n = topk * 3;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `candidate_scores`

```

        auto [candidate_indices, candidate_scores, used_budget] = index.SearchKnn(query, candidate_n, budget);
        //        used_budget_all += u...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `cassert`

```
#include "unit_test/gtest_expand.h"
#include <cassert>

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `class`

```

class LinScanAlgTest : public BaseTest {};

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `const`

```

    const SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(nrow, ncol, sparsity);
    const SparseMatrix query_set = SparseTestUtil<f...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `cout`

```

        // std::cout << fmt::format("budget: {}, used: {}\n", budget, used_budget);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## D

### `dataset`

```

    const SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(nrow, ncol, sparsity);
    const SparseMatrix query_set = SparseTestUtil<f...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## E

### `EXPECT_TRUE`

```
            SparseTestUtil<f32, i32>::PrintQuery(query_id, gt_indices, gt_scores, gt_size, indices, scores);
            EXPECT_TRUE(false);
        }
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `error_bound`

```
    u32 topk = 10;
    f32 error_bound = 1e-6;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## F

### `f32`

```
    u32 ncol = 10000;
    f32 sparsity = 0.01;
    u32 query_n = 50;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `false`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `fmt`

```

        // std::cout << fmt::format("budget: {}, used: {}\n", budget, used_budget);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `format`

```

        // std::cout << fmt::format("budget: {}, used: {}\n", budget, used_budget);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## G

### `GenerateDataset`

```

    const SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(nrow, ncol, sparsity);
    const SparseMatrix query_set = SparseTestUtil<f...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `GenerateGroundtruth`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `get`

```
        u32 query_id = iter.row_id();
        const i32 *gt_indices = gt_indices_list.get() + query_id * topk;
        const f32 *gt_scores = gt_score...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `gt_indices`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `gt_indices_list`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `gt_scores`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `gt_scores_list`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `gt_size`

```

    u32 gt_size = std::min(nrow, topk);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## H

### `HasNext`

```
    LinScan<f32, i32> index(dataset.ncol_);
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
        SparseVecRef vec = ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `hit`

```

    u32 hit_all = 0;
    u32 total_all = 0;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `hit_all`

```

    u32 hit_all = 0;
    u32 total_all = 0;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `Insert`

```
        u32 row_id = iter.row_id();
        index.Insert(vec, row_id);
    }
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `i32`

```

    const SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(nrow, ncol, sparsity);
    const SparseMatrix query_set = SparseTestUtil<f...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :linscan_alg;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `index`

```

    LinScan<f32, i32> index(dataset.ncol_);
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `indices`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_linscan;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_linscan;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `iter`

```
    LinScan<f32, i32> index(dataset.ncol_);
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
        SparseVecRef vec = ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `LinScan`

```

class LinScanAlgTest : public BaseTest {};

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `LinScanAlgTest`

```

class LinScanAlgTest : public BaseTest {};

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `linscan_alg`

```
import :ut.base_test;
import :linscan_alg;
import :sparse_util;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `min`

```

    u32 gt_size = std::min(nrow, topk);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## N

### `Next`

```
    LinScan<f32, i32> index(dataset.ncol_);
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
        SparseVecRef vec = ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `ncol`

```
    u32 nrow = 1000;
    u32 ncol = 10000;
    f32 sparsity = 0.01;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `ncol_`

```

    LinScan<f32, i32> index(dataset.ncol_);
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `nrow`

```
TEST_F(LinScanAlgTest, accurate_scan) {
    u32 nrow = 1000;
    u32 ncol = 10000;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## P

### `PrintQuery`

```
        if (!ck) {
            SparseTestUtil<f32, i32>::PrintQuery(query_id, gt_indices, gt_scores, gt_size, indices, scores);
            EXPECT_TRU...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `public`

```

class LinScanAlgTest : public BaseTest {};

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## Q

### `query`

```
    f32 sparsity = 0.01;
    u32 query_n = 50;
    u32 topk = 10;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `query_id`

```

        u32 query_id = iter.row_id();
        const i32 *gt_indices = gt_indices_list.get() + query_id * topk;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `query_n`

```
    f32 sparsity = 0.01;
    u32 query_n = 50;
    u32 topk = 10;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `query_set`

```
    const SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(nrow, ncol, sparsity);
    const SparseMatrix query_set = SparseTestUtil<f3...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## R

### `Rerank`

```

        auto [indices, scores] = SparseVecUtil::Rerank(dataset, query, candidate_indices, topk);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `row_id`

```
        SparseVecRef vec = iter.val();
        u32 row_id = iter.row_id();
        index.Insert(vec, row_id);
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## S

### `SearchBF`

```

        auto [indices, scores] = index.SearchBF(query, topk);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `SearchKnn`

```

        auto [candidate_indices, candidate_scores, used_budget] = index.SearchKnn(query, candidate_n, budget);
        //        used_budget_all += u...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `SparseMatrix`

```

    const SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(nrow, ncol, sparsity);
    const SparseMatrix query_set = SparseTestUtil<f...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `SparseMatrixIter`

```
    LinScan<f32, i32> index(dataset.ncol_);
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
        SparseVecRef vec = ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `SparseTestUtil`

```

    const SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(nrow, ncol, sparsity);
    const SparseMatrix query_set = SparseTestUtil<f...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `SparseVecRef`

```
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
        SparseVecRef vec = iter.val();
        u32 row_id = iter.row_id...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `SparseVecUtil`

```

        auto [indices, scores] = SparseVecUtil::Rerank(dataset, query, candidate_indices, topk);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `scores`

```
    const SparseMatrix query_set = SparseTestUtil<f32, i32>::GenerateDataset(query_n, ncol, sparsity);
    const auto [gt_indices_list, gt_scores_list...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `sparse_test_util`

```
import third_party;
import :sparse_test_util;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `sparse_util`

```
import :linscan_alg;
import :sparse_util;
import third_party;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `sparsity`

```
    u32 ncol = 10000;
    f32 sparsity = 0.01;
    u32 query_n = 50;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `std`

```

    u32 gt_size = std::min(nrow, topk);

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(LinScanAlgTest, accurate_scan) {
    u32 nrow = 1000;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `test_linscan`

```

module infinity_core:ut.test_linscan;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `third_party`

```
import :sparse_util;
import third_party;
import :sparse_test_util;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `topk`

```
    u32 query_n = 50;
    u32 topk = 10;
    f32 error_bound = 1e-6;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `total`

```
    u32 hit_all = 0;
    u32 total_all = 0;
    //    u64 used_budget_all = 0;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `total_all`

```
    u32 hit_all = 0;
    u32 total_all = 0;
    //    u64 used_budget_all = 0;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `u32`

```
TEST_F(LinScanAlgTest, accurate_scan) {
    u32 nrow = 1000;
    u32 ncol = 10000;
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `u64`

```
    u32 total_all = 0;
    //    u64 used_budget_all = 0;
    for (auto iter = SparseMatrixIter(query); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `used`

```
    u32 total_all = 0;
    //    u64 used_budget_all = 0;
    for (auto iter = SparseMatrixIter(query); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `used_budget`

```
    u32 total_all = 0;
    //    u64 used_budget_all = 0;
    for (auto iter = SparseMatrixIter(query); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `used_budget_all`

```
    u32 total_all = 0;
    //    u64 used_budget_all = 0;
    for (auto iter = SparseMatrixIter(query); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `val`

```
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
        SparseVecRef vec = iter.val();
        u32 row_id = iter.row_id...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `vec`

```
    for (auto iter = SparseMatrixIter(dataset); iter.HasNext(); iter.Next()) {
        SparseVecRef vec = iter.val();
        u32 row_id = iter.row_id...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_linscan_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
