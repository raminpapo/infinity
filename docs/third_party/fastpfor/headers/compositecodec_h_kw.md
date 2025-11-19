# Keywords Index: compositecodec.h

**Source:** `third_party/fastpfor/headers/compositecodec.h`
**Total Keywords:** 86

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](compositecodec_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](compositecodec_h_docs.md)


## B

### `BlockSize`

```
    }
    const size_t roundedlength = length / Codec1::BlockSize * Codec1::BlockSize;
    size_t nvalue1 = nvalue;
```

[↑ Back to docs](compositecodec_h_docs.md)

### `Buffer`

```
      if (nvalue <= mynvalue1) {
        throw std::logic_error("Buffer contains more data than requested!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `buffer`

```
        throw std::logic_error(
            "Encode run over output buffer. Potential buffer overflow!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)


## C

### `CODEC`

```
 */
#ifndef COMPOSITECODEC_H_
#define COMPOSITECODEC_H_
```

[↑ Back to docs](compositecodec_h_docs.md)

### `COMPOSITECODEC_H_`

```
 */
#ifndef COMPOSITECODEC_H_
#define COMPOSITECODEC_H_
```

[↑ Back to docs](compositecodec_h_docs.md)

### `Codec1`

```
 */
template <class Codec1, class Codec2>
class CompositeCodec : public IntegerCODEC {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `Codec2`

```
 */
template <class Codec1, class Codec2>
class CompositeCodec : public IntegerCODEC {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `CompositeCodec`

```
template <class Codec1, class Codec2>
class CompositeCodec : public IntegerCODEC {
 public:
```

[↑ Back to docs](compositecodec_h_docs.md)

### `class`

```
/**
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `codec1`

```
 public:
  CompositeCodec() : codec1(), codec2() {}
  Codec1 codec1;
```

[↑ Back to docs](compositecodec_h_docs.md)

### `codec2`

```
 public:
  CompositeCodec() : codec1(), codec2() {}
  Codec1 codec1;
```

[↑ Back to docs](compositecodec_h_docs.md)

### `codecs`

```

#include "codecs.h"
#include "common.h"
```

[↑ Back to docs](compositecodec_h_docs.md)

### `common`

```
#include "codecs.h"
#include "common.h"
#include "util.h"
```

[↑ Back to docs](compositecodec_h_docs.md)

### `compress`

```
/**
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `const`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `contains`

```
      if (nvalue <= mynvalue1) {
        throw std::logic_error("Buffer contains more data than requested!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `Decode`

```
        throw std::logic_error(
            "Decode run over output buffer. Potential buffer overflow!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `data`

```
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `define`

```
#ifndef COMPOSITECODEC_H_
#define COMPOSITECODEC_H_

```

[↑ Back to docs](compositecodec_h_docs.md)


## E

### `Encode`

```
        throw std::logic_error(
            "Encode run over output buffer. Potential buffer overflow!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `else`

```
      nvalue = nvalue1 + nvalue2;
    } else {
      nvalue = nvalue1;
```

[↑ Back to docs](compositecodec_h_docs.md)

### `endif`

```

#endif /* COMPOSITECODEC_H_ */

```

[↑ Back to docs](compositecodec_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](compositecodec_h_docs.md)

### `for`

```
/**
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
```

[↑ Back to docs](compositecodec_h_docs.md)


## H

### `having`

```
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](compositecodec_h_docs.md)


## I

### `IntType`

```
 private:
  template <typename IntType>
  void _encodeArray(const IntType *in, const size_t length, uint32_t *out,
```

[↑ Back to docs](compositecodec_h_docs.md)

### `IntegerCODEC`

```
template <class Codec1, class Codec2>
class CompositeCodec : public IntegerCODEC {
 public:
```

[↑ Back to docs](compositecodec_h_docs.md)

### `ifndef`

```
 */
#ifndef COMPOSITECODEC_H_
#define COMPOSITECODEC_H_
```

[↑ Back to docs](compositecodec_h_docs.md)

### `in2`

```
    size_t mynvalue1 = nvalue;
    const uint32_t *in2 = codec1.decodeArray(in, length, out, mynvalue1);
    if (length + in > in2) {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `in3`

```
      size_t nvalue2 = nvalue - mynvalue1;
      const uint32_t *in3 = codec2.decodeArray(in2, length - (in2 - in),
                                  ...
```

[↑ Back to docs](compositecodec_h_docs.md)

### `include`

```

#include "codecs.h"
#include "common.h"
```

[↑ Back to docs](compositecodec_h_docs.md)

### `initin`

```
    }
    const uint32_t *const initin(in);
    size_t mynvalue1 = nvalue;
```

[↑ Back to docs](compositecodec_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](compositecodec_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `length`

```
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](compositecodec_h_docs.md)

### `logic_error`

```
      if (nvalue1 > nvalue) {
        throw std::logic_error(
            "Encode run over output buffer. Potential buffer overflow!");
```

[↑ Back to docs](compositecodec_h_docs.md)


## M

### `more`

```
      if (nvalue <= mynvalue1) {
        throw std::logic_error("Buffer contains more data than requested!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `multiple`

```
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `mynvalue1`

```
    const uint32_t *const initin(in);
    size_t mynvalue1 = nvalue;
    const uint32_t *in2 = codec1.decodeArray(in, length, out, mynvalue1);
```

[↑ Back to docs](compositecodec_h_docs.md)


## N

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](compositecodec_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](compositecodec_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
    _encodeArray<uint32_t>(in...
```

[↑ Back to docs](compositecodec_h_docs.md)

### `nvalue1`

```
    const size_t roundedlength = length / Codec1::BlockSize * Codec1::BlockSize;
    size_t nvalue1 = nvalue;
    codec1.encodeArray(in, roundedlength...
```

[↑ Back to docs](compositecodec_h_docs.md)

### `nvalue2`

```
      }
      size_t nvalue2 = nvalue - nvalue1;
      codec2.encodeArray(in + roundedlength, length - roundedlength,
```

[↑ Back to docs](compositecodec_h_docs.md)


## O

### `only`

```
/**
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](compositecodec_h_docs.md)

### `out`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `output`

```
        throw std::logic_error(
            "Encode run over output buffer. Potential buffer overflow!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `over`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
    _encodeArray<uint32_t>(in...
```

[↑ Back to docs](compositecodec_h_docs.md)

### `overflow`

```
        throw std::logic_error(
            "Encode run over output buffer. Potential buffer overflow!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `override`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
    _encodeArray<uint32_t>(in...
```

[↑ Back to docs](compositecodec_h_docs.md)


## P

### `Potential`

```
        throw std::logic_error(
            "Encode run over output buffer. Potential buffer overflow!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `private`

```

 private:
  template <typename IntType>
```

[↑ Back to docs](compositecodec_h_docs.md)

### `public`

```
template <class Codec1, class Codec2>
class CompositeCodec : public IntegerCODEC {
 public:
```

[↑ Back to docs](compositecodec_h_docs.md)


## R

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `requested`

```
      if (nvalue <= mynvalue1) {
        throw std::logic_error("Buffer contains more data than requested!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `return`

```
                              uint32_t *out, size_t &nvalue) override {
    return _decodeArray<uint32_t>(in, length, out, nvalue);
  }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `roundedlength`

```
    }
    const size_t roundedlength = length / Codec1::BlockSize * Codec1::BlockSize;
    size_t nvalue1 = nvalue;
```

[↑ Back to docs](compositecodec_h_docs.md)

### `run`

```
        throw std::logic_error(
            "Encode run over output buffer. Potential buffer overflow!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)


## S

### `size_t`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `some`

```
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `std`

```

  std::string name() const override {
    return codec1.name() + "+" + codec2.name();
```

[↑ Back to docs](compositecodec_h_docs.md)

### `string`

```

  std::string name() const override {
    return codec1.name() + "+" + codec2.name();
```

[↑ Back to docs](compositecodec_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `template`

```
 */
template <class Codec1, class Codec2>
class CompositeCodec : public IntegerCODEC {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `than`

```
      if (nvalue <= mynvalue1) {
        throw std::logic_error("Buffer contains more data than requested!");
      }
```

[↑ Back to docs](compositecodec_h_docs.md)

### `that`

```
/**
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `throw`

```
      if (nvalue1 > nvalue) {
        throw std::logic_error(
            "Encode run over output buffer. Potential buffer overflow!");
```

[↑ Back to docs](compositecodec_h_docs.md)

### `typename`

```
 private:
  template <typename IntType>
  void _encodeArray(const IntType *in, const size_t length, uint32_t *out,
```

[↑ Back to docs](compositecodec_h_docs.md)


## U

### `uint32_t`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `uint64_t`

```

  void encodeArray(const uint64_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](compositecodec_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `unit`

```
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
 */
```

[↑ Back to docs](compositecodec_h_docs.md)

### `useful`

```
/**
 * This is a useful class for CODEC that only compress
 * data having length a multiple of some unit length.
```

[↑ Back to docs](compositecodec_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"

```

[↑ Back to docs](compositecodec_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](compositecodec_h_docs.md)

### `void`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](compositecodec_h_docs.md)


## W

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](compositecodec_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
