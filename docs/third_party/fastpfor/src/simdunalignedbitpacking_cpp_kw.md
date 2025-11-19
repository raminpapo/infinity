# Keywords Index: simdunalignedbitpacking.cpp

**Source:** `third_party/fastpfor/src/simdunalignedbitpacking.cpp`
**Total Keywords:** 76

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `assumes`

```

/*assumes that integers fit in the prescribed number of bits*/
void usimdpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## B

### `bit`

```
 */
#include "usimdbitpacking.h"

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `bits`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `break`

```
  default:
    break;
  }
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## C

### `case`

```
  switch (bit) {
  case 0:
    SIMD_nullunpacker32(in, out);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `const`

```

static void SIMD_nullunpacker32(const __m128i *__restrict__,
                                uint32_t *__restrict__ out) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire
 */
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `default`

```

  default:
    break;
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `defined`

```
  const __m128i mask = _mm_set1_epi32(1);
#if (defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))) || (defined(_MSC_VER) && (defined(_M_I...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## E

### `elif`

```
  }
#elif (defined(__GNUC__) && (defined(__aarch64__))) || (defined(_MSC_VER) && defined(_M_ARM64))
  OutReg1 = _mm_and_si128(_mm_srli_epi32(InReg1, 0...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `endif`

```
  _mm_store_si128(out++, OutReg4);
#endif
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `fit`

```

/*assumes that integers fit in the prescribed number of bits*/
void usimdpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `for`

```

  for (uint32_t outer = 0; outer < 4; ++outer) {
    InReg = _mm_loadu_si128(in);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## I

### `InReg`

```
  __m128i OutReg;
  __m128i InReg = _mm_loadu_si128(in);

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `InReg1`

```
  __m128i *out = reinterpret_cast<__m128i *>(_out);
  __m128i InReg1 = _mm_loadu_si128(in);
  __m128i InReg2 = InReg1;
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `InReg2`

```
  __m128i InReg1 = _mm_loadu_si128(in);
  __m128i InReg2 = InReg1;
  __m128i OutReg1, OutReg2, OutReg3, OutReg4;
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `include`

```
 */
#include "usimdbitpacking.h"

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `integers`

```

/*assumes that integers fit in the prescribed number of bits*/
void usimdpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire
 */
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `logic_error`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## M

### `mask`

```

static void __SIMD_fastpackwithoutmask1_32(const uint32_t *__restrict__ _in,
                                           __m128i *__restrict__ out) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `memset`

```
                                uint32_t *__restrict__ out) {
  memset(out, 0, 32 * 4 * 4);
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `number`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## O

### `OutReg`

```
  const __m128i *in = reinterpret_cast<const __m128i *>(_in);
  __m128i OutReg;
  __m128i InReg = _mm_loadu_si128(in);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `OutReg1`

```
  __m128i InReg2 = InReg1;
  __m128i OutReg1, OutReg2, OutReg3, OutReg4;
  const __m128i mask = _mm_set1_epi32(1);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `OutReg2`

```
  __m128i InReg2 = InReg1;
  __m128i OutReg1, OutReg2, OutReg3, OutReg4;
  const __m128i mask = _mm_set1_epi32(1);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `OutReg3`

```
  __m128i InReg2 = InReg1;
  __m128i OutReg1, OutReg2, OutReg3, OutReg4;
  const __m128i mask = _mm_set1_epi32(1);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `OutReg4`

```
  __m128i InReg2 = InReg1;
  __m128i OutReg1, OutReg2, OutReg3, OutReg4;
  const __m128i mask = _mm_set1_epi32(1);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `out`

```
static void SIMD_nullunpacker32(const __m128i *__restrict__,
                                uint32_t *__restrict__ out) {
  memset(out, 0, 32 * 4 * 4...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `outer`

```

  for (uint32_t outer = 0; outer < 4; ++outer) {
    InReg = _mm_loadu_si128(in);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## P

### `prescribed`

```

/*assumes that integers fit in the prescribed number of bits*/
void usimdpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## R

### `reinterpret_cast`

```
                                           __m128i *__restrict__ out) {
  const __m128i *in = reinterpret_cast<const __m128i *>(_in);
  __m128i OutReg...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `return`

```
    SIMD_nullunpacker32(in, out);
    return;

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## S

### `SIMD_nullunpacker32`

```

static void SIMD_nullunpacker32(const __m128i *__restrict__,
                                uint32_t *__restrict__ out) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `shift`

```
#if (defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))) || (defined(_MSC_VER) && (defined(_M_IX86) || defined(_M_AMD64)))
  unsigned shi...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `simdunaligned`

```

namespace simdunaligned {

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `static`

```

static void SIMD_nullunpacker32(const __m128i *__restrict__,
                                uint32_t *__restrict__ out) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `std`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `switch`

```
  using namespace simdunaligned;
  switch (bit) {
  case 0:
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `that`

```

/*assumes that integers fit in the prescribed number of bits*/
void usimdpackwithoutmask(const uint32_t *__restrict__ in,
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `throw`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## U

### `uint32_t`

```
static void SIMD_nullunpacker32(const __m128i *__restrict__,
                                uint32_t *__restrict__ out) {
  memset(out, 0, 32 * 4 * 4...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `unsigned`

```
#if (defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))) || (defined(_MSC_VER) && (defined(_M_IX86) || defined(_M_AMD64)))
  unsigned shi...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `unsupported`

```
  }
  throw std::logic_error("number of bits is unsupported");
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `usimdbitpacking`

```
 */
#include "usimdbitpacking.h"

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `usimdpack`

```
/*assumes that integers fit in the prescribed number of bits*/
void usimdpackwithoutmask(const uint32_t *__restrict__ in,
                          __...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `usimdpackwithoutmask`

```
/*assumes that integers fit in the prescribed number of bits*/
void usimdpackwithoutmask(const uint32_t *__restrict__ in,
                          __...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `usimdunpack`

```

void usimdunpack(const __m128i *__restrict__ in, uint32_t *__restrict__ out,
                 const uint32_t bit) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `using`

```
                 const uint32_t bit) {
  using namespace simdunaligned;
  switch (bit) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `void`

```

static void SIMD_nullunpacker32(const __m128i *__restrict__,
                                uint32_t *__restrict__ out) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## W

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


## _

### `__m128i`

```

static void SIMD_nullunpacker32(const __m128i *__restrict__,
                                uint32_t *__restrict__ out) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_in`

```

static void __SIMD_fastpackwithoutmask1_32(const uint32_t *__restrict__ _in,
                                           __m128i *__restrict__ out) {
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_mm_and_si128`

```

  __m128i InReg = _mm_and_si128(_mm_loadu_si128(in), mask);
  OutReg = InReg;
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_mm_loadu_si128`

```
  __m128i OutReg;
  __m128i InReg = _mm_loadu_si128(in);

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_mm_or_si128`

```

  OutReg = _mm_or_si128(OutReg, _mm_slli_epi32(InReg, 1));
  InReg = _mm_loadu_si128(++in);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_mm_set1_epi32`

```

  const __m128i mask = _mm_set1_epi32((1U << 1) - 1);

```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_mm_slli_epi32`

```

  OutReg = _mm_or_si128(OutReg, _mm_slli_epi32(InReg, 1));
  InReg = _mm_loadu_si128(++in);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_mm_srli_epi32`

```
  ++out;
  OutReg = _mm_srli_epi32(InReg, 3 - 1);
  InReg = _mm_loadu_si128(++in);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_mm_store_si128`

```
  OutReg4 = _mm_and_si128(_mm_srli_epi32(InReg2, 3), mask);
  _mm_store_si128(out++, OutReg1);
  _mm_store_si128(out++, OutReg2);
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_mm_storeu_si128`

```
  OutReg = _mm_or_si128(OutReg, _mm_slli_epi32(InReg, 31));
  _mm_storeu_si128(out, OutReg);
}
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)

### `_out`

```
static void __SIMD_fastunpack1_32(const __m128i *__restrict__ in,
                                  uint32_t *__restrict__ _out) {
  __m128i *out = re...
```

[↑ Back to docs](simdunalignedbitpacking_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
