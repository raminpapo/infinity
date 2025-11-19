# Keywords Index: posting_byte_slice_reader.cppm

**Source:** `src/storage/invertedindex/format/posting_byte_slice_reader.cppm`
**Total Keywords:** 88

---


## A

### `assert`

```

#include <cassert>

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `assertion`

```

        // Runtime bounds check instead of just assertion
        if (buffer_size > count) {
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## B

### `BYTE_SLICE_EOF`

```
        posting_buffer_cursor_ = 0;
        if (ret == ByteSliceReader::BYTE_SLICE_EOF)
            return false;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `BufferedByteSliceReaderTest`

```

    friend class BufferedByteSliceReaderTest;
};
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `ByteSliceList`

```
        posting_buffer_cursor_ = 0;
        byte_slice_reader_.Open(const_cast<ByteSliceList *>(posting_byte_slice->GetByteSliceList()));
        post...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `ByteSliceReader`

```

export class PostingByteSliceReader {
public:
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `bool`

```

    bool Seek(u32 pos) {
        size_t ret = byte_slice_reader_.Seek(pos);
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `bounds`

```

        // Runtime bounds check instead of just assertion
        if (buffer_size > count) {
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `buffer`

```
import :posting_field;
import :posting_buffer;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `buffer_size`

```
    bool IsValidPostingBuffer() const {
        u32 buffer_size = posting_byte_slice_->GetBufferSize();
        return buffer_size > 0 && posting_buff...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `byte_slice`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `byte_slice_reader`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `byte_slice_reader_`

```
        posting_buffer_cursor_ = 0;
        byte_slice_reader_.Open(const_cast<ByteSliceList *>(posting_byte_slice->GetByteSliceList()));
        post...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `byte_slice_size`

```
    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    u32 byte_slice_size = flush_info.GetFlushLength();

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## C

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `check`

```

        // Runtime bounds check instead of just assertion
        if (buffer_size > count) {
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `class`

```

export class PostingByteSliceReader {
public:
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `const`

```

    void Open(const PostingByteSlice *posting_byte_slice) {
        location_cursor_ = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `const_cast`

```
        posting_buffer_cursor_ = 0;
        byte_slice_reader_.Open(const_cast<ByteSliceList *>(posting_byte_slice->GetByteSliceList()));
        post...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `count`

```
    template <typename T>
    bool Decode(T *buffer, size_t count, size_t &decode_count);

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `current_value`

```

    PostingField *current_value = posting_fields_->GetValue(location_cursor_);

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## D

### `Decode`

```
    template <typename T>
    bool Decode(T *buffer, size_t count, size_t &decode_count);

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `decode_count`

```
    template <typename T>
    bool Decode(T *buffer, size_t count, size_t &decode_count);

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `default`

```

    ~PostingByteSliceReader() = default;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## E

### `else`

```
        posting_buffer_cursor_++;
    } else {
        decode_count = current_value->Decode((u8 *)buffer, count * sizeof(T), byte_slice_reader_);
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `export`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## F

### `FlushInfo`

```

    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    u32 byte_slice_size = flush_info.GetFlushLength();
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `false`

```
        if (ret == ByteSliceReader::BYTE_SLICE_EOF)
            return false;
        return true;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `flush_info`

```
import :posting_byte_slice;
import :flush_info;
import :posting_field;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `friend`

```

    friend class BufferedByteSliceReaderTest;
};
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## G

### `GetBuffer`

```
    bool IsValidPostingBuffer() const {
        u32 buffer_size = posting_byte_slice_->GetBufferSize();
        return buffer_size > 0 && posting_buff...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `GetBufferSize`

```
    bool IsValidPostingBuffer() const {
        u32 buffer_size = posting_byte_slice_->GetBufferSize();
        return buffer_size > 0 && posting_buff...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `GetByteSliceList`

```
        posting_buffer_cursor_ = 0;
        byte_slice_reader_.Open(const_cast<ByteSliceList *>(posting_byte_slice->GetByteSliceList()));
        post...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `GetFlushInfo`

```

    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    u32 byte_slice_size = flush_info.GetFlushLength();
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `GetFlushLength`

```
    FlushInfo flush_info = posting_byte_slice_->GetFlushInfo();
    u32 byte_slice_size = flush_info.GetFlushLength();

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `GetPostingFields`

```
        posting_byte_slice_ = posting_byte_slice;
        posting_fields_ = posting_byte_slice_->GetPostingFields();
    }
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `GetRowTyped`

```
        const PostingBuffer &posting_buffer = posting_byte_slice_->GetBuffer();
        const T *src = posting_buffer.GetRowTyped<T>(current_value->lo...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `GetSize`

```
        location_cursor_++;
        if (location_cursor_ == posting_fields_->GetSize()) {
            location_cursor_ = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `GetValue`

```

    PostingField *current_value = posting_fields_->GetValue(location_cursor_);

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## H

### `happen`

```
        if (buffer_size > count) {
            assert(false); // Should never happen
            decode_count = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## I

### `IncValueCursor`

```
private:
    void IncValueCursor() {
        location_cursor_++;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `IsPostingBufferValid`

```
        u32 buffer_size = posting_byte_slice_->GetBufferSize();
        return buffer_size > 0 && posting_buffer_cursor_ < posting_fields_->GetSize() ...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `IsValidPostingBuffer`

```

    bool IsValidPostingBuffer() const {
        u32 buffer_size = posting_byte_slice_->GetBufferSize();
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `import`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `infinity`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `instead`

```

        // Runtime bounds check instead of just assertion
        if (buffer_size > count) {
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## J

### `just`

```

        // Runtime bounds check instead of just assertion
        if (buffer_size > count) {
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## L

### `location_`

```
public:
    PostingByteSliceReader() : location_cursor_(0), posting_buffer_cursor_(0), posting_byte_slice_(nullptr) {}

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `location_cursor_`

```
public:
    PostingByteSliceReader() : location_cursor_(0), posting_buffer_cursor_(0), posting_byte_slice_(nullptr) {}

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## M

### `memcpy`

```

        std::memcpy((void *)buffer, (const void *)src, buffer_size * sizeof(T));

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `never`

```
        if (buffer_size > count) {
            assert(false); // Should never happen
            decode_count = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `nullptr`

```
public:
    PostingByteSliceReader() : location_cursor_(0), posting_buffer_cursor_(0), posting_byte_slice_(nullptr) {}

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## O

### `Open`

```

    void Open(const PostingByteSlice *posting_byte_slice) {
        location_cursor_ = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## P

### `PostingBuffer`

```

    bool IsValidPostingBuffer() const {
        u32 buffer_size = posting_byte_slice_->GetBufferSize();
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `PostingByteSlice`

```

export class PostingByteSliceReader {
public:
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `PostingByteSliceReader`

```

export class PostingByteSliceReader {
public:
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `PostingField`

```
        posting_byte_slice_ = posting_byte_slice;
        posting_fields_ = posting_byte_slice_->GetPostingFields();
    }
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `PostingFields`

```
        posting_byte_slice_ = posting_byte_slice;
        posting_fields_ = posting_byte_slice_->GetPostingFields();
    }
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `pos`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `posting_buffer`

```
import :posting_field;
import :posting_buffer;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `posting_buffer_cursor_`

```
public:
    PostingByteSliceReader() : location_cursor_(0), posting_buffer_cursor_(0), posting_byte_slice_(nullptr) {}

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `posting_byte_slice`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `posting_byte_slice_`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `posting_byte_slice_reader`

```

export module infinity_core:posting_byte_slice_reader;

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `posting_field`

```
import :flush_info;
import :posting_field;
import :posting_buffer;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `posting_fields_`

```
        posting_byte_slice_ = posting_byte_slice;
        posting_fields_ = posting_byte_slice_->GetPostingFields();
    }
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `private`

```

private:
    void IncValueCursor() {
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `public`

```
export class PostingByteSliceReader {
public:
    PostingByteSliceReader() : location_cursor_(0), posting_buffer_cursor_(0), posting_byte_slice_(nullp...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## R

### `Runtime`

```

        // Runtime bounds check instead of just assertion
        if (buffer_size > count) {
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `ret`

```
    bool Seek(u32 pos) {
        size_t ret = byte_slice_reader_.Seek(pos);
        location_cursor_ = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `return`

```
        if (ret == ByteSliceReader::BYTE_SLICE_EOF)
            return false;
        return true;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## S

### `Seek`

```

    bool Seek(u32 pos) {
        size_t ret = byte_slice_reader_.Seek(pos);
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `Should`

```
        if (buffer_size > count) {
            assert(false); // Should never happen
            decode_count = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `size_t`

```
    bool Seek(u32 pos) {
        size_t ret = byte_slice_reader_.Seek(pos);
        location_cursor_ = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `sizeof`

```

        std::memcpy((void *)buffer, (const void *)src, buffer_size * sizeof(T));

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `src`

```
        const PostingBuffer &posting_buffer = posting_byte_slice_->GetBuffer();
        const T *src = posting_buffer.GetRowTyped<T>(current_value->lo...
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `std`

```

        std::memcpy((void *)buffer, (const void *)src, buffer_size * sizeof(T));

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## T

### `T`

```
        posting_buffer_cursor_ = 0;
        if (ret == ByteSliceReader::BYTE_SLICE_EOF)
            return false;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `Tell`

```

    u32 Tell() const { return byte_slice_reader_.Tell(); }

```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `template`

```

    template <typename T>
    bool Decode(T *buffer, size_t count, size_t &decode_count);
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `true`

```
            return false;
        return true;
    }
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)

### `typename`

```

    template <typename T>
    bool Decode(T *buffer, size_t count, size_t &decode_count);
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## U

### `u32`

```

    bool Seek(u32 pos) {
        size_t ret = byte_slice_reader_.Seek(pos);
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


## V

### `void`

```

    void Open(const PostingByteSlice *posting_byte_slice) {
        location_cursor_ = 0;
```

[↑ Back to docs](posting_byte_slice_reader_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
