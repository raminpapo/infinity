# Keywords Index: vbyte_compressor.cppm

**Source:** `src/storage/common/vbyte_compressor.cppm`
**Total Keywords:** 62

---


## A

### `always`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `and`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `auto`

```
    u32 l = 0;
    auto b = ReadByte(input_byte, l);
    u32 i = b & 0x7F;
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## B

### `byte`

```
export module infinity_core:vbyte_compressor;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## C

### `char`

```

    static void WriteVUInt32(u32 value, char *&cursor);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `check`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `class`

```

export class VByteCompressor {
public:
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `const`

```
private:
    static u8 ReadByte(const u8 *input_byte, u32 &pos);
    static void WriteByte(u8 *output_byte, u32 &pos, u8 value);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `constexpr`

```
T VByteCompressor::ReadVInt(Iterator &in) {
    constexpr T MASK = 0x80;
    T out = *in;
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `cursor`

```

    static void WriteVUInt32(u32 value, char *&cursor);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## D

### `DecodeVInt32`

```

    static i32 DecodeVInt32(u8 *&input_byte, u32 &input_byte_length);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `DecodeVInt64`

```

    static i64 DecodeVInt64(u8 *&input_byte, u32 &input_byte_length);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `don`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## E

### `EncodeVInt32`

```
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `EncodeVInt64`

```

    static u32 EncodeVInt64(u8 *output_byte, i64 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `export`

```
export module infinity_core:vbyte_compressor;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## F

### `for`

```
    u32 i = b & 0x7F;
    for (i32 shift = 7; (b & 0x80) != 0; shift += 7) {
        b = ReadByte(input_byte, l);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## G

### `GetVInt32Length`

```

    static u32 GetVInt32Length(i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `GetVInt64Length`

```

    static u32 GetVInt64Length(i64 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## H

### `has`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## I

### `Iterator`

```

    template <typename T, typename Iterator>
    static T ReadVInt(Iterator &in);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `i32`

```
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `i64`

```

    static u32 EncodeVInt64(u8 *output_byte, i64 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `infinity`

```
export module infinity_core:vbyte_compressor;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:vbyte_compressor;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `inline`

```

inline u8 VByteCompressor::ReadByte(const u8 *input_byte, u32 &pos) { return input_byte[pos++]; }

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `input_byte`

```

    static i32 DecodeVInt32(u8 *&input_byte, u32 &input_byte_length);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `input_byte_length`

```

    static i32 DecodeVInt32(u8 *&input_byte, u32 &input_byte_length);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `int`

```
    u32 value = byte & 0x7F;
    int shift = 7;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## L

### `last`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## M

### `MASK`

```
T VByteCompressor::ReadVInt(Iterator &in) {
    constexpr T MASK = 0x80;
    T out = *in;
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `MSB`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `module`

```
export module infinity_core:vbyte_compressor;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `need`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## O

### `out`

```
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `output_byte`

```
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## P

### `pos`

```
private:
    static u8 ReadByte(const u8 *input_byte, u32 &pos);
    static void WriteByte(u8 *output_byte, u32 &pos, u8 value);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `private`

```

private:
    static u8 ReadByte(const u8 *input_byte, u32 &pos);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `public`

```
export class VByteCompressor {
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## R

### `ReadByte`

```
private:
    static u8 ReadByte(const u8 *input_byte, u32 &pos);
    static void WriteByte(u8 *output_byte, u32 &pos, u8 value);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `ReadVInt`

```
    template <typename T, typename Iterator>
    static T ReadVInt(Iterator &in);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `ReadVUInt32`

```

    static u32 ReadVUInt32(char *&cursor);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `return`

```

inline u8 VByteCompressor::ReadByte(const u8 *input_byte, u32 &pos) { return input_byte[pos++]; }

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## S

### `shift`

```
    u32 value = byte & 0x7F;
    int shift = 7;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `static`

```
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `subtract`

```
    out += b << 28;
    // last byte always has MSB == 0, so we don't need to check and subtract
    // 0x80
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## T

### `template`

```

    template <typename T, typename Iterator>
    static T ReadVInt(Iterator &in);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `typename`

```

    template <typename T, typename Iterator>
    static T ReadVInt(Iterator &in);
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## U

### `u32`

```
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `u64`

```
    u8 l = 1;
    u64 ui = value;
    while ((ui & ~0x7F) != 0) {
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `u8`

```
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## V

### `VByteCompressor`

```

export class VByteCompressor {
public:
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `VSkip`

```
    template <typename T, typename Iterator>
    static void VSkip(Iterator &in);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `value`

```
public:
    static u32 EncodeVInt32(u8 *output_byte, i32 value);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `vbyte_compressor`

```
export module infinity_core:vbyte_compressor;

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `void`

```

    static void WriteVUInt32(u32 value, char *&cursor);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


## W

### `WriteByte`

```
    static u8 ReadByte(const u8 *input_byte, u32 &pos);
    static void WriteByte(u8 *output_byte, u32 &pos, u8 value);
};
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `WriteVUInt32`

```

    static void WriteVUInt32(u32 value, char *&cursor);

```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)

### `while`

```
    u32 ui = value;
    while ((ui & ~0x7F) != 0) {
        l++;
```

[↑ Back to docs](vbyte_compressor_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
