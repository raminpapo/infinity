# Keywords Index: test_bmp_fwd_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_sparse/test_bmp_fwd_ut.cpp`
**Total Keywords:** 174

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `AddDoc`

```
                SparseVecRef vec = iter.val();
                fwd1.AddDoc(vec, mem_used);
            }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `Append`

```
            }
            file_handle->Append(buffer.get(), filesize1);
        }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `auto`

```

        auto check = [&](const BMPFwd1 &fwd1, const BMPFwd2 &fwd2) {
            EXPECT_EQ(fwd1.block_size(), fwd2.block_size());
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `BMPBlockID`

```
            EXPECT_EQ(fwd1.block_num(), fwd2.block_num());
            for (BMPBlockID block_id = 0; block_id < BMPBlockID(fwd1.block_num()); ++block_...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `BMPFwd1`

```
    void TestFunc(u32 block_size) {
        using BMPFwd1 = BlockFwd<DataType, IdxType, BMPOwnMem::kTrue>;
        using BMPFwd2 = BlockFwd<DataType, ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `BMPFwd2`

```
        using BMPFwd1 = BlockFwd<DataType, IdxType, BMPOwnMem::kTrue>;
        using BMPFwd2 = BlockFwd<DataType, IdxType, BMPOwnMem::kFalse>;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `BMPFwdTest`

```

class BMPFwdTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `BMPOwnMem`

```
    void TestFunc(u32 block_size) {
        using BMPFwd1 = BlockFwd<DataType, IdxType, BMPOwnMem::kTrue>;
        using BMPFwd2 = BlockFwd<DataType, ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `BaseTest`

```

class BMPFwdTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `BlockFwd`

```
    void TestFunc(u32 block_size) {
        using BMPFwd1 = BlockFwd<DataType, IdxType, BMPOwnMem::kTrue>;
        using BMPFwd2 = BlockFwd<DataType, ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :sparse_util;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `block_id`

```
            EXPECT_EQ(fwd1.block_num(), fwd2.block_num());
            for (BMPBlockID block_id = 0; block_id < BMPBlockID(fwd1.block_num()); ++block_...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `block_num`

```
            EXPECT_EQ(fwd1.block_size(), fwd2.block_size());
            EXPECT_EQ(fwd1.block_num(), fwd2.block_num());
            for (BMPBlockID bl...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `block_offsets`

```
                while (iter1.HasNext() && iter2.HasNext()) {
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `block_offsets2`

```
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value();
                    const auto [term_id2, block_size2, bl...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `block_size`

```
    template <typename DataType, typename IdxType>
    void TestFunc(u32 block_size) {
        using BMPFwd1 = BlockFwd<DataType, IdxType, BMPOwnMem::...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `block_size2`

```
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value();
                    const auto [term_id2, block_size2, bl...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `block_terms1`

```
            for (BMPBlockID block_id = 0; block_id < BMPBlockID(fwd1.block_num()); ++block_id) {
                const auto &block_terms1 = fwd1.GetBl...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `block_terms2`

```
                const auto &block_terms1 = fwd1.GetBlockTerms(block_id);
                const auto &block_terms2 = fwd2.GetBlockTerms(block_id);
    ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `bmp_fwd`

```

module infinity_core:ut.test_bmp_fwd;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `bmp_util`

```
import :sparse_util;
import :bmp_util;
import :sparse_test_util;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `bmpfwd_test1`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `bmpfwd_test2`

```
        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path())...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `buffer`

```
            filesize1 = fwd1.GetSizeInBytes();
            auto buffer = std::make_unique<char[]>(filesize1);
            char *p = buffer.get();
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `buffer2`

```
        }
        std::unique_ptr<char[]> buffer2;
        {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `char`

```
            filesize1 = fwd1.GetSizeInBytes();
            auto buffer = std::make_unique<char[]>(filesize1);
            char *p = buffer.get();
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `check`

```

        auto check = [&](const BMPFwd1 &fwd1, const BMPFwd2 &fwd2) {
            EXPECT_EQ(fwd1.block_size(), fwd2.block_size());
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `class`

```

class BMPFwdTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `compilation_config`

```

import compilation_config;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `const`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## D

### `DataType`

```
protected:
    template <typename DataType, typename IdxType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `dataset`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        auto check = [&](const BMPFwd1 &fwd1, const BMPFwd2 &fwd2) {
            EXPECT_EQ(fwd1.block_size(), fwd2.block_size());
            EXPECT_E...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
                }
                EXPECT_FALSE(iter1.HasNext());
                EXPECT_FALSE(iter2.HasNext());
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## F

### `Failed`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `FileAccessMode`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `f32`

```
        u32 ncol = 1000;
        f32 sparsity = 0.05;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `f64`

```
        u32 block_size = 8;
        TestFunc<f64, i32>(block_size);
    }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `file_handle`

```
import :infinity_exception;
import :local_file_handle;
import third_party;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `filesize1`

```

        size_t filesize1 = 0;
        size_t filesize2 = 0;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `filesize2`

```
        size_t filesize1 = 0;
        size_t filesize2 = 0;
        {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `fmt`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `format`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `fwd1`

```

        auto check = [&](const BMPFwd1 &fwd1, const BMPFwd2 &fwd2) {
            EXPECT_EQ(fwd1.block_size(), fwd2.block_size());
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `fwd2`

```

        auto check = [&](const BMPFwd1 &fwd1, const BMPFwd2 &fwd2) {
            EXPECT_EQ(fwd1.block_size(), fwd2.block_size());
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## G

### `GenerateDataset`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `GetBlockTerms`

```
            for (BMPBlockID block_id = 0; block_id < BMPBlockID(fwd1.block_num()); ++block_id) {
                const auto &block_terms1 = fwd1.GetBl...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `GetSizeInBytes`

```
            }
            filesize1 = fwd1.GetSizeInBytes();
            auto buffer = std::make_unique<char[]>(filesize1);
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `GetSizeToPtr`

```
                char *p0 = nullptr;
                fwd1->GetSizeToPtr(p0);
                char *p1 = nullptr;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `get`

```
            auto buffer = std::make_unique<char[]>(filesize1);
            char *p = buffer.get();
            fwd1.WriteAdv(p);
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## H

### `HasNext`

```
                auto iter2 = block_terms2.Iter();
                while (iter1.HasNext() && iter2.HasNext()) {
                    const auto [term_id...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## I

### `IdxType`

```
protected:
    template <typename DataType, typename IdxType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `Iter`

```
                const auto &block_terms2 = fwd2.GetBlockTerms(block_id);
                auto iter1 = block_terms1.Iter();
                auto iter2 ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `i32`

```
        u32 block_size = 8;
        TestFunc<f32, i32>(block_size);
    }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :sparse_util;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `index`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_bmp_fwd;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_bmp_fwd;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `infinity_exception`

```
import :virtual_store;
import :infinity_exception;
import :local_file_handle;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `iter`

```
                const auto &block_terms2 = fwd2.GetBlockTerms(block_id);
                auto iter1 = block_terms1.Iter();
                auto iter2 ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `iter1`

```
                const auto &block_terms2 = fwd2.GetBlockTerms(block_id);
                auto iter1 = block_terms1.Iter();
                auto iter2 ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `iter2`

```
                auto iter1 = block_terms1.Iter();
                auto iter2 = block_terms2.Iter();
                while (iter1.HasNext() && iter2.Ha...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `LoadFromPtr`

```

            fwd2 = std::make_unique<BMPFwd2>(BMPFwd2::LoadFromPtr(p));
            EXPECT_EQ(p - buffer2.get(), filesize2);
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `local_file_handle`

```
import :infinity_exception;
import :local_file_handle;
import third_party;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## M

### `make_unique`

```
            filesize1 = fwd1.GetSizeInBytes();
            auto buffer = std::make_unique<char[]>(filesize1);
            char *p = buffer.get();
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `mem_used`

```
        {
            size_t mem_used;
            BMPFwd1 fwd1(block_size);
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## N

### `Next`

```
                auto iter2 = block_terms2.Iter();
                while (iter1.HasNext() && iter2.HasNext()) {
                    const auto [term_id...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `ncol`

```
        u32 nrow = 1000;
        u32 ncol = 1000;
        f32 sparsity = 0.05;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `nrow`

```

        u32 nrow = 1000;
        u32 ncol = 1000;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `nullptr`

```
            {
                char *p0 = nullptr;
                fwd1->GetSizeToPtr(p0);
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## O

### `Open`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `open`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `protected`

```
class BMPFwdTest : public BaseTest {
protected:
    template <typename DataType, typename IdxType>
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `public`

```

class BMPFwdTest : public BaseTest {
protected:
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## R

### `Read`

```
        {
            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kRead);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `ReadAdv`

```
            const char *p = buffer.get();
            fwd1 = std::make_unique<BMPFwd1>(BMPFwd1::ReadAdv(p));
            EXPECT_EQ(p - buffer.get(), f...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `SparseMatrix`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `SparseMatrixIter`

```
            BMPFwd1 fwd1(block_size);
            for (SparseMatrixIter iter(dataset); iter.HasNext(); iter.Next()) {
                SparseVecRef vec...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `SparseTestUtil`

```

        const SparseMatrix dataset = SparseTestUtil<DataType, IdxType>::GenerateDataset(nrow, ncol, sparsity, 0.0, 10.0);

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `SparseVecRef`

```
            for (SparseMatrixIter iter(dataset); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = iter.val();
                fwd1.Ad...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `save2_path`

```
        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path())...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `save_path`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `size_t`

```
                    EXPECT_EQ(block_size, block_size2);
                    for (size_t i = 0; i < block_size; ++i) {
                        EXPECT_E...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `sparse_test_util`

```
import :bmp_util;
import :sparse_test_util;
import :bmp_fwd;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `sparse_util`

```
import :ut.base_test;
import :sparse_util;
import :bmp_util;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `sparsity`

```
        u32 ncol = 1000;
        f32 sparsity = 0.05;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `status`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `std`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `string`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(BMPFwdTest, test1) {
    {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `TestFunc`

```
    template <typename DataType, typename IdxType>
    void TestFunc(u32 block_size) {
        using BMPFwd1 = BlockFwd<DataType, IdxType, BMPOwnMem::...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `template`

```
protected:
    template <typename DataType, typename IdxType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `term_id`

```
                while (iter1.HasNext() && iter2.HasNext()) {
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `term_id2`

```
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value();
                    const auto [term_id2, block_size2, bl...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `test1`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `test_bmp_fwd`

```

module infinity_core:ut.test_bmp_fwd;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `third_party`

```
import :local_file_handle;
import third_party;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `tmp_data_path`

```

        std::string save_path = std::string(tmp_data_path()) + "/bmpfwd_test1.index";
        // std::string save2_path = std::string(tmp_data_path()...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `typename`

```
protected:
    template <typename DataType, typename IdxType>
    void TestFunc(u32 block_size) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `UnrecoverableError`

```
            if (!status.ok()) {
                UnrecoverableError(fmt::format("Failed to open file: {}", save_path));
            }
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `u32`

```
    template <typename DataType, typename IdxType>
    void TestFunc(u32 block_size) {
        using BMPFwd1 = BlockFwd<DataType, IdxType, BMPOwnMem::...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `unique_ptr`

```
        }
        std::unique_ptr<BMPFwd1> fwd1;
        {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## V

### `Value`

```
                while (iter1.HasNext() && iter2.HasNext()) {
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `VirtualStore`

```

            auto [file_handle, status] = VirtualStore::Open(save_path, FileAccessMode::kWrite);
            if (!status.ok()) {
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `val`

```
                while (iter1.HasNext() && iter2.HasNext()) {
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `values`

```
                while (iter1.HasNext() && iter2.HasNext()) {
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `values2`

```
                    const auto [term_id, block_size, block_offsets, values] = iter1.Value();
                    const auto [term_id2, block_size2, bl...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `vec`

```
            for (SparseMatrixIter iter(dataset); iter.HasNext(); iter.Next()) {
                SparseVecRef vec = iter.val();
                fwd1.Ad...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `virtual_store`

```
import :bmp_fwd;
import :virtual_store;
import :infinity_exception;
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `void`

```
    template <typename DataType, typename IdxType>
    void TestFunc(u32 block_size) {
        using BMPFwd1 = BlockFwd<DataType, IdxType, BMPOwnMem::...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `WriteAdv`

```
            char *p = buffer.get();
            fwd1.WriteAdv(p);
            EXPECT_EQ(p - buffer.get(), filesize1);
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `WriteToPtr`

```
            char *p2 = buffer2.get();
            fwd1->WriteToPtr(p2);
            EXPECT_EQ(p2 - buffer2.get(), filesize2);
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `while`

```
                auto iter2 = block_terms2.Iter();
                while (iter1.HasNext() && iter2.HasNext()) {
                    const auto [term_id...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_bmp_fwd_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
