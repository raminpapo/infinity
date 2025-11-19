# Keywords Index: test_lsg_build_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_lsg_build_ut.cpp`
**Total Keywords:** 193

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `ASSERT_GE`

```
        printf("i: %zu, avg: %f, avg_gt: %f\n", i, avg[i], avg_gt[i]);
        ASSERT_GE(avg[i], avg_gt[i]);
    }
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
   ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `avg`

```

TEST_F(LSGBuildTest, test_avg) {
    element_size = 128;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `avg_gt`

```

    auto avg_gt = std::make_unique<float[]>(element_size);
    {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `BaseTest`

```

class LSGBuildTest : public BaseTest {
protected:
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :hnsw_lsg_builder;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `begin`

```
        }
        std::sort(res.begin(), res.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
        if (res.empty()) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `block_size`

```
        ef_construction = 200;
        block_size = 128;
        dim = 128;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `build_type`

```
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kLSG;
        lsg_config = LSGConfig();
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `ColumnDef`

```

    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `ConstraintType`

```
        auto data_type = std::make_shared<DataType>(LogicalType::kEmbedding, embeddingInfo);
        return std::make_shared<ColumnDef>(0, data_type, ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `class`

```

class LSGBuildTest : public BaseTest {
protected:
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `col_name`

```
        filename = "filename";
        column_names = {"col_name"};
        metric_type = MetricType::kMetricL2;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `column_def`

```

import column_def;
import embedding_info;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `column_names`

```
        filename = "filename";
        column_names = {"col_name"};
        metric_type = MetricType::kMetricL2;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `const`

```
        M = 8;
        ef_construction = 200;
        block_size = 128;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `continue`

```
        if (res.empty()) {
            continue;
        }
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `correct`

```

    u32 correct_count = 0;
    i32 topk = 1;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `correct_count`

```

    u32 correct_count = 0;
    i32 topk = 1;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `correct_rate`

```
    }
    float correct_rate = float(correct_count) / element_size;
    printf("correct rate: %f\n", correct_rate);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## D

### `DataType`

```
    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
   ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `DenseVectorIter`

```

    auto iter = DenseVectorIter<f32, LabelT>(data.get(), dim, element_size);

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `d_ptr`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw() {
        return std::make_shared<
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `data`

```
import embedding_info;
import data_type;
import logical_type;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `data_type`

```
import embedding_info;
import data_type;
import logical_type;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `decltype`

```
    lsg_builder.InsertSampleVec(iter);
    lsg_builder.InsertLSAvg<decltype(iter)>(std::move(iter), element_size);
    auto avg = lsg_builder.avg();
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `diff`

```
                for (size_t k = 0; k < dim; ++k) {
                    float diff = v[k] - v2[k];
                    sum += diff * diff;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `dim`

```
        block_size = 128;
        dim = 128;
        element_size = 8192;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `distance`

```
        size_t ls_k = std::min(lsg_config->ls_k_, element_size);
        auto distances = std::make_unique<float[]>(element_size);
        for (size_t...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `distance_sum`

```
            std::sort(distances.get(), distances.get() + element_size);
            float distance_sum = 0;
            for (size_t j = 0; j < ls_k; +...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `distances`

```
        size_t ls_k = std::min(lsg_config->ls_k_, element_size);
        auto distances = std::make_unique<float[]>(element_size);
        for (size_t...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `distrib_real`

```
    rng.seed(0);
    std::uniform_real_distribution<float> distrib_real;
    for (size_t i = 0; i < dim * element_size; ++i) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## E

### `EmbeddingDataType`

```
    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
   ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `EmbeddingInfo`

```
    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
   ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `ef_`

```
        M = 8;
        ef_construction = 200;
        block_size = 128;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `ef_construction`

```
        M = 8;
        ef_construction = 200;
        block_size = 128;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `element_size`

```
        dim = 128;
        element_size = 8192;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `embedding_info`

```
import column_def;
import embedding_info;
import data_type;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `empty`

```
        std::sort(res.begin(), res.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
        if (res.empty()) {
            cont...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `encode_type`

```
        metric_type = MetricType::kMetricL2;
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kLSG;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `end`

```
        }
        std::sort(res.begin(), res.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
        if (res.empty()) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## F

### `f32`

```

    auto iter = DenseVectorIter<f32, LabelT>(data.get(), dim, element_size);

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `filename`

```
        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
        column_names = {"col_name"};
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `first`

```
        }
        std::sort(res.begin(), res.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
        if (res.empty()) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `float`

```

    auto data = std::make_unique<float[]>(dim * element_size);
    std::mt19937 rng;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## G

### `GetLabel`

```
        for (size_t i = 0; i < result_n; ++i) {
            res[i] = {d_ptr[i], hnsw_handler->GetLabel<LabelT>(v_ptr[i])};
        }
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `get`

```

    auto iter = DenseVectorIter<f32, LabelT>(data.get(), dim, element_size);

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## H

### `HnswBuildType`

```
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kLSG;
        lsg_config = LSGConfig();
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `HnswEncodeType`

```
        metric_type = MetricType::kMetricL2;
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kLSG;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `HnswHandlerPtr`

```
        const float *query = data.get() + i * dim;
        HnswHandlerPtr hnsw_handler = hnsw_index->get();
        auto [result_n, d_ptr, v_ptr] = hn...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `HnswIndexInMem`

```

    auto hnsw_index = HnswIndexInMem::Make(index_hnsw.get(), column_def);
    hnsw_index->InsertSampleVecs(iter);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `HnswLSGBuilder`

```

    HnswLSGBuilder<f32, f32> lsg_builder(index_hnsw.get(), column_def);

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `hnsw_alg`

```
import :infinity_exception;
import :hnsw_alg;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `hnsw_common`

```
import :index_hnsw;
import :hnsw_common;
import :index_base;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `hnsw_handler`

```
import :index_base;
import :hnsw_handler;
import :infinity_exception;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `hnsw_index`

```

    auto hnsw_index = HnswIndexInMem::Make(index_hnsw.get(), column_def);
    hnsw_index->InsertSampleVecs(iter);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `hnsw_lsg_builder`

```
import :ut.base_test;
import :hnsw_lsg_builder;
import :index_hnsw;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `IndexHnsw`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw() {
        return std::make_shared<
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `InsertLSAvg`

```
    lsg_builder.InsertSampleVec(iter);
    lsg_builder.InsertLSAvg<decltype(iter)>(std::move(iter), element_size);
    auto avg = lsg_builder.avg();
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `InsertSampleVec`

```

    lsg_builder.InsertSampleVec(iter);
    lsg_builder.InsertLSAvg<decltype(iter)>(std::move(iter), element_size);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `InsertSampleVecs`

```
    auto hnsw_index = HnswIndexInMem::Make(index_hnsw.get(), column_def);
    hnsw_index->InsertSampleVecs(iter);
    hnsw_index->InsertLSAvg(iter, el...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `InsertVecs`

```
    hnsw_index->SetLSGParam();
    hnsw_index->InsertVecs(std::move(iter), kDefaultHnswInsertConfig);

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `i32`

```
    u32 correct_count = 0;
    i32 topk = 1;
    KnnSearchOption search_option{.ef_ = size_t(topk) * 10};
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :hnsw_lsg_builder;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `index_base`

```
import :hnsw_common;
import :index_base;
import :hnsw_handler;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `index_hnsw`

```
import :hnsw_lsg_builder;
import :index_hnsw;
import :hnsw_common;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `index_name`

```

        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_lsg_build;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_lsg_build;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `infinity_exception`

```
import :hnsw_handler;
import :infinity_exception;
import :hnsw_alg;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `iter`

```

    auto iter = DenseVectorIter<f32, LabelT>(data.get(), dim, element_size);

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `KnnSearchOption`

```
    i32 topk = 1;
    KnnSearchOption search_option{.ef_ = size_t(topk) * 10};
    for (size_t i = 0; i < element_size; ++i) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `LSGBuildTest`

```

class LSGBuildTest : public BaseTest {
protected:
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `LSGConfig`

```
        build_type = HnswBuildType::kLSG;
        lsg_config = LSGConfig();
    }
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `LabelT`

```

    using LabelT = u32;
};
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `LogicalType`

```
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
        auto data_type = std::make_shared<DataType>(...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `label`

```
        }
        LabelT label = res[0].second;
        if (label == static_cast<LabelT>(i)) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `ls_k`

```
    {
        size_t ls_k = std::min(lsg_config->ls_k_, element_size);
        auto distances = std::make_unique<float[]>(element_size);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `ls_k_`

```
    {
        size_t ls_k = std::min(lsg_config->ls_k_, element_size);
        auto distances = std::make_unique<float[]>(element_size);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `lsg_builder`

```
import :ut.base_test;
import :hnsw_lsg_builder;
import :index_hnsw;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `lsg_config`

```
        build_type = HnswBuildType::kLSG;
        lsg_config = LSGConfig();
    }
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## M

### `Make`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw() {
        return std::make_shared<
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `MakeColumnDef`

```

    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `MakeIndexHnsw`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw() {
        return std::make_shared<
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `MetricType`

```
        column_names = {"col_name"};
        metric_type = MetricType::kMetricL2;
        encode_type = HnswEncodeType::kPlain;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `make_shared`

```

        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `make_unique`

```

    auto data = std::make_unique<float[]>(dim * element_size);
    std::mt19937 rng;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `metric_type`

```
        column_names = {"col_name"};
        metric_type = MetricType::kMetricL2;
        encode_type = HnswEncodeType::kPlain;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `min`

```
    {
        size_t ls_k = std::min(lsg_config->ls_k_, element_size);
        auto distances = std::make_unique<float[]>(element_size);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `move`

```
    lsg_builder.InsertSampleVec(iter);
    lsg_builder.InsertLSAvg<decltype(iter)>(std::move(iter), element_size);
    auto avg = lsg_builder.avg();
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `mt19937`

```
    auto data = std::make_unique<float[]>(dim * element_size);
    std::mt19937 rng;
    rng.seed(0);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `nullptr`

```
        return std::make_shared<
            IndexHnsw>(index_name, nullptr, filename, column_names, metric_type, encode_type, build_type, M, ef_const...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `optional`

```
    HnswBuildType build_type;
    std::optional<LSGConfig> lsg_config;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `override`

```
protected:
    void SetUp() override {
        M = 8;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## P

### `pair`

```
        auto [result_n, d_ptr, v_ptr] = hnsw_handler->SearchIndex<float, LabelT>(query, topk, search_option);
        std::vector<std::pair<f32, Label...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `printf`

```
    for (std::size_t i = 0; i < element_size; ++i) {
        printf("i: %zu, avg: %f, avg_gt: %f\n", i, avg[i], avg_gt[i]);
        ASSERT_GE(avg[i], ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `protected`

```
class LSGBuildTest : public BaseTest {
protected:
    void SetUp() override {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `public`

```

class LSGBuildTest : public BaseTest {
protected:
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## Q

### `query`

```
    for (size_t i = 0; i < element_size; ++i) {
        const float *query = data.get() + i * dim;
        HnswHandlerPtr hnsw_handler = hnsw_index->g...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## R

### `rate`

```
    }
    float correct_rate = float(correct_count) / element_size;
    printf("correct rate: %f\n", correct_rate);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `result_n`

```
        HnswHandlerPtr hnsw_handler = hnsw_index->get();
        auto [result_n, d_ptr, v_ptr] = hnsw_handler->SearchIndex<float, LabelT>(query, topk,...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `return`

```
    std::shared_ptr<IndexHnsw> MakeIndexHnsw() {
        return std::make_shared<
            IndexHnsw>(index_name, nullptr, filename, column_names, ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `rng`

```
    auto data = std::make_unique<float[]>(dim * element_size);
    std::mt19937 rng;
    rng.seed(0);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## S

### `SearchIndex`

```
        HnswHandlerPtr hnsw_handler = hnsw_index->get();
        auto [result_n, d_ptr, v_ptr] = hnsw_handler->SearchIndex<float, LabelT>(query, topk,...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `SetLSGParam`

```
    hnsw_index->InsertLSAvg(iter, element_size);
    hnsw_index->SetLSGParam();
    hnsw_index->InsertVecs(std::move(iter), kDefaultHnswInsertConfig);
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        M = 8;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `sample_ratio_`

```
    element_size = 128;
    lsg_config->sample_ratio_ = 0.1;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `search_option`

```
    i32 topk = 1;
    KnnSearchOption search_option{.ef_ = size_t(topk) * 10};
    for (size_t i = 0; i < element_size; ++i) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `second`

```
        }
        LabelT label = res[0].second;
        if (label == static_cast<LabelT>(i)) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `seed`

```
    std::mt19937 rng;
    rng.seed(0);
    std::uniform_real_distribution<float> distrib_real;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `set`

```
        auto data_type = std::make_shared<DataType>(LogicalType::kEmbedding, embeddingInfo);
        return std::make_shared<ColumnDef>(0, data_type, ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw() {
        return std::make_shared<
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `size_t`

```
protected:
    size_t M;
    size_t ef_construction;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `sort`

```
            }
            std::sort(distances.get(), distances.get() + element_size);
            float distance_sum = 0;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `sqrt`

```
                }
                // float distance = std::sqrt(sum);
                // distances[j] = distance;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `static_cast`

```
        LabelT label = res[0].second;
        if (label == static_cast<LabelT>(i)) {
            correct_count++;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `std`

```

        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `string`

```

        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `sum`

```
                const float *v2 = data.get() + j * dim;
                float sum = 0;
                for (size_t k = 0; k < dim; ++k) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(LSGBuildTest, test_avg) {
    element_size = 128;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `test1`

```

TEST_F(LSGBuildTest, test1) {
    dim = 16;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `test_avg`

```

TEST_F(LSGBuildTest, test_avg) {
    element_size = 128;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `test_lsg_build`

```

module infinity_core:ut.test_lsg_build;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `topk`

```
    u32 correct_count = 0;
    i32 topk = 1;
    KnnSearchOption search_option{.ef_ = size_t(topk) * 10};
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `u32`

```

    using LabelT = u32;
};
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `uniform_real_distribution`

```
    rng.seed(0);
    std::uniform_real_distribution<float> distrib_real;
    for (size_t i = 0; i < dim * element_size; ++i) {
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `v_ptr`

```
        HnswHandlerPtr hnsw_handler = hnsw_index->get();
        auto [result_n, d_ptr, v_ptr] = hnsw_handler->SearchIndex<float, LabelT>(query, topk,...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `vector`

```
    std::string filename;
    std::vector<std::string> column_names;
    MetricType metric_type;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() override {
        M = 8;
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_lsg_build_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
