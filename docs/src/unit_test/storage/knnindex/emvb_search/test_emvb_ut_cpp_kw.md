# Keywords Index: test_emvb_ut.cpp

**Source:** `src/unit_test/storage/knnindex/emvb_search/test_emvb_ut.cpp`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `AddEmbeddings`

```
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 embedding...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `auto`

```
    }
    const auto centroids_to_docid = std::make_unique<EMVBSharedVec<u32>[]>(centroid_num);
    for (u32 i = 0; i < centroid_num; ++i) {
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `BaseTest`

```

class EMVBTest : public BaseTest {};

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `centroid_id_assignments`

```
    }
    std::vector<u32> centroid_id_assignments(n_docs * embedding_in_one_doc);
    for (u32 i = 0; i < n_docs; ++i) {
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `centroid_num`

```
    constexpr u32 embedding_dimension = 128;
    constexpr u32 centroid_num = 8;
    constexpr u32 docs_in_one_centroid = 10;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `centroids_data`

```
    }
    std::vector<f32> centroids_data(centroid_num * embedding_dimension);
    for (u32 i = 0; i < centroid_num; ++i) {
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `centroids_to_docid`

```
    }
    const auto centroids_to_docid = std::make_unique<EMVBSharedVec<u32>[]>(centroid_num);
    for (u32 i = 0; i < centroid_num; ++i) {
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `class`

```
// namespace infinity {
// extern template class EMVBSharedVec<u32>;
// extern template class EMVBSearch<32>;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `const`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `constexpr`

```
TEST_F(EMVBTest, test_fakepq) {
    constexpr u32 embedding_dimension = 128;
    constexpr u32 centroid_num = 8;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## D

### `data`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `doc_ids`

```
    f32 thresh_query = 0.8;
    auto [n_result, scores, doc_ids] = emvb.GetQueryResult(query.data(), nprobe, thresh, n_doc_to_score, out_second_stage,...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `doc_lens`

```
    // std::uniform_real_distribution<f32> dis(-1024.0f, 1024.0f);
    std::vector<u32> doc_lens(n_docs, embedding_in_one_doc);
    std::vector<u32> d...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `doc_offsets`

```
    std::vector<u32> doc_lens(n_docs, embedding_in_one_doc);
    std::vector<u32> doc_offsets(n_docs);
    for (u32 i = 1; i < n_docs; ++i) {
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `docs_in_one_centroid`

```
    constexpr u32 centroid_num = 8;
    constexpr u32 docs_in_one_centroid = 10;
    constexpr u32 n_docs = centroid_num * docs_in_one_centroid;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## E

### `EMVBProductQuantizer`

```

class FakePQ final : public EMVBProductQuantizer {
public:
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `EMVBSearch`

```
// extern template class EMVBSharedVec<u32>;
// extern template class EMVBSearch<32>;
// extern template class EMVBSearch<64>;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `EMVBSharedVec`

```
// namespace infinity {
// extern template class EMVBSharedVec<u32>;
// extern template class EMVBSearch<32>;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `EMVBTest`

```

class EMVBTest : public BaseTest {};

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `EXPECT_EQ`

```
    auto [n_result, scores, doc_ids] = emvb.GetQueryResult(query.data(), nprobe, thresh, n_doc_to_score, out_second_stage, k, thresh_query);
    EXPEC...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
    for (u32 i = 0; i < n_result; ++i) {
        EXPECT_FLOAT_EQ(scores[i], 32.0f);
        EXPECT_EQ(doc_ids[i], 30 + i);
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `embedding_data`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `embedding_dimension`

```
TEST_F(EMVBTest, test_fakepq) {
    constexpr u32 embedding_dimension = 128;
    constexpr u32 centroid_num = 8;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `embedding_id`

```
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, u32 query_num) const override { return nullptr; }
    f32 GetSingleIPDistance(u32...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `embedding_in_one_doc`

```
    constexpr u32 n_docs = centroid_num * docs_in_one_centroid;
    constexpr u32 embedding_in_one_doc = 10;
    constexpr u32 FIXED_QUERY_TOKEN_NUM =...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `embedding_num`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `embedding_offset`

```
    void
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr) const o...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `emvb`

```

module infinity_core:ut.test_emvb;

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `emvb_product_quantization`

```
import :emvb_search;
import :emvb_product_quantization;
import :emvb_shared_vec;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `emvb_search`

```
import :infinity_exception;
import :emvb_search;
import :emvb_product_quantization;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `emvb_shared_vec`

```
import :emvb_product_quantization;
import :emvb_shared_vec;
import :local_file_handle;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `extern`

```
// namespace infinity {
// extern template class EMVBSharedVec<u32>;
// extern template class EMVBSearch<32>;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## F

### `FIXED_QUERY_TOKEN_NUM`

```
    constexpr u32 embedding_in_one_doc = 10;
    constexpr u32 FIXED_QUERY_TOKEN_NUM = 32;

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `FakePQ`

```

class FakePQ final : public EMVBProductQuantizer {
public:
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `f32`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `fake_pq`

```
    }
    FakePQ fake_pq;
    auto emvb = EMVBSearch<FIXED_QUERY_TOKEN_NUM>(embedding_dimension,
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `file_handler`

```
    }
    void Save(infinity::LocalFileHandle &file_handler) override {}
    void Load(infinity::LocalFileHandle &file_handler) override {}
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `fill_n`

```
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr) const override {...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `final`

```

class FakePQ final : public EMVBProductQuantizer {
public:
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## G

### `GetIPDistanceTable`

```
    void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) override {}
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `GetMultipleIPDistance`

```
    void
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr) const o...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `GetQueryResult`

```
    f32 thresh_query = 0.8;
    auto [n_result, scores, doc_ids] = emvb.GetQueryResult(query.data(), nprobe, thresh, n_doc_to_score, out_second_stage,...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `GetSingleIPDistance`

```
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, u32 query_num) const override { return nullptr; }
    f32 GetSingleIPDistance(u32...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `gen`

```
    // std::random_device rd;
    // std::mt19937 gen(rd());
    // std::uniform_real_distribution<f32> dis(-1024.0f, 1024.0f);
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `get`

```
                                                  centroids_data.data(),
                                                  centroids_to_docid.get(),
 ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_emvb;

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_emvb;

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import :emvb_search;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `ip_table`

```
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, u32 query_num) const override { return nullptr; }
    f32 GetSingleIPDistance(u32...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `iter_cnt`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `Load`

```
    void Save(infinity::LocalFileHandle &file_handler) override {}
    void Load(infinity::LocalFileHandle &file_handler) override {}
};
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `LocalFileHandle`

```
    }
    void Save(infinity::LocalFileHandle &file_handler) override {}
    void Load(infinity::LocalFileHandle &file_handler) override {}
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `local_file_handle`

```
import :emvb_shared_vec;
import :local_file_handle;

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## M

### `make_unique`

```
    }
    const auto centroids_to_docid = std::make_unique<EMVBSharedVec<u32>[]>(centroid_num);
    for (u32 i = 0; i < centroid_num; ++i) {
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `mt19937`

```
    // std::random_device rd;
    // std::mt19937 gen(rd());
    // std::uniform_real_distribution<f32> dis(-1024.0f, 1024.0f);
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## N

### `n_doc_to_score`

```
    f32 thresh = 0.5;
    u32 n_doc_to_score = 100;
    u32 out_second_stage = 50;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `n_docs`

```
    constexpr u32 docs_in_one_centroid = 10;
    constexpr u32 n_docs = centroid_num * docs_in_one_centroid;
    constexpr u32 embedding_in_one_doc = ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `n_result`

```
    f32 thresh_query = 0.8;
    auto [n_result, scores, doc_ids] = emvb.GetQueryResult(query.data(), nprobe, thresh, n_doc_to_score, out_second_stage,...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `namespace`

```

// namespace infinity {
// extern template class EMVBSharedVec<u32>;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `nprobe`

```
    }
    u32 nprobe = 1;
    f32 thresh = 0.5;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `nullptr`

```
    void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) override {}
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `out_second_stage`

```
    u32 n_doc_to_score = 100;
    u32 out_second_stage = 50;
    u32 k = 10;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `output_ptr`

```
    void
    GetMultipleIPDistance(u32 embedding_offset, u32 embedding_num, u32 query_id, u32 query_num, const f32 *ip_table, f32 *output_ptr) const o...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `override`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## P

### `PushBack`

```
        for (u32 j = 0; j < docs_in_one_centroid; ++j) {
            centroids_to_docid[i].PushBack(i * docs_in_one_centroid + j);
        }
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `public`

```

class FakePQ final : public EMVBProductQuantizer {
public:
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## Q

### `query`

```
    void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) override {}
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `query_data`

```
    void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) override {}
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `query_id`

```
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, u32 query_num) const override { return nullptr; }
    f32 GetSingleIPDistance(u32...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `query_num`

```
    void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) override {}
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## R

### `random_device`

```

    // std::random_device rd;
    // std::mt19937 gen(rd());
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `return`

```
    void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) override {}
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## S

### `Save`

```
    }
    void Save(infinity::LocalFileHandle &file_handler) override {}
    void Load(infinity::LocalFileHandle &file_handler) override {}
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `scores`

```
    f32 thresh_query = 0.8;
    auto [n_result, scores, doc_ids] = emvb.GetQueryResult(query.data(), nprobe, thresh, n_doc_to_score, out_second_stage,...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `sort`

```
    EXPECT_EQ(n_result, k);
    std::sort(doc_ids.get(), doc_ids.get() + n_result);
    for (u32 i = 0; i < n_result; ++i) {
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `std`

```
    void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) override {}
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(EMVBTest, test_fakepq) {
    constexpr u32 embedding_dimension = 128;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `Train`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `template`

```
// namespace infinity {
// extern template class EMVBSharedVec<u32>;
// extern template class EMVBSearch<32>;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `test_emvb`

```

module infinity_core:ut.test_emvb;

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `test_fakepq`

```

TEST_F(EMVBTest, test_fakepq) {
    constexpr u32 embedding_dimension = 128;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `thresh`

```
    u32 nprobe = 1;
    f32 thresh = 0.5;
    u32 n_doc_to_score = 100;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `thresh_query`

```
    u32 k = 10;
    f32 thresh_query = 0.8;
    auto [n_result, scores, doc_ids] = emvb.GetQueryResult(query.data(), nprobe, thresh, n_doc_to_score, o...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `u32`

```
// namespace infinity {
// extern template class EMVBSharedVec<u32>;
// extern template class EMVBSearch<32>;
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `uniform_real_distribution`

```
    // std::mt19937 gen(rd());
    // std::uniform_real_distribution<f32> dis(-1024.0f, 1024.0f);
    std::vector<u32> doc_lens(n_docs, embedding_in_o...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `unique_ptr`

```
    void AddEmbeddings(const f32 *embedding_data, u32 embedding_num) override {}
    std::unique_ptr<f32[]> GetIPDistanceTable(const f32 *query_data, ...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `vector`

```
    // std::uniform_real_distribution<f32> dis(-1024.0f, 1024.0f);
    std::vector<u32> doc_lens(n_docs, embedding_in_one_doc);
    std::vector<u32> d...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `void`

```
public:
    void Train(const f32 *embedding_data, u32 embedding_num, u32 iter_cnt) override {}
    void AddEmbeddings(const f32 *embedding_data, u32 e...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_emvb_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
