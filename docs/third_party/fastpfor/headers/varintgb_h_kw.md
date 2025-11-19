# Keywords Index: varintgb.h

**Source:** `third_party/fastpfor/headers/varintgb.h`
**Total Keywords:** 80

---


## A

### `Author`

```
 *  Created on: Jul 25, 2013
 *      Author: lemire
 */
```

[↑ Back to docs](varintgb_h_docs.md)

### `and`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)

### `assert`

```
    const size_t storageinbytes = bout - initbout;
    assert((storageinbytes % 4) == 0);
    nvalue = storageinbytes / 4;
```

[↑ Back to docs](varintgb_h_docs.md)


## B

### `based`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)

### `bool`

```

template <bool delta = false> class VarIntGB : public IntegerCODEC {
public:
```

[↑ Back to docs](varintgb_h_docs.md)

### `bout`

```

    uint8_t *bout = reinterpret_cast<uint8_t *>(out);
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
```

[↑ Back to docs](varintgb_h_docs.md)


## C

### `Created`

```
 *
 *  Created on: Jul 25, 2013
 *      Author: lemire
```

[↑ Back to docs](varintgb_h_docs.md)

### `class`

```

template <bool delta = false> class VarIntGB : public IntegerCODEC {
public:
```

[↑ Back to docs](varintgb_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"
#include "variablebyte.h"
```

[↑ Back to docs](varintgb_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](varintgb_h_docs.md)

### `compiler`

```
        } else {
          // the compiler will do the right thing
          *reinterpret_cast<uint32_t *>(bout) = val;
```

[↑ Back to docs](varintgb_h_docs.md)

### `const`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](varintgb_h_docs.md)


## D

### `Dean`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)

### `define`

```
#ifndef VARINTGB_H_
#define VARINTGB_H_

```

[↑ Back to docs](varintgb_h_docs.md)

### `delta`

```

template <bool delta = false> class VarIntGB : public IntegerCODEC {
public:
```

[↑ Back to docs](varintgb_h_docs.md)

### `designed`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)


## E

### `else`

```
          *bout++ = static_cast<uint8_t>(val);
        } else if (val < (1U << 16)) {
          *bout++ = static_cast<uint8_t>(val);
```

[↑ Back to docs](varintgb_h_docs.md)

### `endbyte`

```

    const uint8_t *const endbyte =
        reinterpret_cast<const uint8_t *>(in + length);
```

[↑ Back to docs](varintgb_h_docs.md)

### `endif`

```

#endif /* VARINTGB_H_ */

```

[↑ Back to docs](varintgb_h_docs.md)

### `endout`

```
        reinterpret_cast<const uint8_t *>(in + length);
    const uint32_t *const endout(out + nvalue);
    uint32_t val;
```

[↑ Back to docs](varintgb_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](varintgb_h_docs.md)

### `false`

```

template <bool delta = false> class VarIntGB : public IntegerCODEC {
public:
```

[↑ Back to docs](varintgb_h_docs.md)

### `for`

```
                   size_t &nvalue) {
    uint32_t prev = 0; // for delta

```

[↑ Back to docs](varintgb_h_docs.md)


## G

### `Google`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)

### `Group`

```
/**
 * Group VarInt.
 *
```

[↑ Back to docs](varintgb_h_docs.md)


## H

### `howmanybyte`

```
      for (int k = 0; out < endout and k < 4; k++) {
        const uint32_t howmanybyte = key & 3;
        key = static_cast<uint8_t>(key >> 2);
```

[↑ Back to docs](varintgb_h_docs.md)


## I

### `Implemented`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)

### `IntegerCODEC`

```

template <bool delta = false> class VarIntGB : public IntegerCODEC {
public:
```

[↑ Back to docs](varintgb_h_docs.md)

### `ifndef`

```

#ifndef VARINTGB_H_
#define VARINTGB_H_
```

[↑ Back to docs](varintgb_h_docs.md)

### `inbyte`

```
    }
    const size_t storageinbytes = bout - initbout;
    assert((storageinbytes % 4) == 0);
```

[↑ Back to docs](varintgb_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](varintgb_h_docs.md)

### `initbout`

```
    uint8_t *bout = reinterpret_cast<uint8_t *>(out);
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    *out = static_cast<uin...
```

[↑ Back to docs](varintgb_h_docs.md)

### `int`

```
/*
 * varintgb.h
 *
```

[↑ Back to docs](varintgb_h_docs.md)


## J

### `Jeff`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)

### `Jul`

```
 *
 *  Created on: Jul 25, 2013
 *      Author: lemire
```

[↑ Back to docs](varintgb_h_docs.md)


## K

### `Kurz`

```
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
 */
```

[↑ Back to docs](varintgb_h_docs.md)

### `key`

```
    for (; k + 3 < length; k += 4) {
      uint8_t *keyp = bout++;
      *keyp = 0;
```

[↑ Back to docs](varintgb_h_docs.md)

### `keyp`

```
    for (; k + 3 < length; k += 4) {
      uint8_t *keyp = bout++;
      *keyp = 0;
```

[↑ Back to docs](varintgb_h_docs.md)


## L

### `Lemire`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)

### `lemire`

```
 *  Created on: Jul 25, 2013
 *      Author: lemire
 */
```

[↑ Back to docs](varintgb_h_docs.md)

### `length`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](varintgb_h_docs.md)


## M

### `mask`

```
private:
  static uint32_t mask[4]; // { { 0xFF, 0xFFFF, 0xFFFFFF, 0xFFFFFFFF } };

```

[↑ Back to docs](varintgb_h_docs.md)


## N

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](varintgb_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](varintgb_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
    uint32_t prev = 0; // for delta
```

[↑ Back to docs](varintgb_h_docs.md)


## O

### `optimized`

```
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
 */
```

[↑ Back to docs](varintgb_h_docs.md)

### `out`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](varintgb_h_docs.md)


## P

### `prev`

```
                   size_t &nvalue) {
    uint32_t prev = 0; // for delta

```

[↑ Back to docs](varintgb_h_docs.md)

### `private`

```

private:
  static uint32_t mask[4]; // { { 0xFF, 0xFFFF, 0xFFFFFF, 0xFFFFFFFF } };
```

[↑ Back to docs](varintgb_h_docs.md)

### `public`

```

template <bool delta = false> class VarIntGB : public IntegerCODEC {
public:
```

[↑ Back to docs](varintgb_h_docs.md)


## R

### `reinterpret_cast`

```

    uint8_t *bout = reinterpret_cast<uint8_t *>(out);
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
```

[↑ Back to docs](varintgb_h_docs.md)

### `return`

```
    inbyte = padTo32bits(inbyte);
    return reinterpret_cast<const uint32_t *>(inbyte);
  }
```

[↑ Back to docs](varintgb_h_docs.md)

### `right`

```
        } else {
          // the compiler will do the right thing
          *reinterpret_cast<uint32_t *>(bout) = val;
```

[↑ Back to docs](varintgb_h_docs.md)


## S

### `sel`

```
  const uint8_t *decodeGroupVarInt(const uint8_t *in, uint32_t *out) {
    const uint32_t sel = *in++;
    if (sel == 0) {
```

[↑ Back to docs](varintgb_h_docs.md)

### `sel1`

```
    }
    const uint32_t sel1 = (sel & 3);
    *out++ = *(reinterpret_cast<const uint32_t *>(in)) & mask[sel1];
```

[↑ Back to docs](varintgb_h_docs.md)

### `sel2`

```
    in += sel1 + 1;
    const uint32_t sel2 = ((sel >> 2) & 3);
    *out++ = *(reinterpret_cast<const uint32_t *>(in)) & mask[sel2];
```

[↑ Back to docs](varintgb_h_docs.md)

### `sel3`

```
    in += sel2 + 1;
    const uint32_t sel3 = ((sel >> 4) & 3);
    *out++ = *(reinterpret_cast<const uint32_t *>(in)) & mask[sel3];
```

[↑ Back to docs](varintgb_h_docs.md)

### `sel4`

```
    in += sel3 + 1;
    const uint32_t sel4 = (sel >> 6);
    *out++ = *(reinterpret_cast<const uint32_t *>(in)) & mask[sel4];
```

[↑ Back to docs](varintgb_h_docs.md)

### `size_t`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](varintgb_h_docs.md)

### `static`

```
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    *out = static_cast<uint32_t>(length);
    bout += 4;
```

[↑ Back to docs](varintgb_h_docs.md)

### `static_cast`

```
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
    *out = static_cast<uint32_t>(length);
    bout += 4;
```

[↑ Back to docs](varintgb_h_docs.md)

### `std`

```

  std::string name() const {
    if (delta)
```

[↑ Back to docs](varintgb_h_docs.md)

### `storageinbytes`

```
    }
    const size_t storageinbytes = bout - initbout;
    assert((storageinbytes % 4) == 0);
```

[↑ Back to docs](varintgb_h_docs.md)

### `string`

```

  std::string name() const {
    if (delta)
```

[↑ Back to docs](varintgb_h_docs.md)


## T

### `talk`

```
 *
 * Implemented and designed by D. Lemire based on a talk by Jeff Dean (Google),
 * optimized by N. Kurz.
```

[↑ Back to docs](varintgb_h_docs.md)

### `template`

```

template <bool delta = false> class VarIntGB : public IntegerCODEC {
public:
```

[↑ Back to docs](varintgb_h_docs.md)

### `the`

```
        } else {
          // the compiler will do the right thing
          *reinterpret_cast<uint32_t *>(bout) = val;
```

[↑ Back to docs](varintgb_h_docs.md)

### `thing`

```
        } else {
          // the compiler will do the right thing
          *reinterpret_cast<uint32_t *>(bout) = val;
```

[↑ Back to docs](varintgb_h_docs.md)


## U

### `uint32_t`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](varintgb_h_docs.md)

### `uint8_t`

```

    uint8_t *bout = reinterpret_cast<uint8_t *>(out);
    const uint8_t *const initbout = reinterpret_cast<uint8_t *>(out);
```

[↑ Back to docs](varintgb_h_docs.md)


## V

### `VARINTGB_H_`

```

#ifndef VARINTGB_H_
#define VARINTGB_H_
```

[↑ Back to docs](varintgb_h_docs.md)

### `VarInt`

```
/**
 * Group VarInt.
 *
```

[↑ Back to docs](varintgb_h_docs.md)

### `VarIntGB`

```

template <bool delta = false> class VarIntGB : public IntegerCODEC {
public:
```

[↑ Back to docs](varintgb_h_docs.md)

### `val`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
    uint32_t prev = 0; // for delta
```

[↑ Back to docs](varintgb_h_docs.md)

### `variablebyte`

```
#include "codecs.h"
#include "variablebyte.h"

```

[↑ Back to docs](varintgb_h_docs.md)

### `varintgb`

```
/*
 * varintgb.h
 *
```

[↑ Back to docs](varintgb_h_docs.md)

### `varintgbdelta`

```
    if (delta)
      return "varintgbdelta";
    else
```

[↑ Back to docs](varintgb_h_docs.md)

### `void`

```
public:
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](varintgb_h_docs.md)


## W

### `while`

```
    }
    while (needPaddingTo32Bits(bout)) {
      *bout++ = 0;
```

[↑ Back to docs](varintgb_h_docs.md)

### `will`

```
        } else {
          // the compiler will do the right thing
          *reinterpret_cast<uint32_t *>(bout) = val;
```

[↑ Back to docs](varintgb_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
