# Keywords Index: posting_iterator_impl.cpp

**Source:** `src/storage/invertedindex/posting_iterator_impl.cpp`
**Total Keywords:** 124

---


## A

### `and`

```
    RowID current_row_id = finish_decode_docid_ ? current_row_id_ : INVALID_ROWID;
    if (current_row_id != INVALID_ROWID and row_id <= current_row_i...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `assert`

```
#include "common/utility/builtin.h"
#include <cassert>

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `auto`

```
    segment_postings_ = std::move(seg_postings);
    for (auto &seg_posting : *segment_postings_) {
        doc_freq_ += seg_posting.GetTermMeta().Get...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## B

### `block`

```
bool PostingIterator::SkipTo(RowID doc_id) {
    if (doc_id > last_doc_id_in_current_block_ or last_doc_id_in_current_block_ == INVALID_ROWID) {
     ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `bool`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `builtin`

```

#include "common/utility/builtin.h"
#include <cassert>
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :posting_iterator;
import :byte_slice_reader;
import :posting_list_format;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## C

### `cassert`

```
#include "common/utility/builtin.h"
#include <cassert>

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `ceil`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> PostingIterator::GetBlockMaxInfo() con...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `common`

```

#include "common/utility/builtin.h"
#include <cassert>
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `const`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `current_row_id`

```
    if (segment_postings_.get() == nullptr || segment_postings_->empty()) [[unlikely]] {
        current_row_id_ = INVALID_ROWID;
        return INVAL...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `current_row_id_`

```
    if (segment_postings_.get() == nullptr || segment_postings_->empty()) [[unlikely]] {
        current_row_id_ = INVALID_ROWID;
        return INVAL...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `current_ttf`

```
                                        last_doc_id_in_current_block_,
                                        current_ttf_);
    }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `current_ttf_`

```
                                        last_doc_id_in_current_block_,
                                        current_ttf_);
    }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `cursor`

```
        current_row_id = last_doc_id_in_prev_block_ + doc_buffer_[0];
        doc_buffer_cursor_ = doc_buffer_ + 1;
        finish_decode_docid_ = tru...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## D

### `DecodeCurrentDocIDBuffer`

```
    if (!finish_decode_docid_) {
        posting_decoder_->DecodeCurrentDocIDBuffer(doc_buffer_);
        current_row_id = last_doc_id_in_prev_block_ ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `delete`

```
    if (posting_decoder_) {
        delete posting_decoder_;
    }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `doc`

```
import :term_meta;
import :in_doc_pos_iterator;
import :multi_posting_decoder;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `doc_buffer_`

```
    doc_payload_buffer_ = (docpayload_t *)malloc(sizeof(docpayload_t) * MAX_DOC_PER_RECORD);
    doc_buffer_base_ = doc_buffer_;
}
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `doc_buffer_base_`

```
    doc_payload_buffer_ = (docpayload_t *)malloc(sizeof(docpayload_t) * MAX_DOC_PER_RECORD);
    doc_buffer_base_ = doc_buffer_;
}
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `doc_buffer_cursor_`

```
        current_row_id = last_doc_id_in_prev_block_ + doc_buffer_[0];
        doc_buffer_cursor_ = doc_buffer_ + 1;
        finish_decode_docid_ = tru...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `doc_freq_`

```
    for (auto &seg_posting : *segment_postings_) {
        doc_freq_ += seg_posting.GetTermMeta().GetDocFreq();
    }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `doc_id`

```

bool PostingIterator::SkipTo(RowID doc_id) {
    if (doc_id > last_doc_id_in_current_block_ or last_doc_id_in_current_block_ == INVALID_ROWID) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `doc_id_no_beyond`

```

std::pair<bool, RowID> PostingIterator::PeekInBlockRange(RowID doc_id, RowID doc_id_no_beyond) {
    if (!finish_decode_docid_) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `doc_payload_buffer_`

```
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
    doc_payload_buffer_ = (docpayload_t *)malloc(sizeof(docpayload_t) * MAX_DOC_PE...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `docid_t`

```
    }
    docid_t *cursor = doc_buffer_cursor_;
    while (current_row_id < row_id) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `docpayload_t`

```
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
    doc_payload_buffer_ = (docpayload_t *)malloc(sizeof(docpayload_t) * MAX_DOC_PE...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## E

### `else`

```
            in_doc_pos_iterator_->Init(state_);
        } else {
            result = INVALID_POSITION;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `empty`

```
RowID PostingIterator::SeekDoc(RowID row_id) {
    if (segment_postings_.get() == nullptr || segment_postings_->empty()) [[unlikely]] {
        curren...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## F

### `false`

```
    if (doc_id > last_doc_id_in_current_block_ or last_doc_id_in_current_block_ == INVALID_ROWID) {
        finish_decode_docid_ = false;
        fini...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `fetch_position`

```

void PostingIterator::MoveToCurrentDoc(bool fetch_position) {
    need_move_to_current_doc_ = false;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `finish_decode_docid_`

```
    if (doc_id > last_doc_id_in_current_block_ or last_doc_id_in_current_block_ == INVALID_ROWID) {
        finish_decode_docid_ = false;
        fini...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `finish_decode_tf_`

```
        finish_decode_docid_ = false;
        finish_decode_tf_ = false;
        return posting_decoder_->SkipTo(doc_id,
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `flag`

```

PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `for`

```
import :byte_slice_reader;
import :posting_list_format;
import :term_meta;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `free`

```
    if (tf_buffer_) {
        free((void *)tf_buffer_);
    }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## G

### `GetBlockMaxInfo`

```
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> PostingIterator::GetBlockMaxInfo() const { return posting_d...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `GetCurrentSeekedDocCount`

```

        u32 seeked_doc_count = GetCurrentSeekedDocCount();
        state_.SetSeekedDocCount(seeked_doc_count);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `GetCurrentTF`

```
        state_.SetRowID(current_row_id_);
        state_.SetTermFreq(GetCurrentTF());

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `GetCurrentTTF`

```
            ttf_t current_ttf = 0;
            current_ttf = GetCurrentTTF();
            posting_decoder_->MoveToCurrentDocPosition(current_ttf);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `GetDocFreq`

```
    for (auto &seg_posting : *segment_postings_) {
        doc_freq_ += seg_posting.GetTermMeta().GetDocFreq();
    }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `GetInDocPositionIterator`

```
            in_doc_pos_iter_inited_ = true;
            in_doc_pos_iterator_ = posting_decoder_->GetInDocPositionIterator();
            in_doc_pos_it...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `GetTermMeta`

```
    for (auto &seg_posting : *segment_postings_) {
        doc_freq_ += seg_posting.GetTermMeta().GetDocFreq();
    }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `get`

```
RowID PostingIterator::SeekDoc(RowID row_id) {
    if (segment_postings_.get() == nullptr || segment_postings_->empty()) [[unlikely]] {
        curren...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## H

### `HasPositionList`

```

        if (fetch_position && posting_option_.HasPositionList()) {
            ttf_t current_ttf = 0;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `HasTermFrequency`

```
    in_doc_pos_iter_inited_ = false;
    if (posting_option_.HasTermFrequency()) {
        state_.SetRowID(current_row_id_);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## I

### `INVALID_POSITION`

```
        } else {
            result = INVALID_POSITION;
            return;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `INVALID_ROWID`

```
bool PostingIterator::SkipTo(RowID doc_id) {
    if (doc_id > last_doc_id_in_current_block_ or last_doc_id_in_current_block_ == INVALID_ROWID) {
     ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `Init`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `impl`

```

module infinity_core:posting_iterator.impl;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `import`

```

import :posting_iterator;
import :byte_slice_reader;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `in_doc_pos_iter_inited_`

```
    need_move_to_current_doc_ = false;
    in_doc_pos_iter_inited_ = false;
    if (posting_option_.HasTermFrequency()) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `in_doc_pos_iterator`

```
import :term_meta;
import :in_doc_pos_iterator;
import :multi_posting_decoder;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `in_doc_pos_iterator_`

```
            in_doc_pos_iter_inited_ = true;
            in_doc_pos_iterator_ = posting_decoder_->GetInDocPositionIterator();
            in_doc_pos_it...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `in_doc_pos_state`

```
import :segment_posting;
import :in_doc_pos_state;
import :index_defines;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `include`

```

#include "common/utility/builtin.h"
#include <cassert>
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :in_doc_pos_state;
import :index_defines;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:posting_iterator.impl;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:posting_iterator.impl;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## L

### `last_doc_id_in_current_block_`

```
bool PostingIterator::SkipTo(RowID doc_id) {
    if (doc_id > last_doc_id_in_current_block_ or last_doc_id_in_current_block_ == INVALID_ROWID) {
     ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `last_doc_id_in_prev_block_`

```
        return posting_decoder_->SkipTo(doc_id,
                                        last_doc_id_in_prev_block_,
                                  ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `length`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> PostingIterator::GetBlockMaxInfo() con...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `lowest_possible_doc_id_in_current_block_`

```
                                        last_doc_id_in_prev_block_,
                                        lowest_possible_doc_id_in_current_block_,
...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```
PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
    ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `MoveToCurrentDoc`

```

void PostingIterator::MoveToCurrentDoc(bool fetch_position) {
    need_move_to_current_doc_ = false;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `MoveToCurrentDocPosition`

```
            current_ttf = GetCurrentTTF();
            posting_decoder_->MoveToCurrentDocPosition(current_ttf);
        }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `MultiPostingDecoder`

```

    posting_decoder_ = new MultiPostingDecoder(posting_option_, &state_);
    posting_decoder_->Init(segment_postings_);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `malloc`

```
PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
    ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `max`

```

// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `move`

```
bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
  ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `multi_posting_decoder`

```
import :in_doc_pos_iterator;
import :multi_posting_decoder;
import :segment_posting;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `need_move_to_current_doc_`

```
    doc_buffer_cursor_ = cursor;
    need_move_to_current_doc_ = true;
    return current_row_id;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `new`

```

    posting_decoder_ = new MultiPostingDecoder(posting_option_, &state_);
    posting_decoder_->Init(segment_postings_);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `nullptr`

```
RowID PostingIterator::SeekDoc(RowID row_id) {
    if (segment_postings_.get() == nullptr || segment_postings_->empty()) [[unlikely]] {
        curren...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `numeric_limits`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> PostingIterator::GetBlockMaxInfo() con...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## O

### `optionflag_t`

```

PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## P

### `PeekInBlockRange`

```

std::pair<bool, RowID> PostingIterator::PeekInBlockRange(RowID doc_id, RowID doc_id_no_beyond) {
    if (!finish_decode_docid_) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `PostingIterator`

```

PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `pair`

```
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> PostingIterator::GetBlockMaxInfo() const { return posting_d...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `pos`

```

module infinity_core:posting_iterator.impl;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `pos_t`

```

void PostingIterator::SeekPosition(pos_t pos, pos_t &result) {
    if (need_move_to_current_doc_) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `posting_decoder_`

```
    }
    if (posting_decoder_) {
        delete posting_decoder_;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `posting_iterator`

```

module infinity_core:posting_iterator.impl;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `posting_list_format`

```
import :byte_slice_reader;
import :posting_list_format;
import :term_meta;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `posting_option_`

```

PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## R

### `Reset`

```
    }
    Reset();
    return true;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `RowID`

```

bool PostingIterator::SkipTo(RowID doc_id) {
    if (doc_id > last_doc_id_in_current_block_ or last_doc_id_in_current_block_ == INVALID_ROWID) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `result`

```

void PostingIterator::SeekPosition(pos_t pos, pos_t &result) {
    if (need_move_to_current_doc_) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `return`

```
    Reset();
    return true;
}
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `row_id`

```

RowID PostingIterator::SeekDoc(RowID row_id) {
    if (segment_postings_.get() == nullptr || segment_postings_->empty()) [[unlikely]] {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## S

### `SeekDoc`

```

RowID PostingIterator::SeekDoc(RowID row_id) {
    if (segment_postings_.get() == nullptr || segment_postings_->empty()) [[unlikely]] {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `SeekPosition`

```

void PostingIterator::SeekPosition(pos_t pos, pos_t &result) {
    if (need_move_to_current_doc_) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `SegmentPosting`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `SetRowID`

```
    if (posting_option_.HasTermFrequency()) {
        state_.SetRowID(current_row_id_);
        state_.SetTermFreq(GetCurrentTF());
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `SetSeekedDocCount`

```
        u32 seeked_doc_count = GetCurrentSeekedDocCount();
        state_.SetSeekedDocCount(seeked_doc_count);

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `SetTermFreq`

```
        state_.SetRowID(current_row_id_);
        state_.SetTermFreq(GetCurrentTF());

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `SkipTo`

```

bool PostingIterator::SkipTo(RowID doc_id) {
    if (doc_id > last_doc_id_in_current_block_ or last_doc_id_in_current_block_ == INVALID_ROWID) {
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `seeked_doc_count`

```

        u32 seeked_doc_count = GetCurrentSeekedDocCount();
        state_.SetSeekedDocCount(seeked_doc_count);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `seg_posting`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `seg_postings`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `segment_posting`

```
import :multi_posting_decoder;
import :segment_posting;
import :in_doc_pos_state;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `segment_postings_`

```
bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
  ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `shared_ptr`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `size`

```
PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
    ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `sizeof`

```
PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
    ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `state_`

```
    if (posting_option_.HasTermFrequency()) {
        state_.SetRowID(current_row_id_);
        state_.SetTermFreq(GetCurrentTF());
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## T

### `term_meta`

```
import :posting_list_format;
import :term_meta;
import :in_doc_pos_iterator;
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `tf_buffer_`

```
PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
    ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `tf_t`

```
PostingIterator::PostingIterator(optionflag_t flag) : posting_option_(flag) {
    tf_buffer_ = (tf_t *)malloc(sizeof(tf_t) * MAX_DOC_PER_RECORD);
    ...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `true`

```
    Reset();
    return true;
}
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `ttf_t`

```
        if (fetch_position && posting_option_.HasPositionList()) {
            ttf_t current_ttf = 0;
            current_ttf = GetCurrentTTF();
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## U

### `u16`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> PostingIterator::GetBlockMaxInfo() con...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `u32`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `unlikely`

```
RowID PostingIterator::SeekDoc(RowID row_id) {
    if (segment_postings_.get() == nullptr || segment_postings_->empty()) [[unlikely]] {
        curren...
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `utility`

```

#include "common/utility/builtin.h"
#include <cassert>
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## V

### `vector`

```

bool PostingIterator::Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32) {
    segment_postings_ = std::move(seg_postings);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)

### `void`

```
    if (tf_buffer_) {
        free((void *)tf_buffer_);
    }
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


## W

### `while`

```
    docid_t *cursor = doc_buffer_cursor_;
    while (current_row_id < row_id) {
        current_row_id += *(cursor++);
```

[↑ Back to docs](posting_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
