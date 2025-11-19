# Keywords Index: byte_slice.cppm

**Source:** `src/common/memory/byte_slice.cppm`
**Total Keywords:** 73

---


## A

### `Add`

```
public:
    void Add(ByteSlice *slice);

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## B

### `ByteSlice`

```

export struct ByteSlice {
    ByteSlice() = default;
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `ByteSliceList`

```

export class ByteSliceList {
public:
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `ByteSliceListIterator`

```

export class ByteSliceListIterator {
public:
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `begin_pos`

```
public:
    // [begin_pos, end_pos)
    bool SeekSlice(size_t begin_pos);
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `bool`

```

    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ ==...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `byte_slice`

```
export module infinity_core:byte_slice;

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## C

### `Clear`

```

    virtual void Clear();

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `CreateSlice`

```

    static ByteSlice *CreateSlice(size_t data_size);

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `class`

```

export class ByteSliceList {
public:
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `const`

```

    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ ==...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `constexpr`

```

    static constexpr size_t GetHeadSize() { return sizeof(ByteSlice); }

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## D

### `DestroySlice`

```

    static void DestroySlice(ByteSlice *slice);

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `data`

```
    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ == ...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `data_`

```
    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ == ...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `data_size`

```

    static ByteSlice *CreateSlice(size_t data_size);

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `default`

```
export struct ByteSlice {
    ByteSlice() = default;

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## E

### `end_pos`

```
public:
    // [begin_pos, end_pos)
    bool SeekSlice(size_t begin_pos);
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `end_pos_`

```
    size_t seeked_slice_size_;
    size_t end_pos_;
};
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `export`

```
export module infinity_core:byte_slice;

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## G

### `GetEmptySlice`

```

    static ByteSlice *GetEmptySlice() {
        static ByteSlice slice;
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `GetHead`

```

    static constexpr size_t GetHeadSize() { return sizeof(ByteSlice); }

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `GetHeadSize`

```

    static constexpr size_t GetHeadSize() { return sizeof(ByteSlice); }

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `GetTail`

```
    ByteSlice *GetHead() const { return head_; }
    ByteSlice *GetTail() const { return tail_; }

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `GetTotalSize`

```

    size_t GetTotalSize() const { return total_size_; }

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## H

### `HasNext`

```
    bool SeekSlice(size_t begin_pos);
    bool HasNext(size_t end_pos);
    void Next(void *&data, size_t &size);
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `head_`

```
    void IncrementTotalSize(size_t inc_value) { total_size_ += inc_value; }
    ByteSlice *GetHead() const { return head_; }
    ByteSlice *GetTail() ...
```

[↑ Back to docs](byte_slice_cppm_docs.md)


## I

### `IncrementTotalSize`

```

    void IncrementTotalSize(size_t inc_value) { total_size_ += inc_value; }
    ByteSlice *GetHead() const { return head_; }
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `inc_value`

```

    void IncrementTotalSize(size_t inc_value) { total_size_ += inc_value; }
    ByteSlice *GetHead() const { return head_; }
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `infinity`

```
export module infinity_core:byte_slice;

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:byte_slice;

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## M

### `MergeWith`

```

    void MergeWith(ByteSliceList &other);

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `module`

```
export module infinity_core:byte_slice;

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## N

### `NewSlice`

```

    static ByteSlice *NewSlice(u8 *data, size_t data_size);

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `Next`

```
    bool SeekSlice(size_t begin_pos);
    bool HasNext(size_t end_pos);
    void Next(void *&data, size_t &size);
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `next_`

```
    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ == ...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `nullptr`

```

    u8 *volatile data_ = nullptr;
    size_t volatile size_ = 0;
```

[↑ Back to docs](byte_slice_cppm_docs.md)


## O

### `offset_`

```
    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ == ...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `operator`

```

    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ ==...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `other`

```

    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ ==...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `owned_`

```
    size_t volatile offset_ = 0;
    bool volatile owned_ = true;
    ByteSlice *volatile next_ = nullptr;
```

[↑ Back to docs](byte_slice_cppm_docs.md)


## P

### `pack`

```

// #pragma pack(push, 1)

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `pop`

```

// #pragma pack(pop)

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `pos_in_slice_`

```
    ByteSlice *slice_;
    size_t pos_in_slice_;
    size_t seeked_slice_size_;
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `pragma`

```

// #pragma pack(push, 1)

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `private`

```

private:
    ByteSlice *head_;
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `public`

```
export class ByteSliceList {
public:
    ByteSliceList();
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `push`

```

// #pragma pack(push, 1)

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## R

### `return`

```
    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ == ...
```

[↑ Back to docs](byte_slice_cppm_docs.md)


## S

### `SeekSlice`

```
    // [begin_pos, end_pos)
    bool SeekSlice(size_t begin_pos);
    bool HasNext(size_t end_pos);
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `seeked_slice_size_`

```
    size_t pos_in_slice_;
    size_t seeked_slice_size_;
    size_t end_pos_;
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `size`

```
    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ == ...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `size_`

```
    bool operator==(const ByteSlice &other) const {
        return next_ == other.next_ && data_ == other.data_ && size_ == other.size_ && offset_ == ...
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `size_t`

```

    static constexpr size_t GetHeadSize() { return sizeof(ByteSlice); }

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `sizeof`

```

    static constexpr size_t GetHeadSize() { return sizeof(ByteSlice); }

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `slice`

```
export module infinity_core:byte_slice;

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `slice_`

```
public:
    ByteSliceListIterator(const ByteSliceList *slice_list);
    ByteSliceListIterator(const ByteSliceListIterator &other);
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `slice_list`

```
public:
    ByteSliceListIterator(const ByteSliceList *slice_list);
    ByteSliceListIterator(const ByteSliceListIterator &other);
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `slice_list_`

```
private:
    const ByteSliceList *slice_list_;
    ByteSlice *slice_;
```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `static`

```

    static constexpr size_t GetHeadSize() { return sizeof(ByteSlice); }

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `struct`

```

export struct ByteSlice {
    ByteSlice() = default;
```

[↑ Back to docs](byte_slice_cppm_docs.md)


## T

### `tail_`

```
    ByteSlice *GetHead() const { return head_; }
    ByteSlice *GetTail() const { return tail_; }

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `total_size_`

```

    size_t GetTotalSize() const { return total_size_; }

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `true`

```
    size_t volatile offset_ = 0;
    bool volatile owned_ = true;
    ByteSlice *volatile next_ = nullptr;
```

[↑ Back to docs](byte_slice_cppm_docs.md)


## U

### `UpdateTotalSize`

```

    size_t UpdateTotalSize();

```

[↑ Back to docs](byte_slice_cppm_docs.md)


## V

### `virtual`

```

    virtual ~ByteSliceList();

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `void`

```

    static void DestroySlice(ByteSlice *slice);

```

[↑ Back to docs](byte_slice_cppm_docs.md)

### `volatile`

```

    u8 *volatile data_ = nullptr;
    size_t volatile size_ = 0;
```

[↑ Back to docs](byte_slice_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
