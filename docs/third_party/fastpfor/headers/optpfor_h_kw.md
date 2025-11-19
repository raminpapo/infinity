# Keywords Index: optpfor.h

**Source:** `third_party/fastpfor/headers/optpfor.h`
**Total Keywords:** 108

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `and`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `assert`

```

  assert(b <= 32);
  if (b == 32) {
```

[↑ Back to docs](optpfor_h_docs.md)

### `available`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](optpfor_h_docs.md)


## B

### `Based`

```

/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
```

[↑ Back to docs](optpfor_h_docs.md)

### `BlockSizeInUnitsOfPackSize`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](optpfor_h_docs.md)

### `back`

```
  uint32_t b =
      NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs.back();
  assert(b == 32);
```

[↑ Back to docs](optpfor_h_docs.md)

### `bsize`

```
  assert(b == 32);
  uint32_t bsize = tryB(b, in, len);
  const uint32_t mb = maxbits(in, in + len);
```

[↑ Back to docs](optpfor_h_docs.md)


## C

### `class`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class OPTPFor : public NewPFor<BlockSizeInUnitsOfPack...
```

[↑ Back to docs](optpfor_h_docs.md)

### `cnr`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](optpfor_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](optpfor_h_docs.md)

### `com`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](optpfor_h_docs.md)

### `common`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](optpfor_h_docs.md)

### `compression`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)

### `const`

```
  OPTPFor() {}
  uint32_t tryB(uint32_t b, const uint32_t *in, uint32_t len);
  uint32_t findBestB(const uint32_t *in, uint32_t len);
```

[↑ Back to docs](optpfor_h_docs.md)

### `context`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `csize`

```
       i++) {
    const uint32_t csize =
        tryB(NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i],
```

[↑ Back to docs](optpfor_h_docs.md)

### `cur`

```
  uint32_t size = div_roundup(len * b, 32);
  uint32_t curExcept = 0;

```

[↑ Back to docs](optpfor_h_docs.md)


## D

### `Ding`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)

### `define`

```
#ifndef OPTPFOR_H_
#define OPTPFOR_H_

```

[↑ Back to docs](optpfor_h_docs.md)

### `div_roundup`

```
  }
  uint32_t size = div_roundup(len * b, 32);
  uint32_t curExcept = 0;
```

[↑ Back to docs](optpfor_h_docs.md)

### `document`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `don`

```
         28 + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater t...
```

[↑ Back to docs](optpfor_h_docs.md)


## E

### `ExceptionCoder`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class OPTPFor : public NewPFor<BlockSizeInUnitsOfPack...
```

[↑ Back to docs](optpfor_h_docs.md)

### `ecoder`

```
    return "OPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
           + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::ecoder.name...
```

[↑ Back to docs](optpfor_h_docs.md)

### `endif`

```

#endif /* OPTPFOR_H_ */

```

[↑ Back to docs](optpfor_h_docs.md)

### `exceptions`

```
      NewPFor<BlockSizeInUnitsOfPackSize,
              ExceptionCoder>::exceptionsPositions[curExcept] = i;
      NewPFor<BlockSizeInUnitsOfPackSize,
```

[↑ Back to docs](optpfor_h_docs.md)


## F

### `Fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](optpfor_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](optpfor_h_docs.md)

### `Follows`

```
 *
 * Follows:
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](optpfor_h_docs.md)

### `false`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class OPTPFor : public NewPFor<BlockSizeInUnitsOfPack...
```

[↑ Back to docs](optpfor_h_docs.md)

### `for`

```
#include "simple16.h"
#include "newpfor.h"

```

[↑ Back to docs](optpfor_h_docs.md)


## G

### `gap`

```
                                    ExceptionCoder>::exceptionsPositions[i - 1];
      const uint32_t gap = cur - prev;
      NewPFor<BlockSizeInUnits...
```

[↑ Back to docs](optpfor_h_docs.md)

### `greater`

```
         28 + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater t...
```

[↑ Back to docs](optpfor_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](optpfor_h_docs.md)


## I

### `Inverted`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)

### `ifndef`

```

#ifndef OPTPFOR_H_
#define OPTPFOR_H_
```

[↑ Back to docs](optpfor_h_docs.md)

### `include`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](optpfor_h_docs.md)

### `index`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)


## L

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `len`

```
  OPTPFor() {}
  uint32_t tryB(uint32_t b, const uint32_t *in, uint32_t len);
  uint32_t findBestB(const uint32_t *in, uint32_t len);
```

[↑ Back to docs](optpfor_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `linguin`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](optpfor_h_docs.md)


## M

### `maxbits`

```
  uint32_t bsize = tryB(b, in, len);
  const uint32_t mb = maxbits(in, in + len);
  uint32_t i = 0;
```

[↑ Back to docs](optpfor_h_docs.md)

### `may`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `multithreaded`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)


## N

### `NewPFor`

```
          class ExceptionCoder = Simple16<false>>
class OPTPFor : public NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder> {
public:
```

[↑ Back to docs](optpfor_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](optpfor_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](optpfor_h_docs.md)

### `need`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `newpfor`

```
#include "simple16.h"
#include "newpfor.h"

```

[↑ Back to docs](optpfor_h_docs.md)

### `numbers`

```
         28 + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater t...
```

[↑ Back to docs](optpfor_h_docs.md)


## O

### `OPTPFOR_H_`

```

#ifndef OPTPFOR_H_
#define OPTPFOR_H_
```

[↑ Back to docs](optpfor_h_docs.md)

### `OPTPFor`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `OptPFD`

```
/**
 * OptPFD
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `one`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `optimized`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `ordering`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](optpfor_h_docs.md)


## P

### `per`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `prev`

```
                                   ExceptionCoder>::exceptionsPositions[i];
      const uint32_t prev = NewPFor<BlockSizeInUnitsOfPackSize,
          ...
```

[↑ Back to docs](optpfor_h_docs.md)

### `processing`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)

### `public`

```
          class ExceptionCoder = Simple16<false>>
class OPTPFor : public NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder> {
public:
```

[↑ Back to docs](optpfor_h_docs.md)

### `pure`

```
template <uint32_t BlockSizeInUnitsOfPackSize, class ExceptionCoder>
__attribute__((pure)) uint32_t
OPTPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder...
```

[↑ Back to docs](optpfor_h_docs.md)


## Q

### `query`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)


## R

### `Rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](optpfor_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](optpfor_h_docs.md)

### `return`

```
  virtual std::string name() const {
    return "OPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
           + NewPFor<BlockSizeInUnitsOfP...
```

[↑ Back to docs](optpfor_h_docs.md)

### `rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](optpfor_h_docs.md)


## S

### `Silvestri`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](optpfor_h_docs.md)

### `Simple16`

```
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
class OPTPFor : public NewPFor<BlockSizeInUnitsOfPack...
```

[↑ Back to docs](optpfor_h_docs.md)

### `Suel`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)

### `s_at_gmail`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](optpfor_h_docs.md)

### `schemes`

```
         28 + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater t...
```

[↑ Back to docs](optpfor_h_docs.md)

### `silvestri_at_isti`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](optpfor_h_docs.md)

### `simple16`

```
#include "util.h"
#include "simple16.h"
#include "newpfor.h"
```

[↑ Back to docs](optpfor_h_docs.md)

### `size`

```
  }
  uint32_t size = div_roundup(len * b, 32);
  uint32_t curExcept = 0;
```

[↑ Back to docs](optpfor_h_docs.md)

### `size_t`

```
    }
    size_t encodedExceptions_sz;
    NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::ecoder.fakeencodeArray(
```

[↑ Back to docs](optpfor_h_docs.md)

### `some`

```
         28 + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater t...
```

[↑ Back to docs](optpfor_h_docs.md)

### `static_cast`

```
        2 * curExcept, /*&encodedExceptions[0], */ encodedExceptions_sz);
    size += static_cast<uint32_t>(encodedExceptions_sz);
  }
```

[↑ Back to docs](optpfor_h_docs.md)

### `std`

```

  virtual std::string name() const {
    return "OPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
```

[↑ Back to docs](optpfor_h_docs.md)

### `string`

```

  virtual std::string name() const {
    return "OPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
```

[↑ Back to docs](optpfor_h_docs.md)

### `such`

```
         28 + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater t...
```

[↑ Back to docs](optpfor_h_docs.md)


## T

### `Takeshi`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](optpfor_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](optpfor_h_docs.md)

### `template`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](optpfor_h_docs.md)

### `than`

```
         28 + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
    ++i; // some schemes such as Simple16 don't code numbers greater t...
```

[↑ Back to docs](optpfor_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](optpfor_h_docs.md)

### `thread`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)

### `to_string`

```
  virtual std::string name() const {
    return "OPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
           + NewPFor<BlockSizeInUnitsOfP...
```

[↑ Back to docs](optpfor_h_docs.md)


## U

### `uint32_t`

```
 */
template <uint32_t BlockSizeInUnitsOfPackSize,
          class ExceptionCoder = Simple16<false>>
```

[↑ Back to docs](optpfor_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](optpfor_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"
#include "simple16.h"
```

[↑ Back to docs](optpfor_h_docs.md)


## V

### `Venturini`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](optpfor_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `venturini_at_isti`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](optpfor_h_docs.md)

### `virtual`

```

  virtual std::string name() const {
    return "OPTPFor<" + std::to_string(BlockSizeInUnitsOfPackSize) + ","
```

[↑ Back to docs](optpfor_h_docs.md)


## W

### `WWW`

```
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `was`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `which`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](optpfor_h_docs.md)

### `while`

```
  uint32_t i = 0;
  while (mb >
         28 + NewPFor<BlockSizeInUnitsOfPackSize, ExceptionCoder>::possLogs[i])
```

[↑ Back to docs](optpfor_h_docs.md)

### `with`

```
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
 * optimized document ordering, in: WWW '09, 2009, pp. 401-410.
```

[↑ Back to docs](optpfor_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](optpfor_h_docs.md)


## Y

### `Yamamuro`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](optpfor_h_docs.md)

### `Yan`

```
 *
 * H. Yan, S. Ding, T. Suel, Inverted index compression and query processing
 * with
```

[↑ Back to docs](optpfor_h_docs.md)

### `you`

```
 *
 * In a multithreaded context, you may need one OPTPFor per thread.
 *
```

[↑ Back to docs](optpfor_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
