# Keywords Index: term_meta_impl.cpp

**Source:** `src/storage/invertedindex/format/term_meta_impl.cpp`
**Total Keywords:** 71

---


## A

### `auto`

```
void TermMetaLoader::Load(u8 *&data_cursor, size_t &left_size, TermMeta &term_meta) const {
    auto df = VByteCompressor::DecodeVInt32(data_cursor, (...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## B

### `ByteSliceReader`

```
TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, T...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `byte_slice`

```
import :term_meta;
import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :file_reader;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## C

### `CalculateStoreSize`

```

u32 TermMetaDumper::CalculateStoreSize(const TermMeta &term_meta) const {
    u32 len = VByteCompressor::GetVInt32Length(term_meta.GetDocFreq());
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `char`

```
        termpayload_t payload;
        reader->Read((char *)(&payload), sizeof(payload));
        term_meta.SetPayload(payload);
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `const`

```

TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## D

### `DecodeVInt32`

```
void TermMetaLoader::Load(u8 *&data_cursor, size_t &left_size, TermMeta &term_meta) const {
    auto df = VByteCompressor::DecodeVInt32(data_cursor, (...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `DecodeVInt64`

```
    }
    term_meta.doc_start_ = VByteCompressor::DecodeVInt64(data_cursor, (u32 &)left_size);
    term_meta.pos_start_ = VByteCompressor::DecodeVInt6...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `Dump`

```

u32 TermMetaDumper::CalculateStoreSize(const TermMeta &term_meta) const {
    u32 len = VByteCompressor::GetVInt32Length(term_meta.GetDocFreq());
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `data_cursor`

```

void TermMetaLoader::Load(u8 *&data_cursor, size_t &left_size, TermMeta &term_meta) const {
    auto df = VByteCompressor::DecodeVInt32(data_cursor, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `df_t`

```
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, TermMeta &term_meta) const {
    df_t df = (df_t)byte_slice_reader->ReadVUInt32();
    t...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `doc_start_`

```
    }
    term_meta.doc_start_ = byte_slice_reader->ReadVUInt64();
    term_meta.pos_start_ = byte_slice_reader->ReadVUInt64();
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## E

### `else`

```
        term_meta.SetTotalTermFreq((tf_t)byte_slice_reader->ReadVUInt32());
    } else {
        term_meta.SetTotalTermFreq(df);
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## F

### `FileReader`

```

void TermMetaLoader::Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_meta) const {
    df_t df = (df_t)reader->ReadVInt();
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `FileWriter`

```

void TermMetaDumper::Dump(const std::shared_ptr<FileWriter> &file, const TermMeta &term_meta) const {
    file->WriteVInt(term_meta.GetDocFreq());
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `file`

```
import :byte_slice_reader;
import :file_reader;
import :file_writer;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `file_reader`

```
import :byte_slice_reader;
import :file_reader;
import :file_writer;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `file_writer`

```
import :file_reader;
import :file_writer;
import :posting_list_format;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## G

### `GetDocFreq`

```
u32 TermMetaDumper::CalculateStoreSize(const TermMeta &term_meta) const {
    u32 len = VByteCompressor::GetVInt32Length(term_meta.GetDocFreq());
    ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `GetPayload`

```
    if (option_.HasTermPayload()) {
        termpayload_t payload = term_meta.GetPayload();
        file->Write((char *)(&payload), sizeof(payload));
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `GetTotalTermFreq`

```
    if (option_.HasTermFrequency()) {
        len += VByteCompressor::GetVInt32Length(term_meta.GetTotalTermFreq());
    }
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `GetVInt32Length`

```
u32 TermMetaDumper::CalculateStoreSize(const TermMeta &term_meta) const {
    u32 len = VByteCompressor::GetVInt32Length(term_meta.GetDocFreq());
    ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `GetVInt64Length`

```
    }
    len += VByteCompressor::GetVInt64Length(term_meta.doc_start_);
    len += VByteCompressor::GetVInt64Length(term_meta.pos_start_);
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## H

### `HasTermFrequency`

```
    term_meta.SetDocFreq(df);
    if (option_.HasTermFrequency()) {
        term_meta.SetTotalTermFreq((tf_t)byte_slice_reader->ReadVUInt32());
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `HasTermPayload`

```
    }
    if (option_.HasTermPayload()) {
        termpayload_t payload;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:term_meta.impl;

```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `import`

```

import :term_meta;
import :byte_slice;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `index_defines`

```
import :vbyte_compressor;
import :index_defines;

```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:term_meta.impl;

```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:term_meta.impl;

```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## L

### `Load`

```

TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `left_size`

```

void TermMetaLoader::Load(u8 *&data_cursor, size_t &left_size, TermMeta &term_meta) const {
    auto df = VByteCompressor::DecodeVInt32(data_cursor, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `len`

```
u32 TermMetaDumper::CalculateStoreSize(const TermMeta &term_meta) const {
    u32 len = VByteCompressor::GetVInt32Length(term_meta.GetDocFreq());
    ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## M

### `module`

```
module infinity_core:term_meta.impl;

```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## O

### `option`

```

TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `option_`

```

TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## P

### `PostingFormatOption`

```

TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `payload`

```
    if (option_.HasTermPayload()) {
        termpayload_t payload;
        byte_slice_reader->Read((void *)(&payload), sizeof(payload));
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `pos_end_`

```
    term_meta.pos_start_ = byte_slice_reader->ReadVUInt64();
    term_meta.pos_end_ = byte_slice_reader->ReadVUInt64();
}
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `pos_start_`

```
    term_meta.doc_start_ = byte_slice_reader->ReadVUInt64();
    term_meta.pos_start_ = byte_slice_reader->ReadVUInt64();
    term_meta.pos_end_ = byt...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `posting_list_format`

```
import :file_writer;
import :posting_list_format;
import :vbyte_compressor;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## R

### `Read`

```
TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, T...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `ReadVInt`

```
void TermMetaLoader::Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_meta) const {
    df_t df = (df_t)reader->ReadVInt();
    term_met...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `ReadVLong`

```
    }
    term_meta.doc_start_ = reader->ReadVLong();
    term_meta.pos_start_ = reader->ReadVLong();
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `ReadVUInt32`

```
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, TermMeta &term_meta) const {
    df_t df = (df_t)byte_slice_reader->ReadVUInt32();
    t...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `ReadVUInt64`

```
    }
    term_meta.doc_start_ = byte_slice_reader->ReadVUInt64();
    term_meta.pos_start_ = byte_slice_reader->ReadVUInt64();
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `reader`

```
import :byte_slice;
import :byte_slice_reader;
import :file_reader;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `return`

```
    len += VByteCompressor::GetVInt64Length(term_meta.pos_end_);
    return len;
}
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## S

### `SetDocFreq`

```
    df_t df = (df_t)byte_slice_reader->ReadVUInt32();
    term_meta.SetDocFreq(df);
    if (option_.HasTermFrequency()) {
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `SetPayload`

```
        byte_slice_reader->Read((void *)(&payload), sizeof(payload));
        term_meta.SetPayload(payload);
    } else {
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `SetTotalTermFreq`

```
    if (option_.HasTermFrequency()) {
        term_meta.SetTotalTermFreq((tf_t)byte_slice_reader->ReadVUInt32());
    } else {
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `shared_ptr`

```

void TermMetaLoader::Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_meta) const {
    df_t df = (df_t)reader->ReadVInt();
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `size_t`

```

void TermMetaLoader::Load(u8 *&data_cursor, size_t &left_size, TermMeta &term_meta) const {
    auto df = VByteCompressor::DecodeVInt32(data_cursor, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `sizeof`

```
        termpayload_t payload;
        byte_slice_reader->Read((void *)(&payload), sizeof(payload));
        term_meta.SetPayload(payload);
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `std`

```

void TermMetaLoader::Load(const std::shared_ptr<FileReader> &reader, TermMeta &term_meta) const {
    df_t df = (df_t)reader->ReadVInt();
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## T

### `TermMeta`

```

TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `TermMetaDumper`

```

u32 TermMetaDumper::CalculateStoreSize(const TermMeta &term_meta) const {
    u32 len = VByteCompressor::GetVInt32Length(term_meta.GetDocFreq());
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `TermMetaLoader`

```

TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `term_meta`

```
module infinity_core:term_meta.impl;

```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `termpayload_t`

```
    if (option_.HasTermPayload()) {
        termpayload_t payload;
        byte_slice_reader->Read((void *)(&payload), sizeof(payload));
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `tf_t`

```
    if (option_.HasTermFrequency()) {
        term_meta.SetTotalTermFreq((tf_t)byte_slice_reader->ReadVUInt32());
    } else {
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `ttf`

```
    if (option_.HasTermFrequency()) {
        auto ttf = VByteCompressor::DecodeVInt32(data_cursor, (u32 &)left_size);
        term_meta.SetTotalTermF...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## U

### `u32`

```
void TermMetaLoader::Load(u8 *&data_cursor, size_t &left_size, TermMeta &term_meta) const {
    auto df = VByteCompressor::DecodeVInt32(data_cursor, (...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## V

### `VByteCompressor`

```
void TermMetaLoader::Load(u8 *&data_cursor, size_t &left_size, TermMeta &term_meta) const {
    auto df = VByteCompressor::DecodeVInt32(data_cursor, (...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `vbyte_compressor`

```
import :posting_list_format;
import :vbyte_compressor;
import :index_defines;
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `void`

```
TermMetaLoader::TermMetaLoader(const PostingFormatOption &option) : option_(option) {}
void TermMetaLoader::Load(ByteSliceReader *byte_slice_reader, T...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


## W

### `Write`

```

void TermMetaDumper::Dump(const std::shared_ptr<FileWriter> &file, const TermMeta &term_meta) const {
    file->WriteVInt(term_meta.GetDocFreq());
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `WriteVInt`

```
void TermMetaDumper::Dump(const std::shared_ptr<FileWriter> &file, const TermMeta &term_meta) const {
    file->WriteVInt(term_meta.GetDocFreq());
   ...
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)

### `WriteVLong`

```
    }
    file->WriteVLong(term_meta.doc_start_);
    file->WriteVLong(term_meta.pos_start_);
```

[↑ Back to docs](term_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
