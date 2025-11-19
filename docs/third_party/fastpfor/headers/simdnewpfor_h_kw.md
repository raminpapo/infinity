# Keywords Index: simdnewpfor.h

**Source:** `third_party/fastpfor/headers/simdnewpfor.h`
**Total Keywords:** 189

---


## A

### `ASSERT`

```
  }
  ASSERT(len == static_cast<size_t>(in - initin),
      std::to_string(len) + " " + std::to_string(in - initin));
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `abs`

```
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `abstract`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `and`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `arxiv`

```
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `assert`

```

  assert(b <= 32);

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `available`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## B

### `Based`

```

/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `BlockSize`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `BlockSizeInUnitsOfPackSize`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Boytsov`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `back`

```
  }
  return possLogs.back();
}
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `beginout`

```

    uint32_t *beginout(out); // we use this later
    usimdunpack(reinterpret_cast<const __m128i *>(in), out, b);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `billions`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `blocks`

```

  /* Output the number of blocks */
  *out++ = numBlocks;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `buffer`

```
  if (nvalue > initnvalue) {
    fprintf(stderr, "we have a possible buffer overrun\n");
  }
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## C

### `Combines`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `checkifdivisibleby`

```
#endif
  checkifdivisibleby(len, BlockSize);
  const size_t initnvalue = nvalue;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `class`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class SIMDNewPFor : public IntegerCODEC {
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `cnr`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `codecs`

```
#include "util.h"
#include "codecs.h"
#include "newpfor.h"
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `com`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `common`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `compression`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `const`

```
        exceptions(4 * BlockSize + TAIL_MERGIN + 1), tobecoded(BlockSize) {}
  static uint32_t tryB(uint32_t b, const uint32_t *in, uint32_t len);
  v...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `context`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `csize`

```
    const uint32_t *in, const size_t len, uint32_t *out, size_t &nvalue) {
  size_t csize;
#ifndef NDEBUG
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `cur`

```
  uint32_t i;
  uint32_t curExcept;

```

[↑ Back to docs](simdnewpfor_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Decoding`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Ding`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `define`

```
#ifndef SIMDNEWPFOR_H_
#define SIMDNEWPFOR_H_

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `designed`

```
/**
 * SIMDNewPFD, a SIMD-version of NewPFD designed by D. Lemire.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `div_roundup`

```

  uint32_t numBlocks = div_roundup(static_cast<uint32_t>(len), BlockSize);

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `document`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `doi`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `don`

```
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28

```

[↑ Back to docs](simdnewpfor_h_docs.md)


## E

### `ExceptionCoder`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class SIMDNewPFor : public IntegerCODEC {
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Experience`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `ecoder`

```
  SIMDNewPFor()
      : ecoder(), exceptionsPositions(BlockSize), exceptionsValues(BlockSize),
        exceptions(4 * BlockSize + TAIL_MERGIN + 1), to...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `else`

```
        nExceptions++;
      } else {
        tobecoded[i] = in[i];
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `endif`

```
  const uint32_t *const initout(out);
#endif
  checkifdivisibleby(len, BlockSize);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `enum`

```

  enum {
    PFORDELTA_B = 6,
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `exceptional`

```
             static_cast<uint32_t>(encodedExceptions_sz);
    /* Write exceptional values */

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `exceptions`

```
  SIMDNewPFor()
      : ecoder(), exceptionsPositions(BlockSize), exceptionsValues(BlockSize),
        exceptions(4 * BlockSize + TAIL_MERGIN + 1), to...
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## F

### `Fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `false`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class SIMDNewPFor : public IntegerCODEC {
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `following`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `for`

```
#include "codecs.h"
#include "newpfor.h"
#include "simple16.h"
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `fprintf`

```
  if (nvalue > initnvalue) {
    fprintf(stderr, "we have a possible buffer overrun\n");
  }
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `from`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## G

### `greater`

```
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28

```

[↑ Back to docs](simdnewpfor_h_docs.md)


## H

### `have`

```
  if (nvalue > initnvalue) {
    fprintf(stderr, "we have a possible buffer overrun\n");
  }
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## I

### `IntegerCODEC`

```
          class ExceptionCoder = Simple16<false>>
class SIMDNewPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Inverted`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `ifdef`

```
  nvalue = 1;
#ifdef STATS
  std::vector<uint32_t> stats(33, 0);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `ifndef`

```

#ifndef SIMDNEWPFOR_H_
#define SIMDNEWPFOR_H_
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `include`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `index`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `initin`

```
#ifndef NDEBUG
  const uint32_t *const initin(in);
  const uint32_t *const initout(out);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `initnvalue`

```
  checkifdivisibleby(len, BlockSize);
  const size_t initnvalue = nvalue;

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `initout`

```

    const uint32_t *const initout(out);
    for (uint32_t i = 0; i < len; i++) {
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `integers`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Leonid`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `later`

```

    uint32_t *beginout(out); // we use this later
    usimdunpack(reinterpret_cast<const __m128i *>(in), out, b);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `len`

```
        exceptions(4 * BlockSize + TAIL_MERGIN + 1), tobecoded(BlockSize) {}
  static uint32_t tryB(uint32_t b, const uint32_t *in, uint32_t len);
  v...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `linguin`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `lpos`

```

    for (uint32_t e = 0, lpos = -1; e < nExceptions; e++) {
      lpos += exceptions[e] + 1;
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## M

### `maxbits`

```
    const uint32_t *in, uint32_t len) {
  const uint32_t mb = maxbits(in, in + len);
  uint32_t i = 0;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `may`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `multithreaded`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## N

### `NDEBUG`

```
  size_t csize;
#ifndef NDEBUG
  const uint32_t *const initin(in);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `NewPFD`

```
/**
 * SIMDNewPFD, a SIMD-version of NewPFD designed by D. Lemire.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `NewPFor`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `NotEnoughStorage`

```
  if (BlockSize * (*in) > nvalue)
    throw NotEnoughStorage(*in);
  const uint32_t numBlocks = *in++;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `need`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `newpfor`

```
#include "codecs.h"
#include "newpfor.h"
#include "simple16.h"
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `number`

```
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `numbers`

```
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `nvalue`

```

  virtual void encodeBlock(const uint32_t *in, uint32_t *out, size_t &nvalue);

```

[↑ Back to docs](simdnewpfor_h_docs.md)


## O

### `Output`

```

  /* Output the number of blocks */
  *out++ = numBlocks;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `one`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `onlinelibrary`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `optimized`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `ordering`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `out`

```

  virtual void encodeBlock(const uint32_t *in, uint32_t *out, size_t &nvalue);

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `overrun`

```
  if (nvalue > initnvalue) {
    fprintf(stderr, "we have a possible buffer overrun\n");
  }
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## P

### `PACKSIZE`

```
    PFORDELTA_INVERSERATIO = 10,
    PACKSIZE = 32,
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `PFORDELTA_B`

```
  enum {
    PFORDELTA_B = 6,
    PFORDELTA_NEXCEPT = 10,
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `PFORDELTA_EXCEPTSZ`

```
    PFORDELTA_NEXCEPT = 10,
    PFORDELTA_EXCEPTSZ = 16,
    TAIL_MERGIN = 1024,
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `PFORDELTA_INVERSERATIO`

```
    TAIL_MERGIN = 1024,
    PFORDELTA_INVERSERATIO = 10,
    PACKSIZE = 32,
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `PFORDELTA_NEXCEPT`

```
    PFORDELTA_B = 6,
    PFORDELTA_NEXCEPT = 10,
    PFORDELTA_EXCEPTSZ = 16,
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Practice`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `papers`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `per`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `possible`

```
  if (nvalue > initnvalue) {
    fprintf(stderr, "we have a possible buffer overrun\n");
  }
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `prev`

```
        const uint32_t cur = exceptionsPositions[i];
        const uint32_t prev = exceptionsPositions[i - 1];

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `printf`

```
  for (uint32_t k = 0; k < 33; ++k)
    printf("simdnewpfor b=%u %u\n", k, stats[k]);
#endif
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `processing`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `public`

```
          class ExceptionCoder = Simple16<false>>
class SIMDNewPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `pure`

```
template <uint32_t BlockSizeInUnitsOfPackSize, class ExceptionCoder>
__attribute__((pure)) uint32_t
SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionC...
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## Q

### `query`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## R

### `Rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `reinterpret_cast`

```
    assert(BlockSize == 128);
    usimdpack(&tobecoded[0], reinterpret_cast<__m128i *>(out), b);
    out += 4 * b;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `results`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `return`

```
  virtual std::string name() const {
    return "SIMDNewPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
           + ecoder.name() + ">";
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## S

### `SIMD`

```

#ifndef SIMDNEWPFOR_H_
#define SIMDNEWPFOR_H_
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `SIMDNEWPFOR_H_`

```

#ifndef SIMDNEWPFOR_H_
#define SIMDNEWPFOR_H_
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `SIMDNewPFD`

```
/**
 * SIMDNewPFD, a SIMD-version of NewPFD designed by D. Lemire.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `SIMDNewPFor`

```
          class ExceptionCoder = Simple16<false>>
class SIMDNewPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `STATS`

```
  nvalue = 1;
#ifdef STATS
  std::vector<uint32_t> stats(33, 0);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Silvestri`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Simple16`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class SIMDNewPFor : public IntegerCODEC {
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Software`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Suel`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `s_at_gmail`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `schemes`

```
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `second`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `silvestri_at_isti`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `simdnewpfor`

```
  for (uint32_t k = 0; k < 33; ++k)
    printf("simdnewpfor b=%u %u\n", k, stats[k]);
#endif
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `simple16`

```
#include "newpfor.h"
#include "simple16.h"
#include "usimdbitpacking.h"
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `size`

```

  virtual void encodeBlock(const uint32_t *in, uint32_t *out, size_t &nvalue);

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `size_t`

```

  virtual void encodeBlock(const uint32_t *in, uint32_t *out, size_t &nvalue);

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `some`

```
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `spe`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `static`

```
        exceptions(4 * BlockSize + TAIL_MERGIN + 1), tobecoded(BlockSize) {}
  static uint32_t tryB(uint32_t b, const uint32_t *in, uint32_t len);
  v...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `static_cast`

```
             (nExceptions << PFORDELTA_EXCEPTSZ) |
             static_cast<uint32_t>(encodedExceptions_sz);
    /* Write exceptional values */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `stats`

```
#ifdef STATS
  std::vector<uint32_t> stats(33, 0);
#endif
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `std`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `stderr`

```
  if (nvalue > initnvalue) {
    fprintf(stderr, "we have a possible buffer overrun\n");
  }
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `string`

```
                                      uint32_t *out, size_t &nvalue);
  virtual std::string name() const {
    return "SIMDNewPFor<" + std::to_string(...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `such`

```
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28

```

[↑ Back to docs](simdnewpfor_h_docs.md)


## T

### `TAIL_MERGIN`

```
    PFORDELTA_EXCEPTSZ = 16,
    TAIL_MERGIN = 1024,
    PFORDELTA_INVERSERATIO = 10,
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Takeshi`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `template`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `than`

```
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `this`

```

    uint32_t *beginout(out); // we use this later
    usimdunpack(reinterpret_cast<const __m128i *>(in), out, b);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `thread`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `through`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `throw`

```
  if (BlockSize * (*in) > nvalue)
    throw NotEnoughStorage(*in);
  const uint32_t numBlocks = *in++;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `to_string`

```
  virtual std::string name() const {
    return "SIMDNewPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
           + ecoder.name() + ">";
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `tobecoded`

```
      : ecoder(), exceptionsPositions(BlockSize), exceptionsValues(BlockSize),
        exceptions(4 * BlockSize + TAIL_MERGIN + 1), tobecoded(BlockSiz...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `twonexceptions`

```

    size_t twonexceptions = 2 * nExceptions;
    ++in;
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## U

### `uint32_t`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `use`

```

    uint32_t *beginout(out); // we use this later
    usimdunpack(reinterpret_cast<const __m128i *>(in), out, b);
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `usimdbitpacking`

```
#include "simple16.h"
#include "usimdbitpacking.h"

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `usimdpack`

```
    assert(BlockSize == 128);
    usimdpack(&tobecoded[0], reinterpret_cast<__m128i *>(out), b);
    out += 4 * b;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `usimdunpack`

```
    uint32_t *beginout(out); // we use this later
    usimdunpack(reinterpret_cast<const __m128i *>(in), out, b);
    in += 4 * b;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `using`

```
public:
  using IntegerCODEC::encodeArray;
  using IntegerCODEC::decodeArray;
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"
#include "codecs.h"
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## V

### `Venturini`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `values`

```
             static_cast<uint32_t>(encodedExceptions_sz);
    /* Write exceptional values */

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `vector`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `vectorization`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `venturini_at_isti`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `version`

```
/**
 * SIMDNewPFD, a SIMD-version of NewPFD designed by D. Lemire.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `virtual`

```
  static uint32_t tryB(uint32_t b, const uint32_t *in, uint32_t len);
  virtual uint32_t findBestB(const uint32_t *in, uint32_t len);

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `void`

```

  virtual void encodeBlock(const uint32_t *in, uint32_t *out, size_t &nvalue);

```

[↑ Back to docs](simdnewpfor_h_docs.md)


## W

### `WWW`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Write`

```
             static_cast<uint32_t>(encodedExceptions_sz);
    /* Write exceptional values */

```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `was`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `which`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `while`

```
  uint32_t i = 0;
  while (mb > 28 + possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater than 28
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `wiley`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `with`

```
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## Y

### `Yamamuro`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `Yan`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdnewpfor_h_docs.md)

### `you`

```
 *
 * In a multithreaded context, you may need one NewPFor per thread.
 *
```

[↑ Back to docs](simdnewpfor_h_docs.md)


## _

### `__m128i`

```
    assert(BlockSize == 128);
    usimdpack(&tobecoded[0], reinterpret_cast<__m128i *>(out), b);
    out += 4 * b;
```

[↑ Back to docs](simdnewpfor_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
