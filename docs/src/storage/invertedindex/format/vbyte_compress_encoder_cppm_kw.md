# Keywords Index: vbyte_compress_encoder.cppm

**Source:** `src/storage/invertedindex/format/vbyte_compress_encoder.cppm`
**Total Keywords:** 36

---


## B

### `ByteSliceReader`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `ByteSliceWriter`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `byte_slice_reader`

```

import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `byte_slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## C

### `class`

```
export template <typename T>
class VByteIntEncoder {
public:
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `const`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## D

### `Decode`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `default`

```
public:
    VByteIntEncoder() = default;
    ~VByteIntEncoder() = default;
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `dest`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `dest_len`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## E

### `Encode`

```
export template <typename T>
class VByteIntEncoder {
public:
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `export`

```
export module infinity_core:vbyte_compress_encoder;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## F

### `for`

```
    slice_writer.WriteByte((u8)src_len);
    for (u32 i = 0; i < src_len; ++i) {
        len += slice_writer.WriteVInt(src[i]);
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## I

### `import`

```

import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:vbyte_compress_encoder;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:vbyte_compress_encoder;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `inline`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## L

### `len`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## M

### `module`

```
export module infinity_core:vbyte_compress_encoder;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## P

### `public`

```
class VByteIntEncoder {
public:
    VByteIntEncoder() = default;
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## R

### `ReadByte`

```
u32 VByteIntEncoder<T>::Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const {
    u32 len = slice_reader.ReadByte();
    for (u32 i = 0...
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `ReadVUInt32`

```
    for (u32 i = 0; i < len; ++i) {
        dest[i] = slice_reader.ReadVUInt32();
    }
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `return`

```
    }
    return len;
}
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## S

### `slice_reader`

```

import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `src`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `src_len`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## T

### `T`

```

export template <typename T>
class VByteIntEncoder {
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `template`

```

export template <typename T>
class VByteIntEncoder {
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `typename`

```

export template <typename T>
class VByteIntEncoder {
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## U

### `u32`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## V

### `VByteIntEncoder`

```
export template <typename T>
class VByteIntEncoder {
public:
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `vbyte_compress_encoder`

```
export module infinity_core:vbyte_compress_encoder;

```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


## W

### `WriteByte`

```
    u32 len = 1;
    slice_writer.WriteByte((u8)src_len);
    for (u32 i = 0; i < src_len; ++i) {
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)

### `WriteVInt`

```
    for (u32 i = 0; i < src_len; ++i) {
        len += slice_writer.WriteVInt(src[i]);
    }
```

[↑ Back to docs](vbyte_compress_encoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
