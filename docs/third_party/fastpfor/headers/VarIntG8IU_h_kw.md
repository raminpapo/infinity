# Keywords Index: VarIntG8IU.h

**Source:** `third_party/fastpfor/headers/VarIntG8IU.h`
**Total Keywords:** 165

---


## A

### `ARM`

```
 */
#if (!defined(__SSSE3__) && !(defined(_MSC_VER) && defined(__AVX__))) && !(defined(__ARM_NEON) || defined(__aarch64__))
#ifndef _MSC_VER
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `August`

```
 * al. (patent 20120221539).
 * We wrote this code before the patent was published (August 2012).
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `adding`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `all`

```
 *
 * This code was originally written by M. Caron and then
 * optimized by D. Lemire.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `and`

```
 *
 * By Maxime Caron and Daniel Lemire
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `any`

```
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## B

### `Based`

```
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `before`

```
 * al. (patent 20120221539).
 * We wrote this code before the patent was published (August 2012).
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `believes`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `bit`

```
    for (int desc = 0; desc <= 255; desc++) {
      int bitmask = 0x00000001;
      int bitindex = 0;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `bitindex`

```
      int bitmask = 0x00000001;
      int bitindex = 0;
      // count number of 0 in the char
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `bitmask`

```
    for (int desc = 0; desc <= 255; desc++) {
      int bitmask = 0x00000001;
      int bitindex = 0;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `break`

```
      if (PREDICT_FALSE(length + byteNeeded > 8)) {
        break;
      }
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `buff`

```
      srclength -= 1;
      char buff[32];
      memcpy(buff, src, 8);
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `buffer`

```
    unsigned char bitmask = 0x01;
    uint32_t buffer[8];
    int ithSize[8];
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `build`

```
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `bytes`

```
    while (dst < reinterpret_cast<unsigned char*>(out + nvalue)) {
      *dst++ = 0; // clear padding bytes
    }
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## C

### `CIKM`

```
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `Caron`

```
 *
 * By Maxime Caron and Daniel Lemire
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `char`

```
  VarIntG8IU() {
    char mask[256][32];
    for (int desc = 0; desc <= 255; desc++) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `class`

```
 */
class VarIntG8IU : public IntegerCODEC {

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `clear`

```
    while (dst < reinterpret_cast<unsigned char*>(out + nvalue)) {
      *dst++ = 0; // clear padding bytes
    }
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `codecs`

```
#endif
#include "codecs.h"
#ifdef __GNUC__
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `compatible`

```
#elif defined(__aarch64__)
/* GCC-compatible compiler, targeting ARM with NEON */
#include <simde/x86/sse3.h>
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `compiler`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `complete`

```
      // count number of 0 in the char
      int complete = 0;
      int ithSize[8];
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `compressed_size`

```

    size_t compressed_size = 0;
    while (srclength > 0 && nvalue >= 9) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `const`

```
      vecmask[desc][0] =
          _mm_lddqu_si128(reinterpret_cast<__m128i const *>(mask[desc]));
      vecmask[desc][1] =
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `correct`

```

      // flip the correct bit in desc
      bitmask = static_cast<unsigned char>(bitmask << (byteNeeded - 1));
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `count`

```
      int bitindex = 0;
      // count number of 0 in the char
      int complete = 0;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## D

### `Daniel`

```
 *
 * By Maxime Caron and Daniel Lemire
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `Decoding`

```
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `Disabling`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `data`

```
      srclength -= 1;
      const __m128i data =
          _mm_lddqu_si128(reinterpret_cast<__m128i const *>(src));
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `decode`

```
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
  VarIntG8IU() {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `define`

```
 */
#if (!defined(__SSSE3__) && !(defined(_MSC_VER) && defined(__AVX__))) && !(defined(__ARM_NEON) || defined(__aarch64__))
#ifndef _MSC_VER
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `defined`

```
 */
#if (!defined(__SSSE3__) && !(defined(_MSC_VER) && defined(__AVX__))) && !(defined(__ARM_NEON) || defined(__aarch64__))
#ifndef _MSC_VER
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `desc`

```
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `descriptor`

```
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `dest`

```

  int encodeBlock(const uint32_t *&src, size_t &srclength, unsigned char *&dest,
                  size_t &dstlength) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `dst`

```

    unsigned char *dst = reinterpret_cast<unsigned char *>(out);
    nvalue = nvalue * 4;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `dstlength`

```
  int encodeBlock(const uint32_t *&src, size_t &srclength, unsigned char *&dest,
                  size_t &dstlength) {
    unsigned char desc = 0xFF;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `due`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## E

### `elif`

```
#include <emmintrin.h>
#elif defined(__aarch64__)
/* GCC-compatible compiler, targeting ARM with NEON */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `else`

```
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -mssse3 or the equivalent on your compiler"
#else
#pragma message("Disabling varint...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `emmintrin`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <emmintrin.h>
#elif defined(__aarch64__)
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `endif`

```
#pragma message("Disabling varintg8iu due to lack of SSSE3 support, try adding -mssse3 or the equivalent on your compiler")
#endif
#else
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `equivalent`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {
/**
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `For`

```

namespace FastPForLib {
/**
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `flip`

```

      // flip the correct bit in desc
      bitmask = static_cast<unsigned char>(bitmask << (byteNeeded - 1));
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `for`

```
 * al. (patent 20120221539).
 * We wrote this code before the patent was published (August 2012).
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `from`

```
 *
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## G

### `G8IU`

```
#else
#ifndef VARINTG8IU_H__
#define VARINTG8IU_H__
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `GCC`

```
#elif defined(__aarch64__)
/* GCC-compatible compiler, targeting ARM with NEON */
#include <simde/x86/sse3.h>
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## I

### `Implementation`

```
 *
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `IntegerCODEC`

```
 */
class VarIntG8IU : public IntegerCODEC {

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `ifdef`

```
#include "codecs.h"
#ifdef __GNUC__
#define PREDICT_FALSE(x) (__builtin_expect(x, 0))
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `ifndef`

```
#if (!defined(__SSSE3__) && !(defined(_MSC_VER) && defined(__AVX__))) && !(defined(__ARM_NEON) || defined(__aarch64__))
#ifndef _MSC_VER
#pragma messa...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `include`

```
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <emmintrin.h>
#elif defined(__aarch64__)
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `initdst`

```
    const unsigned char *src = reinterpret_cast<const unsigned char *>(in);
    const uint32_t *const initdst = out;

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `int`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## L

### `Lemire`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `Lists`

```
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `lack`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `lastpos`

```
      int ithSize[8];
      int lastpos = -1;
      while (bitindex < 8) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `length`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## M

### `Maxime`

```
 *
 * By Maxime Caron and Daniel Lemire
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `make`

```
    }
    // Output might not be a multiple of 4 so we make it so
    nvalue = ((compressed_size + 3) / 4);
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `mask`

```
  VarIntG8IU() {
    char mask[256][32];
    for (int desc = 0; desc <= 255; desc++) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `memcpy`

```
      char buff[32];
      memcpy(buff, src, 8);
      const __m128i data =
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `message`

```
#ifndef _MSC_VER
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 suppo...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `might`

```
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
  VarIntG8IU() {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `mssse3`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `multiple`

```
    }
    // Output might not be a multiple of 4 so we make it so
    nvalue = ((compressed_size + 3) / 4);
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## N

### `NEON`

```
 */
#if (!defined(__SSSE3__) && !(defined(_MSC_VER) && defined(__AVX__))) && !(defined(__ARM_NEON) || defined(__aarch64__))
#ifndef _MSC_VER
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `name`

```

namespace FastPForLib {
/**
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `namespace`

```

namespace FastPForLib {
/**
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `needed`

```
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
  VarIntG8IU() {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `not`

```
    }
    // Output might not be a multiple of 4 so we make it so
    nvalue = ((compressed_size + 3) / 4);
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `number`

```
      int bitindex = 0;
      // count number of 0 in the char
      int complete = 0;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
    const uint32_t *src = in;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## O

### `Output`

```
      }
      maskOutputSize[desc] = complete;

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `optimized`

```
 * This code was originally written by M. Caron and then
 * optimized by D. Lemire.
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `originally`

```
 *
 * This code was originally written by M. Caron and then
 * optimized by D. Lemire.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `out`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## P

### `PREDICT_FALSE`

```
#ifdef __GNUC__
#define PREDICT_FALSE(x) (__builtin_expect(x, 0))
#else
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `Posting`

```
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `padding`

```
    while (dst < reinterpret_cast<unsigned char*>(out + nvalue)) {
      *dst++ = 0; // clear padding bytes
    }
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `patent`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `patented`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `possible`

```
public:
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `pragma`

```
#ifndef _MSC_VER
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 suppo...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `private`

```

private:
  int maskOutputSize[256];
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `public`

```
 */
class VarIntG8IU : public IntegerCODEC {

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `published`

```
 * al. (patent 20120221539).
 * We wrote this code before the patent was published (August 2012).
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## R

### `Rose`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `reinterpret_cast`

```
      vecmask[desc][0] =
          _mm_lddqu_si128(reinterpret_cast<__m128i const *>(mask[desc]));
      vecmask[desc][1] =
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `result`

```
          _mm_lddqu_si128(reinterpret_cast<__m128i const *>(src));
      const __m128i result = _mm_shuffle_epi8(data, vecmask[desc][0]);
      _mm_st...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `result2`

```
      if (readSize > 4) {
        const __m128i result2 = _mm_shuffle_epi8(
            data, vecmask[desc][1]); //__builtin_ia32_pshufb128(data, shf2...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `return`

```
    nvalue = (dst - initdst);
    return reinterpret_cast<uint32_t *>((reinterpret_cast<uintptr_t>(src) + 3) &
                                       ...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## S

### `SIMD`

```
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `SSSE3`

```
 */
#if (!defined(__SSSE3__) && !(defined(_MSC_VER) && defined(__AVX__))) && !(defined(__ARM_NEON) || defined(__aarch64__))
#ifndef _MSC_VER
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `Stepanov`

```
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `scheme`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `sequence`

```
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `shf2`

```
        const __m128i result2 = _mm_shuffle_epi8(
            data, vecmask[desc][1]); //__builtin_ia32_pshufb128(data, shf2);
        _mm_storeu_si12...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `shuffle`

```
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `simde`

```
/* GCC-compatible compiler, targeting ARM with NEON */
#include <simde/x86/sse3.h>
#endif
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `size`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `size_t`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `src`

```
                   size_t &nvalue) {
    const uint32_t *src = in;
    size_t srclength = length * 4;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `srclength`

```
    const uint32_t *src = in;
    size_t srclength = length * 4;

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `sse3`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `static_cast`

```
          if (n < ithSize[i]) {
            mask[desc][k] = static_cast<unsigned char>(j);
            j = j + 1;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `std`

```

  virtual std::string name() const { return std::string("VarIntG8IU"); }

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `string`

```

  virtual std::string name() const { return std::string("VarIntG8IU"); }

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `support`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `table`

```
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `taken`

```
 *
 * Implementation of varint-G8IU taken from
 * Stepanov et al., SIMD-Based Decoding of Posting Lists, CIKM 2011
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `targeting`

```
#elif defined(__aarch64__)
/* GCC-compatible compiler, targeting ARM with NEON */
#include <simde/x86/sse3.h>
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `temp`

```
    while (srclength > 0) {
      const uint32_t *temp = src;
      int byteNeeded = getNumByteNeeded(*temp);
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `that`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `then`

```
 *
 * This code was originally written by M. Caron and then
 * optimized by D. Lemire.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `this`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `time`

```
  // descriptor we build a table of any shuffle sequence
  // that might be needed at decode time.
  VarIntG8IU() {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `try`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## U

### `Update`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `uint32_t`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `uintptr_t`

```
    nvalue = (dst - initdst);
    return reinterpret_cast<uint32_t *>((reinterpret_cast<uintptr_t>(src) + 3) &
                                       ...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `unsigned`

```
          if (n < ithSize[i]) {
            mask[desc][k] = static_cast<unsigned char>(j);
            j = j + 1;
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## V

### `VARINTG8IU_H__`

```
#else
#ifndef VARINTG8IU_H__
#define VARINTG8IU_H__
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `VarIntG8IU`

```
 */
class VarIntG8IU : public IntegerCODEC {

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `val`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `value`

```
public:
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `values`

```
public:
  // For all possible values of the
  // descriptor we build a table of any shuffle sequence
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `varint`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `varintg8iu`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `vecmask`

```
    for (int desc = 0; desc <= 255; desc++) {
      vecmask[desc][0] =
          _mm_lddqu_si128(reinterpret_cast<__m128i const *>(mask[desc]));
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `virtual`

```

  virtual std::string name() const { return std::string("VarIntG8IU"); }

```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `void`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## W

### `was`

```
 *
 * Update: D. Lemire believes that this scheme was patented by Rose, Stepanov et
 * al. (patent 20120221539).
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `while`

```
      int lastpos = -1;
      while (bitindex < 8) {
        if ((desc & bitmask) == 0) {
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `with`

```
#elif defined(__aarch64__)
/* GCC-compatible compiler, targeting ARM with NEON */
#include <simde/x86/sse3.h>
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `written`

```
 *
 * This code was originally written by M. Caron and then
 * optimized by D. Lemire.
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `wrote`

```
 * al. (patent 20120221539).
 * We wrote this code before the patent was published (August 2012).
 *
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## X

### `x86`

```
#define VARINTG8IU_H__
#if defined(__GNUC__) && (defined(__x86_64__) || defined(__i386__))
#include <emmintrin.h>
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## Y

### `your`

```
#pragma message                                                                \
    "Disabling varintg8iu due to lack of SSSE3 support, try adding -m...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


## _

### `__m128i`

```
      vecmask[desc][0] =
          _mm_lddqu_si128(reinterpret_cast<__m128i const *>(mask[desc]));
      vecmask[desc][1] =
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `_mm_lddqu_si128`

```
      vecmask[desc][0] =
          _mm_lddqu_si128(reinterpret_cast<__m128i const *>(mask[desc]));
      vecmask[desc][1] =
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `_mm_shuffle_epi8`

```
          _mm_lddqu_si128(reinterpret_cast<__m128i const *>(src));
      const __m128i result = _mm_shuffle_epi8(data, vecmask[desc][0]);
      _mm_st...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)

### `_mm_storeu_si128`

```
      const __m128i result = _mm_shuffle_epi8(data, vecmask[desc][0]);
      _mm_storeu_si128(reinterpret_cast<__m128i *>(dst), result);
      int rea...
```

[↑ Back to docs](VarIntG8IU_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
