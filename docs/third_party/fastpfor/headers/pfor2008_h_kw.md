# Keywords Index: pfor2008.h

**Source:** `third_party/fastpfor/headers/pfor2008.h`
**Total Keywords:** 238

---


## A

### `ACM`

```
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `April`

```
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `accumulator`

```
  uint32_t howmanybits(const uint32_t *in, const size_t len) {
    uint32_t accumulator = 0;
    for (uint32_t k = 0; k < len; ++k) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `actual`

```
       *
       * We use their formula (3.1.5) to estimate actual number
       * of total exceptions, including compulsory exceptions.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `and`

```
 * or 32 bits.
 * So I just copied PFor and made the required changes.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `are`

```
  };
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `asmbits`

```
    for (uint32_t k = rstart; k < rstart + samplesize; ++k) {
      freqs[asmbits(in[k])]++;
    }
```

[↑ Back to docs](pfor2008_h_docs.md)

### `assert`

```
        l = len - i;
        assert(l <= maxsize);
      }
```

[↑ Back to docs](pfor2008_h_docs.md)

### `assign`

```
    }
    codedcopy.assign(in, in + BlockSize);
    uint32_t firstexcept = miss[0];
```

[↑ Back to docs](pfor2008_h_docs.md)


## B

### `Beijing`

```
 * search engines.
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `BlockSize`

```
  enum {
    BlockSizeInUnitsOfPackSize = 4,
    PACKSIZE = 32,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `BlockSizeInUnitsOfPackSize`

```
  enum {
    BlockSizeInUnitsOfPackSize = 4,
    PACKSIZE = 32,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `base`

```
  PFor2008() : codedcopy(BlockSize), miss(BlockSize) {}
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `befin`

```
#ifndef NDEBUG
      const uint32_t *const befin(in);
#endif
```

[↑ Back to docs](pfor2008_h_docs.md)

### `begin`

```
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
                             uint32_t *__restrict__ outputbegin,
                       ...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `bestb`

```
    }
    uint32_t bestb = maxb;
    uint32_t numberofexceptions = 0;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `bestcost`

```
    double Erate = 0;
    double bestcost = maxb;
    for (uint32_t b = bestb - 1; b < maxb; --b) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `bit`

```
#include "codecs.h"
#include "bitpacking.h"
#include "util.h"
```

[↑ Back to docs](pfor2008_h_docs.md)

### `bitpacking`

```
#include "codecs.h"
#include "bitpacking.h"
#include "util.h"
```

[↑ Back to docs](pfor2008_h_docs.md)

### `bits`

```
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
 * So I just copied PFor and made the required changes.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `bitsforfirstexcept`

```
      in += BlockSize;
      const uint32_t bitsforfirstexcept = blocksizeinbits;
      const uint32_t firstexceptmask = (1U << blocksizeinbits) - 1;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `blocksizeinbits`

```
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
    blocksizeinbits = 7 // constexprbits(BlockSize)
  };
```

[↑ Back to docs](pfor2008_h_docs.md)

### `buffers`

```
  };
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `but`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](pfor2008_h_docs.md)


## C

### `Chen`

```
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). A...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `China`

```
 * search engines.
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Conference`

```
 * search engines.
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `caching`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `can`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `cci`

```
    {
      std::vector<uint32_t>::iterator cci = codedcopy.begin();
      for (uint32_t k = 0; k < BlockSize; ++k, ++cci) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `changes`

```
 * or 32 bits.
 * So I just copied PFor and made the required changes.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `checkifdivisibleby`

```
    const uint32_t maxb = howmanybits(in, len);
    checkifdivisibleby(len, BlockSize);
    const uint32_t *const initout(out);
```

[↑ Back to docs](pfor2008_h_docs.md)

### `choose`

```
    std::vector<uint32_t> freqs(33);
    // we choose the sample to be consecutive
    uint32_t rstart =
```

[↑ Back to docs](pfor2008_h_docs.md)

### `chosen`

```
       * need to somehow compensate for compulsory exceptions
       * when the chosen number of bits is small.
       *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `class`

```
 */
class PFor2008 : public IntegerCODEC {
public:
```

[↑ Back to docs](pfor2008_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"
#include "bitpacking.h"
```

[↑ Back to docs](pfor2008_h_docs.md)

### `codedcopy`

```
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `coding`

```
  PFor2008() : codedcopy(BlockSize), miss(BlockSize) {}
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](pfor2008_h_docs.md)

### `compensate`

```
       * though this is not explicit in the original paper, you
       * need to somehow compensate for compulsory exceptions
       * when the chosen...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `compressed`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `compulcur`

```
          // compulsory exception
          uint32_t compulcur = prev + maxgap;
          *(exceptions++) = codedcopy[compulcur];
```

[↑ Back to docs](pfor2008_h_docs.md)

### `compulsory`

```
       * though this is not explicit in the original paper, you
       * need to somehow compensate for compulsory exceptions
       * when the chosen...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `consecutive`

```
    std::vector<uint32_t> freqs(33);
    // we choose the sample to be consecutive
    uint32_t rstart =
```

[↑ Back to docs](pfor2008_h_docs.md)

### `const`

```
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
    blocksizeinbits = 7 // constexprbits(BlockSize)
  };
```

[↑ Back to docs](pfor2008_h_docs.md)

### `constexprbits`

```
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
    blocksizeinbits = 7 // constexprbits(BlockSize)
  };
```

[↑ Back to docs](pfor2008_h_docs.md)

### `context`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `copied`

```
 * or 32 bits.
 * So I just copied PFor and made the required changes.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `corrupted`

```
      } else {
        throw std::logic_error("corrupted?");
      }
```

[↑ Back to docs](pfor2008_h_docs.md)

### `cur`

```
      for (size_t i = 1; i < exceptcounter; ++i) {
        uint32_t cur = miss[i];
        // they don't include this part, but it is required:
```

[↑ Back to docs](pfor2008_h_docs.md)


## D

### `DATATYPE`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](pfor2008_h_docs.md)

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](pfor2008_h_docs.md)

### `defaultsamplesize`

```
      return 0;
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
```

[↑ Back to docs](pfor2008_h_docs.md)

### `define`

```
#ifndef PFOR2008_H_
#define PFOR2008_H_

```

[↑ Back to docs](pfor2008_h_docs.md)

### `delta`

```
  PFor2008() : codedcopy(BlockSize), miss(BlockSize) {}
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `describes`

```
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
    // a sample, but this only makes sense if you
```

[↑ Back to docs](pfor2008_h_docs.md)

### `don`

```
  PFor2008() : codedcopy(BlockSize), miss(BlockSize) {}
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `double`

```
    uint32_t numberofexceptions = 0;
    double Erate = 0;
    double bestcost = maxb;
```

[↑ Back to docs](pfor2008_h_docs.md)


## E

### `EXCEPTTYPE`

```
  }
  template <class EXCEPTTYPE>
#ifndef NDEBUG
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Erate`

```
    uint32_t numberofexceptions = 0;
    double Erate = 0;
    double bestcost = maxb;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `eds`

```
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `else`

```
      }
    } else {
      for (uint32_t i = 1; i < exceptcounter; ++i) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `end_exception`

```
          &i, // i points to value of the first exception
      const EXCEPTTYPE *__restrict__ end_exception,
      size_t next_exception // points to...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `endexceptpointer`

```
    const uint32_t firstexceptmask = (1U << blocksizeinbits) - 1;
    const EXCEPTTYPE *endexceptpointer = except;
    const EXCEPTTYPE *const initexc...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `endif`

```
    const uint32_t *const finalin(in + len);
#endif
    const uint32_t maxsize = (1U << (32 - blocksizeinbits - 1));
```

[↑ Back to docs](pfor2008_h_docs.md)

### `engines`

```
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
 *  Proceeedings of 17th Conference on the World Wi...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `enum`

```

  enum {
    BlockSizeInUnitsOfPackSize = 4,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `estimate`

```
       *
       * We use their formula (3.1.5) to estimate actual number
       * of total exceptions, including compulsory exceptions.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `except`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `exceptcounter`

```
    }
    size_t exceptcounter = 0;
    const uint32_t maxgap = 1U << b;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `exceptindex`

```
      const uint32_t firstexceptmask = (1U << blocksizeinbits) - 1;
      const uint32_t exceptindex = static_cast<uint32_t>(i - &exceptions[0]);
    ...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `exception`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `exceptions`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `explicit`

```
      /**
       * though this is not explicit in the original paper, you
       * need to somehow compensate for compulsory exceptions
```

[↑ Back to docs](pfor2008_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](pfor2008_h_docs.md)

### `Follows`

```
/**
 * Follows:
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `fastpack`

```
    for (uint32_t j = 0; j != BlockSize; j += PACKSIZE) {
      fastpack(source + j, out, bit);
      out += bit;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `fastunpack`

```
    for (uint32_t j = 0; j != BlockSize; j += PACKSIZE) {
      fastunpack(source, out + j, bit);
      source += bit;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `finalin`

```
#ifndef NDEBUG
    const uint32_t *const finalin(in + len);
#endif
```

[↑ Back to docs](pfor2008_h_docs.md)

### `first`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `firstexcept`

```
    codedcopy.assign(in, in + BlockSize);
    uint32_t firstexcept = miss[0];
    uint32_t prev = 0;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `firstexceptmask`

```
      const uint32_t bitsforfirstexcept = blocksizeinbits;
      const uint32_t firstexceptmask = (1U << blocksizeinbits) - 1;
      const uint32_t ex...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `for`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `formula`

```
       *
       * We use their formula (3.1.5) to estimate actual number
       * of total exceptions, including compulsory exceptions.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `frame`

```
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
    size_t samplesize = size > defaultsamplesize ? defaultsa...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `freqs`

```
    size_t samplesize = size > defaultsamplesize ? defaultsamplesize : size;
    std::vector<uint32_t> freqs(33);
    // we choose the sample to be co...
```

[↑ Back to docs](pfor2008_h_docs.md)


## H

### `Hon`

```
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Huai`

```
 * search engines.
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `happen`

```
    } else {
      throw std::logic_error("should not happen");
    }
```

[↑ Back to docs](pfor2008_h_docs.md)

### `headerin`

```
    for (size_t k = 0; k < nvalue / BlockSize; ++k) {
      const uint32_t *const headerin(in);
      ++in;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `headerout`

```
    for (size_t k = 0; k < len / BlockSize; ++k) {
      uint32_t *const headerout(out);
      ++out;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `howmanybits`

```

  uint32_t howmanybits(const uint32_t *in, const size_t len) {
    uint32_t accumulator = 0;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `howmanyexcept`

```
    }
    const size_t howmanyexcept = i - &exceptions[0];
    if (maxb == 32) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)


## I

### `IntegerCODEC`

```
 */
class PFor2008 : public IntegerCODEC {
public:
```

[↑ Back to docs](pfor2008_h_docs.md)

### `ifndef`

```

#ifndef PFOR2008_H_
#define PFOR2008_H_
```

[↑ Back to docs](pfor2008_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](pfor2008_h_docs.md)

### `including`

```
       * We use their formula (3.1.5) to estimate actual number
       * of total exceptions, including compulsory exceptions.
       */
```

[↑ Back to docs](pfor2008_h_docs.md)

### `initexcept`

```
    const EXCEPTTYPE *endexceptpointer = except;
    const EXCEPTTYPE *const initexcept(except);
    for (size_t k = 0; k < nvalue / BlockSize; ++k) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `initin`

```
#ifndef NDEBUG
    const uint32_t *const initin = in;
#endif
```

[↑ Back to docs](pfor2008_h_docs.md)

### `initout`

```
    checkifdivisibleby(len, BlockSize);
    const uint32_t *const initout(out);
    std::vector<DATATYPE> exceptions(len);
```

[↑ Back to docs](pfor2008_h_docs.md)

### `inputbegin`

```
      const uint32_t
          *__restrict__ inputbegin, // points to the first packed word
      DATATYPE *__restrict__ outputbegin,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `inverted`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `iterator`

```
    {
      std::vector<uint32_t>::iterator cci = codedcopy.begin();
      for (uint32_t k = 0; k < BlockSize; ++k, ++cci) {
```

[↑ Back to docs](pfor2008_h_docs.md)


## J

### `just`

```
 * or 32 bits.
 * So I just copied PFor and made the required changes.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](pfor2008_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Liu`

```
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Long`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](pfor2008_h_docs.md)

### `len`

```

  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `like`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](pfor2008_h_docs.md)

### `list`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `location`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `logic_error`

```
      } else {
        throw std::logic_error("corrupted?");
      }
```

[↑ Back to docs](pfor2008_h_docs.md)

### `looks`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](pfor2008_h_docs.md)


## M

### `made`

```
 * or 32 bits.
 * So I just copied PFor and made the required changes.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `makes`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `maxb`

```
  static uint32_t determineBestBase(const DATATYPE *in, size_t size,
                                    const uint32_t maxb) {
    if (size == 0)
```

[↑ Back to docs](pfor2008_h_docs.md)

### `maxgap`

```
    size_t exceptcounter = 0;
    const uint32_t maxgap = 1U << b;
    {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `maxsize`

```
#endif
    const uint32_t maxsize = (1U << (32 - blocksizeinbits - 1));
    size_t totalnvalue(1);
```

[↑ Back to docs](pfor2008_h_docs.md)

### `may`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `miss`

```
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
  typedef uint32_t
```

[↑ Back to docs](pfor2008_h_docs.md)

### `more`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](pfor2008_h_docs.md)

### `multithreaded`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)


## N

### `NDEBUG`

```
    *out++ = static_cast<uint32_t>(len);
#ifndef NDEBUG
    const uint32_t *const finalin(in + len);
```

[↑ Back to docs](pfor2008_h_docs.md)

### `New`

```
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](pfor2008_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](pfor2008_h_docs.md)

### `need`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `next_exception`

```
      const EXCEPTTYPE *__restrict__ end_exception,
      size_t next_exception // points to the position of the first exception
      ) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `none`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `not`

```
      /**
       * though this is not explicit in the original paper, you
       * need to somehow compensate for compulsory exceptions
```

[↑ Back to docs](pfor2008_h_docs.md)

### `number`

```
    uint32_t bestb = maxb;
    uint32_t numberofexceptions = 0;
    double Erate = 0;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `numberofexceptions`

```
    uint32_t bestb = maxb;
    uint32_t numberofexceptions = 0;
    double Erate = 0;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue) override {
    *out++ = static_cast<uint32_...
```

[↑ Back to docs](pfor2008_h_docs.md)


## O

### `one`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `only`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `original`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](pfor2008_h_docs.md)

### `our`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](pfor2008_h_docs.md)

### `out`

```
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
                             uint32_t *__restrict__ outputbegin,
                       ...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `out16`

```
    } else if (maxb == 16) {
      uint16_t *out16 = reinterpret_cast<uint16_t *>(out);
      for (uint32_t t = 0; t < howmanyexcept; ++t)
```

[↑ Back to docs](pfor2008_h_docs.md)

### `out8`

```
    } else if (maxb == 8) {
      uint8_t *out8 = reinterpret_cast<uint8_t *>(out);
      for (uint32_t t = 0; t < howmanyexcept; ++t)
```

[↑ Back to docs](pfor2008_h_docs.md)

### `outputbegin`

```
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
                             uint32_t *__restrict__ outputbegin,
                       ...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `override`

```
  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue) override {
    *out++ = static_cast<uint32_...
```

[↑ Back to docs](pfor2008_h_docs.md)


## P

### `PACKSIZE`

```
    BlockSizeInUnitsOfPackSize = 4,
    PACKSIZE = 32,
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `PFOR2008_H_`

```

#ifndef PFOR2008_H_
#define PFOR2008_H_
```

[↑ Back to docs](pfor2008_h_docs.md)

### `PFor`

```

namespace FastPForLib {

```

[↑ Back to docs](pfor2008_h_docs.md)

### `PFor2008`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Performance`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Press`

```
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Proceeedings`

```
 * search engines.
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `packblock`

```
    if (exceptcounter == 0) {
      packblock(in, outputbegin, b);
      return BlockSize;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `packed`

```
      const uint32_t
          *__restrict__ inputbegin, // points to the first packed word
      DATATYPE *__restrict__ outputbegin,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `paper`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](pfor2008_h_docs.md)

### `part`

```
        uint32_t cur = miss[i];
        // they don't include this part, but it is required:
        while (cur > maxgap + prev) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `per`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `points`

```
      const uint32_t
          *__restrict__ inputbegin, // points to the first packed word
      DATATYPE *__restrict__ outputbegin,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `position`

```
      const EXCEPTTYPE *__restrict__ end_exception,
      size_t next_exception // points to the position of the first exception
      ) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `prev`

```
    uint32_t firstexcept = miss[0];
    uint32_t prev = 0;
    *(exceptions++) = codedcopy[firstexcept];
```

[↑ Back to docs](pfor2008_h_docs.md)

### `public`

```
 */
class PFor2008 : public IntegerCODEC {
public:
```

[↑ Back to docs](pfor2008_h_docs.md)


## R

### `rand`

```
        size > samplesize
            ? (rand() % (static_cast<uint32_t>(size - samplesize)))
            : 0U;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `reference`

```
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
    size_t samplesize = size > defaultsamplesize ? defaultsa...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `reinterpret_cast`

```
    } else if (maxb == 16) {
      uint16_t *out16 = reinterpret_cast<uint16_t *>(out);
      for (uint32_t t = 0; t < howmanyexcept; ++t)
```

[↑ Back to docs](pfor2008_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `required`

```
 * or 32 bits.
 * So I just copied PFor and made the required changes.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `return`

```
    if (size == 0)
      return 0;
    const size_t defaultsamplesize = 64 * 1024;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `returns`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `reusable`

```
  };
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `rstart`

```
    // we choose the sample to be consecutive
    uint32_t rstart =
        size > samplesize
```

[↑ Back to docs](pfor2008_h_docs.md)


## S

### `Suel`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `sample`

```
      return 0;
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
```

[↑ Back to docs](pfor2008_h_docs.md)

### `samplesize`

```
      return 0;
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
```

[↑ Back to docs](pfor2008_h_docs.md)

### `search`

```
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
 *  Proceeedings of 17th Conference on the World Wi...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `sense`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `should`

```
    } else {
      throw std::logic_error("should not happen");
    }
```

[↑ Back to docs](pfor2008_h_docs.md)

### `similar`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `size`

```
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
    blocksizeinbits = 7 // constexprbits(BlockSize)
  };
```

[↑ Back to docs](pfor2008_h_docs.md)

### `size_t`

```
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE *in, size_t size,
                                    c...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `small`

```
       * need to somehow compensate for compulsory exceptions
       * when the chosen number of bits is small.
       *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `somehow`

```
       * though this is not explicit in the original paper, you
       * need to somehow compensate for compulsory exceptions
       * when the chosen...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `sorting`

```
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
    // a sample, but this only makes sense if you
```

[↑ Back to docs](pfor2008_h_docs.md)

### `source`

```

  void packblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    for (uint32_t j = 0; j != BlockSize; j += PACKSIZE) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `static`

```
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE *in, size_t size,
                                    c...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `static_cast`

```
        size > samplesize
            ? (rand() % (static_cast<uint32_t>(size - samplesize)))
            : 0U;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `std`

```
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `stored`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `string`

```

  virtual std::string name() const override {
    return "PFor2008";
```

[↑ Back to docs](pfor2008_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Tomkins`

```
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `template`

```
  }
  template <class EXCEPTTYPE>
#ifndef NDEBUG
```

[↑ Back to docs](pfor2008_h_docs.md)

### `that`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `their`

```
       *
       * We use their formula (3.1.5) to estimate actual number
       * of total exceptions, including compulsory exceptions.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `there`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `these`

```
  };
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `they`

```
        uint32_t cur = miss[i];
        // they don't include this part, but it is required:
        while (cur > maxgap + prev) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `this`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](pfor2008_h_docs.md)

### `thiscost`

```
      }
      const double thiscost = b + Erate * maxb;
      if (thiscost <= bestcost) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `thisnvalue`

```
      }
      size_t thisnvalue = nvalue - totalnvalue;
      assert(in + i + l <= finalin);
```

[↑ Back to docs](pfor2008_h_docs.md)

### `though`

```
      /**
       * though this is not explicit in the original paper, you
       * need to somehow compensate for compulsory exceptions
```

[↑ Back to docs](pfor2008_h_docs.md)

### `thread`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `throw`

```
      } else {
        throw std::logic_error("corrupted?");
      }
```

[↑ Back to docs](pfor2008_h_docs.md)

### `total`

```
       * We use their formula (3.1.5) to estimate actual number
       * of total exceptions, including compulsory exceptions.
       */
```

[↑ Back to docs](pfor2008_h_docs.md)

### `totalnvalue`

```
    const uint32_t maxsize = (1U << (32 - blocksizeinbits - 1));
    size_t totalnvalue(1);
    // for (size_t i = 0; i < len; i += maxsize)
```

[↑ Back to docs](pfor2008_h_docs.md)

### `typedef`

```
  std::vector<uint32_t> miss;
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper
```

[↑ Back to docs](pfor2008_h_docs.md)


## U

### `uint16_t`

```
      } else if (maxb == 16) {
        in = __decodeArray<uint16_t>(in, finalin - in, out, thisnvalue);
      } else if (maxb == 8) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `uint32_t`

```
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `uint8_t`

```
      } else if (maxb == 8) {
        in = __decodeArray<uint8_t>(in, finalin - in, out, thisnvalue);
      } else {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `uintptr_t`

```
      out = reinterpret_cast<uint32_t *>(
          (reinterpret_cast<uintptr_t>(out16) + 3) & ~3);
    } else if (maxb == 8) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `unpack`

```

  void unpackblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    for (uint32_t j = 0; j != BlockSize; j += PACKSIZE) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `unpackblock`

```

  void unpackblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    for (uint32_t j = 0; j != BlockSize; j += PACKSIZE) {
```

[↑ Back to docs](pfor2008_h_docs.md)

### `use`

```
  PFor2008() : codedcopy(BlockSize), miss(BlockSize) {}
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `using`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `util`

```
#include "bitpacking.h"
#include "util.h"

```

[↑ Back to docs](pfor2008_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `value`

```
  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue) override {
    *out++ = static_cast<uint32_...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `values`

```
    unpackblock(inputbegin, reinterpret_cast<uint32_t *>(outputbegin),
                b); /* bit-unpack the values */
    for (size_t cur = next_exce...
```

[↑ Back to docs](pfor2008_h_docs.md)

### `vector`

```
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
```

[↑ Back to docs](pfor2008_h_docs.md)

### `very`

```
 *
 * It is very similar to PFor except that exceptions can be stored using 8, 16
 * or 32 bits.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `virtual`

```

  virtual std::string name() const override {
    return "PFor2008";
```

[↑ Back to docs](pfor2008_h_docs.md)

### `void`

```

  void packblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    for (uint32_t j = 0; j != BlockSize; j += PACKSIZE) {
```

[↑ Back to docs](pfor2008_h_docs.md)


## W

### `Web`

```
 * search engines.
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `Wide`

```
 * search engines.
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `World`

```
 * search engines.
 *  Proceeedings of 17th Conference on the World Wide Web, Beijing, China, Huai
 * J, Chen R,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `when`

```
       * need to somehow compensate for compulsory exceptions
       * when the chosen number of bits is small.
       *
```

[↑ Back to docs](pfor2008_h_docs.md)

### `while`

```
        // they don't include this part, but it is required:
        while (cur > maxgap + prev) {
          // compulsory exception
```

[↑ Back to docs](pfor2008_h_docs.md)

### `word`

```
      const uint32_t
          *__restrict__ inputbegin, // points to the first packed word
      DATATYPE *__restrict__ outputbegin,
```

[↑ Back to docs](pfor2008_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)


## Y

### `York`

```
 * J, Chen R,
 *  Hon H-W, Liu Y, Ma W-Y, Tomkins A, Zhang X (eds.). ACM Press: New York,
 * April 2008; 387�396.
```

[↑ Back to docs](pfor2008_h_docs.md)

### `you`

```
 *
 * In a multithreaded context, you may need one PFor2008 per thread.
 *
```

[↑ Back to docs](pfor2008_h_docs.md)


## Z

### `Zhang`

```
 *
 *  Zhang J, Long X, Suel T. Performance of compressed inverted list caching in
 * search engines.
```

[↑ Back to docs](pfor2008_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
