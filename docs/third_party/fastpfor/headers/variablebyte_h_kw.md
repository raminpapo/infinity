# Keywords Index: variablebyte.h

**Source:** `third_party/fastpfor/headers/variablebyte.h`
**Total Keywords:** 87

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](variablebyte_h_docs.md)

### `abort`

```
      nvalue = 0;
      return inbyte;  // abort
    }
```

[↑ Back to docs](variablebyte_h_docs.md)

### `and`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](variablebyte_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](variablebyte_h_docs.md)

### `assert`

```
    const size_t storageinbytes = bout - initbout;
    assert((storageinbytes % 4) == 0);
    nvalue = storageinbytes / 4;
```

[↑ Back to docs](variablebyte_h_docs.md)

### `assumes`

```
    const T *const initout(out);
    // this assumes that there is a value to be read

```

[↑ Back to docs](variablebyte_h_docs.md)


## B

### `below`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `bout`

```
                    size_t &nvalue) {
    uint8_t *bout = reinterpret_cast<uint8_t *>(out);
    const uint8_t *const initbout = reinterpret_cast<uint8...
```

[↑ Back to docs](variablebyte_h_docs.md)

### `break`

```
          *out++ = v;
          break;
        }
```

[↑ Back to docs](variablebyte_h_docs.md)

### `bytenvalue`

```
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    size_t bytenvalue = nvalue * sizeof(uint32_t);
    encodeToByteArray(in, len...
```

[↑ Back to docs](variablebyte_h_docs.md)


## C

### `Code`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `class`

```

class VariableByte : public IntegerCODEC {
 public:
```

[↑ Back to docs](variablebyte_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `codecs`

```
#define VARIABLEBYTE_H_
#include "codecs.h"
#include "common.h"
```

[↑ Back to docs](variablebyte_h_docs.md)

### `common`

```
#include "codecs.h"
#include "common.h"

```

[↑ Back to docs](variablebyte_h_docs.md)

### `compiler`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](variablebyte_h_docs.md)

### `const`

```
  template <uint32_t i>
  uint8_t extract7bits(const uint64_t val) {
    return static_cast<uint8_t>((val >> (7 * i)) & ((1U << 7) - 1));
```

[↑ Back to docs](variablebyte_h_docs.md)

### `continue`

```
        *out++ = v;
        continue;
      }
```

[↑ Back to docs](variablebyte_h_docs.md)

### `could`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](variablebyte_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](variablebyte_h_docs.md)

### `define`

```
#ifndef VARIABLEBYTE_H_
#define VARIABLEBYTE_H_
#include "codecs.h"
```

[↑ Back to docs](variablebyte_h_docs.md)

### `depends`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](variablebyte_h_docs.md)


## E

### `else`

```
        ++bout;
      } else if (val < (1ULL << 14)) {
        *bout = extract7bits<0>(val);
```

[↑ Back to docs](variablebyte_h_docs.md)

### `endbyte`

```
    }
    const uint8_t *const endbyte = inbyte + length;
    const T *const initout(out);
```

[↑ Back to docs](variablebyte_h_docs.md)

### `endif`

```

#endif /* VARIABLEBYTE_H_ */

```

[↑ Back to docs](variablebyte_h_docs.md)

### `extract7bits`

```
  template <uint32_t i>
  uint8_t extract7bits(const uint64_t val) {
    return static_cast<uint8_t>((val >> (7 * i)) & ((1U << 7) - 1));
```

[↑ Back to docs](variablebyte_h_docs.md)

### `extract7bitsmaskless`

```
  template <uint32_t i>
  uint8_t extract7bitsmaskless(const uint64_t val) {
    return static_cast<uint8_t>((val >> (7 * i)));
```

[↑ Back to docs](variablebyte_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](variablebyte_h_docs.md)

### `faster`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `for`

```
    const uint8_t *const initbout = bout;
    for (size_t k = 0; k < length; ++k) {
      const uint64_t val = in[k];
```

[↑ Back to docs](variablebyte_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](variablebyte_h_docs.md)


## I

### `IntegerCODEC`

```

class VariableByte : public IntegerCODEC {
 public:
```

[↑ Back to docs](variablebyte_h_docs.md)

### `ifndef`

```

#ifndef VARIABLEBYTE_H_
#define VARIABLEBYTE_H_
```

[↑ Back to docs](variablebyte_h_docs.md)

### `inbyte`

```
    }
    const size_t storageinbytes = bout - initbout;
    assert((storageinbytes % 4) == 0);
```

[↑ Back to docs](variablebyte_h_docs.md)

### `include`

```
#define VARIABLEBYTE_H_
#include "codecs.h"
#include "common.h"
```

[↑ Back to docs](variablebyte_h_docs.md)

### `initbout`

```
    uint8_t *bout = reinterpret_cast<uint8_t *>(out);
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    size_t bytenvalue = nv...
```

[↑ Back to docs](variablebyte_h_docs.md)

### `initout`

```
    const uint8_t *const endbyte = inbyte + length;
    const T *const initout(out);
    // this assumes that there is a value to be read
```

[↑ Back to docs](variablebyte_h_docs.md)

### `int`

```
 public:
  template <uint32_t i>
  uint8_t extract7bits(const uint64_t val) {
```

[↑ Back to docs](variablebyte_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](variablebyte_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](variablebyte_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](variablebyte_h_docs.md)

### `length`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](variablebyte_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](variablebyte_h_docs.md)


## M

### `machine`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](variablebyte_h_docs.md)


## N

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](variablebyte_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](variablebyte_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
    _encodeArray<uint32_t>(in...
```

[↑ Back to docs](variablebyte_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](variablebyte_h_docs.md)

### `out`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](variablebyte_h_docs.md)

### `override`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
    _encodeArray<uint32_t>(in...
```

[↑ Back to docs](variablebyte_h_docs.md)


## P

### `public`

```

class VariableByte : public IntegerCODEC {
 public:
```

[↑ Back to docs](variablebyte_h_docs.md)


## R

### `read`

```
    const T *const initout(out);
    // this assumes that there is a value to be read

```

[↑ Back to docs](variablebyte_h_docs.md)

### `reinterpret_cast`

```
                    size_t &nvalue) {
    uint8_t *bout = reinterpret_cast<uint8_t *>(out);
    const uint8_t *const initbout = reinterpret_cast<uint8...
```

[↑ Back to docs](variablebyte_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `return`

```
  uint8_t extract7bits(const uint64_t val) {
    return static_cast<uint8_t>((val >> (7 * i)) & ((1U << 7) - 1));
  }
```

[↑ Back to docs](variablebyte_h_docs.md)


## S

### `shift`

```
    while (endbyte > inbyte) {
      unsigned int shift = 0;
      for (T v = 0; endbyte > inbyte; shift += 7) {
```

[↑ Back to docs](variablebyte_h_docs.md)

### `shorter`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `size_t`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](variablebyte_h_docs.md)

### `sizeof`

```
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    size_t bytenvalue = nvalue * sizeof(uint32_t);
    encodeToByteArray(in, len...
```

[↑ Back to docs](variablebyte_h_docs.md)

### `static_cast`

```
  uint8_t extract7bits(const uint64_t val) {
    return static_cast<uint8_t>((val >> (7 * i)) & ((1U << 7) - 1));
  }
```

[↑ Back to docs](variablebyte_h_docs.md)

### `std`

```

  std::string name() const override { return "VariableByte"; }
};
```

[↑ Back to docs](variablebyte_h_docs.md)

### `storageinbytes`

```
    }
    const size_t storageinbytes = bout - initbout;
    assert((storageinbytes % 4) == 0);
```

[↑ Back to docs](variablebyte_h_docs.md)

### `string`

```

  std::string name() const override { return "VariableByte"; }
};
```

[↑ Back to docs](variablebyte_h_docs.md)


## T

### `T`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `template`

```
 public:
  template <uint32_t i>
  uint8_t extract7bits(const uint64_t val) {
```

[↑ Back to docs](variablebyte_h_docs.md)

### `that`

```
    const T *const initout(out);
    // this assumes that there is a value to be read

```

[↑ Back to docs](variablebyte_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `there`

```
    const T *const initout(out);
    // this assumes that there is a value to be read

```

[↑ Back to docs](variablebyte_h_docs.md)

### `this`

```
    const T *const initout(out);
    // this assumes that there is a value to be read

```

[↑ Back to docs](variablebyte_h_docs.md)

### `typename`

```

  template <typename T>
  void _encodeArray(const T *in, const size_t length, uint32_t *out,
```

[↑ Back to docs](variablebyte_h_docs.md)


## U

### `uint32_t`

```
 public:
  template <uint32_t i>
  uint8_t extract7bits(const uint64_t val) {
```

[↑ Back to docs](variablebyte_h_docs.md)

### `uint64_t`

```
  template <uint32_t i>
  uint8_t extract7bits(const uint64_t val) {
    return static_cast<uint8_t>((val >> (7 * i)) & ((1U << 7) - 1));
```

[↑ Back to docs](variablebyte_h_docs.md)

### `uint8_t`

```
  template <uint32_t i>
  uint8_t extract7bits(const uint64_t val) {
    return static_cast<uint8_t>((val >> (7 * i)) & ((1U << 7) - 1));
```

[↑ Back to docs](variablebyte_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `unsigned`

```
    while (endbyte > inbyte) {
      unsigned int shift = 0;
      for (T v = 0; endbyte > inbyte; shift += 7) {
```

[↑ Back to docs](variablebyte_h_docs.md)


## V

### `VARIABLEBYTE_H_`

```

#ifndef VARIABLEBYTE_H_
#define VARIABLEBYTE_H_
```

[↑ Back to docs](variablebyte_h_docs.md)

### `VByte`

```

class VByte : public IntegerCODEC {
 public:
```

[↑ Back to docs](variablebyte_h_docs.md)

### `VariableByte`

```

class VariableByte : public IntegerCODEC {
 public:
```

[↑ Back to docs](variablebyte_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](variablebyte_h_docs.md)

### `val`

```
  template <uint32_t i>
  uint8_t extract7bits(const uint64_t val) {
    return static_cast<uint8_t>((val >> (7 * i)) & ((1U << 7) - 1));
```

[↑ Back to docs](variablebyte_h_docs.md)

### `value`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
    _encodeArray<uint32_t>(in...
```

[↑ Back to docs](variablebyte_h_docs.md)

### `void`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](variablebyte_h_docs.md)


## W

### `Whether`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](variablebyte_h_docs.md)

### `while`

```
    bout += bytenvalue;
    while (needPaddingTo32Bits(bout)) {
      *bout++ = 0;
```

[↑ Back to docs](variablebyte_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](variablebyte_h_docs.md)


## Y

### `your`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](variablebyte_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
