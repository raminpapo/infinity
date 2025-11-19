# Keywords Index: byte_slice_reader_impl.cpp

**Source:** `src/storage/io/byte_slice_reader_impl.cpp`
**Total Keywords:** 71

---


## A

### `assert`

```

#include <cassert>

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `auto`

```

    auto head_slice = slice_list_->GetHead();
    current_slice_ = head_slice;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## B

### `BYTE_SLICE_EOF`

```
        // seeking backward is disallowed
        return BYTE_SLICE_EOF;
    }
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `ByteSlice`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `ByteSliceList`

```

ByteSliceReader::ByteSliceReader(ByteSliceList *slice_list) : ByteSliceReader() { Open(slice_list); }

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `ByteSliceReader`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `backward`

```
    if (offset < global_offset_) {
        // seeking backward is disallowed
        return BYTE_SLICE_EOF;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `break`

```
            if (!current_slice_) {
                break;
            }
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `byte_slice`

```

module infinity_core:byte_slice_reader.impl;

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `byte_slice_reader`

```

module infinity_core:byte_slice_reader.impl;

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `byteslice`

```
    }
    // current byteslice is not long enough, read next byteslices
    char *dest = (char *)value;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `byteslices`

```
    }
    // current byteslice is not long enough, read next byteslices
    char *dest = (char *)value;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## C

### `Close`

```
void ByteSliceReader::Open(ByteSliceList *slice_list) {
    Close();
    slice_list_ = slice_list;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `char`

```
    // current byteslice is not long enough, read next byteslices
    char *dest = (char *)value;
    i64 total_len = (i64)len;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `current`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `current_slice_`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `current_slice_offset_`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## D

### `data_`

```
    if (current_slice_offset_ + len <= GetSliceDataSize(current_slice_)) {
        std::memcpy(value, current_slice_->data_ + current_slice_offset_, l...
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `dest`

```
    // current byteslice is not long enough, read next byteslices
    char *dest = (char *)value;
    i64 total_len = (i64)len;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `disallowed`

```
    if (offset < global_offset_) {
        // seeking backward is disallowed
        return BYTE_SLICE_EOF;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## E

### `EOF`

```
    if (current_slice_ == nullptr) {
        UnrecoverableError("Read past EOF");
    }
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `else`

```
            }
        } else {
            std::memcpy(dest, current_slice_->data_ + offset, total_len);
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `enough`

```
    }
    // current byteslice is not long enough, read next byteslices
    char *dest = (char *)value;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## G

### `GetEmptySlice`

```
            global_offset_ = BYTE_SLICE_EOF;
            current_slice_ = ByteSlice::GetEmptySlice();
            current_slice_offset_ = 0;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `GetHead`

```

    auto head_slice = slice_list_->GetHead();
    current_slice_ = head_slice;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `GetSize`

```
    slice_list_ = slice_list;
    size_ = GetSize();

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `GetSliceDataSize`

```

    if (current_slice_offset_ + len <= GetSliceDataSize(current_slice_)) {
        std::memcpy(value, current_slice_->data_ + current_slice_offset_, ...
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `global_offset_`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## H

### `head_slice`

```

    auto head_slice = slice_list_->GetHead();
    current_slice_ = head_slice;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## I

### `i64`

```
    char *dest = (char *)value;
    i64 total_len = (i64)len;
    size_t offset = current_slice_offset_;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `impl`

```

module infinity_core:byte_slice_reader.impl;

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `import`

```

import :byte_slice_reader;
import :byte_slice;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:byte_slice_reader.impl;

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:byte_slice_reader.impl;

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :byte_slice_reader;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## L

### `len`

```

size_t ByteSliceReader::Read(void *value, size_t len) {
    if (current_slice_ == nullptr || len == 0) {
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `long`

```
    }
    // current byteslice is not long enough, read next byteslices
    char *dest = (char *)value;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## M

### `memcpy`

```
    if (current_slice_offset_ + len <= GetSliceDataSize(current_slice_)) {
        std::memcpy(value, current_slice_->data_ + current_slice_offset_, l...
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## N

### `NextSlice`

```
            offset = 0;
            current_slice_ = NextSlice(current_slice_);
            if (!current_slice_) {
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `next`

```
    }
    // current byteslice is not long enough, read next byteslices
    char *dest = (char *)value;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `next_`

```
                total_len -= remain_len;
                current_slice_ = current_slice_->next_;
                current_slice_offset_ = 0;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `not`

```
    }
    // current byteslice is not long enough, read next byteslices
    char *dest = (char *)value;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `nullptr`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## O

### `Open`

```

ByteSliceReader::ByteSliceReader(ByteSliceList *slice_list) : ByteSliceReader() { Open(slice_list); }

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `offset`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## P

### `past`

```
    if (current_slice_ == nullptr) {
        UnrecoverableError("Read past EOF");
    }
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## R

### `Read`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `ReadMayCopy`

```

size_t ByteSliceReader::ReadMayCopy(void *&value, size_t len) {
    if (current_slice_ == nullptr || len == 0)
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `read`

```

module infinity_core:byte_slice_reader.impl;

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `read_len`

```
    current_slice_offset_ = offset;
    size_t read_len = (size_t)(len - total_len);
    global_offset_ += read_len;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `remain_len`

```
        i64 total_len = len;
        i64 remain_len;
        while (total_len > 0) {
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `return`

```
    if (current_slice_ == nullptr || len == 0) {
        return 0;
    }
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## S

### `Seek`

```

size_t ByteSliceReader::Seek(size_t offset) {
    if (offset < global_offset_) {
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `seek`

```
    if (offset < global_offset_) {
        // seeking backward is disallowed
        return BYTE_SLICE_EOF;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `seeking`

```
    if (offset < global_offset_) {
        // seeking backward is disallowed
        return BYTE_SLICE_EOF;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `size_`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `size_t`

```

size_t ByteSliceReader::Read(void *value, size_t len) {
    if (current_slice_ == nullptr || len == 0) {
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `slice`

```

module infinity_core:byte_slice_reader.impl;

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `slice_list`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `slice_list_`

```

ByteSliceReader::ByteSliceReader() : current_slice_(nullptr), current_slice_offset_(0), global_offset_(0), slice_list_(nullptr), size_(0) {}

```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `status`

```
import :byte_slice;
import :status;
import :infinity_exception;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `std`

```
    if (current_slice_offset_ + len <= GetSliceDataSize(current_slice_)) {
        std::memcpy(value, current_slice_->data_ + current_slice_offset_, l...
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## T

### `total_len`

```
    char *dest = (char *)value;
    i64 total_len = (i64)len;
    size_t offset = current_slice_offset_;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## U

### `UnrecoverableError`

```
    if (current_slice_ == nullptr) {
        UnrecoverableError("Read past EOF");
    }
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## V

### `value`

```

size_t ByteSliceReader::Read(void *value, size_t len) {
    if (current_slice_ == nullptr || len == 0) {
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)

### `void`

```

void ByteSliceReader::Open(ByteSliceList *slice_list) {
    Close();
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


## W

### `while`

```
    i64 leftLen = 0;
    while (total_len > 0) {
        leftLen = GetSliceDataSize(current_slice_) - offset;
```

[↑ Back to docs](byte_slice_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
