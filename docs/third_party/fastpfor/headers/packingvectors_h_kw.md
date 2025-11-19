# Keywords Index: packingvectors.h

**Source:** `third_party/fastpfor/headers/packingvectors.h`
**Total Keywords:** 58

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](packingvectors_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](packingvectors_h_docs.md)


## B

### `bit`

```
#include "common.h"
#include "bitpacking.h"

```

[↑ Back to docs](packingvectors_h_docs.md)

### `bitpacking`

```
#include "common.h"
#include "bitpacking.h"

```

[↑ Back to docs](packingvectors_h_docs.md)

### `bpointer`

```
    memcpy(buffer, in, (remaining * bit + 31) / 32 * sizeof(uint32_t));
    uint32_t *bpointer = buffer;
    in += (outSize - j) / PACKSIZE * bit;
```

[↑ Back to docs](packingvectors_h_docs.md)

### `buffer`

```
    }
    uint32_t buffer[PACKSIZE * 2];
    uint32_t remaining = size - j;
```

[↑ Back to docs](packingvectors_h_docs.md)


## C

### `class`

```

template <uint32_t PACKSIZE = 32> class packingvector {
public:
```

[↑ Back to docs](packingvectors_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](packingvectors_h_docs.md)

### `common`

```

#include "common.h"
#include "bitpacking.h"
```

[↑ Back to docs](packingvectors_h_docs.md)

### `const`

```
  template <class STLContainer>
  static const uint32_t *unpackme(const uint32_t *in, STLContainer &out,
                                  const uint3...
```

[↑ Back to docs](packingvectors_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](packingvectors_h_docs.md)

### `define`

```
#ifndef PACKINGVECTORS_H_
#define PACKINGVECTORS_H_

```

[↑ Back to docs](packingvectors_h_docs.md)


## E

### `endif`

```

#endif /* PACKINGVECTORS_H_ */

```

[↑ Back to docs](packingvectors_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](packingvectors_h_docs.md)

### `fastpack`

```
    for (uint32_t j = 0; j != source.size(); j += PACKSIZE) {
      fastpack(&source[j], out, bit);
      out += bit;
```

[↑ Back to docs](packingvectors_h_docs.md)

### `fastpackwithoutmask`

```
    for (uint32_t j = 0; j != source.size(); j += PACKSIZE) {
      fastpackwithoutmask(&source[j], out, bit);
      out += bit;
```

[↑ Back to docs](packingvectors_h_docs.md)

### `fastunpack`

```
    for (uint32_t j = 0; j != out.size(); j += PACKSIZE) {
      fastunpack(in, &out[j], bit);
      in += bit;
```

[↑ Back to docs](packingvectors_h_docs.md)

### `for`

```
    out.resize((size + PACKSIZE - 1) / PACKSIZE * PACKSIZE);
    for (uint32_t j = 0; j != out.size(); j += PACKSIZE) {
      fastunpack(in, &out[j], ...
```

[↑ Back to docs](packingvectors_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](packingvectors_h_docs.md)


## I

### `IntType`

```

  template <typename IntType>
  static const uint32_t *unpackmetight(
```

[↑ Back to docs](packingvectors_h_docs.md)

### `ifndef`

```

#ifndef PACKINGVECTORS_H_
#define PACKINGVECTORS_H_
```

[↑ Back to docs](packingvectors_h_docs.md)

### `include`

```

#include "common.h"
#include "bitpacking.h"
```

[↑ Back to docs](packingvectors_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](packingvectors_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](packingvectors_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](packingvectors_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](packingvectors_h_docs.md)


## M

### `memcpy`

```
    uint32_t remaining = size - j;
    memcpy(buffer, in, (remaining * bit + 31) / 32 * sizeof(uint32_t));
    uint32_t *bpointer = buffer;
```

[↑ Back to docs](packingvectors_h_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](packingvectors_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](packingvectors_h_docs.md)

### `out`

```
  template <class STLContainer>
  static const uint32_t *unpackme(const uint32_t *in, STLContainer &out,
                                  const uint3...
```

[↑ Back to docs](packingvectors_h_docs.md)


## P

### `PACKINGVECTORS_H_`

```

#ifndef PACKINGVECTORS_H_
#define PACKINGVECTORS_H_
```

[↑ Back to docs](packingvectors_h_docs.md)

### `PACKSIZE`

```

template <uint32_t PACKSIZE = 32> class packingvector {
public:
```

[↑ Back to docs](packingvectors_h_docs.md)

### `packingvector`

```

template <uint32_t PACKSIZE = 32> class packingvector {
public:
```

[↑ Back to docs](packingvectors_h_docs.md)

### `packmeup`

```
  template <class STLContainer>
  static uint32_t *packmeup(STLContainer &source, uint32_t *out,
                            const uint32_t bit) {
```

[↑ Back to docs](packingvectors_h_docs.md)

### `packmeuptightwithoutmask`

```
  template <typename IntType>
  static uint32_t *packmeuptightwithoutmask(
                                            const IntType * source,
```

[↑ Back to docs](packingvectors_h_docs.md)

### `packmeupwithoutmask`

```
  template <class STLContainer>
  static uint32_t *packmeupwithoutmask(STLContainer &source, uint32_t *out,
                                       con...
```

[↑ Back to docs](packingvectors_h_docs.md)

### `public`

```
template <uint32_t PACKSIZE = 32> class packingvector {
public:
  template <class STLContainer>
```

[↑ Back to docs](packingvectors_h_docs.md)


## R

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](packingvectors_h_docs.md)

### `remaining`

```
    uint32_t buffer[PACKSIZE * 2];
    uint32_t remaining = size - j;
    memcpy(buffer, in, (remaining * bit + 31) / 32 * sizeof(uint32_t));
```

[↑ Back to docs](packingvectors_h_docs.md)

### `resize`

```
    ++in;
    out.resize((size + PACKSIZE - 1) / PACKSIZE * PACKSIZE);
    for (uint32_t j = 0; j != out.size(); j += PACKSIZE) {
```

[↑ Back to docs](packingvectors_h_docs.md)

### `return`

```
    out.resize(size);
    return in;
  }
```

[↑ Back to docs](packingvectors_h_docs.md)


## S

### `STLContainer`

```
public:
  template <class STLContainer>
  static const uint32_t *unpackme(const uint32_t *in, STLContainer &out,
```

[↑ Back to docs](packingvectors_h_docs.md)

### `size`

```
                                  const uint32_t bit) {
    const uint32_t size = *in;
    ++in;
```

[↑ Back to docs](packingvectors_h_docs.md)

### `size_t`

```
                                       IntType * out,
                                       size_t outSize,
                                       co...
```

[↑ Back to docs](packingvectors_h_docs.md)

### `sizeof`

```
    uint32_t remaining = size - j;
    memcpy(buffer, in, (remaining * bit + 31) / 32 * sizeof(uint32_t));
    uint32_t *bpointer = buffer;
```

[↑ Back to docs](packingvectors_h_docs.md)

### `source`

```
  template <class STLContainer>
  static uint32_t *packmeup(STLContainer &source, uint32_t *out,
                            const uint32_t bit) {
```

[↑ Back to docs](packingvectors_h_docs.md)

### `static`

```
  template <class STLContainer>
  static const uint32_t *unpackme(const uint32_t *in, STLContainer &out,
                                  const uint3...
```

[↑ Back to docs](packingvectors_h_docs.md)

### `static_cast`

```
    const size_t size = source.size();
    *out = static_cast<uint32_t>(size);
    out++;
```

[↑ Back to docs](packingvectors_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](packingvectors_h_docs.md)

### `template`

```

template <uint32_t PACKSIZE = 32> class packingvector {
public:
```

[↑ Back to docs](packingvectors_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](packingvectors_h_docs.md)

### `typename`

```

  template <typename IntType>
  static const uint32_t *unpackmetight(
```

[↑ Back to docs](packingvectors_h_docs.md)


## U

### `uint32_t`

```

template <uint32_t PACKSIZE = 32> class packingvector {
public:
```

[↑ Back to docs](packingvectors_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](packingvectors_h_docs.md)

### `unpackme`

```
  template <class STLContainer>
  static const uint32_t *unpackme(const uint32_t *in, STLContainer &out,
                                  const uint3...
```

[↑ Back to docs](packingvectors_h_docs.md)

### `unpackmetight`

```
  template <typename IntType>
  static const uint32_t *unpackmetight(
                                       const uint32_t *in,
```

[↑ Back to docs](packingvectors_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](packingvectors_h_docs.md)


## W

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](packingvectors_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
