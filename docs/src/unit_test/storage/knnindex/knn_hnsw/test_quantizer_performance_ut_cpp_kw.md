# Keywords Index: test_quantizer_performance_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_quantizer_performance_ut.cpp`
**Total Keywords:** 290

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ASSERT_EQ`

```
    for (size_t i = 0; i < query_num_; ++i) {
        ASSERT_EQ(base_dim_, query_dim_);
        auto gt_vec = groundtruth_data_.get() + i * gt_dim_;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ASSERT_TRUE`

```
    using HnswRabitq = KnnHnsw<RabitqL2VecStoreType<DataType>, LabelType>;
    ASSERT_TRUE((std::is_same_v<HnswRabitq, std::decay_t<decltype(*compress...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `alpha`

```
    size_t ls_k = 10;
    float alpha = 1.0;
    std::unique_ptr<float[]> avg = GetAvgBF(base_num_, base_dim_, base_data_.get(), ls_k, sample_num);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `auto`

```
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [file_handle, status] = Virt...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `avg`

```
    std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
        auto avg = std::make_un...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `BaseTest`

```

class QuantizerPerformanceTest : public BaseTest {
public:
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Build`

```
    double seconds = std::chrono::duration<double>(t1 - t0).count();
    std::cout << "Build index use time: " << seconds << std::endl;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `base`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `base_data_`

```
    void GenerateRandomDataset() {
        base_data_ = std::make_unique<DataType[]>(base_dim_ * base_num_);
        query_data_ = std::make_unique<Da...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `base_dim_`

```
    void GenerateRandomDataset() {
        base_data_ = std::make_unique<DataType[]>(base_dim_ * base_num_);
        query_data_ = std::make_unique<Da...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `base_iter`

```
    size_t max_chunk_n = (base_num_ + chunk_size_ - 1) / chunk_size_;
    auto base_iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `base_num_`

```
    void GenerateRandomDataset() {
        base_data_ = std::make_unique<DataType[]>(base_dim_ * base_num_);
        query_data_ = std::make_unique<Da...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `base_path_`

```
    void LoadSift1M() {
        base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
        query_path_ = "test/data/benchmark/sift_1m/sift_qu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `begin`

```
            auto gts = max_heap.TransfromIdsVec();
            std::copy(gts.begin(), gts.end(), gt);
        }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `benchmark`

```
    void LoadSift1M() {
        base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
        query_path_ = "test/data/benchmark/sift_1m/sift_qu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `CompressToRabitq`

```

    auto compress_hnsw_index = std::move(*hnsw_index).CompressToRabitq();

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `CompressType`

```
    using namespace infinity;
    using CompressType = i8;
    using VecStoreType = LVQL2VecStoreType<DataType, CompressType>;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Compute`

```

    // Compute recall
    size_t cnt = 0;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `chrono`

```
    auto iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base_dim_, base_num_);
    auto t0 = std::chrono::high_resolution_clock::now();...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `chunk_size_`

```
    size_t topk_ = 10;
    size_t chunk_size_ = 8192;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `class`

```
template <typename DataType, typename LabelType>
class MaxHeap {
public:
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `cnt`

```
    // Compute recall
    size_t cnt = 0;
    for (size_t i = 0; i < query_num_; ++i) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `compress_hnsw_index`

```

    auto compress_hnsw_index = std::move(*hnsw_index).CompressToRabitq();

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `const`

```
    template <typename T>
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [f...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `contains`

```
        for (LabelType id : ids) {
            if (gt.contains(id)) {
                ++cnt;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `correct`

```
    KnnSearchOption search_option{.ef_ = ef_search};
    int correct = 0;
    for (int i = 0; i < query_num_; ++i) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `correct_rate`

```
    }
    float correct_rate = float(correct) / query_num_ / recall_at_;
    std::printf("correct rage: %f\n", correct_rate);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `count`

```
    auto t1 = std::chrono::high_resolution_clock::now();
    double seconds = std::chrono::duration<double>(t1 - t0).count();
    std::cout << "Build ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `cout`

```
                if (i % 1000 == 0) {
                    std::cout << fmt::format("Sample {} / {}", i, vec_num) << std::endl;
                }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## D

### `DISABLED_SLOW_compress_hnsw_to_rabitq`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_compress_hnsw_to_rabitq) {
    using Hnsw = KnnHnsw<PlainL2VecStoreType<DataType>, LabelType>;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DISABLED_SLOW_compress_lsg_to_rabitq`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_compress_lsg_to_rabitq) {
    using HnswLsg = KnnHnsw<PlainL2VecStoreType<DataType, true>, LabelType>;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DISABLED_SLOW_flat_lvq`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_flat_lvq) {
    using namespace infinity;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DISABLED_SLOW_flat_rabitq`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_flat_rabitq) {
    using namespace infinity;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DISABLED_SLOW_hnsw_lsg_rabitq`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_hnsw_lsg_rabitq) {
    using Hnsw = KnnHnsw<RabitqL2VecStoreType<DataType, true>, LabelType>;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DISABLED_SLOW_hnsw_lvq`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_hnsw_lvq) {
    using Hnsw = KnnHnsw<LVQL2VecStoreType<DataType, i8>, LabelType>;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DISABLED_SLOW_hnsw_rabitq`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_hnsw_rabitq) {
    using Hnsw = KnnHnsw<RabitqL2VecStoreType<DataType>, LabelType>;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DataStore`

```
    using VecStoreType = LVQL2VecStoreType<DataType, CompressType>;
    using DataStore = DataStore<VecStoreType, LabelType>;
    using Distance = Vec...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DataType`

```

template <typename DataType, typename LabelType>
class MaxHeap {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DecodeFvecsDataset`

```
    template <typename T>
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [f...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DenseVectorIter`

```
    size_t max_chunk_n = (base_num_ + chunk_size_ - 1) / chunk_size_;
    auto base_iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Distance`

```
    using LabelType = i32;
    using DistanceType = f32;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `DistanceType`

```
    using LabelType = i32;
    using DistanceType = f32;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `d_ptr`

```
        auto L2Distance = GetSIMD_FUNCTIONS().HNSW_F32L2_ptr_;
        auto [result_n, d_ptr, v_ptr] = hnsw_index->KnnSearch(query, topk_, search_opti...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `data`

```
import :hnsw_alg;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `data_store`

```
import :hnsw_alg;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `decay_t`

```
    using HnswRabitq = KnnHnsw<RabitqL2VecStoreType<DataType>, LabelType>;
    ASSERT_TRUE((std::is_same_v<HnswRabitq, std::decay_t<decltype(*compress...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `decltype`

```
    using HnswRabitq = KnnHnsw<RabitqL2VecStoreType<DataType>, LabelType>;
    ASSERT_TRUE((std::is_same_v<HnswRabitq, std::decay_t<decltype(*compress...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `diff`

```
                    for (size_t k = 0; k < dim; ++k) {
                        float diff = v[k] - v2[k];
                        distance += diff * d...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `dim`

```
        }
        i32 dim = 0;
        file_handle->Read(&dim, sizeof(dim));
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `dim1`

```
            file_handle->Read(data.get() + i * dim, dim * sizeof(T));
            i32 dim1 = 0;
            file_handle->Read(&dim1, sizeof(dim1));
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `dist`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `dist_func_l2`

```
import :vec_store_type;
import :dist_func_l2;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `distance`

```
        auto task = [&](size_t start_i, size_t end_i) {
            std::vector<float> distances(sample_num);
            for (size_t i = start_i; i <...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `distances`

```
        auto task = [&](size_t start_i, size_t end_i) {
            std::vector<float> distances(sample_num);
            for (size_t i = start_i; i <...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `double`

```
    auto t1 = std::chrono::high_resolution_clock::now();
    double seconds = std::chrono::duration<double>(t1 - t0).count();
    std::cout << "Build ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `duration`

```
    auto t1 = std::chrono::high_resolution_clock::now();
    double seconds = std::chrono::duration<double>(t1 - t0).count();
    std::cout << "Build ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## E

### `EXPECT_GE`

```
    std::printf("correct rage: %f\n", correct_rate);
    // EXPECT_GE(correct_rate, 0.9);
}
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Estimate`

```
        for (LabelType id = start_i; id < end_i; ++id) {
            // Estimate l2 distance by lvq
            auto estimate_dis = distance(rabitq_qu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ef_`

```
    size_t M = 16;
    size_t ef_construction = 200;
    size_t ef_search = 200;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ef_construction`

```
    size_t M = 16;
    size_t ef_construction = 200;
    size_t ef_search = 200;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ef_search`

```
    size_t ef_construction = 200;
    size_t ef_search = 200;
    size_t max_chunk_n = (base_num_ + chunk_size_ - 1) / chunk_size_;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `emplace`

```
        if (pq_.size() < max_size_) {
            pq_.emplace(dist, id);
            return;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `emplace_back`

```
            size_t end_i = std::min(start_i + task_size, vec_num);
            threads.emplace_back(task, start_i, end_i);
        }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `end`

```
            auto gts = max_heap.TransfromIdsVec();
            std::copy(gts.begin(), gts.end(), gt);
        }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `end_i`

```
        }
        auto task = [&](size_t start_i, size_t end_i) {
            std::vector<float> distances(sample_num);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `endl`

```
                if (i % 1000 == 0) {
                    std::cout << fmt::format("Sample {} / {}", i, vec_num) << std::endl;
                }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `estimate_dis`

```
            // Estimate l2 distance by lvq
            auto estimate_dis = distance(rabitq_query, id, rabitq_store);
            rabitq_heap.push(id, ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## F

### `FileAccessMode`

```
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [file_handle, status] = Virt...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `FileSize`

```
        file_handle->Read(&dim, sizeof(dim));
        size_t file_size = file_handle->FileSize();
        size_t vec_num = file_size / (dim * sizeof(T...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `f32`

```
public:
    using DataType = f32;
    using LabelType = i32;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `file_handle`

```
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [file_handle, status] = Virt...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `file_size`

```
        file_handle->Read(&dim, sizeof(dim));
        size_t file_size = file_handle->FileSize();
        size_t vec_num = file_size / (dim * sizeof(T...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `filesystem`

```
    template <typename T>
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [f...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `first`

```
        }
        if (dist < pq_.top().first) {
            pq_.pop();
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `float`

```

    std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
        auto avg = std::make_u...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `fmt`

```
                if (i % 1000 == 0) {
                    std::cout << fmt::format("Sample {} / {}", i, vec_num) << std::endl;
                }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `format`

```
                if (i % 1000 == 0) {
                    std::cout << fmt::format("Sample {} / {}", i, vec_num) << std::endl;
                }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `fvecs`

```
    void LoadSift1M() {
        base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
        query_path_ = "test/data/benchmark/sift_1m/sift_qu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## G

### `GenerateRandomDataset`

```

    void GenerateRandomDataset() {
        base_data_ = std::make_unique<DataType[]>(base_dim_ * base_num_);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `GetAvgBF`

```

    std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
        auto avg = std::make_u...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `GetLabel`

```
        for (size_t i = 0; i < result_n; ++i) {
            LabelType id = hnsw_index->GetLabel(v_ptr[i]);
            const DataType *ori_vec = base_...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `GetSIMD_FUNCTIONS`

```

        auto L2Distance = GetSIMD_FUNCTIONS().HNSW_F32L2_ptr_;
        for (int i = 0; i < query_num_; ++i) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `gen`

```
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_real_distribution<DataType> dis(100, 200);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `get`

```
        for (size_t i = 0; i < vec_num - 1; ++i) {
            file_handle->Read(data.get() + i * dim, dim * sizeof(T));
            i32 dim1 = 0;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `groundtruth_data_`

```
        query_data_ = std::make_unique<DataType[]>(query_dim_ * query_num_);
        groundtruth_data_ = std::make_unique<LabelType[]>(gt_dim_ * gt_nu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `groundtruth_path_`

```
        query_path_ = "test/data/benchmark/sift_1m/sift_query.fvecs";
        groundtruth_path_ = "test/data/benchmark/sift_1m/sift_groundtruth.ivecs"...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `gt_dim_`

```
        query_data_ = std::make_unique<DataType[]>(query_dim_ * query_num_);
        groundtruth_data_ = std::make_unique<LabelType[]>(gt_dim_ * gt_nu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `gt_num_`

```
        query_data_ = std::make_unique<DataType[]>(query_dim_ * query_num_);
        groundtruth_data_ = std::make_unique<LabelType[]>(gt_dim_ * gt_nu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `gt_set`

```

        std::unordered_set<LabelType> gt_set(gt, gt + recall_at_);
        for (auto item : result) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `gt_vec`

```
        ASSERT_EQ(base_dim_, query_dim_);
        auto gt_vec = groundtruth_data_.get() + i * gt_dim_;
        auto query_vec = query_data_.get() + i ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `gts`

```

            auto gts = max_heap.TransfromIdsVec();
            std::copy(gts.begin(), gts.end(), gt);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## H

### `HNSW_F32L2_ptr_`

```

        auto L2Distance = GetSIMD_FUNCTIONS().HNSW_F32L2_ptr_;
        for (int i = 0; i < query_num_; ++i) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Hnsw`

```
TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_hnsw_lvq) {
    using Hnsw = KnnHnsw<LVQL2VecStoreType<DataType, i8>, LabelType>;
    size_t M = 16;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `HnswLsg`

```
TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_compress_lsg_to_rabitq) {
    using HnswLsg = KnnHnsw<PlainL2VecStoreType<DataType, true>, LabelType>;
...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `HnswRabitq`

```

    using HnswRabitq = KnnHnsw<RabitqL2VecStoreType<DataType>, LabelType>;
    ASSERT_TRUE((std::is_same_v<HnswRabitq, std::decay_t<decltype(*compres...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `high_resolution_clock`

```
    auto iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base_dim_, base_num_);
    auto t0 = std::chrono::high_resolution_clock::now();...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `hnsw_alg`

```
import :ut.base_test;
import :hnsw_alg;
import :data_store;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `hnsw_index`

```

    auto hnsw_index = Hnsw::Make(chunk_size_, max_chunk_n, base_dim_, M, ef_construction);
    auto iter = DenseVectorIter<DataType, LabelType>(base_...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Init`

```

    // Init DataStore
    size_t max_chunk_n = (base_num_ + chunk_size_ - 1) / chunk_size_;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `InsertVecs`

```
    auto t0 = std::chrono::high_resolution_clock::now();
    hnsw_index->InsertVecs(std::move(iter));
    auto t1 = std::chrono::high_resolution_clock...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `i32`

```
    using DataType = f32;
    using LabelType = i32;
    using DistanceType = f32;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ids`

```
    std::vector<LabelType> TransfromIdsVec() {
        std::vector<LabelType> ids(pq_.size());
        size_t i = pq_.size() - 1;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :hnsw_alg;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `index`

```

    auto hnsw_index = Hnsw::Make(chunk_size_, max_chunk_n, base_dim_, M, ef_construction);
    auto iter = DenseVectorIter<DataType, LabelType>(base_...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_quantizer_performance;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_quantizer_performance;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `int`

```
        auto L2Distance = GetSIMD_FUNCTIONS().HNSW_F32L2_ptr_;
        for (int i = 0; i < query_num_; ++i) {
            DataType *query = query_data...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `is_same_v`

```
    using HnswRabitq = KnnHnsw<RabitqL2VecStoreType<DataType>, LabelType>;
    ASSERT_TRUE((std::is_same_v<HnswRabitq, std::decay_t<decltype(*compress...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `item`

```
        std::unordered_set<LabelType> gt_set(gt, gt + recall_at_);
        for (auto item : result) {
            if (gt_set.contains(item.second)) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `iter`

```
    size_t max_chunk_n = (base_num_ + chunk_size_ - 1) / chunk_size_;
    auto base_iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ivecs`

```
        query_path_ = "test/data/benchmark/sift_1m/sift_query.fvecs";
        groundtruth_path_ = "test/data/benchmark/sift_1m/sift_groundtruth.ivecs"...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## J

### `join`

```
        for (auto &thread : threads) {
            thread.join();
        }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `KnnHnsw`

```
TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_hnsw_lvq) {
    using Hnsw = KnnHnsw<LVQL2VecStoreType<DataType, i8>, LabelType>;
    size_t M = 16;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `KnnSearch`

```

    KnnSearchOption search_option{.ef_ = ef_search};
    int correct = 0;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `KnnSearchOption`

```

    KnnSearchOption search_option{.ef_ = ef_search};
    int correct = 0;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `KnnSearchSorted`

```
        const auto &gt = groundtruth_data_.get() + i * gt_dim_;
        auto result = hnsw_index->KnnSearchSorted(query, topk_, search_option);
      ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `KnnSearchSortedByFlat`

```
    KnnSearchOption search_option{.ef_ = ef_search};
    auto KnnSearchSortedByFlat = [&](const auto &hnsw_index, const DataType *query) -> std::vecto...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## L

### `L2Distance`

```

        auto L2Distance = GetSIMD_FUNCTIONS().HNSW_F32L2_ptr_;
        for (int i = 0; i < query_num_; ++i) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `LVQL2VecStoreType`

```
    using CompressType = i8;
    using VecStoreType = LVQL2VecStoreType<DataType, CompressType>;
    using DataStore = DataStore<VecStoreType, LabelTy...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `LabelType`

```

template <typename DataType, typename LabelType>
class MaxHeap {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `LoadSift10K`

```

    void LoadSift10K() {
        base_path_ = "test/data/benchmark/sift10K/sift10K_base.fvecs";
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `LoadSift1M`

```

    void LoadSift1M() {
        base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ls_k`

```

    std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
        auto avg = std::make_u...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `lvq`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_flat_lvq) {
    using namespace infinity;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## M

### `Make`

```
    auto base_iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base_dim_, base_num_);
    auto rabitq_store = DataStore::Make(chunk_size_...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `MakeQuery`

```
        auto query_vec = query_data_.get() + i * query_dim_;
        auto rabitq_query = rabitq_store.MakeQuery(query_vec);

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `MaxHeap`

```
template <typename DataType, typename LabelType>
class MaxHeap {
public:
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `make_unique`

```
        size_t vec_num = file_size / (dim * sizeof(T) + sizeof(dim));
        auto data = std::make_unique_for_overwrite<T[]>(vec_num * dim);
        ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `make_unique_for_overwrite`

```
        size_t vec_num = file_size / (dim * sizeof(T) + sizeof(dim));
        auto data = std::make_unique_for_overwrite<T[]>(vec_num * dim);
        ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `match`

```
            if (dim1 != dim) {
                UnrecoverableError("dim not match");
            }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `max_chunk_n`

```
    // Init DataStore
    size_t max_chunk_n = (base_num_ + chunk_size_ - 1) / chunk_size_;
    auto base_iter = DenseVectorIter<DataType, LabelType>(...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `max_heap`

```
            LabelType *gt = groundtruth_data_.get() + i * gt_dim_;
            MaxHeap<DataType, LabelType> max_heap(gt_dim_);
            for (int j ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `max_size`

```
public:
    MaxHeap(size_t max_size) : max_size_(max_size) {}

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `max_size_`

```
public:
    MaxHeap(size_t max_size) : max_size_(max_size) {}

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `min`

```
            size_t start_i = i * task_size;
            size_t end_i = std::min(start_i + task_size, vec_num);
            threads.emplace_back(task, ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `move`

```
        file_handle->Read(data.get() + (vec_num - 1) * dim, dim * sizeof(T));
        return {vec_num, dim, std::move(data)};
    }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `mt19937`

```
        std::random_device rd;
        std::mt19937 gen(rd());
        std::uniform_real_distribution<DataType> dis(100, 200);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `now`

```
    auto iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base_dim_, base_num_);
    auto t0 = std::chrono::high_resolution_clock::now();...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## O

### `Open`

```
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [file_handle, status] = Virt...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `OptAddVec`

```
    auto rabitq_store = DataStore::Make(chunk_size_, max_chunk_n, base_dim_, 0, 0);
    auto [start_i, end_i] = rabitq_store.OptAddVec(std::move(base_...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `ori_vec`

```
            LabelType id = hnsw_index->GetLabel(v_ptr[i]);
            const DataType *ori_vec = base_data_.get() + id * base_dim_;
            Distan...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `override`

```
public:
    void SetUp() override {
        GenerateRandomDataset();
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## P

### `PlainL2VecStoreType`

```
TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_compress_hnsw_to_rabitq) {
    using Hnsw = KnnHnsw<PlainL2VecStoreType<DataType>, LabelType>;
    size...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `pair`

```

    std::pair<DataType, LabelType> top() { return pq_.top(); }
    void pop() { pq_.pop(); }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `path`

```
    template <typename T>
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [f...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `pop`

```
            ids[i--] = pq_.top().second;
            pq_.pop();
        }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `pq_`

```
    std::vector<LabelType> TransfromIdsVec() {
        std::vector<LabelType> ids(pq_.size());
        size_t i = pq_.size() - 1;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `printf`

```
    float correct_rate = float(correct) / query_num_ / recall_at_;
    std::printf("correct rage: %f\n", correct_rate);
    // EXPECT_GE(correct_rate,...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `priority_queue`

```
    size_t max_size_;
    std::priority_queue<std::pair<DataType, LabelType>> pq_;
};
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `private`

```

private:
    size_t max_size_;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `public`

```
class MaxHeap {
public:
    MaxHeap(size_t max_size) : max_size_(max_size) {}
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `push`

```

    void push(LabelType id, DataType dist) {
        if (pq_.size() < max_size_) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## Q

### `QuantizerPerformanceTest`

```

class QuantizerPerformanceTest : public BaseTest {
public:
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `query`

```
        base_data_ = std::make_unique<DataType[]>(base_dim_ * base_num_);
        query_data_ = std::make_unique<DataType[]>(query_dim_ * query_num_);...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `query_data_`

```
        base_data_ = std::make_unique<DataType[]>(base_dim_ * base_num_);
        query_data_ = std::make_unique<DataType[]>(query_dim_ * query_num_);...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `query_dim_`

```
        base_data_ = std::make_unique<DataType[]>(base_dim_ * base_num_);
        query_data_ = std::make_unique<DataType[]>(query_dim_ * query_num_);...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `query_num_`

```
        base_data_ = std::make_unique<DataType[]>(base_dim_ * base_num_);
        query_data_ = std::make_unique<DataType[]>(query_dim_ * query_num_);...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `query_path_`

```
        base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
        query_path_ = "test/data/benchmark/sift_1m/sift_query.fvecs";
        grou...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `query_vec`

```
        auto gt_vec = groundtruth_data_.get() + i * gt_dim_;
        auto query_vec = query_data_.get() + i * query_dim_;
        auto rabitq_query = ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## R

### `RabitqL2VecStoreType`

```
    using namespace infinity;
    using VecStoreType = RabitqL2VecStoreType<DataType>;
    using DataStore = DataStore<VecStoreType, LabelType>;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Read`

```
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [file_handle, status] = Virt...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Recall_10`

```
    f32 recall = 1.0f * cnt / (query_num_ * recall_at_);
    std::cout << "Recall_10@1 = " << recall << std::endl;
}
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `rabitq`

```
    auto base_iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base_dim_, base_num_);
    auto rabitq_store = DataStore::Make(chunk_size_...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `rabitq_heap`

```
        // Compute recall
        MaxHeap<DataType, LabelType> rabitq_heap(topk_);
        for (LabelType id = start_i; id < end_i; ++id) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `rabitq_query`

```
        auto query_vec = query_data_.get() + i * query_dim_;
        auto rabitq_query = rabitq_store.MakeQuery(query_vec);

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `rabitq_store`

```
    auto base_iter = DenseVectorIter<DataType, LabelType>(base_data_.get(), base_dim_, base_num_);
    auto rabitq_store = DataStore::Make(chunk_size_...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `rage`

```
    float correct_rate = float(correct) / query_num_ / recall_at_;
    std::printf("correct rage: %f\n", correct_rate);
    // EXPECT_GE(correct_rate,...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `rand`

```

        std::random_device rd;
        std::mt19937 gen(rd());
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `random_device`

```

        std::random_device rd;
        std::mt19937 gen(rd());
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `recall`

```

    size_t recall_at_ = 10;
    size_t topk_ = 10;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `recall_at_`

```

    size_t recall_at_ = 10;
    size_t topk_ = 10;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `resize`

```
        auto result = hnsw_index->KnnSearchSorted(query, topk_, search_option);
        result.resize(topk_);

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `result`

```
        const auto &gt = groundtruth_data_.get() + i * gt_dim_;
        auto result = hnsw_index->KnnSearchSorted(query, topk_, search_option);
      ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `result_n`

```
        auto L2Distance = GetSIMD_FUNCTIONS().HNSW_F32L2_ptr_;
        auto [result_n, d_ptr, v_ptr] = hnsw_index->KnnSearch(query, topk_, search_opti...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `return`

```
        }
        return ids;
    }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## S

### `Sample`

```
                if (i % 1000 == 0) {
                    std::cout << fmt::format("Sample {} / {}", i, vec_num) << std::endl;
                }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `SearchIndex`

```

    auto SearchIndex = [&](const auto &hnsw_index, const KnnSearchOption &search_option) -> void {
        int correct = 0;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `SetLSGParam`

```
    std::unique_ptr<float[]> avg = GetAvgBF(base_num_, base_dim_, base_data_.get(), ls_k, sample_num);
    hnsw_index->distance().SetLSGParam(alpha, a...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `SetUp`

```
public:
    void SetUp() override {
        GenerateRandomDataset();
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `sample_idx`

```
        auto avg = std::make_unique<float[]>(vec_num);
        std::vector<size_t> sample_idx(sample_num);
        for (size_t i = 0; i < sample_num; ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `sample_num`

```

    std::unique_ptr<float[]> GetAvgBF(size_t vec_num, size_t dim, const float *data, size_t ls_k, size_t sample_num) {
        auto avg = std::make_u...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `search_option`

```

    KnnSearchOption search_option{.ef_ = ef_search};
    int correct = 0;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `second`

```
        while (pq_.size()) {
            ids[i--] = pq_.top().second;
            pq_.pop();
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `seconds`

```
    auto t1 = std::chrono::high_resolution_clock::now();
    double seconds = std::chrono::duration<double>(t1 - t0).count();
    std::cout << "Build ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `sift_1m`

```
    void LoadSift1M() {
        base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
        query_path_ = "test/data/benchmark/sift_1m/sift_qu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `sift_base`

```
    void LoadSift1M() {
        base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
        query_path_ = "test/data/benchmark/sift_1m/sift_qu...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `sift_groundtruth`

```
        query_path_ = "test/data/benchmark/sift_1m/sift_query.fvecs";
        groundtruth_path_ = "test/data/benchmark/sift_1m/sift_groundtruth.ivecs"...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `sift_query`

```
        base_path_ = "test/data/benchmark/sift_1m/sift_base.fvecs";
        query_path_ = "test/data/benchmark/sift_1m/sift_query.fvecs";
        grou...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `size`

```
public:
    MaxHeap(size_t max_size) : max_size_(max_size) {}

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `size_t`

```
public:
    MaxHeap(size_t max_size) : max_size_(max_size) {}

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `sizeof`

```
        i32 dim = 0;
        file_handle->Read(&dim, sizeof(dim));
        size_t file_size = file_handle->FileSize();
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `sort`

```
                }
                std::sort(distances.begin(), distances.end());
                avg[i] = 0;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `start_i`

```
        }
        auto task = [&](size_t start_i, size_t end_i) {
            std::vector<float> distances(sample_num);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `status`

```
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [file_handle, status] = Virt...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `std`

```

    std::vector<LabelType> TransfromIdsVec() {
        std::vector<LabelType> ids(pq_.size());
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `string`

```
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [file_handle, status] = Virt...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(QuantizerPerformanceTest, DISABLED_SLOW_flat_lvq) {
    using namespace infinity;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override {}

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `TransfromIdsVec`

```

    std::vector<LabelType> TransfromIdsVec() {
        std::vector<LabelType> ids(pq_.size());
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `task`

```
        }
        auto task = [&](size_t start_i, size_t end_i) {
            std::vector<float> distances(sample_num);
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `task_size`

```
        size_t thread_num = 16;
        size_t task_size = (vec_num - 1) / thread_num + 1;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `template`

```

template <typename DataType, typename LabelType>
class MaxHeap {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `test_quantizer_performance`

```

module infinity_core:ut.test_quantizer_performance;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `thread`

```
        };
        std::vector<std::thread> threads;
        size_t thread_num = 16;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `thread_num`

```
        std::vector<std::thread> threads;
        size_t thread_num = 16;
        size_t task_size = (vec_num - 1) / thread_num + 1;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `threads`

```
        };
        std::vector<std::thread> threads;
        size_t thread_num = 16;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `tie`

```

        std::tie(base_num_, base_dim_, base_data_) = DecodeFvecsDataset<DataType>(base_path_);
        std::tie(query_num_, query_dim_, query_data_) ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `time`

```
    double seconds = std::chrono::duration<double>(t1 - t0).count();
    std::cout << "Build index use time: " << seconds << std::endl;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `top`

```
        while (pq_.size()) {
            ids[i--] = pq_.top().second;
            pq_.pop();
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `topk_`

```
    size_t recall_at_ = 10;
    size_t topk_ = 10;
    size_t chunk_size_ = 8192;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `true`

```
    auto t0 = std::chrono::high_resolution_clock::now();
    hnsw_index->InsertVecs(std::move(iter), {true});
    auto t1 = std::chrono::high_resoluti...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `tuple`

```
    template <typename T>
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [f...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `typename`

```

template <typename DataType, typename LabelType>
class MaxHeap {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `uniform_real_distribution`

```
        std::mt19937 gen(rd());
        std::uniform_real_distribution<DataType> dis(100, 200);
        for (size_t i = 0; i < base_dim_ * base_num_; ...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `unique_ptr`

```
    template <typename T>
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [f...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `unordered_set`

```

        std::unordered_set<LabelType> gt(gt_vec, gt_vec + recall_at_);
        std::vector<LabelType> ids = rabitq_heap.TransfromIdsVec();
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## V

### `VecStoreType`

```
    using CompressType = i8;
    using VecStoreType = LVQL2VecStoreType<DataType, CompressType>;
    using DataStore = DataStore<VecStoreType, LabelTy...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `VirtualStore`

```
    std::tuple<size_t, size_t, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
        auto [file_handle, status] = Virt...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `v_ptr`

```
        auto L2Distance = GetSIMD_FUNCTIONS().HNSW_F32L2_ptr_;
        auto [result_n, d_ptr, v_ptr] = hnsw_index->KnnSearch(query, topk_, search_opti...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `vec_num`

```
        size_t file_size = file_handle->FileSize();
        size_t vec_num = file_size / (dim * sizeof(T) + sizeof(dim));
        auto data = std::mak...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `vec_store_type`

```
import :data_store;
import :vec_store_type;
import :dist_func_l2;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `vector`

```

    std::vector<LabelType> TransfromIdsVec() {
        std::vector<LabelType> ids(pq_.size());
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `void`

```

    void push(LabelType id, DataType dist) {
        if (pq_.size() < max_size_) {
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `while`

```
        size_t i = pq_.size() - 1;
        while (pq_.size()) {
            ids[i--] = pq_.top().second;
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_quantizer_performance_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
