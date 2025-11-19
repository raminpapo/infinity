# Keywords Index: simdvariablebyte.h

**Source:** `third_party/fastpfor/headers/simdvariablebyte.h`
**Total Keywords:** 71

---


## A

### `Apache`

```
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `accelerated`

```
/**
 * SIMD-accelerated version of VariableByteAlt.
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `and`

```
/*
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## B

### `Based`

```
/*
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `below`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `bout`

```
                   size_t &nvalue) {
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    uint8_t *bout = reinterpret_cast<uint8_...
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## C

### `Code`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `class`

```
 */
class MaskedVByte : public FastPForLib::IntegerCODEC {
public:
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `com`

```
/**
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `compiler`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `const`

```
#endif
size_t masked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
                                                 uint32_t *out,
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `copyright`

```
/**
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `could`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## D

### `define`

```
#ifndef SIMDVARIABLEBYTE_H_
#define SIMDVARIABLEBYTE_H_

```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `depends`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `design`

```
/*
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## E

### `else`

```
        ++bout;
      } else if (val < (1U << 14)) {
        *bout = static_cast<uint8_t>((val & 0x7F) | (1U << 7));
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `endif`

```
extern "C" {
#endif
size_t masked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `extern`

```
#ifdef __cplusplus
extern "C" {
#endif
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## F

### `FastPForLib`

```
 */
class MaskedVByte : public FastPForLib::IntegerCODEC {
public:
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `faster`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `for`

```
    uint8_t *bout = reinterpret_cast<uint8_t *>(out);
    for (size_t k = 0; k < length; ++k) {
      const uint32_t val(in[k]);
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## I

### `Indeed`

```
/**
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `IntegerCODEC`

```
 */
class MaskedVByte : public FastPForLib::IntegerCODEC {
public:
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `ifdef`

```

#ifdef __cplusplus
extern "C" {
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `ifndef`

```

#ifndef SIMDVARIABLEBYTE_H_
#define SIMDVARIABLEBYTE_H_
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `improved`

```
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `inbyte`

```
    }
    const size_t storageinbytes = bout - initbout;
    nvalue = storageinbytes / 4;
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `initbout`

```
                   size_t &nvalue) {
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    uint8_t *bout = reinterpret_cast<uint8_...
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `initial`

```
/*
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `inputsize`

```
                                                 uint32_t *out,
                                                 size_t inputsize);
#ifdef __cplusplus
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## J

### `Jeff`

```
/*
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## K

### `Kurz`

```
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## L

### `License`

```
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `Licensed`

```
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `length`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## M

### `MaskedVByte`

```
 */
class MaskedVByte : public FastPForLib::IntegerCODEC {
public:
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `machine`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `masked_vbyte_read_loop_fromcompressedsize`

```
#endif
size_t masked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
                                                 uint32_t *out,
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## N

### `Nathan`

```
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `name`

```

  std::string name() const { return "MaskedVByte"; }
};
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
    const uint8_t *const initbout = re...
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## O

### `out`

```
size_t masked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
                                                 uint32_t *out,
                  ...
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## P

### `Part`

```
/**
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `Plaisance`

```
/*
 * Based on an initial design by Jeff Plaisance and
 * improved by Nathan Kurz.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `public`

```
 */
class MaskedVByte : public FastPForLib::IntegerCODEC {
public:
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## R

### `reinterpret_cast`

```
                   size_t &nvalue) {
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    uint8_t *bout = reinterpret_cast<uint8_...
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `return`

```
    nvalue = masked_vbyte_read_loop_fromcompressedsize(inbyte, out, length * 4);
    return reinterpret_cast<const uint32_t *>(inbyte);
  }
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## S

### `SIMD`

```

#ifndef SIMDVARIABLEBYTE_H_
#define SIMDVARIABLEBYTE_H_
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `SIMDVARIABLEBYTE_H_`

```

#ifndef SIMDVARIABLEBYTE_H_
#define SIMDVARIABLEBYTE_H_
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `shorter`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `size_t`

```
#endif
size_t masked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
                                                 uint32_t *out,
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `static_cast`

```
      } else if (val < (1U << 14)) {
        *bout = static_cast<uint8_t>((val & 0x7F) | (1U << 7));
        ++bout;
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `std`

```

  std::string name() const { return "MaskedVByte"; }
};
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `storageinbytes`

```
    }
    const size_t storageinbytes = bout - initbout;
    nvalue = storageinbytes / 4;
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `string`

```

  std::string name() const { return "MaskedVByte"; }
};
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## T

### `the`

```
/**
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## U

### `uint32_t`

```
size_t masked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
                                                 uint32_t *out,
                  ...
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `uint8_t`

```
#endif
size_t masked_vbyte_read_loop_fromcompressedsize(const uint8_t *in,
                                                 uint32_t *out,
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `under`

```
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## V

### `VariableByteAlt`

```
/**
 * SIMD-accelerated version of VariableByteAlt.
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `Version`

```
 * (c) Part of the copyright is to Indeed.com
 * Licensed under the Apache License Version 2.0
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `val`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
    const uint8_t *const initbout = re...
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `version`

```
/**
 * SIMD-accelerated version of VariableByteAlt.
 */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `void`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## W

### `Whether`

```
      /**
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
```

[↑ Back to docs](simdvariablebyte_h_docs.md)

### `while`

```
    }
    while (FastPForLib::needPaddingTo32Bits(bout)) {
      *bout++ = 0xFFU;
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


## Y

### `your`

```
       * Code below could be shorter. Whether it could be faster
       * depends on your compiler and machine.
       */
```

[↑ Back to docs](simdvariablebyte_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
