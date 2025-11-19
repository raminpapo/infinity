# Keywords Index: posting_iterator.cppm

**Source:** `src/storage/invertedindex/posting_iterator.cppm`
**Total Keywords:** 123

---


## A

### `assert`

```

#include <cassert>

```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## B

### `BlockLastDocID`

```

    RowID PrevBlockLastDocID() const { return last_doc_id_in_prev_block_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `BlockLowestPossibleDocID`

```

    RowID BlockLowestPossibleDocID() const { return lowest_possible_doc_id_in_current_block_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `block`

```

    RowID PrevBlockLastDocID() const { return last_doc_id_in_prev_block_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `bool`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `buffer`

```
            DecodeDocPayloadBuffer();
            return doc_payload_buffer_[GetDocOffsetInBuffer()];
        }
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `byte_slice_reader`

```

import :byte_slice_reader;
import :posting_list_format;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## C

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `ceil`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `class`

```
namespace infinity {
export class PostingIterator {
public:
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `const`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `current_row_id_`

```

    inline RowID DocID() const { return current_row_id_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `current_ttf_`

```
            for (; tf_buffer_cursor_ < offset; ++tf_buffer_cursor_) {
                current_ttf_ += tf_buffer_[tf_buffer_cursor_];
            }
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## D

### `DecodeCurrentDocPayloadBuffer`

```
        if (posting_option_.HasDocPayload()) {
            posting_decoder_->DecodeCurrentDocPayloadBuffer(doc_payload_buffer_);
        }
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `DecodeCurrentTFBuffer`

```
        assert(posting_option_.HasTfList());
        if (posting_decoder_->DecodeCurrentTFBuffer(tf_buffer_)) {
            tf_buffer_cursor_ = 0;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `DecodeDocPayloadBuffer`

```
            DecodeTFBuffer();
            DecodeDocPayloadBuffer();
            return doc_payload_buffer_[GetDocOffsetInBuffer()];
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `DecodeTFBuffer`

```
        if (posting_option_.HasDocPayload()) {
            DecodeTFBuffer();
            DecodeDocPayloadBuffer();
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `DocID`

```

    RowID PrevBlockLastDocID() const { return last_doc_id_in_prev_block_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `decode`

```
import :in_doc_pos_state;
import :multi_posting_decoder;
import :segment_posting;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `doc`

```
import :term_meta;
import :in_doc_pos_iterator;
import :in_doc_pos_state;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `doc_buffer_`

```

    i32 GetDocOffsetInBuffer() const { return doc_buffer_cursor_ - doc_buffer_base_ - 1; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `doc_buffer_base_`

```

    i32 GetDocOffsetInBuffer() const { return doc_buffer_cursor_ - doc_buffer_base_ - 1; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `doc_buffer_cursor_`

```

    i32 GetDocOffsetInBuffer() const { return doc_buffer_cursor_ - doc_buffer_base_ - 1; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `doc_freq_`

```

    u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `doc_id`

```

    bool SkipTo(RowID doc_id);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `doc_id_no_beyond`

```

    std::pair<bool, RowID> PeekInBlockRange(RowID doc_id, RowID doc_id_no_beyond);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `doc_payload_buffer_`

```
            DecodeDocPayloadBuffer();
            return doc_payload_buffer_[GetDocOffsetInBuffer()];
        }
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `docid_t`

```
    RowID current_row_id_ = INVALID_ROWID;
    docid_t *doc_buffer_cursor_ = nullptr;
    docid_t doc_buffer_[MAX_DOC_PER_RECORD] = {};
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `docpayload_t`

```

    docpayload_t GetCurrentDocPayload() {
        if (current_row_id_ == INVALID_ROWID) [[unlikely]] {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## E

### `export`

```

export module infinity_core:posting_iterator;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## F

### `false`

```
    MultiPostingDecoder *posting_decoder_ = nullptr;
    bool finish_decode_docid_ = false;
    bool finish_decode_tf_ = false;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `fetch_position`

```

    void MoveToCurrentDoc(bool fetch_position);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `finish_decode_docid_`

```
    MultiPostingDecoder *posting_decoder_ = nullptr;
    bool finish_decode_docid_ = false;
    bool finish_decode_tf_ = false;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `finish_decode_tf_`

```
    void DecodeTFBuffer() {
        if (finish_decode_tf_)
            return;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `flag`

```
public:
    PostingIterator(optionflag_t flag);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `for`

```
import :byte_slice_reader;
import :posting_list_format;
import :term_meta;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## G

### `GetBlockMaxInfo`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `GetCurrentDocPayload`

```

    docpayload_t GetCurrentDocPayload() {
        if (current_row_id_ == INVALID_ROWID) [[unlikely]] {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `GetCurrentSeekedDocCount`

```
private:
    u32 GetCurrentSeekedDocCount() const { return posting_decoder_->InnerGetSeekedDocCount() + (GetDocOffsetInBuffer() + 1); }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `GetCurrentTF`

```

    tf_t GetCurrentTF() {
        if (current_row_id_ == INVALID_ROWID) [[unlikely]] {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `GetCurrentTTF`

```

    ttf_t GetCurrentTTF() {
        if (current_row_id_ == INVALID_ROWID) [[unlikely]] {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `GetDocFreq`

```

    u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `GetDocOffsetInBuffer`

```
            DecodeDocPayloadBuffer();
            return doc_payload_buffer_[GetDocOffsetInBuffer()];
        }
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `GetPosListFormatOption`

```
    bool in_doc_pos_iter_inited_ = false;
    InDocPositionState state_ = posting_option_.GetPosListFormatOption();
    InDocPositionIterator *in_doc_...
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## H

### `HasDocPayload`

```
        }
        if (posting_option_.HasDocPayload()) {
            DecodeTFBuffer();
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `HasPosition`

```

    bool HasPosition() const { return posting_option_.HasPositionList(); }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `HasPositionList`

```

    bool HasPosition() const { return posting_option_.HasPositionList(); }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `HasTfList`

```
        }
        if (posting_option_.HasTfList()) {
            DecodeTFBuffer();
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## I

### `INVALID_ROWID`

```
    docpayload_t GetCurrentDocPayload() {
        if (current_row_id_ == INVALID_ROWID) [[unlikely]] {
            return 0;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `InDocPositionIterator`

```
    InDocPositionState state_ = posting_option_.GetPosListFormatOption();
    InDocPositionIterator *in_doc_pos_iterator_ = nullptr;
};
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `InDocPositionState`

```
    bool in_doc_pos_iter_inited_ = false;
    InDocPositionState state_ = posting_option_.GetPosListFormatOption();
    InDocPositionIterator *in_doc_...
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `Init`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `InnerGetSeekedDocCount`

```
private:
    u32 GetCurrentSeekedDocCount() const { return posting_decoder_->InnerGetSeekedDocCount() + (GetDocOffsetInBuffer() + 1); }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `i32`

```
            DecodeTFBuffer();
            i32 offset = GetDocOffsetInBuffer();
            for (; tf_buffer_cursor_ < offset; ++tf_buffer_cursor_) {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `import`

```

import :byte_slice_reader;
import :posting_list_format;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `in_doc_pos_iter_inited_`

```
    bool need_move_to_current_doc_ = false;
    bool in_doc_pos_iter_inited_ = false;
    InDocPositionState state_ = posting_option_.GetPosListFormat...
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `in_doc_pos_iterator`

```
import :term_meta;
import :in_doc_pos_iterator;
import :in_doc_pos_state;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `in_doc_pos_iterator_`

```
    InDocPositionState state_ = posting_option_.GetPosListFormatOption();
    InDocPositionIterator *in_doc_pos_iterator_ = nullptr;
};
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `in_doc_pos_state`

```
import :in_doc_pos_iterator;
import :in_doc_pos_state;
import :multi_posting_decoder;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `index_defines`

```
import :segment_posting;
import :index_defines;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `infinity`

```

export module infinity_core:posting_iterator;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:posting_iterator;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `info`

```

    // info for skiplist, block max
    RowID last_doc_id_in_prev_block_ = INVALID_ROWID;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `inline`

```

    inline RowID DocID() const { return current_row_id_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## L

### `last_doc_id_in_current_block_`

```

    RowID BlockLastDocID() const { return last_doc_id_in_current_block_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `last_doc_id_in_prev_block_`

```

    RowID PrevBlockLastDocID() const { return last_doc_id_in_prev_block_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `length`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `lowest_possible_doc_id_in_current_block_`

```

    RowID BlockLowestPossibleDocID() const { return lowest_possible_doc_id_in_current_block_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```
    docid_t *doc_buffer_cursor_ = nullptr;
    docid_t doc_buffer_[MAX_DOC_PER_RECORD] = {};
    docid_t *doc_buffer_base_ = nullptr;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `MoveToCurrentDoc`

```

    void MoveToCurrentDoc(bool fetch_position);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `MultiPostingDecoder`

```
    docpayload_t *doc_payload_buffer_ = nullptr;
    MultiPostingDecoder *posting_decoder_ = nullptr;
    bool finish_decode_docid_ = false;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `max`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `multi_posting_decoder`

```
import :in_doc_pos_state;
import :multi_posting_decoder;
import :segment_posting;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class PostingIterator {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `need_move_to_current_doc_`

```
    bool finish_decode_tf_ = false;
    bool need_move_to_current_doc_ = false;
    bool in_doc_pos_iter_inited_ = false;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `nullptr`

```
    RowID current_row_id_ = INVALID_ROWID;
    docid_t *doc_buffer_cursor_ = nullptr;
    docid_t doc_buffer_[MAX_DOC_PER_RECORD] = {};
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `numeric_limits`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## O

### `offset`

```
            DecodeTFBuffer();
            i32 offset = GetDocOffsetInBuffer();
            for (; tf_buffer_cursor_ < offset; ++tf_buffer_cursor_) {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `optionflag_t`

```
public:
    PostingIterator(optionflag_t flag);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## P

### `PeekInBlockRange`

```

    std::pair<bool, RowID> PeekInBlockRange(RowID doc_id, RowID doc_id_no_beyond);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `PostingFormatOption`

```
    std::shared_ptr<std::vector<SegmentPosting>> segment_postings_;
    PostingFormatOption posting_option_;
    u32 doc_freq_ = 0;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `PostingIterator`

```
namespace infinity {
export class PostingIterator {
public:
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `PrevBlockLastDocID`

```

    RowID PrevBlockLastDocID() const { return last_doc_id_in_prev_block_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `pair`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `pos`

```

export module infinity_core:posting_iterator;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `pos_t`

```

    void SeekPosition(pos_t pos, pos_t &result);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `posting_decoder_`

```
private:
    u32 GetCurrentSeekedDocCount() const { return posting_decoder_->InnerGetSeekedDocCount() + (GetDocOffsetInBuffer() + 1); }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `posting_iterator`

```

export module infinity_core:posting_iterator;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `posting_list_format`

```
import :byte_slice_reader;
import :posting_list_format;
import :term_meta;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `posting_option_`

```
        }
        if (posting_option_.HasDocPayload()) {
            DecodeTFBuffer();
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `private`

```

private:
    u32 GetCurrentSeekedDocCount() const { return posting_decoder_->InnerGetSeekedDocCount() + (GetDocOffsetInBuffer() + 1); }
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `public`

```
export class PostingIterator {
public:
    PostingIterator(optionflag_t flag);
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## R

### `Reset`

```

    void Reset();

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `RowID`

```

    bool SkipTo(RowID doc_id);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `result`

```

    void SeekPosition(pos_t pos, pos_t &result);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `return`

```

    u32 GetDocFreq() const { return doc_freq_; }

```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## S

### `SeekDoc`

```

    RowID SeekDoc(RowID docId);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `SeekPosition`

```

    void SeekPosition(pos_t pos, pos_t &result);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `SegmentPosting`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `SkipTo`

```

    bool SkipTo(RowID doc_id);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `seg_postings`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `segment_posting`

```
import :multi_posting_decoder;
import :segment_posting;
import :index_defines;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `segment_postings_`

```
private:
    std::shared_ptr<std::vector<SegmentPosting>> segment_postings_;
    PostingFormatOption posting_option_;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `shared_ptr`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `skiplist`

```

    // info for skiplist, block max
    RowID last_doc_id_in_prev_block_ = INVALID_ROWID;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `state_`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `state_pool_size`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `std`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## T

### `term_meta`

```
import :posting_list_format;
import :term_meta;
import :in_doc_pos_iterator;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `tf_buffer_`

```
            DecodeTFBuffer();
            return tf_buffer_[GetDocOffsetInBuffer()];
        }
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `tf_buffer_cursor_`

```
            i32 offset = GetDocOffsetInBuffer();
            for (; tf_buffer_cursor_ < offset; ++tf_buffer_cursor_) {
                current_ttf_ +=...
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `tf_t`

```

    tf_t GetCurrentTF() {
        if (current_row_id_ == INVALID_ROWID) [[unlikely]] {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `true`

```
            tf_buffer_cursor_ = 0;
            finish_decode_tf_ = true;
        }
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `ttf_t`

```

    ttf_t GetCurrentTTF() {
        if (current_row_id_ == INVALID_ROWID) [[unlikely]] {
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## U

### `u16`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `u32`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `unlikely`

```
    docpayload_t GetCurrentDocPayload() {
        if (current_row_id_ == INVALID_ROWID) [[unlikely]] {
            return 0;
```

[↑ Back to docs](posting_iterator_cppm_docs.md)


## V

### `vector`

```

    bool Init(std::shared_ptr<std::vector<SegmentPosting>> seg_postings, const u32 state_pool_size);

```

[↑ Back to docs](posting_iterator_cppm_docs.md)

### `void`

```

    void Reset();

```

[↑ Back to docs](posting_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
