# Keywords Index: multi_posting_decoder_impl.cpp

**Source:** `src/storage/invertedindex/multi_posting_decoder_impl.cpp`
**Total Keywords:** 147

---


## A

### `assert`

```

#include <cassert>

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## B

### `ByteSliceList`

```
    ByteSliceReader doc_list_reader;
    ByteSliceList *posting_list = cur_segment_posting.GetSliceListPtr().get();
    doc_list_reader.Open(posting_l...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `ByteSliceReader`

```
bool MultiPostingDecoder::DiskSegMoveToSegment(SegmentPosting &cur_segment_posting) {
    ByteSliceReader doc_list_reader;
    ByteSliceList *posting_...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `base_row_id_`

```
    }
    docid_t cur_seg_doc_id = (start_row_id >= base_row_id_) ? docid_t(start_row_id - base_row_id_) : 0;
    docid_t prev_last_doc_id, last_doc_i...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `block`

```

// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `bool`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `byte_slice`

```
import :multi_posting_decoder;
import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :index_decoder;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## C

### `CreateDocIndexDecoder`

```

IndexDecoder *MultiPostingDecoder::CreateDocIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_read...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `CreateInMemPostingDecoder`

```
bool MultiPostingDecoder::MemSegMoveToSegment(const std::shared_ptr<PostingWriter> &posting_writer) {
    InMemPostingDecoder *posting_decoder = posti...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `CreateIndexDecoder`

```

IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_re...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `ceil`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> MultiPostingDecoder::GetBlockMaxInfo()...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `const`

```
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> MultiPostingDecoder::GetBlockMaxInfo() const { return index...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `cur_seg_doc_id`

```
    }
    docid_t cur_seg_doc_id = (start_row_id >= base_row_id_) ? docid_t(start_row_id - base_row_id_) : 0;
    docid_t prev_last_doc_id, last_doc_i...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `cur_segment_posting`

```
    segment_cursor_ = locate_seg_cursor;
    SegmentPosting &cur_segment_posting = (*seg_postings_)[segment_cursor_];
    base_row_id_ = cur_segment_p...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `current`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `current_ttf`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## D

### `DecodeCurrentDocIDBuffer`

```

bool MultiPostingDecoder::DecodeCurrentDocIDBuffer(docid_t *doc_buffer) {
    if (need_decode_doc_id_) {
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `DecodeCurrentDocPayloadBuffer`

```

void MultiPostingDecoder::DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) {
    assert(!need_decode_doc_id_);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `DecodeCurrentTFBuffer`

```

bool MultiPostingDecoder::DecodeCurrentTFBuffer(tf_t *tf_buffer) {
    assert(!need_decode_doc_id_);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `DecodeSkipList`

```
    docid_t prev_last_doc_id, last_doc_id;
    if (!index_decoder_->DecodeSkipList(cur_seg_doc_id, prev_last_doc_id, last_doc_id, current_ttf)) {
    ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `DiskSegMoveToSegment`

```
    } else {
        return DiskSegMoveToSegment(cur_segment_posting);
    }
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `delete`

```
    if (index_decoder_) {
        delete index_decoder_;
    }
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc`

```
import :index_decoder;
import :in_doc_pos_iterator;
import :in_doc_pos_state;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_buffer`

```

bool MultiPostingDecoder::DecodeCurrentDocIDBuffer(docid_t *doc_buffer) {
    if (need_decode_doc_id_) {
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_list_begin_pos`

```

IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_re...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_list_reader`

```
IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_rea...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_list_reader_`

```
IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_rea...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_list_size`

```
    u32 doc_skiplist_size = doc_list_reader.ReadVUInt32();
    u32 doc_list_size = doc_list_reader.ReadVUInt32();

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_payload_buffer`

```

void MultiPostingDecoder::DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) {
    assert(!need_decode_doc_id_);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_reader_`

```
IndexDecoder *MultiPostingDecoder::CreateDocIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_reade...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_skiplist_end`

```
    u32 doc_skiplist_start = doc_list_reader.Tell();
    u32 doc_skiplist_end = doc_skiplist_start + doc_skiplist_size;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_skiplist_size`

```

    u32 doc_skiplist_size = doc_list_reader.ReadVUInt32();
    u32 doc_list_size = doc_list_reader.ReadVUInt32();
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `doc_skiplist_start`

```
    index_decoder_ = CreateIndexDecoder(doc_list_begin_pos);
    u32 doc_skiplist_start = doc_list_reader.Tell();
    u32 doc_skiplist_end = doc_skipl...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `docid`

```

bool MultiPostingDecoder::DecodeCurrentDocIDBuffer(docid_t *doc_buffer) {
    if (need_decode_doc_id_) {
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `docid_t`

```

bool MultiPostingDecoder::DecodeCurrentDocIDBuffer(docid_t *doc_buffer) {
    if (need_decode_doc_id_) {
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `docpayload_t`

```

void MultiPostingDecoder::DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) {
    assert(!need_decode_doc_id_);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## E

### `else`

```
        return MemSegMoveToSegment(posting_writer);
    } else {
        return DiskSegMoveToSegment(cur_segment_posting);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## F

### `false`

```
            current_ttf = 0;
            return false;
        }
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `format_option_`

```
    need_decode_doc_id_ = true;
    need_decode_tf_ = format_option_.HasTfList();
    need_decode_doc_payload_ = format_option_.HasDocPayload();
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## G

### `GetBeginRowID`

```
    SegmentPosting &cur_segment_posting = (*seg_postings_)[segment_cursor_];
    base_row_id_ = cur_segment_posting.GetBeginRowID();
    const std::sh...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetBlockMaxInfo`

```
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> MultiPostingDecoder::GetBlockMaxInfo() const { return index...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetDocFreq`

```

    index_decoder_->InitSkipList(doc_skiplist_start, doc_skiplist_end, posting_list, term_meta.GetDocFreq());

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetDocListFormatOption`

```
IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_rea...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetInMemDocListDecoder`

```
    }
    index_decoder_ = posting_decoder->GetInMemDocListDecoder();
    if (format_option_.HasPositionList()) {
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetInMemPositionListDecoder`

```
    if (format_option_.HasPositionList()) {
        InMemPositionListDecoder *pos_decoder = posting_decoder->GetInMemPositionListDecoder();
        in...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetInMemPostingWriter`

```
    base_row_id_ = cur_segment_posting.GetBeginRowID();
    const std::shared_ptr<PostingWriter> &posting_writer = cur_segment_posting.GetInMemPosting...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetPosListFormatOption`

```
        }
        in_doc_pos_iterator_ = new InDocPositionIterator(format_option_.GetPosListFormatOption());
    }
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetSegmentBaseRowId`

```
                                           ttf_t &current_ttf) {
    RowID next_seg_base_row_id = GetSegmentBaseRowId(segment_cursor_);
    if (next_s...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetSliceListPtr`

```
    ByteSliceReader doc_list_reader;
    ByteSliceList *posting_list = cur_segment_posting.GetSliceListPtr().get();
    doc_list_reader.Open(posting_l...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetTermMeta`

```
    doc_list_reader_.Open(posting_list);
    const TermMeta &term_meta = cur_segment_posting.GetTermMeta();

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `GetTotalTermFreq`

```
        u32 pos_list_begin = doc_list_reader.Tell() + doc_skiplist_size + doc_list_size;
        in_doc_state_keeper_.MoveToSegment(posting_list, term...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `get`

```
    ByteSliceReader doc_list_reader;
    ByteSliceList *posting_list = cur_segment_posting.GetSliceListPtr().get();
    doc_list_reader.Open(posting_l...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## H

### `HasDocPayload`

```
    need_decode_tf_ = format_option_.HasTfList();
    need_decode_doc_payload_ = format_option_.HasDocPayload();

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `HasPositionList`

```
    index_decoder_ = posting_decoder->GetInMemDocListDecoder();
    if (format_option_.HasPositionList()) {
        InMemPositionListDecoder *pos_deco...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `HasTfList`

```
    need_decode_doc_id_ = true;
    need_decode_tf_ = format_option_.HasTfList();
    need_decode_doc_payload_ = format_option_.HasDocPayload();
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```
        if (!MoveToSegment(start_row_id)) [[unlikely]] {
            prev_last_doc_id = INVALID_ROWID;
            lowest_possible_doc_id = INVALID_RO...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `InDocPositionIterator`

```
        }
        in_doc_pos_iterator_ = new InDocPositionIterator(format_option_.GetPosListFormatOption());
    }
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `InMemPositionListDecoder`

```
    if (format_option_.HasPositionList()) {
        InMemPositionListDecoder *pos_decoder = posting_decoder->GetInMemPositionListDecoder();
        in...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `InMemPostingDecoder`

```
bool MultiPostingDecoder::MemSegMoveToSegment(const std::shared_ptr<PostingWriter> &posting_writer) {
    InMemPostingDecoder *posting_decoder = posti...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `IndexDecoder`

```

IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_re...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `Init`

```

void MultiPostingDecoder::Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings) {
    seg_postings_ = seg_postings;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `InitSkipList`

```

    index_decoder_->InitSkipList(doc_skiplist_start, doc_skiplist_end, posting_list, term_meta.GetDocFreq());

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `impl`

```

module infinity_core:multi_posting_decoder.impl;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `import`

```

import :multi_posting_decoder;
import :byte_slice;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `in_doc_pos_iterator`

```
import :index_decoder;
import :in_doc_pos_iterator;
import :in_doc_pos_state;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `in_doc_pos_iterator_`

```
    }
    if (in_doc_pos_iterator_) {
        delete in_doc_pos_iterator_;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `in_doc_pos_state`

```
import :in_doc_pos_iterator;
import :in_doc_pos_state;
import :in_doc_state_keeper;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `in_doc_state_keeper`

```
import :in_doc_pos_state;
import :in_doc_state_keeper;
import :segment_posting;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `in_doc_state_keeper_`

```
        InMemPositionListDecoder *pos_decoder = posting_decoder->GetInMemPositionListDecoder();
        in_doc_state_keeper_.MoveToSegment(pos_decoder...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `index_decoder`

```
import :byte_slice_reader;
import :index_decoder;
import :in_doc_pos_iterator;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `index_decoder_`

```
MultiPostingDecoder::~MultiPostingDecoder() {
    if (index_decoder_) {
        delete index_decoder_;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `index_defines`

```
import :segment_posting;
import :index_defines;
import :posting_writer;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:multi_posting_decoder.impl;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:multi_posting_decoder.impl;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `inmem_position_list_decoder`

```
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
import :skiplist_reader;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `inmem_posting_decoder`

```
import :posting_list_format;
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import third_party;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## L

### `LocateSegment`

```
bool MultiPostingDecoder::MoveToSegment(RowID start_row_id) {
    u32 locate_seg_cursor = LocateSegment(segment_cursor_, start_row_id);
    if (locate...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `last_doc_id`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `last_row_id`

```
bool MultiPostingDecoder::SkipInOneSegment(RowID start_row_id,
                                           RowID &prev_last_row_id,
                   ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `length`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> MultiPostingDecoder::GetBlockMaxInfo()...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `locate_seg_cursor`

```
bool MultiPostingDecoder::MoveToSegment(RowID start_row_id) {
    u32 locate_seg_cursor = LocateSegment(segment_cursor_, start_row_id);
    if (locate...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `lowest_possible_doc_id`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `lowest_possible_row_id`

```
                                           RowID &prev_last_row_id,
                                           RowID &lowest_possible_row_id,
        ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## M

### `MemSegMoveToSegment`

```
    if (posting_writer) {
        return MemSegMoveToSegment(posting_writer);
    } else {
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `MoveToSegment`

```
    segment_count_ = (u32)seg_postings_->size();
    MoveToSegment(0UL);
}
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `MultiPostingDecoder`

```

MultiPostingDecoder::~MultiPostingDecoder() {
    if (index_decoder_) {
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `max`

```

// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `multi_posting_decoder`

```

module infinity_core:multi_posting_decoder.impl;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `need_decode_doc_id_`

```
bool MultiPostingDecoder::DecodeCurrentDocIDBuffer(docid_t *doc_buffer) {
    if (need_decode_doc_id_) {
        index_decoder_->DecodeCurrentDocIDBuf...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `need_decode_doc_payload_`

```
    assert(!need_decode_doc_id_);
    if (need_decode_doc_payload_) {
        index_decoder_->DecodeCurrentDocPayloadBuffer(doc_payload_buffer);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `need_decode_tf_`

```
    assert(!need_decode_doc_id_);
    if (need_decode_tf_) {
        index_decoder_->DecodeCurrentTFBuffer(tf_buffer);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `new`

```
IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_rea...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `next_seg_base_row_id`

```
                                           ttf_t &current_ttf) {
    RowID next_seg_base_row_id = GetSegmentBaseRowId(segment_cursor_);
    if (next_s...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `not`

```
    if (next_seg_base_row_id != INVALID_ROWID && start_row_id >= next_seg_base_row_id) {
        // start docid not in current segment
        return ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `nullptr`

```
        delete index_decoder_;
        index_decoder_ = nullptr;
    }
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `numeric_limits`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> MultiPostingDecoder::GetBlockMaxInfo()...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## O

### `Open`

```
    ByteSliceList *posting_list = cur_segment_posting.GetSliceListPtr().get();
    doc_list_reader.Open(posting_list);
    doc_list_reader_.Open(posti...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## P

### `PostingWriter`

```
    base_row_id_ = cur_segment_posting.GetBeginRowID();
    const std::shared_ptr<PostingWriter> &posting_writer = cur_segment_posting.GetInMemPosting...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `pair`

```
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> MultiPostingDecoder::GetBlockMaxInfo() const { return index...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `pos_decoder`

```
    if (format_option_.HasPositionList()) {
        InMemPositionListDecoder *pos_decoder = posting_decoder->GetInMemPositionListDecoder();
        in...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `pos_list_begin`

```
    if (format_option_.HasPositionList()) {
        u32 pos_list_begin = doc_list_reader.Tell() + doc_skiplist_size + doc_list_size;
        in_doc_st...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `posting_decoder`

```

module infinity_core:multi_posting_decoder.impl;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `posting_list`

```
import :term_meta;
import :posting_list_format;
import :inmem_posting_decoder;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `posting_list_format`

```
import :term_meta;
import :posting_list_format;
import :inmem_posting_decoder;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `posting_writer`

```
import :index_defines;
import :posting_writer;
import :term_meta;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `prev_last_doc_id`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `prev_last_row_id`

```
bool MultiPostingDecoder::SkipInOneSegment(RowID start_row_id,
                                           RowID &prev_last_row_id,
                   ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## R

### `ReadVUInt32`

```

    u32 doc_skiplist_size = doc_list_reader.ReadVUInt32();
    u32 doc_list_size = doc_list_reader.ReadVUInt32();
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `RowID`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `return`

```
        if (SkipInOneSegment(start_row_id, prev_last_doc_id, lowest_possible_doc_id, last_doc_id, current_ttf)) {
            return true;
        }
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## S

### `SegmentPosting`

```

void MultiPostingDecoder::Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings) {
    seg_postings_ = seg_postings;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `SkipInOneSegment`

```
    while (true) {
        if (SkipInOneSegment(start_row_id, prev_last_doc_id, lowest_possible_doc_id, last_doc_id, current_ttf)) {
            retur...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `SkipIndexDecoder`

```
IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_rea...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `SkipListReaderByteSlice`

```
IndexDecoder *MultiPostingDecoder::CreateIndexDecoder(u32 doc_list_begin_pos) {
    return new SkipIndexDecoder<SkipListReaderByteSlice>(&doc_list_rea...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `SkipTo`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `seg_postings`

```

void MultiPostingDecoder::Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings) {
    seg_postings_ = seg_postings;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `seg_postings_`

```
void MultiPostingDecoder::Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings) {
    seg_postings_ = seg_postings;
    segment_count_ = (u...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `segment`

```
import :in_doc_state_keeper;
import :segment_posting;
import :index_defines;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `segment_count_`

```
    seg_postings_ = seg_postings;
    segment_count_ = (u32)seg_postings_->size();
    MoveToSegment(0UL);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `segment_cursor_`

```
                                           ttf_t &current_ttf) {
    RowID next_seg_base_row_id = GetSegmentBaseRowId(segment_cursor_);
    if (next_s...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `segment_posting`

```
import :in_doc_state_keeper;
import :segment_posting;
import :index_defines;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `shared_ptr`

```

void MultiPostingDecoder::Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings) {
    seg_postings_ = seg_postings;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `size`

```
    seg_postings_ = seg_postings;
    segment_count_ = (u32)seg_postings_->size();
    MoveToSegment(0UL);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `skiplist_reader`

```
import :inmem_position_list_decoder;
import :skiplist_reader;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `start`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `start_row_id`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `std`

```

void MultiPostingDecoder::Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings) {
    seg_postings_ = seg_postings;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## T

### `Tell`

```

    u32 doc_list_begin_pos = doc_list_reader.Tell() + doc_skiplist_size;
    if (index_decoder_) {
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `TermMeta`

```
    doc_list_reader_.Open(posting_list);
    const TermMeta &term_meta = cur_segment_posting.GetTermMeta();

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `term_meta`

```
import :posting_writer;
import :term_meta;
import :posting_list_format;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `tf_buffer`

```

bool MultiPostingDecoder::DecodeCurrentTFBuffer(tf_t *tf_buffer) {
    assert(!need_decode_doc_id_);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `tf_t`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `third_party`

```
import internal_types;
import third_party;

```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `true`

```
bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) {...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `ttf_t`

```

bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) ...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## U

### `u16`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> MultiPostingDecoder::GetBlockMaxInfo()...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `u32`

```
    seg_postings_ = seg_postings;
    segment_count_ = (u32)seg_postings_->size();
    MoveToSegment(0UL);
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `unlikely`

```
        }
        if (!MoveToSegment(start_row_id)) [[unlikely]] {
            prev_last_doc_id = INVALID_ROWID;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## V

### `vector`

```

void MultiPostingDecoder::Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings) {
    seg_postings_ = seg_postings;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)

### `void`

```

void MultiPostingDecoder::Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings) {
    seg_postings_ = seg_postings;
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


## W

### `while`

```
bool MultiPostingDecoder::SkipTo(RowID start_row_id, RowID &prev_last_doc_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf) {...
```

[↑ Back to docs](multi_posting_decoder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
