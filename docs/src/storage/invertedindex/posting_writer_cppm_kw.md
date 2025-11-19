# Keywords Index: posting_writer.cppm

**Source:** `src/storage/invertedindex/posting_writer.cppm`
**Total Keywords:** 80

---


## A

### `AddPosition`

```

    void AddPosition(pos_t pos);

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## B

### `bool`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill = false);

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## C

### `CreateInMemPostingDecoder`

```

    InMemPostingDecoder *CreateInMemPostingDecoder() const;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `class`

```
namespace infinity {
export class PostingWriter {
public:
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `column`

```
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `column_lengths`

```
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `column_lengths_`

```

    u32 GetDocColumnLength(docid_t doc_id) { return column_lengths_.Get(doc_id); }

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `const`

```
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## D

### `DocListEncoder`

```
    const PostingFormat &posting_format_;
    DocListEncoder *doc_list_encoder_{nullptr};
    PositionListEncoder *position_list_encoder_{nullptr};
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `Dump`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill = false);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `doc_id`

```

    void EndDocument(docid_t doc_id, docpayload_t doc_payload);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `doc_list_encoder`

```
import :file_reader;
import :doc_list_encoder;
import :inmem_posting_decoder;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `doc_list_encoder_`

```
    const PostingFormat &posting_format_;
    DocListEncoder *doc_list_encoder_{nullptr};
    PositionListEncoder *position_list_encoder_{nullptr};
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `doc_payload`

```

    void EndDocument(docid_t doc_id, docpayload_t doc_payload);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `docid_t`

```

    void EndDocument(docid_t doc_id, docpayload_t doc_payload);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `docpayload_t`

```

    void EndDocument(docid_t doc_id, docpayload_t doc_payload);

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## E

### `EndDocument`

```

    void EndDocument(docid_t doc_id, docpayload_t doc_payload);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `EndSegment`

```

    void EndSegment();

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `export`

```
export module infinity_core:posting_writer;

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## F

### `FileReader`

```

    void Load(const std::shared_ptr<FileReader> &file_reader);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `FileWriter`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill = false);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `false`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill = false);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :doc_list_encoder;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `file_writer`

```

import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `for`

```
import :position_list_encoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `function`

```

export using PostingWriterProvider = std::function<std::shared_ptr<PostingWriter>(const std::string &)>;

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## G

### `Get`

```

    u32 GetTotalTF() const;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `GetCurrentTF`

```

    tf_t GetCurrentTF() const;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `GetDF`

```

    u32 GetDF() const;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `GetDocColumnLength`

```

    u32 GetDocColumnLength(docid_t doc_id) { return column_lengths_.Get(doc_id); }

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `GetDumpLength`

```

    u32 GetDumpLength();

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `GetLastDocPayload`

```

    docpayload_t GetLastDocPayload() const { return 0; };

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `GetSizeChange`

```

    MemUsageChange GetSizeChange();

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `GetTotalTF`

```

    u32 GetTotalTF() const;

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## I

### `InMemPostingDecoder`

```

    InMemPostingDecoder *CreateInMemPostingDecoder() const;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `import`

```

import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;
import :term_meta;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `infinity`

```
export module infinity_core:posting_writer;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:posting_writer;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `info`

```
    PositionListEncoder *position_list_encoder_{nullptr};
    // for column length info
    VectorWithLock<u32> &column_lengths_;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `inmem_posting_decoder`

```
import :doc_list_encoder;
import :inmem_posting_decoder;
import :position_list_encoder;
```

[↑ Back to docs](posting_writer_cppm_docs.md)


## L

### `Load`

```

    void Load(const std::shared_ptr<FileReader> &file_reader);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `last_size_`

```
    // for memory tracing
    size_t last_size_{0};
    const PostingFormat &posting_format_;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `length`

```
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## M

### `MemUsageChange`

```

    MemUsageChange GetSizeChange();

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `mem_usage_change`

```
import :vector_with_lock;
import :mem_usage_change;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `memory`

```
private:
    // for memory tracing
    size_t last_size_{0};
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `module`

```
export module infinity_core:posting_writer;

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class PostingWriter {
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `nullptr`

```
    const PostingFormat &posting_format_;
    DocListEncoder *doc_list_encoder_{nullptr};
    PositionListEncoder *position_list_encoder_{nullptr};
```

[↑ Back to docs](posting_writer_cppm_docs.md)


## P

### `PositionListEncoder`

```
    DocListEncoder *doc_list_encoder_{nullptr};
    PositionListEncoder *position_list_encoder_{nullptr};
    // for column length info
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `PostingFormat`

```
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `PostingWriter`

```
namespace infinity {
export class PostingWriter {
public:
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `PostingWriterProvider`

```

export using PostingWriterProvider = std::function<std::shared_ptr<PostingWriter>(const std::string &)>;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `pos`

```
export module infinity_core:posting_writer;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `pos_t`

```

    void AddPosition(pos_t pos);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `position_list_encoder`

```
import :inmem_posting_decoder;
import :position_list_encoder;
import :posting_list_format;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `position_list_encoder_`

```
    DocListEncoder *doc_list_encoder_{nullptr};
    PositionListEncoder *position_list_encoder_{nullptr};
    // for column length info
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `posting_format`

```
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `posting_format_`

```
    size_t last_size_{0};
    const PostingFormat &posting_format_;
    DocListEncoder *doc_list_encoder_{nullptr};
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `posting_list_format`

```
import :position_list_encoder;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `posting_writer`

```
export module infinity_core:posting_writer;

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `private`

```

private:
    // for memory tracing
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `public`

```
export class PostingWriter {
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);
```

[↑ Back to docs](posting_writer_cppm_docs.md)


## R

### `return`

```

    docpayload_t GetLastDocPayload() const { return 0; };

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## S

### `SetCurrentTF`

```

    void SetCurrentTF(tf_t tf);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `shared_ptr`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill = false);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `size_t`

```
    // for memory tracing
    size_t last_size_{0};
    const PostingFormat &posting_format_;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `spill`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill = false);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `std`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill = false);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `string`

```

export using PostingWriterProvider = std::function<std::shared_ptr<PostingWriter>(const std::string &)>;

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## T

### `TermMeta`

```

    void Dump(const std::shared_ptr<FileWriter> &file_writer, TermMeta &term_meta, bool spill = false);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `term_meta`

```
import :index_defines;
import :term_meta;
import :vector_with_lock;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `tf_t`

```

    void SetCurrentTF(tf_t tf);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `tracing`

```
private:
    // for memory tracing
    size_t last_size_{0};
```

[↑ Back to docs](posting_writer_cppm_docs.md)


## U

### `u32`

```
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `using`

```

export using PostingWriterProvider = std::function<std::shared_ptr<PostingWriter>(const std::string &)>;

```

[↑ Back to docs](posting_writer_cppm_docs.md)


## V

### `VectorWithLock`

```
public:
    PostingWriter(const PostingFormat &posting_format, VectorWithLock<u32> &column_lengths);

```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `vector_with_lock`

```
import :term_meta;
import :vector_with_lock;
import :mem_usage_change;
```

[↑ Back to docs](posting_writer_cppm_docs.md)

### `void`

```

    void AddPosition(pos_t pos);

```

[↑ Back to docs](posting_writer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
