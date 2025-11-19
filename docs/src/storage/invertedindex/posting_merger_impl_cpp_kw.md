# Keywords Index: posting_merger_impl.cpp

**Source:** `src/storage/invertedindex/posting_merger_impl.cpp`
**Total Keywords:** 130

---


## A

### `AddPosition`

```
                pos += pos_buf_[pos_buf_cursor_];
                posting_writer->AddPosition(pos);
            }
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `already`

```
void PostingMerger::Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid) {
    // segment_term_posting...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## B

### `base_doc_id`

```
public:
    SortedPosting(const PostingFormatOption &format_option, docid_t base_doc_id, PostingDecoder *posting_decoder)
        : format_option_(for...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `base_doc_id_`

```
    SortedPosting(const PostingFormatOption &format_option, docid_t base_doc_id, PostingDecoder *posting_decoder)
        : format_option_(format_opti...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `base_row_id`

```
void PostingMerger::Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid) {
    // segment_term_posting...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `bool`

```

    bool End() const { return posting_decoder_ == nullptr; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `break`

```
                if (pos_count_in_buf_ == 0) {
                    break;
                }
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## C

### `CurrentDoc`

```

    docid_t CurrentDoc() const { return doc_id_; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `class`

```

class DocMerger {
public:
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `column`

```
import :term_meta;
import :column_index_iterator;
import :segment_term_posting;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `column_index_iterator`

```
import :term_meta;
import :column_index_iterator;
import :segment_term_posting;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `column_length_array`

```
public:
    PostingDumper(const PostingFormat &posting_format, VectorWithLock<u32> &column_length_array) : column_lengths_(column_length_array) {
    ...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `column_lengths_`

```
public:
    PostingDumper(const PostingFormat &posting_format, VectorWithLock<u32> &column_length_array) : column_lengths_(column_length_array) {
    ...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `const`

```
public:
    DocMerger(const PostingFormatOption &format_option, PostingDecoder *posting_decoder)
        : format_option_(format_option), posting_deco...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `current_doc_id_`

```
        if (ret) {
            current_doc_id_ = doc_merger_.CurrentDoc();
        }
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## D

### `DecodeDocList`

```
        doc_buffer_cursor_ = 0;
        doc_count_in_buf_ = posting_decoder_->DecodeDocList(doc_id_buf_, tf_list_buf_, doc_payload_buf_, MAX_DOC_PER_R...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `DecodePosList`

```
                pos_buf_cursor_ = 0;
                pos_count_in_buf_ = posting_decoder_->DecodePosList(pos_buf_, MAX_POS_PER_RECORD);
              ...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `DocMerger`

```

class DocMerger {
public:
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `Dump`

```

class PostingDumper {
public:
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `decoder`

```
import :doc_list_encoder;
import :inmem_posting_decoder;
import :position_list_encoder;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_buffer_cursor_`

```
    u32 doc_count_in_buf_{0};
    u32 doc_buffer_cursor_{0};
    u32 last_doc_buf_cursor_{0};
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_count_in_buf_`

```

    u32 doc_count_in_buf_{0};
    u32 doc_buffer_cursor_{0};
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_id`

```

    docid_t CurrentDoc() const { return doc_id_; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_id_`

```

    docid_t CurrentDoc() const { return doc_id_; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_id_buf_`

```
private:
    docid_t doc_id_buf_[MAX_DOC_PER_RECORD];
    tf_t tf_list_buf_[MAX_DOC_PER_RECORD];
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_list_encoder`

```
import :file_writer;
import :doc_list_encoder;
import :inmem_posting_decoder;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_merger_`

```
    SortedPosting(const PostingFormatOption &format_option, docid_t base_doc_id, PostingDecoder *posting_decoder)
        : format_option_(format_opti...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_payload`

```
    tf_t tf_list_buf_[MAX_DOC_PER_RECORD];
    docpayload_t doc_payload_buf_[MAX_DOC_PER_RECORD];
    pos_t pos_buf_[MAX_POS_PER_RECORD];
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `doc_payload_buf_`

```
    tf_t tf_list_buf_[MAX_DOC_PER_RECORD];
    docpayload_t doc_payload_buf_[MAX_DOC_PER_RECORD];
    pos_t pos_buf_[MAX_POS_PER_RECORD];
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `docid_t`

```

    docid_t CurrentDoc() const { return doc_id_; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `docpayload_t`

```
    tf_t tf_list_buf_[MAX_DOC_PER_RECORD];
    docpayload_t doc_payload_buf_[MAX_DOC_PER_RECORD];
    pos_t pos_buf_[MAX_POS_PER_RECORD];
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## E

### `End`

```

    bool End() const { return posting_decoder_ == nullptr; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `EndDocument`

```
        docpayload_t doc_payload = doc_payload_buf_[last_doc_buf_cursor_];
        posting_writer->EndDocument(doc_id, doc_payload);
    }
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `EndSegment`

```

    void EndSegment() { posting_writer_->EndSegment(); }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## F

### `FileWriter`

```

void PostingMerger::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta) {
    posting_dumper_->GetPostingWriter()->Dump(file_wr...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `false`

```
    if (!posting_decoder_)
        return false;
    if (doc_buffer_cursor_ == doc_count_in_buf_) {
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `file_writer`

```
import :posting_merger;
import :file_writer;
import :doc_list_encoder;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `flag`

```

PostingMerger::PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array)
    : posting_format_(PostingFormatOption(flag)), column_le...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `for`

```
import :position_list_encoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `format_option`

```
public:
    DocMerger(const PostingFormatOption &format_option, PostingDecoder *posting_decoder)
        : format_option_(format_option), posting_deco...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `format_option_`

```
    DocMerger(const PostingFormatOption &format_option, PostingDecoder *posting_decoder)
        : format_option_(format_option), posting_decoder_(pos...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## G

### `GetBeginRowID`

```
        SegmentTermPosting *term_posting = segment_term_postings[i];
        RowID base_row_id = term_posting->GetBeginRowID();
        u32 base_doc_i...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `GetDF`

```

    u32 GetDF() const { return posting_writer_->GetDF(); }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `GetDumpLength`

```

    u64 GetPostingLength() const { return posting_writer_->GetDumpLength(); }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `GetOption`

```
        PostingDecoder *decoder = term_posting->GetPostingDecoder();
        SortedPosting sorted_posting(posting_format_.GetOption(), base_doc_id, de...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `GetPostingDecoder`

```
        u32 base_doc_id = base_row_id - merge_base_rowid;
        PostingDecoder *decoder = term_posting->GetPostingDecoder();
        SortedPosting s...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `GetPostingLength`

```

    u64 GetPostingLength() const { return posting_writer_->GetDumpLength(); }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `GetPostingWriter`

```

    std::shared_ptr<PostingWriter> GetPostingWriter() { return posting_writer_; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `GetTotalTF`

```

    u32 GetTotalTF() const { return posting_writer_->GetTotalTF(); }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `get`

```
        std::shared_ptr<PostingWriter> posting_writer = pos_dumper->GetPostingWriter();
        doc_merger_.Merge(base_doc_id_ + current_doc_id_, post...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## H

### `HasNext`

```

    bool HasNext();

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `HasPositionList`

```
    if (doc_id != INVALID_DOCID) {
        if (format_option_.HasTermFrequency() && !format_option_.HasPositionList()) {
            posting_writer->S...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `HasTermFrequency`

```
    if (doc_id != INVALID_DOCID) {
        if (format_option_.HasTermFrequency() && !format_option_.HasPositionList()) {
            posting_writer->S...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `HasTfList`

```

        if (format_option_.HasTfList() && tf >= tf_list_buf_[last_doc_buf_cursor_]) {
            break;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## I

### `INVALID_DOCID`

```
    tf_t tf = MergePosition(doc_id, posting_writer);
    if (doc_id != INVALID_DOCID) {
        if (format_option_.HasTermFrequency() && !format_optio...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `impl`

```
module infinity_core:posting_merger.impl;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `import`

```

import :posting_merger;
import :file_writer;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;
import :posting_writer;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:posting_merger.impl;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:posting_merger.impl;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `info`

```
    std::shared_ptr<PostingWriter> posting_writer_;
    // for column length info
    VectorWithLock<u32> &column_lengths_;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `inmem_posting_decoder`

```
import :doc_list_encoder;
import :inmem_posting_decoder;
import :position_list_encoder;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## L

### `last_doc_buf_cursor_`

```
    u32 doc_buffer_cursor_{0};
    u32 last_doc_buf_cursor_{0};
    docid_t doc_id_{0};
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `length`

```
public:
    PostingDumper(const PostingFormat &posting_format, VectorWithLock<u32> &column_length_array) : column_lengths_(column_length_array) {
    ...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```
private:
    docid_t doc_id_buf_[MAX_DOC_PER_RECORD];
    tf_t tf_list_buf_[MAX_DOC_PER_RECORD];
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `MAX_POS_PER_RECORD`

```
    docpayload_t doc_payload_buf_[MAX_DOC_PER_RECORD];
    pos_t pos_buf_[MAX_POS_PER_RECORD];

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `Merge`

```

class DocMerger {
public:
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `MergePosition`

```

    tf_t MergePosition(docid_t doc_id, PostingWriter *posting_writer);

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `make_shared`

```
    PostingDumper(const PostingFormat &posting_format, VectorWithLock<u32> &column_length_array) : column_lengths_(column_length_array) {
        post...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `merge_base_rowid`

```

void PostingMerger::Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid) {
    // segment_term_postin...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `module`

```
module infinity_core:posting_merger.impl;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## N

### `Next`

```

    bool HasNext();

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `nullptr`

```

    bool End() const { return posting_decoder_ == nullptr; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## O

### `optionflag_t`

```

PostingMerger::PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array)
    : posting_format_(PostingFormatOption(flag)), column_le...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## P

### `PostingDecoder`

```
public:
    DocMerger(const PostingFormatOption &format_option, PostingDecoder *posting_decoder)
        : format_option_(format_option), posting_deco...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `PostingDumper`

```

class PostingDumper {
public:
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `PostingFormat`

```
public:
    DocMerger(const PostingFormatOption &format_option, PostingDecoder *posting_decoder)
        : format_option_(format_option), posting_deco...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `PostingFormatOption`

```
public:
    DocMerger(const PostingFormatOption &format_option, PostingDecoder *posting_decoder)
        : format_option_(format_option), posting_deco...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `PostingMerger`

```

PostingMerger::PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array)
    : posting_format_(PostingFormatOption(flag)), column_le...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `PostingWriter`

```

    void Merge(docid_t doc_id, PostingWriter *posting_writer);

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `pos`

```
module infinity_core:posting_merger.impl;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `pos_buf_`

```
    docpayload_t doc_payload_buf_[MAX_DOC_PER_RECORD];
    pos_t pos_buf_[MAX_POS_PER_RECORD];

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `pos_buf_cursor_`

```
    u32 pos_count_in_buf_{0};
    u32 pos_buf_cursor_{0};
    u32 pos_index_{0};
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `pos_count_in_buf_`

```

    u32 pos_count_in_buf_{0};
    u32 pos_buf_cursor_{0};
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `pos_dumper`

```

    void Merge(const std::shared_ptr<PostingDumper> &pos_dumper) {
        if (current_doc_id_ == INVALID_DOCID) {
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `pos_index_`

```
    u32 pos_buf_cursor_{0};
    u32 pos_index_{0};

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `pos_t`

```
    docpayload_t doc_payload_buf_[MAX_DOC_PER_RECORD];
    pos_t pos_buf_[MAX_POS_PER_RECORD];

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `position_list_encoder`

```
import :inmem_posting_decoder;
import :position_list_encoder;
import :posting_list_format;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_decoder`

```
import :doc_list_encoder;
import :inmem_posting_decoder;
import :position_list_encoder;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_decoder_`

```
    DocMerger(const PostingFormatOption &format_option, PostingDecoder *posting_decoder)
        : format_option_(format_option), posting_decoder_(pos...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_dumper_`

```
    : posting_format_(PostingFormatOption(flag)), column_lengths_(column_length_array) {
    posting_dumper_ = std::make_shared<PostingDumper>(posting...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_format`

```
public:
    PostingDumper(const PostingFormat &posting_format, VectorWithLock<u32> &column_length_array) : column_lengths_(column_length_array) {
    ...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_format_`

```
PostingMerger::PostingMerger(optionflag_t flag, VectorWithLock<u32> &column_length_array)
    : posting_format_(PostingFormatOption(flag)), column_len...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_list_format`

```
import :position_list_encoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_merger`

```
module infinity_core:posting_merger.impl;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_writer`

```
import :index_defines;
import :posting_writer;
import :vector_with_lock;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `posting_writer_`

```
    PostingDumper(const PostingFormat &posting_format, VectorWithLock<u32> &column_length_array) : column_lengths_(column_length_array) {
        post...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `private`

```

private:
    docid_t doc_id_buf_[MAX_DOC_PER_RECORD];
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `public`

```
class DocMerger {
public:
    DocMerger(const PostingFormatOption &format_option, PostingDecoder *posting_decoder)
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## R

### `RowID`

```

void PostingMerger::Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid) {
    // segment_term_postin...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `ret`

```

    docid_t CurrentDoc() const { return doc_id_; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `return`

```

    docid_t CurrentDoc() const { return doc_id_; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## S

### `SegmentTermPosting`

```

void PostingMerger::Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid) {
    // segment_term_postin...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `SetCurrentTF`

```
        if (format_option_.HasTermFrequency() && !format_option_.HasPositionList()) {
            posting_writer->SetCurrentTF(tf);
        }
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `SortedPosting`

```

class SortedPosting {
public:
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `segment_term_posting`

```
import :column_index_iterator;
import :segment_term_posting;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `segment_term_postings`

```

void PostingMerger::Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid) {
    // segment_term_postin...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `shared_ptr`

```

    std::shared_ptr<PostingWriter> GetPostingWriter() { return posting_writer_; }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `size`

```
    // segment_term_postings is already sorted by base_row_id
    for (u32 i = 0; i < segment_term_postings.size(); ++i) {
        SegmentTermPosting ...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `sorted`

```
void PostingMerger::Merge(const std::vector<SegmentTermPosting *> &segment_term_postings, const RowID &merge_base_rowid) {
    // segment_term_posting...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `sorted_posting`

```
        PostingDecoder *decoder = term_posting->GetPostingDecoder();
        SortedPosting sorted_posting(posting_format_.GetOption(), base_doc_id, de...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `std`

```
    PostingDumper(const PostingFormat &posting_format, VectorWithLock<u32> &column_length_array) : column_lengths_(column_length_array) {
        post...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `string`

```

    void Dump(const std::string &term);

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## T

### `TermMeta`

```

void PostingMerger::Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta) {
    posting_dumper_->GetPostingWriter()->Dump(file_wr...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `term`

```
import :posting_decoder;
import :term_meta;
import :column_index_iterator;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `term_meta`

```
import :posting_decoder;
import :term_meta;
import :column_index_iterator;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `term_posting`

```
import :column_index_iterator;
import :segment_term_posting;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `tf_list_buf_`

```
    docid_t doc_id_buf_[MAX_DOC_PER_RECORD];
    tf_t tf_list_buf_[MAX_DOC_PER_RECORD];
    docpayload_t doc_payload_buf_[MAX_DOC_PER_RECORD];
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `tf_t`

```

    tf_t MergePosition(docid_t doc_id, PostingWriter *posting_writer);

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `true`

```
    pos_t pos = 0;
    while (true) {
        if (format_option_.HasPositionList()) {
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## U

### `u32`

```

    u32 doc_count_in_buf_{0};
    u32 doc_buffer_cursor_{0};
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `u64`

```

    u64 GetPostingLength() const { return posting_writer_->GetDumpLength(); }

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## V

### `VectorWithLock`

```
public:
    PostingDumper(const PostingFormat &posting_format, VectorWithLock<u32> &column_length_array) : column_lengths_(column_length_array) {
    ...
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `vector`

```
import :posting_writer;
import :vector_with_lock;
import :posting_decoder;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `vector_with_lock`

```
import :posting_writer;
import :vector_with_lock;
import :posting_decoder;
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)

### `void`

```

    void Merge(docid_t doc_id, PostingWriter *posting_writer);

```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


## W

### `while`

```
    pos_t pos = 0;
    while (true) {
        if (format_option_.HasPositionList()) {
```

[↑ Back to docs](posting_merger_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
