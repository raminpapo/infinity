# Keywords Index: posting_field_impl.cpp

**Source:** `src/storage/invertedindex/format/posting_field_impl.cpp`
**Total Keywords:** 39

---


## C

### `const`

```

const Int32Encoder *GetDocIDEncoder() { return EncoderProvider::GetInstance()->GetInt32Encoder(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## E

### `EncoderProvider`

```

struct EncoderProvider {
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## G

### `GetDocIDEncoder`

```

const Int32Encoder *GetDocIDEncoder() { return EncoderProvider::GetInstance()->GetInt32Encoder(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetDocPayloadEncoder`

```

const Int16Encoder *GetDocPayloadEncoder() { return EncoderProvider::GetInstance()->GetInt16Encoder(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetInstance`

```

    static EncoderProvider *GetInstance() {
        static EncoderProvider instance;
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetInt16Encoder`

```

    Int16Encoder *GetInt16Encoder() { return int16_encoder_.get(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetInt32Encoder`

```

    Int32Encoder *GetInt32Encoder() { return int32_encoder_.get(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetNoCompressEncoder`

```

    NoCompressEncoder *GetNoCompressEncoder() { return no_compress_encoder_.get(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetPosListEncoder`

```

const Int32Encoder *GetPosListEncoder() { return EncoderProvider::GetInstance()->GetInt32Encoder(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetSkipListEncoder`

```

const Int32Encoder *GetSkipListEncoder() { return EncoderProvider::GetInstance()->GetInt32Encoder(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetTFEncoder`

```

const Int32Encoder *GetTFEncoder() { return EncoderProvider::GetInstance()->GetInt32Encoder(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetTermPercentageEncoder`

```

const Int16Encoder *GetTermPercentageEncoder() { return EncoderProvider::GetInstance()->GetInt16Encoder(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `GetVByteCompressEncoder`

```

    VByteCompressEncoder *GetVByteCompressEncoder() { return vbyte_compress_encoder_.get(); }
};
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `get`

```

    Int32Encoder *GetInt32Encoder() { return int32_encoder_.get(); }

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## I

### `Int16Encoder`

```
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
    std::unique_ptr<Int16Encoder> int16_encoder_ = std::make_uniq...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `Int32Encoder`

```
struct EncoderProvider {
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
    std::unique_ptr<Int16Encoder> int16_...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `impl`

```
module infinity_core:posting_field.impl;

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `import`

```

import :posting_field;
import :int_encoder;
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:posting_field.impl;

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:posting_field.impl;

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `instance`

```
    static EncoderProvider *GetInstance() {
        static EncoderProvider instance;
        return &instance;
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `int16_encoder_`

```
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
    std::unique_ptr<Int16Encoder> int16_encoder_ = std::make_uniq...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `int32_encoder_`

```
struct EncoderProvider {
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
    std::unique_ptr<Int16Encoder> int16_...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `int_encoder`

```
import :posting_field;
import :int_encoder;
import :no_compress_encoder;
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## M

### `make_unique`

```
struct EncoderProvider {
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
    std::unique_ptr<Int16Encoder> int16_...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `module`

```
module infinity_core:posting_field.impl;

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## N

### `NoCompressEncoder`

```
    std::unique_ptr<Int16Encoder> int16_encoder_ = std::make_unique<Int16Encoder>();
    std::unique_ptr<NoCompressEncoder> no_compress_encoder_ = std...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `no_compress_encoder`

```
import :int_encoder;
import :no_compress_encoder;
import :vbyte_compress_encoder;
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `no_compress_encoder_`

```
    std::unique_ptr<Int16Encoder> int16_encoder_ = std::make_unique<Int16Encoder>();
    std::unique_ptr<NoCompressEncoder> no_compress_encoder_ = std...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## P

### `posting_field`

```
module infinity_core:posting_field.impl;

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## R

### `return`

```
        static EncoderProvider instance;
        return &instance;
    }
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## S

### `static`

```

    static EncoderProvider *GetInstance() {
        static EncoderProvider instance;
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `std`

```
struct EncoderProvider {
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
    std::unique_ptr<Int16Encoder> int16_...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `struct`

```

struct EncoderProvider {
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## U

### `unique_ptr`

```
struct EncoderProvider {
    std::unique_ptr<Int32Encoder> int32_encoder_ = std::make_unique<Int32Encoder>();
    std::unique_ptr<Int16Encoder> int16_...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


## V

### `VByteCompressEncoder`

```
    std::unique_ptr<NoCompressEncoder> no_compress_encoder_ = std::make_unique<NoCompressEncoder>();
    std::unique_ptr<VByteCompressEncoder> vbyte_c...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `vbyte_compress_encoder`

```
import :no_compress_encoder;
import :vbyte_compress_encoder;

```

[↑ Back to docs](posting_field_impl_cpp_docs.md)

### `vbyte_compress_encoder_`

```
    std::unique_ptr<NoCompressEncoder> no_compress_encoder_ = std::make_unique<NoCompressEncoder>();
    std::unique_ptr<VByteCompressEncoder> vbyte_c...
```

[↑ Back to docs](posting_field_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
