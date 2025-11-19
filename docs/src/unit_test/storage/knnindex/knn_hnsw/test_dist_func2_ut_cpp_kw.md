# Keywords Index: test_dist_func2_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_dist_func2_ut.cpp`
**Total Keywords:** 142

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `AddVec`

```
    auto iter = DenseVectorIter<float, LabelT>(vecs1.get(), dim, vec_n);
    auto [start_i, end_i] = lvq_store.AddVec(std::move(iter));
    EXPECT_EQ(...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `abs`

```

        float err = std::abs((dist1 - dist2) / dist1);
        EXPECT_LT(err, 1e-5);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `auto`

```

    auto vecs1 = std::make_unique<float[]>(dim * vec_n);
    auto vecs2 = std::make_unique<float[]>(dim * vec_n);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `BaseTest`

```

class DistFuncTest2 : public BaseTest {};

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :dist_func_ip;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `bias1`

```
            auto scale1 = lvq1->scale_;
            auto bias1 = lvq1->bias_;
            auto scale2 = lvq2->scale_;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `bias2`

```
            auto scale2 = lvq2->scale_;
            auto bias2 = lvq2->bias_;
            for (size_t i = 0; i < dim; ++i) {
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `bias_`

```
            auto scale1 = lvq1->scale_;
            auto bias1 = lvq1->bias_;
            auto scale2 = lvq2->scale_;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `class`

```

class DistFuncTest2 : public BaseTest {};

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `compress_vec_`

```
        {
            const auto *c1 = lvq1->compress_vec_;
            const auto *c2 = lvq2->compress_vec_;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `const`

```

float F32IPTest(const float *v1, const float *v2, size_t dim) {
    float res = 0;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## D

### `DataStore`

```
    using VecStoreType = LVQIPVecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
    using Distance = typename VecSto...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `DenseVectorIter`

```

    auto iter = DenseVectorIter<float, LabelT>(vecs1.get(), dim, vec_n);
    auto [start_i, end_i] = lvq_store.AddVec(std::move(iter));
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `DistFuncTest2`

```

class DistFuncTest2 : public BaseTest {};

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `Distance`

```
    using DataStore = DataStore<VecStoreType, LabelT>;
    using Distance = typename VecStoreType::Distance;
    using StoreType = typename VecStoreTy...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `data`

```
import :dist_func_ip;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `data_store`

```
import :dist_func_ip;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `default_random_engine`

```
    // generate a random vector of float
    std::default_random_engine rng;
    std::uniform_real_distribution<float> dist(0, 1);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `dim`

```

float F32IPTest(const float *v1, const float *v2, size_t dim) {
    float res = 0;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `dist1`

```
        const auto &vec_store_meta = lvq_store.vec_store_meta();
        float dist1 = distance(lvq1, i, lvq_store);

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `dist2`

```

        float dist2 = F32IPTest(qv1.data(), qv2.data(), dim);

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `dist_func_ip`

```
import :ut.base_test;
import :dist_func_ip;
import :data_store;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `distance`

```
    auto lvq_store = DataStore::Make(vec_n, max_chunk_size, dim, 0 /*Mmax0*/, 0 /*Mmax*/);
    Distance distance(lvq_store.dim());

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    auto [start_i, end_i] = lvq_store.AddVec(std::move(iter));
    EXPECT_EQ(start_i, 0u);
    EXPECT_EQ(end_i, vec_n);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `EXPECT_LT`

```
        float err = std::abs((dist1 - dist2) / dist1);
        EXPECT_LT(err, 1e-5);
        // EXPECT_EQ(dist1, dist2);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `EXPECT_NEAR`

```
        // EXPECT_EQ(dist1, dist2);
        // EXPECT_NEAR(dist1, dist2, 1e-5);
    }
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `end_i`

```
    auto iter = DenseVectorIter<float, LabelT>(vecs1.get(), dim, vec_n);
    auto [start_i, end_i] = lvq_store.AddVec(std::move(iter));
    EXPECT_EQ(...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `err`

```

        float err = std::abs((dist1 - dist2) / dist1);
        EXPECT_LT(err, 1e-5);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## F

### `F32IPTest`

```

float F32IPTest(const float *v1, const float *v2, size_t dim) {
    float res = 0;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `float`

```

float F32IPTest(const float *v1, const float *v2, size_t dim) {
    float res = 0;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## G

### `GetVec`

```
        QueryType lvq1 = lvq_store.MakeQuery(v2);
        StoreType lvq2 = lvq_store.GetVec(i);

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `generate`

```

    // generate a random vector of float
    std::default_random_engine rng;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `get`

```

    auto iter = DenseVectorIter<float, LabelT>(vecs1.get(), dim, vec_n);
    auto [start_i, end_i] = lvq_store.AddVec(std::move(iter));
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## H

### `hnsw_common`

```
import :vec_store_type;
import :hnsw_common;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :dist_func_ip;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_dist_func2;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_dist_func2;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `int`

```
TEST_F(DistFuncTest2, test2) {
    using LabelT = int;
    using VecStoreType = LVQIPVecStoreType<float, int8_t>;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `int8_t`

```
    using LabelT = int;
    using VecStoreType = LVQIPVecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `iter`

```

    auto iter = DenseVectorIter<float, LabelT>(vecs1.get(), dim, vec_n);
    auto [start_i, end_i] = lvq_store.AddVec(std::move(iter));
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `LVQIPVecStoreType`

```
    using LabelT = int;
    using VecStoreType = LVQIPVecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `LabelT`

```
TEST_F(DistFuncTest2, test2) {
    using LabelT = int;
    using VecStoreType = LVQIPVecStoreType<float, int8_t>;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `lvq1`

```

        QueryType lvq1 = lvq_store.MakeQuery(v2);
        StoreType lvq2 = lvq_store.GetVec(i);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `lvq2`

```
        QueryType lvq1 = lvq_store.MakeQuery(v2);
        StoreType lvq2 = lvq_store.GetVec(i);

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `lvq_store`

```

    auto lvq_store = DataStore::Make(vec_n, max_chunk_size, dim, 0 /*Mmax0*/, 0 /*Mmax*/);
    Distance distance(lvq_store.dim());
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## M

### `Make`

```

    auto lvq_store = DataStore::Make(vec_n, max_chunk_size, dim, 0 /*Mmax0*/, 0 /*Mmax*/);
    Distance distance(lvq_store.dim());
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `MakeQuery`

```

        QueryType lvq1 = lvq_store.MakeQuery(v2);
        StoreType lvq2 = lvq_store.GetVec(i);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `Mmax`

```

    auto lvq_store = DataStore::Make(vec_n, max_chunk_size, dim, 0 /*Mmax0*/, 0 /*Mmax*/);
    Distance distance(lvq_store.dim());
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `Mmax0`

```

    auto lvq_store = DataStore::Make(vec_n, max_chunk_size, dim, 0 /*Mmax0*/, 0 /*Mmax*/);
    Distance distance(lvq_store.dim());
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `make_unique`

```

    auto vecs1 = std::make_unique<float[]>(dim * vec_n);
    auto vecs2 = std::make_unique<float[]>(dim * vec_n);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `max_chunk_size`

```
    size_t vec_n = 8192;
    size_t max_chunk_size = 1;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `mean`

```
            const auto *c2 = lvq2->compress_vec_;
            const auto *mean = vec_store_meta.mean();
            auto scale1 = lvq1->scale_;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `move`

```
    auto iter = DenseVectorIter<float, LabelT>(vecs1.get(), dim, vec_n);
    auto [start_i, end_i] = lvq_store.AddVec(std::move(iter));
    EXPECT_EQ(...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `public`

```

class DistFuncTest2 : public BaseTest {};

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## Q

### `QueryType`

```
    using StoreType = typename VecStoreType::StoreType;
    using QueryType = typename VecStoreType::QueryType;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `qv1`

```

        std::vector<float> qv1(dim);
        std::vector<float> qv2(dim);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `qv2`

```
        std::vector<float> qv1(dim);
        std::vector<float> qv2(dim);
        {
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## R

### `random`

```

    // generate a random vector of float
    std::default_random_engine rng;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `return`

```
    }
    return -res;
}
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `rng`

```
    // generate a random vector of float
    std::default_random_engine rng;
    std::uniform_real_distribution<float> dist(0, 1);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `StoreType`

```
    using LabelT = int;
    using VecStoreType = LVQIPVecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `scale1`

```
            const auto *mean = vec_store_meta.mean();
            auto scale1 = lvq1->scale_;
            auto bias1 = lvq1->bias_;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `scale2`

```
            auto bias1 = lvq1->bias_;
            auto scale2 = lvq2->scale_;
            auto bias2 = lvq2->bias_;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `scale_`

```
            const auto *mean = vec_store_meta.mean();
            auto scale1 = lvq1->scale_;
            auto bias1 = lvq1->bias_;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `size_t`

```

float F32IPTest(const float *v1, const float *v2, size_t dim) {
    float res = 0;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `start_i`

```
    auto iter = DenseVectorIter<float, LabelT>(vecs1.get(), dim, vec_n);
    auto [start_i, end_i] = lvq_store.AddVec(std::move(iter));
    EXPECT_EQ(...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(DistFuncTest2, test2) {
    using LabelT = int;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `test2`

```

TEST_F(DistFuncTest2, test2) {
    using LabelT = int;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `test_dist_func2`

```

module infinity_core:ut.test_dist_func2;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `typename`

```
    using DataStore = DataStore<VecStoreType, LabelT>;
    using Distance = typename VecStoreType::Distance;
    using StoreType = typename VecStoreTy...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `uniform_real_distribution`

```
    std::default_random_engine rng;
    std::uniform_real_distribution<float> dist(0, 1);
    for (size_t i = 0; i < vec_n; ++i) {
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## V

### `VecStoreType`

```
    using LabelT = int;
    using VecStoreType = LVQIPVecStoreType<float, int8_t>;
    using DataStore = DataStore<VecStoreType, LabelT>;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `vec_n`

```
    size_t dim = 128;
    size_t vec_n = 8192;
    size_t max_chunk_size = 1;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `vec_store_meta`

```

        const auto &vec_store_meta = lvq_store.vec_store_meta();
        float dist1 = distance(lvq1, i, lvq_store);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `vec_store_type`

```
import :data_store;
import :vec_store_type;
import :hnsw_common;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `vecs1`

```

    auto vecs1 = std::make_unique<float[]>(dim * vec_n);
    auto vecs2 = std::make_unique<float[]>(dim * vec_n);
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `vecs2`

```
    auto vecs1 = std::make_unique<float[]>(dim * vec_n);
    auto vecs2 = std::make_unique<float[]>(dim * vec_n);

```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `vector`

```

    // generate a random vector of float
    std::default_random_engine rng;
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_dist_func2_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
