# Keywords Index: test_bp_reordering_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_sparse/test_bp_reordering_ut.cpp`
**Total Keywords:** 174

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `ASSERT_LE`

```
    //    std::cout << fmt::format("old_cost: {}, new_cost: {}\n", old_cost, new_cost);
    ASSERT_LE(new_cost, old_cost);
}
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `AddDoc`

```
    for (i32 i = 0; i < data_n; ++i) {
        bp.AddDoc(&fwd[i]);
    }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `assert`

```
#include "unit_test/gtest_expand.h"
#include <cassert>

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `auto`

```
        for (size_t doc_id = 0; doc_id < fwd.size(); ++doc_id) {
            for (const auto &term_id : fwd[doc_id]) {
                if (last_doc_id...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `BPReordering`

```

class BPReorderingTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `BPReorderingTest`

```

class BPReorderingTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `BaseTest`

```

class BPReorderingTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `base_small`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :bp_reordering;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `begin`

```
        }
        return std::vector<i32>(res.begin(), res.end());
    }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `benchmark`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `bool`

```
            std::sort(data_indices.begin(), data_indices.end());
            bool check = true;
            for (i32 i = 0; i < data_n; ++i) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `bp_reordering`

```

module infinity_core:ut.test_bp_reordering;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `break`

```
                    check = false;
                    break;
                }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `cassert`

```
#include "unit_test/gtest_expand.h"
#include <cassert>

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `check`

```
            std::sort(data_indices.begin(), data_indices.end());
            bool check = true;
            for (i32 i = 0; i < data_n; ++i) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `class`

```

class BPReorderingTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `clear`

```
            }
            data_indices.clear();
        }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `const`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `cost`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `cost_func`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `cout`

```

    //    std::cout << fmt::format("old_cost: {}, new_cost: {}\n", old_cost, new_cost);
    ASSERT_LE(new_cost, old_cost);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `csr`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## D

### `Doc`

```
    for (i32 i = 0; i < data_n; ++i) {
        bp.AddDoc(&fwd[i]);
    }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `data_indices`

```

        std::vector<i32> data_indices;
        while (true) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `data_n`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `data_n1`

```
        assert(edge_n % m == 0);
        i32 data_n1 = data_n / m;
        i32 edge_n1 = edge_n / m;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `dataset`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `dataset_path`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `default_random_engine`

```
    }
    // auto rng = std::default_random_engine{};
    // std::shuffle(fwd.begin(), fwd.end(), rng);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `diff`

```
            for (i32 i = 0; i < data_n; ++i) {
                auto diff = data_indices[i + 1] - data_indices[i];
                if (diff > query_n) ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `doc_id`

```
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
        i64 ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## E

### `EXPECT_LE`

```
    //    std::cout << fmt::format("old_cost: {}, new_cost: {}\n", old_cost, new_cost);
    EXPECT_LE(new_cost, old_cost);
}
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `edge_n`

```

    std::vector<std::vector<i32>> GenerateFwd(i32 data_n, i32 query_n, i32 edge_n, i32 m) {
        assert(data_n % m == 0);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `edge_n1`

```
        i32 data_n1 = data_n / m;
        i32 edge_n1 = edge_n / m;
        std::vector<std::vector<i32>> fwd = GenerateFwd(data_n1, query_n, edge_n1)...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `end`

```
        }
        return std::vector<i32>(res.begin(), res.end());
    }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `endl`

```
    if (!status.ok()) {
        std::cout << std::string(status.message()) << std::endl;
        return;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## F

### `FileAccessMode`

```
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_small.csr";
    auto [file_handle, s...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `Fwd2Ivt`

```

    std::vector<std::vector<i32>> Fwd2Ivt(const std::vector<std::vector<i32>> &fwd, i32 query_n) {
        std::vector<std::vector<i32>> ivt(query_n)...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `f32`

```
    }
    auto dataset = SparseMatrix<f32, i32>::Load(*file_handle);
    i32 data_n = dataset.nrow_;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `false`

```
                if (diff > query_n) {
                    check = false;
                    break;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `file_handle`

```
import :sparse_util;
import :local_file_handle;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `filesystem`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `fmt`

```

    //    std::cout << fmt::format("old_cost: {}, new_cost: {}\n", old_cost, new_cost);
    ASSERT_LE(new_cost, old_cost);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `format`

```

    //    std::cout << fmt::format("old_cost: {}, new_cost: {}\n", old_cost, new_cost);
    ASSERT_LE(new_cost, old_cost);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `fwd`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## G

### `GenerateFwd`

```

    std::vector<std::vector<i32>> GenerateFwd(i32 data_n, i32 query_n, i32 edge_n, i32 m) {
        assert(data_n % m == 0);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `GetRandom`

```

    std::vector<i32> GetRandom(size_t n, i32 min, i32 max) {
        std::vector<i32> res;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `GetRandomNoRepeat`

```

    std::vector<i32> GetRandomNoRepeat(size_t n, i32 min, i32 max) {
        if (n < 0 || max < min || max - min < i32(n)) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `i32`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `i64`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :bp_reordering;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `indices_`

```
        for (i32 i = 0; i < vec.nnz_; ++i) {
            fwd[row_id].push_back(vec.indices_[i]);
            // std::cout << fmt::format("{} ", vec.in...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_bp_reordering;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_bp_reordering;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `infinity_exception`

```
import third_party;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `insert`

```
        while (res.size() < n) {
            res.insert(rand() % (max - min) + min);
        }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `ivt`

```
    std::vector<std::vector<i32>> Fwd2Ivt(const std::vector<std::vector<i32>> &fwd, i32 query_n) {
        std::vector<std::vector<i32>> ivt(query_n);...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `Load`

```
    }
    auto dataset = SparseMatrix<f32, i32>::Load(*file_handle);
    i32 data_n = dataset.nrow_;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `last_doc_id`

```
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
        i64 ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `local_file_handle`

```
import :sparse_util;
import :local_file_handle;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `log2`

```
                if (last_doc_id[term_id] != -1) {
                    i64 r = std::log2(doc_id - last_doc_id[term_id]);
                    cost += r;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## M

### `max`

```

    std::vector<i32> GetRandom(size_t n, i32 min, i32 max) {
        std::vector<i32> res;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        std::cout << std::string(status.message()) << std::endl;
        return;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `min`

```

    std::vector<i32> GetRandom(size_t n, i32 min, i32 max) {
        std::vector<i32> res;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `move`

```
            std::vector<i32> posting = GetRandomNoRepeat(qn, 0, query_n);
            fwd.push_back(std::move(posting));
        }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `ncol_`

```

    i64 old_cost = cost_func(data_n, dataset.ncol_, fwd);

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `new_cost`

```
    i64 old_cost = cost_func(data_n, query_n, fwd);
    i64 new_cost = cost_func(data_n, query_n, fwd, reorder);

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `nnz_`

```
        // std::cout << fmt::format("Doc {}: ", row_id);
        fwd[row_id].reserve(vec.nnz_);
        for (i32 i = 0; i < vec.nnz_; ++i) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `nrow_`

```
    auto dataset = SparseMatrix<f32, i32>::Load(*file_handle);
    i32 data_n = dataset.nrow_;
    // i32 data_n = 1000;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## O

### `Open`

```
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_small.csr";
    auto [file_handle, s...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `old_cost`

```

    i64 old_cost = cost_func(data_n, query_n, fwd);
    i64 new_cost = cost_func(data_n, query_n, fwd, reorder);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## P

### `path`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `permu`

```

    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd, const std::vector<i32> &permu) {
        std::vector<i32> last_d...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `posting`

```
            i32 qn = data_indices[i + 1] - data_indices[i];
            std::vector<i32> posting = GetRandomNoRepeat(qn, 0, query_n);
            fwd....
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `protected`

```
class BPReorderingTest : public BaseTest {
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `public`

```

class BPReorderingTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `push_back`

```
        while (res.size() < n) {
            res.push_back(rand() % (max - min) + min);
        }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## Q

### `query_n`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## R

### `rand`

```
        while (res.size() < n) {
            res.push_back(rand() % (max - min) + min);
        }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `reorder`

```

module infinity_core:ut.test_bp_reordering;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `return`

```
        }
        return cost;
    }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `rng`

```
    }
    // auto rng = std::default_random_engine{};
    // std::shuffle(fwd.begin(), fwd.end(), rng);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `row_id`

```
    std::vector<std::vector<i32>> fwd(data_n);
    for (i32 row_id = 0; row_id < data_n; ++row_id) {
        auto vec = dataset.at(row_id);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `SparseMatrix`

```
    }
    auto dataset = SparseMatrix<f32, i32>::Load(*file_handle);
    i32 data_n = dataset.nrow_;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `set_terminate_length`

```
    BPReordering<i32, i32> bp(query_n);
    bp.set_terminate_length(4);
    for (i32 i = 0; i < data_n; ++i) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `shuffle`

```
    // auto rng = std::default_random_engine{};
    // std::shuffle(fwd.begin(), fwd.end(), rng);

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `size`

```
        i64 cost = 0;
        for (size_t doc_id = 0; doc_id < fwd.size(); ++doc_id) {
            for (const auto &term_id : fwd[doc_id]) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `size_t`

```
        i64 cost = 0;
        for (size_t doc_id = 0; doc_id < fwd.size(); ++doc_id) {
            for (const auto &term_id : fwd[doc_id]) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `sort`

```
            data_indices.push_back(edge_n);
            std::sort(data_indices.begin(), data_indices.end());
            bool check = true;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `sparse_util`

```
import :virtual_store;
import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `splade`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `status`

```
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_small.csr";
    auto [file_handle, s...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `std`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `string`

```
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_small.csr";
    auto [file_handle, s...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(BPReorderingTest, test1) {
    i32 data_n = 1000;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `term_id`

```
        for (size_t doc_id = 0; doc_id < fwd.size(); ++doc_id) {
            for (const auto &term_id : fwd[doc_id]) {
                if (last_doc_id...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `test1`

```

TEST_F(BPReorderingTest, test1) {
    i32 data_n = 1000;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `test2`

```

TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_s...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `test_bp_reordering`

```

module infinity_core:ut.test_bp_reordering;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `test_data_path`

```
TEST_F(BPReorderingTest, test2) {
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_sm...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `third_party`

```
import :bp_reordering;
import third_party;
import :infinity_exception;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `true`

```
        std::vector<i32> data_indices;
        while (true) {
            data_indices = GetRandom(data_n - 1, 0, edge_n);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `UnrecoverableError`

```
        if (n < 0 || max < min || max - min < i32(n)) {
            UnrecoverableError("max - min < n");
        }
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `unordered_set`

```
        }
        std::unordered_set<i32> res;
        while (res.size() < n) {
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `VirtualStore`

```
    std::filesystem::path dataset_path = std::filesystem::path(test_data_path()) / "benchmark" / "splade" / "base_small.csr";
    auto [file_handle, s...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `vec`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `vector`

```
protected:
    i64 cost_func(i32 data_n, i32 query_n, const std::vector<std::vector<i32>> &fwd) {
        std::vector<i32> last_doc_id(query_n, -1);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;
import :sparse_util;
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `while`

```
        std::vector<i32> res;
        while (res.size() < n) {
            res.push_back(rand() % (max - min) + min);
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bp_reordering_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
