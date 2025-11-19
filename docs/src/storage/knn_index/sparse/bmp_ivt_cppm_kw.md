# Keywords Index: bmp_ivt.cppm

**Source:** `src/storage/knn_index/sparse/bmp_ivt.cppm`
**Total Keywords:** 187

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `AddBlock`

```

    void AddBlock(BMPBlockID block_id, DataType max_score, size_t &mem_usage) {
        block_ids_.push_back(block_id);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `auto`

```
        size_t num_sum = 0;
        for (const auto *block_data : block_data_list) {
            num_sum += block_data->block_ids_.size();
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `BMPBlockID`

```
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(st...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `BMPCompressType`

```

export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `BMPIvt`

```
export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPIvt {};

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `BMPIvtBase`

```
template <typename DataType>
class BMPIvtBase {
protected:
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `BMPOwnMem`

```

export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `BlockData`

```
export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `BlockPostings`

```
template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockPostingsBase {
public:
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `BlockPostingsBase`

```
template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockPostingsBase {
public:
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `begin`

```
            }
            std::nth_element(term_scores.begin(), term_scores.begin() + topk - 1, term_scores.end(), std::greater<>());
            post...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_data`

```
    static void GetSizeToPtr(char *&p,
                             const std::vector<const BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMe...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_data_list`

```
    static void GetSizeToPtr(char *&p,
                             const std::vector<const BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMe...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_data_num`

```
        const size_t *block_data_prefix_sum = ReadBufVecAdvAligned<size_t>(p, posting_num + 1);
        size_t block_data_num = block_data_prefix_sum[...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_data_prefix_sum`

```
        size_t num_sum = 0;
        std::vector<size_t> block_data_prefix_sum;
        block_data_prefix_sum.push_back(0);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_data_prefix_sum_`

```
    const DataType *kth_score_ = nullptr;
    const size_t *block_data_prefix_sum_ = nullptr;
};
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_data_size`

```
        for (size_t i = 0; i < posting_num; ++i) {
            size_t block_data_size = block_data_prefix_sum[i + 1] - block_data_prefix_sum[i];
     ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_id`

```
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(st...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_ids`

```
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(st...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_ids_`

```
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(std::move(m...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_ids_ptr`

```
        const size_t *block_data_prefix_sum = ReadBufVecAdvAligned<size_t>(p, posting_num + 1);
        std::vector<const BMPBlockID *> block_ids_ptrs...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_ids_ptrs`

```
        const size_t *block_data_prefix_sum = ReadBufVecAdvAligned<size_t>(p, posting_num + 1);
        std::vector<const BMPBlockID *> block_ids_ptrs...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_num`

```

    size_t block_num() const { return block_ids_.size(); }
    const BMPBlockID *block_ids() const { return block_ids_.data(); }
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_size`

```
public:
    BlockData(size_t block_size, const BMPBlockID *block_ids, const DataType *max_scores)
        : block_size_(block_size), block_ids_(block_...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `block_size_`

```
    BlockData(size_t block_size, const BMPBlockID *block_ids, const DataType *max_scores)
        : block_size_(block_size), block_ids_(block_ids), ma...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `bmp_ivt`

```

export module infinity_core:bmp_ivt;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `bmp_util`

```
import :local_file_handle;
import :bmp_util;
import :knn_result_handler;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `CompressType`

```

export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `char`

```
    void Prefetch() const {
        _mm_prefetch((const char *)block_ids_.data(), _MM_HINT_T0);
        _mm_prefetch((const char *)max_scores_.data(),...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `class`

```
export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
class BMPIvt {};

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `common`

```

#include "common/simd/simd_common_intrin_include.h"

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `const`

```

    void Prefetch() const {
        _mm_prefetch((const char *)block_ids_.data(), _MM_HINT_T0);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `continue`

```
                posting.SetKth(topk, 0.0);
                continue;
            }
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## D

### `DataType`

```

export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `data`

```
    void Prefetch() const {
        _mm_prefetch((const char *)block_ids_.data(), _MM_HINT_T0);
        _mm_prefetch((const char *)max_scores_.data(),...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `data_`

```
    static void GetSizeToPtr(char *&p,
                             const std::vector<const BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMe...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `default`

```
public:
    BlockData() = default;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `emplace_back`

```
        for (size_t i = 0; i < posting_num; ++i) {
            res.emplace_back(kths[i], kth_scores[i], std::move(block_data_list[i]));
        }
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `end`

```
            }
            std::nth_element(term_scores.begin(), term_scores.begin() + topk - 1, term_scores.end(), std::greater<>());
            post...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `explicit`

```
private:
    explicit BlockData(std::vector<DataType> max_scores) : max_scores_(std::move(max_scores)) {}

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `export`

```

export module infinity_core:bmp_ivt;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## G

### `GetPostings`

```

    const BlockPostings &GetPostings(size_t term_id) const { return postings_[term_id]; }

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const { return sizeof(size_t) + block_ids_.size() * sizeof(BMPBlockID) + max_scores_.size() * sizeof(DataType); }

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `GetSizeInBytesAligned`

```
    static void GetSizeToPtr(char *&p, const std::vector<BlockPostings> &postings) {
        GetSizeInBytesAligned<size_t>(p);
        GetSizeInBytesV...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `GetSizeInBytesVecAligned`

```
                             const std::vector<const BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMem::kTrue> *> &block_data_list) {
      ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `GetSizeToPtr`

```

    static void GetSizeToPtr(char *&p,
                             const std::vector<const BlockData<DataType, BMPCompressType::kCompressed, BMPOwnM...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `greater`

```
            }
            std::nth_element(term_scores.begin(), term_scores.begin() + topk - 1, term_scores.end(), std::greater<>());
            post...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## I

### `IdxType`

```

    template <typename IdxType>
    void AddBlock(BMPBlockID block_id, const std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> &tai...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `i32`

```
    BlockPostingsBase() = default;
    BlockPostingsBase(i32 kth, DataType kth_score, BlockData<DataType, CompressType, OwnMem> data)
        : kth_(k...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `import`

```

import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `include`

```

#include "common/simd/simd_common_intrin_include.h"

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `indices`

```
        std::unordered_map<IdxType, DataType> max_scores;
        for (const auto &[indices, data] : tail_terms) {
            size_t nnz = indices.si...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `infinity`

```

export module infinity_core:bmp_ivt;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bmp_ivt;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `ivt_scores`

```

    void Optimize(i32 topk, std::vector<std::vector<DataType>> ivt_scores) {
        for (size_t term_id = 0; term_id < ivt_scores.size(); ++term_id)...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `knn_result_handler`

```
import :bmp_util;
import :knn_result_handler;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `kth`

```
    BlockPostingsBase() = default;
    BlockPostingsBase(i32 kth, DataType kth_score, BlockData<DataType, CompressType, OwnMem> data)
        : kth_(k...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `kth_`

```
    BlockPostingsBase() = default;
    BlockPostingsBase(i32 kth, DataType kth_score, BlockData<DataType, CompressType, OwnMem> data)
        : kth_(k...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `kth_score`

```
    BlockPostingsBase() = default;
    BlockPostingsBase(i32 kth, DataType kth_score, BlockData<DataType, CompressType, OwnMem> data)
        : kth_(k...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `kth_score_`

```
    BlockPostingsBase(i32 kth, DataType kth_score, BlockData<DataType, CompressType, OwnMem> data)
        : kth_(kth), kth_score_(kth_score), data_(s...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `kth_scores`

```
        std::vector<i32> kths;
        std::vector<DataType> kth_scores;
        for (const auto &posting : postings) {
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `kths`

```
        WriteBufAdvAligned<size_t>(p, postings.size());
        std::vector<i32> kths;
        std::vector<DataType> kth_scores;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `local_file_handle`

```
import :sparse_util;
import :local_file_handle;
import :bmp_util;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## M

### `max`

```
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(st...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `max_score`

```
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(st...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `max_score_size`

```
    void WriteAdv(char *&p) const {
        size_t max_score_size = max_scores_.size();
        WriteBufAdv<size_t>(p, max_score_size);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `max_scores`

```
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(st...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `max_scores_`

```
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(std::move(m...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `max_scores_ptr`

```
            size_t block_data_size = block_data_prefix_sum[i + 1] - block_data_prefix_sum[i];
            const DataType *max_scores_ptr = ReadBufVecA...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `mem_usage`

```

    void AddBlock(BMPBlockID block_id, DataType max_score, size_t &mem_usage) {
        block_ids_.push_back(block_id);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `move`

```
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(std::move(m...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `nnz`

```
        for (const auto &[indices, data] : tail_terms) {
            size_t nnz = indices.size();
            for (size_t i = 0; i < nnz; ++i) {
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `nth_element`

```
            }
            std::nth_element(term_scores.begin(), term_scores.begin() + topk - 1, term_scores.end(), std::greater<>());
            post...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `nullptr`

```
    size_t posting_size_ = 0;
    const i32 *kth_ = nullptr;
    const DataType *kth_score_ = nullptr;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `num_sum`

```
        GetSizeInBytesVecAligned<size_t>(p, block_data_list.size() + 1);
        size_t num_sum = 0;
        for (const auto *block_data : block_data_...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## O

### `Optimize`

```

    void Optimize(i32 topk, std::vector<std::vector<DataType>> ivt_scores) {
        for (size_t term_id = 0; term_id < ivt_scores.size(); ++term_id)...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `OwnMem`

```

export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## P

### `Prefetch`

```

    void Prefetch() const {
        _mm_prefetch((const char *)block_ids_.data(), _MM_HINT_T0);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `pair`

```
    template <typename IdxType>
    void AddBlock(BMPBlockID block_id, const std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> &tail...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `posting`

```

    static std::vector<BlockData> ReadFromPtr(const char *&p, size_t posting_num) {
        std::vector<BlockData> res;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `posting_num`

```

    static std::vector<BlockData> ReadFromPtr(const char *&p, size_t posting_num) {
        std::vector<BlockData> res;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `posting_size`

```
    void WriteAdv(char *&p) const {
        size_t posting_size = postings_.size();
        WriteBufAdv<size_t>(p, posting_size);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `posting_size_`

```
protected:
    size_t posting_size_ = 0;
    const i32 *kth_ = nullptr;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `postings`

```

    static void GetSizeToPtr(char *&p, const std::vector<BlockPostings> &postings) {
        GetSizeInBytesAligned<size_t>(p);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `postings_`

```

    BMPIvt(std::vector<BlockPostings> postings) : postings_(std::move(postings)) {}

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `private`

```
struct BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMem::kTrue> {
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<Dat...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `protected`

```

protected:
    BlockData<DataType, CompressType, OwnMem> data_;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `public`

```

public:
    BlockData() = default;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `push_back`

```
    void AddBlock(BMPBlockID block_id, DataType max_score, size_t &mem_usage) {
        block_ids_.push_back(block_id);
        max_scores_.push_back(...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## R

### `ReadAdv`

```

    static BlockData ReadAdv(const char *&p) {
        BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMem::kTrue> res;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `ReadBufAdv`

```
        BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMem::kTrue> res;
        size_t max_score_size = ReadBufAdv<size_t>(p);
        res.bl...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `ReadBufAdvAligned`

```
        std::vector<BlockPostings> res;
        size_t posting_num = ReadBufAdvAligned<size_t>(p);
        const i32 *kths = ReadBufVecAdvAligned<i32>...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `ReadBufVecAdvAligned`

```
        std::vector<BlockData> res;
        const size_t *block_data_prefix_sum = ReadBufVecAdvAligned<size_t>(p, posting_num + 1);
        std::vecto...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `ReadFromPtr`

```

    static std::vector<BlockData> ReadFromPtr(const char *&p, size_t posting_num) {
        std::vector<BlockData> res;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `resize`

```
        size_t max_score_size = ReadBufAdv<size_t>(p);
        res.block_ids_.resize(max_score_size);
        res.max_scores_.resize(max_score_size);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `ret`

```

    size_t GetSizeInBytes() const { return sizeof(size_t) + block_ids_.size() * sizeof(BMPBlockID) + max_scores_.size() * sizeof(DataType); }

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `return`

```

    size_t GetSizeInBytes() const { return sizeof(size_t) + block_ids_.size() * sizeof(BMPBlockID) + max_scores_.size() * sizeof(DataType); }

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `SetKth`

```

    void SetKth(i32 kth, DataType kth_score) {
        kth_ = kth;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `score`

```
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(st...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `simd`

```

#include "common/simd/simd_common_intrin_include.h"

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `simd_common_intrin_include`

```

#include "common/simd/simd_common_intrin_include.h"

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `size`

```

    void AddBlock(BMPBlockID block_id, DataType max_score, size_t &mem_usage) {
        block_ids_.push_back(block_id);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `size_t`

```

    void AddBlock(BMPBlockID block_id, DataType max_score, size_t &mem_usage) {
        block_ids_.push_back(block_id);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `sizeof`

```
        max_scores_.push_back(max_score);
        mem_usage += (sizeof(BMPBlockID) + sizeof(DataType));
    }
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `sparse_util`

```

import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `static`

```

    static BlockData ReadAdv(const char *&p) {
        BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMem::kTrue> res;
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `struct`

```
export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## T

### `tail_terms`

```
    template <typename IdxType>
    void AddBlock(BMPBlockID block_id, const std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> &tail...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `template`

```

export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `term_id`

```
            for (size_t i = 0; i < nnz; ++i) {
                IdxType term_id = indices[i];
                DataType score = data[i];
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `term_num`

```
    BMPIvt() {}
    BMPIvt(size_t term_num) : postings_(term_num) {}

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `term_scores`

```
            auto &posting = postings_[term_id];
            auto &term_scores = ivt_scores[term_id];
            if ((i32)term_scores.size() < topk) {
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `tie`

```
        BMPIvt ret{};
        std::tie(ret.posting_size_, ret.kth_, ret.kth_score_) = BlockPostings::ReadFromPtr(p);
        std::tie(ret.block_data_p...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `topk`

```

    DataType kth(i32 topk) const { return topk == kth_ ? kth_score_ : 0.0; }

```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `tuple`

```

    static std::tuple<const size_t *, const BMPBlockID *, const DataType *> ReadFromPtr(const char *&p, size_t posting_num) {
        const size_t *b...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `typename`

```

export template <typename DataType, BMPCompressType CompressType, BMPOwnMem OwnMem>
struct BlockData {};
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `unordered_map`

```
    void AddBlock(BMPBlockID block_id, const std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> &tail_terms, size_t &mem_usage) {
   ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `using`

```
struct BlockPostings<DataType, CompressType, BMPOwnMem::kTrue> : public BlockPostingsBase<DataType, CompressType, BMPOwnMem::kTrue> {
    using BlockD...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `vector`

```
private:
    BlockData(std::vector<BMPBlockID> block_ids, std::vector<DataType> max_scores)
        : block_ids_(std::move(block_ids)), max_scores_(st...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `void`

```

    void AddBlock(BMPBlockID block_id, DataType max_score, size_t &mem_usage) {
        block_ids_.push_back(block_id);
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `WriteAdv`

```

    void WriteAdv(char *&p) const {
        size_t max_score_size = max_scores_.size();
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `WriteBufAdv`

```
        size_t max_score_size = max_scores_.size();
        WriteBufAdv<size_t>(p, max_score_size);
        WriteBufVecAdv(p, block_ids_.data(), block...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `WriteBufAdvAligned`

```
    static void WriteToPtr(char *&p, const std::vector<BlockPostings> &postings) {
        WriteBufAdvAligned<size_t>(p, postings.size());
        std...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `WriteBufVecAdv`

```
        WriteBufAdv<size_t>(p, max_score_size);
        WriteBufVecAdv(p, block_ids_.data(), block_ids_.size());
        WriteBufVecAdv(p, max_scores_...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `WriteBufVecAdvAligned`

```
        }
        WriteBufVecAdvAligned<size_t>(p, block_data_prefix_sum.data(), block_data_prefix_sum.size());
        for (const auto *block_data : ...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `WriteToPtr`

```

    static void WriteToPtr(char *&p,
                           const std::vector<const BlockData<DataType, BMPCompressType::kCompressed, BMPOwnMem::...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


## _

### `_mm_prefetch`

```
    void Prefetch() const {
        _mm_prefetch((const char *)block_ids_.data(), _MM_HINT_T0);
        _mm_prefetch((const char *)max_scores_.data(),...
```

[↑ Back to docs](bmp_ivt_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
