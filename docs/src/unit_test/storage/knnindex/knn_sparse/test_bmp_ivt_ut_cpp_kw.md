# Keywords Index: test_bmp_ivt_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_sparse/test_bmp_ivt_ut.cpp`
**Total Keywords:** 181

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `AddBlock`

```
                    const auto &tail_terms = tail_fwd1->GetTailTerms();
                    ivt1.AddBlock(block_id, tail_terms, mem_used);
           ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `AddDoc`

```
                SparseVecRef vec = iter.val();
                size_t tail_size = tail_fwd->AddDoc(vec);
                if (tail_size >= block_size) ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `Append`

```
            }
            file_handle->Append(buffer.get(), filesize1);
        }
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `auto`

```

        auto check = [&](const BMPIvt1 &ivt1, const BMPIvt2 &ivt2, BMPBlockID block_num) {
            for (BMPBlockID block_id = 0; block_id < block...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `BMPBlockID`

```

        auto check = [&](const BMPIvt1 &ivt1, const BMPIvt2 &ivt2, BMPBlockID block_num) {
            for (BMPBlockID block_id = 0; block_id < block...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `BMPCompressType`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `BMPIvt`

```

class BMPIvtTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `BMPIvt1`

```
    void TestFunc(u32 block_size) {
        using BMPIvt1 = BMPIvt<DataType, CompressType, BMPOwnMem::kTrue>;
        using BMPIvt2 = BMPIvt<DataType,...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `BMPIvt2`

```
        using BMPIvt1 = BMPIvt<DataType, CompressType, BMPOwnMem::kTrue>;
        using BMPIvt2 = BMPIvt<DataType, CompressType, BMPOwnMem::kFalse>;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `BMPIvtTest`

```

class BMPIvtTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `BMPOwnMem`

```
    void TestFunc(u32 block_size) {
        using BMPIvt1 = BMPIvt<DataType, CompressType, BMPOwnMem::kTrue>;
        using BMPIvt2 = BMPIvt<DataType,...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `BaseTest`

```

class BMPIvtTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :sparse_util;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `block_data1`

```
                EXPECT_EQ(postings1.kth_score_, postings2.kth_score_);
                const auto &block_data1 = postings1.data();
                con...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `block_data2`

```
                const auto &block_data1 = postings1.data();
                const auto &block_data2 = postings2.data();
                if constexpr (...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `block_id`

```
        auto check = [&](const BMPIvt1 &ivt1, const BMPIvt2 &ivt2, BMPBlockID block_num) {
            for (BMPBlockID block_id = 0; block_id < block_...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `block_ids`

```
                    for (size_t i = 0; i < block_data1.block_num(); ++i) {
                        EXPECT_EQ(block_data1.block_ids()[i], block_data2.b...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `block_num`

```

        auto check = [&](const BMPIvt1 &ivt1, const BMPIvt2 &ivt2, BMPBlockID block_num) {
            for (BMPBlockID block_id = 0; block_id < block...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `block_size`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPIvt1 = BMPIvt<Da...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `bmp_fwd`

```
import :bmp_ivt;
import :bmp_fwd;
import :virtual_store;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `bmp_ivt`

```

module infinity_core:ut.test_bmp_ivt;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `bmp_util`

```
import :sparse_util;
import :bmp_util;
import :sparse_test_util;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `bmpivt_test1`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `bmpivt_test2`

```
        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path())...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `buffer`

```
            filesize1 = ivt1.GetSizeInBytes();
            auto buffer = std::make_unique<char[]>(filesize1);
            char *p = buffer.get();
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `buffer2`

```
        }
        std::unique_ptr<char[]> buffer2;
        {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `CompressType`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `char`

```
            filesize1 = ivt1.GetSizeInBytes();
            auto buffer = std::make_unique<char[]>(filesize1);
            char *p = buffer.get();
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `check`

```

        auto check = [&](const BMPIvt1 &ivt1, const BMPIvt2 &ivt2, BMPBlockID block_num) {
            for (BMPBlockID block_id = 0; block_id < block...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `class`

```

class BMPIvtTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `const`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `constexpr`

```
                const auto &block_data2 = postings2.data();
                if constexpr (CompressType == BMPCompressType::kCompressed) {
            ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## D

### `DataType`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `data`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `dataset`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
                const auto &postings2 = ivt2.GetPostings(block_id);
                EXPECT_EQ(postings1.kth_, postings2.kth_);
                EXPECT_...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `else`

```
                    }
                } else {
                    EXPECT_EQ(block_data1.block_num(), block_data2.block_num());
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## F

### `Failed`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `FileAccessMode`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `f32`

```
        u32 ncol = 1000;
        f32 sparsity = 0.05;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `f64`

```
        u32 block_size = 8;
        TestFunc<f64, i32, BMPCompressType::kCompressed>(block_size);
    }
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `file_handle`

```
import :infinity_exception;
import :local_file_handle;
import third_party;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `filesize1`

```

        size_t filesize1 = 0;
        size_t filesize2 = 0;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `filesize2`

```
        size_t filesize1 = 0;
        size_t filesize2 = 0;
        BMPBlockID block_id = 0;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `fmt`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `format`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## G

### `GenerateDataset`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `GetPostings`

```
            for (BMPBlockID block_id = 0; block_id < block_num; ++block_id) {
                const auto &postings1 = ivt1.GetPostings(block_id);
    ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `GetSizeInBytes`

```

            filesize1 = ivt1.GetSizeInBytes();
            auto buffer = std::make_unique<char[]>(filesize1);
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `GetSizeToPtr`

```
                char *p0 = nullptr;
                ivt1->GetSizeToPtr(p0);
                char *p1 = nullptr;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `GetTailTerms`

```
                    std::swap(tail_fwd1, tail_fwd);
                    const auto &tail_terms = tail_fwd1->GetTailTerms();
                    ivt1.A...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `get`

```
            auto buffer = std::make_unique<char[]>(filesize1);
            char *p = buffer.get();
            ivt1.WriteAdv(p);
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## H

### `HasNext`

```
            auto tail_fwd = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
            for (SparseMatrixIter iter(dataset); iter.HasNext();...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## I

### `IdxType`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `i32`

```
        u32 block_size = 8;
        TestFunc<f32, i32, BMPCompressType::kCompressed>(block_size);
    }
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :sparse_util;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `index`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_bmp_ivt;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_bmp_ivt;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `infinity_exception`

```
import :virtual_store;
import :infinity_exception;
import :local_file_handle;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `iter`

```
            auto tail_fwd = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
            for (SparseMatrixIter iter(dataset); iter.HasNext();...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `ivt1`

```

        auto check = [&](const BMPIvt1 &ivt1, const BMPIvt2 &ivt2, BMPBlockID block_num) {
            for (BMPBlockID block_id = 0; block_id < block...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `ivt2`

```

        auto check = [&](const BMPIvt1 &ivt1, const BMPIvt2 &ivt2, BMPBlockID block_num) {
            for (BMPBlockID block_id = 0; block_id < block...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `kth_`

```
                const auto &postings2 = ivt2.GetPostings(block_id);
                EXPECT_EQ(postings1.kth_, postings2.kth_);
                EXPECT_...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `kth_score_`

```
                EXPECT_EQ(postings1.kth_, postings2.kth_);
                EXPECT_EQ(postings1.kth_score_, postings2.kth_score_);
                cons...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `local_file_handle`

```
import :infinity_exception;
import :local_file_handle;
import third_party;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## M

### `make_unique`

```
            BMPIvt1 ivt1(ncol);
            auto tail_fwd = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
            for (SparseMatrixIte...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `max_scores`

```
                        EXPECT_EQ(block_data1.block_ids()[i], block_data2.block_ids()[i]);
                        EXPECT_EQ(block_data1.max_scores()[...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `mem_used`

```
        {
            size_t mem_used;
            BMPIvt1 ivt1(ncol);
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## N

### `Next`

```
            auto tail_fwd = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
            for (SparseMatrixIter iter(dataset); iter.HasNext();...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `ncol`

```
        u32 nrow = 1000;
        u32 ncol = 1000;
        f32 sparsity = 0.05;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `nrow`

```

        u32 nrow = 1000;
        u32 ncol = 1000;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `nullptr`

```
            {
                char *p0 = nullptr;
                ivt1->GetSizeToPtr(p0);
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## O

### `Open`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `open`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `postings1`

```
            for (BMPBlockID block_id = 0; block_id < block_num; ++block_id) {
                const auto &postings1 = ivt1.GetPostings(block_id);
    ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `postings2`

```
                const auto &postings1 = ivt1.GetPostings(block_id);
                const auto &postings2 = ivt2.GetPostings(block_id);
              ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `protected`

```
class BMPIvtTest : public BaseTest {
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `public`

```

class BMPIvtTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## R

### `Read`

```
        {
            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kRead);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `ReadAdv`

```
            const char *p = buffer.get();
            ivt1 = std::make_unique<BMPIvt1>(BMPIvt1::ReadAdv(p));
            EXPECT_EQ(p - buffer.get(), f...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `ReadFromPtr`

```

            ivt2 = std::make_unique<BMPIvt2>(BMPIvt2::ReadFromPtr(p2));
            EXPECT_EQ(p2 - buffer2.get(), filesize2);
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `SparseMatrix`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `SparseMatrixIter`

```
            auto tail_fwd = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
            for (SparseMatrixIter iter(dataset); iter.HasNext();...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `SparseTestUtil`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `SparseVecRef`

```
            for (SparseMatrixIter iter(dataset); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = iter.val();
                size_t ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `save2_path`

```
        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path())...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `save_path`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `size_t`

```
                    EXPECT_EQ(block_data1.block_num(), block_data2.block_num());
                    for (size_t i = 0; i < block_data1.block_num(); +...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `sparse_test_util`

```
import :bmp_util;
import :sparse_test_util;
import :bmp_ivt;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `sparse_util`

```
import :ut.base_test;
import :sparse_util;
import :bmp_util;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `sparsity`

```
        u32 ncol = 1000;
        f32 sparsity = 0.05;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `status`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `std`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `string`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `swap`

```
                    auto tail_fwd1 = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
                    std::swap(tail_fwd1, tail_fwd);
   ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(BMPIvtTest, test1) {
    {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `TailFwd`

```
            BMPIvt1 ivt1(ncol);
            auto tail_fwd = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
            for (SparseMatrixIte...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `TestFunc`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPIvt1 = BMPIvt<Da...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `tail_fwd`

```
            BMPIvt1 ivt1(ncol);
            auto tail_fwd = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
            for (SparseMatrixIte...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `tail_fwd1`

```
                if (tail_size >= block_size) {
                    auto tail_fwd1 = std::make_unique<TailFwd<DataType, IdxType>>(block_size);
        ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `tail_size`

```
                SparseVecRef vec = iter.val();
                size_t tail_size = tail_fwd->AddDoc(vec);
                if (tail_size >= block_size) ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `tail_terms`

```
                    std::swap(tail_fwd1, tail_fwd);
                    const auto &tail_terms = tail_fwd1->GetTailTerms();
                    ivt1.A...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `template`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `test1`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `test_bmp_ivt`

```

module infinity_core:ut.test_bmp_ivt;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `third_party`

```
import :local_file_handle;
import third_party;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `tmp_data_path`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpivt_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `typename`

```
protected:
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `u32`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPIvt1 = BMPIvt<Da...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `unique_ptr`

```
        }
        std::unique_ptr<BMPIvt1> ivt1;
        {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `VirtualStore`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `val`

```
            for (SparseMatrixIter iter(dataset); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = iter.val();
                size_t ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `vec`

```
            for (SparseMatrixIter iter(dataset); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = iter.val();
                size_t ...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `virtual_store`

```
import :bmp_fwd;
import :virtual_store;
import :infinity_exception;
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `void`

```
    template <typename DataType, typename IdxType, BMPCompressType CompressType>
    void TestFunc(u32 block_size) {
        using BMPIvt1 = BMPIvt<Da...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `WriteAdv`

```
            char *p = buffer.get();
            ivt1.WriteAdv(p);
            EXPECT_EQ(p - buffer.get(), filesize1);
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `WriteToPtr`

```
            char *p2 = buffer2.get();
            ivt1->WriteToPtr(p2);
            EXPECT_EQ(p2 - buffer2.get(), filesize2);
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_ivt_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
