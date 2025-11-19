# Keywords Index: inmem_position_list_decoder.cppm

**Source:** `src/storage/invertedindex/format/inmem_position_list_decoder.cppm`
**Total Keywords:** 45

---


## B

### `bool`

```

    bool SkipTo(ttf_t current_ttf, InDocPositionState *state);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## C

### `class`

```

class PostingByteSlice;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `const`

```
public:
    InMemPositionListDecoder(const PostingFormatOption &option);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `current_ttf`

```

    bool SkipTo(ttf_t current_ttf, InDocPositionState *state);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## D

### `DecodeRecord`

```

    u32 DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## E

### `export`

```
export module infinity_core:inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## I

### `InDocPositionState`

```

    bool SkipTo(ttf_t current_ttf, InDocPositionState *state);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `InMemPositionListDecoder`

```

export class InMemPositionListDecoder : public PositionListDecoder {
public:
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `Init`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `import`

```

import :position_list_decoder;
import :posting_byte_slice_reader;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `in_doc_pos_state`

```
import :posting_byte_slice_reader;
import :in_doc_pos_state;
import :skiplist_reader;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `index_defines`

```
import :position_list_format_option;
import :index_defines;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `inmem_position_list_decoder`

```
export module infinity_core:inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## L

### `LocateRecord`

```

    bool LocateRecord(const InDocPositionState *state, u32 &tf);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## M

### `module`

```
export module infinity_core:inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## O

### `option`

```
import :posting_list_format;
import :position_list_format_option;
import :index_defines;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## P

### `PositionListDecoder`

```

export class InMemPositionListDecoder : public PositionListDecoder {
public:
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `PostingByteSlice`

```

class PostingByteSlice;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `PostingByteSliceReader`

```
    PostingByteSlice *pos_list_buffer_;
    PostingByteSliceReader pos_list_reader_;
};
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `PostingFormatOption`

```
public:
    InMemPositionListDecoder(const PostingFormatOption &option);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `pos_buffer`

```

    u32 DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `pos_buffer_len`

```

    u32 DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `pos_list_buffer`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `pos_list_buffer_`

```
private:
    PostingByteSlice *pos_list_buffer_;
    PostingByteSliceReader pos_list_reader_;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `pos_list_reader_`

```
    PostingByteSlice *pos_list_buffer_;
    PostingByteSliceReader pos_list_reader_;
};
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `pos_t`

```

    u32 DecodeRecord(pos_t *pos_buffer, u32 pos_buffer_len);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `position_list_decoder`

```
export module infinity_core:inmem_position_list_decoder;

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `position_list_format_option`

```
import :posting_list_format;
import :position_list_format_option;
import :index_defines;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `posting_byte_slice_reader`

```
import :position_list_decoder;
import :posting_byte_slice_reader;
import :in_doc_pos_state;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `posting_list_format`

```
import :skiplist_reader;
import :posting_list_format;
import :position_list_format_option;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `private`

```

private:
    PostingByteSlice *pos_list_buffer_;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `public`

```

export class InMemPositionListDecoder : public PositionListDecoder {
public:
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## S

### `SkipListReader`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `SkipTo`

```

    bool SkipTo(ttf_t current_ttf, InDocPositionState *state);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `skip_list_reader`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `skiplist_reader`

```
import :in_doc_pos_state;
import :skiplist_reader;
import :posting_list_format;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `skiplist_reader_real_size`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `state`

```
import :posting_byte_slice_reader;
import :in_doc_pos_state;
import :skiplist_reader;
```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## T

### `total_tf`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)

### `ttf_t`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## U

### `u32`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


## V

### `void`

```

    void Init(ttf_t total_tf, SkipListReader *skip_list_reader, u32 skiplist_reader_real_size, PostingByteSlice *pos_list_buffer);

```

[↑ Back to docs](inmem_position_list_decoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
