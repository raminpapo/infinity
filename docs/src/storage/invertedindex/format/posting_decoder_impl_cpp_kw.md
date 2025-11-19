# Keywords Index: posting_decoder_impl.cpp

**Source:** `src/storage/invertedindex/format/posting_decoder_impl.cpp`
**Total Keywords:** 92

---


## A

### `auto`

```
    // decode normal doclist
    auto doc_len = doc_id_encoder_->Decode((u32 *)doc_id_buf, len, *posting_list_reader_);
    if (tf_list_encoder_) {
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## B

### `ByteSliceReader`

```
void PostingDecoder::Init(TermMeta *term_meta,
                          const std::shared_ptr<ByteSliceReader> &posting_list_reader,
                ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `bool`

```

void PostingDecoder::Init(TermMeta *term_meta, bool is_doc_list, bool df_first) {
    term_meta_ = term_meta;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :posting_decoder;
import :byte_slice_reader;
import :posting_list_format;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## C

### `collapsed`

```
        if (doc_len != tf_len) {
            UnrecoverableError("doc/tf-list collapsed");
        }
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `const`

```

PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## D

### `Decode`

```

PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `DecodeDocList`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `DecodePosList`

```

u32 PostingDecoder::DecodePosList(pos_t *pos_list_buf, size_t len) {
    if (decoded_pos_count_ >= term_meta_->GetTotalTermFreq()) {
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `DocListFormatOption`

```
    posting_data_length_ = posting_data_len;
    InitDocListEncoder(posting_format_option_.GetDocListFormatOption(), term_meta_->GetDocFreq());
    In...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `decode`

```
module infinity_core:posting_decoder.impl;

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `decode_pos_count`

```
    }
    u32 decode_pos_count = 0;
    if (position_encoder_) {
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `decoded_doc_count_`

```
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_(nullptr), doc_payload_encoder_(nullptr), position_encoder_(nullptr),
      decod...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `decoded_pos_count_`

```
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_(nullptr), doc_payload_encoder_(nullptr), position_encoder_(nullptr),
      decod...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `df_first`

```

void PostingDecoder::Init(TermMeta *term_meta, bool is_doc_list, bool df_first) {
    term_meta_ = term_meta;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `df_t`

```

void PostingDecoder::InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df) {
    doc_id_encoder_ = GetDocIDEncoder();
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `doc`

```
import :position_list_format_option;
import :doc_list_format_option;
import :infinity_exception;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `doc_id_buf`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `doc_id_encoder_`

```
PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `doc_len`

```
    // decode normal doclist
    auto doc_len = doc_id_encoder_->Decode((u32 *)doc_id_buf, len, *posting_list_reader_);
    if (tf_list_encoder_) {
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `doc_list_format_option`

```
import :position_list_format_option;
import :doc_list_format_option;
import :infinity_exception;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `doc_payload_buf`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `doc_payload_encoder_`

```
PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `docid_t`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `doclist`

```

    // decode normal doclist
    auto doc_len = doc_id_encoder_->Decode((u32 *)doc_id_buf, len, *posting_list_reader_);
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `docpayload`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `docpayload_t`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## G

### `GetDocFreq`

```
    posting_data_length_ = posting_data_len;
    InitDocListEncoder(posting_format_option_.GetDocListFormatOption(), term_meta_->GetDocFreq());
    In...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `GetDocIDEncoder`

```
void PostingDecoder::InitDocListEncoder(const DocListFormatOption &doc_list_format_option, df_t df) {
    doc_id_encoder_ = GetDocIDEncoder();
    if ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `GetDocListFormatOption`

```
    posting_data_length_ = posting_data_len;
    InitDocListEncoder(posting_format_option_.GetDocListFormatOption(), term_meta_->GetDocFreq());
    In...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `GetDocPayloadEncoder`

```
    if (doc_list_format_option.HasDocPayload()) {
        doc_payload_encoder_ = GetDocPayloadEncoder();
    }
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `GetPosListEncoder`

```
    }
    position_encoder_ = GetPosListEncoder();
}
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `GetPosListFormatOption`

```
    InitDocListEncoder(posting_format_option_.GetDocListFormatOption(), term_meta_->GetDocFreq());
    InitPosListEncoder(posting_format_option_.GetPo...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `GetTFEncoder`

```
    if (doc_list_format_option.HasTfList()) {
        tf_list_encoder_ = GetTFEncoder();
    }
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `GetTotalTermFreq`

```
    InitDocListEncoder(posting_format_option_.GetDocListFormatOption(), term_meta_->GetDocFreq());
    InitPosListEncoder(posting_format_option_.GetPo...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## H

### `HasDocPayload`

```

    if (doc_list_format_option.HasDocPayload()) {
        doc_payload_encoder_ = GetDocPayloadEncoder();
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `HasPositionList`

```
void PostingDecoder::InitPosListEncoder(const PositionListFormatOption &position_list_format_option, ttf_t total_tf) {
    if (!position_list_format_o...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `HasTfList`

```
    doc_id_encoder_ = GetDocIDEncoder();
    if (doc_list_format_option.HasTfList()) {
        tf_list_encoder_ = GetTFEncoder();
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## I

### `Init`

```

void PostingDecoder::Init(TermMeta *term_meta,
                          const std::shared_ptr<ByteSliceReader> &posting_list_reader,
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `InitDocListEncoder`

```
    posting_data_length_ = posting_data_len;
    InitDocListEncoder(posting_format_option_.GetDocListFormatOption(), term_meta_->GetDocFreq());
    In...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `InitPosListEncoder`

```
    InitDocListEncoder(posting_format_option_.GetDocListFormatOption(), term_meta_->GetDocFreq());
    InitPosListEncoder(posting_format_option_.GetPo...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `impl`

```
module infinity_core:posting_decoder.impl;

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `import`

```

import :posting_decoder;
import :byte_slice_reader;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `index_defines`

```
import :term_meta;
import :index_defines;
import :posting_field;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:posting_decoder.impl;

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:posting_decoder.impl;

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `infinity_exception`

```
import :doc_list_format_option;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `is_doc_list`

```

void PostingDecoder::Init(TermMeta *term_meta, bool is_doc_list, bool df_first) {
    term_meta_ = term_meta;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## L

### `len`

```
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_(nullptr), doc_payload_encoder_(nullptr), position_encoder_(nullptr),
      decod...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `list`

```
import :byte_slice_reader;
import :posting_list_format;
import :term_meta;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## M

### `module`

```
module infinity_core:posting_decoder.impl;

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `normal`

```

    // decode normal doclist
    auto doc_len = doc_id_encoder_->Decode((u32 *)doc_id_buf, len, *posting_list_reader_);
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `nullptr`

```
PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## P

### `PositionListFormatOption`

```

void PostingDecoder::InitPosListEncoder(const PositionListFormatOption &position_list_format_option, ttf_t total_tf) {
    if (!position_list_format_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `PostingDecoder`

```

PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `PostingFormatOption`

```

PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `payload_len`

```
    if (doc_payload_encoder_) {
        auto payload_len = doc_payload_encoder_->Decode(doc_payload_buf, len, *posting_list_reader_);
        if (payl...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `pos_list_buf`

```

u32 PostingDecoder::DecodePosList(pos_t *pos_list_buf, size_t len) {
    if (decoded_pos_count_ >= term_meta_->GetTotalTermFreq()) {
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `pos_t`

```

u32 PostingDecoder::DecodePosList(pos_t *pos_list_buf, size_t len) {
    if (decoded_pos_count_ >= term_meta_->GetTotalTermFreq()) {
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `position_encoder_`

```
PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `position_list_format_option`

```
import :posting_field;
import :position_list_format_option;
import :doc_list_format_option;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `position_list_reader`

```
                          const std::shared_ptr<ByteSliceReader> &posting_list_reader,
                          const std::shared_ptr<ByteSliceReader...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `position_list_reader_`

```
    posting_list_reader_ = posting_list_reader;
    position_list_reader_ = position_list_reader;
    decoded_doc_count_ = 0;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_data_len`

```
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_(nullptr), doc_payload_encoder_(nullptr), position_encoder_(nullptr),
      decod...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_data_length_`

```
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_(nullptr), doc_payload_encoder_(nullptr), position_encoder_(nullptr),
      decod...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_decoder`

```
module infinity_core:posting_decoder.impl;

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_field`

```
import :index_defines;
import :posting_field;
import :position_list_format_option;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_format_option`

```

PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_format_option_`

```
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_(nullptr), doc_payload_encoder_(nullptr), position_encoder_(nullptr),
      decod...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_list_format`

```
import :byte_slice_reader;
import :posting_list_format;
import :term_meta;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_list_reader`

```
void PostingDecoder::Init(TermMeta *term_meta,
                          const std::shared_ptr<ByteSliceReader> &posting_list_reader,
                ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `posting_list_reader_`

```
    term_meta_ = term_meta;
    posting_list_reader_ = posting_list_reader;
    position_list_reader_ = position_list_reader;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## R

### `reset`

```
    term_meta_ = term_meta;
    posting_list_reader_.reset();
    position_list_reader_.reset();
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `return`

```
    if (decoded_doc_count_ >= term_meta_->GetDocFreq()) {
        return 0;
    }
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## S

### `shared_ptr`

```
void PostingDecoder::Init(TermMeta *term_meta,
                          const std::shared_ptr<ByteSliceReader> &posting_list_reader,
                ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `size_t`

```
                          const std::shared_ptr<ByteSliceReader> &position_list_reader,
                          size_t posting_data_len) {
    term_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `std`

```
void PostingDecoder::Init(TermMeta *term_meta,
                          const std::shared_ptr<ByteSliceReader> &posting_list_reader,
                ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## T

### `TermMeta`

```

void PostingDecoder::Init(TermMeta *term_meta,
                          const std::shared_ptr<ByteSliceReader> &posting_list_reader,
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `term_meta`

```
import :posting_list_format;
import :term_meta;
import :index_defines;
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `term_meta_`

```
PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `tf_len`

```
    if (tf_list_encoder_) {
        auto tf_len = tf_list_encoder_->Decode((u32 *)tf_list_buf, len, *posting_list_reader_);
        if (doc_len != tf_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `tf_list_buf`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `tf_list_encoder_`

```
PostingDecoder::PostingDecoder(const PostingFormatOption &posting_format_option)
    : term_meta_(nullptr), doc_id_encoder_(nullptr), tf_list_encoder_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `tf_t`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `total_tf`

```

void PostingDecoder::InitPosListEncoder(const PositionListFormatOption &position_list_format_option, ttf_t total_tf) {
    if (!position_list_format_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `ttf_t`

```

void PostingDecoder::InitPosListEncoder(const PositionListFormatOption &position_list_format_option, ttf_t total_tf) {
    if (!position_list_format_...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## U

### `UnrecoverableError`

```
        if (doc_len != tf_len) {
            UnrecoverableError("doc/tf-list collapsed");
        }
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)

### `u32`

```

u32 PostingDecoder::DecodeDocList(docid_t *doc_id_buf, tf_t *tf_list_buf, docpayload_t *doc_payload_buf, size_t len) {
    if (decoded_doc_count_ >= ...
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


## V

### `void`

```

void PostingDecoder::Init(TermMeta *term_meta,
                          const std::shared_ptr<ByteSliceReader> &posting_list_reader,
```

[↑ Back to docs](posting_decoder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
