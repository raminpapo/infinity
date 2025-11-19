# Keywords Index: doc_list_encoder_impl.cpp

**Source:** `src/storage/invertedindex/format/doc_list_encoder_impl.cpp`
**Total Keywords:** 116

---


## A

### `AddDocument`

```
void DocListEncoder::EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload) {
    AddDocument(doc_id, doc_payload, current_tf_, doc_len);
...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `AddItem`

```
        assert((max_percentage_field <= std::numeric_limits<u16>::max()));
        doc_skiplist_writer->AddItem(last_doc_id_, total_tf_, block_max_tf_...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `AddPosition`

```

void DocListEncoder::AddPosition() {
    current_tf_++;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `AddSkipListItem`

```
    if (flush_size > 0) {
        AddSkipListItem(flush_size);
    }
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `and`

```
    block_max_tf_ = std::max(block_max_tf_, tf);
    assert((tf > 0 and tf <= doc_len));
    block_max_percentage_ = std::max(block_max_percentage_, s...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## B

### `bit_cast`

```
        assert((sizeof(i32) == sizeof(float)));
        i32 block_max_percentage = std::bit_cast<i32>(block_max_percentage_);
        file->WriteInt(b...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `block_max_percentage`

```
    assert((tf > 0 and tf <= doc_len));
    block_max_percentage_ = std::max(block_max_percentage_, static_cast<float>(tf) / doc_len);
    if (doc_lis...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `block_max_percentage_`

```
    assert((tf > 0 and tf <= doc_len));
    block_max_percentage_ = std::max(block_max_percentage_, static_cast<float>(tf) / doc_len);
    if (doc_lis...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `block_max_tf_`

```
    last_doc_payload_ = doc_payload;
    block_max_tf_ = std::max(block_max_tf_, tf);
    assert((tf > 0 and tf <= doc_len));
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `bool`

```

void DocListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    df_t df;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## C

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `ceil`

```
        assert((block_max_percentage_ > 0 and block_max_percentage_ <= 1.0f));
        u32 max_percentage_field = static_cast<u32>(std::ceil(block_max...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `const`

```

DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cu...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `current_tf_`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## D

### `DocListEncoder`

```

DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cu...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `DocListFormat`

```

DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cu...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `DocSkipListFormat`

```
    doc_skiplist_writer_ = std::make_shared<SkipListWriter>();
    doc_skiplist_writer_->Init(doc_list_format_->GetDocSkipListFormat());
}
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `Dump`

```

void DocListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    df_t df;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `decoder`

```
import :skiplist_reader;
import :inmem_doc_list_decoder;
import :index_defines;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `df_`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `df_t`

```
void DocListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    df_t df;
    std::shared_ptr<SkipListWriter> doc_skiplist_writer;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_id`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_len`

```

void DocListEncoder::EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload) {
    AddDocument(doc_id, doc_payload, current_tf_, doc_len);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_list_buffer`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_list_buffer_`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_list_encoder`

```

module infinity_core:doc_list_encoder.impl;

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_list_format`

```
import :logger;
import :doc_list_format_option;

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_list_format_`

```
import :logger;
import :doc_list_format_option;

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_list_format_option`

```
import :logger;
import :doc_list_format_option;

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_list_size`

```

        u32 doc_list_size = doc_list_buffer_.EstimateDumpSize();

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_payload`

```

void DocListEncoder::EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload) {
    AddDocument(doc_id, doc_payload, current_tf_, doc_len);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_skiplist_size`

```
        Flush();
        u32 doc_skiplist_size = 0;
        if (doc_skiplist_writer.get()) {
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_skiplist_writer`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `doc_skiplist_writer_`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `docid_t`

```

void DocListEncoder::EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload) {
    AddDocument(doc_id, doc_payload, current_tf_, doc_len);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `docpayload_t`

```

void DocListEncoder::EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload) {
    AddDocument(doc_id, doc_payload, current_tf_, doc_len);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## E

### `EndDocument`

```

void DocListEncoder::EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload) {
    AddDocument(doc_id, doc_payload, current_tf_, doc_len);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `EndPushBack`

```
    }
    doc_list_buffer_.EndPushBack();
    last_doc_id_ = doc_id;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `EstimateDumpSize`

```
        if (doc_skiplist_writer.get()) {
            doc_skiplist_size = doc_skiplist_writer->EstimateDumpSize();
        }
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `else`

```
        file->WriteInt(block_max_percentage);
    } else {
        Flush();
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## F

### `FileReader`

```

void DocListEncoder::Load(const std::shared_ptr<FileReader> &file) {
    last_doc_id_ = file->ReadVInt();
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `FileWriter`

```

void DocListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    df_t df;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `Flush`

```

void DocListEncoder::Flush() {
    FlushDocListBuffer();
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `FlushDocListBuffer`

```
void DocListEncoder::Flush() {
    FlushDocListBuffer();
    std::shared_ptr<SkipListWriter> doc_skiplist_writer;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `file`

```
import :doc_list_encoder;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :posting_byte_slice;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `file_writer`

```
import :doc_list_encoder;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `float`

```
    assert((tf > 0 and tf <= doc_len));
    block_max_percentage_ = std::max(block_max_percentage_, static_cast<float>(tf) / doc_len);
    if (doc_lis...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `flush_size`

```
void DocListEncoder::FlushDocListBuffer() {
    u32 flush_size = doc_list_buffer_.Flush();
    if (flush_size > 0) {
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## G

### `GetDocSkipListFormat`

```
    doc_skiplist_writer_ = std::make_shared<SkipListWriter>();
    doc_skiplist_writer_->Init(doc_list_format_->GetDocSkipListFormat());
}
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `GetDocSkipListWriter`

```

std::shared_ptr<SkipListWriter> DocListEncoder::GetDocSkipListWriter() {
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `GetDumpLength`

```

u32 DocListEncoder::GetDumpLength() {
    std::shared_ptr<SkipListWriter> doc_skiplist_writer;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `GetInMemDocListDecoder`

```

InMemDocListDecoder *DocListEncoder::GetInMemDocListDecoder() const {
    df_t df;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `GetOption`

```
    int n = 1;
    if (doc_list_format_->GetOption().HasTfList()) {
        doc_list_buffer_.PushBack(n++, tf);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `GetVInt32Length`

```
    u32 doc_list_size = doc_list_buffer_.EstimateDumpSize();
    return VByteCompressor::GetVInt32Length(doc_skiplist_size) + VByteCompressor::GetVInt...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `get`

```
    }
    if (doc_skiplist_writer.get()) {
        doc_skiplist_writer->Flush();
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## H

### `HasBlockMax`

```
    const DocSkipListFormat *skiplist_format = doc_list_format_->GetDocSkipListFormat();
    if (skiplist_format->HasBlockMax()) {
        assert((blo...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `HasDocPayload`

```
    }
    if (doc_list_format_->GetOption().HasDocPayload()) {
        doc_list_buffer_.PushBack(n++, doc_payload);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `HasTfList`

```
    int n = 1;
    if (doc_list_format_->GetOption().HasTfList()) {
        doc_list_buffer_.PushBack(n++, tf);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## I

### `InMemDocListDecoder`

```

InMemDocListDecoder *DocListEncoder::GetInMemDocListDecoder() const {
    df_t df;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `Init`

```
    assert(doc_list_format != nullptr);
    doc_list_buffer_.Init(doc_list_format_);
    doc_skiplist_writer_ = std::make_shared<SkipListWriter>();
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `i32`

```
        file->WriteVInt(block_max_tf_);
        assert((sizeof(i32) == sizeof(float)));
        i32 block_max_percentage = std::bit_cast<i32>(block_ma...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `impl`

```

module infinity_core:doc_list_encoder.impl;

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `import`

```

import :doc_list_encoder;
import :file_writer;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `index_defines`

```
import :inmem_doc_list_decoder;
import :index_defines;
import :vbyte_compressor;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:doc_list_encoder.impl;

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:doc_list_encoder.impl;

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `inmem_doc_list_decoder`

```
import :skiplist_reader;
import :inmem_doc_list_decoder;
import :index_defines;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `int`

```
    doc_list_buffer_.PushBack(0, doc_id - last_doc_id_);
    int n = 1;
    if (doc_list_format_->GetOption().HasTfList()) {
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `item_size`

```

void DocListEncoder::AddSkipListItem(u32 item_size) {
    std::shared_ptr<SkipListWriter> doc_skiplist_writer = GetDocSkipListWriter();
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## L

### `Load`

```

void DocListEncoder::Load(const std::shared_ptr<FileReader> &file) {
    last_doc_id_ = file->ReadVInt();
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `last_doc_id_`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `last_doc_payload_`

```
    last_doc_id_ = doc_id;
    last_doc_payload_ = doc_payload;
    block_max_tf_ = std::max(block_max_tf_, tf);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `lock`

```
    {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        df_ += 1;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `logger`

```
import :vbyte_compressor;
import :logger;
import :doc_list_format_option;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## M

### `make_shared`

```
    doc_list_buffer_.Init(doc_list_format_);
    doc_skiplist_writer_ = std::make_shared<SkipListWriter>();
    doc_skiplist_writer_->Init(doc_list_fo...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `max`

```
    last_doc_payload_ = doc_payload;
    block_max_tf_ = std::max(block_max_tf_, tf);
    assert((tf > 0 and tf <= doc_len));
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `max_percentage_field`

```
        assert((block_max_percentage_ > 0 and block_max_percentage_ <= 1.0f));
        u32 max_percentage_field = static_cast<u32>(std::ceil(block_max...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## N

### `NeedFlush`

```
    block_max_percentage_ = std::max(block_max_percentage_, static_cast<float>(tf) / doc_len);
    if (doc_list_buffer_.NeedFlush()) {
        FlushDo...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `new`

```
    if (doc_skiplist_writer) {
        skiplist_reader = new SkipListReaderPostingByteSlice(doc_list_format_->GetOption());
        skiplist_reader->L...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `nullptr`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `numeric_limits`

```
        assert((block_max_percentage_ > 0 and block_max_percentage_ <= 1.0f));
        u32 max_percentage_field = static_cast<u32>(std::ceil(block_max...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## P

### `PostingByteSlice`

```
    }
    SkipListReaderPostingByteSlice *skiplist_reader = nullptr;
    if (doc_skiplist_writer) {
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `PushBack`

```
void DocListEncoder::AddDocument(docid_t doc_id, docpayload_t doc_payload, tf_t tf, u32 doc_len) {
    doc_list_buffer_.PushBack(0, doc_id - last_doc_...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `posting_byte_slice`

```
import :file_reader;
import :posting_byte_slice;
import :skiplist_writer;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## R

### `ReadInt`

```
    block_max_tf_ = file->ReadVInt();
    i32 block_max_percentage = file->ReadInt();
    block_max_percentage_ = std::bit_cast<float>(block_max_perce...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `ReadVInt`

```
void DocListEncoder::Load(const std::shared_ptr<FileReader> &file) {
    last_doc_id_ = file->ReadVInt();
    last_doc_payload_ = file->ReadVInt();
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `return`

```
    u32 doc_list_size = doc_list_buffer_.EstimateDumpSize();
    return VByteCompressor::GetVInt32Length(doc_skiplist_size) + VByteCompressor::GetVInt...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `rw_mutex_`

```
    {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        df_ += 1;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## S

### `SkipListReaderPostingByteSlice`

```
    }
    SkipListReaderPostingByteSlice *skiplist_reader = nullptr;
    if (doc_skiplist_writer) {
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `SkipListWriter`

```
    doc_list_buffer_.Init(doc_list_format_);
    doc_skiplist_writer_ = std::make_shared<SkipListWriter>();
    doc_skiplist_writer_->Init(doc_list_fo...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `SnapShot`

```
    PostingByteSlice *doc_list_buffer = new PostingByteSlice();
    doc_list_buffer_.SnapShot(doc_list_buffer);

```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `shared_lock`

```
    {
        std::shared_lock<std::shared_mutex> lock(rw_mutex_);
        doc_skiplist_writer = doc_skiplist_writer_;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `shared_mutex`

```
    {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        df_ += 1;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `shared_ptr`

```
    FlushDocListBuffer();
    std::shared_ptr<SkipListWriter> doc_skiplist_writer;
    {
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `sizeof`

```
        file->WriteVInt(block_max_tf_);
        assert((sizeof(i32) == sizeof(float)));
        i32 block_max_percentage = std::bit_cast<i32>(block_ma...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `skiplist_format`

```
    std::shared_ptr<SkipListWriter> doc_skiplist_writer = GetDocSkipListWriter();
    const DocSkipListFormat *skiplist_format = doc_list_format_->Get...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `skiplist_reader`

```
import :skiplist_writer;
import :skiplist_reader;
import :inmem_doc_list_decoder;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `skiplist_writer`

```
import :posting_byte_slice;
import :skiplist_writer;
import :skiplist_reader;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `spill`

```

void DocListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    df_t df;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `static_cast`

```
    assert((tf > 0 and tf <= doc_len));
    block_max_percentage_ = std::max(block_max_percentage_, static_cast<float>(tf) / doc_len);
    if (doc_lis...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `std`

```
    doc_list_buffer_.Init(doc_list_format_);
    doc_skiplist_writer_ = std::make_shared<SkipListWriter>();
    doc_skiplist_writer_->Init(doc_list_fo...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## T

### `tf_t`

```

void DocListEncoder::AddDocument(docid_t doc_id, docpayload_t doc_payload, tf_t tf, u32 doc_len) {
    doc_list_buffer_.PushBack(0, doc_id - last_doc...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `total_tf_`

```
DocListEncoder::DocListEncoder(const DocListFormat *doc_list_format)
    : doc_list_buffer_(), doc_list_format_(doc_list_format), last_doc_id_(0), cur...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## U

### `u16`

```
        assert((block_max_percentage_ > 0 and block_max_percentage_ <= 1.0f));
        u32 max_percentage_field = static_cast<u32>(std::ceil(block_max...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `u32`

```

void DocListEncoder::EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload) {
    AddDocument(doc_id, doc_payload, current_tf_, doc_len);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `unique_lock`

```
    {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        df_ += 1;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## V

### `VByteCompressor`

```
    u32 doc_list_size = doc_list_buffer_.EstimateDumpSize();
    return VByteCompressor::GetVInt32Length(doc_skiplist_size) + VByteCompressor::GetVInt...
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `vbyte_compressor`

```
import :index_defines;
import :vbyte_compressor;
import :logger;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `void`

```

void DocListEncoder::AddPosition() {
    current_tf_++;
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


## W

### `WriteInt`

```
        i32 block_max_percentage = std::bit_cast<i32>(block_max_percentage_);
        file->WriteInt(block_max_percentage);
    } else {
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)

### `WriteVInt`

```
    if (spill) {
        file->WriteVInt(last_doc_id_);
        file->WriteVInt(last_doc_payload_);
```

[↑ Back to docs](doc_list_encoder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
