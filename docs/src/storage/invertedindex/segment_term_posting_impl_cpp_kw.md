# Keywords Index: segment_term_posting_impl.cpp

**Source:** `src/storage/invertedindex/segment_term_posting_impl.cpp`
**Total Keywords:** 64

---


## B

### `base_name`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `base_names`

```
SegmentTermPostingQueue::SegmentTermPostingQueue(const std::string &index_dir,
                                                 const std::vector<std:...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `base_names_`

```
                                                 optionflag_t flag)
    : index_dir_(index_dir), base_names_(base_names), base_rowids_(base_rowids) {
...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `base_row_id`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `base_row_id_`

```
SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_ro...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `base_rowids`

```
                                                 const std::vector<std::string> &base_names,
                                                 const st...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `base_rowids_`

```
                                                 optionflag_t flag)
    : index_dir_(index_dir), base_names_(base_names), base_rowids_(base_rowids) {
...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `bool`

```

bool SegmentTermPosting::HasNext() {
    if (column_index_iterator_->Next(term_, posting_decoder_)) {
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## C

### `ColumnIndexIterator`

```
    : base_row_id_(base_row_id) {
    column_index_iterator_ = std::make_shared<ColumnIndexIterator>(index_dir, base_name, flag);
}
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `clear`

```
    }
    merging_term_postings_.clear();
}
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `column_index_iterator`

```
import :term_meta;
import :column_index_iterator;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `column_index_iterator_`

```
    : base_row_id_(base_row_id) {
    column_index_iterator_ = std::make_shared<ColumnIndexIterator>(index_dir, base_name, flag);
}
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `compare`

```
    term_posting = segment_term_postings_.size() > 0 ? segment_term_postings_.top() : nullptr;
    while (term_posting != nullptr && (term_posting->te...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `const`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## D

### `delete`

```
        } else
            delete segment_term_posting;
    }
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## E

### `else`

```
            segment_term_postings_.push(segment_term_posting);
        } else
            delete segment_term_posting;
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `empty`

```
SegmentTermPostingQueue::~SegmentTermPostingQueue() {
    while (!segment_term_postings_.empty()) {
        SegmentTermPosting *segment_term_posting =...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## F

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `file_writer`

```
import :segment_term_posting;
import :file_writer;
import :index_defines;
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `flag`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `for`

```
    : index_dir_(index_dir), base_names_(base_names), base_rowids_(base_rowids) {
    for (u32 i = 0; i < base_names.size(); ++i) {
        SegmentTer...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## G

### `GetCurrentMerging`

```

const std::vector<SegmentTermPosting *> &SegmentTermPostingQueue::GetCurrentMerging(std::string &term) {
    SegmentTermPosting *term_posting = segme...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## H

### `HasNext`

```

bool SegmentTermPosting::HasNext() {
    if (column_index_iterator_->Next(term_, posting_decoder_)) {
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:segment_term_posting.impl;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `import`

```

import :segment_term_posting;
import :file_writer;
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `index_defines`

```
import :file_writer;
import :index_defines;
import :posting_decoder;
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `index_dir`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `index_dir_`

```
                                                 optionflag_t flag)
    : index_dir_(index_dir), base_names_(base_names), base_rowids_(base_rowids) {
...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:segment_term_posting.impl;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:segment_term_posting.impl;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## M

### `MoveToNextTerm`

```

void SegmentTermPostingQueue::MoveToNextTerm() {
    for (u32 i = 0; i < merging_term_postings_.size(); ++i) {
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `make_shared`

```
    : base_row_id_(base_row_id) {
    column_index_iterator_ = std::make_shared<ColumnIndexIterator>(index_dir, base_name, flag);
}
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `merging_term_postings_`

```
    }
    for (u32 i = 0; i < merging_term_postings_.size(); ++i) {
        delete merging_term_postings_[i];
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `module`

```
module infinity_core:segment_term_posting.impl;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## N

### `Next`

```

bool SegmentTermPosting::HasNext() {
    if (column_index_iterator_->Next(term_, posting_decoder_)) {
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `new`

```
    for (u32 i = 0; i < base_names.size(); ++i) {
        SegmentTermPosting *segment_term_posting = new SegmentTermPosting(index_dir, base_names[i], ...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `nullptr`

```
    merging_term_postings_.push_back(term_posting);
    term_posting = segment_term_postings_.size() > 0 ? segment_term_postings_.top() : nullptr;
   ...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## O

### `optionflag_t`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## P

### `pop`

```
        SegmentTermPosting *segment_term_posting = segment_term_postings_.top();
        segment_term_postings_.pop();
        delete segment_term_pos...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `posting_decoder`

```
import :index_defines;
import :posting_decoder;
import :term_meta;
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `posting_decoder_`

```
bool SegmentTermPosting::HasNext() {
    if (column_index_iterator_->Next(term_, posting_decoder_)) {
        return true;
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `push`

```
        if (segment_term_posting->HasNext()) {
            segment_term_postings_.push(segment_term_posting);
        } else
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `push_back`

```
    segment_term_postings_.pop();
    merging_term_postings_.push_back(term_posting);
    term_posting = segment_term_postings_.size() > 0 ? segment_t...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## R

### `RowID`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `return`

```
    if (column_index_iterator_->Next(term_, posting_decoder_)) {
        return true;
    }
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## S

### `SegmentTermPosting`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `SegmentTermPostingQueue`

```

SegmentTermPostingQueue::SegmentTermPostingQueue(const std::string &index_dir,
                                                 const std::vector<std...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `segment_term_posting`

```
module infinity_core:segment_term_posting.impl;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `segment_term_postings_`

```
        if (segment_term_posting->HasNext()) {
            segment_term_postings_.push(segment_term_posting);
        } else
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `size`

```
    : index_dir_(index_dir), base_names_(base_names), base_rowids_(base_rowids) {
    for (u32 i = 0; i < base_names.size(); ++i) {
        SegmentTer...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `std`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `string`

```

SegmentTermPosting::SegmentTermPosting(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag)
    : base_r...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## T

### `term`

```
module infinity_core:segment_term_posting.impl;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `term_`

```
module infinity_core:segment_term_posting.impl;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `term_meta`

```
import :posting_decoder;
import :term_meta;
import :column_index_iterator;
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `term_posting`

```
module infinity_core:segment_term_posting.impl;

```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `top`

```
    while (!segment_term_postings_.empty()) {
        SegmentTermPosting *segment_term_posting = segment_term_postings_.top();
        segment_term_po...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `true`

```
    if (column_index_iterator_->Next(term_, posting_decoder_)) {
        return true;
    }
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## U

### `u32`

```
    : index_dir_(index_dir), base_names_(base_names), base_rowids_(base_rowids) {
    for (u32 i = 0; i < base_names.size(); ++i) {
        SegmentTer...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## V

### `vector`

```
SegmentTermPostingQueue::SegmentTermPostingQueue(const std::string &index_dir,
                                                 const std::vector<std:...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)

### `void`

```

void SegmentTermPostingQueue::MoveToNextTerm() {
    for (u32 i = 0; i < merging_term_postings_.size(); ++i) {
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


## W

### `while`

```
SegmentTermPostingQueue::~SegmentTermPostingQueue() {
    while (!segment_term_postings_.empty()) {
        SegmentTermPosting *segment_term_posting =...
```

[↑ Back to docs](segment_term_posting_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
