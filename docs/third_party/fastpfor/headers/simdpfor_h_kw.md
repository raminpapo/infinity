# Keywords Index: simdpfor.h

**Source:** `third_party/fastpfor/headers/simdpfor.h`
**Total Keywords:** 234

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `acceleration`

```
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `actual`

```
      *
      * We use their formula (3.1.5) to estimate actual number
      * of total exceptions, including compulsory exceptions.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `allowed`

```
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `approach`

```
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we use a fast approach to identify the best number of bits
 *     based on...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `are`

```
  };
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `asmbits`

```
    for (uint32_t k = rstart; k < rstart + samplesize; ++k) {
      freqs[asmbits(in[k])]++;
    }
```

[↑ Back to docs](simdpfor_h_docs.md)

### `assert`

```
        l = len - i;
        assert(l <= maxsize);
      }
```

[↑ Back to docs](simdpfor_h_docs.md)

### `assign`

```
    }
    codedcopy.assign(in, in + BlockSize);
    uint32_t firstexcept = miss[0];
```

[↑ Back to docs](simdpfor_h_docs.md)

### `assume`

```
 *
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
```

[↑ Back to docs](simdpfor_h_docs.md)


## B

### `Because`

```
 *
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `BlockSize`

```
  enum {
    BlockSizeInUnitsOfPackSize = 4,
    PACKSIZE = 32,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `BlockSizeInUnitsOfPackSize`

```
  enum {
    BlockSizeInUnitsOfPackSize = 4,
    PACKSIZE = 32,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `base`

```
 *
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `based`

```
 *     we use a fast approach to identify the best number of bits
 *     based on the computation of the integer logarithm.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `befin`

```
#ifndef NDEBUG
      const uint32_t *const befin(in);
#endif
```

[↑ Back to docs](simdpfor_h_docs.md)

### `begin`

```
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
                             uint32_t *__restrict__ outputbegin,
                       ...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `best`

```
/**
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
```

[↑ Back to docs](simdpfor_h_docs.md)

### `bestb`

```
    }
    uint32_t bestb = 32;
    uint32_t numberofexceptions = 0;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `bestcost`

```
    double Erate = 0;
    double bestcost = 32;
    for (uint32_t b = bestb - 1; b < 32; --b) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `bit`

```
#include "codecs.h"
#include "usimdbitpacking.h"
#include "util.h"
```

[↑ Back to docs](simdpfor_h_docs.md)

### `bits`

```
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we use a fast approach to identify the best number of bits
 *     based on...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `bitsforfirstexcept`

```
      in += BlockSize;
      const uint32_t bitsforfirstexcept = blocksizeinbits;
      const uint32_t firstexceptmask = (1U << blocksizeinbits) - 1;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `blocksizeinbits`

```
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
    blocksizeinbits = 7 // constexprbits(BlockSize)
  };
```

[↑ Back to docs](simdpfor_h_docs.md)

### `buffers`

```
  };
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `but`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](simdpfor_h_docs.md)


## C

### `CPU`

```
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `Cache`

```
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `Compression`

```
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `Correspondingly`

```
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `cci`

```
    {
      std::vector<uint32_t>::iterator cci = codedcopy.begin();
      for (uint32_t k = 0; k < BlockSize; ++k, ++cci) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `checkifdivisibleby`

```
                     size_t &nvalue) {
    checkifdivisibleby(len, BlockSize);
    const uint32_t *const initout(out);
```

[↑ Back to docs](simdpfor_h_docs.md)

### `choose`

```
      freqs[k] = 0;
    // we choose the sample to be consecutive
    uint32_t rstart =
```

[↑ Back to docs](simdpfor_h_docs.md)

### `chosen`

```
      * need to somehow compensate for compulsory exceptions
      * when the chosen number of bits is small.
      *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `class`

```
 */
class SIMDPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdpfor_h_docs.md)

### `clear`

```
 *
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"
#include "usimdbitpacking.h"
```

[↑ Back to docs](simdpfor_h_docs.md)

### `codedcopy`

```
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `coding`

```
  SIMDPFor() : codedcopy(BlockSize), miss(BlockSize) {}
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdpfor_h_docs.md)

### `compensate`

```
      * though this is not explicit in the original paper, you
      * need to somehow compensate for compulsory exceptions
      * when the chosen nu...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `compulcur`

```
          // compulsory exception
          uint32_t compulcur = prev + maxgap;
          *(exceptions++) = codedcopy[compulcur];
```

[↑ Back to docs](simdpfor_h_docs.md)

### `compulsory`

```
      * though this is not explicit in the original paper, you
      * need to somehow compensate for compulsory exceptions
      * when the chosen nu...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `computation`

```
 *     we use a fast approach to identify the best number of bits
 *     based on the computation of the integer logarithm.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `compute`

```
 *
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `consecutive`

```
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `consider`

```
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `const`

```
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
    blocksizeinbits = 7 // constexprbits(BlockSize)
  };
```

[↑ Back to docs](simdpfor_h_docs.md)

### `constexprbits`

```
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
    blocksizeinbits = 7 // constexprbits(BlockSize)
  };
```

[↑ Back to docs](simdpfor_h_docs.md)

### `cur`

```
      for (uint32_t i = 1; i < exceptcounter; ++i) {
        uint32_t cur = miss[i];
        // they don't include this part, but it is required:
```

[↑ Back to docs](simdpfor_h_docs.md)


## D

### `DATATYPE`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](simdpfor_h_docs.md)

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdpfor_h_docs.md)

### `data`

```
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `defaultsamplesize`

```
      return 0;
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
```

[↑ Back to docs](simdpfor_h_docs.md)

### `define`

```
#ifndef SIMDPFOR_H_
#define SIMDPFOR_H_

```

[↑ Back to docs](simdpfor_h_docs.md)

### `delta`

```
 *
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `describes`

```
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
    // a sample, but this only makes sense if you
```

[↑ Back to docs](simdpfor_h_docs.md)

### `description`

```
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `differences`

```
 *
 * Small differences:
 *  1. We don't write the exception section is reverse order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `different`

```
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `don`

```
 * Small differences:
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `double`

```
    uint32_t numberofexceptions = 0;
    double Erate = 0;
    double bestcost = 32;
```

[↑ Back to docs](simdpfor_h_docs.md)


## E

### `Erate`

```
    uint32_t numberofexceptions = 0;
    double Erate = 0;
    double bestcost = 32;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `else`

```
      }
    } else {
      for (uint32_t i = 1; i < exceptcounter; ++i) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `end_exception`

```
          &i, // i points to value of the first exception
      const DATATYPE *__restrict__ end_exception,
      size_t next_exception // points to t...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `endexceptpointer`

```
    const uint32_t firstexceptmask = (1U << blocksizeinbits) - 1;
    const DATATYPE *endexceptpointer = except;
    const DATATYPE *const initexcept(...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `endif`

```
    const uint32_t *const finalin(in + len);
#endif
    const uint32_t maxsize = (1U << (32 - blocksizeinbits - 1));
```

[↑ Back to docs](simdpfor_h_docs.md)

### `enum`

```

  enum {
    BlockSizeInUnitsOfPackSize = 4,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `estimate`

```
      *
      * We use their formula (3.1.5) to estimate actual number
      * of total exceptions, including compulsory exceptions.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `except`

```
 * Small differences:
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `exceptcounter`

```
    }
    size_t exceptcounter = 0;
    const uint32_t maxgap = 1U << b;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `exceptindex`

```
      const uint32_t firstexceptmask = (1U << blocksizeinbits) - 1;
      const uint32_t exceptindex = static_cast<uint32_t>(i - &exceptions[0]);
    ...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `exception`

```
 * Small differences:
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `exceptions`

```
    uint32_t bestb = 32;
    uint32_t numberofexceptions = 0;
    double Erate = 0;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `explicit`

```
      /**
      * though this is not explicit in the original paper, you
      * need to somehow compensate for compulsory exceptions
```

[↑ Back to docs](simdpfor_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simdpfor_h_docs.md)

### `fast`

```
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we use a fast approach to identify the best number of bits
 *     based on...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `finalin`

```
#ifndef NDEBUG
    const uint32_t *const finalin(in + len);
#endif
```

[↑ Back to docs](simdpfor_h_docs.md)

### `first`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `firstexcept`

```
    codedcopy.assign(in, in + BlockSize);
    uint32_t firstexcept = miss[0];
    uint32_t prev = 0;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `firstexceptmask`

```
      const uint32_t bitsforfirstexcept = blocksizeinbits;
      const uint32_t firstexceptmask = (1U << blocksizeinbits) - 1;
      const uint32_t ex...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `for`

```
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `formula`

```
      *
      * We use their formula (3.1.5) to estimate actual number
      * of total exceptions, including compulsory exceptions.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `forward`

```
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `frame`

```
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `freqs`

```
    size_t samplesize = size > defaultsamplesize ? defaultsamplesize : size;
    uint32_t freqs[33];
    for (uint32_t k = 0; k <= 32; ++k)
```

[↑ Back to docs](simdpfor_h_docs.md)

### `from`

```
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
```

[↑ Back to docs](simdpfor_h_docs.md)


## H

### `headerin`

```
    for (size_t k = 0; k < nvalue / BlockSize; ++k) {
      const uint32_t *const headerin(in);
      ++in;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `headerout`

```
    for (size_t k = 0; k < len / BlockSize; ++k) {
      uint32_t *const headerout(out);
      ++out;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `how`

```
 *
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `howmanyexcept`

```
    }
    const size_t howmanyexcept = i - &exceptions[0];
    for (uint32_t t = 0; t < howmanyexcept; ++t)
```

[↑ Back to docs](simdpfor_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)


## I

### `Implemented`

```
 *
 *  Implemented by D. Lemire
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `Instead`

```
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `IntegerCODEC`

```
 */
class SIMDPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdpfor_h_docs.md)

### `identify`

```
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we use a fast approach to identify the best number of bits
 *     based on...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `ifndef`

```

#ifndef SIMDPFOR_H_
#define SIMDPFOR_H_
```

[↑ Back to docs](simdpfor_h_docs.md)

### `implements`

```
/**
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
```

[↑ Back to docs](simdpfor_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simdpfor_h_docs.md)

### `including`

```
      * We use their formula (3.1.5) to estimate actual number
      * of total exceptions, including compulsory exceptions.
      */
```

[↑ Back to docs](simdpfor_h_docs.md)

### `initexcept`

```
    const DATATYPE *endexceptpointer = except;
    const DATATYPE *const initexcept(except);
    for (size_t k = 0; k < nvalue / BlockSize; ++k) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `initin`

```
#ifndef NDEBUG
    const uint32_t *const initin = in;
#endif
```

[↑ Back to docs](simdpfor_h_docs.md)

### `initout`

```
    checkifdivisibleby(len, BlockSize);
    const uint32_t *const initout(out);
    std::vector<DATATYPE> exceptions;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `inputbegin`

```
      const uint32_t
          *__restrict__ inputbegin, // points to the first packed word
      DATATYPE *__restrict__ outputbegin,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `integer`

```
 *
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `integers`

```
 *
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `iterator`

```
    {
      std::vector<uint32_t>::iterator cci = codedcopy.begin();
      for (uint32_t k = 0; k < BlockSize; ++k, ++cci) {
```

[↑ Back to docs](simdpfor_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdpfor_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdpfor_h_docs.md)

### `len`

```

  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue) override {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `like`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](simdpfor_h_docs.md)

### `location`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `logarithm`

```
 *     we use a fast approach to identify the best number of bits
 *     based on the computation of the integer logarithm.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `looks`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](simdpfor_h_docs.md)


## M

### `makes`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `maxgap`

```
    size_t exceptcounter = 0;
    const uint32_t maxgap = 1U << b;
    {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `maxsize`

```
#endif
    const uint32_t maxsize = (1U << (32 - blocksizeinbits - 1));
    size_t totalnvalue(1);
```

[↑ Back to docs](simdpfor_h_docs.md)

### `miss`

```
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
  typedef uint32_t
```

[↑ Back to docs](simdpfor_h_docs.md)

### `more`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](simdpfor_h_docs.md)


## N

### `NDEBUG`

```
    *out++ = static_cast<uint32_t>(len);
#ifndef NDEBUG
    const uint32_t *const finalin(in + len);
```

[↑ Back to docs](simdpfor_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simdpfor_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simdpfor_h_docs.md)

### `need`

```
      * though this is not explicit in the original paper, you
      * need to somehow compensate for compulsory exceptions
      * when the chosen nu...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `next_exception`

```
      const DATATYPE *__restrict__ end_exception,
      size_t next_exception // points to the position of the first exception
      ) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `none`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `not`

```
 *
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `number`

```
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we use a fast approach to identify the best number of bits
 *     based on...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `numberofexceptions`

```
    uint32_t bestb = 32;
    uint32_t numberofexceptions = 0;
    double Erate = 0;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue) override {
    *out++ = static_cast<uint32_...
```

[↑ Back to docs](simdpfor_h_docs.md)


## O

### `Obviously`

```
 *
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `only`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `order`

```
 * Small differences:
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `original`

```
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `our`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](simdpfor_h_docs.md)

### `out`

```
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
                             uint32_t *__restrict__ outputbegin,
                       ...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `outputbegin`

```
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
                             uint32_t *__restrict__ outputbegin,
                       ...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `override`

```
  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue) override {
    *out++ = static_cast<uint32_...
```

[↑ Back to docs](simdpfor_h_docs.md)


## P

### `PACKSIZE`

```
    BlockSizeInUnitsOfPackSize = 4,
    PACKSIZE = 32,
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `PFor`

```

namespace FastPForLib {

```

[↑ Back to docs](simdpfor_h_docs.md)

### `packblock`

```
    if (exceptcounter == 0) {
      packblock(in, outputbegin, b);
      return BlockSize;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `packed`

```
      const uint32_t
          *__restrict__ inputbegin, // points to the first packed word
      DATATYPE *__restrict__ outputbegin,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `paper`

```
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `part`

```
        uint32_t cur = miss[i];
        // they don't include this part, but it is required:
        while (cur > maxgap + prev) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `pfor`

```
 *
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `points`

```
      const uint32_t
          *__restrict__ inputbegin, // points to the first packed word
      DATATYPE *__restrict__ outputbegin,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `position`

```
      const DATATYPE *__restrict__ end_exception,
      size_t next_exception // points to the position of the first exception
      ) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `possible`

```
/**
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
```

[↑ Back to docs](simdpfor_h_docs.md)

### `prev`

```
    uint32_t firstexcept = miss[0];
    uint32_t prev = 0;
    *(exceptions++) = codedcopy[firstexcept];
```

[↑ Back to docs](simdpfor_h_docs.md)

### `public`

```
 */
class SIMDPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdpfor_h_docs.md)


## R

### `RAM`

```
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `rand`

```
        size > samplesize
            ? (rand() % (static_cast<uint32_t>(size - samplesize)))
            : 0U;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `reference`

```
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
    size_t samplesize = size > defaultsamplesize ? defaultsa...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `reinterpret_cast`

```
  void packblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    usimdpack(source, reinterpret_cast<__m128i *>(out), bit);
  }
```

[↑ Back to docs](simdpfor_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `required`

```
        uint32_t cur = miss[i];
        // they don't include this part, but it is required:
        while (cur > maxgap + prev) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `resize`

```
    std::vector<DATATYPE> exceptions;
    exceptions.resize(len);
    DATATYPE *__restrict__ i = &exceptions[0];
```

[↑ Back to docs](simdpfor_h_docs.md)

### `return`

```
    if (size == 0)
      return 0;
    const size_t defaultsamplesize = 64 * 1024;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `returns`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `reusable`

```
  };
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `reverse`

```
 * Small differences:
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `rstart`

```
    // we choose the sample to be consecutive
    uint32_t rstart =
        size > samplesize
```

[↑ Back to docs](simdpfor_h_docs.md)


## S

### `SIMD`

```

#ifndef SIMDPFOR_H_
#define SIMDPFOR_H_
```

[↑ Back to docs](simdpfor_h_docs.md)

### `SIMDPFOR_H_`

```

#ifndef SIMDPFOR_H_
#define SIMDPFOR_H_
```

[↑ Back to docs](simdpfor_h_docs.md)

### `SIMDPFor`

```
 */
class SIMDPFor : public IntegerCODEC {
public:
```

[↑ Back to docs](simdpfor_h_docs.md)

### `Scalar`

```
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `Small`

```
 *
 * Small differences:
 *  1. We don't write the exception section is reverse order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `Super`

```
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `sample`

```
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `samples`

```
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `samplesize`

```
      return 0;
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
```

[↑ Back to docs](simdpfor_h_docs.md)

### `scheme`

```
/**
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
```

[↑ Back to docs](simdpfor_h_docs.md)

### `section`

```
 * Small differences:
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `sense`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `size`

```
    BlockSize = BlockSizeInUnitsOfPackSize * PACKSIZE,
    blocksizeinbits = 7 // constexprbits(BlockSize)
  };
```

[↑ Back to docs](simdpfor_h_docs.md)

### `size_t`

```
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE *in, size_t size) {
    if (size == 0)
```

[↑ Back to docs](simdpfor_h_docs.md)

### `small`

```
      * need to somehow compensate for compulsory exceptions
      * when the chosen number of bits is small.
      *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `somehow`

```
      * though this is not explicit in the original paper, you
      * need to somehow compensate for compulsory exceptions
      * when the chosen nu...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `sort`

```
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
 *     we...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `sorting`

```
    const size_t defaultsamplesize = 64 * 1024;
    // the original paper describes sorting
    // a sample, but this only makes sense if you
```

[↑ Back to docs](simdpfor_h_docs.md)

### `source`

```

  void packblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    usimdpack(source, reinterpret_cast<__m128i *>(out), bit);
```

[↑ Back to docs](simdpfor_h_docs.md)

### `specific`

```
 *
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `static`

```
  // for delta coding, we don't use a base.
  static uint32_t determineBestBase(const DATATYPE *in, size_t size) {
    if (size == 0)
```

[↑ Back to docs](simdpfor_h_docs.md)

### `static_cast`

```
        size > samplesize
            ? (rand() % (static_cast<uint32_t>(size - samplesize)))
            : 0U;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `std`

```
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `string`

```

  virtual std::string name() const override {
    return "SIMDPFor";
```

[↑ Back to docs](simdpfor_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `Though`

```
 *
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `taken`

```
 *
 *  4. Though it is not clear how the sample is taken in the original
 *     paper, we consider a consecutive sample of up to 64K samples.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `that`

```
 *
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `their`

```
      *
      * We use their formula (3.1.5) to estimate actual number
      * of total exceptions, including compulsory exceptions.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `there`

```

  // returns location of first exception or BlockSize if there is none
  uint32_t compressblockPFOR(const DATATYPE *__restrict__ in,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `these`

```
  };
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `they`

```
        uint32_t cur = miss[i];
        // they don't include this part, but it is required:
        while (cur > maxgap + prev) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `this`

```
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper

```

[↑ Back to docs](simdpfor_h_docs.md)

### `thiscost`

```
      }
      const double thiscost = b + Erate * 32;
      if (thiscost <= bestcost) {
```

[↑ Back to docs](simdpfor_h_docs.md)

### `thisnvalue`

```
      }
      size_t thisnvalue = nvalue - totalnvalue;
      assert(in + i + l <= finalin);
```

[↑ Back to docs](simdpfor_h_docs.md)

### `though`

```
      /**
      * though this is not explicit in the original paper, you
      * need to somehow compensate for compulsory exceptions
```

[↑ Back to docs](simdpfor_h_docs.md)

### `total`

```
      * We use their formula (3.1.5) to estimate actual number
      * of total exceptions, including compulsory exceptions.
      */
```

[↑ Back to docs](simdpfor_h_docs.md)

### `totalnvalue`

```
    const uint32_t maxsize = (1U << (32 - blocksizeinbits - 1));
    size_t totalnvalue(1);
    // for (size_t i = 0; i < len; i += maxsize)
```

[↑ Back to docs](simdpfor_h_docs.md)

### `typedef`

```
  std::vector<uint32_t> miss;
  typedef uint32_t
      DATATYPE; // this is so that our code looks more like the original paper
```

[↑ Back to docs](simdpfor_h_docs.md)

### `types`

```
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)


## U

### `uint32_t`

```
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `unpack`

```

  void unpackblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    usimdunpack(reinterpret_cast<const __m128i *>(source), out, bit);
```

[↑ Back to docs](simdpfor_h_docs.md)

### `unpackblock`

```

  void unpackblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    usimdunpack(reinterpret_cast<const __m128i *>(source), out, bit);
```

[↑ Back to docs](simdpfor_h_docs.md)

### `use`

```
 *
 *  3. Because we assume pfor delta, we don't compute the base (that is
 *     the frame). Correspondingly, we don't sort a sample. Instead,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `usimdbitpacking`

```
#include "codecs.h"
#include "usimdbitpacking.h"
#include "util.h"
```

[↑ Back to docs](simdpfor_h_docs.md)

### `usimdpack`

```
  void packblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    usimdpack(source, reinterpret_cast<__m128i *>(out), bit);
  }
```

[↑ Back to docs](simdpfor_h_docs.md)

### `usimdunpack`

```
  void unpackblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    usimdunpack(reinterpret_cast<const __m128i *>(source), out, bit);
...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `using`

```
public:
  using IntegerCODEC::encodeArray;
  using IntegerCODEC::decodeArray;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `util`

```
#include "usimdbitpacking.h"
#include "util.h"

```

[↑ Back to docs](simdpfor_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `value`

```
  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue) override {
    *out++ = static_cast<uint32_...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `values`

```
    unpackblock(inputbegin, reinterpret_cast<uint32_t *>(outputbegin),
                b); /* bit-unpack the values */
    for (size_t cur = next_exce...
```

[↑ Back to docs](simdpfor_h_docs.md)

### `vector`

```
  // these are reusable buffers
  std::vector<uint32_t> codedcopy;
  std::vector<uint32_t> miss;
```

[↑ Back to docs](simdpfor_h_docs.md)

### `virtual`

```

  virtual std::string name() const override {
    return "SIMDPFor";
```

[↑ Back to docs](simdpfor_h_docs.md)

### `void`

```

  void packblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    usimdpack(source, reinterpret_cast<__m128i *>(out), bit);
```

[↑ Back to docs](simdpfor_h_docs.md)


## W

### `when`

```
      * need to somehow compensate for compulsory exceptions
      * when the chosen number of bits is small.
      *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `whereas`

```
 *
 *  2.  Obviously, the code is specific to 32-bit integers whereas
 *      the original description allowed for different data types.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `while`

```
        // they don't include this part, but it is required:
        while (cur > maxgap + prev) {
          // compulsory exception
```

[↑ Back to docs](simdpfor_h_docs.md)

### `with`

```
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `word`

```
      const uint32_t
          *__restrict__ inputbegin, // points to the first packed word
      DATATYPE *__restrict__ outputbegin,
```

[↑ Back to docs](simdpfor_h_docs.md)

### `write`

```
 * Small differences:
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
```

[↑ Back to docs](simdpfor_h_docs.md)

### `written`

```
 *  1. We don't write the exception section is reverse order.
 *     It is written in forward order.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdpfor_h_docs.md)


## Y

### `you`

```
    // the original paper describes sorting
    // a sample, but this only makes sense if you
    // are coding a frame of reference.
```

[↑ Back to docs](simdpfor_h_docs.md)


## Z

### `Zukowski`

```
 * This implements as best as possible the PFor scheme
 * from  Zukowski et al., Super-Scalar RAM-CPU Cache Compression
 * with SIMD acceleration.
```

[↑ Back to docs](simdpfor_h_docs.md)


## _

### `__m128i`

```
  void packblock(const uint32_t *source, uint32_t *out, const uint32_t bit) {
    usimdpack(source, reinterpret_cast<__m128i *>(out), bit);
  }
```

[↑ Back to docs](simdpfor_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
