# Keywords Index: no_compress_encoder.cppm

**Source:** `src/storage/invertedindex/format/no_compress_encoder.cppm`
**Total Keywords:** 38

---


## B

### `ByteSliceReader`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `ByteSliceWriter`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `byte_slice_reader`

```

import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `byte_slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## C

### `class`

```
export template <typename T>
class NoCompressIntEncoder {
public:
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `const`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## D

### `Decode`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `default`

```
public:
    NoCompressIntEncoder() = default;
    ~NoCompressIntEncoder() = default;
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `dest`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `dest_len`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## E

### `Encode`

```
export template <typename T>
class NoCompressIntEncoder {
public:
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `encode_len`

```
u32 NoCompressIntEncoder<T>::Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const {
    u32 encode_len = 0;
    slice_writer.WriteBy...
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `export`

```
export module infinity_core:no_compress_encoder;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## I

### `import`

```

import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:no_compress_encoder;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:no_compress_encoder;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `inline`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## M

### `module`

```
export module infinity_core:no_compress_encoder;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## N

### `NoCompressIntEncoder`

```
export template <typename T>
class NoCompressIntEncoder {
public:
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `no_compress_encoder`

```
export module infinity_core:no_compress_encoder;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## P

### `public`

```
class NoCompressIntEncoder {
public:
    NoCompressIntEncoder() = default;
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## R

### `Read`

```

    inline u32 Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const;
};
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `ReadByte`

```
u32 NoCompressIntEncoder<T>::Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const {
    u32 read_count = slice_reader.ReadByte();
    sl...
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `read_count`

```
u32 NoCompressIntEncoder<T>::Decode(T *dest, u32 dest_len, ByteSliceReader &slice_reader) const {
    u32 read_count = slice_reader.ReadByte();
    sl...
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `return`

```
    slice_writer.Write((const void *)src, src_len * sizeof(T));
    return encode_len + src_len * sizeof(T);
}
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## S

### `sizeof`

```
    slice_writer.WriteByte((u8)src_len);
    encode_len += sizeof(u8);
    slice_writer.Write((const void *)src, src_len * sizeof(T));
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `slice_reader`

```

import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `src`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `src_len`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## T

### `T`

```

export template <typename T>
class NoCompressIntEncoder {
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `template`

```

export template <typename T>
class NoCompressIntEncoder {
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `typename`

```

export template <typename T>
class NoCompressIntEncoder {
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## U

### `u32`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## V

### `void`

```
    encode_len += sizeof(u8);
    slice_writer.Write((const void *)src, src_len * sizeof(T));
    return encode_len + src_len * sizeof(T);
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


## W

### `Write`

```

    inline u32 Encode(ByteSliceWriter &slice_writer, const T *src, u32 src_len) const;

```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)

### `WriteByte`

```
    u32 encode_len = 0;
    slice_writer.WriteByte((u8)src_len);
    encode_len += sizeof(u8);
```

[↑ Back to docs](no_compress_encoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
