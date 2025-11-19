# Keywords Index: byte_slice_impl.cpp

**Source:** `src/common/memory/byte_slice_impl.cpp`
**Total Keywords:** 61

---


## A

### `Add`

```
    if (slice != nullptr) {
        Add(slice);
    }
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## B

### `ByteSlice`

```

ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `ByteSliceList`

```

ByteSliceList::ByteSliceList() {
    head_ = nullptr;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `ByteSliceListIterator`

```

ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sl...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `begin_pos`

```

bool ByteSliceListIterator::SeekSlice(size_t begin_pos) {
    if (begin_pos < seeked_slice_size_ + pos_in_slice_) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `bool`

```

bool ByteSliceListIterator::SeekSlice(size_t begin_pos) {
    if (begin_pos < seeked_slice_size_ + pos_in_slice_) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `byte_slice`

```
module infinity_core:byte_slice.impl;

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## C

### `Clear`

```

ByteSliceList::~ByteSliceList() { Clear(); }

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `CreateSlice`

```

ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `const`

```

ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sl...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `cur_pos`

```
    end_pos_ = end_pos;
    size_t cur_pos = seeked_slice_size_ + pos_in_slice_;
    return cur_pos < end_pos;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## D

### `DestroySlice`

```

void ByteSlice::DestroySlice(ByteSlice *slice) {
    if (slice == nullptr) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `data`

```

ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `data_`

```

ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `data_size`

```

ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `delete`

```
    if (slice->owned_) {
        delete[] mem;
    } else {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## E

### `else`

```
        delete[] mem;
    } else {
        delete slice;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `end_pos`

```
ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sli...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `end_pos_`

```
ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sli...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## F

### `false`

```
    slice->offset_ = 0;
    slice->owned_ = false;
    return slice;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## G

### `GetHead`

```
    u8 *mem;
    size_t mem_size = data_size + GetHeadSize();
    mem = new u8[mem_size];
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `GetHeadSize`

```
    u8 *mem;
    size_t mem_size = data_size + GetHeadSize();
    mem = new u8[mem_size];
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `GetTotalSize`

```
bool ByteSliceListIterator::HasNext(size_t end_pos) {
    if (slice_ == nullptr || end_pos > slice_list_->GetTotalSize()) {
        return false;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## H

### `HasNext`

```

bool ByteSliceListIterator::HasNext(size_t end_pos) {
    if (slice_ == nullptr || end_pos > slice_list_->GetTotalSize()) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `head_`

```
ByteSliceList::ByteSliceList() {
    head_ = nullptr;
    tail_ = nullptr;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:byte_slice.impl;

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `import`

```

import :byte_slice;

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:byte_slice.impl;

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:byte_slice.impl;

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## M

### `MergeWith`

```

void ByteSliceList::MergeWith(ByteSliceList &other) {
    if (head_ == nullptr) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `mem`

```
ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
    size_t mem_size = data_size + GetHeadSize();
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `mem_size`

```
    u8 *mem;
    size_t mem_size = data_size + GetHeadSize();
    mem = new u8[mem_size];
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `module`

```
module infinity_core:byte_slice.impl;

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## N

### `NewSlice`

```

ByteSlice *ByteSlice::NewSlice(u8 *data, size_t data_size) {
    ByteSlice *slice = new ByteSlice;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `Next`

```

bool ByteSliceListIterator::HasNext(size_t end_pos) {
    if (slice_ == nullptr || end_pos > slice_list_->GetTotalSize()) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `new`

```
    size_t mem_size = data_size + GetHeadSize();
    mem = new u8[mem_size];
    ByteSlice *slice = new (mem) ByteSlice;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `next`

```
    } else {
        tail_->next_ = slice;
        tail_ = slice;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `next_`

```
    } else {
        tail_->next_ = slice;
        tail_ = slice;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `nullptr`

```
void ByteSlice::DestroySlice(ByteSlice *slice) {
    if (slice == nullptr) {
        return;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## O

### `offset_`

```
    slice->size_ = data_size;
    slice->offset_ = 0;
    slice->owned_ = true;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `other`

```

void ByteSliceList::MergeWith(ByteSliceList &other) {
    if (head_ == nullptr) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `owned_`

```
    slice->offset_ = 0;
    slice->owned_ = true;
    return slice;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## P

### `pos_in_slice_`

```
ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sli...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## R

### `return`

```
    slice->owned_ = true;
    return slice;
}
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## S

### `SeekSlice`

```

bool ByteSliceListIterator::SeekSlice(size_t begin_pos) {
    if (begin_pos < seeked_slice_size_ + pos_in_slice_) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `seeked_slice_size_`

```
ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sli...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `size`

```

ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `size_`

```

ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `size_t`

```

ByteSlice *ByteSlice::CreateSlice(size_t data_size) {
    u8 *mem;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `slice`

```
module infinity_core:byte_slice.impl;

```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `slice_`

```

ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sl...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `slice_end_pos`

```
    while (slice_) {
        size_t slice_end_pos = seeked_slice_size_ + slice_->size_;
        if (begin_pos >= seeked_slice_size_ && begin_pos < sli...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `slice_list`

```

ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sl...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `slice_list_`

```
ByteSliceListIterator::ByteSliceListIterator(const ByteSliceList *slice_list)
    : slice_list_(slice_list), slice_(slice_list->GetHead()), pos_in_sli...
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## T

### `tail_`

```
    head_ = nullptr;
    tail_ = nullptr;
    total_size_ = 0;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `total_size_`

```
    tail_ = nullptr;
    total_size_ = 0;
}
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)

### `true`

```
    slice->offset_ = 0;
    slice->owned_ = true;
    return slice;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## U

### `UpdateTotalSize`

```

size_t ByteSliceList::UpdateTotalSize() {
    total_size_ = 0;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## V

### `void`

```

void ByteSlice::DestroySlice(ByteSlice *slice) {
    if (slice == nullptr) {
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


## W

### `while`

```

    while (slice) {
        next = slice->next_;
```

[↑ Back to docs](byte_slice_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
