# Keywords Index: doc_list_encoder.cppm

**Source:** `src/storage/invertedindex/format/doc_list_encoder.cppm`
**Total Keywords:** 88

---


## A

### `AddDocument`

```
private:
    void AddDocument(docid_t doc_id, docpayload_t doc_payload, tf_t tf, u32 doc_len);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `AddPosition`

```

    void AddPosition();

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `AddSkipListItem`

```

    void AddSkipListItem(u32 item_size);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `and`

```

    mutable std::shared_mutex rw_mutex_; // Protect df_ and doc_skiplist_writer_
    df_t df_;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## B

### `block`

```
    tf_t total_tf_;
    // for skip list block
    tf_t block_max_tf_ = 0;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `block_max_percentage_`

```
    tf_t block_max_tf_ = 0;
    float block_max_percentage_ = 0.0f;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `block_max_tf_`

```
    // for skip list block
    tf_t block_max_tf_ = 0;
    float block_max_percentage_ = 0.0f;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `bool`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## C

### `class`

```

export class DocListEncoder {
public:
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `const`

```
public:
    DocListEncoder(const DocListFormat *doc_list_format);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `current_tf_`

```

    u32 GetCurrentTF() const { return current_tf_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## D

### `DocListEncoder`

```

export class DocListEncoder {
public:
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `DocListFormat`

```
public:
    DocListEncoder(const DocListFormat *doc_list_format);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `Dump`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `df_`

```

    u32 GetDF() const { return df_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `df_t`

```
    mutable std::shared_mutex rw_mutex_; // Protect df_ and doc_skiplist_writer_
    df_t df_;
    std::shared_ptr<SkipListWriter> doc_skiplist_writer...
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_id`

```

    u32 GetLastDocID() const { return last_doc_id_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_len`

```

    void EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_list_buffer_`

```

    PostingByteSlice *GetDocListBuffer() { return &doc_list_buffer_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_list_encoder`

```
export module infinity_core:doc_list_encoder;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_list_format`

```
import :index_defines;
import :doc_list_format_option;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_list_format_`

```
import :index_defines;
import :doc_list_format_option;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_list_format_option`

```
import :index_defines;
import :doc_list_format_option;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_payload`

```

    u16 GetLastDocPayload() const { return last_doc_payload_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `doc_skiplist_writer_`

```

    inline size_t GetSizeInBytes() const { return doc_list_buffer_.GetSizeInBytes() + doc_skiplist_writer_->GetSizeInBytes(); }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `docid_t`

```

    void EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `docpayload_t`

```

    void EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## E

### `EndDocument`

```

    void EndDocument(docid_t doc_id, u32 doc_len, docpayload_t doc_payload);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `export`

```
export module infinity_core:doc_list_encoder;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## F

### `FileReader`

```

    void Load(const std::shared_ptr<FileReader> &file);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `FileWriter`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `Flush`

```

    void Flush();

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `FlushDocListBuffer`

```

    void FlushDocListBuffer();

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `false`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `file`

```

import :file_writer;
import :file_reader;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :posting_byte_slice;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `file_writer`

```

import :file_writer;
import :file_reader;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `float`

```
    tf_t block_max_tf_ = 0;
    float block_max_percentage_ = 0.0f;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `for`

```
import :index_defines;
import :doc_list_format_option;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `friend`

```

    friend class InMemDocListDecoderTest;
};
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## G

### `GetCurrentTF`

```

    u32 GetCurrentTF() const { return current_tf_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetDF`

```

    u32 GetDF() const { return df_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetDocListBuffer`

```

    PostingByteSlice *GetDocListBuffer() { return &doc_list_buffer_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetDocSkipListWriter`

```

    std::shared_ptr<SkipListWriter> GetDocSkipListWriter();

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetDumpLength`

```

    u32 GetDumpLength();

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetInMemDocListDecoder`

```

    InMemDocListDecoder *GetInMemDocListDecoder() const;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetLastDocID`

```

    u32 GetLastDocID() const { return last_doc_id_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetLastDocPayload`

```

    u16 GetLastDocPayload() const { return last_doc_payload_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetSizeInBytes`

```

    inline size_t GetSizeInBytes() const { return doc_list_buffer_.GetSizeInBytes() + doc_skiplist_writer_->GetSizeInBytes(); }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `GetTotalTF`

```

    u32 GetTotalTF() const { return total_tf_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## I

### `InMemDocListDecoder`

```

    InMemDocListDecoder *GetInMemDocListDecoder() const;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `InMemDocListDecoderTest`

```

    friend class InMemDocListDecoderTest;
};
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `import`

```

import :file_writer;
import :file_reader;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `index_defines`

```
import :inmem_doc_list_decoder;
import :index_defines;
import :doc_list_format_option;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:doc_list_encoder;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:doc_list_encoder;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `inline`

```

    inline size_t GetSizeInBytes() const { return doc_list_buffer_.GetSizeInBytes() + doc_skiplist_writer_->GetSizeInBytes(); }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `inmem_doc_list_decoder`

```
import :skiplist_writer;
import :inmem_doc_list_decoder;
import :index_defines;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `item_size`

```

    void AddSkipListItem(u32 item_size);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## L

### `Load`

```

    void Load(const std::shared_ptr<FileReader> &file);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `last_doc_id_`

```

    u32 GetLastDocID() const { return last_doc_id_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `last_doc_payload_`

```

    u16 GetLastDocPayload() const { return last_doc_payload_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `list`

```
export module infinity_core:doc_list_encoder;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## M

### `module`

```
export module infinity_core:doc_list_encoder;

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `mutable`

```

    mutable std::shared_mutex rw_mutex_; // Protect df_ and doc_skiplist_writer_
    df_t df_;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## O

### `own_doc_list_format_`

```
    PostingByteSlice doc_list_buffer_;
    bool own_doc_list_format_;
    const DocListFormat *doc_list_format_;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## P

### `PostingByteSlice`

```

    PostingByteSlice *GetDocListBuffer() { return &doc_list_buffer_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `Protect`

```

    mutable std::shared_mutex rw_mutex_; // Protect df_ and doc_skiplist_writer_
    df_t df_;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `posting_byte_slice`

```
import :file_reader;
import :posting_byte_slice;
import :skiplist_writer;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `private`

```

private:
    void AddDocument(docid_t doc_id, docpayload_t doc_payload, tf_t tf, u32 doc_len);
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `public`

```
export class DocListEncoder {
public:
    DocListEncoder(const DocListFormat *doc_list_format);
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## R

### `return`

```

    u32 GetCurrentTF() const { return current_tf_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `rw_mutex_`

```

    mutable std::shared_mutex rw_mutex_; // Protect df_ and doc_skiplist_writer_
    df_t df_;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## S

### `SetCurrentTF`

```

    void SetCurrentTF(tf_t tf) {
        current_tf_ = tf;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `SkipListWriter`

```

    std::shared_ptr<SkipListWriter> GetDocSkipListWriter();

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `shared_mutex`

```

    mutable std::shared_mutex rw_mutex_; // Protect df_ and doc_skiplist_writer_
    df_t df_;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `shared_ptr`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `size_t`

```

    inline size_t GetSizeInBytes() const { return doc_list_buffer_.GetSizeInBytes() + doc_skiplist_writer_->GetSizeInBytes(); }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `skip`

```
import :posting_byte_slice;
import :skiplist_writer;
import :inmem_doc_list_decoder;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `skiplist_writer`

```
import :posting_byte_slice;
import :skiplist_writer;
import :inmem_doc_list_decoder;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `spill`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `std`

```

    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## T

### `tf_t`

```

    void SetCurrentTF(tf_t tf) {
        current_tf_ = tf;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `total_tf_`

```

    u32 GetTotalTF() const { return total_tf_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## U

### `u16`

```

    u16 GetLastDocPayload() const { return last_doc_payload_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)

### `u32`

```

    u32 GetCurrentTF() const { return current_tf_; }

```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


## V

### `void`

```

    void SetCurrentTF(tf_t tf) {
        current_tf_ = tf;
```

[↑ Back to docs](doc_list_encoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
