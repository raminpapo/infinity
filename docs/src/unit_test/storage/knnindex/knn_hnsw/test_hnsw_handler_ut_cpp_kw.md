# Keywords Index: test_hnsw_handler_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_hnsw_handler_ut.cpp`
**Total Keywords:** 279

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `assert`

```
        bool success = starve.compare_exchange_strong(old, true);
        assert(success);
        auto ret = std::unique_lock(opt_mtx);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `atomic`

```

    std::atomic<int> total = 0;
    std::atomic<int> res = 0;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `auto`

```
    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
   ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `BaseTest`

```

class HnswHandlerTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `Build`

```
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kPlain;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `begin`

```
            }
            std::sort(result.begin(), result.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
            if (res...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `bin`

```

        filepath = save_dir_ + "/test_hnsw.bin";

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `bool`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `break`

```
                        if (j >= end_i) {
                            break;
                        }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `buffer`

```
        }
        auto buffer = std::make_unique<char[]>(file_size);
        file_handle->Read(buffer.get(), file_size);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `build`

```
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kPlain;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `build_type`

```
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kPlain;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `Check`

```
    void SearchHnswHandler(HnswHandler *hnsw_handler) {
        hnsw_handler->Check();

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `ColumnDef`

```

    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `CompressToLVQ`

```

        hnsw_handler->CompressToLVQ();

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `ConstraintType`

```
        auto data_type = std::make_shared<DataType>(LogicalType::kEmbedding, embeddingInfo);
        return std::make_shared<ColumnDef>(0, data_type, ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `char`

```
    using LabelT = u32;
    using QueryDataType = unsigned char;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `chunk_size`

```
        ef_construction = 200;
        chunk_size = 128;
        max_chunk_n = 16;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `clang`

```
import :index_base;
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `class`

```

class HnswHandlerTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `col_name`

```
        filename = "filename";
        column_names = {"col_name"};
        metric_type = MetricType::kMetricL2;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `column_def`

```

import column_def;
import embedding_info;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `column_names`

```
        filename = "filename";
        column_names = {"col_name"};
        metric_type = MetricType::kMetricL2;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `compare_exchange_strong`

```
        bool old = false;
        bool success = starve.compare_exchange_strong(old, true);
        assert(success);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `compress`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `config`

```
            auto w_lck = UniqueOptLck();
            HnswInsertConfig config;
            config.optimize_ = true;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `const`

```
        M = 8;
        ef_construction = 200;
        chunk_size = 128;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `continue`

```
            if (result.empty()) {
                continue;
            }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `correct`

```

        int correct = 0;
        for (size_t i = 0; i < element_size; ++i) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `correct_rate`

```
        }
        float correct_rate = float(correct) / element_size;
        std::printf("correct rate: %f\n", correct_rate);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## D

### `DataType`

```
    using LabelT = u32;
    using QueryDataType = unsigned char;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `DenseVectorIter`

```
        auto hnsw_handler = HnswHandler::Make(index_hnsw.get(), column_def);
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, eleme...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `d_ptr`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `data`

```
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
#pragma clang diagnostic pop
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `data_ptr`

```
#ifdef USE_MMAP
        unsigned char *data_ptr = nullptr;
        int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `data_store`

```
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
#pragma clang diagnostic pop
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `define`

```
        size_t file_size = VirtualStore::GetFileSize(filepath);
#define USE_MMAP
#ifdef USE_MMAP
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `diagnostic`

```
import :index_base;
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `dim`

```
    void SetUp() override {
        dim = 16;
        M = 8;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `dist_func_cos`

```
import :dist_func_ip;
import :dist_func_cos;
import :vec_store_type;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `dist_func_ip`

```
import :dist_func_l2;
import :dist_func_ip;
import :dist_func_cos;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `dist_func_l2`

```
#pragma clang diagnostic pop
import :dist_func_l2;
import :dist_func_ip;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `distrib_real`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
        data = std::make_unique<float[]>(dim * element_size);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## E

### `EXPECT_GE`

```
        std::printf("correct rate: %f\n", correct_rate);
        EXPECT_GE(correct_rate, 0.95);
    }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `EmbeddingDataType`

```
    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
   ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `EmbeddingInfo`

```
    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
   ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `ef_`

```
        M = 8;
        ef_construction = 200;
        chunk_size = 128;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `ef_construction`

```
        M = 8;
        ef_construction = 200;
        chunk_size = 128;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `element_size`

```
        max_chunk_n = 16;
        element_size = max_chunk_n * chunk_size;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `else`

```
        const char *ptr = reinterpret_cast<const char *>(data_ptr);
#else
        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccess...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `embedding_info`

```
import column_def;
import embedding_info;
import logical_type;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `emplace_back`

```
            for (int i = 0; i < 4; ++i) {
                worker_threads.emplace_back([&] {
                    while (true) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `empty`

```
            std::sort(result.begin(), result.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
            if (result.empty()) {...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `encode_type`

```
        metric_type = MetricType::kMetricL2;
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kPlain;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `end`

```
            }
            std::sort(result.begin(), result.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
            if (res...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `end_i`

```
    auto write_thread = std::thread([&] {
        i32 start_i = 0, end_i = 0;
        {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `endif`

```
        const char *ptr = buffer.get();
#endif
        hnsw_handler->LoadFromPtr(ptr, file_size);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## F

### `FileAccessMode`

```
        /// test save
        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `failed`

```
        if (ret < 0) {
            UnrecoverableError("mmap failed");
        }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `false`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `fetch_add`

```
                    while (true) {
                        i32 j = idx.fetch_add(1);
                        if (j >= end_i) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `file_size`

```
        auto hnsw_handler = HnswHandler::Make(index_hnsw.get(), column_def);
        size_t file_size = VirtualStore::GetFileSize(filepath);
        a...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `filename`

```
        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
        column_names = {"col_name"};
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `filepath`

```

        filepath = save_dir_ + "/test_hnsw.bin";

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `first`

```
            }
            std::sort(result.begin(), result.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
            if (res...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `float`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
        data = std::make_unique<float[]>(dim * element_size);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## G

### `GetFileSize`

```
        auto hnsw_handler = HnswHandler::Make(index_hnsw.get(), column_def);
        size_t file_size = VirtualStore::GetFileSize(filepath);
        a...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `GetFullTmpDir`

```
    std::string filepath;
    const std::string save_dir_ = GetFullTmpDir();
};
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `GetInfo`

```
        /// test interface
        auto [mem_usage, vec_num] = hnsw_handler->GetInfo();
        printf("hnsw_handler::GetInfo() -> %lu, %lu\n", (std::...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `GetLabel`

```
            for (size_t i = 0; i < result_n; ++i) {
                result[i] = {d_ptr[i], hnsw_handler->template GetLabel<LabelT>(v_ptr[i])};
       ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `GetSizeInBytes`

```
        printf("hnsw_handler::GetInfo() -> %lu, %lu\n", (std::size_t)mem_usage, (std::size_t)vec_num);
        printf("hnsw_handler::GetSizeInBytes() ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `get`

```
        for (size_t i = 0; i < element_size; ++i) {
            const float *query = data.get() + i * dim;
            auto [result_n, d_ptr, v_ptr] =...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## H

### `HnswBuildType`

```
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kPlain;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `HnswEncodeType`

```
        metric_type = MetricType::kMetricL2;
        encode_type = HnswEncodeType::kPlain;
        build_type = HnswBuildType::kPlain;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `HnswHandler`

```

class HnswHandlerTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `HnswHandlerTest`

```

class HnswHandlerTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `HnswInsertConfig`

```
            auto w_lck = UniqueOptLck();
            HnswInsertConfig config;
            config.optimize_ = true;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `hnsw_alg`

```
import :ut.base_test;
import :hnsw_alg;
import :hnsw_handler;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `hnsw_common`

```
import :vec_store_type;
import :hnsw_common;
import :infinity_exception;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `hnsw_handler`

```

module infinity_core:ut.test_hnsw_handler;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `IndexHnsw`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `InsertVecs`

```
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, element_size);
        hnsw_handler->InsertVecs(std::move(iter));

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `i32`

```
    auto write_thread = std::thread([&] {
        i32 start_i = 0, end_i = 0;
        {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `idx`

```

            std::atomic<i32> idx = start_i;
            std::vector<std::thread> worker_threads;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `ifdef`

```
#define USE_MMAP
#ifdef USE_MMAP
        unsigned char *data_ptr = nullptr;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `index`

```
import :hnsw_handler;
import :index_hnsw;
import :index_base;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `index_base`

```
import :index_hnsw;
import :index_base;
#pragma clang diagnostic push
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `index_hnsw`

```
import :hnsw_handler;
import :index_hnsw;
import :index_base;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `index_name`

```

        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_hnsw_handler;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_hnsw_handler;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `infinity_exception`

```
import :hnsw_common;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `insert_n`

```
            auto write_thread2 = std::thread([&] {
                size_t insert_n = element_size - element_size / 2;
                for (size_t i = ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `int`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `interface`

```

        /// test interface
        auto [mem_usage, vec_num] = hnsw_handler->GetInfo();
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `iter`

```
        auto hnsw_handler = HnswHandler::Make(index_hnsw.get(), column_def);
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, eleme...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## J

### `join`

```
            for (int i = 0; i < 4; ++i) {
                worker_threads[i].join();
            }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `KnnSearchOption`

```

        KnnSearchOption search_option{.ef_ = 10};

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `LabelT`

```
public:
    using LabelT = u32;
    using QueryDataType = unsigned char;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `LoadFromPtr`

```
        }
        hnsw_handler->LoadFromPtr(*file_handle, file_size);

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `LogicalType`

```
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
        auto data_type = std::make_shared<DataType>(...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `load`

```

    /// test load
    {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `logical_type`

```
import embedding_info;
import logical_type;
import internal_types;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## M

### `Make`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `MakeColumnDef`

```

    std::shared_ptr<ColumnDef> MakeColumnDef() {
        auto embeddingInfo = std::make_shared<EmbeddingInfo>(EmbeddingDataType::kElemFloat, dim);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `MakeIndexHnsw`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `MetricType`

```
        column_names = {"col_name"};
        metric_type = MetricType::kMetricL2;
        encode_type = HnswEncodeType::kPlain;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `MmapFile`

```
        unsigned char *data_ptr = nullptr;
        int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
        if (ret < 0) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `MunmapFile`

```
#ifdef USE_MMAP
        VirtualStore::MunmapFile(filepath);
#endif
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `make_shared`

```

        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `make_unique`

```
        std::uniform_real_distribution<float> distrib_real;
        data = std::make_unique<float[]>(dim * element_size);
        for (size_t i = 0; i...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `max_chunk_n`

```
        chunk_size = 128;
        max_chunk_n = 16;
        element_size = max_chunk_n * chunk_size;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `mem_usage`

```
        /// test interface
        auto [mem_usage, vec_num] = hnsw_handler->GetInfo();
        printf("hnsw_handler::GetInfo() -> %lu, %lu\n", (std::...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `memory`

```

TEST_F(HnswHandlerTest, test_memory) {
    auto index_hnsw = MakeIndexHnsw();
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `metric_type`

```
        column_names = {"col_name"};
        metric_type = MetricType::kMetricL2;
        encode_type = HnswEncodeType::kPlain;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `mmap`

```
    }
    /// load by mmap
    {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `move`

```
        auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, element_size);
        hnsw_handler->InsertVecs(std::move(iter));

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `mt19937`

```

        std::mt19937 rng;
        rng.seed(0);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `notify_all`

```
        starve.store(false);
        starve.notify_all();
        return ret;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `nullopt`

```
                                           chunk_size,
                                           std::nullopt);
    }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `nullptr`

```
        return std::make_unique<IndexHnsw>(index_name,
                                           nullptr,
                                           ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## O

### `Open`

```
        /// test save
        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `Optimize`

```
                        auto w_lck = UniqueOptLck();
                        hnsw_handler->Optimize();
                    }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `old`

```
    auto UniqueOptLck = [&]() {
        bool old = false;
        bool success = starve.compare_exchange_strong(old, true);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `opt_mtx`

```
    std::atomic<bool> starve = false;
    std::shared_mutex opt_mtx;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `optimize_`

```
            HnswInsertConfig config;
            config.optimize_ = true;
            std::tie(start_i, end_i) = hnsw_handler->StoreData<LabelT>(data....
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `override`

```

    void SetUp() override {
        dim = 16;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## P

### `pair`

```
            auto [result_n, d_ptr, v_ptr] = hnsw_handler->template SearchIndex<float, LabelT>(query, 1, search_option);
            std::vector<std::p...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `pop`

```
import :data_store;
#pragma clang diagnostic pop
import :dist_func_l2;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `pragma`

```
import :index_base;
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `printf`

```
        float correct_rate = float(correct) / element_size;
        std::printf("correct rate: %f\n", correct_rate);
        EXPECT_GE(correct_rate, 0...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `protected`

```

protected:
    size_t dim;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `ptr`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `public`

```

class HnswHandlerTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `push`

```
import :index_base;
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## Q

### `QueryDataType`

```
    using LabelT = u32;
    using QueryDataType = unsigned char;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `query`

```
        for (size_t i = 0; i < element_size; ++i) {
            const float *query = data.get() + i * dim;
            auto [result_n, d_ptr, v_ptr] =...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## R

### `Read`

```
        size_t file_size = VirtualStore::GetFileSize(filepath);
        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kRea...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `r_lck`

```
                        }
                        auto r_lck = SharedOptLck();
                        hnsw_handler->Build(j);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `rate`

```
        }
        float correct_rate = float(correct) / element_size;
        std::printf("correct rate: %f\n", correct_rate);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `read_threads`

```
    });
    std::vector<std::thread> read_threads;
    for (int j = 0; j < 4; ++j) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `reinterpret_cast`

```
        }
        const char *ptr = reinterpret_cast<const char *>(data_ptr);
#else
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `result`

```
            const float *query = data.get() + i * dim;
            auto [result_n, d_ptr, v_ptr] = hnsw_handler->template SearchIndex<float, LabelT>(q...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `result_n`

```
            const float *query = data.get() + i * dim;
            auto [result_n, d_ptr, v_ptr] = hnsw_handler->template SearchIndex<float, LabelT>(q...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `ret`

```
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : encode_type;
        return std::make_unique<IndexHnsw>(index_name,
       ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `return`

```
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : encode_type;
        return std::make_unique<IndexHnsw>(index_name,
       ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `rng`

```

        std::mt19937 rng;
        rng.seed(0);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## S

### `SaveToPtr`

```
        }
        hnsw_handler->SaveToPtr(*file_handle);
    }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `SearchHnswHandler`

```

    void SearchHnswHandler(HnswHandler *hnsw_handler) {
        hnsw_handler->Check();
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `SearchIndex`

```
            const float *query = data.get() + i * dim;
            auto [result_n, d_ptr, v_ptr] = hnsw_handler->template SearchIndex<float, LabelT>(q...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override {
        dim = 16;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `SharedOptLck`

```

    auto SharedOptLck = [&]() {
        if (starve.load()) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `StoreData`

```
            config.optimize_ = true;
            std::tie(start_i, end_i) = hnsw_handler->StoreData<LabelT>(data.get(), dim, element_size / 2);
      ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `save`

```

        filepath = save_dir_ + "/test_hnsw.bin";

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `save_dir_`

```

        filepath = save_dir_ + "/test_hnsw.bin";

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `search_option`

```

        KnnSearchOption search_option{.ef_ = 10};

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `second`

```
            }
            if (result[0].second == (LabelT)i) {
                ++correct;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `seed`

```
        std::mt19937 rng;
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `set`

```
        auto data_type = std::make_shared<DataType>(LogicalType::kEmbedding, embeddingInfo);
        return std::make_shared<ColumnDef>(0, data_type, ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `shared_lock`

```
        }
        return std::shared_lock(opt_mtx);
    };
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `shared_mutex`

```
    std::atomic<bool> starve = false;
    std::shared_mutex opt_mtx;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : enco...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `size_t`

```
        data = std::make_unique<float[]>(dim * element_size);
        for (size_t i = 0; i < dim * element_size; ++i) {
            data[i] = distrib_...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `sort`

```
            }
            std::sort(result.begin(), result.end(), [](const auto &a, const auto &b) { return a.first < b.first; });
            if (res...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `start_i`

```
    auto write_thread = std::thread([&] {
        i32 start_i = 0, end_i = 0;
        {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `starve`

```
    std::atomic<bool> stop = false;
    std::atomic<bool> starve = false;
    std::shared_mutex opt_mtx;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `status`

```
        /// test save
        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `std`

```

        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `stop`

```
    std::atomic<int> res = 0;
    std::atomic<bool> stop = false;
    std::atomic<bool> starve = false;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `store`

```
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
#pragma clang diagnostic pop
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `string`

```

        index_name = std::make_shared<std::string>("index_name");
        filename = "filename";
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `success`

```
        bool old = false;
        bool success = starve.compare_exchange_strong(old, true);
        assert(success);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(HnswHandlerTest, test_memory) {
    auto index_hnsw = MakeIndexHnsw();
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `template`

```
            const float *query = data.get() + i * dim;
            auto [result_n, d_ptr, v_ptr] = hnsw_handler->template SearchIndex<float, LabelT>(q...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `test_compress`

```

TEST_F(HnswHandlerTest, test_compress) {
    /// build in memory
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `test_hnsw`

```

module infinity_core:ut.test_hnsw_handler;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `test_hnsw_handler`

```

module infinity_core:ut.test_hnsw_handler;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `test_load`

```

TEST_F(HnswHandlerTest, test_load) {
    auto index_hnsw = MakeIndexHnsw();
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `test_memory`

```

TEST_F(HnswHandlerTest, test_memory) {
    auto index_hnsw = MakeIndexHnsw();
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `test_parallel`

```

TEST_F(HnswHandlerTest, test_parallel) {
    auto index_hnsw = MakeIndexHnsw();
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `thread`

```

    auto write_thread = std::thread([&] {
        i32 start_i = 0, end_i = 0;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `tie`

```
            config.optimize_ = true;
            std::tie(start_i, end_i) = hnsw_handler->StoreData<LabelT>(data.get(), dim, element_size / 2);
      ...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `tmp_encode_type`

```
    std::shared_ptr<IndexHnsw> MakeIndexHnsw(bool compress = false) {
        HnswEncodeType tmp_encode_type = compress ? HnswEncodeType::kLVQ : encod...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `total`

```

    std::atomic<int> total = 0;
    std::atomic<int> res = 0;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `true`

```
    {
        auto index_hnsw = MakeIndexHnsw(true);
        auto column_def = MakeColumnDef();
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## U

### `USE_MMAP`

```
        size_t file_size = VirtualStore::GetFileSize(filepath);
#define USE_MMAP
#ifdef USE_MMAP
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `UniqueOptLck`

```
#pragma clang diagnostic ignored "-Wunused-variable"
    auto UniqueOptLck = [&]() {
        bool old = false;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `u32`

```
public:
    using LabelT = u32;
    using QueryDataType = unsigned char;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `uniform_real_distribution`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
        data = std::make_unique<float[]>(dim * element_size);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `unique_lock`

```
        assert(success);
        auto ret = std::unique_lock(opt_mtx);
        starve.store(false);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<float[]> data = nullptr;
    std::string filepath;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `unsigned`

```
    using LabelT = u32;
    using QueryDataType = unsigned char;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `VirtualStore`

```
        /// test save
        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `v_ptr`

```
            const float *query = data.get() + i * dim;
            auto [result_n, d_ptr, v_ptr] = hnsw_handler->template SearchIndex<float, LabelT>(q...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `vec_num`

```
        /// test interface
        auto [mem_usage, vec_num] = hnsw_handler->GetInfo();
        printf("hnsw_handler::GetInfo() -> %lu, %lu\n", (std::...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `vec_store_type`

```
import :dist_func_cos;
import :vec_store_type;
import :hnsw_common;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `vector`

```
            auto [result_n, d_ptr, v_ptr] = hnsw_handler->template SearchIndex<float, LabelT>(query, 1, search_option);
            std::vector<std::p...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `void`

```

    void SetUp() override {
        dim = 16;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `w_lck`

```
        {
            auto w_lck = UniqueOptLck();
            HnswInsertConfig config;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `wait`

```
        if (starve.load()) {
            starve.wait(true);
        }
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `while`

```
                worker_threads.emplace_back([&] {
                    while (true) {
                        i32 j = idx.fetch_add(1);
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `worker_threads`

```
            std::atomic<i32> idx = start_i;
            std::vector<std::thread> worker_threads;
            for (int i = 0; i < 4; ++i) {
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `write_thread`

```

    auto write_thread = std::thread([&] {
        i32 start_i = 0, end_i = 0;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `write_thread2`

```
        {
            auto write_thread2 = std::thread([&] {
                size_t insert_n = element_size - element_size / 2;
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_handler_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
