# Keywords Index: term_doc_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/term_doc_iterator_impl.cpp`
**Total Keywords:** 198

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `access_bm_score_cnt`

```
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", term: " << *term_ptr_
            << "\n    access_bm_score_cnt:...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `access_bm_score_cnt_`

```
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", term: " << *term_ptr_
            << "\n    access_bm_score_cnt:...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `access_score_cnt`

```
            << "\n    access_bm_score_cnt: " << access_bm_score_cnt_ << ", calc_bm_score_cnt: " << calc_bm_score_cnt_
            << "\n    access_sco...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `access_score_cnt_`

```
            << "\n    access_bm_score_cnt: " << access_bm_score_cnt_ << ", calc_bm_score_cnt: " << calc_bm_score_cnt_
            << "\n    access_sco...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `auto`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [doc_cnt, doc_len] = column_length_reader_->GetDocTermCount();
    if (doc_cnt <...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `avg_column_len`

```
    }
    avg_column_len_ = doc_len * 1.0 / doc_cnt;
    total_df_ = doc_cnt;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `avg_column_len_`

```
    }
    avg_column_len_ = doc_len * 1.0 / doc_cnt;
    total_df_ = doc_cnt;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `BM25Score`

```

float TermDocIterator::BlockMaxBM25Score() {
    ++access_bm_score_cnt_;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
    ++block_skip_cnt_;
    if (threshold_ > BM25ScoreUpperBound()) [[unlikely]] {
        doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `BatchDecodeTo`

```

void TermDocIterator::BatchDecodeTo(const RowID buffer_start_doc_id, const RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr) {
    auto iter_do...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `BlockLastDocID`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `BlockMaxBM25Score`

```

float TermDocIterator::BlockMaxBM25Score() {
    ++access_bm_score_cnt_;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_max_bm25_score_cache_`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_max_bm25_score_cache_end_id_`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_max_percentage`

```
        block_max_bm25_score_cache_end_id_ = last_doc_id;
        // bm25_common_score_ / (1.0F + k1 * ((1.0F - b) / block_max_tf + b / block_max_perc...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_max_percentage_u16`

```
        // bm25_common_score_ / (1.0F + k1 * ((1.0F - b) / block_max_tf + b / block_max_percentage / avg_column_len));
        const auto [block_max_t...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_max_tf`

```
        block_max_bm25_score_cache_end_id_ = last_doc_id;
        // bm25_common_score_ / (1.0F + k1 * ((1.0F - b) / block_max_tf + b / block_max_perc...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_skip_cnt`

```
            << "\n    access_score_cnt: " << access_score_cnt_ << ", calc_score_cnt: " << calc_score_cnt_ << ", seek_cnt: " << seek_cnt_
            <...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_skip_cnt_`

```
            << "\n    access_score_cnt: " << access_score_cnt_ << ", calc_score_cnt: " << calc_score_cnt_ << ", seek_cnt: " << seek_cnt_
            <...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_skip_cnt_inner`

```
            << "\n    access_score_cnt: " << access_score_cnt_ << ", calc_score_cnt: " << calc_score_cnt_ << ", seek_cnt: " << seek_cnt_
            <...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `block_skip_cnt_inner_`

```
            << "\n    access_score_cnt: " << access_score_cnt_ << ", calc_score_cnt: " << calc_score_cnt_ << ", seek_cnt: " << seek_cnt_
            <...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `bm25_common_score`

```
    const float smooth_idf = std::log1p((total_df_ - doc_freq_ + 0.5F) / (doc_freq_ + 0.5F));
    bm25_common_score_ = weight_ * smooth_idf * (k1 + 1....
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `bm25_common_score_`

```
    const float smooth_idf = std::log1p((total_df_ - doc_freq_ + 0.5F) / (doc_freq_ + 0.5F));
    bm25_common_score_ = weight_ * smooth_idf * (k1 + 1....
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `bm25_score_cache`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `bm25_score_cache_`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `bm25_score_cache_docid_`

```
    ++access_score_cnt_;
    if (doc_id_ == bm25_score_cache_docid_) [[unlikely]] {
        return bm25_score_cache_;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound`

```
    bm25_common_score_ = weight_ * smooth_idf * (k1 + 1.0F);
    bm25_score_upper_bound_ = bm25_common_score_ * (avg_column_len_ / (avg_column_len_ + ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound_`

```
    bm25_common_score_ = weight_ * smooth_idf * (k1 + 1.0F);
    bm25_score_upper_bound_ = bm25_common_score_ * (avg_column_len_ / (avg_column_len_ + ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `bool`

```

bool TermDocIterator::Next(RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `buffer_end_doc_id`

```

void TermDocIterator::BatchDecodeTo(const RowID buffer_start_doc_id, const RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr) {
    auto iter_do...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `buffer_start_doc_id`

```

void TermDocIterator::BatchDecodeTo(const RowID buffer_start_doc_id, const RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr) {
    auto iter_do...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `calc_bm_score_cnt`

```
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", term: " << *term_ptr_
            << "\n    access_bm_score_cnt:...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `calc_bm_score_cnt_`

```
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", term: " << *term_ptr_
            << "\n    access_bm_score_cnt:...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `calc_score_cnt`

```
            << "\n    access_bm_score_cnt: " << access_bm_score_cnt_ << ", calc_bm_score_cnt: " << calc_bm_score_cnt_
            << "\n    access_sco...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `calc_score_cnt_`

```
            << "\n    access_bm_score_cnt: " << access_bm_score_cnt_ << ", calc_bm_score_cnt: " << calc_bm_score_cnt_
            << "\n    access_sco...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `column`

```
import :term_doc_iterator;
import :column_length_io;
import :logger;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `column_len`

```
import :term_doc_iterator;
import :column_length_io;
import :logger;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `column_length_io`

```
import :term_doc_iterator;
import :column_length_io;
import :logger;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `column_length_reader`

```

void TermDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                   const float...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `column_length_reader_`

```
                                   const float b) {
    column_length_reader_ = std::move(column_length_reader);
    auto [doc_cnt, doc_len] = column_...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `column_name`

```
TermDocIterator::TermDocIterator(std::unique_ptr<PostingIterator> &&iter,
                                 const std::string &column_name,
           ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `column_name_`

```
                                 const FulltextSimilarity ft_similarity)
    : column_name_(column_name), iter_(std::move(iter)), weight_(weight), ft_...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `const`

```
TermDocIterator::TermDocIterator(std::unique_ptr<PostingIterator> &&iter,
                                 const std::string &column_name,
           ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## D

### `Debug`

```
        std::ostringstream oss;
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", term: " << *term_ptr_
          ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `DocID`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `delta`

```
void TermDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                   const float ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `doc_cnt`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [doc_cnt, doc_len] = column_length_reader_->GetDocTermCount();
    if (doc_cnt <...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `doc_freq`

```
    : column_name_(column_name), iter_(std::move(iter)), weight_(weight), ft_similarity_(ft_similarity) {
    doc_freq_ = iter_->GetDocFreq();
    ter...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `doc_freq_`

```
    : column_name_(column_name), iter_(std::move(iter)), weight_(weight), ft_similarity_(ft_similarity) {
    doc_freq_ = iter_->GetDocFreq();
    ter...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `doc_id`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `doc_id_`

```
    assert(doc_id != INVALID_ROWID);
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `doc_len`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [doc_cnt, doc_len] = column_length_reader_->GetDocTermCount();
    if (doc_cnt <...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `doc_len_ptr`

```

void TermDocIterator::BatchDecodeTo(const RowID buffer_start_doc_id, const RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr) {
    auto iter_do...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `duplicate_calc_score_cnt`

```
            << "\n    block_skip_cnt: " << block_skip_cnt_ << " block_skip_cnt_inner: " << block_skip_cnt_inner_;
        if (duplicate_calc_score_cnt...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `duplicate_calc_score_cnt_`

```
            << "\n    block_skip_cnt: " << block_skip_cnt_ << " block_skip_cnt_inner: " << block_skip_cnt_inner_;
        if (duplicate_calc_score_cnt...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `else`

```
        return block_max_bm25_score_cache_;
    } else {
        ++calc_bm_score_cnt_;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
    term_freq_ = 0;
    estimate_iterate_cost_ = {0, doc_freq_};
}
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## F

### `FullTextColumnLengthReader`

```

void TermDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                   const float...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `FulltextSimilarity`

```
                                 const float weight,
                                 const FulltextSimilarity ft_similarity)
    : column_name_(colum...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `false`

```
        if (doc_id_ == INVALID_ROWID)
            return false;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `float`

```
                                 const std::string &column_name,
                                 const float weight,
                                ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `fmt`

```
    if (total_df_ < doc_freq_) {
        UnrecoverableError(fmt::format("total_df_ {} is less than doc_freq_ {}", total_df_, doc_freq_));
    }
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `format`

```
    if (total_df_ < doc_freq_) {
        UnrecoverableError(fmt::format("total_df_ {} is less than doc_freq_ {}", total_df_, doc_freq_));
    }
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `ft_similarity`

```
                                 const float weight,
                                 const FulltextSimilarity ft_similarity)
    : column_name_(colum...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `ft_similarity_`

```
                                 const FulltextSimilarity ft_similarity)
    : column_name_(column_name), iter_(std::move(iter)), weight_(weight), ft_...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## G

### `GetBlockMaxInfo`

```
        // bm25_common_score_ / (1.0F + k1 * ((1.0F - b) / block_max_tf + b / block_max_percentage / avg_column_len));
        const auto [block_max_t...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `GetColumnLength`

```
    const auto tf = iter_->GetCurrentTF();
    const auto doc_len = column_length_reader_->GetColumnLength(doc_id_);
    const float p = f1 + f2 * doc...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `GetCurrentTF`

```
    // bm25_common_score_ * tf / (tf + k1 * (1.0F - b + b * column_len / avg_column_len));
    const auto tf = iter_->GetCurrentTF();
    const auto d...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `GetDocFreq`

```
    : column_name_(column_name), iter_(std::move(iter)), weight_(weight), ft_similarity_(ft_similarity) {
    doc_freq_ = iter_->GetDocFreq();
    ter...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `GetDocTermCount`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [doc_cnt, doc_len] = column_length_reader_->GetDocTermCount();
    if (doc_cnt <...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
bool TermDocIterator::Next(RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `Info`

```
        std::ostringstream oss;
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", term: " << *term_ptr_
          ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `InitBM25Info`

```

void TermDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                   const float...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `import`

```

import :term_doc_iterator;
import :column_length_io;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:term_doc_iterator.impl;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:term_doc_iterator.impl;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `is_final`

```

void TermDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `iter`

```

module infinity_core:term_doc_iterator.impl;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `iter_`

```
                                 const FulltextSimilarity ft_similarity)
    : column_name_(column_name), iter_(std::move(iter)), weight_(weight), ft_...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `iter_doc_id`

```
void TermDocIterator::BatchDecodeTo(const RowID buffer_start_doc_id, const RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr) {
    auto iter_doc...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `LOG_TRACE`

```
TermDocIterator::~TermDocIterator() {
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `last_doc_id`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `likely`

```
    ++access_bm_score_cnt_;
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
       ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `log1p`

```
    }
    const float smooth_idf = std::log1p((total_df_ - doc_freq_ + 0.5F) / (doc_freq_ + 0.5F));
    bm25_common_score_ = weight_ * smooth_idf * (k...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `logger`

```
import :column_length_io;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## M

### `max`

```
    f2 = k1 * b / avg_column_len_;
    f3 = f2 * std::numeric_limits<u16>::max();
    f4 = delta / (k1 + 1.0F);
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `move`

```
                                 const FulltextSimilarity ft_similarity)
    : column_name_(column_name), iter_(std::move(iter)), weight_(weight), ft_...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool TermDocIterator::Next(RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `NextShallow`

```

bool TermDocIterator::NextShallow(RowID doc_id) {
    ++block_skip_cnt_;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `nullptr`

```
        oss << "column: " << column_name_;
        if (term_ptr_ != nullptr) {
            oss << ", term: " << *term_ptr_;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `numeric_limits`

```
    f2 = k1 * b / avg_column_len_;
    f3 = f2 * std::numeric_limits<u16>::max();
    f4 = delta / (k1 + 1.0F);
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `oss`

```
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", te...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `ostream`

```

void TermDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `ostringstream`

```
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", te...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## P

### `PostingIterator`

```

TermDocIterator::TermDocIterator(std::unique_ptr<PostingIterator> &&iter,
                                 const std::string &column_name,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `PrintTree`

```

void TermDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `pos`

```
    while (iter_doc_id < buffer_end_doc_id) {
        const auto pos = iter_doc_id - buffer_start_doc_id;
        const auto tf = iter_->GetCurrentTF(...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `prefix`

```

void TermDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## R

### `RowID`

```

bool TermDocIterator::Next(RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `return`

```
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id == block_max_bm25_score_cache_end_id_) [[likely]] {
        return block_max_bm25_score...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## S

### `SHOULD_LOG_TRACE`

```
TermDocIterator::~TermDocIterator() {
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `SeekDoc`

```
        ++seek_cnt_;
        doc_id_ = iter_->SeekDoc(doc_id);
        if (doc_id_ == INVALID_ROWID)
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `SkipTo`

```
        ++block_skip_cnt_inner_;
        if (!iter_->SkipTo(doc_id)) {
            doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `seek_cnt`

```
            << "\n    access_bm_score_cnt: " << access_bm_score_cnt_ << ", calc_bm_score_cnt: " << calc_bm_score_cnt_
            << "\n    access_sco...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `seek_cnt_`

```
            << "\n    access_bm_score_cnt: " << access_bm_score_cnt_ << ", calc_bm_score_cnt: " << calc_bm_score_cnt_
            << "\n    access_sco...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `smooth_idf`

```
    }
    const float smooth_idf = std::log1p((total_df_ - doc_freq_ + 0.5F) / (doc_freq_ + 0.5F));
    bm25_common_score_ = weight_ * smooth_idf * (k...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `string`

```
TermDocIterator::TermDocIterator(std::unique_ptr<PostingIterator> &&iter,
                                 const std::string &column_name,
           ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## T

### `TermDocIterator`

```

TermDocIterator::TermDocIterator(std::unique_ptr<PostingIterator> &&iter,
                                 const std::string &column_name,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `Threshold`

```
    os << " (bm25_score_upper_bound: " << BM25ScoreUpperBound() << ")";
    os << " (threshold: " << Threshold() << ")";
    os << " (bm25_score_cache...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `ToUint64`

```
    LOG_TRACE(fmt::format("TermDocIterator::BM25Score doc_id: {}, tf: {}, doc_len: {}, p: {}, bm25_score_cache: {}",
                          doc_id_...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `term`

```

module infinity_core:term_doc_iterator.impl;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `term_doc_iterator`

```

module infinity_core:term_doc_iterator.impl;

```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `term_freq_`

```
    doc_freq_ = iter_->GetDocFreq();
    term_freq_ = 0;
    estimate_iterate_cost_ = {0, doc_freq_};
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `term_ptr_`

```
        std::ostringstream oss;
        oss << "TermDocIterator Debug Info:\n    column name: " << column_name_ << ", term: " << *term_ptr_
          ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `tf_ptr`

```

void TermDocIterator::BatchDecodeTo(const RowID buffer_start_doc_id, const RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr) {
    auto iter_do...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `than`

```
    if (total_df_ < doc_freq_) {
        UnrecoverableError(fmt::format("total_df_ {} is less than doc_freq_ {}", total_df_, doc_freq_));
    }
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `threshold`

```

        if (threshold_ <= 0.0f || BM25Score() > threshold_) {
            return true;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `threshold_`

```

        if (threshold_ <= 0.0f || BM25Score() > threshold_) {
            return true;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `total_df`

```
    avg_column_len_ = doc_len * 1.0 / doc_cnt;
    total_df_ = doc_cnt;
    if (total_df_ < doc_freq_) {
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `total_df_`

```
    avg_column_len_ = doc_len * 1.0 / doc_cnt;
    total_df_ = doc_cnt;
    if (total_df_ < doc_freq_) {
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `true`

```
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
    while (true) {
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (doc_cnt <= 0) {
        UnrecoverableError("doc_cnt is <=0");
    }
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `u16`

```
    f2 = k1 * b / avg_column_len_;
    f3 = f2 * std::numeric_limits<u16>::max();
    f4 = delta / (k1 + 1.0F);
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `u32`

```

void TermDocIterator::BatchDecodeTo(const RowID buffer_start_doc_id, const RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr) {
    auto iter_do...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

TermDocIterator::TermDocIterator(std::unique_ptr<PostingIterator> &&iter,
                                 const std::string &column_name,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `unlikely`

```
    ++block_skip_cnt_;
    if (threshold_ > BM25ScoreUpperBound()) [[unlikely]] {
        doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `void`

```

void TermDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                   const float...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `weight`

```
                                 const std::string &column_name,
                                 const float weight,
                                ...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `weight_`

```
                                 const FulltextSimilarity ft_similarity)
    : column_name_(column_name), iter_(std::move(iter)), weight_(weight), ft_...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `while`

```
        return true;
    while (true) {
        ++seek_cnt_;
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
