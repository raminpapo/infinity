# Keywords Index: posting_writer_impl.cpp

**Source:** `src/storage/invertedindex/posting_writer_impl.cpp`
**Total Keywords:** 97

---


## A

### `AddPosition`

```

void PostingWriter::AddPosition(pos_t pos) {
    doc_list_encoder_->AddPosition();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## B

### `bool`

```

void PostingWriter::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill) {
    term_meta.doc_freq_ = GetDF();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## C

### `CreateInMemPostingDecoder`

```

InMemPostingDecoder *PostingWriter::CreateInMemPostingDecoder() const {
    InMemPostingDecoder *posting_decoder = new InMemPostingDecoder();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `column_lengths`

```

PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `column_lengths_`

```
PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_l...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `const`

```

PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## D

### `DocListEncoder`

```
    }
    doc_list_encoder_ = new DocListEncoder(posting_format.GetDocListFormat());
}
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `Dump`

```

void PostingWriter::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill) {
    term_meta.doc_freq_ = GetDF();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `delete`

```
    if (position_list_encoder_) {
        delete position_list_encoder_;
    }
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `doc_freq_`

```
void PostingWriter::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill) {
    term_meta.doc_freq_ = GetDF();
    ter...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `doc_id`

```

void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `doc_len`

```
void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
    doc_list_encoder_->EndDo...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `doc_list_decoder`

```
import :inmem_position_list_decoder;
import :inmem_doc_list_decoder;
import :position_list_encoder;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `doc_list_encoder`

```
import :file_reader;
import :doc_list_encoder;
import :inmem_posting_decoder;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `doc_list_encoder_`

```
    }
    doc_list_encoder_ = new DocListEncoder(posting_format.GetDocListFormat());
}
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `doc_payload`

```

void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `doc_start_`

```
    term_meta.payload_ = 0;
    term_meta.doc_start_ = file_writer->TotalWrittenBytes();
    doc_list_encoder_->Dump(file_writer, spill);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `docid_t`

```

void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `docpayload_t`

```

void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## E

### `EndDocument`

```

void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `EndSegment`

```

void PostingWriter::EndSegment() {
    doc_list_encoder_->Flush();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `else`

```
        return MemUsageChange{true, size - last_size};
    } else {
        return MemUsageChange{false, last_size - size};
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## F

### `FileReader`

```

void PostingWriter::Load(const std::shared_ptr<FileReader> &file_reader) {
    doc_list_encoder_->Load(file_reader);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `FileWriter`

```

void PostingWriter::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill) {
    term_meta.doc_freq_ = GetDF();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `Flush`

```
void PostingWriter::EndSegment() {
    doc_list_encoder_->Flush();
    if (position_list_encoder_) {
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `false`

```
    } else {
        return MemUsageChange{false, last_size - size};
    }
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :doc_list_encoder;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `file_writer`

```
import :posting_writer;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## G

### `GetCurrentTF`

```

tf_t PostingWriter::GetCurrentTF() const { return doc_list_encoder_->GetCurrentTF(); }

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetDF`

```

u32 PostingWriter::GetDF() const { return doc_list_encoder_->GetDF(); }

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetDocColumnLength`

```
void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
    doc_list_encoder_->EndDo...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetDocListFormat`

```
    }
    doc_list_encoder_ = new DocListEncoder(posting_format.GetDocListFormat());
}
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetDumpLength`

```

u32 PostingWriter::GetDumpLength() {
    u32 length = doc_list_encoder_->GetDumpLength();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetInMemDocListDecoder`

```

    InMemDocListDecoder *doc_list_decoder = doc_list_encoder_->GetInMemDocListDecoder();
    posting_decoder->SetDocListDecoder(doc_list_decoder);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetInMemPositionListDecoder`

```
    if (position_list_encoder_ != nullptr) {
        InMemPositionListDecoder *position_list_decoder = position_list_encoder_->GetInMemPositionListDec...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetOption`

```
    : posting_format_(posting_format), column_lengths_(column_lengths) {
    if (posting_format.GetOption().HasPositionList()) {
        position_list...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetPositionListFormat`

```
    if (posting_format.GetOption().HasPositionList()) {
        position_list_encoder_ = new PositionListEncoder(posting_format.GetOption(), posting_f...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetSizeChange`

```

MemUsageChange PostingWriter::GetSizeChange() {
    size_t size = doc_list_encoder_->GetSizeInBytes() + position_list_encoder_->GetSizeInBytes();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetSizeInBytes`

```
MemUsageChange PostingWriter::GetSizeChange() {
    size_t size = doc_list_encoder_->GetSizeInBytes() + position_list_encoder_->GetSizeInBytes();
    ...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `GetTotalTF`

```

u32 PostingWriter::GetTotalTF() const { return doc_list_encoder_->GetTotalTF(); }

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## H

### `HasPositionList`

```
    : posting_format_(posting_format), column_lengths_(column_lengths) {
    if (posting_format.GetOption().HasPositionList()) {
        position_list...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## I

### `InMemDocListDecoder`

```

    InMemDocListDecoder *doc_list_decoder = doc_list_encoder_->GetInMemDocListDecoder();
    posting_decoder->SetDocListDecoder(doc_list_decoder);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `InMemPositionListDecoder`

```
    if (position_list_encoder_ != nullptr) {
        InMemPositionListDecoder *position_list_decoder = position_list_encoder_->GetInMemPositionListDec...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `InMemPostingDecoder`

```

InMemPostingDecoder *PostingWriter::CreateInMemPostingDecoder() const {
    InMemPostingDecoder *posting_decoder = new InMemPostingDecoder();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `impl`

```
module infinity_core:posting_writer.impl;

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `import`

```

import :posting_writer;
import :file_writer;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:posting_writer.impl;

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:posting_writer.impl;

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `inmem_doc_list_decoder`

```
import :inmem_position_list_decoder;
import :inmem_doc_list_decoder;
import :position_list_encoder;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `inmem_position_list_decoder`

```
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
import :inmem_doc_list_decoder;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `inmem_posting_decoder`

```
import :doc_list_encoder;
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## L

### `Load`

```

void PostingWriter::Load(const std::shared_ptr<FileReader> &file_reader) {
    doc_list_encoder_->Load(file_reader);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `last_size`

```
    size_t size = doc_list_encoder_->GetSizeInBytes() + position_list_encoder_->GetSizeInBytes();
    size_t last_size = last_size_;
    last_size_ = ...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `last_size_`

```
    size_t size = doc_list_encoder_->GetSizeInBytes() + position_list_encoder_->GetSizeInBytes();
    size_t last_size = last_size_;
    last_size_ = ...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `length`

```

PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## M

### `MemUsageChange`

```

MemUsageChange PostingWriter::GetSizeChange() {
    size_t size = doc_list_encoder_->GetSizeInBytes() + position_list_encoder_->GetSizeInBytes();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `mem_usage_change`

```
import :vector_with_lock;
import :mem_usage_change;

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `module`

```
module infinity_core:posting_writer.impl;

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `new`

```
    if (posting_format.GetOption().HasPositionList()) {
        position_list_encoder_ = new PositionListEncoder(posting_format.GetOption(), posting_f...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `nullptr`

```

    if (position_list_encoder_ != nullptr) {
        InMemPositionListDecoder *position_list_decoder = position_list_encoder_->GetInMemPositionListDe...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## P

### `PositionListEncoder`

```
    if (posting_format.GetOption().HasPositionList()) {
        position_list_encoder_ = new PositionListEncoder(posting_format.GetOption(), posting_f...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `PostingFormat`

```

PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `PostingWriter`

```

PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `payload_`

```

void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `pos`

```
module infinity_core:posting_writer.impl;

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `pos_end_`

```
        position_list_encoder_->Dump(file_writer, spill);
        term_meta.pos_end_ = file_writer->TotalWrittenBytes();
    }
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `pos_start_`

```
    if (position_list_encoder_) {
        term_meta.pos_start_ = file_writer->TotalWrittenBytes();
        position_list_encoder_->Dump(file_writer, s...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `pos_t`

```

void PostingWriter::AddPosition(pos_t pos) {
    doc_list_encoder_->AddPosition();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `position_list_decoder`

```
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
import :inmem_doc_list_decoder;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `position_list_encoder`

```
import :inmem_doc_list_decoder;
import :position_list_encoder;
import :posting_list_format;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `position_list_encoder_`

```
    if (posting_format.GetOption().HasPositionList()) {
        position_list_encoder_ = new PositionListEncoder(posting_format.GetOption(), posting_f...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `posting_decoder`

```
import :doc_list_encoder;
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `posting_format`

```

PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `posting_format_`

```
PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_l...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `posting_list_format`

```
import :position_list_encoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `posting_writer`

```
module infinity_core:posting_writer.impl;

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## R

### `return`

```

u32 PostingWriter::GetDF() const { return doc_list_encoder_->GetDF(); }

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## S

### `SetCurrentTF`

```

void PostingWriter::SetCurrentTF(tf_t tf) { doc_list_encoder_->SetCurrentTF(tf); }

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `SetDocListDecoder`

```
    InMemDocListDecoder *doc_list_decoder = doc_list_encoder_->GetInMemDocListDecoder();
    posting_decoder->SetDocListDecoder(doc_list_decoder);

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `SetPositionListDecoder`

```
        InMemPositionListDecoder *position_list_decoder = position_list_encoder_->GetInMemPositionListDecoder();
        posting_decoder->SetPositionL...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `shared_ptr`

```

void PostingWriter::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill) {
    term_meta.doc_freq_ = GetDF();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `size`

```
MemUsageChange PostingWriter::GetSizeChange() {
    size_t size = doc_list_encoder_->GetSizeInBytes() + position_list_encoder_->GetSizeInBytes();
    ...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `size_t`

```
MemUsageChange PostingWriter::GetSizeChange() {
    size_t size = doc_list_encoder_->GetSizeInBytes() + position_list_encoder_->GetSizeInBytes();
    ...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `spill`

```

void PostingWriter::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill) {
    term_meta.doc_freq_ = GetDF();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `std`

```

void PostingWriter::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill) {
    term_meta.doc_freq_ = GetDF();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## T

### `TermMeta`

```

void PostingWriter::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill) {
    term_meta.doc_freq_ = GetDF();
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `TotalWrittenBytes`

```
    term_meta.payload_ = 0;
    term_meta.doc_start_ = file_writer->TotalWrittenBytes();
    doc_list_encoder_->Dump(file_writer, spill);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `term_meta`

```
import :index_defines;
import :term_meta;
import :vector_with_lock;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `tf_t`

```

tf_t PostingWriter::GetCurrentTF() const { return doc_list_encoder_->GetCurrentTF(); }

```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `total_tf_`

```
    term_meta.doc_freq_ = GetDF();
    term_meta.total_tf_ = GetTotalTF();
    term_meta.payload_ = 0;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `true`

```
    if (size >= last_size) {
        return MemUsageChange{true, size - last_size};
    } else {
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## U

### `u32`

```

PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


## V

### `VectorWithLock`

```

PostingWriter::PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths)
    : posting_format_(posting_format), column_...
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `vector_with_lock`

```
import :term_meta;
import :vector_with_lock;
import :mem_usage_change;
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)

### `void`

```

void PostingWriter::EndDocument(docid_t doc_id, docpayload_t doc_payload) {
    u32 doc_len = GetDocColumnLength(doc_id);
```

[↑ Back to docs](posting_writer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
