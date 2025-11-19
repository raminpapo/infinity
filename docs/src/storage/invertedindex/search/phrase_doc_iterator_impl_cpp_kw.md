# Keywords Index: phrase_doc_iterator_impl.cpp

**Source:** `src/storage/invertedindex/search/phrase_doc_iterator_impl.cpp`
**Total Keywords:** 245

---


## A

### `acceptable`

```

    For a solution (term_pos_0, term_pos_1, ..., term_pos_n), it's acceptable if:
    for any i, j (0<=i<=n, 0<=j<=n), |phrase_pos_i - phrase_pos_j| ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `advance`

```
            } else {
                // advance a step
                assert(!steps.empty());
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `after`

```
// Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
// Caller may invoke BlockMaxBM25Score() after this rou...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `all`

```
// Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
// Caller may invoke BlockMaxBM25Score() after this rou...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `all_tf_`

```
    tf_ = begin_positions.size();
    all_tf_.push_back(tf_);
    phrase_freq_ += tf_;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `and`

```
// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is e...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `any`

```
    For a solution (term_pos_0, term_pos_1, ..., term_pos_n), it's acceptable if:
    for any i, j (0<=i<=n, 0<=j<=n), |phrase_pos_i - phrase_pos_j| <...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `apache`

```
    /*
    Refers to: https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/SloppyPhraseMatcher.html

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `auto`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [total_df, term_cnt] = column_length_reader_->GetDocTermCount();
    const float...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `avg_column_len`

```
    auto [total_df, term_cnt] = column_length_reader_->GetDocTermCount();
    const float avg_column_len = term_cnt * 1.0 / total_df;
    float total_...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## B

### `BM25Score`

```
            bool found = GetPhraseMatchData();
            if (found && (threshold_ <= 0.0f || BM25Score() > threshold_)) {
                doc_id_ = ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `BM25ScoreUpperBound`

```
bool PhraseDocIterator::NextShallow(RowID doc_id) {
    if (threshold_ > BM25ScoreUpperBound()) [[unlikely]] {
        doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `BlockLastDocID`

```
        min_doc_id = std::max(min_doc_id, it->BlockLowestPossibleDocID());
        max_doc_id = std::min(max_doc_id, it->BlockLastDocID());
    }
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `BlockLowestPossibleDocID`

```
    for (const auto &it : pos_iters_) {
        min_doc_id = std::max(min_doc_id, it->BlockLowestPossibleDocID());
        max_doc_id = std::min(max_d...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `BlockMaxBM25Score`

```

float PhraseDocIterator::BlockMaxBM25Score() {
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id != block_max_bm25_score_cache_end_id_) ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `back`

```
        if (found) {
            begin_positions.push_back(now_position0);
        }
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `beg_position`

```
bool PhraseDocIterator::GetExactPhraseMatchData() {
    pos_t beg_position0 = 0;
    pos_t now_position0 = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `beg_position0`

```
bool PhraseDocIterator::GetExactPhraseMatchData() {
    pos_t beg_position0 = 0;
    pos_t now_position0 = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `begin`

```
    pos_t now_position0 = 0;
    std::vector<pos_t> begin_positions;
    while (true) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `begin_positions`

```
    pos_t now_position0 = 0;
    std::vector<pos_t> begin_positions;
    while (true) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `bisect`

```
                StepState &prev_step = steps[steps.size() - 2];
                // bisect to locate the fist step.term_pos_idx which satisfies:
      ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block`

```
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_last_doc_id_`

```
    block_min_possible_doc_id_ = min_doc_id;
    block_last_doc_id_ = max_doc_id;
}
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_max_bm25_score_cache_`

```
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_max_bm25_score_cache_end_id_`

```
float PhraseDocIterator::BlockMaxBM25Score() {
    if (const auto last_doc_id = BlockLastDocID(); last_doc_id != block_max_bm25_score_cache_end_id_) {...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_max_bm25_score_cache_part_info_end_ids_`

```
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_max_bm25_score_cache_part_info_vals_`

```
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    block_max_bm25_score_cache_part_info_vals_.resize(pos_...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_max_percentage`

```
        block_max_bm25_score_cache_end_id_ = last_doc_id;
        // bm25_common_score_ / (1.0F + k1 * ((1.0F - b) / block_max_tf + b / block_max_perc...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_max_percentage_u16`

```
        // bm25_common_score_ / (1.0F + k1 * ((1.0F - b) / block_max_tf + b / block_max_percentage / avg_column_len));
        // block_max_bm25_score...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_max_tf`

```
        block_max_bm25_score_cache_end_id_ = last_doc_id;
        // bm25_common_score_ / (1.0F + k1 * ((1.0F - b) / block_max_tf + b / block_max_perc...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `block_min_possible_doc_id_`

```
    }
    block_min_possible_doc_id_ = min_doc_id;
    block_last_doc_id_ = max_doc_id;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `bm25_common_score`

```
    }
    bm25_common_score_ = weight_ * total_idf * (k1 + 1.0F);
    bm25_score_upper_bound_ = bm25_common_score_ * (avg_column_len / (avg_column_len...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `bm25_common_score_`

```
    }
    bm25_common_score_ = weight_ * total_idf * (k1 + 1.0F);
    bm25_score_upper_bound_ = bm25_common_score_ * (avg_column_len / (avg_column_len...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `bm25_score_cache_`

```
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `bm25_score_cache_docid_`

```
float PhraseDocIterator::BM25Score() {
    if (doc_id_ == bm25_score_cache_docid_) [[unlikely]] {
        return bm25_score_cache_;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound`

```
    bm25_common_score_ = weight_ * total_idf * (k1 + 1.0F);
    bm25_score_upper_bound_ = bm25_common_score_ * (avg_column_len / (avg_column_len + k1 ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `bm25_score_upper_bound_`

```
    bm25_common_score_ = weight_ * total_idf * (k1 + 1.0F);
    bm25_score_upper_bound_ = bm25_common_score_ * (avg_column_len / (avg_column_len + k1 ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `bool`

```

bool PhraseDocIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `break`

```
        if (now_position0 == INVALID_POSITION) {
            break;
        }
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## C

### `CalibrateLastStep`

```
    std::vector<Solution> solutions;
    auto CalibrateLastStep = [this, &positions, &steps] {
        StepState &step = steps.back();
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `Caller`

```
// Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
// Caller may invoke BlockMaxBM25Score() after this rou...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `calc_score_cnt_`

```
    }
    calc_score_cnt_++;
    bm25_score_cache_docid_ = doc_id_;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `column`

```
import :posting_iterator;
import :column_length_io;
import :logger;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `column_len`

```
import :posting_iterator;
import :column_length_io;
import :logger;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `column_length_io`

```
import :posting_iterator;
import :column_length_io;
import :logger;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `column_length_reader`

```

void PhraseDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                     const f...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `column_length_reader_`

```
                                     const float b) {
    column_length_reader_ = std::move(column_length_reader);
    auto [total_df, term_cnt] = col...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `column_name_`

```
        oss << "PhraseDocIterator: ";
        oss << "column: " << column_name_ << ",";
        if (terms_ptr_ != nullptr) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `const`

```
PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
 ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `core`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `current`

```
            const auto *iter = pos_iters_[i].get();
            float current_div_add_min = {};
            if (const auto iter_block_last_doc_id = it...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `current_div_add_min`

```
            const auto *iter = pos_iters_[i].get();
            float current_div_add_min = {};
            if (const auto iter_block_last_doc_id = it...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `cursor`

```

// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## D

### `DocID`

```
        }
        if (target_doc_id == pos_iters_[0]->DocID()) {
            bool found = GetPhraseMatchData();
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `decode`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `delta`

```
void PhraseDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                     const fl...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `distance`

```
                                              prev_step.min_phrase_pos - int(this->slop_) + int(step.pos_i));
                step.term_pos_idx = std:...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `div_add_min`

```
        // block_max_bm25_score_cache_ = bm25_common_score_ / (1.0F + f1 / block_max_tf + f3 / block_max_percentage_u16);
        float div_add_min = ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `doc_freq`

```
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_similarity_(ft_similarity) {
    doc_freq_ = 0;
    phrase_freq_ = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `doc_freq_`

```
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_similarity_(ft_similarity) {
    doc_freq_ = 0;
    phrase_freq_ = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool PhraseDocIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `doc_id_`

```
    assert(doc_id != INVALID_ROWID);
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `doc_iterator`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `doc_len`

```
    // bm25_common_score_ * tf / (tf + k1 * (1.0F - b + b * column_len / avg_column_len));
    const auto doc_len = column_length_reader_->GetColumnLe...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `document`

```
    pos_i : term i's position in phrase
    term_pos_i : term i's current position in document
    phrase_pos_i: term_pos_i - pos_i
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `doesn`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## E

### `else`

```
        estimate_doc_freq_ = pos_iters_[0]->GetDocFreq();
    } else {
        estimate_doc_freq_ = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `emplace_back`

```
                StepState &step = steps.back();
                solutions.emplace_back(steps, u32(step.max_phrase_pos - step.min_phrase_pos));
       ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `empty`

```
#endif
    if (begin_positions.empty()) {
        return false;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `end`

```
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `endif`

```
    }
#endif
    if (begin_positions.empty()) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `endl`

```
                oss << " " << term;
            oss << std::endl;
        }
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `ensure`

```

// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `estimate_doc_freq_`

```
    if (pos_iters_.size()) {
        estimate_doc_freq_ = pos_iters_[0]->GetDocFreq();
    } else {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `estimate_iterate_cost_`

```
    }
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID)...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `every`

```

    For a phrase, its freq is sum of every acceptable solution's sloppyWeight.
    */
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `exhausted`

```
// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is e...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## F

### `For`

```

    For a solution (term_pos_0, term_pos_1, ..., term_pos_n), it's acceptable if:
    for any i, j (0<=i<=n, 0<=j<=n), |phrase_pos_i - phrase_pos_j| ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `FullTextColumnLengthReader`

```

void PhraseDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                     const f...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `FulltextSimilarity`

```
                                     const u32 slop,
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `false`

```
                doc_id_ = INVALID_ROWID;
                return false;
            }
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `fist`

```
                StepState &prev_step = steps[steps.size() - 2];
                // bisect to locate the fist step.term_pos_idx which satisfies:
      ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `float`

```
PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
 ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `for`

```
    }
    for (size_t i = 0; i < pos_iters_.size(); ++i) {
        estimate_doc_freq_ = std::min(estimate_doc_freq_, pos_iters_[i]->GetDocFreq());
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `found`

```
        if (target_doc_id == pos_iters_[0]->DocID()) {
            bool found = GetPhraseMatchData();
            if (found && (threshold_ <= 0.0f || ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `freq`

```
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_similarity_(ft_similarity) {
    doc_freq_ = 0;
    phrase_freq_ = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `ft_similarity`

```
                                     const u32 slop,
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `ft_similarity_`

```
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_simi...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## G

### `GetBlockMaxInfo`

```
                block_max_bm25_score_cache_part_info_end_ids_[i] = iter_block_last_doc_id;
                const auto [block_max_tf, block_max_percent...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `GetColumnLength`

```
    // bm25_common_score_ * tf / (tf + k1 * (1.0F - b + b * column_len / avg_column_len));
    const auto doc_len = column_length_reader_->GetColumnLe...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `GetDocFreq`

```
    if (pos_iters_.size()) {
        estimate_doc_freq_ = pos_iters_[0]->GetDocFreq();
    } else {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `GetDocTermCount`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [total_df, term_cnt] = column_length_reader_->GetDocTermCount();
    const float...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `GetExactPhraseMatchData`

```

bool PhraseDocIterator::GetExactPhraseMatchData() {
    pos_t beg_position0 = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `GetPhraseMatchData`

```
        if (target_doc_id == pos_iters_[0]->DocID()) {
            bool found = GetPhraseMatchData();
            if (found && (threshold_ <= 0.0f || ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `GetSloppyPhraseMatchData`

```

bool PhraseDocIterator::GetSloppyPhraseMatchData() {
    std::vector<std::vector<int>> positions;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `get`

```
    assert(pos_iters_.size() > 0);
    RowID target_doc_id = doc_id;
    while (true) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `given`

```

// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `got`

```
            if (steps.size() == positions.size()) {
                // got an acceptable solution
                StepState &step = steps.back();
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `goto`

```
                solutions.emplace_back(steps, u32(step.max_phrase_pos - step.min_phrase_pos));
                // goto next possible step
            ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## H

### `has`

```
        }
        oss << "\"~" << slop_ << " has " << begin_positions.size() << " sulotions:" << std::endl;
        for (size_t i = 0; i < begin_posit...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `html`

```
    /*
    Refers to: https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/SloppyPhraseMatcher.html

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `https`

```
    /*
    Refers to: https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/SloppyPhraseMatcher.html

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    }
#ifdef INFINITY_DEBUG
    if (SHOULD_LOG_DEBUG()) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `INVALID_POSITION`

```
        pos_iters_[0]->SeekPosition(beg_position0, now_position0);
        if (now_position0 == INVALID_POSITION) {
            break;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `INVALID_ROWID`

```
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `InitBM25Info`

```

void PhraseDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                     const f...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `ifdef`

```
    }
#ifdef INFINITY_DEBUG
    if (SHOULD_LOG_DEBUG()) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `impl`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `import`

```

import :phrase_doc_iterator;
import :doc_iterator;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `index`

```
        size_t pos_i;
        size_t term_pos_idx; // index to positions[pos_i]
        int min_phrase_pos;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `int`

```

import internal_types;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `invoke`

```
// Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
// Caller may invoke BlockMaxBM25Score() after this rou...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `is_final`

```

void PhraseDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `iter`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `iter_block_last_doc_id`

```
            float current_div_add_min = {};
            if (const auto iter_block_last_doc_id = iter->BlockLastDocID();
                iter_block_las...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `iterator`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `iters`

```

PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `its`

```
    f2 = k1 * b / avg_column_len;
    f3 = f2 * std::numeric_limits<u16>::max();
    f4 = delta / (k1 + 1.0F);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## L

### `LOG_DEBUG`

```
#ifdef INFINITY_DEBUG
    if (SHOULD_LOG_DEBUG()) {
        std::ostringstream oss;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `LOG_TRACE`

```
    f4 = delta / (k1 + 1.0F);
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `last_doc_id`

```
    block_min_possible_doc_id_ = min_doc_id;
    block_last_doc_id_ = max_doc_id;
}
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `less`

```

// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `locate`

```
                StepState &prev_step = steps[steps.size() - 2];
                // bisect to locate the fist step.term_pos_idx which satisfies:
      ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `log1p`

```
        const auto doc_freq = iter->GetDocFreq();
        total_idf += std::log1p((total_df - doc_freq + 0.5F) / (doc_freq + 0.5F));
    }
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `logger`

```
import :column_length_io;
import :logger;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `lower`

```
                // int(positions[step.pos_i][step.term_pos_idx]) - int(step.pos_i) >= prev_step.min_phrase_pos
                auto lower = std::lower...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `lower_bound`

```
                // int(positions[step.pos_i][step.term_pos_idx]) - int(step.pos_i) >= prev_step.min_phrase_pos
                auto lower = std::lower...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `lucene`

```
    /*
    Refers to: https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/SloppyPhraseMatcher.html

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## M

### `Move`

```

// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `max`

```
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `max_doc_id`

```
    RowID min_doc_id = 0;
    RowID max_doc_id = INVALID_ROWID;
    for (const auto &it : pos_iters_) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `max_phrase_pos`

```
        int min_phrase_pos;
        int max_phrase_pos;
    };
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `may`

```
// Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
// Caller may invoke BlockMaxBM25Score() after this rou...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `min`

```
    for (size_t i = 0; i < pos_iters_.size(); ++i) {
        estimate_doc_freq_ = std::min(estimate_doc_freq_, pos_iters_[i]->GetDocFreq());
    }
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `min_doc_id`

```
void PhraseDocIterator::UpdateBlockRangeDocID() {
    RowID min_doc_id = 0;
    RowID max_doc_id = INVALID_ROWID;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `min_phrase_pos`

```
        size_t term_pos_idx; // index to positions[pos_i]
        int min_phrase_pos;
        int max_phrase_pos;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `move`

```
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_simi...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## N

### `Next`

```

bool PhraseDocIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `NextShallow`

```
// Caller may invoke BlockMaxBM25Score() after this routine.
bool PhraseDocIterator::NextShallow(RowID doc_id) {
    if (threshold_ > BM25ScoreUpperBo...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `Note`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `next`

```
                solutions.emplace_back(steps, u32(step.max_phrase_pos - step.min_phrase_pos));
                // goto next possible step
            ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `now_position`

```
    pos_t beg_position0 = 0;
    pos_t now_position0 = 0;
    std::vector<pos_t> begin_positions;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `now_position0`

```
    pos_t beg_position0 = 0;
    pos_t now_position0 = 0;
    std::vector<pos_t> begin_positions;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `nullptr`

```
        oss << "column: " << column_name_ << ",";
        if (terms_ptr_ != nullptr) {
            oss << " phrase:";
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `numeric_limits`

```
    f2 = k1 * b / avg_column_len;
    f3 = f2 * std::numeric_limits<u16>::max();
    f4 = delta / (k1 + 1.0F);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## O

### `only`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `org`

```
    /*
    Refers to: https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/SloppyPhraseMatcher.html

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `oss`

```
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
        oss << "PhraseDocIterator: ";
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `ostream`

```

void PhraseDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `ostringstream`

```
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
        oss << "PhraseDocIterator: ";
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## P

### `Phrase`

```

PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `PhraseDocIterator`

```

PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `PostingIterator`

```

PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `PrintTree`

```

void PhraseDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `phrase`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `phrase_doc_iterator`

```

module infinity_core:phrase_doc_iterator.impl;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `phrase_freq_`

```
    doc_freq_ = 0;
    phrase_freq_ = 0;
    if (pos_iters_.size()) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `phrase_pos_i`

```
    term_pos_i : term i's current position in document
    phrase_pos_i: term_pos_i - pos_i

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `phrase_pos_j`

```
    For a solution (term_pos_0, term_pos_1, ..., term_pos_n), it's acceptable if:
    for any i, j (0<=i<=n, 0<=j<=n), |phrase_pos_i - phrase_pos_j| <...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `pop_back`

```
            // goto next possible step
            steps.pop_back();
            if (steps.empty())
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `pos_i`

```
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_simi...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `pos_iter`

```
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_simi...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `pos_iters_`

```
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_simi...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `pos_t`

```
bool PhraseDocIterator::GetExactPhraseMatchData() {
    pos_t beg_position0 = 0;
    pos_t now_position0 = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `pos_vec`

```
    for (auto &pos_iter : pos_iters_) {
        std::vector<int> pos_vec;
        pos_t beg_position = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `position`

```
bool PhraseDocIterator::GetExactPhraseMatchData() {
    pos_t beg_position0 = 0;
    pos_t now_position0 = 0;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `positions`

```
    pos_t now_position0 = 0;
    std::vector<pos_t> begin_positions;
    while (true) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `possible`

```
    }
    block_min_possible_doc_id_ = min_doc_id;
    block_last_doc_id_ = max_doc_id;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `posting_iterator`

```
import :doc_iterator;
import :posting_iterator;
import :column_length_io;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `prefix`

```

void PhraseDocIterator::PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const {
    os << prefix;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `prev_step`

```
        } else {
            StepState &prev_step = steps[steps.size() - 2];
            step.min_phrase_pos = std::min(phrase_pos_i, prev_step.min_ph...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `push_back`

```
        if (found) {
            begin_positions.push_back(now_position0);
        }
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## R

### `Refers`

```
    /*
    Refers to: https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/SloppyPhraseMatcher.html

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `Returns`

```
// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is e...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `RowID`

```

bool PhraseDocIterator::Next(const RowID doc_id) {
    assert(doc_id != INVALID_ROWID);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `resize`

```
    estimate_iterate_cost_ = {1, estimate_doc_freq_};
    block_max_bm25_score_cache_part_info_end_ids_.resize(pos_iters_.size(), INVALID_ROWID);
    ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `return`

```
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
    assert(pos_iters_.size() > 0);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `returns`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `routine`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## S

### `SHOULD_LOG_DEBUG`

```
#ifdef INFINITY_DEBUG
    if (SHOULD_LOG_DEBUG()) {
        std::ostringstream oss;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `SHOULD_LOG_TRACE`

```
    f4 = delta / (k1 + 1.0F);
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `SeekDoc`

```
        for (const auto &it : pos_iters_) {
            target_doc_id = it->SeekDoc(target_doc_id);
            if (target_doc_id == INVALID_ROWID) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `SeekPosition`

```
    while (true) {
        pos_iters_[0]->SeekPosition(beg_position0, now_position0);
        if (now_position0 == INVALID_POSITION) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `SkipTo`

```
        for (const auto &iter : pos_iters_) {
            if (!iter->SkipTo(doc_id)) {
                doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `SloppyPhraseMatcher`

```
    /*
    Refers to: https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/SloppyPhraseMatcher.html

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `Solution`

```
    };
    struct Solution {
        std::vector<StepState> steps;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `StepState`

```
    */
    struct StepState {
        size_t pos_i;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `satisfies`

```
                StepState &prev_step = steps[steps.size() - 2];
                // bisect to locate the fist step.term_pos_idx which satisfies:
      ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `search`

```
    /*
    Refers to: https://lucene.apache.org/core/9_11_0/core/org/apache/lucene/search/SloppyPhraseMatcher.html

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `size`

```
    phrase_freq_ = 0;
    if (pos_iters_.size()) {
        estimate_doc_freq_ = pos_iters_[0]->GetDocFreq();
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `size_t`

```
    }
    for (size_t i = 0; i < pos_iters_.size(); ++i) {
        estimate_doc_freq_ = std::min(estimate_doc_freq_, pos_iters_[i]->GetDocFreq());
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `skip_list`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `slop`

```
                                     const float weight,
                                     const u32 slop,
                                     con...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `slop_`

```
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_simi...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `solution`

```
        for (size_t i = 0; i < begin_positions.size(); i++) {
            oss << "solution " << i << ": " << begin_positions[0] << std::endl;
        ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `solutions`

```
    std::vector<StepState> steps = {{0, 0, int(positions[0][0]), int(positions[0][0])}};
    std::vector<Solution> solutions;
    auto CalibrateLastSt...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `step`

```
    struct Solution {
        std::vector<StepState> steps;
        u32 matchLength;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `steps`

```
    struct Solution {
        std::vector<StepState> steps;
        u32 matchLength;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `str`

```
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
        oss << "PhraseDocIterator: ";
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `string`

```
    if (SHOULD_LOG_TRACE()) {
        std::ostringstream oss;
        oss << "PhraseDocIterator: ";
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `struct`

```
    */
    struct StepState {
        size_t pos_i;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `sulotions`

```
        }
        oss << "\"~" << slop_ << " has " << begin_positions.size() << " sulotions:" << std::endl;
        for (size_t i = 0; i < begin_posit...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `sum`

```

    For a phrase, its freq is sum of every acceptable solution's sloppyWeight.
    */
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## T

### `target_doc_id`

```
    assert(pos_iters_.size() > 0);
    RowID target_doc_id = doc_id;
    while (true) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `term`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [total_df, term_cnt] = column_length_reader_->GetDocTermCount();
    const float...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `term_cnt`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [total_df, term_cnt] = column_length_reader_->GetDocTermCount();
    const float...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `term_pos_0`

```

    For a solution (term_pos_0, term_pos_1, ..., term_pos_n), it's acceptable if:
    for any i, j (0<=i<=n, 0<=j<=n), |phrase_pos_i - phrase_pos_j| ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `term_pos_1`

```

    For a solution (term_pos_0, term_pos_1, ..., term_pos_n), it's acceptable if:
    for any i, j (0<=i<=n, 0<=j<=n), |phrase_pos_i - phrase_pos_j| ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `term_pos_i`

```
    pos_i : term i's position in phrase
    term_pos_i : term i's current position in document
    phrase_pos_i: term_pos_i - pos_i
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `term_pos_idx`

```
        size_t pos_i;
        size_t term_pos_idx; // index to positions[pos_i]
        int min_phrase_pos;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `term_pos_n`

```

    For a solution (term_pos_0, term_pos_1, ..., term_pos_n), it's acceptable if:
    for any i, j (0<=i<=n, 0<=j<=n), |phrase_pos_i - phrase_pos_j| ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `terms_ptr_`

```
        oss << "column: " << column_name_ << ",";
        if (terms_ptr_ != nullptr) {
            oss << " phrase:";
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `tf_`

```
    const float p = f1 + f2 * doc_len;
    bm25_score_cache_ = bm25_common_score_ * (tf_ / (tf_ + p) + f4);
    return bm25_score_cache_;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `than`

```

// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `that`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `the`

```
// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is e...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `this`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `threshold_`

```
            bool found = GetPhraseMatchData();
            if (found && (threshold_ <= 0.0f || BM25Score() > threshold_)) {
                doc_id_ = ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `total_df`

```
    column_length_reader_ = std::move(column_length_reader);
    auto [total_df, term_cnt] = column_length_reader_->GetDocTermCount();
    const float...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `total_idf`

```
    const float avg_column_len = term_cnt * 1.0 / total_df;
    float total_idf = 0.0f;
    for (const auto &iter : pos_iters_) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `true`

```
    if (doc_id_ != INVALID_ROWID && doc_id_ >= doc_id)
        return true;
    assert(pos_iters_.size() > 0);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## U

### `UpdateBlockRangeDocID`

```
                doc_id_ = target_doc_id;
                UpdateBlockRangeDocID();
                return true;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `u16`

```
    f2 = k1 * b / avg_column_len;
    f3 = f2 * std::numeric_limits<u16>::max();
    f4 = delta / (k1 + 1.0F);
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `u32`

```
                                     const float weight,
                                     const u32 slop,
                                     con...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `unique_ptr`

```

PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `unlikely`

```
bool PhraseDocIterator::NextShallow(RowID doc_id) {
    if (threshold_ > BM25ScoreUpperBound()) [[unlikely]] {
        doc_id_ = INVALID_ROWID;
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `update`

```
// Move block cursor to ensure its last_doc_id is no less than given doc_id.
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is e...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## V

### `vector`

```

PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `void`

```

void PhraseDocIterator::InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader,
                                     const f...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


## W

### `weight`

```
PhraseDocIterator::PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters,
                                     const float weight,
 ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `weight_`

```
                                     const FulltextSimilarity ft_similarity)
    : pos_iters_(std::move(iters)), weight_(weight), slop_(slop), ft_simi...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `when`

```
// Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
// Note that this routine decode skip_list only, and doesn't update...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `which`

```
                StepState &prev_step = steps[steps.size() - 2];
                // bisect to locate the fist step.term_pos_idx which satisfies:
      ...
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)

### `while`

```
    RowID target_doc_id = doc_id;
    while (true) {
        for (const auto &it : pos_iters_) {
```

[↑ Back to docs](phrase_doc_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
