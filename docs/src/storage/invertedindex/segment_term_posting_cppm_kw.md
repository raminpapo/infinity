# Keywords Index: segment_term_posting.cppm

**Source:** `src/storage/invertedindex/segment_term_posting.cppm`
**Total Keywords:** 68

---


## B

### `base_name`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `base_names`

```
    SegmentTermPostingQueue(const std::string &index_dir,
                            const std::vector<std::string> &base_names,
                    ...
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `base_names_`

```
    const std::string &index_dir_;
    const std::vector<std::string> &base_names_;
    const std::vector<RowID> &base_rowids_;
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `base_row_id`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `base_row_id_`

```

    RowID GetBeginRowID() const { return base_row_id_; }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `base_rowids`

```
                            const std::vector<std::string> &base_names,
                            const std::vector<RowID> &base_rowids,
           ...
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `base_rowids_`

```
    const std::vector<std::string> &base_names_;
    const std::vector<RowID> &base_rowids_;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `bool`

```

    bool HasNext();

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## C

### `ColumnIndexIterator`

```
    PostingDecoder *posting_decoder_{nullptr};
    std::shared_ptr<ColumnIndexIterator> column_index_iterator_{};
};
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `class`

```
namespace infinity {
// Utility class for posting merging
export class SegmentTermPosting {
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `column_index_iterator`

```
import :term_meta;
import :column_index_iterator;
import :index_defines;
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `column_index_iterator_`

```
    PostingDecoder *posting_decoder_{nullptr};
    std::shared_ptr<ColumnIndexIterator> column_index_iterator_{};
};
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `compare`

```
    bool operator()(const SegmentTermPosting *item1, const SegmentTermPosting *item2) {
        int ret = item1->term_.compare(item2->term_);
        ...
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `const`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## E

### `Empty`

```

    bool Empty() const { return segment_term_postings_.empty(); }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `empty`

```

    bool Empty() const { return segment_term_postings_.empty(); }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `export`

```
export module infinity_core:segment_term_posting;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## F

### `file_writer`

```

import :file_writer;
import :posting_decoder;
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `flag`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `for`

```
namespace infinity {
// Utility class for posting merging
export class SegmentTermPosting {
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## G

### `GetBeginRowID`

```

    RowID GetBeginRowID() const { return base_row_id_; }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `GetCurrentMerging`

```

    const std::vector<SegmentTermPosting *> &GetCurrentMerging(std::string &term);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `GetPostingDecoder`

```

    PostingDecoder *GetPostingDecoder() { return posting_decoder_; }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## H

### `HasNext`

```

    bool HasNext();

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## I

### `import`

```

import :file_writer;
import :posting_decoder;
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `index_defines`

```
import :posting_decoder;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `index_dir`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `index_dir_`

```
    using PriorityQueue = std::priority_queue<SegmentTermPosting *, std::vector<SegmentTermPosting *>, SegmentTermPostingComparator>;
    const std::s...
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `infinity`

```
export module infinity_core:segment_term_posting;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:segment_term_posting;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `int`

```

import internal_types;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `item1`

```
public:
    bool operator()(const SegmentTermPosting *item1, const SegmentTermPosting *item2) {
        int ret = item1->term_.compare(item2->term_);
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `item2`

```
public:
    bool operator()(const SegmentTermPosting *item1, const SegmentTermPosting *item2) {
        int ret = item1->term_.compare(item2->term_);
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## M

### `MoveToNextTerm`

```

    void MoveToNextTerm();

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `merging`

```
namespace infinity {
// Utility class for posting merging
export class SegmentTermPosting {
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `merging_term_postings_`

```
    PriorityQueue segment_term_postings_;
    std::vector<SegmentTermPosting *> merging_term_postings_;
};
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `module`

```
export module infinity_core:segment_term_posting;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
// Utility class for posting merging
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `nullptr`

```
    std::string term_{};
    PostingDecoder *posting_decoder_{nullptr};
    std::shared_ptr<ColumnIndexIterator> column_index_iterator_{};
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## O

### `operator`

```
public:
    bool operator()(const SegmentTermPosting *item1, const SegmentTermPosting *item2) {
        int ret = item1->term_.compare(item2->term_);
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `optionflag_t`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## P

### `PostingDecoder`

```

    PostingDecoder *GetPostingDecoder() { return posting_decoder_; }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `PriorityQueue`

```
private:
    using PriorityQueue = std::priority_queue<SegmentTermPosting *, std::vector<SegmentTermPosting *>, SegmentTermPostingComparator>;
    con...
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `posting`

```
export module infinity_core:segment_term_posting;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `posting_decoder`

```
import :file_writer;
import :posting_decoder;
import :index_defines;
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `posting_decoder_`

```

    PostingDecoder *GetPostingDecoder() { return posting_decoder_; }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `priority_queue`

```
private:
    using PriorityQueue = std::priority_queue<SegmentTermPosting *, std::vector<SegmentTermPosting *>, SegmentTermPostingComparator>;
    con...
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `private`

```

private:
    using PriorityQueue = std::priority_queue<SegmentTermPosting *, std::vector<SegmentTermPosting *>, SegmentTermPostingComparator>;
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `public`

```
export class SegmentTermPosting {
public:
    SegmentTermPosting();
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## R

### `RowID`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `ret`

```

    RowID GetBeginRowID() const { return base_row_id_; }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `return`

```

    RowID GetBeginRowID() const { return base_row_id_; }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## S

### `SegmentTermPosting`

```
// Utility class for posting merging
export class SegmentTermPosting {
public:
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `SegmentTermPostingComparator`

```

class SegmentTermPostingComparator {
public:
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `SegmentTermPostingQueue`

```

export class SegmentTermPostingQueue {
public:
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `segment_term_posting`

```
export module infinity_core:segment_term_posting;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `segment_term_postings_`

```

    bool Empty() const { return segment_term_postings_.empty(); }

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `shared_ptr`

```
    PostingDecoder *posting_decoder_{nullptr};
    std::shared_ptr<ColumnIndexIterator> column_index_iterator_{};
};
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `std`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `string`

```

    SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag);

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## T

### `term`

```
export module infinity_core:segment_term_posting;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `term_`

```
export module infinity_core:segment_term_posting;

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `term_meta`

```
import :index_defines;
import :term_meta;
import :column_index_iterator;
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## U

### `Utility`

```
namespace infinity {
// Utility class for posting merging
export class SegmentTermPosting {
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `using`

```
private:
    using PriorityQueue = std::priority_queue<SegmentTermPosting *, std::vector<SegmentTermPosting *>, SegmentTermPostingComparator>;
    con...
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


## V

### `vector`

```
    SegmentTermPostingQueue(const std::string &index_dir,
                            const std::vector<std::string> &base_names,
                    ...
```

[↑ Back to docs](segment_term_posting_cppm_docs.md)

### `void`

```

    void MoveToNextTerm();

```

[↑ Back to docs](segment_term_posting_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
