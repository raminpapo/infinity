# Keywords Index: inmem_position_list_decoder_impl.cpp

**Source:** `src/storage/invertedindex/format/inmem_position_list_decoder_impl.cpp`
**Total Keywords:** 90

---


## A

### `assert`

```

#include <cassert>

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `auto`

```
    u32 offset, len;
    auto ret = pos_skiplist_reader_->SkipTo(current_ttf + 1, decoded_pos_count_, offset, len);
    if (ret) {
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## B

### `bool`

```

bool InMemPositionListDecoder::SkipTo(ttf_t current_ttf, InDocPositionState *state) {
    if (total_tf_ <= current_ttf) {
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## C

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `const`

```

InMemPositionListDecoder::InMemPositionListDecoder(const PostingFormatOption &option) : PositionListDecoder(option), pos_list_buffer_(nullptr) {}

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `current_ttf`

```

bool InMemPositionListDecoder::SkipTo(ttf_t current_ttf, InDocPositionState *state) {
    if (total_tf_ <= current_ttf) {
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## D

### `Decode`

```

InMemPositionListDecoder::InMemPositionListDecoder(const PostingFormatOption &option) : PositionListDecoder(option), pos_list_buffer_(nullptr) {}

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `DecodeRecord`

```

u32 InMemPositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `decoded_pos_count_`

```
    pos_list_reader_.Open(pos_list_buffer);
    decoded_pos_count_ = 0;
}
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `delete`

```
InMemPositionListDecoder::~InMemPositionListDecoder() {
    delete pos_list_buffer_;
    pos_list_buffer_ = nullptr;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## E

### `else`

```
        pre_record_ttf_ = pos_skiplist_reader_->GetPrevKey();
    } else {
        offset = pos_skiplist_reader_->GetLastValueInBuffer();
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## F

### `false`

```
    if (total_tf_ <= current_ttf) {
        return false;
    }
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## G

### `GetCurrentKey`

```
        offset = pos_skiplist_reader_->GetLastValueInBuffer();
        pre_record_ttf_ = pos_skiplist_reader_->GetCurrentKey();
        decoded_pos_co...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `GetLastValueInBuffer`

```
    } else {
        offset = pos_skiplist_reader_->GetLastValueInBuffer();
        pre_record_ttf_ = pos_skiplist_reader_->GetCurrentKey();
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `GetOffsetInRecord`

```
    record_offset_ = state->GetRecordOffset();
    offset_in_record_ = state->GetOffsetInRecord();
    tf = state->tf_;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `GetPrevKey`

```
    if (ret) {
        pre_record_ttf_ = pos_skiplist_reader_->GetPrevKey();
    } else {
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `GetRecordOffset`

```
bool InMemPositionListDecoder::LocateRecord(const InDocPositionState *state, u32 &tf) {
    record_offset_ = state->GetRecordOffset();
    offset_in_r...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## I

### `InDocPositionState`

```

bool InMemPositionListDecoder::SkipTo(ttf_t current_ttf, InDocPositionState *state) {
    if (total_tf_ <= current_ttf) {
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `InMemPositionListDecoder`

```

InMemPositionListDecoder::InMemPositionListDecoder(const PostingFormatOption &option) : PositionListDecoder(option), pos_list_buffer_(nullptr) {}

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `Init`

```

void InMemPositionListDecoder::Init(ttf_t total_tf,
                                    SkipListReader *skip_list_reader,
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `i32`

```

    if ((i32)decoded_pos_count_ > current_ttf) {
        // skipTo only used with mState in in_doc_state_keeper
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `impl`

```

module infinity_core:inmem_position_list_decoder.impl;

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `import`

```

import :inmem_position_list_decoder;
import :position_list_decoder;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `in_doc_pos_state`

```
import :posting_byte_slice_reader;
import :in_doc_pos_state;
import :short_list_optimize_util;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `in_doc_state_keeper`

```
    if ((i32)decoded_pos_count_ > current_ttf) {
        // skipTo only used with mState in in_doc_state_keeper
        // in same record, mState no n...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `index_defines`

```
import :skiplist_reader;
import :index_defines;

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:inmem_position_list_decoder.impl;

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:inmem_position_list_decoder.impl;

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `inmem_position_list_decoder`

```

module infinity_core:inmem_position_list_decoder.impl;

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## L

### `LocateRecord`

```

bool InMemPositionListDecoder::LocateRecord(const InDocPositionState *state, u32 &tf) {
    record_offset_ = state->GetRecordOffset();
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `last_decode_offset_`

```

    if (!need_reopen_ && last_decode_offset_ == record_offset_) {
        // no need to relocate
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `len`

```

    u32 offset, len;
    auto ret = pos_skiplist_reader_->SkipTo(current_ttf + 1, decoded_pos_count_, offset, len);
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## M

### `MAX_POS_PER_RECORD`

```
    if (!pos_skiplist_reader_) {
        assert(total_tf_ <= MAX_POS_PER_RECORD);
        state->SetRecordOffset(0);
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `need`

```
        // skipTo only used with mState in in_doc_state_keeper
        // in same record, mState no need reset RecordOffset
        state->SetOffsetIn...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `need_reopen_`

```

    if (!need_reopen_ && last_decode_offset_ == record_offset_) {
        // no need to relocate
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `nullptr`

```

InMemPositionListDecoder::InMemPositionListDecoder(const PostingFormatOption &option) : PositionListDecoder(option), pos_list_buffer_(nullptr) {}

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## O

### `Open`

```
    pos_list_buffer_ = pos_list_buffer;
    pos_list_reader_.Open(pos_list_buffer);
    decoded_pos_count_ = 0;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `offset`

```

    u32 offset, len;
    auto ret = pos_skiplist_reader_->SkipTo(current_ttf + 1, decoded_pos_count_, offset, len);
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `offset_in_record_`

```
    record_offset_ = state->GetRecordOffset();
    offset_in_record_ = state->GetOffsetInRecord();
    tf = state->tf_;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `only`

```
    if ((i32)decoded_pos_count_ > current_ttf) {
        // skipTo only used with mState in in_doc_state_keeper
        // in same record, mState no n...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `option`

```
import :posting_list_format;
import :position_list_format_option;
import :skiplist_reader;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## P

### `PositionListDecoder`

```

InMemPositionListDecoder::InMemPositionListDecoder(const PostingFormatOption &option) : PositionListDecoder(option), pos_list_buffer_(nullptr) {}

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `PostingByteSlice`

```
                                    u32 skiplist_reader_real_size,
                                    PostingByteSlice *pos_list_buffer) {
    total_...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `PostingFormatOption`

```

InMemPositionListDecoder::InMemPositionListDecoder(const PostingFormatOption &option) : PositionListDecoder(option), pos_list_buffer_(nullptr) {}

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pos_buffer`

```

u32 InMemPositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pos_buffer_len`

```

u32 InMemPositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pos_count`

```
    pos_list_reader_.Open(pos_list_buffer);
    decoded_pos_count_ = 0;
}
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pos_list_buffer`

```

InMemPositionListDecoder::InMemPositionListDecoder(const PostingFormatOption &option) : PositionListDecoder(option), pos_list_buffer_(nullptr) {}

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pos_list_buffer_`

```

InMemPositionListDecoder::InMemPositionListDecoder(const PostingFormatOption &option) : PositionListDecoder(option), pos_list_buffer_(nullptr) {}

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pos_list_reader_`

```
    pos_list_buffer_ = pos_list_buffer;
    pos_list_reader_.Open(pos_list_buffer);
    decoded_pos_count_ = 0;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pos_skiplist_reader_`

```
    total_tf_ = total_tf;
    pos_skiplist_reader_ = skip_list_reader;
    skiplist_reader_real_size_ = skiplist_reader_real_size;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pos_t`

```

u32 InMemPositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `position_list_decoder`

```

module infinity_core:inmem_position_list_decoder.impl;

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `position_list_format_option`

```
import :posting_list_format;
import :position_list_format_option;
import :skiplist_reader;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :position_list_decoder;
import :posting_byte_slice_reader;
import :in_doc_pos_state;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `posting_list_format`

```
import :short_list_optimize_util;
import :posting_list_format;
import :position_list_format_option;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `pre_record_ttf_`

```
        // in same record, mState no need reset RecordOffset
        state->SetOffsetInRecord(current_ttf - pre_record_ttf_);
        return true;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## R

### `RecordOffset`

```
        assert(total_tf_ <= MAX_POS_PER_RECORD);
        state->SetRecordOffset(0);
        state->SetOffsetInRecord(current_ttf);
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `record`

```
        // skipTo only used with mState in in_doc_state_keeper
        // in same record, mState no need reset RecordOffset
        state->SetOffsetIn...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `record_offset_`

```
bool InMemPositionListDecoder::LocateRecord(const InDocPositionState *state, u32 &tf) {
    record_offset_ = state->GetRecordOffset();
    offset_in_r...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `relocate`

```
    if (!need_reopen_ && last_decode_offset_ == record_offset_) {
        // no need to relocate
        return false;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `reset`

```
        // skipTo only used with mState in in_doc_state_keeper
        // in same record, mState no need reset RecordOffset
        state->SetOffsetIn...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `ret`

```
    if (total_tf_ <= current_ttf) {
        return false;
    }
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `return`

```
    if (total_tf_ <= current_ttf) {
        return false;
    }
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## S

### `Seek`

```
    }
    pos_list_reader_.Seek(record_offset_);
    need_reopen_ = false;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `SetOffsetInRecord`

```
        state->SetRecordOffset(0);
        state->SetOffsetInRecord(current_ttf);
        return true;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `SetRecordOffset`

```
        assert(total_tf_ <= MAX_POS_PER_RECORD);
        state->SetRecordOffset(0);
        state->SetOffsetInRecord(current_ttf);
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `SkipListReader`

```
void InMemPositionListDecoder::Init(ttf_t total_tf,
                                    SkipListReader *skip_list_reader,
                            ...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `SkipTo`

```

bool InMemPositionListDecoder::SkipTo(ttf_t current_ttf, InDocPositionState *state) {
    if (total_tf_ <= current_ttf) {
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `same`

```
        // skipTo only used with mState in in_doc_state_keeper
        // in same record, mState no need reset RecordOffset
        state->SetOffsetIn...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `short_list_optimize_util`

```
import :in_doc_pos_state;
import :short_list_optimize_util;
import :posting_list_format;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `size_t`

```

    size_t pos_count = 0;
    pos_list_reader_.Decode(pos_buffer, pos_buffer_len, pos_count);
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `skip_list_reader`

```
void InMemPositionListDecoder::Init(ttf_t total_tf,
                                    SkipListReader *skip_list_reader,
                            ...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `skiplist_reader`

```
import :position_list_format_option;
import :skiplist_reader;
import :index_defines;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `skiplist_reader_real_size`

```
                                    SkipListReader *skip_list_reader,
                                    u32 skiplist_reader_real_size,
             ...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `skiplist_reader_real_size_`

```
    pos_skiplist_reader_ = skip_list_reader;
    skiplist_reader_real_size_ = skiplist_reader_real_size;
    pos_list_buffer_ = pos_list_buffer;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `state`

```
import :posting_byte_slice_reader;
import :in_doc_pos_state;
import :short_list_optimize_util;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## T

### `Tell`

```
u32 InMemPositionListDecoder::DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len) {
    last_decode_offset_ = pos_list_reader_.Tell();

```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `tf_`

```

void InMemPositionListDecoder::Init(ttf_t total_tf,
                                    SkipListReader *skip_list_reader,
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `total_tf`

```

void InMemPositionListDecoder::Init(ttf_t total_tf,
                                    SkipListReader *skip_list_reader,
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `total_tf_`

```
                                    PostingByteSlice *pos_list_buffer) {
    total_tf_ = total_tf;
    pos_skiplist_reader_ = skip_list_reader;
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `true`

```
        state->SetOffsetInRecord(current_ttf);
        return true;
    }
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `ttf_t`

```

void InMemPositionListDecoder::Init(ttf_t total_tf,
                                    SkipListReader *skip_list_reader,
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## U

### `u32`

```
                                    SkipListReader *skip_list_reader,
                                    u32 skiplist_reader_real_size,
             ...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)

### `used`

```
    if ((i32)decoded_pos_count_ > current_ttf) {
        // skipTo only used with mState in in_doc_state_keeper
        // in same record, mState no n...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## V

### `void`

```

void InMemPositionListDecoder::Init(ttf_t total_tf,
                                    SkipListReader *skip_list_reader,
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


## W

### `with`

```
    if ((i32)decoded_pos_count_ > current_ttf) {
        // skipTo only used with mState in in_doc_state_keeper
        // in same record, mState no n...
```

[↑ Back to docs](inmem_position_list_decoder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
