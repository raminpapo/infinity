# Keywords Index: posting_decoder.cppm

**Source:** `src/storage/invertedindex/format/posting_decoder.cppm`
**Total Keywords:** 68

---


## B

### `ByteSliceReader`

```
    void Init(TermMeta *term_meta,
              const std::shared_ptr<ByteSliceReader> &posting_list_reader,
              const std::shared_ptr<Byte...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `bool`

```

    void Init(TermMeta *term_meta, bool is_doc_list, bool df_first);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `byte_slice_reader`

```

import :byte_slice_reader;
import :posting_list_format;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## C

### `class`

```
namespace infinity {
export class PostingDecoder {
public:
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `const`

```
public:
    PostingDecoder(const PostingFormatOption &option);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## D

### `DecodeDocList`

```

    u32 DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `DecodePosList`

```

    u32 DecodePosList(pos_t *pos_list_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `DocListFormatOption`

```
private:
    void InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df);
    void InitPosListEncoder(const PositionListFormat...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `decoded_doc_count_`

```

    df_t decoded_doc_count_;
    tf_t decoded_pos_count_;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `decoded_pos_count_`

```
    df_t decoded_doc_count_;
    tf_t decoded_pos_count_;
    size_t posting_data_length_;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `df_first`

```

    void Init(TermMeta *term_meta, bool is_doc_list, bool df_first);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `df_t`

```
private:
    void InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df);
    void InitPosListEncoder(const PositionListFormat...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `doc_id_buf`

```

    u32 DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `doc_id_encoder_`

```

    const Int32Encoder *doc_id_encoder_;
    const Int32Encoder *tf_list_encoder_;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `doc_list_format_option`

```
import :posting_field;
import :doc_list_format_option;
import :position_list_format_option;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `doc_payload_buf`

```

    u32 DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `doc_payload_encoder_`

```
    const Int32Encoder *tf_list_encoder_;
    const Int16Encoder *doc_payload_encoder_;
    const Int32Encoder *position_encoder_;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `docid_t`

```

    u32 DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `docpayload_t`

```

    u32 DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## E

### `export`

```
export module infinity_core:posting_decoder;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## G

### `GetPostingDataLength`

```

    size_t GetPostingDataLength() const { return posting_data_length_; }

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## I

### `Init`

```

    void Init(TermMeta *term_meta,
              const std::shared_ptr<ByteSliceReader> &posting_list_reader,
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `InitDocListEncoder`

```
private:
    void InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df);
    void InitPosListEncoder(const PositionListFormat...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `InitPosListEncoder`

```
    void InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df);
    void InitPosListEncoder(const PositionListFormatOption &p...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `Int16Encoder`

```
    const Int32Encoder *tf_list_encoder_;
    const Int16Encoder *doc_payload_encoder_;
    const Int32Encoder *position_encoder_;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `Int32Encoder`

```

    const Int32Encoder *doc_id_encoder_;
    const Int32Encoder *tf_list_encoder_;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `import`

```

import :byte_slice_reader;
import :posting_list_format;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `index_defines`

```
import :term_meta;
import :index_defines;
import :posting_field;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:posting_decoder;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:posting_decoder;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `is_doc_list`

```

    void Init(TermMeta *term_meta, bool is_doc_list, bool df_first);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## L

### `len`

```
              const std::shared_ptr<ByteSliceReader> &position_list_reader,
              size_t posting_data_len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## M

### `module`

```
export module infinity_core:posting_decoder;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class PostingDecoder {
```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## O

### `option`

```
import :posting_field;
import :doc_list_format_option;
import :position_list_format_option;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## P

### `PositionListFormatOption`

```
    void InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df);
    void InitPosListEncoder(const PositionListFormatOption &p...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `PostingDecoder`

```
namespace infinity {
export class PostingDecoder {
public:
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `PostingFormatOption`

```
public:
    PostingDecoder(const PostingFormatOption &option);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `pos_list_buf`

```

    u32 DecodePosList(pos_t *pos_list_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `pos_t`

```

    u32 DecodePosList(pos_t *pos_list_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `position_encoder_`

```
    const Int16Encoder *doc_payload_encoder_;
    const Int32Encoder *position_encoder_;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `position_list_format_option`

```
import :doc_list_format_option;
import :position_list_format_option;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `position_list_reader`

```
              const std::shared_ptr<ByteSliceReader> &posting_list_reader,
              const std::shared_ptr<ByteSliceReader> &position_list_reader,...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `position_list_reader_`

```
    std::shared_ptr<ByteSliceReader> posting_list_reader_;
    std::shared_ptr<ByteSliceReader> position_list_reader_;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `posting_data_len`

```
              const std::shared_ptr<ByteSliceReader> &position_list_reader,
              size_t posting_data_len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `posting_data_length_`

```

    size_t GetPostingDataLength() const { return posting_data_length_; }

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `posting_decoder`

```
export module infinity_core:posting_decoder;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `posting_field`

```
import :index_defines;
import :posting_field;
import :doc_list_format_option;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `posting_format_option_`

```
    size_t posting_data_length_;
    PostingFormatOption posting_format_option_;
};
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `posting_list_format`

```
import :byte_slice_reader;
import :posting_list_format;
import :term_meta;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `posting_list_reader`

```
    void Init(TermMeta *term_meta,
              const std::shared_ptr<ByteSliceReader> &posting_list_reader,
              const std::shared_ptr<Byte...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `posting_list_reader_`

```

    std::shared_ptr<ByteSliceReader> posting_list_reader_;
    std::shared_ptr<ByteSliceReader> position_list_reader_;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `private`

```

private:
    void InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df);
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `public`

```
export class PostingDecoder {
public:
    PostingDecoder(const PostingFormatOption &option);
```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## R

### `return`

```

    size_t GetPostingDataLength() const { return posting_data_length_; }

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## S

### `shared_ptr`

```
    void Init(TermMeta *term_meta,
              const std::shared_ptr<ByteSliceReader> &posting_list_reader,
              const std::shared_ptr<Byte...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `size_t`

```
              const std::shared_ptr<ByteSliceReader> &position_list_reader,
              size_t posting_data_len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `std`

```
    void Init(TermMeta *term_meta,
              const std::shared_ptr<ByteSliceReader> &posting_list_reader,
              const std::shared_ptr<Byte...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## T

### `TermMeta`

```

    void Init(TermMeta *term_meta,
              const std::shared_ptr<ByteSliceReader> &posting_list_reader,
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `term_meta`

```
import :posting_list_format;
import :term_meta;
import :index_defines;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `term_meta_`

```

    TermMeta *term_meta_;

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `tf_list_buf`

```

    u32 DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `tf_list_encoder_`

```
    const Int32Encoder *doc_id_encoder_;
    const Int32Encoder *tf_list_encoder_;
    const Int16Encoder *doc_payload_encoder_;
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `tf_t`

```

    u32 DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `total_tf`

```
    void InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df);
    void InitPosListEncoder(const PositionListFormatOption &p...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)

### `ttf_t`

```
    void InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df);
    void InitPosListEncoder(const PositionListFormatOption &p...
```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## U

### `u32`

```

    u32 DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len);

```

[↑ Back to docs](posting_decoder_cppm_docs.md)


## V

### `void`

```

    void Init(TermMeta *term_meta,
              const std::shared_ptr<ByteSliceReader> &posting_list_reader,
```

[↑ Back to docs](posting_decoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
