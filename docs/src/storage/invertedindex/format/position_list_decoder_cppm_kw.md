# Keywords Index: position_list_decoder.cppm

**Source:** `src/storage/invertedindex/format/position_list_decoder.cppm`
**Total Keywords:** 71

---


## B

### `ByteSlice`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `ByteSliceList`

```

    void Init(const ByteSliceList *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `ByteSliceReader`

```
private:
    ByteSliceReader pos_list_reader_;
    friend class PositionListDecoderTest;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `bool`

```

    virtual bool SkipTo(ttf_t current_ttf, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `byte_slice`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :skiplist_reader;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## C

### `class`

```

class InDocPositionState;
export class PositionListDecoder {
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `const`

```
public:
    PositionListDecoder(const PostingFormatOption &option);
    virtual ~PositionListDecoder();
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `current_ttf`

```

    virtual bool SkipTo(ttf_t current_ttf, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## D

### `DecodeRecord`

```

    virtual u32 DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `decoded_pos_count_`

```

    u32 decoded_pos_count_;
    u32 record_offset_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## E

### `export`

```
export module infinity_core:position_list_decoder;

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## F

### `friend`

```
    ByteSliceReader pos_list_reader_;
    friend class PositionListDecoderTest;
};
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## G

### `GetOffsetInRecord`

```

    i32 GetOffsetInRecord() const { return offset_in_record_; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `GetRecordOffset`

```

    u32 GetRecordOffset() const { return record_offset_; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## I

### `InDocPositionState`

```

class InDocPositionState;
export class PositionListDecoder {
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `Init`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `InitPositionSkipList`

```
private:
    void InitPositionSkipList(const ByteSliceList *pos_list, tf_t total_tf, u32 pos_skiplist_start, u32 pos_skiplist_len, InDocPositionState ...
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `Int32Encoder`

```
    u32 skiplist_reader_real_size_ = 0;
    const Int32Encoder *pos_encoder_;
    u32 total_tf_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `i32`

```

    i32 GetOffsetInRecord() const { return offset_in_record_; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `import`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `index_defines`

```
import :posting_field;
import :index_defines;

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:position_list_decoder;

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:position_list_decoder;

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## L

### `LocateRecord`

```

    virtual bool LocateRecord(const InDocPositionState *state, u32 &tf);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `last_decode_offset_`

```
    u32 pos_list_begin_;
    u32 last_decode_offset_;
    PostingFormatOption option_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## M

### `module`

```
export module infinity_core:position_list_decoder;

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `need_reopen`

```

    void SetNeedReopen(bool need_reopen) { need_reopen_ = need_reopen; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `need_reopen_`

```

    void SetNeedReopen(bool need_reopen) { need_reopen_ = need_reopen; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## O

### `offset_in_record_`

```

    i32 GetOffsetInRecord() const { return offset_in_record_; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `option`

```
import :posting_list_format;
import :position_list_format_option;
import :posting_field;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `option_`

```
    u32 last_decode_offset_;
    PostingFormatOption option_;
    bool need_reopen_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## P

### `PositionListDecoder`

```
class InDocPositionState;
export class PositionListDecoder {
public:
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `PositionListDecoderTest`

```
    ByteSliceReader pos_list_reader_;
    friend class PositionListDecoderTest;
};
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `PostingFormatOption`

```
public:
    PositionListDecoder(const PostingFormatOption &option);
    virtual ~PositionListDecoder();
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_buffer`

```

    virtual u32 DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_buffer_len`

```

    virtual u32 DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_encoder_`

```
    u32 skiplist_reader_real_size_ = 0;
    const Int32Encoder *pos_encoder_;
    u32 total_tf_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_list`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_list_begin`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_list_begin_`

```

    u32 pos_list_begin_;
    u32 last_decode_offset_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_list_reader_`

```
private:
    ByteSliceReader pos_list_reader_;
    friend class PositionListDecoderTest;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_single_slice_`

```

    ByteSlice *pos_single_slice_;

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_skiplist_len`

```
private:
    void InitPositionSkipList(const ByteSliceList *pos_list, tf_t total_tf, u32 pos_skiplist_start, u32 pos_skiplist_len, InDocPositionState ...
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_skiplist_reader_`

```
protected:
    SkipListReader *pos_skiplist_reader_;
    u32 skiplist_reader_real_size_ = 0;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_skiplist_start`

```
private:
    void InitPositionSkipList(const ByteSliceList *pos_list, tf_t total_tf, u32 pos_skiplist_start, u32 pos_skiplist_len, InDocPositionState ...
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pos_t`

```

    virtual u32 DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `position_list_decoder`

```
export module infinity_core:position_list_decoder;

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `position_list_format_option`

```
import :posting_list_format;
import :position_list_format_option;
import :posting_field;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `posting_field`

```
import :position_list_format_option;
import :posting_field;
import :index_defines;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `posting_list_format`

```
import :skiplist_reader;
import :posting_list_format;
import :position_list_format_option;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `pre_record_ttf_`

```
    u32 record_offset_;
    u32 pre_record_ttf_;
    i32 offset_in_record_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `private`

```

private:
    void InitPositionSkipList(const ByteSliceList *pos_list, tf_t total_tf, u32 pos_skiplist_start, u32 pos_skiplist_len, InDocPositionState...
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `protected`

```

protected:
    SkipListReader *pos_skiplist_reader_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `public`

```
export class PositionListDecoder {
public:
    PositionListDecoder(const PostingFormatOption &option);
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## R

### `record_offset_`

```

    u32 GetRecordOffset() const { return record_offset_; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `return`

```

    u32 GetRecordOffset() const { return record_offset_; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## S

### `SetNeedReopen`

```

    void SetNeedReopen(bool need_reopen) { need_reopen_ = need_reopen; }

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `SkipListReader`

```
protected:
    SkipListReader *pos_skiplist_reader_;
    u32 skiplist_reader_real_size_ = 0;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `SkipTo`

```

    virtual bool SkipTo(ttf_t current_ttf, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `skiplist_reader`

```
import :byte_slice_reader;
import :skiplist_reader;
import :posting_list_format;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `skiplist_reader_real_size_`

```
    SkipListReader *pos_skiplist_reader_;
    u32 skiplist_reader_real_size_ = 0;
    const Int32Encoder *pos_encoder_;
```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `state`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## T

### `tf_t`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `total_tf`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `total_tf_`

```
    const Int32Encoder *pos_encoder_;
    u32 total_tf_;

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `ttf_t`

```

    virtual bool SkipTo(ttf_t current_ttf, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## U

### `u32`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


## V

### `virtual`

```
    PositionListDecoder(const PostingFormatOption &option);
    virtual ~PositionListDecoder();

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)

### `void`

```

    void Init(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, InDocPositionState *state);

```

[↑ Back to docs](position_list_decoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
