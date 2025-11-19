# Keywords Index: batch_or_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/batch_or_iterator_impl.cpp`
**Total Keywords:** 206

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `aligned_alloc`

```
    const auto alloc_bytes = sizeof(u32) * batch_size_ * (2u + 2u * num_iterators);
    aligned_buffer_ = std::aligned_alloc(64, alloc_bytes);
    if ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `aligned_buffer_`

```

// aligned_buffer_: tf * child_num, doc_len * child_num, match_cnt, bm25_score_sum
// vector of f1, f2, bm25_common_score
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `alignment`

```

    // Round down to nearest power of 2 for better memory alignment
    u32 power_of_2 = 1;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `alloc_bytes`

```
    memset_bytes_ = sizeof(u32) * batch_size_ * 2u * num_iterators;
    const auto alloc_bytes = sizeof(u32) * batch_size_ * (2u + 2u * num_iterators)...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `auto`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto tdi = dynamic_cast<const TermDocIterator *>(children_[i].get());
        if (tdi == null...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `avoid`

```
    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `BM25Score`

```
        }
        bm25_score_upper_bound_ += tdi->BM25ScoreUpperBound();
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
        }
        bm25_score_upper_bound_ += tdi->BM25ScoreUpperBound();
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Balance`

```

    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `BatchBM25_func_ptr_`

```
    }
    GetSIMD_FUNCTIONS().BatchBM25_func_ptr_(batch_size_,
                                            children_.size(),
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `BatchDecodeTo`

```
            const auto tdi = dynamic_cast<TermDocIterator *>(child);
            tdi->BatchDecodeTo(buffer_start_doc_id, buffer_end_doc_id, tf_ptr_ + ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `BatchOrIterator`

```
// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `based`

```

    // Calculate optimal batch size based on number of keywords
    batch_size_ = CalculateOptimalBatchSize(static_cast<u32>(num_iterators));
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `batch`

```

module infinity_core:batch_or_iterator.impl;

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `batch_or_iterator`

```

module infinity_core:batch_or_iterator.impl;

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `batch_size_`

```
    // Calculate optimal batch size based on number of keywords
    batch_size_ = CalculateOptimalBatchSize(static_cast<u32>(num_iterators));

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `benefits`

```

    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `better`

```

    // Round down to nearest power of 2 for better memory alignment
    u32 power_of_2 = 1;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `between`

```

    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `bm25_common_score`

```
// aligned_buffer_: tf * child_num, doc_len * child_num, match_cnt, bm25_score_sum
// vector of f1, f2, bm25_common_score

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `bm25_common_score_`

```
        f2_.push_back(f2);
        bm25_common_score_.push_back(bm25_common_score);
    }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `bm25_score_sum`

```

// aligned_buffer_: tf * child_num, doc_len * child_num, match_cnt, bm25_score_sum
// vector of f1, f2, bm25_common_score
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `bm25_score_sum_ptr_`

```
    match_cnt_ptr_ = doc_len_ptr_ + batch_size_ * num_iterators;
    bm25_score_sum_ptr_ = reinterpret_cast<f32 *>(match_cnt_ptr_ + batch_size_);
}
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound_`

```
BatchOrIterator::BatchOrIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_uppe...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `bool`

```

bool BatchOrIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `buffer_end_doc_id`

```
    std::memset(aligned_buffer_, 0, memset_bytes_);
    const auto buffer_end_doc_id = buffer_start_doc_id + batch_size_;
    for (u32 i = 0; i < chil...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `buffer_start_doc_id`

```
        }
        // now buffer_start_doc_id_ <= doc_id_ < doc_id
        if (u32 pos = doc_id - buffer_start_doc_id_; pos < batch_size_) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `buffer_start_doc_id_`

```
        }
        // now buffer_start_doc_id_ <= doc_id_ < doc_id
        if (u32 pos = doc_id - buffer_start_doc_id_; pos < batch_size_) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Calculate`

```
// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `CalculateOptimalBatchSize`

```
// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `cache`

```
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typical L1 cache is 32KB
    const u32 l1_...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `child`

```

// aligned_buffer_: tf * child_num, doc_len * child_num, match_cnt, bm25_score_sum
// vector of f1, f2, bm25_common_score
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `child_doc_id`

```
            child->Next(doc_id);
            const RowID child_doc_id = child->DocID();
            next_buffer_start_doc_id = std::min(next_buffer_st...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `child_num`

```

// aligned_buffer_: tf * child_num, doc_len * child_num, match_cnt, bm25_score_sum
// vector of f1, f2, bm25_common_score
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `children_`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `const`

```
// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `continue`

```
                // no need to decode
                continue;
            }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## D

### `DecodeFrom`

```
    if (next_buffer_start_doc_id != INVALID_ROWID) [[likely]] {
        DecodeFrom(next_buffer_start_doc_id);
    }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `DocID`

```
    for (const auto &child : children_) {
        if (child->DocID() != INVALID_ROWID) {
            child->Next(doc_id);
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `DocIterator`

```

BatchOrIterator::BatchOrIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upp...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Dynamic`

```

// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `data`

```
    const u32 l1_cache_size = 32 * 1024;
    const u32 data_per_keyword = sizeof(u32) * 2; // tf + doc_len per keyword
    const u32 max_batch_for_cac...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `data_per_keyword`

```
    const u32 l1_cache_size = 32 * 1024;
    const u32 data_per_keyword = sizeof(u32) * 2; // tf + doc_len per keyword
    const u32 max_batch_for_cac...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `decode`

```
            if (child_doc_id >= buffer_end_doc_id) {
                // no need to decode
                continue;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `default_values`

```
import :simd_functions;
import :default_values;

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool BatchOrIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `doc_id_`

```
bool BatchOrIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
        if (doc_id_ >= doc_id) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `doc_len`

```
    const u32 l1_cache_size = 32 * 1024;
    const u32 data_per_keyword = sizeof(u32) * 2; // tf + doc_len per keyword
    const u32 max_batch_for_cac...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `doc_len_ptr_`

```
    tf_ptr_ = static_cast<u32 *>(aligned_buffer_);
    doc_len_ptr_ = tf_ptr_ + batch_size_ * num_iterators;
    match_cnt_ptr_ = doc_len_ptr_ + batch...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `down`

```

    // Round down to nearest power of 2 for better memory alignment
    u32 power_of_2 = 1;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `dynamic_cast`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto tdi = dynamic_cast<const TermDocIterator *>(children_[i].get());
        if (tdi == null...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## E

### `efficiency`

```

    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `else`

```
        }
    } else {
        for (const auto &child : children_) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
    bm25_score_upper_bound_ = 0.0f;
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `excessive`

```
    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## F

### `f1_`

```
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
        const auto [f1, f2, bm25_common_score] = tdi->Get_f1_f2_bm25_common_score();
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `f2_`

```
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
        const auto [f1, f2, bm25_common_score] = tdi->Get_f1_f2_bm25_common_score();
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `f32`

```
    }
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * batch_size_ * 2u * num_iterators;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `float`

```

float BatchOrIterator::BM25Score() const { return bm25_score_sum_ptr_[doc_id_ - buffer_start_doc_id_]; }

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `fmt`

```
    if (!aligned_buffer_) {
        UnrecoverableError(fmt::format("{}: Out of memory!", __func__));
    }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `format`

```
    if (!aligned_buffer_) {
        UnrecoverableError(fmt::format("{}: Out of memory!", __func__));
    }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `free`

```

BatchOrIterator::~BatchOrIterator() { std::free(aligned_buffer_); }

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `from`

```
            }
            // now need to search from buffer_start_doc_id_ + batch_size_
            doc_id = buffer_start_doc_id_ + batch_size_;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## G

### `GetEstimateIterateCost`

```
        bm25_score_upper_bound_ += tdi->BM25ScoreUpperBound();
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
        const auto [f1...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `GetSIMD_FUNCTIONS`

```
    }
    GetSIMD_FUNCTIONS().BatchBM25_func_ptr_(batch_size_,
                                            children_.size(),
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Get_f1_f2_bm25_common_score`

```
        estimate_iterate_cost_ += tdi->GetEstimateIterateCost();
        const auto [f1, f2, bm25_common_score] = tdi->Get_f1_f2_bm25_common_score();
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `get`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto tdi = dynamic_cast<const TermDocIterator *>(children_[i].get());
        if (tdi == null...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
bool BatchOrIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
        if (doc_id_ >= doc_id) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `implementation`

```

// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `import`

```

import :batch_or_iterator;
import :index_defines;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :batch_or_iterator;
import :index_defines;
import :term_doc_iterator;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:batch_or_iterator.impl;

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:batch_or_iterator.impl;

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :simd_functions;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `iterators`

```

BatchOrIterator::BatchOrIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upp...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `keyword`

```
// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `keywords`

```
// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `l1_cache_size`

```
    // L1 cache size optimization: typical L1 cache is 32KB
    const u32 l1_cache_size = 32 * 1024;
    const u32 data_per_keyword = sizeof(u32) * 2;...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `likely`

```
bool BatchOrIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
        if (doc_id_ >= doc_id) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `logger`

```
import :multi_doc_iterator;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## M

### `MatchCount`

```

u32 BatchOrIterator::MatchCount() const { return match_cnt_ptr_[doc_id_ - buffer_start_doc_id_]; }

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `Minimum`

```
    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `MultiDocIterator`

```

BatchOrIterator::BatchOrIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upp...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `match_cnt`

```

// aligned_buffer_: tf * child_num, doc_len * child_num, match_cnt, bm25_score_sum
// vector of f1, f2, bm25_common_score
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `match_cnt_ptr_`

```
    doc_len_ptr_ = tf_ptr_ + batch_size_ * num_iterators;
    match_cnt_ptr_ = doc_len_ptr_ + batch_size_ * num_iterators;
    bm25_score_sum_ptr_ = r...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `max`

```
    const u32 data_per_keyword = sizeof(u32) * 2; // tf + doc_len per keyword
    const u32 max_batch_for_cache = l1_cache_size / (data_per_keyword * ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `max_batch_for_cache`

```
    const u32 data_per_keyword = sizeof(u32) * 2; // tf + doc_len per keyword
    const u32 max_batch_for_cache = l1_cache_size / (data_per_keyword * ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `maximum`

```
    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `memory`

```
    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `memset`

```
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * batch_size_ * 2u * num_iterators;
    const auto alloc_bytes = sizeof...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `memset_bytes_`

```
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * batch_size_ * 2u * num_iterators;
    const auto alloc_bytes = sizeof...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `min`

```
    u32 optimal_size = std::max(64u, max_batch_for_cache);
    optimal_size = std::min(optimal_size, 512u);

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `move`

```

BatchOrIterator::BatchOrIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upp...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `multi_doc_iterator`

```
import :term_doc_iterator;
import :multi_doc_iterator;
import :logger;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool BatchOrIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `nearest`

```

    // Round down to nearest power of 2 for better memory alignment
    u32 power_of_2 = 1;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `need`

```
            }
            // now need to search from buffer_start_doc_id_ + batch_size_
            doc_id = buffer_start_doc_id_ + batch_size_;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `next_buffer_start_doc_id`

```
    }
    RowID next_buffer_start_doc_id = INVALID_ROWID;
    for (const auto &child : children_) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `now`

```
        }
        // now buffer_start_doc_id_ <= doc_id_ < doc_id
        if (u32 pos = doc_id - buffer_start_doc_id_; pos < batch_size_) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `nullptr`

```
        auto tdi = dynamic_cast<const TermDocIterator *>(children_[i].get());
        if (tdi == nullptr) {
            UnrecoverableError("BatchOrIte...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `num_iterators`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `num_keywords`

```
// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `number`

```

    // Calculate optimal batch size based on number of keywords
    batch_size_ = CalculateOptimalBatchSize(static_cast<u32>(num_iterators));
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## O

### `Out`

```
    if (!aligned_buffer_) {
        UnrecoverableError(fmt::format("{}: Out of memory!", __func__));
    }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `only`

```
        if (tdi == nullptr) {
            UnrecoverableError("BatchOrIterator only supports TermDocIterator");
        }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `optimal`

```
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
    u32 optimal_size = std::max(64u, max_batch_for_cache);
    opti...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `optimal_size`

```
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
    u32 optimal_size = std::max(64u, max_batch_for_cache);
    opti...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `optimization`

```
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typical L1 cache is 32KB
    const u32 l1_...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## P

### `per`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `pos`

```
        // now buffer_start_doc_id_ <= doc_id_ < doc_id
        if (u32 pos = doc_id - buffer_start_doc_id_; pos < batch_size_) {
            for (; p...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `power`

```

    // Round down to nearest power of 2 for better memory alignment
    u32 power_of_2 = 1;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `power_of_2`

```
    // Round down to nearest power of 2 for better memory alignment
    u32 power_of_2 = 1;
    while (power_of_2 * 2 <= optimal_size) {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `push_back`

```
        const auto [f1, f2, bm25_common_score] = tdi->Get_f1_f2_bm25_common_score();
        f1_.push_back(f1);
        f2_.push_back(f2);
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## R

### `Round`

```

    // Round down to nearest power of 2 for better memory alignment
    u32 power_of_2 = 1;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `RowID`

```

bool BatchOrIterator::Next(RowID doc_id) {
    if (doc_id_ != INVALID_ROWID) [[likely]] {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `reinterpret_cast`

```
    match_cnt_ptr_ = doc_len_ptr_ + batch_size_ * num_iterators;
    bm25_score_sum_ptr_ = reinterpret_cast<f32 *>(match_cnt_ptr_ + batch_size_);
}
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `return`

```

    return power_of_2;
}
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## S

### `SIMD`

```
    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `search`

```
            }
            // now need to search from buffer_start_doc_id_ + batch_size_
            doc_id = buffer_start_doc_id_ + batch_size_;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `simd_functions`

```
import :infinity_exception;
import :simd_functions;
import :default_values;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `size`

```
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typical L1 cache is 32KB
    const u32 l1_...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `size_t`

```
    estimate_iterate_cost_ = {};
    const size_t num_iterators = children_.size();

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `sizeof`

```
    const u32 l1_cache_size = 32 * 1024;
    const u32 data_per_keyword = sizeof(u32) * 2; // tf + doc_len per keyword
    const u32 max_batch_for_cac...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `sizing`

```

// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `static_assert`

```
    }
    static_assert(sizeof(f32) == sizeof(u32));
    memset_bytes_ = sizeof(u32) * batch_size_ * 2u * num_iterators;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `static_cast`

```
    // Calculate optimal batch size based on number of keywords
    batch_size_ = CalculateOptimalBatchSize(static_cast<u32>(num_iterators));

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `supports`

```
        if (tdi == nullptr) {
            UnrecoverableError("BatchOrIterator only supports TermDocIterator");
        }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## T

### `TermDocIterator`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto tdi = dynamic_cast<const TermDocIterator *>(children_[i].get());
        if (tdi == null...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `tdi`

```
    for (size_t i = 0; i < num_iterators; i++) {
        auto tdi = dynamic_cast<const TermDocIterator *>(children_[i].get());
        if (tdi == null...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `term_doc_iterator`

```
import :index_defines;
import :term_doc_iterator;
import :multi_doc_iterator;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `tf_ptr_`

```
    }
    tf_ptr_ = static_cast<u32 *>(aligned_buffer_);
    doc_len_ptr_ = tf_ptr_ + batch_size_ * num_iterators;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `true`

```
        if (doc_id_ >= doc_id) {
            return true;
        }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `typical`

```
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typical L1 cache is 32KB
    const u32 l1_...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (tdi == nullptr) {
            UnrecoverableError("BatchOrIterator only supports TermDocIterator");
        }
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `u32`

```
// Dynamic batch sizing implementation
u32 BatchOrIterator::CalculateOptimalBatchSize(u32 num_keywords) const {
    // L1 cache size optimization: typ...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

BatchOrIterator::BatchOrIterator(std::vector<std::unique_ptr<DocIterator>> &&iterators) : MultiDocIterator(std::move(iterators)) {
    bm25_score_upp...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `usage`

```
    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `vector`

```

    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `vectorization`

```

    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `void`

```
    // Balance between cache efficiency and vectorization benefits
    // Minimum 64 for SIMD efficiency, maximum 512 to avoid excessive memory usage
...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `while`

```
    u32 power_of_2 = 1;
    while (power_of_2 * 2 <= optimal_size) {
        power_of_2 *= 2;
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](batch_or_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
