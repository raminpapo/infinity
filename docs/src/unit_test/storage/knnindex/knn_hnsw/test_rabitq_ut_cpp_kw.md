# Keywords Index: test_rabitq_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_hnsw/test_rabitq_ut.cpp`
**Total Keywords:** 268

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `ASSERT_EQ`

```
            bool is_rom = CheckOrthogonalMatrix(meta.rom(), meta.dim());
            ASSERT_EQ(is_rom, true);
        }
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `abs`

```
            }
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `align_size`

```
    using MetaType = VecStoreType::MetaType;
    constexpr size_t align_size = MetaType::align_size_;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `align_size_`

```
    using MetaType = VecStoreType::MetaType;
    constexpr size_t align_size = MetaType::align_size_;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `auto`

```
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `BaseTest`

```

class RabitqTest : public BaseTest {
public:
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `base`

```

import :ut.base_test;
import :data_store;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :data_store;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `bin`

```

    std::string filepath = file_dir_ + "/test_rabitq.bin";
    auto data = std::make_unique<float[]>(dim_ * vec_n_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `bool`

```

    bool CheckOrthogonalMatrix(const DataType *matrix, int dim, DataType tolerance = 1e-5f) {
        for (int i = 0; i < dim; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `CheckOrthogonalMatrix`

```

    bool CheckOrthogonalMatrix(const DataType *matrix, int dim, DataType tolerance = 1e-5f) {
        for (int i = 0; i < dim; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Column`

```
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.0...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Columns`

```
                if (std::abs(dot_product) > tolerance) {
                    LOG_WARN(fmt::format("Columns {} and {} are not orthogonal: dot product =...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Compress`

```

    // Compress data
    mem_usage = 0;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Compute`

```

    // Compute recall
    for (LabelType id = start_i; id < end_i; ++id) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `c_i`

```
        for (size_t d = 0; d < meta.dim(); ++d) {
            bool c_i = code[d / align_size] >> (align_size - 1 - d % align_size) & 1;
            su...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `c_str`

```
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `centroid`

```
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `char`

```

        unsigned char *data_ptr = nullptr;
        size_t file_size = VirtualStore::GetFileSize(filepath);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `class`

```

class RabitqTest : public BaseTest {
public:
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `code`

```
        std::cout << ", compress_vec_ =";
        auto code = vec->compress_vec_;
        size_t sum = 0;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `col`

```
                for (int k = 0; k < dim; ++k) {
                    // 行优先存储：matrix[row][col] = matrix[row*dim + col]
                    dot_product ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `compress_vec_`

```
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm_, vec->sum_, vec->error_);
        std::c...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `const`

```

    bool CheckOrthogonalMatrix(const DataType *matrix, int dim, DataType tolerance = 1e-5f) {
        for (int i = 0; i < dim; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `constexpr`

```

    static constexpr size_t dim_ = 128;
    static constexpr size_t vec_n_ = 8192;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `cout`

```
        meta.Optimize<LabelType>(DenseVectorIter(iter), {}, mem_usage);
        meta.Dump(std::cout);
        const DataType *rom = meta.rom();
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## D

### `DataStore`

```
    using VecStoreType = RabitqL2VecStoreType<DataType>;
    using DataStore = DataStore<VecStoreType, LabelType>;
    using Distance = VecStoreType::...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `DataType`

```
public:
    using DataType = f32;
    using LabelType = i64;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `DenseVectorIter`

```
    }
    auto iter = DenseVectorIter<DataType, LabelType>(data.get(), dim_, vec_n_);
    for (size_t j = 0; j < dim_; ++j) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Distance`

```
    using DataStore = DataStore<VecStoreType, LabelType>;
    using Distance = VecStoreType::Distance;
    auto SIMDFuncL2 = GetSIMD_FUNCTIONS().L2Dis...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Dump`

```
        meta.Optimize<LabelType>(DenseVectorIter(iter), {}, mem_usage);
        meta.Dump(std::cout);
        const DataType *rom = meta.rom();
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `data`

```
import :ut.base_test;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `data_ptr`

```

        unsigned char *data_ptr = nullptr;
        size_t file_size = VirtualStore::GetFileSize(filepath);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `data_store`

```
import :ut.base_test;
import :data_store;
import :vec_store_type;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `dataset`

```

    // generate dataset
    auto data = std::make_unique<float[]>(dim_ * vec_n_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `default_random_engine`

```
    auto data = std::make_unique<float[]>(dim_ * vec_n_);
    std::default_random_engine rng;
    std::uniform_real_distribution<float> distrib_real(1...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `dim`

```

    bool CheckOrthogonalMatrix(const DataType *matrix, int dim, DataType tolerance = 1e-5f) {
        for (int i = 0; i < dim; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `dim_`

```

    static constexpr size_t dim_ = 128;
    static constexpr size_t vec_n_ = 8192;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `dist_func_l2`

```
import :rabitq_vec_store;
import :dist_func_l2;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `distance`

```

TEST_F(RabitqTest, test_distance) {
    using namespace infinity;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `distrib_real`

```
    std::default_random_engine rng;
    std::uniform_real_distribution<float> distrib_real(100, 200);
    for (size_t i = 0; i < dim_ * vec_n_; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `dot`

```
        for (int i = 0; i < dim; ++i) {
            DataType dot_self = 0.0;
            for (int k = 0; k < dim; ++k) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `dot_product`

```
            for (int j = i + 1; j < dim; ++j) {
                DataType dot_product = 0.0;
                for (int k = 0; k < dim; ++k) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `dot_self`

```
        for (int i = 0; i < dim; ++i) {
            DataType dot_self = 0.0;
            for (int k = 0; k < dim; ++k) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## E

### `EXPECT_LT`

```
        for (int d = 0; d < dim_; ++d) {
            EXPECT_LT(std::fabs(centroid[d] - truth_centroid[d]), std::fabs(truth_centroid[d]) * 1e-5);
     ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Estimate`

```

        // Estimate l2 distance by rabitq
        auto estimate_dis = distance(rabitq_query, id, rabitq_store);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `embedding`

```
    for (auto val = iter.Next(); val; val = iter.Next()) {
        const auto &[embedding, offset] = val.value();
        inner.SetVec(insert_n++, emb...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `end_i`

```
    auto rabitq_store = DataStore::Make(vec_n_, 1, dim_, 0, 0);
    auto [start_i, end_i] = rabitq_store.OptAddVec(std::move(iter));

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `endl`

```
                                     std::fabs(centroid[d] - truth_centroid[d]) / truth_centroid[d])
                      << std::endl;
            E...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `error`

```
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `error_`

```
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `estimate`

```
        // Estimate l2 distance by rabitq
        auto estimate_dis = distance(rabitq_query, id, rabitq_store);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `estimate_dis`

```
        // Estimate l2 distance by rabitq
        auto estimate_dis = distance(rabitq_query, id, rabitq_store);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## F

### `FileAccessMode`

```

        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `f32`

```
public:
    using DataType = f32;
    using LabelType = i64;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `fabs`

```
        for (int d = 0; d < dim_; ++d) {
            EXPECT_LT(std::fabs(centroid[d] - truth_centroid[d]), std::fabs(truth_centroid[d]) * 1e-5);
     ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `failed`

```
        if (ret < 0) {
            UnrecoverableError("mmap failed");
        }
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `false`

```
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.000000)", i, dot_self));
                return false;
  ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `file_dir_`

```
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `file_handle`

```

        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `file_size`

```
        unsigned char *data_ptr = nullptr;
        size_t file_size = VirtualStore::GetFileSize(filepath);
        int ret = VirtualStore::MmapFile(fi...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `filepath`

```

    std::string filepath = file_dir_ + "/test_rabitq.bin";
    auto data = std::make_unique<float[]>(dim_ * vec_n_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `float`

```
    std::string filepath = file_dir_ + "/test_rabitq.bin";
    auto data = std::make_unique<float[]>(dim_ * vec_n_);
    std::default_random_engine rn...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `fmt`

```
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.0...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `format`

```
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.0...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `function`

```

    // test function
    {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## G

### `Get`

```
public:
    const std::string file_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `GetFileSize`

```
        unsigned char *data_ptr = nullptr;
        size_t file_size = VirtualStore::GetFileSize(filepath);
        int ret = VirtualStore::MmapFile(fi...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `GetFullTmpDir`

```
public:
    const std::string file_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `GetRowCount`

```
        for (auto split_iter : iters) {
            size_t row_count = split_iter.GetRowCount();
            size_t mem_usage = 0;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `GetSIMD_FUNCTIONS`

```
    using Distance = VecStoreType::Distance;
    auto SIMDFuncL2 = GetSIMD_FUNCTIONS().L2Distance_func_ptr_;
    Distance distance(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `GetSizeInBytes`

```
        RabitqVecStoreInner inner = RabitqVecStoreInner::LoadFromPtr(ptr, 0, meta);
        ASSERT_EQ(inner.GetSizeInBytes(vec_n_, meta), write_mem);
...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `GetVec`

```
    for (size_t i = 0; i < vec_n_; ++i) {
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `generate`

```

    // generate dataset
    auto data = std::make_unique<float[]>(dim_ * vec_n_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `get`

```
    }
    auto iter = DenseVectorIter<DataType, LabelType>(data.get(), dim_, vec_n_);
    for (size_t j = 0; j < dim_; ++j) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Init`

```

    // Init meta
    RabitqVecStoreMeta meta = RabitqVecStoreMeta::Make(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Inner`

```
        using RabitqVecStoreMeta = RabitqVecStoreMeta<DataType, true>;
        using RabitqVecStoreInner = RabitqVecStoreInner<DataType, true>;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `i32`

```
    for (size_t d = 0; d < meta.dim(); ++d) {
        std::cout << " " << (i32)query_code->query_compress_vec_[d];
    }
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `i64`

```
    using DataType = f32;
    using LabelType = i64;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :data_store;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_rabitq;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_rabitq;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `inner`

```

        RabitqVecStoreInner inner = RabitqVecStoreInner::Make(vec_n_, meta, write_mem);
        LOG_INFO(fmt::format("inner: mem_usage {}", write_mem...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `inner_size`

```

        size_t inner_size = 0;
        RabitqVecStoreMeta meta = RabitqVecStoreMeta::Make(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `insert_n`

```
    RabitqVecStoreInner inner = RabitqVecStoreInner::Make(vec_n_, meta, mem_usage);
    size_t insert_n = 0;
    for (auto val = iter.Next(); val; val...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `int`

```

    bool CheckOrthogonalMatrix(const DataType *matrix, int dim, DataType tolerance = 1e-5f) {
        for (int i = 0; i < dim; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `is_rom`

```
            RabitqVecStoreMeta meta = RabitqVecStoreMeta::Make(dim_);
            bool is_rom = CheckOrthogonalMatrix(meta.rom(), meta.dim());
       ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `iter`

```
    }
    auto iter = DenseVectorIter<DataType, LabelType>(data.get(), dim_, vec_n_);
    for (size_t j = 0; j < dim_; ++j) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `iters`

```

        auto iters = DenseVectorIter(iter).split();

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## L

### `L2Distance_func_ptr_`

```
    using Distance = VecStoreType::Distance;
    auto SIMDFuncL2 = GetSIMD_FUNCTIONS().L2Distance_func_ptr_;
    Distance distance(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `LOG_INFO`

```
        RabitqVecStoreInner inner = RabitqVecStoreInner::Make(vec_n_, meta, write_mem);
        LOG_INFO(fmt::format("inner: mem_usage {}", write_mem)...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `LOG_WARN`

```
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.0...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `LabelType`

```
    using DataType = f32;
    using LabelType = i64;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Load`

```

        RabitqVecStoreMeta meta = RabitqVecStoreMeta::Load(*file_handle);
        const DataType *rom = meta.rom();
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `LoadFromPtr`

```

        RabitqVecStoreMeta meta = RabitqVecStoreMeta::LoadFromPtr(ptr);
        const DataType *rom = meta.rom();
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `latest`

```
        for (int d = 0; d < dim_; ++d) {
            std::cout << fmt::format("d: {}, truth centroid: {}, latest centroid: {}, loss: {}",
            ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `length`

```
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.0...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `load`

```

    // load to memory
    {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `loss`

```
        for (int d = 0; d < dim_; ++d) {
            std::cout << fmt::format("d: {}, truth centroid: {}, latest centroid: {}, loss: {}",
            ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## M

### `Make`

```
        for (int i = 0; i < 20; ++i) {
            RabitqVecStoreMeta meta = RabitqVecStoreMeta::Make(dim_);
            bool is_rom = CheckOrthogonal...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `MakeQuery`

```
    // Compress query
    auto query_code = meta.MakeQuery(query.get());
    std::cout << fmt::format("query_raw_norm = {}, query_norm = {}, query_sum...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Meta`

```
    {
        using RabitqVecStoreMeta = RabitqVecStoreMeta<DataType, true>;
        using RabitqVecStoreInner = RabitqVecStoreInner<DataType, true>;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `MetaType`

```
    using RabitqVecStoreInner = VecStoreType::Inner<true>;
    using MetaType = VecStoreType::MetaType;
    constexpr size_t align_size = MetaType::al...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `MmapFile`

```
        size_t file_size = VirtualStore::GetFileSize(filepath);
        int ret = VirtualStore::MmapFile(filepath, data_ptr, file_size);
        if (r...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `make_unique`

```
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `matrix`

```

    bool CheckOrthogonalMatrix(const DataType *matrix, int dim, DataType tolerance = 1e-5f) {
        for (int i = 0; i < dim; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `mem_usage`

```
        RabitqVecStoreMeta meta = RabitqVecStoreMeta::Make(dim_);
        size_t mem_usage = 0;
        meta.Optimize<LabelType>(DenseVectorIter(iter)...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `memory`

```

    // load to memory
    {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `message`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `meta`

```
        for (int i = 0; i < 20; ++i) {
            RabitqVecStoreMeta meta = RabitqVecStoreMeta::Make(dim_);
            bool is_rom = CheckOrthogonal...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `mkdir`

```
        system(("rm -rf " + file_dir_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
    }
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `mmap`

```

    // load to mmap
    {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `move`

```
    auto rabitq_store = DataStore::Make(vec_n_, 1, dim_, 0, 0);
    auto [start_i, end_i] = rabitq_store.OptAddVec(std::move(iter));

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `multiple`

```

    // test optimize by multiple iter
    {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## N

### `Next`

```
    size_t insert_n = 0;
    for (auto val = iter.Next(); val; val = iter.Next()) {
        const auto &[embedding, offset] = val.value();
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `non`

```
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.0...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `norm`

```
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `norm_`

```
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `nullptr`

```

        unsigned char *data_ptr = nullptr;
        size_t file_size = VirtualStore::GetFileSize(filepath);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## O

### `Open`

```

        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `OptAddVec`

```
    auto rabitq_store = DataStore::Make(vec_n_, 1, dim_, 0, 0);
    auto [start_i, end_i] = rabitq_store.OptAddVec(std::move(iter));

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Optimize`

```
        size_t mem_usage = 0;
        meta.Optimize<LabelType>(DenseVectorIter(iter), {}, mem_usage);
        meta.Dump(std::cout);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `offset`

```
    for (auto val = iter.Next(); val; val = iter.Next()) {
        const auto &[embedding, offset] = val.value();
        inner.SetVec(insert_n++, emb...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `optimize`

```

    // test optimize by multiple iter
    {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `orthogonal`

```
                if (std::abs(dot_product) > tolerance) {
                    LOG_WARN(fmt::format("Columns {} and {} are not orthogonal: dot product =...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `output`

```
        auto centroid = std::make_unique<DataType[]>(dim_);
        matrixA_multiply_transpose_matrixB_output_to_C(rot_centroid, rom, 1, meta.dim(), m...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `override`

```
public:
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `product`

```
            for (int j = i + 1; j < dim; ++j) {
                DataType dot_product = 0.0;
                for (int k = 0; k < dim; ++k) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `ptr`

```
    size_t write_mem = 0;
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `public`

```

class RabitqTest : public BaseTest {
public:
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## Q

### `query`

```
    auto data = std::make_unique<float[]>(dim_ * vec_n_);
    auto query = std::make_unique<float[]>(dim_);
    std::default_random_engine rng;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_code`

```
    // Compress query
    auto query_code = meta.MakeQuery(query.get());
    std::cout << fmt::format("query_raw_norm = {}, query_norm = {}, query_sum...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_compress_vec_`

```
                             query_code->query_delta_);
    std::cout << ", query_compress_vec_ =";
    for (size_t d = 0; d < meta.dim(); ++d) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_delta`

```
    auto query_code = meta.MakeQuery(query.get());
    std::cout << fmt::format("query_raw_norm = {}, query_norm = {}, query_sum = {}, query_lower_bou...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_delta_`

```
                             query_code->query_lower_bound_,
                             query_code->query_delta_);
    std::cout << ", query_compres...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_lower_bound`

```
    auto query_code = meta.MakeQuery(query.get());
    std::cout << fmt::format("query_raw_norm = {}, query_norm = {}, query_sum = {}, query_lower_bou...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_lower_bound_`

```
                             query_code->query_sum_,
                             query_code->query_lower_bound_,
                             query_c...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_norm`

```
    auto query_code = meta.MakeQuery(query.get());
    std::cout << fmt::format("query_raw_norm = {}, query_norm = {}, query_sum = {}, query_lower_bou...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_norm_`

```
                             query_code->query_raw_norm_,
                             query_code->query_norm_,
                             query_cod...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_raw_norm`

```
    auto query_code = meta.MakeQuery(query.get());
    std::cout << fmt::format("query_raw_norm = {}, query_norm = {}, query_sum = {}, query_lower_bou...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_raw_norm_`

```
    std::cout << fmt::format("query_raw_norm = {}, query_norm = {}, query_sum = {}, query_lower_bound = {}, query_delta = {}",
                       ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_sum`

```
    auto query_code = meta.MakeQuery(query.get());
    std::cout << fmt::format("query_raw_norm = {}, query_norm = {}, query_sum = {}, query_lower_bou...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `query_sum_`

```
                             query_code->query_norm_,
                             query_code->query_sum_,
                             query_code->qu...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## R

### `RabitqL2VecStoreType`

```
    using namespace infinity;
    using VecStoreType = RabitqL2VecStoreType<DataType>;
    using RabitqVecStoreMeta = VecStoreType::Meta<true>;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `RabitqTest`

```

class RabitqTest : public BaseTest {
public:
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `RabitqVecStoreInner`

```
        using RabitqVecStoreMeta = RabitqVecStoreMeta<DataType, true>;
        using RabitqVecStoreInner = RabitqVecStoreInner<DataType, true>;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `RabitqVecStoreMeta`

```
    {
        using RabitqVecStoreMeta = RabitqVecStoreMeta<DataType, true>;
        using RabitqVecStoreInner = RabitqVecStoreInner<DataType, true>;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `rabitq`

```

module infinity_core:ut.test_rabitq;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `rabitq_query`

```
    }
    auto rabitq_query = rabitq_store.MakeQuery(query.get());

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `rabitq_store`

```
    auto iter = DenseVectorIter<DataType, LabelType>(data.get(), dim_, vec_n_);
    auto rabitq_store = DataStore::Make(vec_n_, 1, dim_, 0, 0);
    au...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `rabitq_vec_store`

```
import :vec_store_type;
import :rabitq_vec_store;
import :dist_func_l2;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `raw_norm`

```
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `raw_norm_`

```
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `recall`

```

    // Compute recall
    for (LabelType id = start_i; id < end_i; ++id) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `reinterpret_cast`

```
        }
        const char *ptr = reinterpret_cast<const char *>(data_ptr);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `ret`

```
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.000000)", i, dot_self));
                return false;
  ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `return`

```
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.000000)", i, dot_self));
                return false;
  ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `rng`

```
    auto data = std::make_unique<float[]>(dim_ * vec_n_);
    std::default_random_engine rng;
    std::uniform_real_distribution<float> distrib_real(1...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `rom`

```
    size_t write_mem = 0;
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `rot_centroid`

```
        const DataType *rom = meta.rom();
        const DataType *rot_centroid = meta.rot_centroid();
        auto centroid = std::make_unique<DataTyp...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `row`

```
                for (int k = 0; k < dim; ++k) {
                    // 行优先存储：matrix[row][col] = matrix[row*dim + col]
                    dot_product ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `row_count`

```
        for (auto split_iter : iters) {
            size_t row_count = split_iter.GetRowCount();
            size_t mem_usage = 0;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## S

### `SIMDFuncL2`

```
    using Distance = VecStoreType::Distance;
    auto SIMDFuncL2 = GetSIMD_FUNCTIONS().L2Distance_func_ptr_;
    Distance distance(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Save`

```
        }
        meta.Save(*file_handle);
        inner.Save(*file_handle, vec_n_, meta);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `SetUp`

```
public:
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `SetVec`

```
        const auto &[embedding, offset] = val.value();
        inner.SetVec(insert_n++, embedding, meta, mem_usage);
    }
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `should`

```
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} (should be 1.0...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `size_t`

```

    static constexpr size_t dim_ = 128;
    static constexpr size_t vec_n_ = 8192;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `split`

```

        auto iters = DenseVectorIter(iter).split();

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `split_iter`

```
        RabitqVecStoreMeta meta = RabitqVecStoreMeta::Make(dim_);
        for (auto split_iter : iters) {
            size_t row_count = split_iter.Ge...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `start_i`

```
    auto rabitq_store = DataStore::Make(vec_n_, 1, dim_, 0, 0);
    auto [start_i, end_i] = rabitq_store.OptAddVec(std::move(iter));

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `static`

```

    static constexpr size_t dim_ = 128;
    static constexpr size_t vec_n_ = 8192;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `status`

```

        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `std`

```
            }
            if (std::abs(dot_self - 1.0) > tolerance) {
                LOG_WARN(fmt::format("Column {} non-unit length: |v|^2 = {:.6f} ...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `string`

```
public:
    const std::string file_dir_ = GetFullTmpDir();

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `sum`

```
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `sum_`

```
        auto vec = inner.GetVec(i, meta);
        std::cout << fmt::format("raw_norm = {}, norm = {}, sum = {}, error = {}", vec->raw_norm_, vec->norm...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `system`

```
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
        system(("mkdir -p " + file_dir_).c_str());
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(RabitqTest, test_simple) {
    using namespace infinity;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `TearDown`

```

    void TearDown() override { system(("rm -rf " + file_dir_).c_str()); }

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `test_compress`

```

TEST_F(RabitqTest, test_compress) {
    using namespace infinity;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `test_distance`

```

TEST_F(RabitqTest, test_distance) {
    using namespace infinity;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `test_rabitq`

```

module infinity_core:ut.test_rabitq;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `test_simple`

```

TEST_F(RabitqTest, test_simple) {
    using namespace infinity;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `tolerance`

```

    bool CheckOrthogonalMatrix(const DataType *matrix, int dim, DataType tolerance = 1e-5f) {
        for (int i = 0; i < dim; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `true`

```

        return true;
    }
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `truth`

```
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `truth_centroid`

```
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `truth_dis`

```
        // Compute truth distance
        auto truth_dis = SIMDFuncL2(query.get(), data.get() + id * dim_, dim_);

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError(status.message());
        }
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `uniform_real_distribution`

```
    std::default_random_engine rng;
    std::uniform_real_distribution<float> distrib_real(100, 200);
    for (size_t i = 0; i < dim_ * vec_n_; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `unique_ptr`

```
    size_t write_mem = 0;
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `unit`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `unsigned`

```

        unsigned char *data_ptr = nullptr;
        size_t file_size = VirtualStore::GetFileSize(filepath);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## V

### `VecStoreType`

```
    using namespace infinity;
    using VecStoreType = RabitqL2VecStoreType<DataType>;
    using RabitqVecStoreMeta = VecStoreType::Meta<true>;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `VirtualStore`

```

        auto [file_handle, status] = VirtualStore::Open(filepath, FileAccessMode::kWrite);
        if (!status.ok()) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `val`

```
    size_t insert_n = 0;
    for (auto val = iter.Next(); val; val = iter.Next()) {
        const auto &[embedding, offset] = val.value();
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `value`

```
    for (auto val = iter.Next(); val; val = iter.Next()) {
        const auto &[embedding, offset] = val.value();
        inner.SetVec(insert_n++, emb...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `vec`

```
import :data_store;
import :vec_store_type;
import :rabitq_vec_store;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `vec_n_`

```
    static constexpr size_t dim_ = 128;
    static constexpr size_t vec_n_ = 8192;
};
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `vec_store_type`

```
import :data_store;
import :vec_store_type;
import :rabitq_vec_store;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `vector`

```

    // Get vector
    for (size_t i = 0; i < vec_n_; ++i) {
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `void`

```
public:
    void SetUp() override {
        system(("rm -rf " + file_dir_).c_str());
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `write_mem`

```

    size_t write_mem = 0;
    std::unique_ptr<DataType[]> write_rom;
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `write_rom`

```
    size_t write_mem = 0;
    std::unique_ptr<DataType[]> write_rom;
    auto truth_centroid = std::make_unique<DataType[]>(dim_);
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_rabitq_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
