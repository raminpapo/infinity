# Keywords Index: int_encoder.cppm

**Source:** `src/storage/common/int_encoder.cppm`
**Total Keywords:** 87

---


## A

### `after`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](int_encoder_cppm_docs.md)


## B

### `ByteSliceReader`

```
    // return number of elements
    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `ByteSliceWriter`

```
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src,...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `buf_ptr`

```
    assert(comp_len <= ENCODER_BUFFER_BYTE_SIZE);
    void *buf_ptr = buffer;
    size_t len = slice_reader.ReadMayCopy(buf_ptr, comp_len);
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `buffer`

```
inline u32 IntEncoder<T, Compressor>::Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const {
    u8 buffer[ENCODER_BUFFER_BYTE_SIZE]...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `byte_slice_reader`

```

import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `byte_slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;
import :infinity_exception;
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `bytes`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## C

### `Codec`

```

export template <FastPForCodec Codec>
class IntEncoder<u32, FastPForWrapper<Codec>> {
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `Compress`

```

// export using NewPForDeltaCompressor = indexlib::NewPForDeltaCompressor;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `Compressor`

```

// export using NewPForDeltaCompressor = indexlib::NewPForDeltaCompressor;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `clang`

```

// // wait for clang fix
// #ifndef PARESER_USE_STD_MODULE
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `class`

```
export template <typename T, typename Compressor>
class IntEncoder {
public:
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `comp_len`

```
    u32 header = (u32)slice_reader.PeekInt32();
    size_t comp_len = compressor_.GetCompressedLength(header) * sizeof(u32);
    assert(comp_len <= EN...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `compat`

```
// import std;
// import std.compat;
// #endif
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `compression`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `compressor_`

```
private:
    Compressor compressor_{};
};
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `const`

```
public:
    const static size_t ENCODER_BUFFER_SIZE = 1024;
    const static size_t ENCODER_BUFFER_BYTE_SIZE = ENCODER_BUFFER_SIZE * sizeof(u32);
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `count`

```
    size_t destlen = dest_len;
    u32 count = comp_len / sizeof(u32);
    compressor_.Decompress((const u32 *)buf_ptr, count, dest, destlen);
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## D

### `Decode`

```
    // return number of elements
    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `Decompress`

```
    }
    return (u32)compressor_.Decompress(dest, dest_len, (const u32 *)buf_ptr, comp_len);
}
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `define`

```
// #ifndef PARESER_USE_STD_MODULE
// #define PARESER_USE_STD_MODULE 1
// import std;
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `dest`

```
    // return number of elements
    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `dest_len`

```
    // return number of elements
    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `destlen`

```
    }
    size_t destlen = dest_len;
    u32 count = comp_len / sizeof(u32);
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## E

### `ENCODER_BUFFER_BYTE_SIZE`

```
    const static size_t ENCODER_BUFFER_SIZE = 1024;
    const static size_t ENCODER_BUFFER_BYTE_SIZE = ENCODER_BUFFER_SIZE * sizeof(u32);

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `ENCODER_BUFFER_SIZE`

```
public:
    const static size_t ENCODER_BUFFER_SIZE = 1024;
    const static size_t ENCODER_BUFFER_BYTE_SIZE = ENCODER_BUFFER_SIZE * sizeof(u32);
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `Encode`

```
export template <typename T, typename Compressor>
class IntEncoder {
public:
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `elements`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `encode_len`

```
    len = compressor_.Compress((u32 *)buffer, ENCODER_BUFFER_SIZE, src, src_len, true);
    u32 encode_len = len * sizeof(u32);
    slice_writer.Write...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `endif`

```
// import std.compat;
// #endif

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `export`

```

export module infinity_core:int_encoder;

```

[↑ Back to docs](int_encoder_cppm_docs.md)


## F

### `FAILEDF`

```
    if (len != comp_len) {
        UnrecoverableError("Decode posting FAILEDF");
    }
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `FastPForCodec`

```

export template <FastPForCodec Codec>
class IntEncoder<u32, FastPForWrapper<Codec>> {
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `FastPForWrapper`

```
export template <FastPForCodec Codec>
class IntEncoder<u32, FastPForWrapper<Codec>> {
public:
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `fastpfor`

```
import :infinity_exception;
import :fastpfor;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `fix`

```

// // wait for clang fix
// #ifndef PARESER_USE_STD_MODULE
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `for`

```

// // wait for clang fix
// #ifndef PARESER_USE_STD_MODULE
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## G

### `GetCompressedLength`

```
    u32 header = (u32)slice_reader.PeekInt32();
    size_t comp_len = compressor_.GetCompressedLength(header) * sizeof(u32);
    assert(comp_len <= EN...
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## H

### `header`

```
    u8 buffer[ENCODER_BUFFER_BYTE_SIZE];
    u32 header = (u32)slice_reader.PeekInt32();
    size_t comp_len = compressor_.GetCompressedLength(header)...
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## I

### `IntEncoder`

```
export template <typename T, typename Compressor>
class IntEncoder {
public:
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `ifndef`

```
// // wait for clang fix
// #ifndef PARESER_USE_STD_MODULE
// #define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `import`

```
// #define PARESER_USE_STD_MODULE 1
// import std;
// import std.compat;
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `indexlib`

```

// export using NewPForDeltaCompressor = indexlib::NewPForDeltaCompressor;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `infinity`

```

export module infinity_core:int_encoder;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:int_encoder;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `infinity_exception`

```
import :byte_slice_writer;
import :infinity_exception;
import :fastpfor;
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `inline`

```
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src,...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `int_encoder`

```

export module infinity_core:int_encoder;

```

[↑ Back to docs](int_encoder_cppm_docs.md)


## L

### `len`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](int_encoder_cppm_docs.md)


## N

### `NewPForDeltaCompressor`

```

// export using NewPForDeltaCompressor = indexlib::NewPForDeltaCompressor;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `number`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```
// // wait for clang fix
// #ifndef PARESER_USE_STD_MODULE
// #define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `PeekInt32`

```
    u8 buffer[ENCODER_BUFFER_BYTE_SIZE];
    u32 header = (u32)slice_reader.PeekInt32();
    size_t comp_len = compressor_.GetCompressedLength(header)...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `posting`

```
    if (len != comp_len) {
        UnrecoverableError("Decode posting FAILEDF");
    }
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `private`

```

private:
    Compressor compressor_{};
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `public`

```
class IntEncoder {
public:
    const static size_t ENCODER_BUFFER_SIZE = 1024;
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## R

### `ReadByte`

```
    u8 buffer[ENCODER_BUFFER_BYTE_SIZE];
    u32 comp_len = slice_reader.ReadByte();
    void *buf_ptr = buffer;
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `ReadMayCopy`

```
    void *buf_ptr = buffer;
    size_t len = slice_reader.ReadMayCopy(buf_ptr, comp_len);
    if (len != comp_len) {
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `Return`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `return`

```

    // return number of elements
    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## S

### `size_t`

```
public:
    const static size_t ENCODER_BUFFER_SIZE = 1024;
    const static size_t ENCODER_BUFFER_BYTE_SIZE = ENCODER_BUFFER_SIZE * sizeof(u32);
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `sizeof`

```
    const static size_t ENCODER_BUFFER_SIZE = 1024;
    const static size_t ENCODER_BUFFER_BYTE_SIZE = ENCODER_BUFFER_SIZE * sizeof(u32);

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `slice_reader`

```

import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;
import :infinity_exception;
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `src`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `src_len`

```
public:
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `static`

```
public:
    const static size_t ENCODER_BUFFER_SIZE = 1024;
    const static size_t ENCODER_BUFFER_BYTE_SIZE = ENCODER_BUFFER_SIZE * sizeof(u32);
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `std`

```
// #define PARESER_USE_STD_MODULE 1
// import std;
// import std.compat;
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## T

### `T`

```
// // wait for clang fix
// #ifndef PARESER_USE_STD_MODULE
// #define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `template`

```

export template <typename T, typename Compressor>
class IntEncoder {
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `true`

```
    u32 len;
    len = compressor_.Compress((u32 *)buffer, ENCODER_BUFFER_SIZE, src, src_len, true);
    u32 encode_len = len * sizeof(u32);
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `typename`

```

export template <typename T, typename Compressor>
class IntEncoder {
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## U

### `UnrecoverableError`

```
    if (len != comp_len) {
        UnrecoverableError("Decode posting FAILEDF");
    }
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `u32`

```
    const static size_t ENCODER_BUFFER_SIZE = 1024;
    const static size_t ENCODER_BUFFER_BYTE_SIZE = ENCODER_BUFFER_SIZE * sizeof(u32);

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `u8`

```
inline u32 IntEncoder<T, Compressor>::Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const {
    u8 buffer[ENCODER_BUFFER_BYTE_SIZE]...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `using`

```

// export using NewPForDeltaCompressor = indexlib::NewPForDeltaCompressor;

```

[↑ Back to docs](int_encoder_cppm_docs.md)


## V

### `virtual`

```
    IntEncoder() {}
    virtual ~IntEncoder() {}

```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `void`

```
    assert(comp_len <= ENCODER_BUFFER_BYTE_SIZE);
    void *buf_ptr = buffer;
    size_t len = slice_reader.ReadMayCopy(buf_ptr, comp_len);
```

[↑ Back to docs](int_encoder_cppm_docs.md)


## W

### `Write`

```
    // src_len: number of elements in src. Return number of bytes after compression
    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src,...
```

[↑ Back to docs](int_encoder_cppm_docs.md)

### `wait`

```

// // wait for clang fix
// #ifndef PARESER_USE_STD_MODULE
```

[↑ Back to docs](int_encoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
