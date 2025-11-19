# Keywords Index: position_list_decoder_impl.cpp

**Source:** `src/storage/invertedindex/format/position_list_decoder_impl.cpp`
**Total Keywords:** 102

---


## A

### `auto`

```
    }
    auto ret = pos_skiplist_reader_->SkipTo(current_ttf + 1, decoded_pos_count_, offset, len);
    if (!ret) {
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## B

### `ByteSlice`

```

void PositionListDecoder::InitPositionSkipList(const ByteSliceList *pos_list,
                                               tf_t total_tf,
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `ByteSliceList`

```

void PositionListDecoder::InitPositionSkipList(const ByteSliceList *pos_list,
                                               tf_t total_tf,
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `bool`

```

bool PositionListDecoder::SkipTo(ttf_t current_ttf, InDocPositionState *state) {
    if (!option_.HasPositionList()) {
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `byte_slice`

```
import :position_list_decoder;
import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :in_doc_pos_state;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## C

### `const`

```

PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0),...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `const_cast`

```

    pos_list_reader_.Open(const_cast<ByteSliceList *>(pos_list));
    pos_list_reader_.Seek(pos_list_begin);
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `current_ttf`

```

bool PositionListDecoder::SkipTo(ttf_t current_ttf, InDocPositionState *state) {
    if (!option_.HasPositionList()) {
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## D

### `Decode`

```

PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0),...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `DecodeRecord`

```

u32 PositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `decoded_pos_count_`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `delete`

```
    if (pos_skiplist_reader_)
        delete pos_skiplist_reader_;
    pos_skiplist_reader_ = nullptr;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## E

### `else`

```
        state->SetRecordOffset(pos_skiplist_end);
    } else {
        pos_skiplist_reader_ = new SkipListReaderByteSlice(option_.GetPosListFormatOpti...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## F

### `false`

```
    if (pos_skiplist_reader_ == nullptr) {
        return false;
    }
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## G

### `GetByteSliceList`

```

    ByteSliceList *position_list = pos_list_reader_.GetByteSliceList();
    if (!need_reopen_ && last_decode_offset_ == record_offset_) {
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `GetOffsetInRecord`

```
    record_offset = state->GetRecordOffset();
    offset_in_record = state->GetOffsetInRecord();
    tf = state->tf_;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `GetPosListEncoder`

```
    total_tf_ = total_tf;
    pos_encoder_ = GetPosListEncoder();

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `GetPosListFormatOption`

```
    } else {
        pos_skiplist_reader_ = new SkipListReaderByteSlice(option_.GetPosListFormatOption());
        skiplist_reader_real_size_ = sizeof...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `GetPrevKey`

```
    state->SetRecordOffset(offset + pos_list_begin_);
    pre_record_ttf_ = pos_skiplist_reader_->GetPrevKey();
    state->SetOffsetInRecord(current_t...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `GetRecordOffset`

```

    record_offset = state->GetRecordOffset();
    offset_in_record = state->GetOffsetInRecord();
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## H

### `HasPositionList`

```

    if (!option_.HasPositionList()) {
        return;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## I

### `InDocPositionState`

```
                                               u32 pos_skiplist_len,
                                               InDocPositionState *state) {
    u...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `Init`

```

void PositionListDecoder::InitPositionSkipList(const ByteSliceList *pos_list,
                                               tf_t total_tf,
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `InitPositionSkipList`

```

void PositionListDecoder::InitPositionSkipList(const ByteSliceList *pos_list,
                                               tf_t total_tf,
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `IsShortPosList`

```
    u32 pos_skiplist_end = pos_skiplist_start + pos_skiplist_len;
    if (ShortListOptimizeUtil::IsShortPosList(total_tf)) {
        decoded_pos_count...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `i32`

```

    if ((i32)decoded_pos_count_ > current_ttf) {
        state->SetOffsetInRecord(current_ttf - pre_record_ttf_);
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `impl`

```
module infinity_core:position_list_decoder.impl;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `import`

```

import :position_list_decoder;
import :byte_slice;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `in_doc_pos_state`

```
import :byte_slice_reader;
import :in_doc_pos_state;
import :skiplist_reader;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `index_defines`

```
import :short_list_optimize_util;
import :index_defines;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:position_list_decoder.impl;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:position_list_decoder.impl;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## L

### `Load`

```
        skiplist_reader_real_size_ = sizeof(SkipListReaderByteSlice);
        static_cast<SkipListReaderByteSlice *>(pos_skiplist_reader_)->Load(pos_l...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `LocateRecord`

```

bool PositionListDecoder::LocateRecord(const InDocPositionState *state, u32 &tf) {
    u32 record_offset;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `last_decode_offset_`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `len`

```
                                               u32 pos_skiplist_start,
                                               u32 pos_skiplist_len,
          ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `length`

```
    u32 pos_skiplist_len = pos_list_reader_.ReadVUInt32();
    // read pos list length
    pos_list_reader_.ReadVUInt32();
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `list`

```
module infinity_core:position_list_decoder.impl;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## M

### `module`

```
module infinity_core:position_list_decoder.impl;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `need`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `need_reopen_`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `new`

```
    } else {
        pos_skiplist_reader_ = new SkipListReaderByteSlice(option_.GetPosListFormatOption());
        skiplist_reader_real_size_ = sizeof...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `nullptr`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## O

### `Open`

```

    pos_list_reader_.Open(pos_list);
    pos_list_reader_.Seek(pos_list_begin);
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `offset`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `offset_in_record`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `offset_in_record_`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `option`

```
import :skiplist_reader;
import :position_list_format_option;
import :posting_field;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `option_`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## P

### `PositionListDecoder`

```

PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0),...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `PostingFormatOption`

```

PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0),...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos`

```
module infinity_core:position_list_decoder.impl;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_buffer`

```

u32 PositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_buffer_len`

```

u32 PositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_count`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_encoder_`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_list`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_list_begin`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_list_begin_`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_list_reader_`

```

    pos_list_reader_.Open(pos_list);
    pos_list_reader_.Seek(pos_list_begin);
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_single_slice_`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_skiplist_end`

```
                                               InDocPositionState *state) {
    u32 pos_skiplist_end = pos_skiplist_start + pos_skiplist_len;
    if (...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_skiplist_len`

```
                                               u32 pos_skiplist_start,
                                               u32 pos_skiplist_len,
          ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_skiplist_reader_`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_skiplist_start`

```
                                               tf_t total_tf,
                                               u32 pos_skiplist_start,
                 ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pos_t`

```

u32 PositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `position_list`

```
module infinity_core:position_list_decoder.impl;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `position_list_decoder`

```
module infinity_core:position_list_decoder.impl;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `position_list_format_option`

```
import :skiplist_reader;
import :position_list_format_option;
import :posting_field;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `posting_field`

```
import :position_list_format_option;
import :posting_field;
import :short_list_optimize_util;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `pre_record_ttf_`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## R

### `ReadVUInt32`

```
    pos_list_reader_.Seek(pos_list_begin);
    u32 pos_skiplist_len = pos_list_reader_.ReadVUInt32();
    // read pos list length
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `read`

```
import :byte_slice;
import :byte_slice_reader;
import :in_doc_pos_state;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `record_offset`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `record_offset_`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `relocate`

```
    if (!need_reopen_ && last_decode_offset_ == record_offset_) {
        // no need to relocate
        return false;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `ret`

```
    if (!option_.HasPositionList()) {
        return;
    }
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `return`

```
    if (!option_.HasPositionList()) {
        return;
    }
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## S

### `Seek`

```
    pos_list_reader_.Open(pos_list);
    pos_list_reader_.Seek(pos_list_begin);
    u32 pos_skiplist_len = pos_list_reader_.ReadVUInt32();
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `SetOffsetInRecord`

```
    if ((i32)decoded_pos_count_ > current_ttf) {
        state->SetOffsetInRecord(current_ttf - pre_record_ttf_);
        return true;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `SetRecordOffset`

```
        decoded_pos_count_ = total_tf;
        state->SetRecordOffset(pos_skiplist_end);
    } else {
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `ShortListOptimizeUtil`

```
    u32 pos_skiplist_end = pos_skiplist_start + pos_skiplist_len;
    if (ShortListOptimizeUtil::IsShortPosList(total_tf)) {
        decoded_pos_count...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `SkipListReaderByteSlice`

```
    } else {
        pos_skiplist_reader_ = new SkipListReaderByteSlice(option_.GetPosListFormatOption());
        skiplist_reader_real_size_ = sizeof...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `SkipTo`

```

bool PositionListDecoder::SkipTo(ttf_t current_ttf, InDocPositionState *state) {
    if (!option_.HasPositionList()) {
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `short_list_optimize_util`

```
import :posting_field;
import :short_list_optimize_util;
import :index_defines;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `sizeof`

```
        pos_skiplist_reader_ = new SkipListReaderByteSlice(option_.GetPosListFormatOption());
        skiplist_reader_real_size_ = sizeof(SkipListRead...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `skiplist_reader`

```
import :in_doc_pos_state;
import :skiplist_reader;
import :position_list_format_option;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `skiplist_reader_real_size_`

```
        pos_skiplist_reader_ = new SkipListReaderByteSlice(option_.GetPosListFormatOption());
        skiplist_reader_real_size_ = sizeof(SkipListRead...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `state`

```
import :byte_slice_reader;
import :in_doc_pos_state;
import :skiplist_reader;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `static_cast`

```
        skiplist_reader_real_size_ = sizeof(SkipListReaderByteSlice);
        static_cast<SkipListReaderByteSlice *>(pos_skiplist_reader_)->Load(pos_l...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## T

### `Tell`

```

    u32 pos_skiplist_start = pos_list_reader_.Tell();
    pos_list_begin_ = pos_skiplist_start + pos_skiplist_len;
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `tf_`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `tf_t`

```
void PositionListDecoder::InitPositionSkipList(const ByteSliceList *pos_list,
                                               tf_t total_tf,
          ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `total_tf`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `total_tf_`

```
PositionListDecoder::PositionListDecoder(const PostingFormatOption &option)
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `true`

```
    : pos_skiplist_reader_(nullptr), pos_encoder_(nullptr), total_tf_(0), decoded_pos_count_(0), record_offset_(0), pre_record_ttf_(0),
      offset_i...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)

### `ttf_t`

```

bool PositionListDecoder::SkipTo(ttf_t current_ttf, InDocPositionState *state) {
    if (!option_.HasPositionList()) {
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## U

### `u32`

```
                                               tf_t total_tf,
                                               u32 pos_skiplist_start,
                 ...
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


## V

### `void`

```

void PositionListDecoder::InitPositionSkipList(const ByteSliceList *pos_list,
                                               tf_t total_tf,
```

[↑ Back to docs](position_list_decoder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
