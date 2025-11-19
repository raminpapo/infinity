# Keywords Index: byte_slice_reader.cppm

**Source:** `src/storage/io/byte_slice_reader.cppm`
**Total Keywords:** 94

---


## A

### `auto`

```
inline T ByteSliceReader::ReadInt() {
    auto cur_slice_data_size = GetSliceDataSize(current_slice_);
    if (current_slice_offset_ + sizeof(T) <= cu...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## B

### `BYTE_SLICE_EOF`

```
public:
    static const size_t BYTE_SLICE_EOF = -1;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ByteSlice`

```

export class ByteSliceReader {
public:
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ByteSliceList`

```

    ByteSliceReader(ByteSliceList *slice_list);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ByteSliceReader`

```

export class ByteSliceReader {
public:
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `bool`

```

    bool CurrentSliceEnough(size_t len) { return current_slice_offset_ + len <= GetSliceDataSize(current_slice_); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `buffer`

```
    u8 bytes[sizeof(i32)];
    char *buffer = (char *)bytes;
    ByteSlice *slice = current_slice_;
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `byte`

```
export module infinity_core:byte_slice_reader;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `byte_slice`

```
export module infinity_core:byte_slice_reader;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `byte_slice_reader`

```
export module infinity_core:byte_slice_reader;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `bytes`

```

    u8 bytes[sizeof(i32)];
    char *buffer = (char *)bytes;
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## C

### `Close`

```

    void Close();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `CurrentSliceEnough`

```

    bool CurrentSliceEnough(size_t len) { return current_slice_offset_ + len <= GetSliceDataSize(current_slice_); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `char`

```
    u8 bytes[sizeof(i32)];
    char *buffer = (char *)bytes;
    ByteSlice *slice = current_slice_;
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `class`

```

export class ByteSliceReader {
public:
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `const`

```
public:
    static const size_t BYTE_SLICE_EOF = -1;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `cur_slice_data_size`

```
inline T ByteSliceReader::ReadInt() {
    auto cur_slice_data_size = GetSliceDataSize(current_slice_);
    if (current_slice_offset_ + sizeof(T) <= cu...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `cur_slice_offset`

```
    ByteSlice *next_slice = nullptr;
    size_t cur_slice_offset = current_slice_offset_;
    for (size_t i = 0; i < sizeof(i32); ++i) {
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `current_slice`

```

    bool CurrentSliceEnough(size_t len) { return current_slice_offset_ + len <= GetSliceDataSize(current_slice_); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `current_slice_`

```

    bool CurrentSliceEnough(size_t len) { return current_slice_offset_ + len <= GetSliceDataSize(current_slice_); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `current_slice_offset_`

```

    bool CurrentSliceEnough(size_t len) { return current_slice_offset_ + len <= GetSliceDataSize(current_slice_); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## D

### `data_`

```

    u8 *GetCurrentSliceData() { return current_slice_->data_ + current_slice_offset_; }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## E

### `EOF`

```
public:
    static const size_t BYTE_SLICE_EOF = -1;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `End`

```
    ByteSliceList *GetByteSliceList() const { return slice_list_; }
    bool End() const { return Tell() + 1 >= size_; }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `else`

```
                UnrecoverableError("Read past EOF");
            } else {
                slice = next_slice;
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `export`

```
export module infinity_core:byte_slice_reader;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## F

### `fmt`

```
        if (!current_slice_) {
            // StorageError(fmt::format("Read past EOF, State: list length = {}, offset = {}", GetSize(), global_offset...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `for`

```
        if (!current_slice_) {
            // StorageError(fmt::format("Read past EOF, State: list length = {}, offset = {}", GetSize(), global_offset...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `format`

```
        if (!current_slice_) {
            // StorageError(fmt::format("Read past EOF, State: list length = {}, offset = {}", GetSize(), global_offset...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## G

### `GetByteSliceList`

```

    ByteSliceList *GetByteSliceList() const { return slice_list_; }
    bool End() const { return Tell() + 1 >= size_; }
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `GetCurrentSliceData`

```

    u8 *GetCurrentSliceData() { return current_slice_->data_ + current_slice_offset_; }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `GetSize`

```

    size_t GetSize() const { return slice_list_->GetTotalSize(); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `GetSliceDataSize`

```

    bool CurrentSliceEnough(size_t len) { return current_slice_offset_ + len <= GetSliceDataSize(current_slice_); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `GetTotalSize`

```

    size_t GetSize() const { return slice_list_->GetTotalSize(); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `global_offset_`

```

    size_t Tell() const { return global_offset_; }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## I

### `i16`

```

    i16 ReadInt16();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `i32`

```

    i32 ReadInt32();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `i64`

```

    i64 ReadInt64();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `import`

```

import :byte_slice;
import :infinity_exception;
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `infinity`

```
export module infinity_core:byte_slice_reader;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:byte_slice_reader;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `infinity_exception`

```
import :byte_slice;
import :infinity_exception;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `inline`

```
    template <typename T>
    inline T ReadInt();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `int`

```
    u32 value = byte & 0x7F;
    int shift = 7;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## L

### `len`

```

    size_t Read(void *value, size_t len);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `length`

```
        if (!current_slice_) {
            // StorageError(fmt::format("Read past EOF, State: list length = {}, offset = {}", GetSize(), global_offset...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `list`

```

    ByteSliceReader(ByteSliceList *slice_list);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## M

### `module`

```
export module infinity_core:byte_slice_reader;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## N

### `NextSlice`

```

    ByteSlice *NextSlice(ByteSlice *byte_slice) { return byte_slice->next_; }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `next_`

```

    ByteSlice *NextSlice(ByteSlice *byte_slice) { return byte_slice->next_; }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `next_slice`

```
    ByteSlice *slice = current_slice_;
    ByteSlice *next_slice = nullptr;
    size_t cur_slice_offset = current_slice_offset_;
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `null`

```
inline i32 ByteSliceReader::PeekInt32() {
    if (current_slice_ == nullptr) {
        UnrecoverableError("current_slice null");
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `nullptr`

```
inline i32 ByteSliceReader::PeekInt32() {
    if (current_slice_ == nullptr) {
        UnrecoverableError("current_slice null");
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## O

### `Open`

```
public:
    void Open(ByteSliceList *sliceList);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `offset`

```

    size_t Seek(size_t offset);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## P

### `PeekInt32`

```

    i32 PeekInt32();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `past`

```
        if (!current_slice_) {
            // StorageError(fmt::format("Read past EOF, State: list length = {}, offset = {}", GetSize(), global_offset...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `private`

```

private:
    void SetSlice(ByteSlice *slice);
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `public`

```
export class ByteSliceReader {
public:
    static const size_t BYTE_SLICE_EOF = -1;
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## R

### `Read`

```

export class ByteSliceReader {
public:
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadByte`

```
public:
    u8 ReadByte();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadInt`

```

    i16 ReadInt16();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadInt16`

```

    i16 ReadInt16();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadInt32`

```

    i32 ReadInt32();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadInt64`

```

    i64 ReadInt64();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadMayCopy`

```

    size_t ReadMayCopy(void *&value, size_t len);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadUInt32`

```

    u32 ReadUInt32();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadUInt64`

```

    u64 ReadUInt64();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadVInt32`

```

    i32 ReadVInt32();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadVUInt32`

```

    u32 ReadVUInt32();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `ReadVUInt64`

```

    u32 ReadVUInt64();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `return`

```

    size_t Tell() const { return global_offset_; }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## S

### `Seek`

```

    size_t Seek(size_t offset);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `SetSlice`

```
private:
    void SetSlice(ByteSlice *slice);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `State`

```
        if (!current_slice_) {
            // StorageError(fmt::format("Read past EOF, State: list length = {}, offset = {}", GetSize(), global_offset...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `StorageError`

```
        if (!current_slice_) {
            // StorageError(fmt::format("Read past EOF, State: list length = {}, offset = {}", GetSize(), global_offset...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `shift`

```
    u32 value = byte & 0x7F;
    int shift = 7;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `size_`

```
public:
    static const size_t BYTE_SLICE_EOF = -1;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `size_t`

```
public:
    static const size_t BYTE_SLICE_EOF = -1;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `sizeof`

```
    }
    if (current_slice_offset_ + sizeof(i32) <= GetSliceDataSize(current_slice_)) {
        return *((i32 *)(current_slice_->data_ + current_slic...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `slice`

```
export module infinity_core:byte_slice_reader;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `slice_list`

```

    ByteSliceReader(ByteSliceList *slice_list);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `slice_list_`

```

    size_t GetSize() const { return slice_list_->GetTotalSize(); }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `static`

```
public:
    static const size_t BYTE_SLICE_EOF = -1;

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## T

### `Tell`

```

    size_t Tell() const { return global_offset_; }

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `template`

```
private:
    template <typename T>
    inline T ReadInt();
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `typename`

```
private:
    template <typename T>
    inline T ReadInt();
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## U

### `UnrecoverableError`

```
            // StorageError(fmt::format("Read past EOF, State: list length = {}, offset = {}", GetSize(), global_offset_));
            UnrecoverableE...
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `u32`

```

    u32 ReadUInt32();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `u64`

```

    u64 ReadUInt64();

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## V

### `value`

```

    size_t Read(void *value, size_t len);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)

### `void`

```

    size_t Read(void *value, size_t len);

```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


## W

### `while`

```

    while (byte & 0x80) {
        byte = ReadByte();
```

[↑ Back to docs](byte_slice_reader_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
