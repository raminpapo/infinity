# Keywords Index: phrase_doc_iterator.cppm

**Source:** `src/storage/invertedindex/search/phrase_doc_iterator.cppm`
**Total Keywords:** 142

---


## A

### `after`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `all_tf_`

```
    float phrase_freq_{0.0f};   // increase during search
    std::vector<float> all_tf_; // increase during search

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `and`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## B

### `BM25`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `BM25Score`

```

    float BlockMaxBM25Score() override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `BlockLastDocID`

```

    RowID BlockLastDocID() const override { return block_last_doc_id_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `BlockMaxBM25Score`

```

    float BlockMaxBM25Score() override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `BlockMaxLeafIterator`

```

export class PhraseDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `BlockMinPossibleDocID`

```

    RowID BlockMinPossibleDocID() const override { return block_min_possible_doc_id_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `beginning`

```
    float tf_ = 0.0f;           // current doc_id_'s tf
    u32 estimate_doc_freq_{0};  // estimated at the beginning
    float phrase_freq_{0.0f};   ...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `block`

```
import :parse_fulltext_options;
import :blockmax_leaf_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `block_last_doc_id_`

```

    RowID BlockLastDocID() const override { return block_last_doc_id_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `block_max_bm25_score_cache_`

```
    std::unique_ptr<FullTextColumnLengthReader> column_length_reader_ = nullptr;
    float block_max_bm25_score_cache_ = 0.0f;
    RowID block_max_bm2...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `block_max_bm25_score_cache_end_id_`

```
    float block_max_bm25_score_cache_ = 0.0f;
    RowID block_max_bm25_score_cache_end_id_ = INVALID_ROWID;
    std::vector<RowID> block_max_bm25_scor...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `block_max_bm25_score_cache_part_info_end_ids_`

```
    RowID block_max_bm25_score_cache_end_id_ = INVALID_ROWID;
    std::vector<RowID> block_max_bm25_score_cache_part_info_end_ids_;
    std::vector<fl...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `block_max_bm25_score_cache_part_info_vals_`

```
    std::vector<RowID> block_max_bm25_score_cache_part_info_end_ids_;
    std::vector<float> block_max_bm25_score_cache_part_info_vals_;
    RowID blo...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `block_min_possible_doc_id_`

```

    RowID BlockMinPossibleDocID() const override { return block_min_possible_doc_id_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `blockmax_leaf_iterator`

```
import :parse_fulltext_options;
import :blockmax_leaf_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `bm25_common_score_`

```
    float f4 = 0.0f;
    float bm25_common_score_ = 0.0f;
    std::unique_ptr<FullTextColumnLengthReader> column_length_reader_ = nullptr;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `bm25_score_cache_`

```
    // for BM25 Score
    float bm25_score_cache_ = 0.0f;
    RowID bm25_score_cache_docid_ = INVALID_ROWID;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `bm25_score_cache_docid_`

```
    float bm25_score_cache_ = 0.0f;
    RowID bm25_score_cache_docid_ = INVALID_ROWID;
    float f1 = 0.0f;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `bool`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## C

### `Caller`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `calc_score_cnt_`

```
    // debug statistics
    u32 calc_score_cnt_ = 0;
};
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `case`

```
        switch (ft_similarity_) {
            case FulltextSimilarity::kBM25: {
                return BM25Score();
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `class`

```

export class PhraseDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `column_length_io`

```
import :index_defines;
import :column_length_io;
import :parse_fulltext_options;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `column_length_reader`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `column_length_reader_`

```
    float bm25_common_score_ = 0.0f;
    std::unique_ptr<FullTextColumnLengthReader> column_length_reader_ = nullptr;
    float block_max_bm25_score_c...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `column_name_`

```
    const std::vector<std::string> *terms_ptr_ = nullptr;
    std::string column_name_;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `const`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `current`

```

    float tf_ = 0.0f;           // current doc_id_'s tf
    u32 estimate_doc_freq_{0};  // estimated at the beginning
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `cursor`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## D

### `DocID`

```

    RowID BlockMinPossibleDocID() const override { return block_min_possible_doc_id_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `DocIteratorType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kPhraseIterator; }
    std::string Name() const override { return "PhraseDocIt...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `debug`

```

    // debug info
    const std::vector<std::string> *terms_ptr_ = nullptr;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `decode`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `delta`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `doc_freq_`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `doc_id`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `doc_id_`

```

    RowID BlockMinPossibleDocID() const override { return block_min_possible_doc_id_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `doc_iterator`

```
export module infinity_core:phrase_doc_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `doesn`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `during`

```
    u32 estimate_doc_freq_{0};  // estimated at the beginning
    float phrase_freq_{0.0f};   // increase during search
    std::vector<float> all_tf_...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## E

### `else`

```
            return GetExactPhraseMatchData();
        } else {
            return GetSloppyPhraseMatchData();
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `ensure`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `estimate_doc_freq_`

```

    u32 GetEstimateDF() const { return estimate_doc_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `estimated`

```
    float tf_ = 0.0f;           // current doc_id_'s tf
    u32 estimate_doc_freq_{0};  // estimated at the beginning
    float phrase_freq_{0.0f};   ...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `exhausted`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `export`

```
export module infinity_core:phrase_doc_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## F

### `FullTextColumnLengthReader`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `FulltextSimilarity`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `false`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `final`

```

export class PhraseDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `float`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `for`

```

    // for BM25 Score
    float bm25_score_cache_ = 0.0f;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `ft_similarity`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `ft_similarity_`

```
    float Score() override {
        switch (ft_similarity_) {
            case FulltextSimilarity::kBM25: {
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## G

### `GetDocFreq`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `GetEstimateDF`

```

    u32 GetEstimateDF() const { return estimate_doc_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `GetExactPhraseMatchData`

```
        if (slop_ == 0) {
            return GetExactPhraseMatchData();
        } else {
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `GetPhraseFreq`

```

    float GetPhraseFreq() const { return phrase_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `GetPhraseMatchData`

```
private:
    bool GetPhraseMatchData() {
        if (slop_ == 0) {
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `GetSloppyPhraseMatchData`

```
        } else {
            return GetSloppyPhraseMatchData();
        }
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `GetType`

```

    DocIteratorType GetType() const override { return DocIteratorType::kPhraseIterator; }
    std::string Name() const override { return "PhraseDocIt...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `GetWeight`

```

    float GetWeight() const { return weight_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `given`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `InitBM25Info`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `import`

```

import :doc_iterator;
import :posting_iterator;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `increase`

```
    u32 estimate_doc_freq_{0};  // estimated at the beginning
    float phrase_freq_{0.0f};   // increase during search
    std::vector<float> all_tf_...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `index_defines`

```
import :posting_iterator;
import :index_defines;
import :column_length_io;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `infinity`

```
export module infinity_core:phrase_doc_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:phrase_doc_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `info`

```

    // debug info
    const std::vector<std::string> *terms_ptr_ = nullptr;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `inline`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `invoke`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `is_final`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `iterator`

```
export module infinity_core:phrase_doc_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `iters`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `its`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## L

### `last_doc_id`

```

    RowID BlockLastDocID() const override { return block_last_doc_id_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `less`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## M

### `MatchCount`

```

    u32 MatchCount() const override { return DocID() != INVALID_ROWID; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `Move`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `may`

```
    // Note that this routine decode skip_list only, and doesn't update doc_id_ when returns true.
    // Caller may invoke BlockMaxBM25Score() after ...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `module`

```
export module infinity_core:phrase_doc_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## N

### `Name`

```
    DocIteratorType GetType() const override { return DocIteratorType::kPhraseIterator; }
    std::string Name() const override { return "PhraseDocIte...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `Next`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `NextShallow`

```
    // Caller may invoke BlockMaxBM25Score() after this routine.
    bool NextShallow(RowID doc_id) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `Note`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `nullptr`

```
    // debug info
    const std::vector<std::string> *terms_ptr_ = nullptr;
    std::string column_name_;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## O

### `only`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `ostream`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `override`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## P

### `PhraseDocIterator`

```

export class PhraseDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `PostingIterator`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `PrintTree`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `parse_fulltext_options`

```
import :column_length_io;
import :parse_fulltext_options;
import :blockmax_leaf_iterator;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `phrase_doc_iterator`

```
export module infinity_core:phrase_doc_iterator;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `phrase_freq_`

```

    float GetPhraseFreq() const { return phrase_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `pos_iters_`

```

    std::vector<std::unique_ptr<PostingIterator>> pos_iters_;
    float weight_;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `posting_iterator`

```
import :doc_iterator;
import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `prefix`

```

    void PrintTree(std::ostream &os, const std::string &prefix, bool is_final) const override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `private`

```

private:
    bool GetPhraseMatchData() {
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `public`

```

export class PhraseDocIterator final : public BlockMaxLeafIterator {
public:
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## R

### `Returns`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `RowID`

```

    bool Next(RowID doc_id) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `return`

```

    inline u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `returns`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `routine`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## S

### `Score`

```

    float BlockMaxBM25Score() override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `search`

```
    u32 estimate_doc_freq_{0};  // estimated at the beginning
    float phrase_freq_{0.0f};   // increase during search
    std::vector<float> all_tf_...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `skip_list`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `slop`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `slop_`

```
    bool GetPhraseMatchData() {
        if (slop_ == 0) {
            return GetExactPhraseMatchData();
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `statistics`

```

    // debug statistics
    u32 calc_score_cnt_ = 0;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `std`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `string`

```
    DocIteratorType GetType() const override { return DocIteratorType::kPhraseIterator; }
    std::string Name() const override { return "PhraseDocIte...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `switch`

```
    float Score() override {
        switch (ft_similarity_) {
            case FulltextSimilarity::kBM25: {
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## T

### `terms_ptr_`

```
    // debug info
    const std::vector<std::string> *terms_ptr_ = nullptr;
    std::string column_name_;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `tf_`

```

    float tf_ = 0.0f;           // current doc_id_'s tf
    u32 estimate_doc_freq_{0};  // estimated at the beginning
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `than`

```

    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the iter...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `that`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `the`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `this`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `threshold`

```

    void UpdateScoreThreshold(float threshold) override {
        if (threshold > threshold_)
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `threshold_`

```
    void UpdateScoreThreshold(float threshold) override {
        if (threshold > threshold_)
            threshold_ = threshold;
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `true`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## U

### `UpdateBlockRangeDocID`

```

    void UpdateBlockRangeDocID();

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `UpdateScoreThreshold`

```

    void UpdateScoreThreshold(float threshold) override {
        if (threshold > threshold_)
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `u32`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `unique_ptr`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `update`

```
    // Move block cursor to ensure its last_doc_id is no less than given doc_id.
    // Returns false and update doc_id_ to INVALID_ROWID if the itera...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## V

### `vector`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `void`

```

    void InitBM25Info(std::unique_ptr<FullTextColumnLengthReader> &&column_length_reader, float delta, float k1, float b) override;

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


## W

### `weight`

```
public:
    PhraseDocIterator(std::vector<std::unique_ptr<PostingIterator>> &&iters, float weight, u32 slop, FulltextSimilarity ft_similarity);

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `weight_`

```

    float GetWeight() const { return weight_; }

```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)

### `when`

```
    // Returns false and update doc_id_ to INVALID_ROWID if the iterator is exhausted.
    // Note that this routine decode skip_list only, and doesn'...
```

[↑ Back to docs](phrase_doc_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
