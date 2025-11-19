# Keywords Index: index_decoder.cppm

**Source:** `src/storage/invertedindex/format/index_decoder.cppm`
**Total Keywords:** 100

---


## A

### `auto`

```
    bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
        auto ret = skiplist_reade...
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## B

### `ByteSlice`

```

    virtual void InitSkipList(u32 start, u32 end, ByteSliceList *posting_list, df_t df) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `ByteSliceList`

```

    virtual void InitSkipList(u32 start, u32 end, ByteSliceList *posting_list, df_t df) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `ByteSliceReader`

```
public:
    SkipIndexDecoder(ByteSliceReader *doc_list_reader, u32 doc_list_begin, const DocListFormatOption &doc_list_format_option)
        : IndexD...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `block`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `bool`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `byte_slice`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :posting_decoder;
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## C

### `ceil`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    virtual std::pair<u32, u16> GetBlockMaxInfo() ...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `class`

```

export class IndexDecoder {
public:
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `const`

```
public:
    IndexDecoder(const DocListFormatOption &doc_list_format_option) : doc_list_format_option_(doc_list_format_option) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `current_ttf`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `current_ttf_`

```
    u32 last_doc_id_ = 0;
    u32 current_ttf_ = 0;
    u32 skiped_item_count_ = 0;
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## D

### `Decode`

```

export class IndexDecoder {
public:
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `DecodeCurrentDocIDBuffer`

```

    virtual bool DecodeCurrentDocIDBuffer(docid_t *doc_buffer) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `DecodeCurrentDocPayloadBuffer`

```

    virtual void DecodeCurrentDocPayloadBuffer(docpayload_t *docpayload_buffer) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `DecodeCurrentTFBuffer`

```

    virtual bool DecodeCurrentTFBuffer(tf_t *tf_buffer) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `DecodeSkipList`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `DocListFormatOption`

```
public:
    IndexDecoder(const DocListFormatOption &doc_list_format_option) : doc_list_format_option_(doc_list_format_option) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `default`

```

    virtual ~IndexDecoder() = default;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `delete`

```
        if (skiplist_reader_) {
            delete skiplist_reader_;
        }
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `df_t`

```

    virtual void InitSkipList(u32 start, u32 end, ByteSliceList *posting_list, df_t df) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc`

```
import :posting_field;
import :doc_list_format_option;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_buffer`

```

    virtual bool DecodeCurrentDocIDBuffer(docid_t *doc_buffer) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_id_encoder_`

```
        : IndexDecoder(doc_list_format_option), skiplist_reader_(nullptr), doc_list_reader_(doc_list_reader), doc_list_begin_pos_(doc_list_begin) {
  ...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_list_begin`

```
public:
    SkipIndexDecoder(ByteSliceReader *doc_list_reader, u32 doc_list_begin, const DocListFormatOption &doc_list_format_option)
        : IndexD...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_list_begin_pos_`

```
    SkipIndexDecoder(ByteSliceReader *doc_list_reader, u32 doc_list_begin, const DocListFormatOption &doc_list_format_option)
        : IndexDecoder(d...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_list_format_option`

```
import :posting_field;
import :doc_list_format_option;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_list_format_option_`

```
public:
    IndexDecoder(const DocListFormatOption &doc_list_format_option) : doc_list_format_option_(doc_list_format_option) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_list_reader`

```
public:
    SkipIndexDecoder(ByteSliceReader *doc_list_reader, u32 doc_list_begin, const DocListFormatOption &doc_list_format_option)
        : IndexD...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_list_reader_`

```
    SkipIndexDecoder(ByteSliceReader *doc_list_reader, u32 doc_list_begin, const DocListFormatOption &doc_list_format_option)
        : IndexDecoder(d...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_payload_buffer`

```

    void DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) {
        doc_payload_encoder_->Decode(doc_payload_buffer, MAX_DOC_PER_RECOR...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `doc_payload_encoder_`

```
        tf_list_encoder_ = GetTFEncoder();
        doc_payload_encoder_ = GetDocPayloadEncoder();
    }
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `docid_t`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `docpayload_buffer`

```

    virtual void DecodeCurrentDocPayloadBuffer(docpayload_t *docpayload_buffer) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `docpayload_t`

```

    virtual void DecodeCurrentDocPayloadBuffer(docpayload_t *docpayload_buffer) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)


## E

### `end`

```

    virtual void InitSkipList(u32 start, u32 end, ByteSliceList *posting_list, df_t df) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `export`

```
export module infinity_core:index_decoder;

```

[↑ Back to docs](index_decoder_cppm_docs.md)


## F

### `false`

```
        if (!ret) {
            return false;
        }
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## G

### `GetBlockMaxInfo`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    virtual std::pair<u32, u16> GetBlockMaxInfo() const = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `GetDocIDEncoder`

```
        : IndexDecoder(doc_list_format_option), skiplist_reader_(nullptr), doc_list_reader_(doc_list_reader), doc_list_begin_pos_(doc_list_begin) {
  ...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `GetDocPayloadEncoder`

```
        tf_list_encoder_ = GetTFEncoder();
        doc_payload_encoder_ = GetDocPayloadEncoder();
    }
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `GetPrevTTF`

```
        last_doc_id = last_doc_id_;
        current_ttf = current_ttf_ = skiplist_reader_->GetPrevTTF();
        return true;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `GetSkippedItemCount`

```
        }
        skiped_item_count_ = skiplist_reader_->GetSkippedItemCount();
        prev_last_doc_id = last_doc_id_in_prev_record_;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `GetTFEncoder`

```
        doc_id_encoder_ = GetDocIDEncoder();
        tf_list_encoder_ = GetTFEncoder();
        doc_payload_encoder_ = GetDocPayloadEncoder();
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## I

### `IndexDecoder`

```

export class IndexDecoder {
public:
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `InitSkipList`

```

    virtual void InitSkipList(u32 start, u32 end, ByteSliceList *posting_list, df_t df) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `InnerGetSeekedDocCount`

```

    u32 InnerGetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `Int16Encoder`

```
    const Int32Encoder *tf_list_encoder_;
    const Int16Encoder *doc_payload_encoder_;
};
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `Int32Encoder`

```
    u32 doc_list_begin_pos_;
    const Int32Encoder *doc_id_encoder_;
    const Int32Encoder *tf_list_encoder_;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `import`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `index_decoder`

```
export module infinity_core:index_decoder;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `index_defines`

```
import :posting_decoder;
import :index_defines;
import :posting_field;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:index_decoder;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:index_decoder;

```

[↑ Back to docs](index_decoder_cppm_docs.md)


## L

### `Load`

```
        skiplist_reader_ = new SkipListType(doc_list_format_option_);
        skiplist_reader_->Load(posting_list, start, end);
    }
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `last_doc_id`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `last_doc_id_`

```
    u32 record_len_ = 0;
    u32 last_doc_id_in_prev_record_ = 0;
    u32 last_doc_id_ = 0;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `last_doc_id_in_prev_record_`

```
    u32 record_len_ = 0;
    u32 last_doc_id_in_prev_record_ = 0;
    u32 last_doc_id_ = 0;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `length`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    virtual std::pair<u32, u16> GetBlockMaxInfo() ...
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```

    u32 InnerGetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `MAX_DOC_PER_RECORD_BIT_NUM`

```

    u32 InnerGetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `max`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `module`

```
export module infinity_core:index_decoder;

```

[↑ Back to docs](index_decoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `new`

```
    void InitSkipList(u32 start, u32 end, ByteSliceList *posting_list, df_t df) {
        skiplist_reader_ = new SkipListType(doc_list_format_option_)...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `nullptr`

```
    SkipIndexDecoder(ByteSliceReader *doc_list_reader, u32 doc_list_begin, const DocListFormatOption &doc_list_format_option)
        : IndexDecoder(d...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `numeric_limits`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    virtual std::pair<u32, u16> GetBlockMaxInfo() ...
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## O

### `offset_`

```
protected:
    u32 offset_ = 0;
    u32 record_len_ = 0;
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## P

### `pair`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    virtual std::pair<u32, u16> GetBlockMaxInfo() const = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `posting_decoder`

```
import :byte_slice_reader;
import :posting_decoder;
import :index_defines;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `posting_field`

```
import :index_defines;
import :posting_field;
import :doc_list_format_option;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `posting_list`

```

    virtual void InitSkipList(u32 start, u32 end, ByteSliceList *posting_list, df_t df) {}

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `prev_last_doc_id`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `private`

```

private:
    SkipListType *skiplist_reader_;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `protected`

```

protected:
    u32 offset_ = 0;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `public`

```
export class IndexDecoder {
public:
    IndexDecoder(const DocListFormatOption &doc_list_format_option) : doc_list_format_option_(doc_list_format_opti...
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## R

### `record_len_`

```
    u32 offset_ = 0;
    u32 record_len_ = 0;
    u32 last_doc_id_in_prev_record_ = 0;
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `ret`

```

    u32 InnerGetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `return`

```

    u32 InnerGetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](index_decoder_cppm_docs.md)


## S

### `Seek`

```

    u32 InnerGetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `SkipIndexDecoder`

```
export template <typename SkipListType>
class SkipIndexDecoder : public IndexDecoder {
public:
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `SkipListType`

```

export template <typename SkipListType>
class SkipIndexDecoder : public IndexDecoder {
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `SkipTo`

```
    bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
        auto ret = skiplist_reade...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `skiped_item_count_`

```

    u32 InnerGetSeekedDocCount() const { return skiped_item_count_ << MAX_DOC_PER_RECORD_BIT_NUM; }

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `skiplist_reader_`

```
    SkipIndexDecoder(ByteSliceReader *doc_list_reader, u32 doc_list_begin, const DocListFormatOption &doc_list_format_option)
        : IndexDecoder(d...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `start`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `start_doc_id`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `std`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    virtual std::pair<u32, u16> GetBlockMaxInfo() const = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)


## T

### `template`

```

export template <typename SkipListType>
class SkipIndexDecoder : public IndexDecoder {
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `tf_buffer`

```

    virtual bool DecodeCurrentTFBuffer(tf_t *tf_buffer) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `tf_list_encoder_`

```
        doc_id_encoder_ = GetDocIDEncoder();
        tf_list_encoder_ = GetTFEncoder();
        doc_payload_encoder_ = GetDocPayloadEncoder();
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `tf_t`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `true`

```
        current_ttf = current_ttf_ = skiplist_reader_->GetPrevTTF();
        return true;
    }
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `ttf_t`

```

    virtual bool DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `typename`

```

export template <typename SkipListType>
class SkipIndexDecoder : public IndexDecoder {
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## U

### `u16`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    virtual std::pair<u32, u16> GetBlockMaxInfo() ...
```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `u32`

```

    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](index_decoder_cppm_docs.md)


## V

### `virtual`

```

    virtual ~IndexDecoder() = default;

```

[↑ Back to docs](index_decoder_cppm_docs.md)

### `void`

```

    virtual void DecodeCurrentDocPayloadBuffer(docpayload_t *docpayload_buffer) = 0;

```

[↑ Back to docs](index_decoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
