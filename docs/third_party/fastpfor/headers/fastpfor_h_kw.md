# Keywords Index: fastpfor.h

**Source:** `third_party/fastpfor/headers/fastpfor.h`
**Total Keywords:** 235

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `abs`

```
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
```

[↑ Back to docs](fastpfor_h_docs.md)

### `abstract`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `allocated`

```
      msg = "It is possible we have a buffer overrun. You reported having "
            "allocated "
          + std::to_string(oldnvalue * sizeof(uin...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `and`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `any`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `arxiv`

```
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
```

[↑ Back to docs](fastpfor_h_docs.md)

### `asmbits`

```
    for (uint32_t k = 0; k < BlockSize; ++k) {
      freqs[asmbits(in[k])]++;
    }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `assert`

```
        bytescontainer(PageSize + 3 * PageSize / BlockSize) {
    assert(ps / BlockSize * BlockSize == ps);
    assert(gccbits(static_cast<uint32_t>(B...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `auto`

```

    auto exceptionsptr = datatobepacked.begin();
    for (uint32_t run = 0; run < nvalue / BlockSize; ++run, out += BlockSize) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `available`

```
          + std::to_string(nvalue * sizeof(uint32_t))
          + " bytes. Please increase the available memory"
            " for compressed data or ...
```

[↑ Back to docs](fastpfor_h_docs.md)


## B

### `BlockSize`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize =
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `BlockSizeInUnitsOfPackSize`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize =
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Boytsov`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](fastpfor_h_docs.md)

### `begin`

```
    for (uint32_t k = 1; k <= sizeof(IntType) * 8; ++k) {
      unpackpointers[k] = datatobepacked[k].begin();
    }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bestb`

```

  void getBestBFromData(const IntType *in, uint8_t &bestb, uint8_t &bestcexcept,
                        uint8_t &maxb) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bestcexcept`

```

  void getBestBFromData(const IntType *in, uint8_t &bestb, uint8_t &bestcexcept,
                        uint8_t &maxb) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bestcost`

```
    maxb = bestb;
    uint32_t bestcost = bestb * BlockSize;
    uint32_t cexcept = 0;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `billions`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bitmap`

```

    IntType bitmap = 0;
    for (uint32_t k = 2; k <= sizeof(IntType) * 8; ++k) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bits`

```
      : PageSize(ps),
        bitsPageSize(gccbits(PageSize)),
        datatobepacked(sizeof(IntType) * 8 + 1),
```

[↑ Back to docs](fastpfor_h_docs.md)

### `blockpacking`

```

#include "blockpacking.h"
#include "codecs.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `buffer`

```
      throw std::logic_error(
          "Decode run over output buffer. Potential buffer overflow!");
    }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `but`

```
          + std::to_string(oldnvalue * sizeof(uint32_t))
          + " bytes for the compressed data but we needed "
          + std::to_string(nvalue...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bytep`

```
    const uint32_t bytesize = *inexcept++;
    const uint8_t *bytep = reinterpret_cast<const uint8_t *>(inexcept);
    inexcept += (bytesize + sizeof(...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bytes`

```
        datatobepacked(sizeof(IntType) * 8 + 1),
        bytescontainer(PageSize + 3 * PageSize / BlockSize) {
    assert(ps / BlockSize * BlockSize =...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bytescontainer`

```
        datatobepacked(sizeof(IntType) * 8 + 1),
        bytescontainer(PageSize + 3 * PageSize / BlockSize) {
    assert(ps / BlockSize * BlockSize =...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bytescontainersize`

```
    headerout[0] = static_cast<uint32_t>(out - headerout);
    const uint32_t bytescontainersize =
        static_cast<uint32_t>(bc - &bytescontainer[...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `bytesize`

```
    const uint32_t *inexcept = headerin + wheremeta;
    const uint32_t bytesize = *inexcept++;
    const uint8_t *bytep = reinterpret_cast<const uint...
```

[↑ Back to docs](fastpfor_h_docs.md)


## C

### `can`

```
template <uint32_t BlockSizeInUnitsOfPackSize =
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
          typename IntType =
```

[↑ Back to docs](fastpfor_h_docs.md)

### `cap`

```

    size_t outcap = 0;
    ecoder.encodeArray(datatobepacked.data(), datatobepacked.size(), out,
```

[↑ Back to docs](fastpfor_h_docs.md)

### `capacity`

```
    inexcept += (bytesize + sizeof(uint32_t) - 1) / sizeof(uint32_t);
    datatobepacked.resize(datatobepacked.capacity());
    size_t cap = datatobep...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `cexcept`

```

  void getBestBFromData(const IntType *in, uint8_t &bestb, uint8_t &bestcexcept,
                        uint8_t &maxb) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `check`

```
                   size_t &nvalue) {
    checkifdivisibleby(length, BlockSize);
    const IntType *const finalin(in + length);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `checkifdivisibleby`

```
                   size_t &nvalue) {
    checkifdivisibleby(length, BlockSize);
    const IntType *const finalin(in + length);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `class`

```
              uint32_t /* Integer type, currently support uint32_t or uint64_t */>
class FastPForImpl {
 public:
```

[↑ Back to docs](fastpfor_h_docs.md)

### `clear`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `clears`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `codec`

```
#include "blockpacking.h"
#include "codecs.h"
#include "common.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `codecs`

```
#include "blockpacking.h"
#include "codecs.h"
#include "common.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `com`

```
#include "codecs.h"
#include "common.h"
#include "cpubenchmark.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `common`

```
#include "codecs.h"
#include "common.h"
#include "cpubenchmark.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `compressed`

```
          + std::to_string(oldnvalue * sizeof(uint32_t))
          + " bytes for the compressed data but we needed "
          + std::to_string(nvalue...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `const`

```

  const uint32_t PageSize;
  const uint32_t bitsPageSize;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `const_iterator`

```
    length = inexcept - initin;
    typename std::vector<IntType>::const_iterator
        unpackpointers[sizeof(IntType) * 8 + 1];
```

[↑ Back to docs](fastpfor_h_docs.md)

### `context`

```
 *
 * In a multithreaded context, you may need one FastPFor per thread.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `cost`

```
    maxb = bestb;
    uint32_t bestcost = bestb * BlockSize;
    uint32_t cexcept = 0;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `cpubenchmark`

```
#include "common.h"
#include "cpubenchmark.h"
#include "packingvectors.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `currently`

```
          typename IntType =
              uint32_t /* Integer type, currently support uint32_t or uint64_t */>
class FastPForImpl {
```

[↑ Back to docs](fastpfor_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Decode`

```
      throw std::logic_error(
          "Decode run over output buffer. Potential buffer overflow!");
    }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Decoding`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Designed`

```
 *
 * Designed by D. Lemire. This scheme is NOT patented.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `data`

```
        bitsPageSize(gccbits(PageSize)),
        datatobepacked(sizeof(IntType) * 8 + 1),
        bytescontainer(PageSize + 3 * PageSize / BlockSize) ...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `datatobepacked`

```
        bitsPageSize(gccbits(PageSize)),
        datatobepacked(sizeof(IntType) * 8 + 1),
        bytescontainer(PageSize + 3 * PageSize / BlockSize) ...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `define`

```
#ifndef FASTPFOR_H_
#define FASTPFOR_H_

```

[↑ Back to docs](fastpfor_h_docs.md)

### `documentation`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `doi`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `don`

```

    resetBuffer();  // if you don't do this, the codec has a "memory".
    return in;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `done`

```
   * The input size (length) should be a multiple of
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implemen...
```

[↑ Back to docs](fastpfor_h_docs.md)


## E

### `EXCEPTIONCODER`

```
 */
template <class EXCEPTIONCODER = Simple8b<true>>
class SimplePFor : public IntegerCODEC {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Experience`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](fastpfor_h_docs.md)

### `ecoder`

```

  EXCEPTIONCODER ecoder;
  /**
```

[↑ Back to docs](fastpfor_h_docs.md)

### `else`

```
          }
        } else {
          typename std::vector<IntType>::const_iterator &exceptionsptr =
```

[↑ Back to docs](fastpfor_h_docs.md)

### `endif`

```

#endif /* FASTPFOR_H_ */

```

[↑ Back to docs](fastpfor_h_docs.md)

### `enum`

```
  }
  enum {
    PACKSIZE = 32,
```

[↑ Back to docs](fastpfor_h_docs.md)

### `exception`

```
        *bc++ = maxb;
        std::vector<IntType> &thisexceptioncontainer =
            datatobepacked[maxb - bestb];
```

[↑ Back to docs](fastpfor_h_docs.md)

### `exceptionsptr`

```
        } else {
          typename std::vector<IntType>::const_iterator &exceptionsptr =
              unpackpointers[maxbits - b];
```

[↑ Back to docs](fastpfor_h_docs.md)

### `extra`

```
                          cexcept * (maxb - b) + b * BlockSize +
                          8;  // the  extra 8 is the cost of storing maxbits
      if...
```

[↑ Back to docs](fastpfor_h_docs.md)


## F

### `FASTPFOR_H_`

```

#ifndef FASTPFOR_H_
#define FASTPFOR_H_
```

[↑ Back to docs](fastpfor_h_docs.md)

### `FastPFor`

```

namespace FastPForLib {

```

[↑ Back to docs](fastpfor_h_docs.md)

### `FastPForImpl`

```
              uint32_t /* Integer type, currently support uint32_t or uint64_t */>
class FastPForImpl {
 public:
```

[↑ Back to docs](fastpfor_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](fastpfor_h_docs.md)

### `final`

```
    nvalue = mynvalue;
    const IntType *const finalout(out + nvalue);
    while (out != finalout) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `finalin`

```
    checkifdivisibleby(length, BlockSize);
    const IntType *const finalin(in + length);

```

[↑ Back to docs](fastpfor_h_docs.md)

### `finalout`

```
    nvalue = mynvalue;
    const IntType *const finalout(out + nvalue);
    while (out != finalout) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `for`

```
  void resetBuffer() {
    for (size_t i = 0; i < datatobepacked.size(); ++i) {
      std::vector<IntType>().swap(datatobepacked[i]);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `fprintf`

```
    if (oldnvalue < nvalue)
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `freqs`

```
    uint8_t bits = sizeof(IntType) * 8;
    uint32_t freqs[65];
    for (uint32_t k = 0; k <= bits; ++k) freqs[k] = 0;
```

[↑ Back to docs](fastpfor_h_docs.md)


## G

### `gccbits`

```
      : PageSize(ps),
        bitsPageSize(gccbits(PageSize)),
        datatobepacked(sizeof(IntType) * 8 + 1),
```

[↑ Back to docs](fastpfor_h_docs.md)

### `grow`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)


## H

### `has`

```

    resetBuffer();  // if you don't do this, the codec has a "memory".
    return in;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `have`

```
template <uint32_t BlockSizeInUnitsOfPackSize =
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
          typename IntType =
```

[↑ Back to docs](fastpfor_h_docs.md)

### `having`

```
      std::string msg;
      msg = "It is possible we have a buffer overrun. You reported having "
            "allocated "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `headerin`

```
    const uint32_t *const initin = in;
    const uint32_t *const headerin = in++;
    const uint32_t wheremeta = headerin[0];
```

[↑ Back to docs](fastpfor_h_docs.md)

### `headerout`

```
    checkifdivisibleby(length, BlockSize);
    uint32_t *const headerout = out++;  // keep track of this
    for (uint32_t k = 0; k < sizeof(IntType) ...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)


## I

### `IntType`

```
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
          typename IntType =
              uint32_t /* Integer type, currently...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Integer`

```
          typename IntType =
              uint32_t /* Integer type, currently support uint32_t or uint64_t */>
class FastPForImpl {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `IntegerCODEC`

```
template <uint32_t BlockSizeInUnitsOfPackSize = 8>
class FastPFor : public IntegerCODEC {
 public:
```

[↑ Back to docs](fastpfor_h_docs.md)

### `ifndef`

```

#ifndef FASTPFOR_H_
#define FASTPFOR_H_
```

[↑ Back to docs](fastpfor_h_docs.md)

### `implementation`

```
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implementation.)
   */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `include`

```

#include "blockpacking.h"
#include "codecs.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `increase`

```
          + std::to_string(nvalue * sizeof(uint32_t))
          + " bytes. Please increase the available memory"
            " for compressed data or ...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `inexcept`

```
    const uint32_t wheremeta = headerin[0];
    const uint32_t *inexcept = headerin + wheremeta;
    const uint32_t bytesize = *inexcept++;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `initin`

```
                              IntType *out, size_t &nvalue) {
    const uint32_t *const initin(in);
    const size_t mynvalue = *in;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `initout`

```
                     size_t &nvalue) {
    uint32_t *const initout = out;  // keep track of this
    checkifdivisibleby(length, BlockSize);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `input`

```
  /*
   * The input size (length) should be a multiple of
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
```

[↑ Back to docs](fastpfor_h_docs.md)

### `integers`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](fastpfor_h_docs.md)


## K

### `keep`

```
                     size_t &nvalue) {
    uint32_t *const initout = out;  // keep track of this
    checkifdivisibleby(length, BlockSize);
```

[↑ Back to docs](fastpfor_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Leonid`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](fastpfor_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `large`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `last`

```
          + " bytes. Please increase the available memory"
            " for compressed data or check the value of the last parameter "
            "p...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `length`

```

  const uint32_t *decodeArray(const uint32_t *in, const size_t length,
                              IntType *out, size_t &nvalue) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `logic_error`

```
    if (initin + length < in) {
      throw std::logic_error(
          "Decode run over output buffer. Potential buffer overflow!");
```

[↑ Back to docs](fastpfor_h_docs.md)


## M

### `maxb`

```
  void getBestBFromData(const IntType *in, uint8_t &bestb, uint8_t &bestcexcept,
                        uint8_t &maxb) {
    uint8_t bits = sizeof(In...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `maxbits`

```
                          cexcept * (maxb - b) + b * BlockSize +
                          8;  // the  extra 8 is the cost of storing maxbits
      if...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `maxval`

```
            datatobepacked[maxb - bestb];
        const IntType maxval = static_cast<IntType>(1ULL << bestb);
        for (uint32_t k = 0; k < BlockSi...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `may`

```
 *
 * In a multithreaded context, you may need one FastPFor per thread.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `mem`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `memcpy`

```
    *(out++) = bytescontainersize;
    memcpy(out, &bytescontainer[0], bytescontainersize);
    uint8_t* pad8 = (uint8_t*)out + bytescontainersize;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `memory`

```

    resetBuffer();  // if you don't do this, the codec has a "memory".
    return in;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `method`

```
            "provided "
            " to the encodeArray method.";
      throw std::logic_error(msg);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `msg`

```
    if (oldnvalue < nvalue) {
      std::string msg;
      msg = "It is possible we have a buffer overrun. You reported having "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `much`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `multiple`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `multithreaded`

```
 *
 * In a multithreaded context, you may need one FastPFor per thread.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `mynvalue`

```
    const uint32_t *const initin(in);
    const size_t mynvalue = *in;
    ++in;
```

[↑ Back to docs](fastpfor_h_docs.md)


## N

### `NOT`

```
 *
 * Designed by D. Lemire. This scheme is NOT patented.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `NotEnoughStorage`

```
    ++in;
    if (mynvalue > nvalue) throw NotEnoughStorage(mynvalue);
    nvalue = mynvalue;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](fastpfor_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](fastpfor_h_docs.md)

### `need`

```
 *
 * In a multithreaded context, you may need one FastPFor per thread.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `needed`

```
          + std::to_string(oldnvalue * sizeof(uint32_t))
          + " bytes for the compressed data but we needed "
          + std::to_string(nvalue...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `nvalue`

```
  const uint32_t *decodeArray(const uint32_t *in, const size_t length,
                              IntType *out, size_t &nvalue) {
    const uint32_...
```

[↑ Back to docs](fastpfor_h_docs.md)


## O

### `oldnvalue`

```
    *out++ = static_cast<uint32_t>(length);
    const size_t oldnvalue = nvalue;
    nvalue = 1;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `one`

```
 *
 * In a multithreaded context, you may need one FastPFor per thread.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `onlinelibrary`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `out`

```
  const uint32_t *decodeArray(const uint32_t *in, const size_t length,
                              IntType *out, size_t &nvalue) {
    const uint32_...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `outcap`

```

    size_t outcap = 0;
    ecoder.encodeArray(datatobepacked.data(), datatobepacked.size(), out,
```

[↑ Back to docs](fastpfor_h_docs.md)

### `output`

```
      throw std::logic_error(
          "Decode run over output buffer. Potential buffer overflow!");
    }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `over`

```
    PACKSIZE = 32,
    overheadofeachexcept = 8,
    overheadduetobits = 8,
```

[↑ Back to docs](fastpfor_h_docs.md)

### `overflow`

```
      throw std::logic_error(
          "Decode run over output buffer. Potential buffer overflow!");
    }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `overheadduetobits`

```
    overheadofeachexcept = 8,
    overheadduetobits = 8,
    overheadduetonmbrexcept = 8,
```

[↑ Back to docs](fastpfor_h_docs.md)

### `overheadduetonmbrexcept`

```
    overheadduetobits = 8,
    overheadduetonmbrexcept = 8,
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE
```

[↑ Back to docs](fastpfor_h_docs.md)

### `overheadofeachexcept`

```
    PACKSIZE = 32,
    overheadofeachexcept = 8,
    overheadduetobits = 8,
```

[↑ Back to docs](fastpfor_h_docs.md)

### `override`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
    pfor32.encodeArray(in, le...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `overrun`

```
      std::string msg;
      msg = "It is possible we have a buffer overrun. You reported having "
            "allocated "
```

[↑ Back to docs](fastpfor_h_docs.md)


## P

### `PACKSIZE`

```
    assert(ps / BlockSize * BlockSize == ps);
    assert(gccbits(static_cast<uint32_t>(BlockSizeInUnitsOfPackSize * PACKSIZE - 1)) <= 8);
  }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `PageSize`

```
  FastPForImpl(uint32_t ps = 65536)
      : PageSize(ps),
        bitsPageSize(gccbits(PageSize)),
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Please`

```
          + std::to_string(nvalue * sizeof(uint32_t))
          + " bytes. Please increase the available memory"
            " for compressed data or ...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Potential`

```
      throw std::logic_error(
          "Decode run over output buffer. Potential buffer overflow!");
    }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Practice`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](fastpfor_h_docs.md)

### `packblockup`

```
      }
      out = packblockup<BlockSize>(in, out, bestb);
    }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `packingvector`

```
#include "cpubenchmark.h"
#include "packingvectors.h"
#include "simple8b.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `packingvectors`

```
#include "cpubenchmark.h"
#include "packingvectors.h"
#include "simple8b.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `packmeuptightwithoutmask`

```
        datatobepacked[k].resize((datatobepacked[k].size() + 32 - 1) / 32 * 32);
        out = packingvector<32>::packmeuptightwithoutmask(
          ...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `pad8`

```
    memcpy(out, &bytescontainer[0], bytescontainersize);
    uint8_t* pad8 = (uint8_t*)out + bytescontainersize;
    out += (bytescontainersize + size...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `padding`

```
    while (pad8 < (uint8_t*)out)
        *pad8++ = 0; // clear padding bytes

```

[↑ Back to docs](fastpfor_h_docs.md)

### `page`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `parameter`

```
          + " bytes. Please increase the available memory"
            " for compressed data or check the value of the last parameter "
            "p...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `patented`

```
 *
 * Designed by D. Lemire. This scheme is NOT patented.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `per`

```
 *
 * In a multithreaded context, you may need one FastPFor per thread.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `pfor32`

```
 public:
  FastPFor(uint32_t pageSize = 65536) : pfor32(pageSize) {}

```

[↑ Back to docs](fastpfor_h_docs.md)

### `pfor64`

```
                   size_t &nvalue) override {
    pfor64.encodeArray(in, length, out, nvalue);
  }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `pos`

```
      std::string msg;
      msg = "It is possible we have a buffer overrun. You reported having "
            "allocated "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `possible`

```
      std::string msg;
      msg = "It is possible we have a buffer overrun. You reported having "
            "allocated "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `private`

```

 private:
  FastPForImpl<BlockSizeInUnitsOfPackSize, uint32_t> pfor32;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `provided`

```
            " for compressed data or check the value of the last parameter "
            "provided "
            " to the encodeArray method.";
```

[↑ Back to docs](fastpfor_h_docs.md)

### `public`

```
class FastPForImpl {
 public:
  /**
```

[↑ Back to docs](fastpfor_h_docs.md)

### `push_back`

```
            // we have an exception
            thisexceptioncontainer.push_back(in[k] >> bestb);
            *bc++ = static_cast<uint8_t>(k);
```

[↑ Back to docs](fastpfor_h_docs.md)


## R

### `Reference`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `reinterpret_cast`

```
    }
    *(reinterpret_cast<IntType *>(out)) = bitmap;
    out += (sizeof(IntType) + sizeof(uint32_t) - 1) / sizeof(uint32_t);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `reported`

```
      std::string msg;
      msg = "It is possible we have a buffer overrun. You reported having "
            "allocated "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `resize`

```
        size_t nValue = datatobepacked[k].size();
        datatobepacked[k].resize((datatobepacked[k].size() + 32 - 1) / 32 * 32);
        out = packi...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `return`

```
    resetBuffer();  // if you don't do this, the codec has a "memory".
    return in;
  }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `run`

```
      throw std::logic_error(
          "Decode run over output buffer. Potential buffer overflow!");
    }
```

[↑ Back to docs](fastpfor_h_docs.md)


## S

### `Simple8b`

```
 */
template <class EXCEPTIONCODER = Simple8b<true>>
class SimplePFor : public IntegerCODEC {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `SimplePFor`

```
/**
 * SimplePFor
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `Software`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](fastpfor_h_docs.md)

### `scheme`

```
 *
 * Designed by D. Lemire. This scheme is NOT patented.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `second`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](fastpfor_h_docs.md)

### `should`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `simple8b`

```
#include "packingvectors.h"
#include "simple8b.h"

```

[↑ Back to docs](fastpfor_h_docs.md)

### `simplify`

```
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implementation.)
   */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `size`

```
  /**
   * ps (page size) should be a multiple of BlockSize, any "large"
   * value should do.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `size_t`

```
  void resetBuffer() {
    for (size_t i = 0; i < datatobepacked.size(); ++i) {
      std::vector<IntType>().swap(datatobepacked[i]);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `sizeof`

```
        bitsPageSize(gccbits(PageSize)),
        datatobepacked(sizeof(IntType) * 8 + 1),
        bytescontainer(PageSize + 3 * PageSize / BlockSize) ...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `slightly`

```
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implementation.)
   */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `sometimes`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `spe`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `static_cast`

```
    assert(ps / BlockSize * BlockSize == ps);
    assert(gccbits(static_cast<uint32_t>(BlockSizeInUnitsOfPackSize * PACKSIZE - 1)) <= 8);
  }
```

[↑ Back to docs](fastpfor_h_docs.md)

### `std`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](fastpfor_h_docs.md)

### `stderr`

```
    if (oldnvalue < nvalue)
      fprintf(stderr,
          "It is possible we have a buffer overrun. You reported having allocated "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `storing`

```
                          cexcept * (maxb - b) + b * BlockSize +
                          8;  // the  extra 8 is the cost of storing maxbits
      if...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `string`

```
    if (oldnvalue < nvalue) {
      std::string msg;
      msg = "It is possible we have a buffer overrun. You reported having "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `support`

```
          typename IntType =
              uint32_t /* Integer type, currently support uint32_t or uint64_t */>
class FastPForImpl {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `swap`

```
    for (size_t i = 0; i < datatobepacked.size(); ++i) {
      std::vector<IntType>().swap(datatobepacked[i]);
    }
```

[↑ Back to docs](fastpfor_h_docs.md)


## T

### `The`

```
  /*
   * The input size (length) should be a multiple of
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
```

[↑ Back to docs](fastpfor_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `template`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize =
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `this`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `thiscost`

```
      cexcept += freqs[b + 1];
      uint32_t thiscost = cexcept * overheadofeachexcept +
                          cexcept * (maxb - b) + b * BlockSi...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `thisexceptioncontainer`

```
        *bc++ = maxb;
        std::vector<IntType> &thisexceptioncontainer =
            datatobepacked[maxb - bestb];
```

[↑ Back to docs](fastpfor_h_docs.md)

### `thisnvalue`

```
    while (out != finalout) {
      size_t thisnvalue(0);
      size_t thissize = static_cast<size_t>(
```

[↑ Back to docs](fastpfor_h_docs.md)

### `thissize`

```
      size_t thisnvalue(0);
      size_t thissize = static_cast<size_t>(
          finalout > PageSize + out ? PageSize : (finalout - out));
```

[↑ Back to docs](fastpfor_h_docs.md)

### `thread`

```
 *
 * In a multithreaded context, you may need one FastPFor per thread.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `through`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](fastpfor_h_docs.md)

### `throw`

```
    ++in;
    if (mynvalue > nvalue) throw NotEnoughStorage(mynvalue);
    nvalue = mynvalue;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `to_string`

```
            "allocated "
          + std::to_string(oldnvalue * sizeof(uint32_t))
          + " bytes for the compressed data but we needed "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `too`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `track`

```
                     size_t &nvalue) {
    uint32_t *const initout = out;  // keep track of this
    checkifdivisibleby(length, BlockSize);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `true`

```
 */
template <class EXCEPTIONCODER = Simple8b<true>>
class SimplePFor : public IntegerCODEC {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `type`

```
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
          typename IntType =
              uint32_t /* Integer type, currently...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `typename`

```
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
          typename IntType =
              uint32_t /* Integer type, currently...
```

[↑ Back to docs](fastpfor_h_docs.md)


## U

### `uint32_t`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize =
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
```

[↑ Back to docs](fastpfor_h_docs.md)

### `uint64_t`

```
          typename IntType =
              uint32_t /* Integer type, currently support uint32_t or uint64_t */>
class FastPForImpl {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `uint8_t`

```
  std::vector<std::vector<IntType>> datatobepacked;
  std::vector<uint8_t> bytescontainer;

```

[↑ Back to docs](fastpfor_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](fastpfor_h_docs.md)

### `unpackblock`

```
      const uint8_t cexcept = *bytep++;
      in = unpackblock<BlockSize>(in, out, b);
      if (cexcept > 0) {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `unpackmetight`

```
        datatobepacked[k].resize((nvalue + PACKSIZE - 1) / PACKSIZE * PACKSIZE);
        inexcept = packingvector<32>::unpackmetight(
            inex...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `unpackpointers`

```
    typename std::vector<IntType>::const_iterator
        unpackpointers[sizeof(IntType) * 8 + 1];
    for (uint32_t k = 1; k <= sizeof(IntType) * 8; ...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `usage`

```

  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
```

[↑ Back to docs](fastpfor_h_docs.md)

### `using`

```
public:
  using IntegerCODEC::encodeArray;
  using IntegerCODEC::decodeArray;
```

[↑ Back to docs](fastpfor_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `value`

```
template <uint32_t BlockSizeInUnitsOfPackSize =
              8, /* BlockSizeInUnitsOfPackSize can have value 4 or 8 */
          typename IntType =
```

[↑ Back to docs](fastpfor_h_docs.md)

### `vector`

```
#include "cpubenchmark.h"
#include "packingvectors.h"
#include "simple8b.h"
```

[↑ Back to docs](fastpfor_h_docs.md)

### `vectorization`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](fastpfor_h_docs.md)

### `void`

```
  // sometimes, mem. usage can grow too much, this clears it up
  void resetBuffer() {
    for (size_t i = 0; i < datatobepacked.size(); ++i) {
```

[↑ Back to docs](fastpfor_h_docs.md)


## W

### `was`

```
   * The input size (length) should be a multiple of
   * BlockSizeInUnitsOfPackSize * PACKSIZE. (This was done
   * to simplify slightly the implemen...
```

[↑ Back to docs](fastpfor_h_docs.md)

### `wheremeta`

```
    const uint32_t *const headerin = in++;
    const uint32_t wheremeta = headerin[0];
    const uint32_t *inexcept = headerin + wheremeta;
```

[↑ Back to docs](fastpfor_h_docs.md)

### `while`

```
    const IntType *const finalout(out + nvalue);
    while (out != finalout) {
      size_t thisnvalue(0);
```

[↑ Back to docs](fastpfor_h_docs.md)

### `wiley`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 *
```

[↑ Back to docs](fastpfor_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)


## Y

### `You`

```
      std::string msg;
      msg = "It is possible we have a buffer overrun. You reported having "
            "allocated "
```

[↑ Back to docs](fastpfor_h_docs.md)

### `you`

```
 *
 * In a multithreaded context, you may need one FastPFor per thread.
 *
```

[↑ Back to docs](fastpfor_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
