# Keywords Index: test_bmp_index_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_sparse/test_bmp_index_ut.cpp`
**Total Keywords:** 213

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `ASSERT_EQ`

```
    auto [indices, scores] = index.SearchKnn(query, topk, options);
    ASSERT_EQ(indices.size(), topk);
    ASSERT_EQ(indices[0], 0);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `AddDoc`

```
                auto row_id = iter.row_id();
                index.AddDoc(vec, row_id);
            }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `accuracy`

```

        f32 accuracy_all = 0.9;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `accuracy_all`

```

        f32 accuracy_all = 0.9;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `auto`

```
        const SparseMatrix query_set = SparseTestUtil<DataType, IdxType>::GenerateDataset(query_n, ncol, sparsity, 0.0, 10.0);
        const auto [gt_...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BMPAlg`

```
    void TestFunc(u32 block_size) {
        using BMPAlg1 = BMPAlg<DataType, IdxType, CompressType>;
        using BMPAlg2 = BMPAlg<DataType, IdxType,...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BMPAlg1`

```
    void TestFunc(u32 block_size) {
        using BMPAlg1 = BMPAlg<DataType, IdxType, CompressType>;
        using BMPAlg2 = BMPAlg<DataType, IdxType,...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BMPAlg2`

```
        using BMPAlg1 = BMPAlg<DataType, IdxType, CompressType>;
        using BMPAlg2 = BMPAlg<DataType, IdxType, CompressType, BMPOwnMem::kFalse>;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BMPCompressType`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BMPIndexTest`

```

class BMPIndexTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BMPOptimizeOptions`

```

            BMPOptimizeOptions optimize_options{.topk_ = static_cast<i32>(topk)};
            test_query(index);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BMPOwnMem`

```
        using BMPAlg1 = BMPAlg<DataType, IdxType, CompressType>;
        using BMPAlg2 = BMPAlg<DataType, IdxType, CompressType, BMPOwnMem::kFalse>;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BaseTest`

```

class BMPIndexTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `BmpSearchOptions`

```

        BmpSearchOptions options;
        options.use_lock_ = false;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :bmp_alg;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `block_size`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPAlg1 = BMPAlg<Da...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `bmindex_test1`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmindex_test1.index";
        std::string save2_path = std::string(tmp_data_path()) ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `bmindex_test2`

```
        std::string save_path = std::string(tmp_data_path()) + "/bmindex_test1.index";
        std::string save2_path = std::string(tmp_data_path()) +...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `bmp_alg`

```
import :ut.base_test;
import :bmp_alg;
import :bmp_util;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `bmp_util`

```
import :bmp_alg;
import :bmp_util;
import :sparse_util;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `CheckApproximateKnn`

```

                auto [hit, total] = SparseTestUtil<DataType, IdxType>::CheckApproximateKnn(gt_indices, gt_scores, topk, indices, scores);
           ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `CompressType`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `cassert`

```
#include "unit_test/gtest_expand.h"
#include <cassert>

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `char`

```
        {
            unsigned char *data_ptr = nullptr;
            size_t file_size = VirtualStore::GetFileSize(save2_path);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `class`

```

class BMPIndexTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `const`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);
        const SparseMatrix ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `cout`

```
                // SparseTestUtil<DataType, IdxType>::PrintQuery(query_id, gt_indices, gt_scores, gt_size, indices, scores);
                // std::c...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## D

### `DataType`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `DeleteFile`

```
        if (VirtualStore::Exists(save_path)) {
            VirtualStore::DeleteFile(save_path);
        }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `data`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);
        const SparseMatrix ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `data_ptr`

```
        {
            unsigned char *data_ptr = nullptr;
            size_t file_size = VirtualStore::GetFileSize(save2_path);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `dataset`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);
        const SparseMatrix ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
                auto [indices, scores] = index.SearchKnn(vec, 0 /*topk*/, options);
                EXPECT_EQ(indices.size(), 0);
                EXPE...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
            if (hit_all < total_all * accuracy_all) {
                EXPECT_TRUE(false);
            }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `Exists`

```
        std::string save2_path = std::string(tmp_data_path()) + "/bmindex_test2.index";
        if (VirtualStore::Exists(save_path)) {
            Vir...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## F

### `Failed`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `FileAccessMode`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `f32`

```
        u32 ncol = 1000;
        f32 sparsity = 0.05;
        u32 query_n = 100;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `f64`

```
        u32 block_size = 8;
        TestFunc<f64, i32, BMPCompressType::kCompressed>(block_size);
    }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `failed`

```
            if (ret < 0) {
                UnrecoverableError("mmap failed");
            }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `false`

```
        BmpSearchOptions options;
        options.use_lock_ = false;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `file_handle2`

```

            auto [file_handle2, status2] = VirtualStore::Open(save2_path, FileAccessMode::kWrite);
            if (!status2.ok()) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `file_size`

```
            unsigned char *data_ptr = nullptr;
            size_t file_size = VirtualStore::GetFileSize(save2_path);
            int ret = VirtualStor...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `fmt`

```
                // SparseTestUtil<DataType, IdxType>::PrintQuery(query_id, gt_indices, gt_scores, gt_size, indices, scores);
                // std::c...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `format`

```
                // SparseTestUtil<DataType, IdxType>::PrintQuery(query_id, gt_indices, gt_scores, gt_size, indices, scores);
                // std::c...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## G

### `GenerateDataset`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);
        const SparseMatrix ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `GenerateGroundtruth`

```
        const SparseMatrix query_set = SparseTestUtil<DataType, IdxType>::GenerateDataset(query_n, ncol, sparsity, 0.0, 10.0);
        const auto [gt_...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `GetFileSize`

```
            unsigned char *data_ptr = nullptr;
            size_t file_size = VirtualStore::GetFileSize(save2_path);
            int ret = VirtualStor...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `get`

```
                u32 query_id = iter.row_id();
                const i32 *gt_indices = gt_indices_list.get() + query_id * topk;
                const D...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `gt_indices`

```
        const SparseMatrix query_set = SparseTestUtil<DataType, IdxType>::GenerateDataset(query_n, ncol, sparsity, 0.0, 10.0);
        const auto [gt_...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `gt_indices_list`

```
        const SparseMatrix query_set = SparseTestUtil<DataType, IdxType>::GenerateDataset(query_n, ncol, sparsity, 0.0, 10.0);
        const auto [gt_...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `gt_scores`

```
        const SparseMatrix query_set = SparseTestUtil<DataType, IdxType>::GenerateDataset(query_n, ncol, sparsity, 0.0, 10.0);
        const auto [gt_...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `gt_scores_list`

```
        const SparseMatrix query_set = SparseTestUtil<DataType, IdxType>::GenerateDataset(query_n, ncol, sparsity, 0.0, 10.0);
        const auto [gt_...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `gt_size`

```
        u32 topk = 10;
        // u32 gt_size = std::min(nrow, topk);

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## H

### `HasNext`

```
            u32 total_all = 0;
            for (SparseMatrixIter iter(query_set); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = it...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `hit`

```
            }
            u32 hit_all = 0;
            u32 total_all = 0;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `hit_all`

```
            }
            u32 hit_all = 0;
            u32 total_all = 0;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## I

### `IdxType`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `i16`

```
        u32 block_size = 8;
        TestFunc<f32, i16, BMPCompressType::kCompressed>(block_size);
    }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `i32`

```
                u32 query_id = iter.row_id();
                const i32 *gt_indices = gt_indices_list.get() + query_id * topk;
                const D...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :bmp_alg;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `index`

```

module infinity_core:ut.test_bmp_index;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `indices`

```
        const SparseMatrix query_set = SparseTestUtil<DataType, IdxType>::GenerateDataset(query_n, ncol, sparsity, 0.0, 10.0);
        const auto [gt_...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_bmp_index;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_bmp_index;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `infinity_exception`

```
import :sparse_test_util;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `int`

```

                // SparseTestUtil<DataType, IdxType>::PrintQuery(query_id, gt_indices, gt_scores, gt_size, indices, scores);
                // std::...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `iter`

```
            {
                SparseMatrixIter iter(query_set);
                SparseVecRef vec = iter.val();
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `Load`

```
            }
            auto index = BMPAlg1::Load(*file_handle);

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `LoadFromPtr`

```
            const char *ptr = reinterpret_cast<const char *>(data_ptr);
            auto index = BMPAlg2::LoadFromPtr(ptr, file_size);
            tes...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## M

### `MmapFile`

```
            size_t file_size = VirtualStore::GetFileSize(save2_path);
            int ret = VirtualStore::MmapFile(save2_path, data_ptr, file_size);
 ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `MunmapFile`

```
            test_query(*index);
            VirtualStore::MunmapFile(save2_path);
        }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `min`

```
        u32 topk = 10;
        // u32 gt_size = std::min(nrow, topk);

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `mmap`

```
            if (ret < 0) {
                UnrecoverableError("mmap failed");
            }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## N

### `Next`

```
            u32 total_all = 0;
            for (SparseMatrixIter iter(query_set); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = it...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `ncol`

```
        u32 nrow = 1000;
        u32 ncol = 1000;
        f32 sparsity = 0.05;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `nrow`

```

        u32 nrow = 1000;
        u32 ncol = 1000;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `nullptr`

```
        {
            unsigned char *data_ptr = nullptr;
            size_t file_size = VirtualStore::GetFileSize(save2_path);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## O

### `Open`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `Optimize`

```

            BMPOptimizeOptions optimize_options{.topk_ = static_cast<i32>(topk)};
            test_query(index);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `open`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `optimize_options`

```

            BMPOptimizeOptions optimize_options{.topk_ = static_cast<i32>(topk)};
            test_query(index);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `options`

```

        BmpSearchOptions options;
        options.use_lock_ = false;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## P

### `PrintQuery`

```

                // SparseTestUtil<DataType, IdxType>::PrintQuery(query_id, gt_indices, gt_scores, gt_size, indices, scores);
                // std::...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `protected`

```
class BMPIndexTest : public BaseTest {
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `ptr`

```
        {
            unsigned char *data_ptr = nullptr;
            size_t file_size = VirtualStore::GetFileSize(save2_path);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `public`

```

class BMPIndexTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## Q

### `query`

```
        f32 sparsity = 0.05;
        u32 query_n = 100;
        u32 topk = 10;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `query_data`

```
    std::vector<i32> query_idx = {0, 1};
    std::vector<f32> query_data = {1.0, 1.0};
    SparseVecRef query(query_idx.size(), query_idx.data(), quer...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `query_id`

```

                u32 query_id = iter.row_id();
                const i32 *gt_indices = gt_indices_list.get() + query_id * topk;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `query_idx`

```

    std::vector<i32> query_idx = {0, 1};
    std::vector<f32> query_data = {1.0, 1.0};
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `query_n`

```
        f32 sparsity = 0.05;
        u32 query_n = 100;
        u32 topk = 10;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `query_set`

```
        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);
        const SparseMatrix q...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## R

### `reinterpret_cast`

```
            }
            const char *ptr = reinterpret_cast<const char *>(data_ptr);
            auto index = BMPAlg2::LoadFromPtr(ptr, file_size);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `ret`

```
            size_t file_size = VirtualStore::GetFileSize(save2_path);
            int ret = VirtualStore::MmapFile(save2_path, data_ptr, file_size);
 ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `row_id`

```

                u32 query_id = iter.row_id();
                const i32 *gt_indices = gt_indices_list.get() + query_id * topk;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## S

### `Save`

```
            }
            index.Save(*file_handle);
        }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `SaveToPtr`

```
            }
            index->SaveToPtr(*file_handle2);
        }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `SearchKnn`

```
                SparseVecRef vec = iter.val();
                auto [indices, scores] = index.SearchKnn(vec, 0 /*topk*/, options);
                EXP...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `SparseMatrix`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);
        const SparseMatrix ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `SparseMatrixIter`

```
            {
                SparseMatrixIter iter(query_set);
                SparseVecRef vec = iter.val();
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `SparseTestUtil`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);
        const SparseMatrix ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `SparseVecRef`

```
                SparseMatrixIter iter(query_set);
                SparseVecRef vec = iter.val();
                auto [indices, scores] = index.Search...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `save2_path`

```
        std::string save_path = std::string(tmp_data_path()) + "/bmindex_test1.index";
        std::string save2_path = std::string(tmp_data_path()) +...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `save_path`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmindex_test1.index";
        std::string save2_path = std::string(tmp_data_path()) ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `scores`

```
        const SparseMatrix query_set = SparseTestUtil<DataType, IdxType>::GenerateDataset(query_n, ncol, sparsity, 0.0, 10.0);
        const auto [gt_...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `size`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPAlg1 = BMPAlg<Da...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `size_t`

```
            unsigned char *data_ptr = nullptr;
            size_t file_size = VirtualStore::GetFileSize(save2_path);
            int ret = VirtualStor...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `sparse_test_util`

```
import third_party;
import :sparse_test_util;
import :infinity_exception;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `sparse_util`

```
import :bmp_util;
import :sparse_util;
import third_party;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `sparsity`

```
        u32 ncol = 1000;
        f32 sparsity = 0.05;
        u32 query_n = 100;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `static_cast`

```

            BMPOptimizeOptions optimize_options{.topk_ = static_cast<i32>(topk)};
            test_query(index);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `status`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `status2`

```

            auto [file_handle2, status2] = VirtualStore::Open(save2_path, FileAccessMode::kWrite);
            if (!status2.ok()) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `std`

```
        u32 topk = 10;
        // u32 gt_size = std::min(nrow, topk);

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `string`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmindex_test1.index";
        std::string save2_path = std::string(tmp_data_path()) ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(BMPIndexTest, test1) {
    {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `TestFunc`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPAlg1 = BMPAlg<Da...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `template`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `test1`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmindex_test1.index";
        std::string save2_path = std::string(tmp_data_path()) ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `test2`

```
        std::string save_path = std::string(tmp_data_path()) + "/bmindex_test1.index";
        std::string save2_path = std::string(tmp_data_path()) +...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `test_bmp_index`

```

module infinity_core:ut.test_bmp_index;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `test_query`

```

        auto test_query = [&](const auto &index) {
            {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `third_party`

```
import :sparse_util;
import third_party;
import :sparse_test_util;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `tmp_data_path`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmindex_test1.index";
        std::string save2_path = std::string(tmp_data_path()) ...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `topk`

```
        u32 query_n = 100;
        u32 topk = 10;
        // u32 gt_size = std::min(nrow, topk);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `topk_`

```

            BMPOptimizeOptions optimize_options{.topk_ = static_cast<i32>(topk)};
            test_query(index);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `total`

```
            u32 hit_all = 0;
            u32 total_all = 0;
            for (SparseMatrixIter iter(query_set); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `total_all`

```
            u32 hit_all = 0;
            u32 total_all = 0;
            for (SparseMatrixIter iter(query_set); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `typename`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `u32`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPAlg1 = BMPAlg<Da...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `unsigned`

```
        {
            unsigned char *data_ptr = nullptr;
            size_t file_size = VirtualStore::GetFileSize(save2_path);
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `use_lock_`

```
        BmpSearchOptions options;
        options.use_lock_ = false;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `VirtualStore`

```
        std::string save2_path = std::string(tmp_data_path()) + "/bmindex_test2.index";
        if (VirtualStore::Exists(save_path)) {
            Vir...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `val`

```
                SparseMatrixIter iter(query_set);
                SparseVecRef vec = iter.val();
                auto [indices, scores] = index.Search...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec`

```
                SparseMatrixIter iter(query_set);
                SparseVecRef vec = iter.val();
                auto [indices, scores] = index.Search...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec1`

```

    std::vector<i32> vec1_idx = {0};
    std::vector<f32> vec1_data = {3.0};
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec1_data`

```
    std::vector<i32> vec1_idx = {0};
    std::vector<f32> vec1_data = {3.0};
    SparseVecRef vec1(vec1_idx.size(), vec1_idx.data(), vec1_data.data())...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec1_idx`

```

    std::vector<i32> vec1_idx = {0};
    std::vector<f32> vec1_data = {3.0};
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec2`

```

    std::vector<i32> vec2_idx = {1};
    std::vector<f32> vec2_data = {1.0};
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec2_data`

```
    std::vector<i32> vec2_idx = {1};
    std::vector<f32> vec2_data = {1.0};
    SparseVecRef vec2(vec2_idx.size(), vec2_idx.data(), vec2_data.data())...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec2_idx`

```

    std::vector<i32> vec2_idx = {1};
    std::vector<f32> vec2_data = {1.0};
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec3`

```

    std::vector<i32> vec3_idx = {0, 1};
    std::vector<f32> vec3_data = {1.0, 1.0};
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec3_data`

```
    std::vector<i32> vec3_idx = {0, 1};
    std::vector<f32> vec3_data = {1.0, 1.0};
    SparseVecRef vec3(vec3_idx.size(), vec3_idx.data(), vec3_data...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vec3_idx`

```

    std::vector<i32> vec3_idx = {0, 1};
    std::vector<f32> vec3_data = {1.0, 1.0};
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `vector`

```

    std::vector<i32> query_idx = {0, 1};
    std::vector<f32> query_data = {1.0, 1.0};
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `void`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPAlg1 = BMPAlg<Da...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_index_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
