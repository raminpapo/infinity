# Keywords Index: multi_posting_decoder.cppm

**Source:** `src/storage/invertedindex/multi_posting_decoder.cppm`
**Total Keywords:** 107

---


## B

### `ByteSliceReader`

```
    std::shared_ptr<std::vector<SegmentPosting>> seg_postings_;
    ByteSliceReader doc_list_reader_;
    InDocPositionIterator *in_doc_pos_iterator_ ...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `base_row_id_`

```
    bool need_decode_doc_payload_ = false;
    RowID base_row_id_ = 0;
    IndexDecoder *index_decoder_ = nullptr;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `block`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `bool`

```

    bool SkipTo(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_row_id, ttf_t &current_ttf);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `byte_slice_reader`

```

import :byte_slice_reader;
import :index_decoder;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## C

### `CreateDocIndexDecoder`

```

    IndexDecoder *CreateDocIndexDecoder(u32 doc_list_begin_pos);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `CreateIndexDecoder`

```

    IndexDecoder *CreateIndexDecoder(u32 doc_list_begin_pos);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `ceil`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `class`

```
namespace infinity {
export class MultiPostingDecoder {
public:
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `const`

```
public:
    MultiPostingDecoder(const PostingFormatOption &format_option, InDocPositionState *state)
        : format_option_(format_option), in_doc_s...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `cur_seg_base_row_id`

```
    inline u32 LocateSegment(u32 start_seg_cursor, RowID start_row_id) {
        RowID cur_seg_base_row_id = GetSegmentBaseRowId(start_seg_cursor);
  ...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `cur_seg_cursor`

```

        u32 cur_seg_cursor = start_seg_cursor;
        RowID next_seg_base_row_id = GetSegmentBaseRowId(cur_seg_cursor + 1);
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `cur_segment_posting`

```

    bool DiskSegMoveToSegment(SegmentPosting &cur_segment_posting);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `current_ttf`

```

    inline void MoveToCurrentDocPosition(ttf_t current_ttf) { in_doc_state_keeper_.MoveToDoc(current_ttf); }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## D

### `DecodeCurrentDocIDBuffer`

```

    bool DecodeCurrentDocIDBuffer(docid_t *doc_buffer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `DecodeCurrentDocPayloadBuffer`

```

    void DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `DecodeCurrentTFBuffer`

```

    bool DecodeCurrentTFBuffer(tf_t *tf_buffer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `DiskSegMoveToSegment`

```

    bool DiskSegMoveToSegment(SegmentPosting &cur_segment_posting);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `doc`

```
import :index_decoder;
import :in_doc_pos_iterator;
import :in_doc_pos_state;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `doc_buffer`

```

    bool DecodeCurrentDocIDBuffer(docid_t *doc_buffer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `doc_list_begin_pos`

```

    IndexDecoder *CreateIndexDecoder(u32 doc_list_begin_pos);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `doc_list_reader_`

```
    std::shared_ptr<std::vector<SegmentPosting>> seg_postings_;
    ByteSliceReader doc_list_reader_;
    InDocPositionIterator *in_doc_pos_iterator_ ...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `doc_payload_buffer`

```

    void DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `doc_reader_`

```
private:
    ByteSliceReader doc_reader_;
    ByteSliceReader pos_reader_;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `docid_t`

```

    bool DecodeCurrentDocIDBuffer(docid_t *doc_buffer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `docpayload_t`

```

    void DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## E

### `export`

```
export module infinity_core:multi_posting_decoder;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## F

### `false`

```
    PostingFormatOption format_option_;
    bool need_decode_doc_id_ = false;
    bool need_decode_tf_ = false;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `format_option`

```
public:
    MultiPostingDecoder(const PostingFormatOption &format_option, InDocPositionState *state)
        : format_option_(format_option), in_doc_s...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `format_option_`

```
    MultiPostingDecoder(const PostingFormatOption &format_option, InDocPositionState *state)
        : format_option_(format_option), in_doc_state_kee...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## G

### `GetBeginRowID`

```
        }
        return (*seg_postings_)[seg_cursor].GetBeginRowID();
    }
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `GetBlockMaxInfo`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `GetInDocPositionIterator`

```

    InDocPositionIterator *GetInDocPositionIterator() { return in_doc_pos_iterator_; }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `GetSegmentBaseRowId`

```

    inline RowID GetSegmentBaseRowId(u32 seg_cursor) {
        if (seg_cursor >= segment_count_) {
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## I

### `INVALID_ROWID`

```
        if (seg_cursor >= segment_count_) {
            return INVALID_ROWID;
        }
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `InDocPositionIterator`

```

    InDocPositionIterator *GetInDocPositionIterator() { return in_doc_pos_iterator_; }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `InDocPositionState`

```
public:
    MultiPostingDecoder(const PostingFormatOption &format_option, InDocPositionState *state)
        : format_option_(format_option), in_doc_s...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `InDocStateKeeper`

```
    InDocPositionIterator *in_doc_pos_iterator_ = nullptr;
    InDocStateKeeper in_doc_state_keeper_;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `IndexDecoder`

```

    IndexDecoder *CreateIndexDecoder(u32 doc_list_begin_pos);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `Init`

```

    void Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `InnerGetSeekedDocCount`

```

    u32 InnerGetSeekedDocCount() const { return index_decoder_->InnerGetSeekedDocCount(); }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `import`

```

import :byte_slice_reader;
import :index_decoder;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `in_doc_pos_iterator`

```
import :index_decoder;
import :in_doc_pos_iterator;
import :in_doc_pos_state;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `in_doc_pos_iterator_`

```

    InDocPositionIterator *GetInDocPositionIterator() { return in_doc_pos_iterator_; }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `in_doc_pos_state`

```
import :in_doc_pos_iterator;
import :in_doc_pos_state;
import :in_doc_state_keeper;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `in_doc_state_keeper`

```
import :in_doc_pos_state;
import :in_doc_state_keeper;
import :segment_posting;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `in_doc_state_keeper_`

```
    MultiPostingDecoder(const PostingFormatOption &format_option, InDocPositionState *state)
        : format_option_(format_option), in_doc_state_kee...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `index_decoder`

```
import :byte_slice_reader;
import :index_decoder;
import :in_doc_pos_iterator;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `index_decoder_`

```

    u32 InnerGetSeekedDocCount() const { return index_decoder_->InnerGetSeekedDocCount(); }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `index_defines`

```
import :segment_posting;
import :index_defines;
import :posting_list_format;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:multi_posting_decoder;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:multi_posting_decoder;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `inline`

```

    inline void MoveToCurrentDocPosition(ttf_t current_ttf) { in_doc_state_keeper_.MoveToDoc(current_ttf); }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## L

### `LocateSegment`

```

    inline u32 LocateSegment(u32 start_seg_cursor, RowID start_row_id) {
        RowID cur_seg_base_row_id = GetSegmentBaseRowId(start_seg_cursor);
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `last_doc_id`

```
private:
    bool SkipInOneSegment(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf)...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `last_row_id`

```

    bool SkipTo(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_row_id, ttf_t &current_ttf);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `length`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `lowest_possible_doc_id`

```

    bool SkipTo(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_row_id, ttf_t &current_ttf);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## M

### `MemSegMoveToSegment`

```

    bool MemSegMoveToSegment(const std::shared_ptr<PostingWriter> &posting_writer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `MoveToCurrentDocPosition`

```

    inline void MoveToCurrentDocPosition(ttf_t current_ttf) { in_doc_state_keeper_.MoveToDoc(current_ttf); }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `MoveToDoc`

```

    inline void MoveToCurrentDocPosition(ttf_t current_ttf) { in_doc_state_keeper_.MoveToDoc(current_ttf); }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `MoveToSegment`

```

    bool MoveToSegment(RowID start_row_id);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `MultiPostingDecoder`

```
namespace infinity {
export class MultiPostingDecoder {
public:
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `max`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `module`

```
export module infinity_core:multi_posting_decoder;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `multi_posting_decoder`

```
export module infinity_core:multi_posting_decoder;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class MultiPostingDecoder {
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `need_decode_doc_id_`

```
    PostingFormatOption format_option_;
    bool need_decode_doc_id_ = false;
    bool need_decode_tf_ = false;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `need_decode_doc_payload_`

```
    bool need_decode_tf_ = false;
    bool need_decode_doc_payload_ = false;
    RowID base_row_id_ = 0;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `need_decode_tf_`

```
    bool need_decode_doc_id_ = false;
    bool need_decode_tf_ = false;
    bool need_decode_doc_payload_ = false;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `next_seg_base_row_id`

```
        u32 cur_seg_cursor = start_seg_cursor;
        RowID next_seg_base_row_id = GetSegmentBaseRowId(cur_seg_cursor + 1);
        while (next_seg_b...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `nullptr`

```
    RowID base_row_id_ = 0;
    IndexDecoder *index_decoder_ = nullptr;
    u32 segment_cursor_ = 0;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `numeric_limits`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## P

### `PostingFormatOption`

```
public:
    MultiPostingDecoder(const PostingFormatOption &format_option, InDocPositionState *state)
        : format_option_(format_option), in_doc_s...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `PostingWriter`

```

    bool MemSegMoveToSegment(const std::shared_ptr<PostingWriter> &posting_writer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `pair`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `pos_reader_`

```
    ByteSliceReader doc_reader_;
    ByteSliceReader pos_reader_;
};
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `posting_list_format`

```
import :index_defines;
import :posting_list_format;
import :posting_writer;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `posting_writer`

```
import :posting_list_format;
import :posting_writer;

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `prev_last_row_id`

```

    bool SkipTo(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_row_id, ttf_t &current_ttf);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `private`

```

private:
    bool SkipInOneSegment(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `public`

```
export class MultiPostingDecoder {
public:
    MultiPostingDecoder(const PostingFormatOption &format_option, InDocPositionState *state)
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## R

### `RowID`

```

    bool SkipTo(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_row_id, ttf_t &current_ttf);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `return`

```

    InDocPositionIterator *GetInDocPositionIterator() { return in_doc_pos_iterator_; }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## S

### `SegmentPosting`

```

    void Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `SkipInOneSegment`

```
private:
    bool SkipInOneSegment(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_doc_id, ttf_t &current_ttf)...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `SkipTo`

```

    bool SkipTo(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_row_id, ttf_t &current_ttf);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `seg_cursor`

```

    inline RowID GetSegmentBaseRowId(u32 seg_cursor) {
        if (seg_cursor >= segment_count_) {
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `seg_postings`

```

    void Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `seg_postings_`

```
        }
        return (*seg_postings_)[seg_cursor].GetBeginRowID();
    }
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `segment_count_`

```
    inline RowID GetSegmentBaseRowId(u32 seg_cursor) {
        if (seg_cursor >= segment_count_) {
            return INVALID_ROWID;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `segment_cursor_`

```
    IndexDecoder *index_decoder_ = nullptr;
    u32 segment_cursor_ = 0;
    u32 segment_count_ = 0;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `segment_posting`

```
import :in_doc_state_keeper;
import :segment_posting;
import :index_defines;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `shared_ptr`

```

    void Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `start_row_id`

```

    bool SkipTo(RowID start_row_id, RowID &prev_last_row_id, RowID &lowest_possible_doc_id, RowID &last_row_id, ttf_t &current_ttf);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `start_seg_cursor`

```

    inline u32 LocateSegment(u32 start_seg_cursor, RowID start_row_id) {
        RowID cur_seg_base_row_id = GetSegmentBaseRowId(start_seg_cursor);
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `state`

```
import :in_doc_pos_iterator;
import :in_doc_pos_state;
import :in_doc_state_keeper;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `std`

```

    void Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## T

### `tf_buffer`

```

    bool DecodeCurrentTFBuffer(tf_t *tf_buffer);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `tf_t`

```

    inline void MoveToCurrentDocPosition(ttf_t current_ttf) { in_doc_state_keeper_.MoveToDoc(current_ttf); }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `ttf_t`

```

    inline void MoveToCurrentDocPosition(ttf_t current_ttf) { in_doc_state_keeper_.MoveToDoc(current_ttf); }

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## U

### `u16`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const;
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `u32`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## V

### `vector`

```

    void Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)

### `void`

```

    void Init(std::shared_ptr<std::vector<SegmentPosting>> &seg_postings);

```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


## W

### `while`

```
        RowID next_seg_base_row_id = GetSegmentBaseRowId(cur_seg_cursor + 1);
        while (next_seg_base_row_id != INVALID_ROWID && start_row_id >= ...
```

[↑ Back to docs](multi_posting_decoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
