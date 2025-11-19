# Keywords Index: test_lvq_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_lvq_ut.cpp`
**Total Keywords:** 173

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `AddVec`

```
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim_, vec_n_);
        auto [start_i, end_i] = lvq_store.OptAddVec(std::move(iter));
  ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `abs`

```
            for (size_t j = 0; j < dim_; ++j) {
                float error = std::abs((res[j] - vec[j]) / vec[j]);
                EXPECT_LE(error, 2...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `auto`

```
        std::cout.fill('0');
        const auto &vec_store_meta = store.vec_store_meta();
        const auto *mean = vec_store_meta.mean();
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `BaseTest`

```

class HnswLVQTest : public BaseTest {
public:
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :dist_func_l2;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `bias`

```
                auto scale = lvq->scale_;
                auto bias = lvq->bias_;
                res[j] = scale * c[j] + bias + mean[j];
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `bias_`

```
                auto scale = lvq->scale_;
                auto bias = lvq->bias_;
                res[j] = scale * c[j] + bias + mean[j];
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `bin`

```
    {
        std::string file_path = file_dir_ + "/lvq_store1.bin";

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `bool`

```

    bool dump_ = false;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `CheckStore`

```

    void CheckStore(DataStore &store, const float *vecs) {
        std::cout.widen(8);
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `CleanupDirectory`

```

        VirtualStore::CleanupDirectory(file_dir_);

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `c_str`

```
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `chunk_n`

```
    {
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
        auto iter = DenseVectorIter<float, Label...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `class`

```

class HnswLVQTest : public BaseTest {
public:
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `compress_vec_`

```
            LVQ8Data lvq = store.GetVec(i);
            const auto *c = lvq->compress_vec_;
            auto res = std::make_unique<float[]>(dim_);
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `const`

```

    static constexpr size_t dim_ = 16;
    static constexpr size_t vec_n_ = 32;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t dim_ = 16;
    static constexpr size_t vec_n_ = 32;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `cout`

```
    void CheckStore(DataStore &store, const float *vecs) {
        std::cout.widen(8);
        std::cout.fill('0');
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `cur_vec_num`

```
        const auto *mean = vec_store_meta.mean();
        for (size_t i = 0; i < store.cur_vec_num(); ++i) {
            const float *vec = vecs + dim...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## D

### `DataStore`

```
    using VecStoreType = LVQL2VecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
    using LVQ8Data = typename VecSto...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `DenseVectorIter`

```
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
        auto iter = DenseVectorIter<float, LabelT>(dat...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `data`

```
import :dist_func_l2;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `data_store`

```
import :dist_func_l2;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `default_random_engine`

```
    // randomize the data from 0 to 1
    std::default_random_engine rng;
    std::uniform_real_distribution<float> distrib_real(100, 200);
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `dim_`

```

    static constexpr size_t dim_ = 16;
    static constexpr size_t vec_n_ = 32;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `dist_func_l2`

```
import :ut.base_test;
import :dist_func_l2;
import :data_store;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `distrib_real`

```
    std::default_random_engine rng;
    std::uniform_real_distribution<float> distrib_real(100, 200);
    for (size_t i = 0; i < dim_ * vec_n_; ++i) {
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `dump_`

```

    bool dump_ = false;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        auto [start_i, end_i] = lvq_store.OptAddVec(std::move(iter));
        EXPECT_EQ(start_i, 0u);
        EXPECT_EQ(end_i, vec_n_);
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `EXPECT_LE`

```
                float error = std::abs((res[j] - vec[j]) / vec[j]);
                EXPECT_LE(error, 2e-2);
            }
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `end_i`

```
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim_, vec_n_);
        auto [start_i, end_i] = lvq_store.OptAddVec(std::move(iter));
  ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `endl`

```
            if (dump_) {
                std::cout << i << std::endl;
                std::cout << "LVQ:\t";
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `error`

```
            for (size_t j = 0; j < dim_; ++j) {
                float error = std::abs((res[j] - vec[j]) / vec[j]);
                EXPECT_LE(error, 2...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## F

### `FileAccessMode`

```
        {
            auto [file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `false`

```

    bool dump_ = false;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `file_dir_`

```
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `file_path`

```
    {
        std::string file_path = file_dir_ + "/lvq_store1.bin";

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `fill`

```
        std::cout.widen(8);
        std::cout.fill('0');
        const auto &vec_store_meta = store.vec_store_meta();
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `float`

```
    using LabelT = int;
    using VecStoreType = LVQL2VecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `from`

```

    // randomize the data from 0 to 1
    std::default_random_engine rng;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## G

### `GetFullTmpDir`

```
    static constexpr size_t vec_n_ = 32;
    const std::string file_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `GetVec`

```
            const float *vec = vecs + dim_ * i;
            LVQ8Data lvq = store.GetVec(i);
            const auto *c = lvq->compress_vec_;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `get`

```
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
        auto iter = DenseVectorIter<float, LabelT>(dat...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## H

### `HnswLVQTest`

```

class HnswLVQTest : public BaseTest {
public:
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `hnsw_common`

```
import :infinity_exception;
import :hnsw_common;
import :virtual_store;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `idx`

```
    {
        size_t idx = 0;
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :dist_func_l2;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_lvq;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_lvq;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `infinity_exception`

```
import :vec_store_type;
import :infinity_exception;
import :hnsw_common;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `int`

```
public:
    using LabelT = int;
    using VecStoreType = LVQL2VecStoreType<float, int8_t>;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `int8_t`

```
    using LabelT = int;
    using VecStoreType = LVQL2VecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `iter`

```
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
        auto iter = DenseVectorIter<float, LabelT>(dat...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `iter2`

```
            EXPECT_EQ(end_i, vec_n_ / 2);
            auto iter2 = DenseVectorIter<float, LabelT>(data.get() + vec_n_ / 2 * dim_, dim_, vec_n_ - vec_n...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `LVQ`

```

class HnswLVQTest : public BaseTest {
public:
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `LVQ8Data`

```
    using DataStore = DataStore<VecStoreType, LabelT>;
    using LVQ8Data = typename VecStoreType::StoreType;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `LVQL2VecStoreType`

```
    using LabelT = int;
    using VecStoreType = LVQL2VecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `LabelT`

```
public:
    using LabelT = int;
    using VecStoreType = LVQL2VecStoreType<float, int8_t>;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Load`

```
            }
            auto lvq_store = DataStore::Load(*file_handle);

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `lvq`

```

module infinity_core:ut.test_lvq;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `lvq_store`

```
    {
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
        auto iter = DenseVectorIter<float, Label...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `lvq_store1`

```
    {
        std::string file_path = file_dir_ + "/lvq_store1.bin";

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## M

### `Make`

```
    {
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
        auto iter = DenseVectorIter<float, Label...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Mmax`

```
    {
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
        auto iter = DenseVectorIter<float, Label...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Mmax0`

```
    {
        auto lvq_store = DataStore::Make(vec_n_, 1 /*chunk_n*/, dim_, 0 /*Mmax0*/, 0 /*Mmax*/);
        auto iter = DenseVectorIter<float, Label...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `make_unique`

```
            const auto *c = lvq->compress_vec_;
            auto res = std::make_unique<float[]>(dim_);
            for (size_t j = 0; j < dim_; ++j) ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `mean`

```
        const auto &vec_store_meta = store.vec_store_meta();
        const auto *mean = vec_store_meta.mean();
        for (size_t i = 0; i < store.cu...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `mkdir`

```
        system(("rm -rf " + file_dir_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
    }
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `move`

```
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim_, vec_n_);
        auto [start_i, end_i] = lvq_store.OptAddVec(std::move(iter));
  ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## O

### `Old`

```

                std::cout << "Old:\t";
                for (size_t j = 0; j < 16; ++j) {
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Open`

```
        {
            auto [file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `OptAddVec`

```
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim_, vec_n_);
        auto [start_i, end_i] = lvq_store.OptAddVec(std::move(iter));
  ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Optimize`

```
        CheckStore(lvq_store, data.get());
        lvq_store.Optimize();
        CheckStore(lvq_store, data.get());
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `override`

```
public:
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `public`

```

class HnswLVQTest : public BaseTest {
public:
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## R

### `randomize`

```

    // randomize the data from 0 to 1
    std::default_random_engine rng;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `rng`

```
    // randomize the data from 0 to 1
    std::default_random_engine rng;
    std::uniform_real_distribution<float> distrib_real(100, 200);
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## S

### `Save`

```

            lvq_store.Save(*file_handle);
        }
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `SetUp`

```
public:
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `StoreType`

```
    using LabelT = int;
    using VecStoreType = LVQL2VecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `scale`

```
            for (size_t j = 0; j < dim_; ++j) {
                auto scale = lvq->scale_;
                auto bias = lvq->bias_;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `scale_`

```
            for (size_t j = 0; j < dim_; ++j) {
                auto scale = lvq->scale_;
                auto bias = lvq->bias_;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `size_t`

```

    static constexpr size_t dim_ = 16;
    static constexpr size_t vec_n_ = 32;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `start_i`

```
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim_, vec_n_);
        auto [start_i, end_i] = lvq_store.OptAddVec(std::move(iter));
  ...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `static`

```

    static constexpr size_t dim_ = 16;
    static constexpr size_t vec_n_ = 32;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `status`

```
        {
            auto [file_handle, status] = VirtualStore::Open(file_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `store`

```
import :dist_func_l2;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `string`

```
    static constexpr size_t vec_n_ = 32;
    const std::string file_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `system`

```
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(HnswLVQTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override { system(("rm -rf " + file_dir_).c_str()); }

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `test1`

```

TEST_F(HnswLVQTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `test_lvq`

```

module infinity_core:ut.test_lvq;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `true`

```

    // dump_ = true;
    {
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `typename`

```
    using DataStore = DataStore<VecStoreType, LabelT>;
    using LVQ8Data = typename VecStoreType::StoreType;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `uniform_real_distribution`

```
    std::default_random_engine rng;
    std::uniform_real_distribution<float> distrib_real(100, 200);
    for (size_t i = 0; i < dim_ * vec_n_; ++i) {
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## V

### `VecStoreType`

```
    using LabelT = int;
    using VecStoreType = LVQL2VecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `VirtualStore`

```

        VirtualStore::CleanupDirectory(file_dir_);

```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `vec`

```
import :data_store;
import :vec_store_type;
import :infinity_exception;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `vec_n_`

```
    static constexpr size_t dim_ = 16;
    static constexpr size_t vec_n_ = 32;
    const std::string file_dir_ = GetFullTmpDir();
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `vec_store_meta`

```
        std::cout.fill('0');
        const auto &vec_store_meta = store.vec_store_meta();
        const auto *mean = vec_store_meta.mean();
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `vec_store_type`

```
import :data_store;
import :vec_store_type;
import :infinity_exception;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `vecs`

```

    void CheckStore(DataStore &store, const float *vecs) {
        std::cout.widen(8);
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `virtual_store`

```
import :hnsw_common;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `void`

```
public:
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `widen`

```
    void CheckStore(DataStore &store, const float *vecs) {
        std::cout.widen(8);
        std::cout.fill('0');
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lvq_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
