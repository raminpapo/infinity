# Keywords Index: simdfastpfor.h

**Source:** `third_party/fastpfor/headers/simdfastpfor.h`
**Total Keywords:** 264

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `abs`

```
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `abstract`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `acceleration`

```
/**
 * SIMDSimplePFor: similar to SimplePFor but with SIMD acceleration.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `algorithms`

```
 *
 * Note: the algorithms were slightly revised in Sept. 2013 to improve the
 * compression
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `alignment`

```
   * If you save the output and recover it in memory, you are
   * responsible to ensure that the alignment is preserved.
   *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `allocated`

```
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `and`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `any`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `are`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `arxiv`

```
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `asmbits`

```
    for (uint32_t k = 0; k < BlockSize; ++k) {
      freqs[asmbits(in[k])]++;
    }
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `assert`

```
        bytescontainer(PageSize + 3 * PageSize / BlockSize) {
    assert(ps / BlockSize * BlockSize == ps);
    assert(gccbits(static_cast<uint32_t>(B...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `auto`

```

    auto exceptionsptr = datatobepacked.begin();
    for (uint32_t run = 0; run < nvalue / BlockSize; ++run, out += BlockSize) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `available`

```
          "%zu bytes for the compressed data but we needed "
          "%zu bytes. Please increase the available memory "
          "for compressed da...
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## B

### `BlockSize`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize =
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `BlockSizeInUnitsOfPackSize`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize =
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Boytsov`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `begin`

```
    for (uint32_t k = 1; k <= 32; ++k) {
      unpackpointers[k] = datatobepacked[k].begin();
    }
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bestb`

```

  void getBestBFromData(const uint32_t *in, uint8_t &bestb,
                        uint8_t &bestcexcept, uint8_t &maxb) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bestcexcept`

```
  void getBestBFromData(const uint32_t *in, uint8_t &bestb,
                        uint8_t &bestcexcept, uint8_t &maxb) {
    uint32_t freqs[33];
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bestcost`

```
    maxb = bestb;
    uint32_t bestcost = bestb * BlockSize;
    uint32_t cexcept = 0;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `billions`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bit`

```
#include "codecs.h"
#include "simdbitpacking.h"
#include "usimdbitpacking.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bitmap`

```

    uint32_t bitmap = 0;
    for (uint32_t k = 2; k <= 32; ++k) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bpointer`

```
    memcpy(buffer, in, (remaining * bit + 31) / 32 * sizeof(uint32_t));
    uint32_t *bpointer = buffer;
    in += (out.size() - j) / 32 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `buffer`

```
    }
    uint32_t buffer[PACKSIZE];
    uint32_t remaining = size - j;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `but`

```
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data but we needed "
     ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bytep`

```
    const uint32_t bytesize = *inexcept++;
    const uint8_t *bytep = reinterpret_cast<const uint8_t *>(inexcept);
    inexcept += (bytesize + sizeof(...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bytes`

```
      : PageSize(ps), bitsPageSize(gccbits(PageSize)), datatobepacked(33),
        bytescontainer(PageSize + 3 * PageSize / BlockSize) {
    assert(ps...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bytescontainer`

```
      : PageSize(ps), bitsPageSize(gccbits(PageSize)), datatobepacked(33),
        bytescontainer(PageSize + 3 * PageSize / BlockSize) {
    assert(ps...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bytescontainersize`

```
    headerout[0] = static_cast<uint32_t>(out - headerout);
    const uint32_t bytescontainersize =
        static_cast<uint32_t>(bc - &bytescontainer[...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `bytesize`

```
    const uint32_t *inexcept = headerin + wheremeta;
    const uint32_t bytesize = *inexcept++;
    const uint8_t *bytep = reinterpret_cast<const uint...
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## C

### `cacheallocator`

```
    for (size_t i = 0; i < datatobepacked.size(); ++i) {
      std::vector<uint32_t, cacheallocator>().swap(datatobepacked[i]);
    }
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `can`

```
 * compression
 * ratios. You can expect the same compression ratios as the scalar FastPFOR (up
 * to a difference of 1%).
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `cap`

```

    size_t outcap = 0;
    ecoder.encodeArray(datatobepacked.data(), datatobepacked.size(), out,
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `capacity`

```
    inexcept += (bytesize + sizeof(uint32_t) - 1) / sizeof(uint32_t);
    datatobepacked.resize(datatobepacked.capacity());
    size_t cap = datatobep...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `cexcept`

```
  void getBestBFromData(const uint32_t *in, uint8_t &bestb,
                        uint8_t &bestcexcept, uint8_t &maxb) {
    uint32_t freqs[33];
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `check`

```
                   size_t &nvalue) override {
    checkifdivisibleby(length, BlockSize);
#ifndef NDEBUG
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `checkifdivisibleby`

```
                   size_t &nvalue) override {
    checkifdivisibleby(length, BlockSize);
#ifndef NDEBUG
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `class`

```
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
class SIMDFastPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `clear`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `clears`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `codec`

```
#include "common.h"
#include "codecs.h"
#include "simdbitpacking.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"
#include "simdbitpacking.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `com`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `compressed`

```
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data but we needed "
     ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `compression`

```
 * Note: the algorithms were slightly revised in Sept. 2013 to improve the
 * compression
 * ratios. You can expect the same compression ratios as the...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `const`

```

  static uint32_t *packblockupsimd(const uint32_t *source, uint32_t *out,
                                   const uint32_t bit) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `const_iterator`

```
    length = inexcept - initin;
    std::vector<uint32_t, cacheallocator>::const_iterator
        unpackpointers[32 + 1];
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `context`

```
 *
 * In a multithreaded context, you may need one SIMDFastPFor per thread.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `cost`

```
    maxb = bestb;
    uint32_t bestcost = bestb * BlockSize;
    uint32_t cexcept = 0;
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Decoding`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Designed`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boytsov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `data`

```
  SIMDFastPFor(uint32_t ps = 65536)
      : PageSize(ps), bitsPageSize(gccbits(PageSize)), datatobepacked(33),
        bytescontainer(PageSize + 3 * P...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `datatobepacked`

```
  SIMDFastPFor(uint32_t ps = 65536)
      : PageSize(ps), bitsPageSize(gccbits(PageSize)), datatobepacked(33),
        bytescontainer(PageSize + 3 * P...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `define`

```
#ifndef SIMDFASTPFOR_H_
#define SIMDFASTPFOR_H_

```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `difference`

```
 * ratios. You can expect the same compression ratios as the scalar FastPFOR (up
 * to a difference of 1%).
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `documentation`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `doi`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `don`

```
    assert(initin + length >= in);
    resetBuffer(); // if you don't do this, the codec has a "memory".
    return in;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `done`

```
   * The input size (length) should be a multiple of
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implemen...
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## E

### `EXCEPTIONCODER`

```
 */
template <class EXCEPTIONCODER = Simple8b<true>>
class SIMDSimplePFor : public IntegerCODEC {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Experience`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `ecoder`

```

  EXCEPTIONCODER ecoder;
  /**
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `else`

```
  const uint32_t *decodeArray(const uint32_t *in, const size_t length,
#else
  const uint32_t *decodeArray(const uint32_t *in, const size_t,
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `endif`

```
  const uint32_t *decodeArray(const uint32_t *in, const size_t,
#endif
                              uint32_t *out, size_t &nvalue) override {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `ensure`

```
   * If you save the output and recover it in memory, you are
   * responsible to ensure that the alignment is preserved.
   *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `enum`

```
  }
  enum {
    PACKSIZE = 32,
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `exception`

```
        *bc++ = maxb;
        std::vector<uint32_t, cacheallocator> &thisexceptioncontainer =
            datatobepacked[maxb - bestb];
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `exceptionsptr`

```
        } else {
          std::vector<uint32_t, cacheallocator>::const_iterator &exceptionsptr =
              unpackpointers[maxbits - b];
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `expect`

```
 * compression
 * ratios. You can expect the same compression ratios as the scalar FastPFOR (up
 * to a difference of 1%).
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `extra`

```
                          cexcept * (maxb - b) + b * BlockSize +
                          8; // the  extra 8 is the cost of storing maxbits
      if ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## F

### `FastPFOR`

```
 * compression
 * ratios. You can expect the same compression ratios as the scalar FastPFOR (up
 * to a difference of 1%).
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `fastpackwithoutmask`

```
    for (; j < size; j += 32) {
      fastpackwithoutmask(&source[j], out, bit);
      out += bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `fastunpack`

```
    for (int k = 0; k < BlockSize; k += 128) {
      SIMD_fastunpack_32(reinterpret_cast<const __m128i *>(source), out, bit);
      source += 4 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `final`

```
    nvalue = mynvalue;
    const uint32_t *const finalout(out + nvalue);
    while (out != finalout) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `finalin`

```
#endif
    const uint32_t *const finalin(in + length);

```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `finalout`

```
    nvalue = mynvalue;
    const uint32_t *const finalout(out + nvalue);
    while (out != finalout) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `for`

```
                                   const uint32_t bit) {
    for (int k = 0; k < BlockSize; k += 128) {
      SIMD_fastpack_32(source, reinterpret_cas...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `fprintf`

```
    if (oldnvalue < nvalue)
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `freqs`

```
                        uint8_t &bestcexcept, uint8_t &maxb) {
    uint32_t freqs[33];
    for (uint32_t k = 0; k <= 32; ++k)
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `from`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boytsov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## G

### `gccbits`

```
  SIMDFastPFor(uint32_t ps = 65536)
      : PageSize(ps), bitsPageSize(gccbits(PageSize)), datatobepacked(33),
        bytescontainer(PageSize + 3 * P...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `grow`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## H

### `has`

```
    assert(initin + length >= in);
    resetBuffer(); // if you don't do this, the codec has a "memory".
    return in;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `have`

```
template <uint32_t BlockSizeInUnitsOfPackSize =
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
class SIMDFastPFor : public Integ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `having`

```
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `headerin`

```
    const uint32_t *const initin = in;
    const uint32_t *const headerin = in++;
    const uint32_t wheremeta = headerin[0];
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `headerout`

```
    checkifdivisibleby(length, BlockSize);
    uint32_t *const headerout = out++; // keep track of this
    for (uint32_t k = 0; k < 32 + 1; ++k)
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## I

### `IntegerCODEC`

```
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
class SIMDFastPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `ideas`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boytsov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `ifndef`

```
 */
#ifndef SIMDFASTPFOR_H_
#define SIMDFASTPFOR_H_
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `implementation`

```
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implementation.)
   */
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `improve`

```
 *
 * Note: the algorithms were slightly revised in Sept. 2013 to improve the
 * compression
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `increase`

```
          "%zu bytes for the compressed data but we needed "
          "%zu bytes. Please increase the available memory "
          "for compressed da...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `inexcept`

```
    const uint32_t wheremeta = headerin[0];
    const uint32_t *inexcept = headerin + wheremeta;
    const uint32_t bytesize = *inexcept++;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `initin`

```
#ifndef NDEBUG
    const uint32_t *const initin(in);
#endif
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `initout`

```
#ifndef NDEBUG
    const uint32_t *const initout(out);
#endif
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `input`

```
   *
   * The input size (length) should be a multiple of
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `int`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `integers`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## K

### `keep`

```
                     size_t &nvalue) {
    uint32_t *const initout = out; // keep track of this
    checkifdivisibleby(length, BlockSize);
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Leonid`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `large`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `last`

```
          "%zu bytes. Please increase the available memory "
          "for compressed data or check the value of the last parameter provided "
      ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `length`

```
#ifndef NDEBUG
  const uint32_t *decodeArray(const uint32_t *in, const size_t length,
#else
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## M

### `maxb`

```
  void getBestBFromData(const uint32_t *in, uint8_t &bestb,
                        uint8_t &bestcexcept, uint8_t &maxb) {
    uint32_t freqs[33];
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `maxbits`

```
                          cexcept * (maxb - b) + b * BlockSize +
                          8; // the  extra 8 is the cost of storing maxbits
      if ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `maxval`

```
            datatobepacked[maxb - bestb];
        const uint32_t maxval = 1U << bestb;
        for (uint32_t k = 0; k < BlockSize; ++k) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `may`

```
 *
 * In a multithreaded context, you may need one SIMDFastPFor per thread.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `mem`

```
#include "usimdbitpacking.h"
#include "memutil.h"
#include "util.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `memcpy`

```
    uint32_t remaining = size - j;
    memcpy(buffer, in, (remaining * bit + 31) / 32 * sizeof(uint32_t));
    uint32_t *bpointer = buffer;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `memory`

```
    assert(initin + length >= in);
    resetBuffer(); // if you don't do this, the codec has a "memory".
    return in;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `memutil`

```
#include "usimdbitpacking.h"
#include "memutil.h"
#include "util.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `method`

```
          "for compressed data or check the value of the last parameter provided "
          "to the encodeArray method.\n",
          oldnvalue * siz...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `much`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `multiple`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `multithreaded`

```
 *
 * In a multithreaded context, you may need one SIMDFastPFor per thread.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `mynvalue`

```
#endif
    const size_t mynvalue = *in;
    ++in;
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## N

### `NDEBUG`

```

#ifndef NDEBUG
  const uint32_t *decodeArray(const uint32_t *in, const size_t length,
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `NOT`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boytsov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `NotEnoughStorage`

```
    if (mynvalue > nvalue)
      throw NotEnoughStorage(mynvalue);
    nvalue = mynvalue;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Note`

```
 *
 * Note: the algorithms were slightly revised in Sept. 2013 to improve the
 * compression
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `need`

```
 *
 * In a multithreaded context, you may need one SIMDFastPFor per thread.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `needed`

```
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data but we needed "
     ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `nvalue`

```
#endif
                              uint32_t *out, size_t &nvalue) override {
#ifndef NDEBUG
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## O

### `oldnvalue`

```
    *out++ = static_cast<uint32_t>(length);
    const size_t oldnvalue = nvalue;
    nvalue = 1;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `one`

```
 *
 * In a multithreaded context, you may need one SIMDFastPFor per thread.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `onlinelibrary`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `out`

```

  static uint32_t *packblockupsimd(const uint32_t *source, uint32_t *out,
                                   const uint32_t bit) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `outcap`

```

    size_t outcap = 0;
    ecoder.encodeArray(datatobepacked.data(), datatobepacked.size(), out,
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `output`

```
  /**
   * If you save the output and recover it in memory, you are
   * responsible to ensure that the alignment is preserved.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `overheadduetobits`

```
    overheadofeachexcept = 8,
    overheadduetobits = 8,
    overheadduetonmbrexcept = 8,
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `overheadduetonmbrexcept`

```
    overheadduetobits = 8,
    overheadduetonmbrexcept = 8,
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `overheadofeachexcept`

```
    PACKSIZE = 32,
    overheadofeachexcept = 8,
    overheadduetobits = 8,
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `override`

```
#endif
                              uint32_t *out, size_t &nvalue) override {
#ifndef NDEBUG
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `overrun`

```
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data...
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## P

### `PACKSIZE`

```
    assert(ps / BlockSize * BlockSize == ps);
    assert(gccbits(static_cast<uint32_t>(BlockSizeInUnitsOfPackSize * PACKSIZE - 1)) <= 8);
  }
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `PageSize`

```
  SIMDFastPFor(uint32_t ps = 65536)
      : PageSize(ps), bitsPageSize(gccbits(PageSize)), datatobepacked(33),
        bytescontainer(PageSize + 3 * P...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Please`

```
          "%zu bytes for the compressed data but we needed "
          "%zu bytes. Please increase the available memory "
          "for compressed da...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Practice`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `packblockup`

```

  static uint32_t *packblockupsimd(const uint32_t *source, uint32_t *out,
                                   const uint32_t bit) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `packblockupsimd`

```

  static uint32_t *packblockupsimd(const uint32_t *source, uint32_t *out,
                                   const uint32_t bit) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `packmeupwithoutmasksimd`

```
  template <class STLContainer>
  static uint32_t *packmeupwithoutmasksimd(STLContainer &source, uint32_t *out,
                                      ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `pad8`

```
    memcpy(out, &bytescontainer[0], bytescontainersize);
    uint8_t* pad8 = (uint8_t*)out + bytescontainersize;
    out += (bytescontainersize + size...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `padding`

```
    while (pad8 < (uint8_t*)out)
        *pad8++ = 0; // clear padding bytes

```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `page`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `parameter`

```
          "%zu bytes. Please increase the available memory "
          "for compressed data or check the value of the last parameter provided "
      ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `patented`

```
 * Designed by D. Lemire with ideas from Leonid Boytsov. This scheme is NOT
 * patented.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `per`

```
 *
 * In a multithreaded context, you may need one SIMDFastPFor per thread.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `pos`

```
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `possible`

```
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `preserved`

```
   * If you save the output and recover it in memory, you are
   * responsible to ensure that the alignment is preserved.
   *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `provided`

```
          "%zu bytes. Please increase the available memory "
          "for compressed data or check the value of the last parameter provided "
      ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `public`

```
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
class SIMDFastPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `push_back`

```
            // we have an exception
            thisexceptioncontainer.push_back(in[k] >> bestb);
            *bc++ = static_cast<uint8_t>(k);
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## R

### `Reference`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `ratios`

```
 * compression
 * ratios. You can expect the same compression ratios as the scalar FastPFOR (up
 * to a difference of 1%).
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `recover`

```
  /**
   * If you save the output and recover it in memory, you are
   * responsible to ensure that the alignment is preserved.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `reinterpret_cast`

```
    for (int k = 0; k < BlockSize; k += 128) {
      SIMD_fastpack_32(source, reinterpret_cast<__m128i *>(out), bit);
      out += 4 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `remaining`

```
    uint32_t buffer[PACKSIZE];
    uint32_t remaining = size - j;
    memcpy(buffer, in, (remaining * bit + 31) / 32 * sizeof(uint32_t));
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `reported`

```
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `resize`

```
    ++in;
    out.resize((size + 32 - 1) / 32 * 32);
    uint32_t j = 0;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `responsible`

```
   * If you save the output and recover it in memory, you are
   * responsible to ensure that the alignment is preserved.
   *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `return`

```
    }
    return out;
  }
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `revised`

```
 *
 * Note: the algorithms were slightly revised in Sept. 2013 to improve the
 * compression
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `run`

```
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
          "%zu bytes for the compressed data...
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## S

### `SIMD`

```
 */
#ifndef SIMDFASTPFOR_H_
#define SIMDFASTPFOR_H_
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `SIMDFASTPFOR_H_`

```
 */
#ifndef SIMDFASTPFOR_H_
#define SIMDFASTPFOR_H_
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `SIMDFastPFor`

```
/**
 * SIMDFastPFor
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `SIMDSimplePFor`

```
/**
 * SIMDSimplePFor: similar to SimplePFor but with SIMD acceleration.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `SIMD_fastpack_32`

```
    for (int k = 0; k < BlockSize; k += 128) {
      SIMD_fastpack_32(source, reinterpret_cast<__m128i *>(out), bit);
      out += 4 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `SIMD_fastunpack_32`

```
    for (int k = 0; k < BlockSize; k += 128) {
      SIMD_fastunpack_32(reinterpret_cast<const __m128i *>(source), out, bit);
      source += 4 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `STLContainer`

```

  template <class STLContainer>
  static const uint32_t *unpackmesimd(const uint32_t *in, STLContainer &out,
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Sept`

```
 *
 * Note: the algorithms were slightly revised in Sept. 2013 to improve the
 * compression
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Simple8b`

```
 */
template <class EXCEPTIONCODER = Simple8b<true>>
class SIMDSimplePFor : public IntegerCODEC {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `SimplePFor`

```
/**
 * SIMDSimplePFor: similar to SimplePFor but with SIMD acceleration.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `Software`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `same`

```
 * compression
 * ratios. You can expect the same compression ratios as the scalar FastPFOR (up
 * to a difference of 1%).
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `save`

```
  /**
   * If you save the output and recover it in memory, you are
   * responsible to ensure that the alignment is preserved.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `scalar`

```
 * compression
 * ratios. You can expect the same compression ratios as the scalar FastPFOR (up
 * to a difference of 1%).
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `scheme`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boytsov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `second`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `should`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `simdbitpacking`

```
#include "codecs.h"
#include "simdbitpacking.h"
#include "usimdbitpacking.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `similar`

```
/**
 * SIMDSimplePFor: similar to SimplePFor but with SIMD acceleration.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `simple8b`

```
#include "util.h"
#include "simple8b.h"
#include "usimdbitpacking.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `simplify`

```
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implementation.)
   */
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `size`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `size_t`

```
  void resetBuffer() {
    for (size_t i = 0; i < datatobepacked.size(); ++i) {
      std::vector<uint32_t, cacheallocator>().swap(datatobepacked[i]);
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `sizeof`

```
    uint32_t remaining = size - j;
    memcpy(buffer, in, (remaining * bit + 31) / 32 * sizeof(uint32_t));
    uint32_t *bpointer = buffer;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `slightly`

```
 *
 * Note: the algorithms were slightly revised in Sept. 2013 to improve the
 * compression
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `sometimes`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `source`

```

  static uint32_t *packblockupsimd(const uint32_t *source, uint32_t *out,
                                   const uint32_t bit) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `spe`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `static`

```
    assert(ps / BlockSize * BlockSize == ps);
    assert(gccbits(static_cast<uint32_t>(BlockSizeInUnitsOfPackSize * PACKSIZE - 1)) <= 8);
  }
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `static_cast`

```
    assert(ps / BlockSize * BlockSize == ps);
    assert(gccbits(static_cast<uint32_t>(BlockSizeInUnitsOfPackSize * PACKSIZE - 1)) <= 8);
  }
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `std`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `stderr`

```
    if (oldnvalue < nvalue)
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `storing`

```
                          cexcept * (maxb - b) + b * BlockSize +
                          8; // the  extra 8 is the cost of storing maxbits
      if ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `string`

```

  std::string name() const override {
    return std::string("SIMDFastPFor") + std::to_string(BlockSize);
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `swap`

```
    for (size_t i = 0; i < datatobepacked.size(); ++i) {
      std::vector<uint32_t, cacheallocator>().swap(datatobepacked[i]);
    }
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## T

### `The`

```
   *
   * The input size (length) should be a multiple of
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `template`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize =
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `that`

```
   * If you save the output and recover it in memory, you are
   * responsible to ensure that the alignment is preserved.
   *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `this`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `thiscost`

```
      cexcept += freqs[b + 1];
      uint32_t thiscost = cexcept * overheadofeachexcept +
                          cexcept * (maxb - b) + b * BlockSi...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `thisexceptioncontainer`

```
        *bc++ = maxb;
        std::vector<uint32_t, cacheallocator> &thisexceptioncontainer =
            datatobepacked[maxb - bestb];
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `thisnvalue`

```
    while (out != finalout) {
      size_t thisnvalue(0);
      size_t thissize = static_cast<size_t>(
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `thissize`

```
      size_t thisnvalue(0);
      size_t thissize = static_cast<size_t>(
          finalout > PageSize + out ? PageSize : (finalout - out));
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `thread`

```
 *
 * In a multithreaded context, you may need one SIMDFastPFor per thread.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `through`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `throw`

```
    if (mynvalue > nvalue)
      throw NotEnoughStorage(mynvalue);
    nvalue = mynvalue;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `to_string`

```
  std::string name() const override {
    return std::string("SIMDFastPFor") + std::to_string(BlockSize);
  }
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `too`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `track`

```
                     size_t &nvalue) {
    uint32_t *const initout = out; // keep track of this
    checkifdivisibleby(length, BlockSize);
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `true`

```
 */
template <class EXCEPTIONCODER = Simple8b<true>>
class SIMDSimplePFor : public IntegerCODEC {
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## U

### `uint32_t`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize =
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `uint8_t`

```
  std::vector<std::vector<uint32_t, cacheallocator>> datatobepacked;
  std::vector<uint8_t> bytescontainer;

```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `unpackblock`

```

  static const uint32_t *unpackblocksimd(const uint32_t *source, uint32_t *out,
                                         const uint32_t bit) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `unpackblocksimd`

```

  static const uint32_t *unpackblocksimd(const uint32_t *source, uint32_t *out,
                                         const uint32_t bit) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `unpackmesimd`

```
  template <class STLContainer>
  static const uint32_t *unpackmesimd(const uint32_t *in, STLContainer &out,
                                      con...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `unpackpointers`

```
    std::vector<uint32_t, cacheallocator>::const_iterator
        unpackpointers[32 + 1];
    for (uint32_t k = 1; k <= 32; ++k) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `usage`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `usimdbitpacking`

```
#include "simdbitpacking.h"
#include "usimdbitpacking.h"
#include "memutil.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `usimdpack`

```
    for (; j + 128 <= size; j += 128) {
      usimdpackwithoutmask(&source[j], reinterpret_cast<__m128i *>(out), bit);
      out += 4 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `usimdpackwithoutmask`

```
    for (; j + 128 <= size; j += 128) {
      usimdpackwithoutmask(&source[j], reinterpret_cast<__m128i *>(out), bit);
      out += 4 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `usimdunpack`

```
    for (; j + 128 <= size; j += 128) {
      usimdunpack(reinterpret_cast<const __m128i *>(in), &out[j], bit);
      in += 4 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `using`

```
public:
  using IntegerCODEC::encodeArray;
  using IntegerCODEC::decodeArray;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `util`

```
#include "usimdbitpacking.h"
#include "memutil.h"
#include "util.h"
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `value`

```
template <uint32_t BlockSizeInUnitsOfPackSize =
              8> // BlockSizeInUnitsOfPackSize can have value 4 or 8
class SIMDFastPFor : public Integ...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `vector`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `vectorization`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `void`

```
  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
    for (size_t i = 0; i < datatobepacked.size(); ++i) {
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## W

### `was`

```
   * The input size (length) should be a multiple of
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implemen...
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `were`

```
 *
 * Note: the algorithms were slightly revised in Sept. 2013 to improve the
 * compression
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `wheremeta`

```
    const uint32_t *const headerin = in++;
    const uint32_t wheremeta = headerin[0];
    const uint32_t *inexcept = headerin + wheremeta;
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `while`

```
    const uint32_t *const finalout(out + nvalue);
    while (out != finalout) {
      size_t thisnvalue(0);
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `wiley`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `with`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boytsov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## Y

### `You`

```
 * compression
 * ratios. You can expect the same compression ratios as the scalar FastPFOR (up
 * to a difference of 1%).
```

[↑ Back to docs](simdfastpfor_h_docs.md)

### `you`

```
 *
 * In a multithreaded context, you may need one SIMDFastPFor per thread.
 *
```

[↑ Back to docs](simdfastpfor_h_docs.md)


## _

### `__m128i`

```
    for (int k = 0; k < BlockSize; k += 128) {
      SIMD_fastpack_32(source, reinterpret_cast<__m128i *>(out), bit);
      out += 4 * bit;
```

[↑ Back to docs](simdfastpfor_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
