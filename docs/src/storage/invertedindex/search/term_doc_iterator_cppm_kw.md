# Keywords Index: term_doc_iterator.cppm

**Source:** `src/storage/invertedindex/search/term_doc_iterator.cppm`
**Total Keywords:** 200

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `access_bm_score_cnt_`

```
    u32 calc_bm_score_cnt_ = 0;
    u32 access_bm_score_cnt_ = 0;
    u32 duplicate_calc_score_cnt_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `access_score_cnt_`

```
    u32 calc_score_cnt_ = 0;
    u32 access_score_cnt_ = 0;
    u32 calc_bm_score_cnt_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `after`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `auto`

```

    inline auto GetTotalDF() const { return total_df_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `avg_column_len_`

```
    float f4 = 0.0f;
    float avg_column_len_ = 0;
    std::unique_ptr<FullTextColumnLengthReader> column_length_reader_ = nullptr;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `BM25`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMi...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `BM25Score`

```
    RowID BlockLastDocID() const override { return iter_->BlockLastDocID(); }
    float BlockMaxBM25Score() override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `BatchDecodeTo`

```

    void BatchDecodeTo(RowID buffer_start_doc_id, RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `BlockLastDocID`

```
    RowID BlockMinPossibleDocID() const override { return iter_->BlockLowestPossibleDocID(); }
    RowID BlockLastDocID() const override { return iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `BlockLowestPossibleDocID`

```
    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMin...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `BlockMaxBM25Score`

```
    RowID BlockLastDocID() const override { return iter_->BlockLastDocID(); }
    float BlockMaxBM25Score() override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `BlockMaxLeafIterator`

```

export class TermDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `BlockMinPossibleDocID`

```
    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMin...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `block`

```
import :parse_fulltext_options;
import :blockmax_leaf_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `block_max_bm25_score_cache_`

```
    float bm25_common_score_ = 0; // include: weight * smooth_idf * (k1 + 1.0F)
    float block_max_bm25_score_cache_ = 0.0f;
    RowID block_max_bm25...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `block_max_bm25_score_cache_end_id_`

```
    float block_max_bm25_score_cache_ = 0.0f;
    RowID block_max_bm25_score_cache_end_id_ = INVALID_ROWID;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `block_skip_cnt_`

```
    u32 peek_cnt_ = 0;
    u32 block_skip_cnt_ = 0;
    u32 block_skip_cnt_inner_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `block_skip_cnt_inner_`

```
    u32 block_skip_cnt_ = 0;
    u32 block_skip_cnt_inner_ = 0;
};
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `blockmax_leaf_iterator`

```
import :parse_fulltext_options;
import :blockmax_leaf_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `bm25_common_score_`

```

    [[nodiscard]] std::tuple<float, float, float> Get_f1_f2_bm25_common_score() const { return {f1, f2, bm25_common_score_}; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `bm25_score_cache_`

```
    // for BM25 Score
    float bm25_score_cache_ = 0.0f;
    RowID bm25_score_cache_docid_ = INVALID_ROWID;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `bm25_score_cache_docid_`

```
    float bm25_score_cache_ = 0.0f;
    RowID bm25_score_cache_docid_ = INVALID_ROWID;
    float f1 = 0.0f;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `bool`

```
    // Caller may invoke BlockMaxBM25Score() after this routine.
    bool NextShallow(RowID doc_id) override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `buffer_end_doc_id`

```

    void BatchDecodeTo(RowID buffer_start_doc_id, RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `buffer_start_doc_id`

```

    void BatchDecodeTo(RowID buffer_start_doc_id, RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Caller`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `calc_bm_score_cnt_`

```
    u32 access_score_cnt_ = 0;
    u32 calc_bm_score_cnt_ = 0;
    u32 access_bm_score_cnt_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `calc_score_cnt_`

```
    // debug info
    u32 calc_score_cnt_ = 0;
    u32 access_score_cnt_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `case`

```
        switch (ft_similarity_) {
            case FulltextSimilarity::kBM25: {
                return BM25Score();
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `changed`

```
    std::unique_ptr<PostingIterator> iter_;
    float weight_ = 1.0f; // changed in MultiplyWeight()
    u64 term_freq_;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `class`

```

export class TermDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `column_length_io`

```
import :doc_iterator;
import :column_length_io;
import :parse_fulltext_options;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `column_length_reader`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMi...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `column_length_reader_`

```
    float avg_column_len_ = 0;
    std::unique_ptr<FullTextColumnLengthReader> column_length_reader_ = nullptr;
    float bm25_common_score_ = 0; // i...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `column_name`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `column_name_`

```

    std::string column_name_;
    std::unique_ptr<PostingIterator> iter_;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `const`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `cursor`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## D

### `DocID`

```
    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMin...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `DocIteratorType`

```
    // Overriden methods
    DocIteratorType GetType() const override { return DocIteratorType::kTermDocIterator; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `debug`

```

    // debug info
    const std::string *term_ptr_ = nullptr;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `decode`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `delta`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMi...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `doc_freq_`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `doc_id`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `doc_id_`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `doc_iterator`

```

export module infinity_core:term_doc_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `doc_len_ptr`

```

    void BatchDecodeTo(RowID buffer_start_doc_id, RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `doesn`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `duplicate_calc_score_cnt_`

```
    u32 access_bm_score_cnt_ = 0;
    u32 duplicate_calc_score_cnt_ = 0;
    u32 seek_cnt_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `ensure`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `exhausted`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `export`

```

export module infinity_core:term_doc_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## F

### `FullTextColumnLengthReader`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMi...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `FulltextSimilarity`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `factor`

```

    void MultiplyWeight(float factor) { weight_ *= factor; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `false`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `final`

```

export class TermDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `float`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `ft_similarity`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `ft_similarity_`

```
    float Score() override {
        switch (ft_similarity_) {
            case FulltextSimilarity::kBM25: {
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## G

### `GetDocFreq`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `GetTermFreq`

```

    u64 GetTermFreq() const { return term_freq_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `GetTotalDF`

```

    inline auto GetTotalDF() const { return total_df_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `GetType`

```
    // Overriden methods
    DocIteratorType GetType() const override { return DocIteratorType::kTermDocIterator; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `GetWeight`

```

    float GetWeight() const { return weight_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Get_f1_f2_bm25_common_score`

```

    [[nodiscard]] std::tuple<float, float, float> Get_f1_f2_bm25_common_score() const { return {f1, f2, bm25_common_score_}; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `given`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `InitBM25Info`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMi...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `import`

```

import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `include`

```
    std::unique_ptr<FullTextColumnLengthReader> column_length_reader_ = nullptr;
    float bm25_common_score_ = 0; // include: weight * smooth_idf * (...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `index_defines`

```
import :posting_iterator;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:term_doc_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:term_doc_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `info`

```

    // debug info
    const std::string *term_ptr_ = nullptr;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `inline`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `invoke`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `is_final`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `iter`

```

export module infinity_core:term_doc_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `iter_`

```
    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMin...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `iterator`

```

export module infinity_core:term_doc_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `its`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `last_doc_id`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override { return DocID() != INVALID_ROWID; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Move`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `MultiplyWeight`

```

    void MultiplyWeight(float factor) { weight_ *= factor; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `methods`

```

    // Overriden methods
    DocIteratorType GetType() const override { return DocIteratorType::kTermDocIterator; }
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `module`

```

export module infinity_core:term_doc_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## N

### `Name`

```

    std::string Name() const override { return "TermDocIterator"; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Next`

```
    // Caller may invoke BlockMaxBM25Score() after this routine.
    bool NextShallow(RowID doc_id) override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `NextShallow`

```
    // Caller may invoke BlockMaxBM25Score() after this routine.
    bool NextShallow(RowID doc_id) override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `Note`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::tuple<float, float, float> Get_f1_f2_bm25_common_score() const { return {f1, f2, bm25_common_score_}; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `nullptr`

```
    // debug info
    const std::string *term_ptr_ = nullptr;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## O

### `Overriden`

```

    // Overriden methods
    DocIteratorType GetType() const override { return DocIteratorType::kTermDocIterator; }
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `only`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `ostream`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `override`

```

    ~TermDocIterator() override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## P

### `PostingIterator`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `PrintTree`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `parse_fulltext_options`

```
import :column_length_io;
import :parse_fulltext_options;
import :blockmax_leaf_iterator;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `peek_cnt_`

```
    u32 seek_cnt_ = 0;
    u32 peek_cnt_ = 0;
    u32 block_skip_cnt_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `posting_iterator`

```

import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `prefix`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `private`

```

private:
    u32 doc_freq_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `public`

```

export class TermDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## R

### `Returns`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `RowID`

```
    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;
    RowID BlockMin...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `return`

```

    float GetWeight() const { return weight_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `returns`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `routine`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## S

### `Score`

```
    RowID BlockLastDocID() const override { return iter_->BlockLastDocID(); }
    float BlockMaxBM25Score() override;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `seek_cnt_`

```
    u32 duplicate_calc_score_cnt_ = 0;
    u32 seek_cnt_ = 0;
    u32 peek_cnt_ = 0;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `skip_list`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `smooth_idf`

```
    std::unique_ptr<FullTextColumnLengthReader> column_length_reader_ = nullptr;
    float bm25_common_score_ = 0; // include: weight * smooth_idf * (...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `std`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `string`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `switch`

```
    float Score() override {
        switch (ft_similarity_) {
            case FulltextSimilarity::kBM25: {
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## T

### `TermDocIterator`

```

export class TermDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `term_doc_iterator`

```

export module infinity_core:term_doc_iterator;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `term_freq_`

```

    u64 GetTermFreq() const { return term_freq_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `term_meta`

```
import :index_defines;
import :term_meta;
import :doc_iterator;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `term_ptr_`

```
    // debug info
    const std::string *term_ptr_ = nullptr;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `tf_ptr`

```

    void BatchDecodeTo(RowID buffer_start_doc_id, RowID buffer_end_doc_id, u32 *tf_ptr, u32 *doc_len_ptr);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `than`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `that`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(float threshold) override {
        if (threshold > threshold_)
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `threshold_`

```
    void UpdateScoreThreshold(float threshold) override {
        if (threshold > threshold_)
            threshold_ = threshold;
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `total_df_`

```

    inline auto GetTotalDF() const { return total_df_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `true`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `tuple`

```

    [[nodiscard]] std::tuple<float, float, float> Get_f1_f2_bm25_common_score() const { return {f1, f2, bm25_common_score_}; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(float threshold) override {
        if (threshold > threshold_)
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `u32`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `u64`

```

    u64 GetTermFreq() const { return term_freq_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `update`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `void`

```

    void MultiplyWeight(float factor) { weight_ *= factor; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `weight`

```
public:
    TermDocIterator(std::unique_ptr<PostingIterator> &&iter, const std::string &column_name, float weight, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `weight_`

```

    float GetWeight() const { return weight_; }

```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `when`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](term_doc_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
