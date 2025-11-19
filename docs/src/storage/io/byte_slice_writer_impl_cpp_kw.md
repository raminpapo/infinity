# Keywords Index: byte_slice_writer_impl.cpp

**Source:** `src/storage/io/byte_slice_writer_impl.cpp`
**Total Keywords:** 76

---


## A

### `Add`

```
    slice_list_ = AllocateByteSliceList();
    slice_list_->Add(CreateSlice(last_slice_size_));
}
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `AllocateByteSliceList`

```
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allocated_size_(0) {
    slice_list_ = AllocateByteSliceL...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `allocated_size_`

```
ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allo...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## B

### `ByteSlice`

```

ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), all...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `ByteSliceList`

```
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allocated_size_(0) {
    slice_list_ = AllocateByteSliceL...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `ByteSliceWriter`

```

ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), all...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `byte_slice`

```

module infinity_core:byte_slice_writer.impl;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `byte_slice_writer`

```

module infinity_core:byte_slice_writer.impl;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## C

### `Clear`

```
    file->Read((char *)slice->data_, size);
    slice_list_->Clear();
    slice_list_->Add(slice);
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `Close`

```

ByteSliceWriter::~ByteSliceWriter() { Close(); }

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `CreateSlice`

```
    slice_list_ = AllocateByteSliceList();
    slice_list_->Add(CreateSlice(last_slice_size_));
}
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `char`

```
    while (slice != nullptr) {
        file->Write((char *)(slice->data_), slice->size_);
        slice = slice->next_;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `const`

```

size_t ByteSliceWriter::GetSize() const { return size_t(slice_list_->GetTotalSize()); }

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `copy_len`

```
        }
        u32 copy_len = (last_slice_size_ - slice->size_) > left ? left : (last_slice_size_ - slice->size_);
        std::memcpy(slice->data_...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `curr_slice`

```

    ByteSlice *curr_slice = nullptr;
    ByteSlice *next_slice = src.GetHead();
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `curr_slice_offset`

```
    u32 copy_len = end - start;
    u32 curr_slice_offset = next_slice_offset - curr_slice->size_;
    Write(curr_slice->data_ + start - curr_slice_of...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## D

### `DeAllocateByteSliceList`

```
        slice_list_->Clear();
        DeAllocateByteSliceList(slice_list_);
    }
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `Dump`

```

void ByteSliceWriter::Dump(const std::shared_ptr<FileWriter> &file) {
    ByteSlice *slice = slice_list_->GetHead();
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `data`

```
    while (slice != nullptr) {
        file->Write((char *)(slice->data_), slice->size_);
        slice = slice->next_;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `data_`

```
    while (slice != nullptr) {
        file->Write((char *)(slice->data_), slice->size_);
        slice = slice->next_;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## E

### `EOF`

```
    if (start >= end || end > src.GetTotalSize()) {
        UnrecoverableError("Write past EOF");
    }
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `end`

```

void ByteSliceWriter::Write(const ByteSliceList &src, u32 start, u32 end) {
    if (start >= end || end > src.GetTotalSize()) {
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## F

### `FileReader`

```

void ByteSliceWriter::Load(const std::shared_ptr<FileReader> &file, u32 size) {
    ByteSlice *slice = CreateSlice(size);
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `FileWriter`

```

void ByteSliceWriter::Dump(const std::shared_ptr<FileWriter> &file) {
    ByteSlice *slice = slice_list_->GetHead();
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `false`

```
    byte_slice_writer.last_slice_size_ = last_slice_size_;
    byte_slice_writer.is_own_slice_list_ = false;
    byte_slice_writer.allocated_size_ = a...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `file`

```
import :byte_slice;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :infinity_exception;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `file_writer`

```
import :byte_slice;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## G

### `GetHead`

```
ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allo...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `GetHeadSize`

```
ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allo...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `GetIncrementedSliceSize`

```
        if (slice->size_ >= last_slice_size_) {
            last_slice_size_ = GetIncrementedSliceSize(last_slice_size_);
            slice = CreateSl...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `GetSize`

```

size_t ByteSliceWriter::GetSize() const { return size_t(slice_list_->GetTotalSize()); }

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `GetTail`

```
    u8 *data = (u8 *)(value);
    ByteSlice *slice = slice_list_->GetTail();
    while (left > 0) {
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `GetTotalSize`

```

size_t ByteSliceWriter::GetSize() const { return size_t(slice_list_->GetTotalSize()); }

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## I

### `IncrementTotalSize`

```
    }
    slice_list_->IncrementTotalSize(len);
}
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `impl`

```

module infinity_core:byte_slice_writer.impl;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `import`

```

import :byte_slice_writer;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:byte_slice_writer.impl;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:byte_slice_writer.impl;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `infinity_exception`

```
import :file_reader;
import :infinity_exception;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `is_own_slice_list_`

```
ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allo...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## L

### `Load`

```

void ByteSliceWriter::Load(const std::shared_ptr<FileReader> &file, u32 size) {
    ByteSlice *slice = CreateSlice(size);
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `last_slice_size_`

```
ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allo...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `left`

```
void ByteSliceWriter::Write(const void *value, size_t len) {
    u32 left = (u32)len;
    u8 *data = (u8 *)(value);
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `len`

```

void ByteSliceWriter::Write(const void *value, size_t len) {
    u32 left = (u32)len;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## M

### `MIN_SLICE_SIZE`

```
void ByteSliceWriter::Reset() {
    last_slice_size_ = MIN_SLICE_SIZE - ByteSlice::GetHeadSize();
    if (is_own_slice_list_ && slice_list_) {
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `MergeWith`

```

void ByteSliceWriter::Write(ByteSliceList &src) { slice_list_->MergeWith(src); }

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `memcpy`

```
        u32 copy_len = (last_slice_size_ - slice->size_) > left ? left : (last_slice_size_ - slice->size_);
        std::memcpy(slice->data_ + slice->...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `min_slice_size`

```

ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), all...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `next_`

```
        file->Write((char *)(slice->data_), slice->size_);
        slice = slice->next_;
    }
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `next_slice`

```
    ByteSlice *curr_slice = nullptr;
    ByteSlice *next_slice = src.GetHead();
    u32 next_slice_offset = 0;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `next_slice_offset`

```
    ByteSlice *next_slice = src.GetHead();
    u32 next_slice_offset = 0;
    while (start >= next_slice_offset) {
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `nullptr`

```
    ByteSlice *slice = slice_list_->GetHead();
    while (slice != nullptr) {
        file->Write((char *)(slice->data_), slice->size_);
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## P

### `past`

```
    if (start >= end || end > src.GetTotalSize()) {
        UnrecoverableError("Write past EOF");
    }
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## R

### `Read`

```

void ByteSliceWriter::Load(const std::shared_ptr<FileReader> &file, u32 size) {
    ByteSlice *slice = CreateSlice(size);
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `Reset`

```

void ByteSliceWriter::Reset() {
    last_slice_size_ = MIN_SLICE_SIZE - ByteSlice::GetHeadSize();
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `return`

```
    slice->size_ = 0;
    return slice;
}
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## S

### `SnapShot`

```

void ByteSliceWriter::SnapShot(ByteSliceWriter &byte_slice_writer) const {
    byte_slice_writer.Close();
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `shared_ptr`

```

void ByteSliceWriter::Dump(const std::shared_ptr<FileWriter> &file) {
    ByteSlice *slice = slice_list_->GetHead();
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `size`

```

ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), all...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `size_`

```
ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allo...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `size_t`

```

size_t ByteSliceWriter::GetSize() const { return size_t(slice_list_->GetTotalSize()); }

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `slice`

```

module infinity_core:byte_slice_writer.impl;

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `slice_list_`

```
ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allo...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `src`

```

void ByteSliceWriter::Write(ByteSliceList &src) { slice_list_->MergeWith(src); }

```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `start`

```

void ByteSliceWriter::Write(const ByteSliceList &src, u32 start, u32 end) {
    if (start >= end || end > src.GetTotalSize()) {
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `std`

```

void ByteSliceWriter::Dump(const std::shared_ptr<FileWriter> &file) {
    ByteSlice *slice = slice_list_->GetHead();
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## T

### `true`

```
ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), allo...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## U

### `UnrecoverableError`

```
    if (start >= end || end > src.GetTotalSize()) {
        UnrecoverableError("Write past EOF");
    }
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `u32`

```

ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), all...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## V

### `value`

```

void ByteSliceWriter::Write(const void *value, size_t len) {
    u32 left = (u32)len;
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `void`

```

void ByteSliceWriter::Dump(const std::shared_ptr<FileWriter> &file) {
    ByteSlice *slice = slice_list_->GetHead();
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


## W

### `Write`

```

ByteSliceWriter::ByteSliceWriter(u32 min_slice_size)
    : last_slice_size_(min_slice_size - ByteSlice::GetHeadSize()), is_own_slice_list_(true), all...
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)

### `while`

```
    ByteSlice *slice = slice_list_->GetHead();
    while (slice != nullptr) {
        file->Write((char *)(slice->data_), slice->size_);
```

[↑ Back to docs](byte_slice_writer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
