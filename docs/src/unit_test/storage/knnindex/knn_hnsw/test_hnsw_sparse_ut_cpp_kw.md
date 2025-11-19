# Keywords Index: test_hnsw_sparse_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_hnsw_sparse_ut.cpp`
**Total Keywords:** 187

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `auto`

```
        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = S...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `BaseTest`

```

class HnswSparseTest : public BaseTest {
protected:
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `begin`

```
        }
        return std::vector<T>(set.begin(), set.end());
    }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `bin`

```

            auto [file_handle, status] = VirtualStore::Open(save_dir_ + "/test_hnsw_sparse.bin", FileAccessMode::kWrite);
            if (!status.ok(...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `Check`

```
                hnsw_index->Dump(ss);
                hnsw_index->Check();
            }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `chunk_size`

```
        int ef_construction = 200;
        int chunk_size = 128;
        int max_chunk_n = 10;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `class`

```

class HnswSparseTest : public BaseTest {
protected:
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `const`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `continue`

```
                if (gt_score[i] == 0.0 || query.nnz_ == 0) {
                    continue;
                }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `cout`

```
                //                if (int(res[0].second) != gt_idx[i]) {
                //                    std::cout << (fmt::format("{}, {}", res...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## D

### `Dump`

```
                }
                hnsw_index->Dump(ss);
                hnsw_index->Check();
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `data_`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<float, IdxT, ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `dataset`

```

        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `distrib_real`

```
    std::vector<T> MakeRandom(T min, T max, size_t num, std::mt19937 &rng) {
        std::uniform_real_distribution<float> distrib_real;
        std::...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `dump`

```
            {
                std::filesystem::path dump_path = std::filesystem::path(tmp_data_path()) / "dump.txt";
                std::fstream ss(d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `dump_path`

```
            {
                std::filesystem::path dump_path = std::filesystem::path(tmp_data_path()) / "dump.txt";
                std::fstream ss(d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
                //                }
                // EXPECT_EQ(res[0].second, gt_idx[i]);
                // EXPECT_NEAR(-res[0].first, gt_score[i],...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `EXPECT_NEAR`

```
                // EXPECT_EQ(res[0].second, gt_idx[i]);
                // EXPECT_NEAR(-res[0].first, gt_score[i], 1e-5);
            }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `ef_`

```
        int M = 16;
        int ef_construction = 200;
        int chunk_size = 128;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `ef_construction`

```
        int M = 16;
        int ef_construction = 200;
        int chunk_size = 128;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `element_size`

```
        int max_chunk_n = 10;
        size_t element_size = max_chunk_n * chunk_size;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `end`

```
                //                if (int(res[0].second) != gt_idx[i]) {
                //                    std::cout << (fmt::format("{}, {}", res...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `endl`

```
                //                if (int(res[0].second) != gt_idx[i]) {
                //                    std::cout << (fmt::format("{}, {}", res...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## F

### `Failed`

```
                if (!ss.is_open()) {
                    UnrecoverableError("Failed to open file");
                }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `FileAccessMode`

```

            auto [file_handle, status] = VirtualStore::Open(save_dir_ + "/test_hnsw_sparse.bin", FileAccessMode::kWrite);
            if (!status.ok(...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `f32`

```

        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `filesystem`

```
            {
                std::filesystem::path dump_path = std::filesystem::path(tmp_data_path()) / "dump.txt";
                std::fstream ss(d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `first`

```
                //                    std::cout << (fmt::format("{}, {}", res[0].second, gt_idx[i])) << std::endl;
                //                 ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `float`

```
        int max_dim = 1600;
        float sparsity = 0.01;
        int M = 16;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `fmt`

```
                //                if (int(res[0].second) != gt_idx[i]) {
                //                    std::cout << (fmt::format("{}, {}", res...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `format`

```
                //                if (int(res[0].second) != gt_idx[i]) {
                //                    std::cout << (fmt::format("{}, {}", res...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `fstream`

```
                std::filesystem::path dump_path = std::filesystem::path(tmp_data_path()) / "dump.txt";
                std::fstream ss(dump_path, std:...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## G

### `GenerateDataset`

```

        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `GenerateGroundtruth`

```
        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = S...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `GetFullTmpDir`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `get`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<float, IdxT, ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `gt_idx`

```
        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = S...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `gt_score`

```
        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = S...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## H

### `Hnsw`

```

class HnswSparseTest : public BaseTest {
protected:
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `HnswSparseTest`

```

class HnswSparseTest : public BaseTest {
protected:
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `hnsw_alg`

```
import :ut.base_test;
import :hnsw_alg;
import :vec_store_type;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `hnsw_common`

```
import :vec_store_type;
import :hnsw_common;
import :sparse_util;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `hnsw_index`

```
        {
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<flo...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## I

### `IdxT`

```
    using LabelT = u64;
    using IdxT = i32;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `InsertVecs`

```
            auto iter = SparseVectorIter<float, IdxT, LabelT>(dataset.indptr_.get(), dataset.indices_.get(), dataset.data_.get(), dataset.nrow_);
    ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `i32`

```
    using LabelT = u64;
    using IdxT = i32;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `indices_`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<float, IdxT, ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `indptr_`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<float, IdxT, ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_hnsw_sparse;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_hnsw_sparse;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `infinity_exception`

```
import :sparse_util;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `insert`

```
        while (set.size() < num) {
            set.insert(distrib_real(rng) * (max - min) + min);
        }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `int`

```
    void TestSimple() {
        int max_dim = 1600;
        float sparsity = 0.01;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `is_open`

```
                std::fstream ss(dump_path, std::fstream::out);
                if (!ss.is_open()) {
                    UnrecoverableError("Failed to ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `iter`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<float, IdxT, ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `KnnHnsw`

```
TEST_F(HnswSparseTest, test1) {
    using Hnsw = KnnHnsw<SparseIPVecStoreType<float, IdxT>, LabelT>;
    TestSimple<Hnsw>();
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `KnnSearchOption`

```

            KnnSearchOption search_option{.ef_ = 50};
            for (size_t i = 0; i < element_size; ++i) {
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `KnnSearchSorted`

```
                }
                std::vector<std::pair<f32, LabelT>> res = hnsw_index->KnnSearchSorted(query, 1, search_option);
                //  ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `LabelT`

```
protected:
    using LabelT = u64;
    using IdxT = i32;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `Load`

```

            auto hnsw_index = Hnsw::Load(*file_handle);
            KnnSearchOption search_option{.ef_ = 50};
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## M

### `Make`

```
        {
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<flo...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `MakeRandom`

```
    template <typename T>
    std::vector<T> MakeRandom(T min, T max, size_t num, std::mt19937 &rng) {
        std::uniform_real_distribution<float> d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `max`

```
    void TestSimple() {
        int max_dim = 1600;
        float sparsity = 0.01;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `max_chunk_n`

```
        int chunk_size = 128;
        int max_chunk_n = 10;
        size_t element_size = max_chunk_n * chunk_size;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `max_dim`

```
    void TestSimple() {
        int max_dim = 1600;
        float sparsity = 0.01;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `min`

```
    template <typename T>
    std::vector<T> MakeRandom(T min, T max, size_t num, std::mt19937 &rng) {
        std::uniform_real_distribution<float> d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `move`

```
            auto iter = SparseVectorIter<float, IdxT, LabelT>(dataset.indptr_.get(), dataset.indices_.get(), dataset.data_.get(), dataset.nrow_);
    ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `mt19937`

```
    template <typename T>
    std::vector<T> MakeRandom(T min, T max, size_t num, std::mt19937 &rng) {
        std::uniform_real_distribution<float> d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `nnz_`

```
                SparseVecRef<f32, IdxT> query = dataset.at(i);
                if (gt_score[i] == 0.0 || query.nnz_ == 0) {
                    contin...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `nrow_`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<float, IdxT, ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `num`

```
    template <typename T>
    std::vector<T> MakeRandom(T min, T max, size_t num, std::mt19937 &rng) {
        std::uniform_real_distribution<float> d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## O

### `Open`

```

            auto [file_handle, status] = VirtualStore::Open(save_dir_ + "/test_hnsw_sparse.bin", FileAccessMode::kWrite);
            if (!status.ok(...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `open`

```
                std::fstream ss(dump_path, std::fstream::out);
                if (!ss.is_open()) {
                    UnrecoverableError("Failed to ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `out`

```
                std::filesystem::path dump_path = std::filesystem::path(tmp_data_path()) / "dump.txt";
                std::fstream ss(dump_path, std:...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## P

### `pair`

```
                }
                std::vector<std::pair<f32, LabelT>> res = hnsw_index->KnnSearchSorted(query, 1, search_option);
                //  ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `path`

```
            {
                std::filesystem::path dump_path = std::filesystem::path(tmp_data_path()) / "dump.txt";
                std::fstream ss(d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `private`

```

private:
    template <typename T>
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `protected`

```
class HnswSparseTest : public BaseTest {
protected:
    using LabelT = u64;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `public`

```

class HnswSparseTest : public BaseTest {
protected:
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## Q

### `query`

```
            for (size_t i = 0; i < element_size; ++i) {
                SparseVecRef<f32, IdxT> query = dataset.at(i);
                if (gt_score[i]...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `return`

```
        }
        return std::vector<T>(set.begin(), set.end());
    }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `rng`

```
    template <typename T>
    std::vector<T> MakeRandom(T min, T max, size_t num, std::mt19937 &rng) {
        std::uniform_real_distribution<float> d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## S

### `Save`

```
            }
            hnsw_index->Save(*file_handle);
        }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `SparseIPVecStoreType`

```
TEST_F(HnswSparseTest, test1) {
    using Hnsw = KnnHnsw<SparseIPVecStoreType<float, IdxT>, LabelT>;
    TestSimple<Hnsw>();
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `SparseMatrix`

```

        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `SparseTestUtil`

```

        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `SparseVecRef`

```
            for (size_t i = 0; i < element_size; ++i) {
                SparseVecRef<f32, IdxT> query = dataset.at(i);
                if (gt_score[i]...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `SparseVectorIter`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, max_dim, M, ef_construction);
            auto iter = SparseVectorIter<float, IdxT, ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `save_dir_`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `search_option`

```

            KnnSearchOption search_option{.ef_ = 50};
            for (size_t i = 0; i < element_size; ++i) {
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `second`

```
                std::vector<std::pair<f32, LabelT>> res = hnsw_index->KnnSearchSorted(query, 1, search_option);
                //                if (...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `set`

```

        SparseMatrix dataset = SparseTestUtil<f32, i32>::GenerateDataset(element_size, max_dim, sparsity, 0, 1.0);
        auto [gt_idx, gt_score] = ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `size`

```
        int ef_construction = 200;
        int chunk_size = 128;
        int max_chunk_n = 10;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `size_t`

```
        int max_chunk_n = 10;
        size_t element_size = max_chunk_n * chunk_size;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `sparse_test_util`

```
import third_party;
import :sparse_test_util;
import :virtual_store;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `sparse_util`

```
import :hnsw_common;
import :sparse_util;
import :infinity_exception;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `sparsity`

```
        int max_dim = 1600;
        float sparsity = 0.01;
        int M = 16;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `status`

```

            auto [file_handle, status] = VirtualStore::Open(save_dir_ + "/test_hnsw_sparse.bin", FileAccessMode::kWrite);
            if (!status.ok(...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `std`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `string`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(HnswSparseTest, test1) {
    using Hnsw = KnnHnsw<SparseIPVecStoreType<float, IdxT>, LabelT>;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `TestSimple`

```
    template <typename Hnsw>
    void TestSimple() {
        int max_dim = 1600;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `template`

```

    template <typename Hnsw>
    void TestSimple() {
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `test1`

```

TEST_F(HnswSparseTest, test1) {
    using Hnsw = KnnHnsw<SparseIPVecStoreType<float, IdxT>, LabelT>;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `test_hnsw_sparse`

```

module infinity_core:ut.test_hnsw_sparse;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :sparse_test_util;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `tmp_data_path`

```
            {
                std::filesystem::path dump_path = std::filesystem::path(tmp_data_path()) / "dump.txt";
                std::fstream ss(d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `txt`

```
            {
                std::filesystem::path dump_path = std::filesystem::path(tmp_data_path()) / "dump.txt";
                std::fstream ss(d...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `typename`

```

    template <typename Hnsw>
    void TestSimple() {
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `UnrecoverableError`

```
                if (!ss.is_open()) {
                    UnrecoverableError("Failed to open file");
                }
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `u64`

```
protected:
    using LabelT = u64;
    using IdxT = i32;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `uniform_real_distribution`

```
    std::vector<T> MakeRandom(T min, T max, size_t num, std::mt19937 &rng) {
        std::uniform_real_distribution<float> distrib_real;
        std::...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `unordered_set`

```
        std::uniform_real_distribution<float> distrib_real;
        std::unordered_set<T> set;
        while (set.size() < num) {
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `VirtualStore`

```

            auto [file_handle, status] = VirtualStore::Open(save_dir_ + "/test_hnsw_sparse.bin", FileAccessMode::kWrite);
            if (!status.ok(...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `vec_store_type`

```
import :hnsw_alg;
import :vec_store_type;
import :hnsw_common;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `vector`

```
                }
                std::vector<std::pair<f32, LabelT>> res = hnsw_index->KnnSearchSorted(query, 1, search_option);
                //  ...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `virtual_store`

```
import :sparse_test_util;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `void`

```
    template <typename Hnsw>
    void TestSimple() {
        int max_dim = 1600;
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `while`

```
        std::unordered_set<T> set;
        while (set.size() < num) {
            set.insert(distrib_real(rng) * (max - min) + min);
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_sparse_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
