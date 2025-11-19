# Keywords Index: simdoptpfor.h

**Source:** `third_party/fastpfor/headers/simdoptpfor.h`
**Total Keywords:** 136

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `abs`

```
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `abstract`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `and`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `arxiv`

```
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `assert`

```

  assert(b <= 32);
  if (b == 32) {
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `available`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## B

### `Based`

```

/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `BlockSizeInUnitsOfPackSize`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Boytsov`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `back`

```
  uint32_t b =
      SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs.back();
  assert(b == 32);
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `billions`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `bsize`

```
  assert(b == 32);
  uint32_t bsize = tryB(b, in, len);
  const uint32_t mb = maxbits(in, in + len);
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## C

### `Combines`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `class`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class SIMDOPTPFor
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `cnr`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `com`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `common`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `compression`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `const`

```
  SIMDOPTPFor() {}
  uint32_t tryB(uint32_t b, const uint32_t *in, uint32_t len);
  uint32_t findBestB(const uint32_t *in, uint32_t len);
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `context`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `csize`

```
       i++) {
    const uint32_t csize = tryB(
        SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i],
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `cur`

```
  uint32_t size = div_roundup(len * b, 32);
  uint32_t curExcept = 0;

```

[↑ Back to docs](simdoptpfor_h_docs.md)


## D

### `Daniel`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Decoding`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Ding`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `define`

```
#ifndef SIMDOPTPFOR_H_
#define SIMDOPTPFOR_H_

```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `designed`

```
/**
 * SIMDOptPFor, a SIMD-version of OPTPFor designed by D. Lemire
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `div_roundup`

```
  }
  uint32_t size = div_roundup(len * b, 32);
  uint32_t curExcept = 0;
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `document`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `doi`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `don`

```
      28 + SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## E

### `ExceptionCoder`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class SIMDOPTPFor
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Experience`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `ecoder`

```
    return "SIMDOPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
       + SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::ecoder....
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `endif`

```

#endif /* SIMDOPTPFOR_H_ */

```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `exceptions`

```
      SIMDNewPFor<BlockSizeInUnitsOfPackSize,
                  ExceptionCoder>::exceptionsPositions[curExcept] = i;
      SIMDNewPFor<BlockSizeInUnit...
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## F

### `Fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `false`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class SIMDOPTPFor
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `following`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `for`

```
#include "simple16.h"
#include "simdnewpfor.h"

```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `from`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## G

### `gap`

```
                      ExceptionCoder>::exceptionsPositions[i - 1];
      const uint32_t gap = cur - prev;
      SIMDNewPFor<BlockSizeInUnitsOfPackSize...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `greater`

```
      28 + SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## I

### `Inverted`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `ifndef`

```

#ifndef SIMDOPTPFOR_H_
#define SIMDOPTPFOR_H_
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `include`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `index`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `integers`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## L

### `Lemire`

```
/**
 * SIMDOptPFor, a SIMD-version of OPTPFor designed by D. Lemire
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Leonid`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `len`

```
  SIMDOPTPFor() {}
  uint32_t tryB(uint32_t b, const uint32_t *in, uint32_t len);
  uint32_t findBestB(const uint32_t *in, uint32_t len);
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `linguin`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## M

### `maxbits`

```
  uint32_t bsize = tryB(b, in, len);
  const uint32_t mb = maxbits(in, in + len);
  uint32_t i = 0;
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `may`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `multithreaded`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## N

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `need`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `numbers`

```
      28 + SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## O

### `OPTPFor`

```
/**
 * SIMDOptPFor, a SIMD-version of OPTPFor designed by D. Lemire
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `one`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `onlinelibrary`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `optimized`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `ordering`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## P

### `Practice`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `papers`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `per`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `prev`

```
                                       ExceptionCoder>::exceptionsPositions[i];
      const uint32_t prev =
          SIMDNewPFor<BlockSizeInUnitsOfPa...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `processing`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `public`

```
class SIMDOPTPFor
    : public SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder> {
public:
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `pure`

```
template <uint32_t BlockSizeInUnitsOfPackSize, class ExceptionCoder>
__attribute__((pure)) uint32_t
SIMDOPTPFor<BlockSizeInUnitsOfPackSize, ExceptionC...
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## Q

### `query`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## R

### `Rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `results`

```
 *
 * Combines results from the following papers:
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `return`

```
  virtual std::string name() const {
    return "SIMDOPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
       + SIMDNewPFor<BlockSizeInUnit...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## S

### `SIMD`

```

#ifndef SIMDOPTPFOR_H_
#define SIMDOPTPFOR_H_
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `SIMDNewPFor`

```
class SIMDOPTPFor
    : public SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder> {
public:
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `SIMDOPTPFOR_H_`

```

#ifndef SIMDOPTPFOR_H_
#define SIMDOPTPFOR_H_
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `SIMDOPTPFor`

```
          class ExceptionCoder = Simple16<false>>
class SIMDOPTPFor
    : public SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder> {
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `SIMDOptPFor`

```
/**
 * SIMDOptPFor, a SIMD-version of OPTPFor designed by D. Lemire
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Silvestri`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Simple16`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class SIMDOPTPFor
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Software`

```
 * through std::vectorization
 * Software: Practice & Experience
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Suel`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `s_at_gmail`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `schemes`

```
      28 + SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `second`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `silvestri_at_isti`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `simdnewpfor`

```
#include "simple16.h"
#include "simdnewpfor.h"

```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `simple16`

```
#include "util.h"
#include "simple16.h"
#include "simdnewpfor.h"
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `size`

```
  }
  uint32_t size = div_roundup(len * b, 32);
  uint32_t curExcept = 0;
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `size_t`

```
    }
    size_t encodedExceptions_sz;
    SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::ecoder
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `some`

```
      28 + SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `spe`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `static_cast`

```
                         /*&encodedExceptions[0], */ encodedExceptions_sz);
    size += static_cast<uint32_t>(encodedExceptions_sz);
  }
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `std`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `string`

```

  virtual std::string name() const {
    return "SIMDOPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `such`

```
      28 + SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## T

### `Takeshi`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `template`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `than`

```
      28 + SIMDNewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `thread`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `through`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `to_string`

```
  virtual std::string name() const {
    return "SIMDOPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
       + SIMDNewPFor<BlockSizeInUnit...
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## U

### `uint32_t`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"
#include "simple16.h"
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## V

### `Venturini`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `vectorization`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through std::vectorization
 * Software: Practice & Experience
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `venturini_at_isti`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `version`

```
/**
 * SIMDOptPFor, a SIMD-version of OPTPFor designed by D. Lemire
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `virtual`

```

  virtual std::string name() const {
    return "SIMDOPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## W

### `WWW`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `was`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `which`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `while`

```
  uint32_t i = 0;
  while (
      mb >
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `wiley`

```
 * http://arxiv.org/abs/1209.2137
 * http://onlinelibrary.wiley.com/doi/10.1002/spe.2203/abstract
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `with`

```
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simdoptpfor_h_docs.md)


## Y

### `Yamamuro`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `Yan`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](simdoptpfor_h_docs.md)

### `you`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](simdoptpfor_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
