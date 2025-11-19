# Keywords Index: inmem_doc_list_decoder_impl.cpp

**Source:** `src/storage/invertedindex/format/inmem_doc_list_decoder_impl.cpp`
**Total Keywords:** 110

---


## A

### `absent`

```
        current_ttf = 0;
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `acutal_decode_count`

```
    doc_list_reader_.Seek(offset_);
    size_t acutal_decode_count = 0;
    return doc_list_reader_.Decode(doc_buffer, MAX_DOC_PER_RECORD, acutal_deco...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `allocate`

```
bool InMemDocListDecoder::DecodeSkipListWithoutSkipList(docid_t last_doc_id_in_prev_record, u32 offset, docid_t start_doc_id, docid_t &last_doc_id) {
...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `allow`

```
        current_ttf = 0;
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `auto`

```
    }
    auto ret = skiplist_reader_->SkipTo((u32)start_doc_id, last_doc_id_, last_doc_id_in_prev_record_, offset_, record_len_);
    if (!ret) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## B

### `block`

```

// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `bool`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `buffer`

```
    }
    delete doc_list_buffer_;
    if (doc_buffer_to_copy_) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## C

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `ceil`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> InMemDocListDecoder::GetBlockMaxInfo()...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `const`

```

InMemDocListDecoder::InMemDocListDecoder(const DocListFormatOption &doc_list_format_option) : IndexDecoder(doc_list_format_option) {}

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `copy_n`

```
        assert(!finish_copy_prepared_doc_buffer_);
        std::copy_n(doc_buffer_to_copy_, decode_count_, doc_buffer);
        finish_copy_prepared_d...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `current_ttf`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `current_ttf_`

```
        offset_ = skiplist_reader_->GetLastValueInBuffer();
        current_ttf = current_ttf_ = skiplist_reader_->GetCurrentTTF();
        skiped_ite...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## D

### `Decode`

```

InMemDocListDecoder::InMemDocListDecoder(const DocListFormatOption &doc_list_format_option) : IndexDecoder(doc_list_format_option) {}

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `DecodeCurrentDocIDBuffer`

```

bool InMemDocListDecoder::DecodeCurrentDocIDBuffer(docid_t *doc_buffer) {
    if (finish_decoded_) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `DecodeCurrentDocPayloadBuffer`

```

void InMemDocListDecoder::DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) {
    size_t decode_count;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `DecodeCurrentTFBuffer`

```

bool InMemDocListDecoder::DecodeCurrentTFBuffer(tf_t *tf_buffer) {
    size_t decode_count;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `DecodeSkipList`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `DecodeSkipListWithoutSkipList`

```
        // So here we pass zero as the encoded doc_id buffer offset.
        return DecodeSkipListWithoutSkipList(last_doc_id_in_prev_record_, 0, star...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `DocListFormatOption`

```

InMemDocListDecoder::InMemDocListDecoder(const DocListFormatOption &doc_list_format_option) : IndexDecoder(doc_list_format_option) {}

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `decode`

```

module infinity_core:inmem_doc_list_decoder.impl;

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `decode_count`

```
    doc_list_reader_.Seek(offset);
    if (!doc_list_reader_.Decode(doc_buffer_to_copy_, MAX_DOC_PER_RECORD, decode_count_)) {
        return false;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `decode_count_`

```
    doc_list_reader_.Seek(offset);
    if (!doc_list_reader_.Decode(doc_buffer_to_copy_, MAX_DOC_PER_RECORD, decode_count_)) {
        return false;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `decoded`

```
        current_ttf = 0;
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `delete`

```
    if (skiplist_reader_) {
        delete skiplist_reader_;
    }
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `df_`

```

void InMemDocListDecoder::Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer) {
    df_ = df;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `df_t`

```

void InMemDocListDecoder::Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer) {
    df_ = df;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc`

```

module infinity_core:inmem_doc_list_decoder.impl;

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc_buffer`

```
    delete doc_list_buffer_;
    if (doc_buffer_to_copy_) {
        delete[] doc_buffer_to_copy_;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc_buffer_to_copy_`

```
    delete doc_list_buffer_;
    if (doc_buffer_to_copy_) {
        delete[] doc_buffer_to_copy_;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc_id`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc_list_buffer`

```
    }
    delete doc_list_buffer_;
    if (doc_buffer_to_copy_) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc_list_buffer_`

```
    }
    delete doc_list_buffer_;
    if (doc_buffer_to_copy_) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc_list_format_option`

```

InMemDocListDecoder::InMemDocListDecoder(const DocListFormatOption &doc_list_format_option) : IndexDecoder(doc_list_format_option) {}

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc_list_reader_`

```
    doc_list_buffer_ = doc_list_buffer;
    doc_list_reader_.Open(doc_list_buffer);
}
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `doc_payload_buffer`

```

void InMemDocListDecoder::DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) {
    size_t decode_count;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `docid_t`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `docpayload_t`

```

void InMemDocListDecoder::DecodeCurrentDocPayloadBuffer(docpayload_t *doc_payload_buffer) {
    size_t decode_count;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## E

### `encoded`

```
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded doc_id buffer offset.
  ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## F

### `false`

```

    finish_decoded_ = false;
    doc_list_reader_.Seek(offset);
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `finish_copy_prepared_doc_buffer_`

```
    if (finish_decoded_) {
        assert(!finish_copy_prepared_doc_buffer_);
        std::copy_n(doc_buffer_to_copy_, decode_count_, doc_buffer);
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `finish_decoded_`

```

    finish_decoded_ = false;
    doc_list_reader_.Seek(offset);
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `for`

```

InMemDocListDecoder::InMemDocListDecoder(const DocListFormatOption &doc_list_format_option) : IndexDecoder(doc_list_format_option) {}

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## G

### `GetBlockMaxInfo`

```
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> InMemDocListDecoder::GetBlockMaxInfo() const {
    if (!fin...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `GetCurrentTTF`

```
        offset_ = skiplist_reader_->GetLastValueInBuffer();
        current_ttf = current_ttf_ = skiplist_reader_->GetCurrentTTF();
        skiped_ite...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `GetLastKeyInBuffer`

```
        // we should decode buffer
        prev_last_doc_id = last_doc_id_in_prev_record_ = skiplist_reader_->GetLastKeyInBuffer();
        offset_ = ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `GetLastValueInBuffer`

```
        prev_last_doc_id = last_doc_id_in_prev_record_ = skiplist_reader_->GetLastKeyInBuffer();
        offset_ = skiplist_reader_->GetLastValueInBuf...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `GetPrevTTF`

```
    last_doc_id = last_doc_id_;
    current_ttf = current_ttf_ = skiplist_reader_->GetPrevTTF();
    return true;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `GetSkippedItemCount`

```
        current_ttf = current_ttf_ = skiplist_reader_->GetCurrentTTF();
        skiped_item_count_ = skiplist_reader_->GetSkippedItemCount();
        ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## H

### `here`

```
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded doc_id buffer offset.
  ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## I

### `InMemDocListDecoder`

```

InMemDocListDecoder::InMemDocListDecoder(const DocListFormatOption &doc_list_format_option) : IndexDecoder(doc_list_format_option) {}

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `IndexDecoder`

```

InMemDocListDecoder::InMemDocListDecoder(const DocListFormatOption &doc_list_format_option) : IndexDecoder(doc_list_format_option) {}

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `Init`

```

void InMemDocListDecoder::Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer) {
    df_ = df;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `impl`

```

module infinity_core:inmem_doc_list_decoder.impl;

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `import`

```

import :inmem_doc_list_decoder;
import :posting_byte_slice;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `index_decoder`

```
import :posting_byte_slice_reader;
import :index_decoder;
import :index_defines;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `index_defines`

```
import :index_decoder;
import :index_defines;

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:inmem_doc_list_decoder.impl;

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:inmem_doc_list_decoder.impl;

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `inmem_doc_list_decoder`

```

module infinity_core:inmem_doc_list_decoder.impl;

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## L

### `last_doc_id`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `last_doc_id_`

```
        // So here we pass zero as the encoded doc_id buffer offset.
        return DecodeSkipListWithoutSkipList(last_doc_id_in_prev_record_, 0, star...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `last_doc_id_in_prev_record`

```
        // So here we pass zero as the encoded doc_id buffer offset.
        return DecodeSkipListWithoutSkipList(last_doc_id_in_prev_record_, 0, star...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `last_doc_id_in_prev_record_`

```
        // So here we pass zero as the encoded doc_id buffer offset.
        return DecodeSkipListWithoutSkipList(last_doc_id_in_prev_record_, 0, star...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `length`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> InMemDocListDecoder::GetBlockMaxInfo()...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```
    if (doc_buffer_to_copy_ == nullptr)
        doc_buffer_to_copy_ = new docid_t[MAX_DOC_PER_RECORD];

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `max`

```

// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `new`

```
    if (doc_buffer_to_copy_ == nullptr)
        doc_buffer_to_copy_ = new docid_t[MAX_DOC_PER_RECORD];

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `nullptr`

```
bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplist...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `numeric_limits`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> InMemDocListDecoder::GetBlockMaxInfo()...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## O

### `Open`

```
    doc_list_buffer_ = doc_list_buffer;
    doc_list_reader_.Open(doc_list_buffer);
}
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `offset`

```
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded doc_id buffer offset.
  ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `offset_`

```
    }
    auto ret = skiplist_reader_->SkipTo((u32)start_doc_id, last_doc_id_, last_doc_id_in_prev_record_, offset_, record_len_);
    if (!ret) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `once`

```
        current_ttf = 0;
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `only`

```
        current_ttf = 0;
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## P

### `PostingByteSlice`

```

void InMemDocListDecoder::Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer) {
    df_ = df;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `pair`

```
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> InMemDocListDecoder::GetBlockMaxInfo() const {
    if (!fin...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `pass`

```
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded doc_id buffer offset.
  ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `posting_byte_slice`

```
import :inmem_doc_list_decoder;
import :posting_byte_slice;
import :posting_byte_slice_reader;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `posting_byte_slice_reader`

```
import :posting_byte_slice;
import :posting_byte_slice_reader;
import :index_decoder;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `prev_last_doc_id`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## R

### `record_len_`

```
    }
    auto ret = skiplist_reader_->SkipTo((u32)start_doc_id, last_doc_id_, last_doc_id_in_prev_record_, offset_, record_len_);
    if (!ret) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `ret`

```
        // So here we pass zero as the encoded doc_id buffer offset.
        return DecodeSkipListWithoutSkipList(last_doc_id_in_prev_record_, 0, star...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `return`

```
        // So here we pass zero as the encoded doc_id buffer offset.
        return DecodeSkipListWithoutSkipList(last_doc_id_in_prev_record_, 0, star...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## S

### `Seek`

```
    finish_decoded_ = false;
    doc_list_reader_.Seek(offset);
    if (!doc_list_reader_.Decode(doc_buffer_to_copy_, MAX_DOC_PER_RECORD, decode_count...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `SkipListReaderPostingByteSlice`

```

void InMemDocListDecoder::Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer) {
    df_ = df;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `SkipTo`

```
    }
    auto ret = skiplist_reader_->SkipTo((u32)start_doc_id, last_doc_id_, last_doc_id_in_prev_record_, offset_, record_len_);
    if (!ret) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `should`

```
    if (!ret) {
        // we should decode buffer
        prev_last_doc_id = last_doc_id_in_prev_record_ = skiplist_reader_->GetLastKeyInBuffer();
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `size_t`

```
    last_doc_id = last_doc_id_in_prev_record;
    for (size_t i = 0; i < decode_count_; ++i) {
        last_doc_id += doc_buffer_to_copy_[i];
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `skiped_item_count_`

```
        current_ttf = current_ttf_ = skiplist_reader_->GetCurrentTTF();
        skiped_item_count_ = skiplist_reader_->GetSkippedItemCount();
        ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `skiplist`

```
InMemDocListDecoder::~InMemDocListDecoder() {
    if (skiplist_reader_) {
        delete skiplist_reader_;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `skiplist_reader`

```
InMemDocListDecoder::~InMemDocListDecoder() {
    if (skiplist_reader_) {
        delete skiplist_reader_;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `skiplist_reader_`

```
InMemDocListDecoder::~InMemDocListDecoder() {
    if (skiplist_reader_) {
        delete skiplist_reader_;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `start_doc_id`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `std`

```
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> InMemDocListDecoder::GetBlockMaxInfo() const {
    if (!fin...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## T

### `tf_buffer`

```

bool InMemDocListDecoder::DecodeCurrentTFBuffer(tf_t *tf_buffer) {
    size_t decode_count;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `tf_t`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `the`

```
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded doc_id buffer offset.
  ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `true`

```
    current_ttf = current_ttf_ = skiplist_reader_->GetPrevTTF();
    return true;
}
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `ttf_t`

```

bool InMemDocListDecoder::DecodeSkipList(docid_t start_doc_id, docid_t &prev_last_doc_id, docid_t &last_doc_id, ttf_t &current_ttf) {
    if (skiplis...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## U

### `u16`

```
// u32: block max tf
// u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
std::pair<u32, u16> InMemDocListDecoder::GetBlockMaxInfo()...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)

### `u32`

```
    }
    auto ret = skiplist_reader_->SkipTo((u32)start_doc_id, last_doc_id_, last_doc_id_in_prev_record_, offset_, record_len_);
    if (!ret) {
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## V

### `void`

```

void InMemDocListDecoder::Init(df_t df, SkipListReaderPostingByteSlice *skiplist_reader, PostingByteSlice *doc_list_buffer) {
    df_ = df;
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


## Z

### `zero`

```
        // If skiplist is absent, we allow doc_id buffer be decoded only once.
        // So here we pass zero as the encoded doc_id buffer offset.
  ...
```

[↑ Back to docs](inmem_doc_list_decoder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
