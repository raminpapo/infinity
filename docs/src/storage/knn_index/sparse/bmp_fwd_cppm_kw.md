# Keywords Index: bmp_fwd.cppm

**Source:** `src/storage/knn_index/sparse/bmp_fwd.cppm`
**Total Keywords:** 239

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `AddDoc`

```

    size_t AddDoc(const SparseVecRef<DataType, IdxType> &doc) {
        std::vector<IdxType> indices;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `auto`

```
        const char *p = ptr_;
        auto block_size = ReadBufAdv<size_t>(p);
        auto term_id = ReadBufAdv<IdxType>(p);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `BMPBlockID`

```

    const BlockTerms &GetBlockTerms(BMPBlockID block_id) const { return block_terms_list_[block_id]; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `BMPBlockOffset`

```

    std::tuple<IdxType, size_t, const BMPBlockOffset *, const DataType *> Value() const {
        const char *p = ptr_;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `BMPDocID`

```
                for (size_t i = 0; i < block_size; ++i) {
                    BMPDocID doc_id = block_offsets[i] + block_id * block_size_;
           ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `BMPOwnMem`

```

template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `Block`

```
template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `BlockFwd`

```

    std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> ToBlockFwd() const {
        std::vector<std::tuple<IdxType,...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `BlockTerms`

```
template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `BlockTermsIter`

```
template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `back`

```
        std::vector<DataType> values_vec;
        block_size_prefix_sum.push_back(0);
        for (auto iter = Iter(); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `begin`

```
        }
        std::sort(term_pairs.begin(), term_pairs.end(), [](const auto &a, const auto &b) { return std::get<0>(a) < std::get<0>(b); });

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_id`

```
        std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> fwd(doc_n);
        for (size_t block_id = 0; block_id < block_terms_list_...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_num`

```

    size_t block_num() const { return block_terms_list_.size(); }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_num_`

```
        ret.block_size_ = ReadBufAdvAligned<size_t>(p);
        ret.block_num_ = ReadBufAdvAligned<size_t>(p);
        ret.offsets_ = ReadBufVecAdvAli...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_offset`

```

        auto *block_offsets = reinterpret_cast<const BMPBlockOffset *>(p);
        auto *values = reinterpret_cast<const DataType *>(block_offsets + ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_offsets`

```

        auto *block_offsets = reinterpret_cast<const BMPBlockOffset *>(p);
        auto *values = reinterpret_cast<const DataType *>(block_offsets + ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_offsets_`

```
                   const DataType *values)
        : block_term_remain_(block_term_remain), block_size_prefix_sum_(block_size_prefix_sum), term_ids_(t...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_offsets_ptr`

```
            IdxType term_id = term_ids[i];
            const BMPBlockOffset *block_offsets_ptr = block_offsets + block_size_prefix_sum[i];
           ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_offsets_vec`

```
        std::vector<IdxType> term_ids;
        std::vector<BMPBlockOffset> block_offsets_vec;
        std::vector<DataType> values_vec;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_size`

```
        const char *p = ptr_;
        auto block_size = ReadBufAdv<size_t>(p);
        auto term_id = ReadBufAdv<IdxType>(p);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_size_`

```
    BlockTermsIter(size_t block_term_remain,
                   const size_t *block_size_prefix_sum,
                   const IdxType *term_ids,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_size_prefix_sum`

```
    BlockTermsIter(size_t block_term_remain,
                   const size_t *block_size_prefix_sum,
                   const IdxType *term_ids,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_size_prefix_sum_`

```
                   const DataType *values)
        : block_term_remain_(block_term_remain), block_size_prefix_sum_(block_size_prefix_sum), term_ids_(t...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_size_sum`

```
        GetSizeInBytesAligned<size_t>(p);
        size_t block_size_sum = 0;
        size_t cnt = 0;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_term_num`

```

    static size_t GetBufferSize(size_t block_term_num, const size_t *block_size_prefix_sum) {
        size_t size = 0;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_term_num_`

```
public:
    IterT Iter() const { return IterT(block_term_num_, block_size_prefix_sum_, term_ids_, block_offsets_, values_); }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_term_remain`

```
public:
    BlockTermsIter(size_t block_term_remain,
                   const size_t *block_size_prefix_sum,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_term_remain_`

```
                   const DataType *values)
        : block_term_remain_(block_term_remain), block_size_prefix_sum_(block_size_prefix_sum), term_ids_(t...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_terms`

```
public:
    BlockTerms(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms)
        : data_len_(Ge...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_terms_list`

```
    using BlockTerms = BlockTerms<DataType, IdxType, BMPOwnMem::kTrue>;
    BlockFwd(size_t block_size, std::vector<BlockTerms> block_terms_list) : bl...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `block_terms_list_`

```
    using BlockTerms = BlockTerms<DataType, IdxType, BMPOwnMem::kTrue>;
    BlockFwd(size_t block_size, std::vector<BlockTerms> block_terms_list) : bl...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `bmp_fwd`

```

export module infinity_core:bmp_fwd;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `bmp_util`

```
import :local_file_handle;
import :bmp_util;
import :knn_result_handler;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `bool`

```

    bool HasNext() const { return ptr_ < ptr_end_; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `break`

```
                if (j == indices.size()) {
                    break;
                }
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `char`

```
public:
    BlockTermsIter(const char *ptr, const char *ptr_end) : ptr_(ptr), ptr_end_(ptr_end) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `class`

```
template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `cnt`

```
        size_t block_size_sum = 0;
        size_t cnt = 0;
        for (auto iter = Iter(); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `common`

```

#include "common/simd/simd_common_intrin_include.h"

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `const`

```
public:
    BlockTermsIter(const char *ptr, const char *ptr_end) : ptr_(ptr), ptr_end_(ptr_end) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## D

### `DataType`

```

template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `data`

```
    BlockTerms(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms)
        : data_len_(GetBufferS...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `data_`

```
    BlockTerms(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms)
        : data_len_(GetBufferS...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `data_len`

```
    BlockTerms(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms)
        : data_len_(GetBufferS...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `data_len_`

```
    BlockTerms(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms)
        : data_len_(GetBufferS...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `default`

```
public:
    TailFwd() = default;
    TailFwd(size_t block_size) { tail_terms_.reserve(block_size); }
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `doc`

```

    size_t AddDoc(const SparseVecRef<DataType, IdxType> &doc) {
        std::vector<IdxType> indices;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `doc_id`

```
                for (size_t i = 0; i < block_size; ++i) {
                    BMPDocID doc_id = block_offsets[i] + block_id * block_size_;
           ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `doc_n`

```

    std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> GetFwd(size_t doc_num, size_t term_num) const {
        size_t doc_n = doc_nu...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `doc_num`

```

    std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> GetFwd(size_t doc_num, size_t term_num) const {
        size_t doc_n = doc_nu...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `emplace_back`

```
        }
        tail_terms_.emplace_back(std::move(indices), std::move(data));
        return tail_terms_.size();
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `empty`

```
        }
        if (!block_offsets.empty()) {
            res.emplace_back(last_term_id, std::move(block_offsets), std::move(scores));
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `end`

```
public:
    BlockTermsIter(const char *ptr, const char *ptr_end) : ptr_(ptr), ptr_end_(ptr_end) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `error`

```
            if (data - p != i64(offsets[i + 1])) {
                UnrecoverableError(fmt::format("BlockFwd LoadFromPtr error: {} != {}", data - p, of...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `export`

```

export module infinity_core:bmp_fwd;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## F

### `Finalize`

```

    std::optional<TailFwd<DataType, IdxType>> Finalize() {
        if (tail_fwd_.GetTailTerms().size() == 0) {
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `first`

```
        for (size_t block_offset = 0; block_offset < block_size; ++block_offset) {
            size_t nnz = tail_terms_[block_offset].first.size();
  ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `fmt`

```
            if (data - p != i64(offsets[i + 1])) {
                UnrecoverableError(fmt::format("BlockFwd LoadFromPtr error: {} != {}", data - p, of...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `format`

```
            if (data - p != i64(offsets[i + 1])) {
                UnrecoverableError(fmt::format("BlockFwd LoadFromPtr error: {} != {}", data - p, of...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `fwd`

```

export module infinity_core:bmp_fwd;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## G

### `GetBlockTerms`

```

    const BlockTerms &GetBlockTerms(BMPBlockID block_id) const { return block_terms_list_[block_id]; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetBufferSize`

```
    BlockTerms(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms)
        : data_len_(GetBufferS...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetFwd`

```

    std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> GetFwd(size_t doc_num, size_t term_num) const {
        size_t doc_n = doc_nu...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetIvtScores`

```

    std::vector<std::vector<DataType>> GetIvtScores(size_t term_num) const {
        std::vector<std::vector<DataType>> res(term_num);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetScores`

```

    std::vector<DataType> GetScores(const SparseVecRef<DataType, IdxType> &query) const {
        size_t tail_size = tail_terms_.size();
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetScoresTail`

```

    std::vector<DataType> GetScoresTail(const SparseVecRef<DataType, IdxType> &query) const { return tail_fwd_.GetScores(query); }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const { return sizeof(data_len_) + data_len_; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetSizeInBytesAligned`

```
    void GetSizeToPtr(char *&p) const {
        GetSizeInBytesAligned<size_t>(p);
        size_t block_size_sum = 0;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetSizeInBytesVecAligned`

```
        }
        GetSizeInBytesVecAligned<size_t>(p, cnt + 1);
        GetSizeInBytesVecAligned<IdxType>(p, cnt);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetSizeToPtr`

```

    void GetSizeToPtr(char *&p) const {
        GetSizeInBytesAligned<size_t>(p);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetTailFwd`

```

    TailFwd<DataType, IdxType> GetTailFwd() { return std::move(tail_fwd_); }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `GetTailTerms`

```

    const std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> &GetTailTerms() const { return tail_terms_; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `get`

```
        : data_len_(GetBufferSize(block_terms)), data_(std::make_unique_for_overwrite<char[]>(data_len_)) {
        char *ptr = data_.get();
        f...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## H

### `HasNext`

```

    bool HasNext() const { return ptr_ < ptr_end_; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## I

### `IdxType`

```

template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `Iter`

```
template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `IterT`

```
class BlockTerms<DataType, IdxType, BMPOwnMem::kTrue> {
    using IterT = BlockTermsIter<DataType, IdxType, BMPOwnMem::kTrue>;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `i32`

```
        data.reserve(doc.nnz_);
        for (i32 i = 0; i < doc.nnz_; ++i) {
            indices.push_back(doc.indices_[i]);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `i64`

```
            block_terms_list.push_back(BlockTerms::ReadFromPtr(data));
            if (data - p != i64(offsets[i + 1])) {
                Unrecoverabl...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `import`

```

import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `include`

```

#include "common/simd/simd_common_intrin_include.h"

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `indices`

```
    size_t AddDoc(const SparseVecRef<DataType, IdxType> &doc) {
        std::vector<IdxType> indices;
        std::vector<DataType> data;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `indices_`

```
        for (i32 i = 0; i < doc.nnz_; ++i) {
            indices.push_back(doc.indices_[i]);
            data.push_back(doc.data_[i]);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `infinity`

```

export module infinity_core:bmp_fwd;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bmp_fwd;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `infinity_exception`

```
import :knn_result_handler;
import :infinity_exception;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `iter`

```
        size_t cnt = 0;
        for (auto iter = Iter(); iter.HasNext(); iter.Next()) {
            auto [term_id, block_size, block_offsets, values] ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `knn_result_handler`

```
import :bmp_util;
import :knn_result_handler;
import :infinity_exception;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `LoadFromPtr`

```

    static BlockFwd LoadFromPtr(const char *&p) {
        std::vector<BlockTerms> block_terms_list;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `last_term_id`

```
        std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> res;
        IdxType last_term_id = -1;
        std::vect...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `local_file_handle`

```
import :sparse_util;
import :local_file_handle;
import :bmp_util;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## M

### `make_unique_for_overwrite`

```
    BlockTerms(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms)
        : data_len_(GetBufferS...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `mem_usage`

```

    std::optional<TailFwd<DataType, IdxType>> AddDoc(const SparseVecRef<DataType, IdxType> &doc, size_t &mem_usage) {
        size_t tail_size = tail...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `memcpy`

```
        std::unique_ptr<char[]> data = std::make_unique_for_overwrite<char[]>(data_len);
        std::memcpy(data.get(), p, data_len);
        p += da...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `mismatch`

```
            if (block_size != values.size()) {
                UnrecoverableError("Block offsets and values size mismatch");
            }
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `move`

```

    BlockTerms(size_t data_len, std::unique_ptr<char[]> data) : data_len_(data_len), data_(std::move(data)) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## N

### `Next`

```

    bool HasNext() const { return ptr_ < ptr_end_; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `nnz`

```
        std::vector<DataType> data;
        indices.reserve(doc.nnz_);
        data.reserve(doc.nnz_);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `nnz_`

```
        std::vector<DataType> data;
        indices.reserve(doc.nnz_);
        data.reserve(doc.nnz_);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `nullopt`

```
        if (tail_size < block_size_) {
            return std::nullopt;
        }
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `nullptr`

```
    size_t block_num_ = 0;
    const size_t *offsets_ = nullptr;
    const char *data_ = nullptr;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## O

### `OwnMem`

```

template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `offset`

```

        auto *block_offsets = reinterpret_cast<const BMPBlockOffset *>(p);
        auto *values = reinterpret_cast<const DataType *>(block_offsets + ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `offsets`

```

        auto *block_offsets = reinterpret_cast<const BMPBlockOffset *>(p);
        auto *values = reinterpret_cast<const DataType *>(block_offsets + ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `offsets_`

```
                   const DataType *values)
        : block_term_remain_(block_term_remain), block_size_prefix_sum_(block_size_prefix_sum), term_ids_(t...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `optional`

```

    std::optional<TailFwd<DataType, IdxType>> AddDoc(const SparseVecRef<DataType, IdxType> &doc, size_t &mem_usage) {
        size_t tail_size = tail...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## P

### `Prefetch`

```

    void Prefetch() const {
        const char *ptr = data_.get();
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `pair`

```
private:
    TailFwd(std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> tail_terms) : tail_terms_(std::move(tail_terms)) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `private`

```

private:
    const char *ptr_;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ptr`

```
public:
    BlockTermsIter(const char *ptr, const char *ptr_end) : ptr_(ptr), ptr_end_(ptr_end) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ptr_`

```
public:
    BlockTermsIter(const char *ptr, const char *ptr_end) : ptr_(ptr), ptr_end_(ptr_end) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ptr_end`

```
public:
    BlockTermsIter(const char *ptr, const char *ptr_end) : ptr_(ptr), ptr_end_(ptr_end) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ptr_end_`

```
public:
    BlockTermsIter(const char *ptr, const char *ptr_end) : ptr_(ptr), ptr_end_(ptr_end) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `public`

```
class BlockTermsIter<DataType, IdxType, BMPOwnMem::kTrue> {
public:
    BlockTermsIter(const char *ptr, const char *ptr_end) : ptr_(ptr), ptr_end_(ptr...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `push_back`

```
        std::vector<DataType> values_vec;
        block_size_prefix_sum.push_back(0);
        for (auto iter = Iter(); iter.HasNext(); iter.Next()) {
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## Q

### `query`

```

    std::vector<DataType> GetScores(const SparseVecRef<DataType, IdxType> &query) const {
        size_t tail_size = tail_terms_.size();
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `query_score`

```
                IdxType query_term = query.indices_[i];
                DataType query_score = query.data_[i];
                while (j < indices.size...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `query_term`

```
            for (i32 i = 0; i < query.nnz_; ++i) {
                IdxType query_term = query.indices_[i];
                DataType query_score = quer...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## R

### `ReadAdv`

```

    static BlockTerms ReadAdv(const char *&p) {
        size_t data_len = ReadBufAdv<size_t>(p);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ReadBuf`

```
        const char *p = ptr_;
        auto block_size = ReadBufAdv<size_t>(p);
        auto term_id = ReadBufAdv<IdxType>(p);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ReadBufAdv`

```
        const char *p = ptr_;
        auto block_size = ReadBufAdv<size_t>(p);
        auto term_id = ReadBufAdv<IdxType>(p);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ReadBufAdvAligned`

```
    static BlockTerms ReadFromPtr(const char *&p) {
        size_t block_term_num = ReadBufAdvAligned<size_t>(p);
        const size_t *block_size_pre...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ReadBufVecAdvAligned`

```
        size_t block_term_num = ReadBufAdvAligned<size_t>(p);
        const size_t *block_size_prefix_sum = ReadBufVecAdvAligned<size_t>(p, block_term...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ReadFromPtr`

```

    static BlockTerms ReadFromPtr(const char *&p) {
        size_t block_term_num = ReadBufAdvAligned<size_t>(p);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `reinterpret_cast`

```

        auto *block_offsets = reinterpret_cast<const BMPBlockOffset *>(p);
        auto *values = reinterpret_cast<const DataType *>(block_offsets + ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `resize`

```
            auto &[indices, data] = tail_terms[i];
            indices.resize(term_num);
            data.resize(term_num);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ret`

```

    bool HasNext() const { return ptr_ < ptr_end_; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `return`

```

    bool HasNext() const { return ptr_ < ptr_end_; }

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `SparseVecRef`

```

    size_t AddDoc(const SparseVecRef<DataType, IdxType> &doc) {
        std::vector<IdxType> indices;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `score`

```
                IdxType term_id = tail_terms_[block_offset].first[i];
                DataType score = tail_terms_[block_offset].second[i];
          ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `scores`

```
        std::vector<BMPBlockOffset> block_offsets;
        std::vector<DataType> scores;
        for (const auto &[term_id, block_offset, score] : ter...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `second`

```
                IdxType term_id = tail_terms_[block_offset].first[i];
                DataType score = tail_terms_[block_offset].second[i];
          ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `simd`

```

#include "common/simd/simd_common_intrin_include.h"

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `simd_common_intrin_include`

```

#include "common/simd/simd_common_intrin_include.h"

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `size`

```

    std::tuple<IdxType, size_t, const BMPBlockOffset *, const DataType *> Value() const {
        const char *p = ptr_;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `size_t`

```

    std::tuple<IdxType, size_t, const BMPBlockOffset *, const DataType *> Value() const {
        const char *p = ptr_;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `sizeof`

```
        auto block_size = ReadBuf<size_t>(ptr_);
        ptr_ += sizeof(block_size) + sizeof(IdxType) + block_size * sizeof(BMPBlockOffset) + block_si...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `sort`

```
        }
        std::sort(term_pairs.begin(), term_pairs.end(), [](const auto &a, const auto &b) { return std::get<0>(a) < std::get<0>(b); });

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `sparse_util`

```

import :sparse_util;
import :local_file_handle;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `static`

```
private:
    static size_t GetBufferSize(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms) {
  ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `swap`

```
        TailFwd<DataType, IdxType> tail_fwd1(block_size_);
        std::swap(tail_fwd1, tail_fwd_);

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## T

### `TailFwd`

```
export template <typename DataType, typename IdxType>
class TailFwd {
private:
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `ToBlockFwd`

```

    std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> ToBlockFwd() const {
        std::vector<std::tuple<IdxType,...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `tail_fwd`

```

    BlockFwd(size_t block_size, std::vector<BlockTerms> block_terms_list, TailFwd<DataType, IdxType> tail_fwd)
        : block_size_(block_size), blo...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `tail_fwd1`

```
        }
        TailFwd<DataType, IdxType> tail_fwd1(block_size_);
        std::swap(tail_fwd1, tail_fwd_);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `tail_fwd_`

```
    BlockFwd(size_t block_size, std::vector<BlockTerms> block_terms_list, TailFwd<DataType, IdxType> tail_fwd)
        : block_size_(block_size), bloc...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `tail_num`

```
    void WriteAdv(char *&p) const {
        size_t tail_num = tail_terms_.size();
        WriteBufAdv<size_t>(p, tail_num);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `tail_size`

```
    std::vector<DataType> GetScores(const SparseVecRef<DataType, IdxType> &query) const {
        size_t tail_size = tail_terms_.size();
        std::...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `tail_terms`

```
private:
    TailFwd(std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> tail_terms) : tail_terms_(std::move(tail_terms)) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `tail_terms_`

```
private:
    TailFwd(std::vector<std::pair<std::vector<IdxType>, std::vector<DataType>>> tail_terms) : tail_terms_(std::move(tail_terms)) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `template`

```

template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `term_id`

```
        auto block_size = ReadBufAdv<size_t>(p);
        auto term_id = ReadBufAdv<IdxType>(p);

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `term_ids`

```
                   const size_t *block_size_prefix_sum,
                   const IdxType *term_ids,
                   const BMPBlockOffset *block_off...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `term_ids_`

```
                   const DataType *values)
        : block_term_remain_(block_term_remain), block_size_prefix_sum_(block_size_prefix_sum), term_ids_(t...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `term_num`

```

    static size_t GetBufferSize(size_t block_term_num, const size_t *block_size_prefix_sum) {
        size_t size = 0;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `term_pairs`

```
    std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> ToBlockFwd() const {
        std::vector<std::tuple<IdxType, ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `tuple`

```

    std::tuple<IdxType, size_t, const BMPBlockOffset *, const DataType *> Value() const {
        const char *p = ptr_;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `typename`

```

template <typename DataType, typename IdxType, BMPOwnMem OwnMem>
class BlockTermsIter;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `UnrecoverableError`

```
            if (block_size != values.size()) {
                UnrecoverableError("Block offsets and values size mismatch");
            }
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `unique_ptr`

```

    BlockTerms(size_t data_len, std::unique_ptr<char[]> data) : data_len_(data_len), data_(std::move(data)) {}

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `using`

```
class BlockTerms<DataType, IdxType, BMPOwnMem::kTrue> {
    using IterT = BlockTermsIter<DataType, IdxType, BMPOwnMem::kTrue>;

```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## V

### `Value`

```

    std::tuple<IdxType, size_t, const BMPBlockOffset *, const DataType *> Value() const {
        const char *p = ptr_;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `values`

```
        auto *block_offsets = reinterpret_cast<const BMPBlockOffset *>(p);
        auto *values = reinterpret_cast<const DataType *>(block_offsets + b...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `values_`

```
        : block_term_remain_(block_term_remain), block_size_prefix_sum_(block_size_prefix_sum), term_ids_(term_ids), block_offsets_(block_offsets),
  ...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `values_ptr`

```
            const BMPBlockOffset *block_offsets_ptr = block_offsets + block_size_prefix_sum[i];
            const DataType *values_ptr = values + bloc...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `values_vec`

```
        std::vector<BMPBlockOffset> block_offsets_vec;
        std::vector<DataType> values_vec;
        block_size_prefix_sum.push_back(0);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `vector`

```
public:
    BlockTerms(const std::vector<std::tuple<IdxType, std::vector<BMPBlockOffset>, std::vector<DataType>>> &block_terms)
        : data_len_(Ge...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `void`

```

    void Next() {
        auto block_size = ReadBuf<size_t>(ptr_);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `WriteAdv`

```

    void WriteAdv(char *&p) const {
        WriteBufAdv(p, data_len_);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `WriteBufAdv`

```
            size_t block_size = block_offsets.size();
            WriteBufAdv(ptr, block_size);
            WriteBufAdv(ptr, term_id);
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `WriteBufAdvAligned`

```
        }
        WriteBufAdvAligned<size_t>(p, term_ids.size());
        WriteBufVecAdvAligned<size_t>(p, block_size_prefix_sum.data(), block_size_pr...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `WriteBufVecAdv`

```
            WriteBufAdv(ptr, term_id);
            WriteBufVecAdv(ptr, block_offsets.data(), block_size);
            WriteBufVecAdv(ptr, values.data(...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `WriteBufVecAdvAligned`

```
        WriteBufAdvAligned<size_t>(p, term_ids.size());
        WriteBufVecAdvAligned<size_t>(p, block_size_prefix_sum.data(), block_size_prefix_sum.s...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `WriteToPtr`

```

    void WriteToPtr(char *&p) const {
        size_t block_size_sum = 0;
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `while`

```
                DataType query_score = query.data_[i];
                while (j < indices.size() && indices[j] < query_term) {
                    ++j...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


## _

### `_mm_prefetch`

```
        const char *ptr = data_.get();
        _mm_prefetch(ptr, _MM_HINT_T0);
    }
```

[↑ Back to docs](bmp_fwd_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
