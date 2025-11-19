# Keywords Index: test_hnsw_bitmask_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_hnsw_bitmask_ut.cpp`
**Total Keywords:** 128

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `auto`

```
    int ef_construction = 200;
    auto hnsw_index = Hnsw::Make(base_embedding_count, max_chunk_n, dimension, M, ef_construction);

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `BaseTest`

```

class HnswAlgBitmaskTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `Bitmask`

```

class HnswAlgBitmaskTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `BitmaskFilter`

```
    {
        BitmaskFilter<LabelT> filter(*p_bitmask);
        auto result = hnsw_index->KnnSearchSorted(query_embedding.get(), top_k, filter, search...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `base_embedding`

```
    i64 top_k = 4;
    i64 base_embedding_count = 4;
    int max_chunk_n = 1;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `base_embedding_count`

```
    i64 top_k = 4;
    i64 base_embedding_count = 4;
    int max_chunk_n = 1;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :roaring_bitmap;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `class`

```

class HnswAlgBitmaskTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `constexpr`

```
public:
    static constexpr float error = 1e-4;
};
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## D

### `DenseVectorIter`

```

    auto iter = DenseVectorIter<f32, LabelT>(base_embedding.get(), dimension, base_embedding_count);
    hnsw_index->InsertVecs(std::move(iter));
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `data_store`

```
import :roaring_bitmap;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `dimension`

```
TEST_F(HnswAlgBitmaskTest, test1) {
    i64 dimension = 4;
    i64 top_k = 4;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `dist_func_ip`

```
import :dist_func_l2;
import :dist_func_ip;
import :hnsw_alg;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `dist_func_l2`

```
import :vec_store_type;
import :dist_func_l2;
import :dist_func_ip;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `distance_array`

```

    std::vector<f32> distance_array(top_k);
    std::vector<u64> id_array(top_k);
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## E

### `EXPECT_NEAR`

```

        EXPECT_NEAR(result[0].first, 0, error);
        EXPECT_NEAR(result[0].second, 0, error);
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `ef_`

```
    int M = 16;
    int ef_construction = 200;
    auto hnsw_index = Hnsw::Make(base_embedding_count, max_chunk_n, dimension, M, ef_construction);
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `ef_construction`

```
    int M = 16;
    int ef_construction = 200;
    auto hnsw_index = Hnsw::Make(base_embedding_count, max_chunk_n, dimension, M, ef_construction);
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `error`

```
public:
    static constexpr float error = 1e-4;
};
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## F

### `f32`

```
    int max_chunk_n = 1;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);
    std:...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `filter`

```
import :hnsw_alg;
import :knn_filter;
import :hnsw_common;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `first`

```

        EXPECT_NEAR(result[0].first, 0, error);
        EXPECT_NEAR(result[0].second, 0, error);
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `float`

```
public:
    static constexpr float error = 1e-4;
};
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## G

### `get`

```

    auto iter = DenseVectorIter<f32, LabelT>(base_embedding.get(), dimension, base_embedding_count);
    hnsw_index->InsertVecs(std::move(iter));
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## H

### `Hnsw`

```

class HnswAlgBitmaskTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `HnswAlgBitmaskTest`

```

class HnswAlgBitmaskTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `hnsw_alg`

```
import :dist_func_ip;
import :hnsw_alg;
import :knn_filter;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `hnsw_common`

```
import :knn_filter;
import :hnsw_common;

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `hnsw_index`

```
    int ef_construction = 200;
    auto hnsw_index = Hnsw::Make(base_embedding_count, max_chunk_n, dimension, M, ef_construction);

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `InsertVecs`

```
    auto iter = DenseVectorIter<f32, LabelT>(base_embedding.get(), dimension, base_embedding_count);
    hnsw_index->InsertVecs(std::move(iter));

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `i64`

```
TEST_F(HnswAlgBitmaskTest, test1) {
    i64 dimension = 4;
    i64 top_k = 4;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `id_array`

```
    std::vector<f32> distance_array(top_k);
    std::vector<u64> id_array(top_k);
    KnnSearchOption search_option{.ef_ = 2ul * top_k};
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :roaring_bitmap;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_hnsw_bitmask;

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_hnsw_bitmask;

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `int`

```
    i64 base_embedding_count = 4;
    int max_chunk_n = 1;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `iter`

```

    auto iter = DenseVectorIter<f32, LabelT>(base_embedding.get(), dimension, base_embedding_count);
    hnsw_index->InsertVecs(std::move(iter));
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `KnnHnsw`

```
    using LabelT = u64;
    using Hnsw = KnnHnsw<LVQL2VecStoreType<f32, i8>, LabelT>;
    int M = 16;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `KnnSearchOption`

```
    std::vector<u64> id_array(top_k);
    KnnSearchOption search_option{.ef_ = 2ul * top_k};
    {
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `KnnSearchSorted`

```
    {
        auto result = hnsw_index->KnnSearchSorted(query_embedding.get(), top_k, search_option);

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `knn_filter`

```
import :hnsw_alg;
import :knn_filter;
import :hnsw_common;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `LVQL2VecStoreType`

```
    using LabelT = u64;
    using Hnsw = KnnHnsw<LVQL2VecStoreType<f32, i8>, LabelT>;
    int M = 16;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `LabelT`

```

    using LabelT = u64;
    using Hnsw = KnnHnsw<LVQL2VecStoreType<f32, i8>, LabelT>;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## M

### `Make`

```
    int ef_construction = 200;
    auto hnsw_index = Hnsw::Make(base_embedding_count, max_chunk_n, dimension, M, ef_construction);

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `MakeSharedAllTrue`

```

    auto p_bitmask = Bitmask::MakeSharedAllTrue(base_embedding_count);
    p_bitmask->SetFalse(1);
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `make_unique`

```
    int max_chunk_n = 1;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);
    std:...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `max_chunk_n`

```
    i64 base_embedding_count = 4;
    int max_chunk_n = 1;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `move`

```
    auto iter = DenseVectorIter<f32, LabelT>(base_embedding.get(), dimension, base_embedding_count);
    hnsw_index->InsertVecs(std::move(iter));

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## P

### `p_bitmask`

```

    auto p_bitmask = Bitmask::MakeSharedAllTrue(base_embedding_count);
    p_bitmask->SetFalse(1);
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `public`

```

class HnswAlgBitmaskTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## Q

### `query_embedding`

```
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);
    std::unique_ptr<f32[]> query_...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## R

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `result`

```
    {
        auto result = hnsw_index->KnnSearchSorted(query_embedding.get(), top_k, search_option);

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :ut.base_test;
import :roaring_bitmap;
import :data_store;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `SetFalse`

```
    auto p_bitmask = Bitmask::MakeSharedAllTrue(base_embedding_count);
    p_bitmask->SetFalse(1);
    --top_k;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `search_option`

```
    std::vector<u64> id_array(top_k);
    KnnSearchOption search_option{.ef_ = 2ul * top_k};
    {
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `second`

```
        EXPECT_NEAR(result[0].first, 0, error);
        EXPECT_NEAR(result[0].second, 0, error);

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `sizeof`

```
    int max_chunk_n = 1;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);
    std:...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `static`

```
public:
    static constexpr float error = 1e-4;
};
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `std`

```
    int max_chunk_n = 1;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);
    std:...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(HnswAlgBitmaskTest, test1) {
    i64 dimension = 4;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `test1`

```

TEST_F(HnswAlgBitmaskTest, test1) {
    i64 dimension = 4;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `test_hnsw_bitmask`

```

module infinity_core:ut.test_hnsw_bitmask;

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `top_k`

```
    i64 dimension = 4;
    i64 top_k = 4;
    i64 base_embedding_count = 4;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `u64`

```

    using LabelT = u64;
    using Hnsw = KnnHnsw<LVQL2VecStoreType<f32, i8>, LabelT>;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `unique_ptr`

```
    int max_chunk_n = 1;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);
    std:...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `vec_store_type`

```
import :data_store;
import :vec_store_type;
import :dist_func_l2;
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `vector`

```

    std::vector<f32> distance_array(top_k);
    std::vector<u64> id_array(top_k);
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](test_hnsw_bitmask_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
