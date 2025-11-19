# Keywords Index: test_hnsw_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_hnsw_ut.cpp`
**Total Keywords:** 261

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `assert`

```
            bool success = starve.compare_exchange_strong(old, true);
            assert(success);
            auto ret = std::unique_lock(opt_mtx);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `atomic`

```

        std::atomic<bool> stop = false;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `auto`

```

        auto data = std::make_unique<float[]>(dim * element_size);
        for (int i = 0; i < dim * element_size; ++i) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `BaseTest`

```

class HnswAlgTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Build`

```
                            auto r_lck = SharedOptLck();
                            hnsw_index->Build(i);
                        }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `bin`

```

        std::string filepath = save_dir_ + "/test_hnsw.bin";
        {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `bool`

```

        std::atomic<bool> stop = false;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `break`

```
                            if (i >= end_i) {
                                break;
                            }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `buffer`

```
            }
            auto buffer = std::make_unique<char[]>(file_size);
            file_handle->Read(buffer.get(), file_size);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Check`

```
            // os.flush();
            hnsw_index->Check();

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `CompressToLVQ`

```
            }
            auto compress_hnsw = std::move(*hnsw_index).CompressToLVQ();
            {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `CompressedHnsw`

```

    template <typename Hnsw, typename CompressedHnsw>
    void TestCompress() {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `char`

```
#ifdef USE_MMAP
            unsigned char *data_ptr = nullptr;
            int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `chunk_size`

```
        int ef_construction = 200;
        int chunk_size = 128;
        int max_chunk_n = 10;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `clang`

```
import :hnsw_alg;
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `class`

```

class HnswAlgTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `compare_exchange_strong`

```
            bool old = false;
            bool success = starve.compare_exchange_strong(old, true);
            assert(success);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `compress_hnsw`

```
            }
            auto compress_hnsw = std::move(*hnsw_index).CompressToLVQ();
            {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `const`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `constexpr`

```

    constexpr static i32 ef_search_ = 10;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `correct`

```
            KnnSearchOption search_option{.ef_ = ef_search_};
            int correct = 0;
            for (int i = 0; i < element_size; ++i) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `correct_rate`

```
            }
            float correct_rate = float(correct) / element_size;
            std::printf("correct rate: %f\n", correct_rate);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `cout`

```
            hnsw_index->InsertVecs(std::move(iter), {true});
            // hnsw_index->Dump(std::cout);

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## D

### `DenseVectorIter`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, dim, M, ef_construction);
            auto iter = DenseVectorIter<float, LabelT>(dat...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Dump`

```
            // std::fstream os("./tmp/dump.txt");
            // hnsw_index->Dump(os);
            // os.flush();
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `data`

```
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
#pragma clang diagnostic pop
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `data_ptr`

```
#ifdef USE_MMAP
            unsigned char *data_ptr = nullptr;
            int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `data_store`

```
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
#pragma clang diagnostic pop
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `define`

```
            size_t file_size = VirtualStore::GetFileSize(filepath);
#define USE_MMAP
#ifdef USE_MMAP
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `diagnostic`

```
import :hnsw_alg;
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `dim`

```

        int dim = 16;
        int M = 8;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `dist_func_cos`

```
import :dist_func_ip;
import :dist_func_cos;
import :vec_store_type;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `dist_func_ip`

```
import :dist_func_l2;
import :dist_func_ip;
import :dist_func_cos;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `dist_func_l2`

```
#pragma clang diagnostic pop
import :dist_func_l2;
import :dist_func_ip;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `distance`

```
TEST_F(HnswAlgTest, test_plain_1) {
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
    using...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `distrib_real`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `dump`

```
        auto test_func = [&](auto &hnsw_index) {
            // std::fstream os("./tmp/dump.txt");
            // hnsw_index->Dump(os);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `dump_1`

```
            {
                // std::fstream os("./tmp/dump_1.txt", std::fstream::out);
                // hnsw_index->Dump(os);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `dump_2`

```
            {
                // std::fstream os("./tmp/dump_2.txt", std::fstream::out);
                // compress_hnsw->Dump(os);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
                        // if (!result.empty()) {
                        //     EXPECT_EQ(result[0].second, (LabelT)i);
                        // }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `EXPECT_GE`

```
            std::printf("correct rate: %f\n", correct_rate);
            EXPECT_GE(correct_rate, 0.95);
        };
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `ef_`

```

    constexpr static i32 ef_search_ = 10;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `ef_construction`

```
        int M = 8;
        int ef_construction = 200;
        int chunk_size = 128;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `ef_search_`

```

    constexpr static i32 ef_search_ = 10;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `element_size`

```
        int max_chunk_n = 10;
        int element_size = max_chunk_n * chunk_size;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `else`

```
            const char *ptr = reinterpret_cast<const char *>(data_ptr);
#else
            auto [file_handle, status] = VirtualStore::Open(filepath, Fi...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `emplace_back`

```
                for (int i = 0; i < 4; ++i) {
                    worker_threads.emplace_back([&] {
                        while (true) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `empty`

```
                        auto result = hnsw_index->KnnSearchSorted(query, 1);
                        // if (!result.empty()) {
                       ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `end_i`

```
        auto write_thread = std::thread([&] {
            int start_i = 0, end_i = 0;
            {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `endif`

```
            const char *ptr = buffer.get();
#endif
            auto hnsw_index = LoadHnsw::LoadFromPtr(ptr, file_size);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## F

### `FileAccessMode`

```

            auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `failed`

```
            if (ret < 0) {
                UnrecoverableError("mmap failed");
            }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `false`

```

        std::atomic<bool> stop = false;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `fetch_add`

```
                        while (true) {
                            i32 i = idx.fetch_add(1);
                            if (i >= end_i) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `file_size`

```
        {
            size_t file_size = VirtualStore::GetFileSize(filepath);
#define USE_MMAP
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `filepath`

```

        std::string filepath = save_dir_ + "/test_hnsw.bin";
        {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `float`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `flush`

```
            // hnsw_index->Dump(os);
            // os.flush();
            hnsw_index->Check();
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `fstream`

```
        auto test_func = [&](auto &hnsw_index) {
            // std::fstream os("./tmp/dump.txt");
            // hnsw_index->Dump(os);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## G

### `GetFileSize`

```
        {
            size_t file_size = VirtualStore::GetFileSize(filepath);
#define USE_MMAP
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `GetFullTmpDir`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `get`

```
            for (int i = 0; i < element_size; ++i) {
                const float *query = data.get() + i * dim;
                auto result = hnsw_ind...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## H

### `Hnsw`

```

class HnswAlgTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `HnswAlgTest`

```

class HnswAlgTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `HnswLoad`

```
    using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
    using HnswLoad = KnnHnsw<PlainL2VecStoreType<float>, LabelT, false>;
    TestLoad<Hn...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `hnsw_alg`

```
import :ut.base_test;
import :hnsw_alg;
#pragma clang diagnostic push
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `hnsw_common`

```
import :vec_store_type;
import :hnsw_common;
import :infinity_exception;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `hnsw_index`

```

        auto test_func = [&](auto &hnsw_index) {
            // std::fstream os("./tmp/dump.txt");
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `InsertVecs`

```
            auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, element_size);
            hnsw_index->InsertVecs(std::move(iter), {true});
  ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `i32`

```

    constexpr static i32 ef_search_ = 10;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `idx`

```

                std::atomic<i32> idx = start_i;
                std::vector<std::thread> worker_threads;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `ifdef`

```
#define USE_MMAP
#ifdef USE_MMAP
            unsigned char *data_ptr = nullptr;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_hnsw;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_hnsw;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `infinity_exception`

```
import :hnsw_common;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `inner`

```
TEST_F(HnswAlgTest, test_plain_1) {
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
    using...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `insert_n`

```
                auto write_thread2 = std::thread([&] {
                    int insert_n = element_size - element_size / 2;
                    for (in...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `int`

```

        int dim = 16;
        int M = 8;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `int8_t`

```
TEST_F(HnswAlgTest, test_lvq_1) {
    using Hnsw = KnnHnsw<LVQL2VecStoreType<float, int8_t>, LabelT>;
    TestSimple<Hnsw>();
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `item`

```
                auto result = hnsw_index->KnnSearchSorted(query, ef_search_, search_option);
                for (auto item : result) {
              ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `iter`

```
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, dim, M, ef_construction);
            auto iter = DenseVectorIter<float, LabelT>(dat...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `itself`

```
TEST_F(HnswAlgTest, test_plain_1) {
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
    using...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## J

### `join`

```
                for (int i = 0; i < 4; ++i) {
                    worker_threads[i].join();
                }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `KnnHnsw`

```
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
    using Hnsw = KnnHnsw<PlainL2VecStoreType<...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `KnnSearchOption`

```

            KnnSearchOption search_option{.ef_ = ef_search_};
            int correct = 0;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `KnnSearchSorted`

```
                const float *query = data.get() + i * dim;
                auto result = hnsw_index->KnnSearchSorted(query, ef_search_, search_option)...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `LVQL2VecStoreType`

```
TEST_F(HnswAlgTest, test_lvq_1) {
    using Hnsw = KnnHnsw<LVQL2VecStoreType<float, int8_t>, LabelT>;
    TestSimple<Hnsw>();
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `LabelT`

```
public:
    using LabelT = u64;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Load`

```

            auto hnsw_index = Hnsw::Load(*file_handle);

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `LoadFromPtr`

```
#endif
            auto hnsw_index = LoadHnsw::LoadFromPtr(ptr, file_size);

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `LoadHnsw`

```

    template <typename Hnsw, typename LoadHnsw>
    void TestLoad() {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `load`

```
        auto SharedOptLck = [&]() {
            if (starve.load()) {
                starve.wait(true);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## M

### `Make`

```
        {
            auto hnsw_index = Hnsw::Make(chunk_size, max_chunk_n, dim, M, ef_construction);
            auto iter = DenseVectorIter<float, L...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `MmapFile`

```
            unsigned char *data_ptr = nullptr;
            int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
            if (ret < 0) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `MunmapFile`

```
#ifdef USE_MMAP
            VirtualStore::MunmapFile(filepath);
#endif
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `make_unique`

```

        auto data = std::make_unique<float[]>(dim * element_size);
        for (int i = 0; i < dim * element_size; ++i) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `max_chunk_n`

```
        int chunk_size = 128;
        int max_chunk_n = 10;
        int element_size = max_chunk_n * chunk_size;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `message`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `mmap`

```
            if (ret < 0) {
                UnrecoverableError("mmap failed");
            }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `move`

```
            auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, element_size);
            hnsw_index->InsertVecs(std::move(iter), {true});
  ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `mt19937`

```

        std::mt19937 rng;
        rng.seed(0);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## N

### `NOTE`

```
TEST_F(HnswAlgTest, test_plain_1) {
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
    using...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `notify_all`

```
            starve.store(false);
            starve.notify_all();
            return ret;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `nullptr`

```
#ifdef USE_MMAP
            unsigned char *data_ptr = nullptr;
            int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## O

### `Open`

```

            auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Optimize`

```
                            auto w_lck = UniqueOptLck();
                            hnsw_index->Optimize();
                        }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `old`

```
        auto UniqueOptLck = [&]() {
            bool old = false;
            bool success = starve.compare_exchange_strong(old, true);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `opt_mtx`

```
        std::atomic<bool> starve = false;
        std::shared_mutex opt_mtx;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `out`

```
            hnsw_index->InsertVecs(std::move(iter), {true});
            // hnsw_index->Dump(std::cout);

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## P

### `PlainCosVecStoreType`

```
TEST_F(HnswAlgTest, test_plain_2) {
    using Hnsw = KnnHnsw<PlainCosVecStoreType<float>, LabelT>;
    TestSimple<Hnsw>();
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `PlainL2VecStoreType`

```
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
    using Hnsw = KnnHnsw<PlainL2VecStoreType<...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `pop`

```
import :data_store;
#pragma clang diagnostic pop
import :dist_func_l2;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `pragma`

```
import :hnsw_alg;
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `printf`

```
            float correct_rate = float(correct) / element_size;
            std::printf("correct rate: %f\n", correct_rate);
            EXPECT_GE(cor...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `product`

```
TEST_F(HnswAlgTest, test_plain_1) {
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
    using...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `ptr`

```
#ifdef USE_MMAP
            unsigned char *data_ptr = nullptr;
            int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `public`

```

class HnswAlgTest : public BaseTest {
public:
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `push`

```
import :hnsw_alg;
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## Q

### `query`

```
            for (int i = 0; i < element_size; ++i) {
                const float *query = data.get() + i * dim;
                auto result = hnsw_ind...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## R

### `RabitqL2VecStoreType`

```
TEST_F(HnswAlgTest, test_rabitq_1) {
    using Hnsw = KnnHnsw<RabitqL2VecStoreType<float>, LabelT>;
    TestSimple<Hnsw>();
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Read`

```
        {
            auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kRead);
            if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `r_lck`

```
                            }
                            auto r_lck = SharedOptLck();
                            hnsw_index->Build(i);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `rate`

```
            }
            float correct_rate = float(correct) / element_size;
            std::printf("correct rate: %f\n", correct_rate);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `read_threads`

```
        });
        std::vector<std::thread> read_threads;
        for (int j = 0; j < 4; ++j) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `reinterpret_cast`

```
            }
            const char *ptr = reinterpret_cast<const char *>(data_ptr);
#else
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `result`

```
                const float *query = data.get() + i * dim;
                auto result = hnsw_index->KnnSearchSorted(query, ef_search_, search_option)...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `ret`

```
            unsigned char *data_ptr = nullptr;
            int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
            if (ret < 0) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `return`

```
            }
            return std::shared_lock(opt_mtx);
        };
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `rng`

```

        std::mt19937 rng;
        rng.seed(0);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## S

### `Save`

```
            }
            hnsw_index->Save(*file_handle);
        }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `SaveToPtr`

```
            }
            hnsw_index->SaveToPtr(*file_handle);
        }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `SharedOptLck`

```

        auto SharedOptLck = [&]() {
            if (starve.load()) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `StoreData`

```
                auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, element_size / 2);
                std::tie(start_i, end_i) = hnsw_index->...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `save_dir_`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `search_option`

```

            KnnSearchOption search_option{.ef_ = ef_search_};
            int correct = 0;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `second`

```
                for (auto item : result) {
                    if (item.second == (LabelT)i) {
                        ++correct;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `seed`

```
        std::mt19937 rng;
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `shared_lock`

```
            }
            return std::shared_lock(opt_mtx);
        };
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `shared_mutex`

```
        std::atomic<bool> starve = false;
        std::shared_mutex opt_mtx;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `size_t`

```
        {
            size_t file_size = VirtualStore::GetFileSize(filepath);
#define USE_MMAP
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `smallest`

```
TEST_F(HnswAlgTest, test_plain_1) {
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
    using...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `start_i`

```
        auto write_thread = std::thread([&] {
            int start_i = 0, end_i = 0;
            {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `starve`

```

        std::atomic<bool> starve = false;
        std::shared_mutex opt_mtx;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `static`

```

    constexpr static i32 ef_search_ = 10;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `status`

```

            auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `std`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `stop`

```

        std::atomic<bool> stop = false;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `store`

```
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
#pragma clang diagnostic pop
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `string`

```

    const std::string save_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `success`

```
            bool old = false;
            bool success = starve.compare_exchange_strong(old, true);
            assert(success);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(HnswAlgTest, test_plain_1) {
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `TestCompress`

```
    template <typename Hnsw, typename CompressedHnsw>
    void TestCompress() {
        int dim = 16;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `TestLoad`

```
    template <typename Hnsw, typename LoadHnsw>
    void TestLoad() {
        int dim = 16;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `TestParallel`

```
    template <typename Hnsw>
    void TestParallel() {
        int dim = 16;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `TestSimple`

```
    template <typename Hnsw>
    void TestSimple() {

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `template`

```

    template <typename Hnsw>
    void TestSimple() {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_func`

```

        auto test_func = [&](auto &hnsw_index) {
            // std::fstream os("./tmp/dump.txt");
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_hnsw`

```

module infinity_core:ut.test_hnsw;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_lvq_1`

```

TEST_F(HnswAlgTest, test_lvq_1) {
    using Hnsw = KnnHnsw<LVQL2VecStoreType<float, int8_t>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_lvq_2`

```

TEST_F(HnswAlgTest, test_lvq_2) {
    using Hnsw = KnnHnsw<LVQL2VecStoreType<float, int8_t>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_lvq_3`

```

TEST_F(HnswAlgTest, test_lvq_3) {
    using Hnsw = KnnHnsw<LVQL2VecStoreType<float, int8_t>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_lvq_4`

```

TEST_F(HnswAlgTest, test_lvq_4) {
    using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_plain_1`

```

TEST_F(HnswAlgTest, test_plain_1) {
    // NOTE: inner product correct rate is not 1. (the vector and itself's distance is not the smallest)
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_plain_2`

```

TEST_F(HnswAlgTest, test_plain_2) {
    using Hnsw = KnnHnsw<PlainCosVecStoreType<float>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_plain_3`

```

TEST_F(HnswAlgTest, test_plain_3) {
    using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_plain_4`

```

TEST_F(HnswAlgTest, test_plain_4) {
    using Hnsw = KnnHnsw<PlainL2VecStoreType<float>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_rabitq_1`

```

TEST_F(HnswAlgTest, test_rabitq_1) {
    using Hnsw = KnnHnsw<RabitqL2VecStoreType<float>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_rabitq_2`

```

TEST_F(HnswAlgTest, test_rabitq_2) {
    using Hnsw = KnnHnsw<RabitqL2VecStoreType<float>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `test_rabitq_3`

```

TEST_F(HnswAlgTest, test_rabitq_3) {
    using Hnsw = KnnHnsw<RabitqL2VecStoreType<float>, LabelT>;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `thread`

```

        auto write_thread = std::thread([&] {
            int start_i = 0, end_i = 0;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `tie`

```
                auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, element_size / 2);
                std::tie(start_i, end_i) = hnsw_index->...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `tmp`

```
        auto test_func = [&](auto &hnsw_index) {
            // std::fstream os("./tmp/dump.txt");
            // hnsw_index->Dump(os);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `true`

```
            auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, element_size);
            hnsw_index->InsertVecs(std::move(iter), {true});
  ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `txt`

```
        auto test_func = [&](auto &hnsw_index) {
            // std::fstream os("./tmp/dump.txt");
            // hnsw_index->Dump(os);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `typename`

```

    template <typename Hnsw>
    void TestSimple() {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## U

### `USE_MMAP`

```
            size_t file_size = VirtualStore::GetFileSize(filepath);
#define USE_MMAP
#ifdef USE_MMAP
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `UniqueOptLck`

```
#pragma clang diagnostic ignored "-Wunused-variable"
        auto UniqueOptLck = [&]() {
            bool old = false;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(status.message());
            }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `u64`

```
public:
    using LabelT = u64;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `uniform_real_distribution`

```
        rng.seed(0);
        std::uniform_real_distribution<float> distrib_real;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `unique_lock`

```
            assert(success);
            auto ret = std::unique_lock(opt_mtx);
            starve.store(false);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `unsigned`

```
#ifdef USE_MMAP
            unsigned char *data_ptr = nullptr;
            int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `VirtualStore`

```

            auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `vec_store_type`

```
import :dist_func_cos;
import :vec_store_type;
import :hnsw_common;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `vector`

```
                std::atomic<i32> idx = start_i;
                std::vector<std::thread> worker_threads;
                for (int i = 0; i < 4; ++i) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `void`

```
    template <typename Hnsw>
    void TestSimple() {

```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
import :data_store;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `w_lck`

```
            {
                auto w_lck = UniqueOptLck();
                auto iter = DenseVectorIter<float, LabelT>(data.get(), dim, element_size / ...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `wait`

```
            if (starve.load()) {
                starve.wait(true);
            }
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `while`

```
                    worker_threads.emplace_back([&] {
                        while (true) {
                            i32 i = idx.fetch_add(1);
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `worker_threads`

```
                std::atomic<i32> idx = start_i;
                std::vector<std::thread> worker_threads;
                for (int i = 0; i < 4; ++i) {
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `write_thread`

```

        auto write_thread = std::thread([&] {
            int start_i = 0, end_i = 0;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `write_thread2`

```
            {
                auto write_thread2 = std::thread([&] {
                    int insert_n = element_size - element_size / 2;
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_hnsw_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
