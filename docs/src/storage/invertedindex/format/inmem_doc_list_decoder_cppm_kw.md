# Keywords Index: inmem_doc_list_decoder.cppm

**Source:** `src/storage/invertedindex/format/inmem_doc_list_decoder.cppm`
**Total Keywords:** 80

---


## B

### `block`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `bool`

```

    bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## C

### `ceil`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const ov...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `class`

```

export class InMemDocListDecoder : public IndexDecoder {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `const`

```
    };
    InMemDocListDecoder(const DocListFormatOption &doc_list_format_option);
    ~InMemDocListDecoder() override;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `current_ttf`

```
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : ...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `current_ttf_`

```
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : doc_buffer_(doc_buffer), fi...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## D

### `DecodeCurrentDocIDBuffer`

```

    bool DecodeCurrentDocIDBuffer(docid_t *doc_buffer) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `DecodeCurrentDocPayloadBuffer`

```

    void DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `DecodeCurrentTFBuffer`

```

    bool DecodeCurrentTFBuffer(tf_t *tf_buffer) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `DecodeSkipList`

```

    bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `DecodeSkipListWithoutSkipList`

```
private:
    bool DecodeSkipListWithoutSkipList(docid_t last_doc_id_in_prev_record, u32 offset, docid_t start_doc_id, docid_t &last_doc_id);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `DocBufferInfo`

```
public:
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `DocListFormatOption`

```
    };
    InMemDocListDecoder(const DocListFormatOption &doc_list_format_option);
    ~InMemDocListDecoder() override;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `decode_count_`

```
    docid_t *doc_buffer_to_copy_ = nullptr;
    size_t decode_count_ = 0;
};
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `df_`

```

    void Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `df_t`

```

    void Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc`

```
export module infinity_core:inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc_buffer`

```
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : ...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc_buffer_`

```
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : doc_buffer_(doc_buffer), fi...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc_buffer_to_copy_`

```
    bool finish_copy_prepared_doc_buffer_ = false;
    docid_t *doc_buffer_to_copy_ = nullptr;
    size_t decode_count_ = 0;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc_list_buffer`

```

    void Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc_list_buffer_`

```
    SkipListReaderPostingByteSlice *skiplist_reader_ = nullptr;
    PostingByteSlice *doc_list_buffer_ = nullptr;
    PostingByteSliceReader doc_list_...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc_list_format_option`

```
import :index_defines;
import :doc_list_format_option;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc_list_reader_`

```
    PostingByteSlice *doc_list_buffer_ = nullptr;
    PostingByteSliceReader doc_list_reader_;
    df_t df_ = 0;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `doc_payload_buffer`

```

    void DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `docid_t`

```
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : ...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `docpayload_t`

```

    void DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## E

### `export`

```
export module infinity_core:inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## F

### `false`

```
    df_t df_ = 0;
    bool finish_decoded_ = false;
    bool finish_copy_prepared_doc_buffer_ = false;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `finish_copy_prepared_doc_buffer_`

```
    bool finish_decoded_ = false;
    bool finish_copy_prepared_doc_buffer_ = false;
    docid_t *doc_buffer_to_copy_ = nullptr;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `finish_decoded_`

```
    df_t df_ = 0;
    bool finish_decoded_ = false;
    bool finish_copy_prepared_doc_buffer_ = false;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `first_doc_id`

```
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : ...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `first_doc_id_`

```
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : doc_buffer_(doc_buffer), fi...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## G

### `GetBlockMaxInfo`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `GetSeekedDocCount`

```

    u32 GetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## I

### `InMemDocListDecoder`

```

export class InMemDocListDecoder : public IndexDecoder {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `IndexDecoder`

```

export class InMemDocListDecoder : public IndexDecoder {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `Init`

```

    void Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `import`

```

import :posting_byte_slice;
import :posting_byte_slice_reader;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `index_decoder`

```
import :posting_byte_slice_reader;
import :index_decoder;
import :skiplist_reader;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `index_defines`

```
import :skiplist_reader;
import :index_defines;
import :doc_list_format_option;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `inmem_doc_list_decoder`

```
export module infinity_core:inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## L

### `last_doc_id`

```
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : ...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `last_doc_id_`

```
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : doc_buffer_(doc_buffer), fi...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `last_doc_id_in_prev_record`

```
private:
    bool DecodeSkipListWithoutSkipList(docid_t last_doc_id_in_prev_record, u32 offset, docid_t start_doc_id, docid_t &last_doc_id);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `length`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const ov...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## M

### `MAX_DOC_PER_RECORD_BIT_NUM`

```

    u32 GetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `max`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `module`

```
export module infinity_core:inmem_doc_list_decoder;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `nullptr`

```
    // u32 skiped_item_count_ = 0;
    SkipListReaderPostingByteSlice *skiplist_reader_ = nullptr;
    PostingByteSlice *doc_list_buffer_ = nullptr;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `numeric_limits`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const ov...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## O

### `offset`

```
private:
    bool DecodeSkipListWithoutSkipList(docid_t last_doc_id_in_prev_record, u32 offset, docid_t start_doc_id, docid_t &last_doc_id);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `override`

```
    InMemDocListDecoder(const DocListFormatOption &doc_list_format_option);
    ~InMemDocListDecoder() override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## P

### `PostingByteSlice`

```

    void Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `PostingByteSliceReader`

```
    PostingByteSlice *doc_list_buffer_ = nullptr;
    PostingByteSliceReader doc_list_reader_;
    df_t df_ = 0;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `pair`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `posting_byte_slice`

```

import :posting_byte_slice;
import :posting_byte_slice_reader;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `posting_byte_slice_reader`

```
import :posting_byte_slice;
import :posting_byte_slice_reader;
import :index_decoder;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `prev_last_doc_id`

```

    bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `private`

```

private:
    bool DecodeSkipListWithoutSkipList(docid_t last_doc_id_in_prev_record, u32 offset, docid_t start_doc_id, docid_t &last_doc_id);
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `public`

```

export class InMemDocListDecoder : public IndexDecoder {
public:
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## R

### `return`

```

    u32 GetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## S

### `SkipListReaderPostingByteSlice`

```

    void Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `size_t`

```
    docid_t *doc_buffer_to_copy_ = nullptr;
    size_t decode_count_ = 0;
};
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `skiped_item_count_`

```

    u32 GetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `skiplist_reader`

```
import :index_decoder;
import :skiplist_reader;
import :index_defines;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `skiplist_reader_`

```
    // u32 skiped_item_count_ = 0;
    SkipListReaderPostingByteSlice *skiplist_reader_ = nullptr;
    PostingByteSlice *doc_list_buffer_ = nullptr;
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `start_doc_id`

```

    bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `std`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `struct`

```
public:
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## T

### `tf_buffer`

```

    bool DecodeCurrentTFBuffer(tf_t *tf_buffer) override;

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `tf_t`

```
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : ...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `ttf_t`

```
    struct DocBufferInfo {
        DocBufferInfo(docid_t *&doc_buffer, docid_t &first_doc_id, docid_t &last_doc_id, ttf_t &current_ttf)
            : ...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## U

### `u16`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const ov...
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)

### `u32`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


## V

### `void`

```

    void Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer);

```

[↑ Back to docs](inmem_doc_list_decoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
