# Keywords Index: posting_field.cppm

**Source:** `src/storage/invertedindex/format/posting_field.cppm`
**Total Keywords:** 92

---


## A

### `AddValue`

```

    void AddValue(PostingField *value) { values_.push_back(value); }

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `accumulate`

```
    size_t GetTotalSize() const {
        return std::accumulate(values_.begin(), values_.end(), 0, [](size_t sum, PostingField *field) { return sum +...
```

[↑ Back to docs](posting_field_cppm_docs.md)


## B

### `ByteSliceReader`

```

    virtual u32 Decode(u8 *dest, u32 dest_len, ByteSliceReader &slice_reader) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `ByteSliceWriter`

```

    virtual u32 Encode(ByteSliceWriter &slice_writer, const u8 *src, u32 len) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `begin`

```
    size_t GetTotalSize() const {
        return std::accumulate(values_.begin(), values_.end(), 0, [](size_t sum, PostingField *field) { return sum +...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `byte_slice_reader`

```
import :fastpfor;
import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `byte_slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;
import :no_compress_encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)


## C

### `const`

```

    virtual size_t GetSize() const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)


## D

### `Decode`

```

    virtual u32 Decode(u8 *dest, u32 dest_len, ByteSliceReader &slice_reader) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `delete`

```
        for (size_t i = 0; i < values_.size(); ++i) {
            delete values_[i];
        }
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `dest`

```

    virtual u32 Decode(u8 *dest, u32 dest_len, ByteSliceReader &slice_reader) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `dest_len`

```

    virtual u32 Decode(u8 *dest, u32 dest_len, ByteSliceReader &slice_reader) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)


## E

### `Encode`

```

    virtual u32 Encode(ByteSliceWriter &slice_writer, const u8 *src, u32 len) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `Encoder`

```

// export typedef IntEncoder<u32, NewPForDeltaCompressor> Int32Encoder;
export typedef IntEncoder<u32, SIMDBitPacking> Int32Encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `EncoderTypeTraits`

```
template <typename T>
struct EncoderTypeTraits {
    struct UnknownType {};
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `encoder_`

```
    u32 Encode(ByteSliceWriter &slice_writer, const u8 *src, u32 len) const override {
        return encoder_->Encode(slice_writer, (const T *)src, l...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `end`

```
    size_t GetTotalSize() const {
        return std::accumulate(values_.begin(), values_.end(), 0, [](size_t sum, PostingField *field) { return sum +...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `enum`

```
export struct PostingField {
    enum ValueType {
        UNKNOWN,
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `export`

```
export module infinity_core:posting_field;

```

[↑ Back to docs](posting_field_cppm_docs.md)


## F

### `fastpfor`

```
import :int_encoder;
import :fastpfor;
import :byte_slice_reader;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `field`

```
export module infinity_core:posting_field;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `for`

```
import :int_encoder;
import :fastpfor;
import :byte_slice_reader;
```

[↑ Back to docs](posting_field_cppm_docs.md)


## G

### `GetDocIDEncoder`

```

export const Int32Encoder *GetDocIDEncoder();

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `GetDocPayloadEncoder`

```

export const Int16Encoder *GetDocPayloadEncoder();

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `GetPosListEncoder`

```

export const Int32Encoder *GetPosListEncoder();

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `GetSize`

```

    virtual size_t GetSize() const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `GetSkipListEncoder`

```

export const Int32Encoder *GetSkipListEncoder();

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `GetTFEncoder`

```

export const Int32Encoder *GetTFEncoder();

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `GetTermPercentageEncoder`

```

export const Int16Encoder *GetTermPercentageEncoder();

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `GetTotalSize`

```

    size_t GetTotalSize() const {
        return std::accumulate(values_.begin(), values_.end(), 0, [](size_t sum, PostingField *field) { return sum ...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `GetValue`

```

    PostingField *GetValue(size_t index) const { return values_[index]; }

```

[↑ Back to docs](posting_field_cppm_docs.md)


## I

### `Int16Encoder`

```
export typedef IntEncoder<u32, SIMDBitPacking> Int32Encoder;
export typedef IntEncoder<u16, NewPForDeltaCompressor> Int16Encoder;
export typedef NoCom...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `Int32Encoder`

```

// export typedef IntEncoder<u32, NewPForDeltaCompressor> Int32Encoder;
export typedef IntEncoder<u32, SIMDBitPacking> Int32Encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `IntEncoder`

```

// export typedef IntEncoder<u32, NewPForDeltaCompressor> Int32Encoder;
export typedef IntEncoder<u32, SIMDBitPacking> Int32Encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `import`

```

import :int_encoder;
import :fastpfor;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `index`

```

    PostingField *GetValue(size_t index) const { return values_[index]; }

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `infinity`

```
export module infinity_core:posting_field;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:posting_field;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `int_encoder`

```

import :int_encoder;
import :fastpfor;
```

[↑ Back to docs](posting_field_cppm_docs.md)


## L

### `len`

```

    virtual u32 Encode(ByteSliceWriter &slice_writer, const u8 *src, u32 len) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `location_`

```

    u32 location_;
    u32 offset_;
```

[↑ Back to docs](posting_field_cppm_docs.md)


## M

### `module`

```
export module infinity_core:posting_field;

```

[↑ Back to docs](posting_field_cppm_docs.md)


## N

### `NewPForDeltaCompressor`

```

// export typedef IntEncoder<u32, NewPForDeltaCompressor> Int32Encoder;
export typedef IntEncoder<u32, SIMDBitPacking> Int32Encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `NoCompressEncoder`

```
export typedef IntEncoder<u16, NewPForDeltaCompressor> Int16Encoder;
export typedef NoCompressIntEncoder<u32> NoCompressEncoder;
export typedef VByteI...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `NoCompressIntEncoder`

```
export typedef IntEncoder<u16, NewPForDeltaCompressor> Int16Encoder;
export typedef NoCompressIntEncoder<u32> NoCompressEncoder;
export typedef VByteI...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `NoCompressPostingField`

```
export template <typename T>
struct NoCompressPostingField : public PostingField {

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `no_compress_encoder`

```
import :byte_slice_writer;
import :no_compress_encoder;
import :vbyte_compress_encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `nullptr`

```

    const Encoder *encoder_{nullptr};
};
```

[↑ Back to docs](posting_field_cppm_docs.md)


## O

### `offset_`

```
    u32 location_;
    u32 offset_;
};
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `override`

```

    size_t GetSize() const override { return sizeof(T); }

```

[↑ Back to docs](posting_field_cppm_docs.md)


## P

### `PostingField`

```

export struct PostingField {
    enum ValueType {
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `PostingFields`

```

export struct PostingFields {
    virtual ~PostingFields() {
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `posting_field`

```
export module infinity_core:posting_field;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `public`

```
export template <typename T>
struct TypedPostingField : public PostingField {
    typedef typename EncoderTypeTraits<T>::Encoder Encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `push_back`

```

    void AddValue(PostingField *value) { values_.push_back(value); }

```

[↑ Back to docs](posting_field_cppm_docs.md)


## R

### `return`

```

    size_t GetSize() const override { return sizeof(T); }

```

[↑ Back to docs](posting_field_cppm_docs.md)


## S

### `SIMDBitPacking`

```
// export typedef IntEncoder<u32, NewPForDeltaCompressor> Int32Encoder;
export typedef IntEncoder<u32, SIMDBitPacking> Int32Encoder;
export typedef In...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `size`

```

    virtual size_t GetSize() const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `size_t`

```

    virtual size_t GetSize() const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `sizeof`

```

    size_t GetSize() const override { return sizeof(T); }

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `slice_reader`

```
import :fastpfor;
import :byte_slice_reader;
import :byte_slice_writer;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `slice_writer`

```
import :byte_slice_reader;
import :byte_slice_writer;
import :no_compress_encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `src`

```

    virtual u32 Encode(ByteSliceWriter &slice_writer, const u8 *src, u32 len) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `static`

```
struct ValueTypeTraits {
    static const PostingField::ValueType TYPE = PostingField::UNKNOWN;
};
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `std`

```
    size_t GetTotalSize() const {
        return std::accumulate(values_.begin(), values_.end(), 0, [](size_t sum, PostingField *field) { return sum +...
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `struct`

```

export struct PostingField {
    enum ValueType {
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `sum`

```
    size_t GetTotalSize() const {
        return std::accumulate(values_.begin(), values_.end(), 0, [](size_t sum, PostingField *field) { return sum +...
```

[↑ Back to docs](posting_field_cppm_docs.md)


## T

### `T`

```
export struct PostingField {
    enum ValueType {
        UNKNOWN,
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `TYPE`

```
struct ValueTypeTraits {
    static const PostingField::ValueType TYPE = PostingField::UNKNOWN;
};
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `TypedPostingField`

```
export template <typename T>
struct TypedPostingField : public PostingField {
    typedef typename EncoderTypeTraits<T>::Encoder Encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `template`

```

template <typename T>
struct ValueTypeTraits {
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `typedef`

```

// export typedef IntEncoder<u32, NewPForDeltaCompressor> Int32Encoder;
export typedef IntEncoder<u32, SIMDBitPacking> Int32Encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `typename`

```

template <typename T>
struct ValueTypeTraits {
```

[↑ Back to docs](posting_field_cppm_docs.md)


## U

### `U16`

```
        UNKNOWN,
        U16,
        U32,
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `U32`

```
        U16,
        U32,
    };
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `UNKNOWN`

```
    enum ValueType {
        UNKNOWN,
        U16,
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `UnknownType`

```
struct EncoderTypeTraits {
    struct UnknownType {};
    typedef UnknownType Encoder;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `u16`

```
template <>
struct ValueTypeTraits<u16> {
    static const PostingField::ValueType TYPE = PostingField::U16;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `u32`

```

    virtual u32 Encode(ByteSliceWriter &slice_writer, const u8 *src, u32 len) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `u8`

```

    virtual u32 Encode(ByteSliceWriter &slice_writer, const u8 *src, u32 len) const = 0;

```

[↑ Back to docs](posting_field_cppm_docs.md)


## V

### `VByteCompressEncoder`

```
export typedef NoCompressIntEncoder<u32> NoCompressEncoder;
export typedef VByteIntEncoder<u32> VByteCompressEncoder;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `VByteCompressPostingField`

```
export template <typename T>
struct VByteCompressPostingField : public PostingField {

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `VByteIntEncoder`

```
export typedef NoCompressIntEncoder<u32> NoCompressEncoder;
export typedef VByteIntEncoder<u32> VByteCompressEncoder;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `ValueType`

```
export struct PostingField {
    enum ValueType {
        UNKNOWN,
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `ValueTypeTraits`

```
template <typename T>
struct ValueTypeTraits {
    static const PostingField::ValueType TYPE = PostingField::UNKNOWN;
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `value`

```
    virtual ~PostingFields() {
        for (size_t i = 0; i < values_.size(); ++i) {
            delete values_[i];
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `values_`

```
    virtual ~PostingFields() {
        for (size_t i = 0; i < values_.size(); ++i) {
            delete values_[i];
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `vbyte_compress_encoder`

```
import :no_compress_encoder;
import :vbyte_compress_encoder;

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `vector`

```

    std::vector<PostingField *> values_;
};
```

[↑ Back to docs](posting_field_cppm_docs.md)

### `virtual`

```
    };
    virtual ~PostingField() {}

```

[↑ Back to docs](posting_field_cppm_docs.md)

### `void`

```

    void AddValue(PostingField *value) { values_.push_back(value); }

```

[↑ Back to docs](posting_field_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
