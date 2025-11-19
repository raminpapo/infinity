# Keywords Index: term_meta.cppm

**Source:** `src/storage/invertedindex/format/term_meta.cppm`
**Total Keywords:** 66

---


## B

### `ByteSliceReader`

```

    void Load(ByteSliceReader *byte_slice_reader, TermMeta &term_meta) const;
    void Load(const std::shared_ptr<FileReader> &reader, TermMeta &term...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `bool`

```

    bool operator==(const TermMeta &term_meta) const {
        return (doc_freq_ == term_meta.doc_freq_) && (total_tf_ == term_meta.total_tf_) && (pa...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `byte_slice_reader`

```

import :byte_slice_reader;
import :file_reader;
```

[↑ Back to docs](term_meta_cppm_docs.md)


## C

### `CalculateStoreSize`

```

    u32 CalculateStoreSize(const TermMeta &term_meta) const;
    void Dump(const std::shared_ptr<FileWriter> &file, const TermMeta &term_meta) const;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `class`

```

export class TermMetaLoader {
public:
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `const`

```

    TermMeta(const TermMeta &term_meta) : doc_freq_(term_meta.doc_freq_), total_tf_(term_meta.total_tf_), payload_(term_meta.payload_) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)


## D

### `Dump`

```

export class TermMetaDumper {
public:
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `data_cursor`

```
    void Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_meta) const;
    void Load(u8 *&data_cursor, size_t &left_size, TermMeta &term...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `df_t`

```

    TermMeta(df_t df, tf_t total_tf, termpayload_t payload = 0) : doc_freq_(df), total_tf_(total_tf), payload_(payload) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `doc_freq_`

```
export struct TermMeta {
    TermMeta() : doc_freq_(0), total_tf_(0), payload_(0) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `doc_start_`

```
        payload_ = 0;
        doc_start_ = pos_start_ = 0;
    }
```

[↑ Back to docs](term_meta_cppm_docs.md)


## E

### `explicit`

```
public:
    explicit TermMetaDumper(const PostingFormatOption &option) : option_(option) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `export`

```
export module infinity_core:term_meta;

```

[↑ Back to docs](term_meta_cppm_docs.md)


## F

### `FileReader`

```
    void Load(ByteSliceReader *byte_slice_reader, TermMeta &term_meta) const;
    void Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `FileWriter`

```
    u32 CalculateStoreSize(const TermMeta &term_meta) const;
    void Dump(const std::shared_ptr<FileWriter> &file, const TermMeta &term_meta) const;

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `file`

```
import :byte_slice_reader;
import :file_reader;
import :file_writer;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `file_reader`

```
import :byte_slice_reader;
import :file_reader;
import :file_writer;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `file_writer`

```
import :file_reader;
import :file_writer;
import :posting_list_format;
```

[↑ Back to docs](term_meta_cppm_docs.md)


## G

### `GetDocFreq`

```

    df_t GetDocFreq() const { return doc_freq_; }
    tf_t GetTotalTermFreq() const { return total_tf_; }
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `GetPayload`

```
    tf_t GetTotalTermFreq() const { return total_tf_; }
    termpayload_t GetPayload() const { return payload_; }

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `GetTotalTermFreq`

```
    df_t GetDocFreq() const { return doc_freq_; }
    tf_t GetTotalTermFreq() const { return total_tf_; }
    termpayload_t GetPayload() const { retur...
```

[↑ Back to docs](term_meta_cppm_docs.md)


## I

### `import`

```

import :byte_slice_reader;
import :file_reader;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `index_defines`

```
import :posting_list_format;
import :index_defines;

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `infinity`

```
export module infinity_core:term_meta;

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:term_meta;

```

[↑ Back to docs](term_meta_cppm_docs.md)


## L

### `Load`

```

export class TermMetaLoader {
public:
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `left_size`

```
    void Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_meta) const;
    void Load(u8 *&data_cursor, size_t &left_size, TermMeta &term...
```

[↑ Back to docs](term_meta_cppm_docs.md)


## M

### `MaxStoreSize`

```
    // ReadVUInt32 + ReadVUInt32 + sizeof(payload)
    static size_t MaxStoreSize() { return sizeof(u32) + 1 + sizeof(u32) + 1 + sizeof(termpayload_t)...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `module`

```
export module infinity_core:term_meta;

```

[↑ Back to docs](term_meta_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](term_meta_cppm_docs.md)


## O

### `operator`

```

    TermMeta &operator=(const TermMeta &term_meta) {
        doc_freq_ = term_meta.doc_freq_;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `option`

```
public:
    TermMetaLoader(const PostingFormatOption &option);

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `option_`

```
private:
    PostingFormatOption option_;
};
```

[↑ Back to docs](term_meta_cppm_docs.md)


## P

### `PostingFormatOption`

```
public:
    TermMetaLoader(const PostingFormatOption &option);

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `payload`

```
export struct TermMeta {
    TermMeta() : doc_freq_(0), total_tf_(0), payload_(0) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `payload_`

```
export struct TermMeta {
    TermMeta() : doc_freq_(0), total_tf_(0), payload_(0) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `pos_end_`

```
    u64 pos_start_ = 0;
    u64 pos_end_ = 0;
};
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `pos_start_`

```
        payload_ = 0;
        doc_start_ = pos_start_ = 0;
    }
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `posting_list_format`

```
import :file_writer;
import :posting_list_format;
import :index_defines;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `private`

```

private:
    PostingFormatOption option_;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `public`

```
export class TermMetaLoader {
public:
    TermMetaLoader(const PostingFormatOption &option);
```

[↑ Back to docs](term_meta_cppm_docs.md)


## R

### `ReadVUInt32`

```

    // ReadVUInt32 + ReadVUInt32 + sizeof(payload)
    static size_t MaxStoreSize() { return sizeof(u32) + 1 + sizeof(u32) + 1 + sizeof(termpayload_t...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `Reset`

```

    void Reset() {
        doc_freq_ = 0;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `reader`

```

import :byte_slice_reader;
import :file_reader;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `return`

```

    df_t GetDocFreq() const { return doc_freq_; }
    tf_t GetTotalTermFreq() const { return total_tf_; }
```

[↑ Back to docs](term_meta_cppm_docs.md)


## S

### `SetDocFreq`

```
    void SetPayload(termpayload_t payload) { payload_ = payload; }
    void SetDocFreq(df_t df) { doc_freq_ = df; }
    void SetTotalTermFreq(tf_t tot...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `SetPayload`

```

    void SetPayload(termpayload_t payload) { payload_ = payload; }
    void SetDocFreq(df_t df) { doc_freq_ = df; }
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `SetTotalTermFreq`

```
    void SetDocFreq(df_t df) { doc_freq_ = df; }
    void SetTotalTermFreq(tf_t total_tf) { total_tf_ = total_tf; }

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `shared_ptr`

```
    void Load(ByteSliceReader *byte_slice_reader, TermMeta &term_meta) const;
    void Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `size_t`

```
    void Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_meta) const;
    void Load(u8 *&data_cursor, size_t &left_size, TermMeta &term...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `sizeof`

```

    // ReadVUInt32 + ReadVUInt32 + sizeof(payload)
    static size_t MaxStoreSize() { return sizeof(u32) + 1 + sizeof(u32) + 1 + sizeof(termpayload_t...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `static`

```
    // ReadVUInt32 + ReadVUInt32 + sizeof(payload)
    static size_t MaxStoreSize() { return sizeof(u32) + 1 + sizeof(u32) + 1 + sizeof(termpayload_t)...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `std`

```
    void Load(ByteSliceReader *byte_slice_reader, TermMeta &term_meta) const;
    void Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_...
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `struct`

```

export struct TermMeta {
    TermMeta() : doc_freq_(0), total_tf_(0), payload_(0) {}
```

[↑ Back to docs](term_meta_cppm_docs.md)


## T

### `TermMeta`

```

export struct TermMeta {
    TermMeta() : doc_freq_(0), total_tf_(0), payload_(0) {}
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `TermMetaDumper`

```

export class TermMetaDumper {
public:
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `TermMetaLoader`

```

export class TermMetaLoader {
public:
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `term_meta`

```
export module infinity_core:term_meta;

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `termpayload_t`

```

    TermMeta(df_t df, tf_t total_tf, termpayload_t payload = 0) : doc_freq_(df), total_tf_(total_tf), payload_(payload) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `tf_t`

```

    TermMeta(df_t df, tf_t total_tf, termpayload_t payload = 0) : doc_freq_(df), total_tf_(total_tf), payload_(payload) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `this`

```
        payload_ = term_meta.payload_;
        return (*this);
    }
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `total_tf`

```
export struct TermMeta {
    TermMeta() : doc_freq_(0), total_tf_(0), payload_(0) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)

### `total_tf_`

```
export struct TermMeta {
    TermMeta() : doc_freq_(0), total_tf_(0), payload_(0) {}

```

[↑ Back to docs](term_meta_cppm_docs.md)


## U

### `u32`

```

    u32 CalculateStoreSize(const TermMeta &term_meta) const;
    void Dump(const std::shared_ptr<FileWriter> &file, const TermMeta &term_meta) const;
```

[↑ Back to docs](term_meta_cppm_docs.md)

### `u64`

```
    termpayload_t payload_;
    u64 doc_start_ = 0;
    u64 pos_start_ = 0;
```

[↑ Back to docs](term_meta_cppm_docs.md)


## V

### `void`

```

    void SetPayload(termpayload_t payload) { payload_ = payload; }
    void SetDocFreq(df_t df) { doc_freq_ = df; }
```

[↑ Back to docs](term_meta_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
