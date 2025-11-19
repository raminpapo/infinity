# Keywords Index: byte_slice_writer.cppm

**Source:** `src/storage/io/byte_slice_writer.cppm`
**Total Keywords:** 91

---


## A

### `Add`

```
        slice = CreateSlice(last_slice_size_);
        slice_list_->Add(slice);
    }
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `AllocateByteSliceList`

```

    ByteSliceList *AllocateByteSliceList();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `allocated_size_`

```

    u32 GetAllocatedSize() const { return allocated_size_; }

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## B

### `ByteSlice`

```

export class ByteSliceWriter {
public:
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `ByteSliceList`

```

    void Write(ByteSliceList &src);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `ByteSliceWriter`

```

export class ByteSliceWriter {
public:
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `bool`

```
    u32 last_slice_size_;
    bool is_own_slice_list_;
    u32 allocated_size_;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `byte_slice`

```
export module infinity_core:byte_slice_writer;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `byte_slice_list`

```

    void DeAllocateByteSliceList(ByteSliceList *&byte_slice_list);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `byte_slice_writer`

```
export module infinity_core:byte_slice_writer;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## C

### `ChainedMemoryChunk`

```
    u32 slice_size = prev + (prev >> 2) - ByteSlice::GetHeadSize();
    u32 chunk_size = DEFAULT_CHUNK_SIZE - ByteSlice::GetHeadSize() - sizeof(Chaine...
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `Close`

```

    void Close();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `CreateSlice`

```

    ByteSlice *CreateSlice(u32 size);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `chunk_size`

```
    u32 slice_size = prev + (prev >> 2) - ByteSlice::GetHeadSize();
    u32 chunk_size = DEFAULT_CHUNK_SIZE - ByteSlice::GetHeadSize() - sizeof(Chaine...
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `class`

```

export class ByteSliceWriter {
public:
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `const`

```
public:
    constexpr static u32 MIN_SLICE_SIZE = ByteSlice::GetHeadSize();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `constexpr`

```
public:
    constexpr static u32 MIN_SLICE_SIZE = ByteSlice::GetHeadSize();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## D

### `DEFAULT_CHUNK_SIZE`

```
    u32 slice_size = prev + (prev >> 2) - ByteSlice::GetHeadSize();
    u32 chunk_size = DEFAULT_CHUNK_SIZE - ByteSlice::GetHeadSize() - sizeof(Chaine...
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `DeAllocateByteSliceList`

```

    void DeAllocateByteSliceList(ByteSliceList *&byte_slice_list);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `Dump`

```

    void Dump(const std::shared_ptr<FileWriter> &file);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `data_`

```
    ByteSlice *slice = GetSliceForWrite<u8>();
    slice->data_[slice->size_] = value;
    slice->size_ = slice->size_ + 1;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `default_values`

```
import :memory_chunk;
import :default_values;
import :file_writer;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `delete`

```
inline void ByteSliceWriter::DeAllocateByteSliceList(ByteSliceList *&byte_slice_list) {
    delete byte_slice_list;
    byte_slice_list = nullptr;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## E

### `end`

```

    void Write(const ByteSliceList &src, u32 start, u32 end);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `export`

```
export module infinity_core:byte_slice_writer;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## F

### `FileReader`

```

    void Load(const std::shared_ptr<FileReader> &file, u32 size);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `FileWriter`

```

    void Dump(const std::shared_ptr<FileWriter> &file);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `file`

```
import :default_values;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :infinity_exception;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `file_writer`

```
import :default_values;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## G

### `GetAllocatedSize`

```

    u32 GetAllocatedSize() const { return allocated_size_; }

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `GetByteSliceList`

```

    ByteSliceList *GetByteSliceList() { return slice_list_; }

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `GetHeadSize`

```
public:
    constexpr static u32 MIN_SLICE_SIZE = ByteSlice::GetHeadSize();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `GetIncrementedSliceSize`

```

    u32 GetIncrementedSliceSize(u32 prevSliceSize);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `GetSize`

```

    size_t GetSize() const;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `GetSliceForWrite`

```
    template <typename T>
    ByteSlice *GetSliceForWrite();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `GetTail`

```
inline ByteSlice *ByteSliceWriter::GetSliceForWrite() {
    ByteSlice *slice = slice_list_->GetTail();
    if (slice->size_ + sizeof(T) > last_slice_s...
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## I

### `IncrementTotalSize`

```
    slice->size_ = slice->size_ + 1;
    slice_list_->IncrementTotalSize(1);
}
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `i16`

```

    void WriteInt16(i16 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `i32`

```

    void WriteInt32(i32 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `import`

```

import :byte_slice;
import :memory_chunk;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `infinity`

```
export module infinity_core:byte_slice_writer;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:byte_slice_writer;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `infinity_exception`

```
import :file_reader;
import :infinity_exception;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `inline`

```

inline void ByteSliceWriter::WriteByte(u8 value) {
    ByteSlice *slice = GetSliceForWrite<u8>();
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `is_own_slice_list_`

```
    u32 last_slice_size_;
    bool is_own_slice_list_;
    u32 allocated_size_;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## L

### `Load`

```

    void Load(const std::shared_ptr<FileReader> &file, u32 size);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `last_slice_size`

```
    ByteSliceList *slice_list_;
    u32 last_slice_size_;
    bool is_own_slice_list_;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `last_slice_size_`

```
    ByteSliceList *slice_list_;
    u32 last_slice_size_;
    bool is_own_slice_list_;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `len`

```

    void Write(const void *value, size_t len);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## M

### `MIN_SLICE_SIZE`

```
public:
    constexpr static u32 MIN_SLICE_SIZE = ByteSlice::GetHeadSize();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `memory_chunk`

```
import :byte_slice;
import :memory_chunk;
import :default_values;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `min_slice_size`

```
public:
    ByteSliceWriter(u32 min_slice_size = MIN_SLICE_SIZE);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `module`

```
export module infinity_core:byte_slice_writer;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `new`

```

inline ByteSliceList *ByteSliceWriter::AllocateByteSliceList() { return new ByteSliceList(); }

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `nullptr`

```
    delete byte_slice_list;
    byte_slice_list = nullptr;
}
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## O

### `operator`

```

    ByteSliceWriter &operator=(const ByteSliceWriter &other);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `other`

```
private:
    ByteSliceWriter(const ByteSliceWriter &other);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## P

### `prev`

```

    u32 GetIncrementedSliceSize(u32 prevSliceSize);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `private`

```

private:
    ByteSliceWriter(const ByteSliceWriter &other);
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `public`

```
export class ByteSliceWriter {
public:
    constexpr static u32 MIN_SLICE_SIZE = ByteSlice::GetHeadSize();
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## R

### `Reset`

```

    void Reset();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `return`

```

    ByteSliceList *GetByteSliceList() { return slice_list_; }

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## S

### `SnapShot`

```

    void SnapShot(ByteSliceWriter &byteSliceWriter) const;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `shared_ptr`

```

    void Dump(const std::shared_ptr<FileWriter> &file);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `size`

```
public:
    ByteSliceWriter(u32 min_slice_size = MIN_SLICE_SIZE);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `size_`

```

    void Write(const void *value, size_t len);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `size_t`

```

    void Write(const void *value, size_t len);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `sizeof`

```
    *(i16 *)(slice->data_ + slice->size_) = value;
    slice->size_ = slice->size_ + sizeof(i16);
    slice_list_->IncrementTotalSize(sizeof(i16));
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `slice`

```
export module infinity_core:byte_slice_writer;

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `slice_list_`

```

    ByteSliceList *GetByteSliceList() { return slice_list_; }

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `slice_size`

```
public:
    ByteSliceWriter(u32 min_slice_size = MIN_SLICE_SIZE);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `src`

```

    void Write(ByteSliceList &src);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `start`

```

    void Write(const ByteSliceList &src, u32 start, u32 end);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `static`

```
public:
    constexpr static u32 MIN_SLICE_SIZE = ByteSlice::GetHeadSize();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `std`

```

    void Dump(const std::shared_ptr<FileWriter> &file);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## T

### `template`

```

    template <typename T>
    void Write(T value);
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `typename`

```

    template <typename T>
    void Write(T value);
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## U

### `u32`

```
public:
    constexpr static u32 MIN_SLICE_SIZE = ByteSlice::GetHeadSize();

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `u64`

```

    u32 WriteVLong(u64 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## V

### `value`

```
import :memory_chunk;
import :default_values;
import :file_writer;
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `void`

```
public:
    void WriteByte(u8 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


## W

### `Write`

```

export class ByteSliceWriter {
public:
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `WriteByte`

```
public:
    void WriteByte(u8 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `WriteInt16`

```

    void WriteInt16(i16 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `WriteInt32`

```

    void WriteInt32(i32 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `WriteUInt32`

```

    void WriteUInt32(u32 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `WriteVInt`

```

    u32 WriteVInt(u32 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `WriteVLong`

```

    u32 WriteVLong(u64 value);

```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)

### `while`

```
    u32 len = 1;
    while (value > 0x7F) {
        WriteByte(0x80 | (value & 0x7F));
```

[↑ Back to docs](byte_slice_writer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
