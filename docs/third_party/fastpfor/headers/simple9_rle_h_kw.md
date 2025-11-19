# Keywords Index: simple9_rle.h

**Source:** `third_party/fastpfor/headers/simple9_rle.h`
**Total Keywords:** 241

---


## A

### `Apache`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `able`

```
*      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
*  which was available under the Apache License, Version 2.0.
*/
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `actualvalue`

```
    }
    const size_t actualvalue = MarkLength ? markednvalue : nvalue;
    if (nvalue < actualvalue) {
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `all`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `allocated`

```
*
*  If larger than 16-bit integers need to be RL-encoded, the 28 bits allocated
*for
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `and`

```
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `apache`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `are`

```
*
*  Optionally, if run-length encoding and 28x1-bit integer packing are not
*needed,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `auto`

```
        for (; i < intNum; i += 7) {
          auto out = output + outPos + i;
          out[0] = val & bitMask;
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `available`

```
*      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
*  which was available under the Apache License, Version 2.0.
*/
```

[↑ Back to docs](simple9_rle_h_docs.md)


## B

### `Based`

```
*
*  Based on code by
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Bits`

```
*  Integers coded: | 1..2^12 | 28 | 14  9  7  5  4  3  2 | 1       |
*  Bits / integer: | 16 bits |  1 |  2  3  4  5  7  9 14 | 31 bits |
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `being`

```
*
*  Improves upon Simple9 by being able to encode up to 31-bit non-negative
*integers
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `better`

```
*  or run-length encode up to 2^12 repeated 16-bit integers (whichever packs
*better).
*  Selector values 8-15 (i.e. the most significant bit set) enc...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `betweeen`

```
*
*  Selector values 1-7 encode betweeen 2 and 14 packed integers. Selector value
*0 is
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `big`

```
*integer.
*  If input value is bigger than 31 bits, only the first 31 bits will be
*retained.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `bigger`

```
*integer.
*  If input value is bigger than 31 bits, only the first 31 bits will be
*retained.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `bit`

```
*
*  Improves upon Simple9 by being able to encode up to 31-bit non-negative
*integers
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `bits`

```
*integer.
*  If input value is bigger than 31 bits, only the first 31 bits will be
*retained.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `bool`

```
*/
template <bool MarkLength> class Simple9_RLE : public IntegerCODEC {

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `branch`

```
*
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `branching`

```
*
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimi...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `break`

```
            if (inputVal > maxVal) {
              break;
            }
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `buffer`

```
                     ? intNum
                     : remainingCount; // optional buffer end check

```

[↑ Back to docs](simple9_rle_h_docs.md)


## C

### `Code`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Compress`

```
public:
  static int32_t Compress(const uint32_t *input, int32_t inOffset,
                          uint32_t inCount, uint32_t *output,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `can`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `cannot`

```
*  then selector code 0 can be left unused. This way 32-bit output value 0
*cannot be
*  produced by the compressor and so it can be used as end-of-st...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `cheap`

```
*all.
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `check`

```
*all.
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `class`

```
****************************************/
class Simple9_Codec {
  static const uint32_t SIMPLE9_BITSIZE = 28;
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `cnr`

```
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.ven...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `code`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `codec`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `coded`

```
*  Selector value: | 0 (RLE) |  0 |  1  2  3  4  5  6  7 | 8 to 15 |
*  Integers coded: | 1..2^12 | 28 | 14  9  7  5  4  3  2 | 1       |
*  Bits / in...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `com`

```
*  Based on code by
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `comparable`

```
*encode
*  up to 2^12 16-bit repeated integers, while retaining comparable speed to
*Simple9.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `compressor`

```
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `const`

```
*
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `constrained`

```
*
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `count`

```

  // check if next integer repeats, return count if packs better, otherwize 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple9_rle_h_docs.md)


## D

### `Daniel`

```
*
*  Implemented by Daniel Lemire, http://lemire.me/en/
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Decoding`

```
*
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimi...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Decompress`

```

  static uint32_t Decompress(const uint32_t *input, uint32_t inOffset,
                             uint32_t *output, uint32_t outOffset,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `decode`

```
/****************************************************
***** Simple9-like encoder/decoder, RLE variant *****
******************************************...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `decoder`

```
/****************************************************
***** Simple9-like encoder/decoder, RLE variant *****
******************************************...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `define`

```
#ifndef SIMPLE9_RLE_H_
#define SIMPLE9_RLE_H_

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `defined`

```

#if !defined(_SIMPLE9_USE_RLE)
  static const uint32_t SIMPLE9_MINCODE =
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `due`

```
*
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimi...
```

[↑ Back to docs](simple9_rle_h_docs.md)


## E

### `Encoding`

```
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimiza...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `easy`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `either`

```
*0 is
*  used to either encode 28 packed 1-bit integers, optionally mark the
*end-of-stream,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `else`

```
      0; // set to 1 to use zero as end-of-stream marker.
#else
  static const uint32_t SIMPLE9_MINCODE = 1;
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `encode`

```
/****************************************************
***** Simple9-like encoder/decoder, RLE variant *****
******************************************...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `encoded`

```
*
*  If larger than 16-bit integers need to be RL-encoded, the 28 bits allocated
*for
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `encoder`

```
/****************************************************
***** Simple9-like encoder/decoder, RLE variant *****
******************************************...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `encoding`

```
*towards
*  integer quantity, for example encoding up to 2^8 20-bit repeated integers.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `end`

```
*  used to either encode 28 packed 1-bit integers, optionally mark the
*end-of-stream,
*  or run-length encode up to 2^12 repeated 16-bit integers (wh...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `endif`

```
  }
#endif

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `environments`

```
*
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `example`

```
*towards
*  integer quantity, for example encoding up to 2^8 20-bit repeated integers.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `extra`

```
*all.
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
```

[↑ Back to docs](simple9_rle_h_docs.md)


## F

### `Fabrizio`

```
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.ven...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `fabrizio`

```
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.ven...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `facilitate`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `factor`

```
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
*  Code is mostly unoptimized to keep it small, portable and faci...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `faster`

```
*
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimi...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `first`

```
*integer.
*  If input value is bigger than 31 bits, only the first 31 bits will be
*retained.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `for`

```
*  If larger than 16-bit integers need to be RL-encoded, the 28 bits allocated
*for
*  selector value 0 (RLE) can be shifted more towards integer size...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `fprintf`

```
    if (nvalue < actualvalue) {
      fprintf(stderr, "possible overrun\n");
    }
```

[↑ Back to docs](simple9_rle_h_docs.md)


## G

### `GPUs`

```
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit ...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `goal`

```
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
```

[↑ Back to docs](simple9_rle_h_docs.md)


## H

### `have`

```
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `http`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)


## I

### `INT_MAX`

```
        }
        // if no bit packing possible, encode just one value (up to INT_MAX)
        if (code == SIMPLE9_MAXCODE) {
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Implemented`

```
*
*  Implemented by Daniel Lemire, http://lemire.me/en/
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Improves`

```
*
*  Improves upon Simple9 by being able to encode up to 31-bit non-negative
*integers
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `IntegerCODEC`

```
*/
template <bool MarkLength> class Simple9_RLE : public IntegerCODEC {

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Integers`

```
*  Selector value: | 0 (RLE) |  0 |  1  2  3  4  5  6  7 | 8 to 15 |
*  Integers coded: | 1..2^12 | 28 | 14  9  7  5  4  3  2 | 1       |
*  Bits / in...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `ifndef`

```

#ifndef SIMPLE9_RLE_H_
#define SIMPLE9_RLE_H_
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `include`

```
*
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `input`

```
*integer.
*  If input value is bigger than 31 bits, only the first 31 bits will be
*retained.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `instead`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `int32_t`

```
//                                             8,  9,  A,  B,  C,  D,  E,  F
static const uint32_t Simple9_Codec_intNumber[] = { 28, 14, 9, 7, 5, 4, 3...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `integer`

```
*  Improves upon Simple9 by being able to encode up to 31-bit non-negative
*integers
*  (instead of only 28-bit integers with Simple9), optionally can...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `integers`

```
*  Improves upon Simple9 by being able to encode up to 31-bit non-negative
*integers
*  (instead of only 28-bit integers with Simple9), optionally can...
```

[↑ Back to docs](simple9_rle_h_docs.md)


## J

### `just`

```
        }
        // if no bit packing possible, encode just one value (up to INT_MAX)
        if (code == SIMPLE9_MAXCODE) {
```

[↑ Back to docs](simple9_rle_h_docs.md)


## K

### `keep`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple9_rle_h_docs.md)


## L

### `Lemire`

```
*
*  Implemented by Daniel Lemire, http://lemire.me/en/
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `License`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `larger`

```
*
*  If larger than 16-bit integers need to be RL-encoded, the 28 bits allocated
*for
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `left`

```
*needed,
*  then selector code 0 can be left unused. This way 32-bit output value 0
*cannot be
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `lemire`

```
*
*  Implemented by Daniel Lemire, http://lemire.me/en/
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `length`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `less`

```
*for
*  selector value 0 (RLE) can be shifted more towards integer size and less
*towards
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `licenses`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `like`

```
/****************************************************
***** Simple9-like encoder/decoder, RLE variant *****
******************************************...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `line`

```

//#define _SIMPLE9_USE_RLE // uncomment this line if run-length encoding is
//needed
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `linguin`

```
*  Based on code by
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_rle_h_docs.md)


## M

### `MarkLength`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `main`

```
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `mark`

```
*0 is
*  used to either encode 28 packed 1-bit integers, optionally mark the
*end-of-stream,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `markednvalue`

```
                              uint32_t *out, size_t &nvalue) {
    uint32_t markednvalue;
    if (MarkLength) {
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `marker`

```
*cannot be
*  produced by the compressor and so it can be used as end-of-stream marker
*instead.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `may`

```
*
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `more`

```
*for
*  selector value 0 (RLE) can be shifted more towards integer size and less
*towards
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `most`

```
*better).
*  Selector values 8-15 (i.e. the most significant bit set) encode one 31-bit
*integer.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `mostly`

```
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimiza...
```

[↑ Back to docs](simple9_rle_h_docs.md)


## N

### `NotEnoughStorage`

```
      if (markednvalue > nvalue)
        throw NotEnoughStorage(markednvalue);
    }
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `need`

```
*
*  If larger than 16-bit integers need to be RL-encoded, the 28 bits allocated
*for
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `needed`

```
*  Optionally, if run-length encoding and 28x1-bit integer packing are not
*needed,
*  then selector code 0 can be left unused. This way 32-bit output...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `negative`

```
*
*  Improves upon Simple9 by being able to encode up to 31-bit non-negative
*integers
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `next`

```

  // check if next integer repeats, return count if packs better, otherwize 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `non`

```
*
*  Improves upon Simple9 by being able to encode up to 31-bit non-negative
*integers
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `not`

```
*
*  Optionally, if run-length encoding and 28x1-bit integer packing are not
*needed,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `number`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `nvalue`

```
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeAr...
```

[↑ Back to docs](simple9_rle_h_docs.md)


## O

### `Optionally`

```
*
*  Optionally, if run-length encoding and 28x1-bit integer packing are not
*needed,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Otherwise`

```
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeAr...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `one`

```
*better).
*  Selector values 8-15 (i.e. the most significant bit set) encode one 31-bit
*integer.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `only`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `optimizations`

```
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimiza...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `optional`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `optionally`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `org`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `otherwize`

```

  // check if next integer repeats, return count if packs better, otherwize 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `out`

```
*needed,
*  then selector code 0 can be left unused. This way 32-bit output value 0
*cannot be
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `output`

```
*needed,
*  then selector code 0 can be left unused. This way 32-bit output value 0
*cannot be
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `overrun`

```
    if (nvalue < actualvalue) {
      fprintf(stderr, "possible overrun\n");
    }
```

[↑ Back to docs](simple9_rle_h_docs.md)


## P

### `Performance`

```
*
*  Performance:
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Possible`

```
*
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `packed`

```
*
*  Selector values 1-7 encode betweeen 2 and 14 packed integers. Selector value
*0 is
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `packing`

```
*
*  Optionally, if run-length encoding and 28x1-bit integer packing are not
*needed,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `packs`

```
*end-of-stream,
*  or run-length encode up to 2^12 repeated 16-bit integers (whichever packs
*better).
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `parameter`

```
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeArray.
*/
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `portable`

```
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `pos`

```
  // check if next integer repeats, return count if packs better, otherwize 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
    ...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `possibilities`

```
      {
        // try all the bit packing possibilities
        uint32_t code = SIMPLE9_MINCODE;
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `possible`

```
        }
        // if no bit packing possible, encode just one value (up to INT_MAX)
        if (code == SIMPLE9_MAXCODE) {
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `probably`

```
*
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimi...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `produced`

```
*cannot be
*  produced by the compressor and so it can be used as end-of-stream marker
*instead.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `public`

```

public:
  static int32_t Compress(const uint32_t *input, int32_t inOffset,
```

[↑ Back to docs](simple9_rle_h_docs.md)


## Q

### `quantity`

```
*towards
*  integer quantity, for example encoding up to 2^8 20-bit repeated integers.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)


## R

### `RLE`

```
/****************************************************
***** Simple9-like encoder/decoder, RLE variant *****
******************************************...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `RLE_MAX_COUNT_BITS`

```
  static const uint32_t RLE_MAX_VALUE_BITS = 16;
  static const uint32_t RLE_MAX_COUNT_BITS =
      SIMPLE9_BITSIZE - RLE_MAX_VALUE_BITS;
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `RLE_MAX_COUNT_MASK`

```
  static const uint32_t RLE_MAX_VALUE_MASK = (1U << RLE_MAX_VALUE_BITS) - 1;
  static const uint32_t RLE_MAX_COUNT_MASK = (1U << RLE_MAX_COUNT_BITS) -...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `RLE_MAX_VALUE_BITS`

```
  static const uint32_t RLE_SELECTOR_VALUE = 0;
  static const uint32_t RLE_MAX_VALUE_BITS = 16;
  static const uint32_t RLE_MAX_COUNT_BITS =
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `RLE_MAX_VALUE_MASK`

```
      SIMPLE9_BITSIZE - RLE_MAX_VALUE_BITS;
  static const uint32_t RLE_MAX_VALUE_MASK = (1U << RLE_MAX_VALUE_BITS) - 1;
  static const uint32_t RLE_M...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `RLE_SELECTOR_VALUE`

```

  static const uint32_t RLE_SELECTOR_VALUE = 0;
  static const uint32_t RLE_MAX_VALUE_BITS = 16;
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Rossano`

```
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
*  which was available under...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `released`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `repeated`

```
*encode
*  up to 2^12 16-bit repeated integers, while retaining comparable speed to
*Simple9.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `repeats`

```

  // check if next integer repeats, return count if packs better, otherwize 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `retained`

```
*  If input value is bigger than 31 bits, only the first 31 bits will be
*retained.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `retaining`

```
*encode
*  up to 2^12 16-bit repeated integers, while retaining comparable speed to
*Simple9.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `return`

```

  // check if next integer repeats, return count if packs better, otherwize 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `reuse`

```
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `rle`

```
      if (code == RLE_SELECTOR_VALUE) {
        // decode rle-encoded integers
        uint32_t repeatValue = val & RLE_MAX_VALUE_MASK;
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `rossano`

```
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
*  which was available under...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `run`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)


## S

### `SIMPLE9_BITSIZE`

```
class Simple9_Codec {
  static const uint32_t SIMPLE9_BITSIZE = 28;
  static const uint32_t SIMPLE9_MAXCODE = 8;
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `SIMPLE9_MAXCODE`

```
  static const uint32_t SIMPLE9_BITSIZE = 28;
  static const uint32_t SIMPLE9_MAXCODE = 8;

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `SIMPLE9_MINCODE`

```
#if !defined(_SIMPLE9_USE_RLE)
  static const uint32_t SIMPLE9_MINCODE =
      0; // set to 1 to use zero as end-of-stream marker.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `SIMPLE9_RLE_H_`

```

#ifndef SIMPLE9_RLE_H_
#define SIMPLE9_RLE_H_
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Selector`

```
*
*  Selector values 1-7 encode betweeen 2 and 14 packed integers. Selector value
*0 is
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Silvestri`

```
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.ven...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Simple9`

```
/****************************************************
***** Simple9-like encoder/decoder, RLE variant *****
******************************************...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Simple9_Codec`

```
//                                             8,  9,  A,  B,  C,  D,  E,  F
static const uint32_t Simple9_Codec_intNumber[] = { 28, 14, 9, 7, 5, 4, 3...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Simple9_Codec_bitLength`

```

static const uint32_t Simple9_Codec_bitLength[] = { 1,  2,  3,  4,  5,  7,  9, 14,
                                                   31, 31, 31, 31,...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Simple9_Codec_intNumber`

```
//                                             8,  9,  A,  B,  C,  D,  E,  F
static const uint32_t Simple9_Codec_intNumber[] = { 28, 14, 9, 7, 5, 4, 3...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Simple9_RLE`

```
*/
template <bool MarkLength> class Simple9_RLE : public IntegerCODEC {

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `s_at_gmail`

```
*  Based on code by
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `selector`

```
*for
*  selector value 0 (RLE) can be shifted more towards integer size and less
*towards
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `set`

```
*better).
*  Selector values 8-15 (i.e. the most significant bit set) encode one 31-bit
*integer.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `shifted`

```
*for
*  selector value 0 (RLE) can be shifted more towards integer size and less
*towards
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `significant`

```
*better).
*  Selector values 8-15 (i.e. the most significant bit set) encode one 31-bit
*integer.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `silvestri_at_isti`

```
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.ven...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `simple`

```
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `size`

```
*for
*  selector value 0 (RLE) can be shifted more towards integer size and less
*towards
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `size_t`

```

  void encodeArray(const uint32_t *input, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `slower`

```
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimiza...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `small`

```
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `somewhat`

```
*
*  Decoding is somewhat faster than Simple9 most probably due to less branching.
*  Encoding is somewhat slower than Simple9 mostly due to no optimi...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `specify`

```
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeAr...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `speed`

```
*encode
*  up to 2^12 16-bit repeated integers, while retaining comparable speed to
*Simple9.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `static`

```
//                                             8,  9,  A,  B,  C,  D,  E,  F
static const uint32_t Simple9_Codec_intNumber[] = { 28, 14, 9, 7, 5, 4, 3...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `static_cast`

```
    if (MarkLength) {
      *out++ = static_cast<uint32_t>(length);
    }
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `std`

```
public:
  std::string name() const { return "Simple9_RLE"; }

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `stderr`

```
    if (nvalue < actualvalue) {
      fprintf(stderr, "possible overrun\n");
    }
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `stream`

```
*  used to either encode 28 packed 1-bit integers, optionally mark the
*end-of-stream,
*  or run-length encode up to 2^12 repeated 16-bit integers (wh...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `string`

```
public:
  std::string name() const { return "Simple9_RLE"; }

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `symbols`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_rle_h_docs.md)


## T

### `Takeshi`

```
*  Based on code by
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `The`

```
*GPUs.
*  The main goal is to have a small, simple and portable 32-bit integer
*compressor.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `This`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `targets`

```
*
*  Possible targets may include 32-bit or branch-constrained environments like
*GPUs.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `template`

```
*/
template <bool MarkLength> class Simple9_RLE : public IntegerCODEC {

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `test`

```
    uint32_t endPos = pos + count;
    uint32_t test = input[pos++];
    if (test > RLE_MAX_VALUE_MASK)
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `than`

```
*integer.
*  If input value is bigger than 31 bits, only the first 31 bits will be
*retained.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `the`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `then`

```
*needed,
*  then selector code 0 can be left unused. This way 32-bit output value 0
*cannot be
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `this`

```

//#define _SIMPLE9_USE_RLE // uncomment this line if run-length encoding is
//needed
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `throw`

```
      if (markednvalue > nvalue)
        throw NotEnoughStorage(markednvalue);
    }
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `towards`

```
*for
*  selector value 0 (RLE) can be shifted more towards integer size and less
*towards
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `true`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `try`

```
  // check if next integer repeats, return count if packs better, otherwize 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
    ...
```

[↑ Back to docs](simple9_rle_h_docs.md)


## U

### `uint32_t`

```
//                                             8,  9,  A,  B,  C,  D,  E,  F
static const uint32_t Simple9_Codec_intNumber[] = { 28, 14, 9, 7, 5, 4, 3...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `uncomment`

```

//#define _SIMPLE9_USE_RLE // uncomment this line if run-length encoding is
//needed
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `undef`

```

#undef _SIMPLE9_USE_RLE

```

[↑ Back to docs](simple9_rle_h_docs.md)

### `under`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `unoptimized`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `unused`

```
*needed,
*  then selector code 0 can be left unused. This way 32-bit output value 0
*cannot be
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `upon`

```
*
*  Improves upon Simple9 by being able to encode up to 31-bit non-negative
*integers
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `use`

```
*0 is
*  used to either encode 28 packed 1-bit integers, optionally mark the
*end-of-stream,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `used`

```
*0 is
*  used to either encode 28 packed 1-bit integers, optionally mark the
*end-of-stream,
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `using`

```
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeAr...
```

[↑ Back to docs](simple9_rle_h_docs.md)


## V

### `Venturini`

```
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
*  which was available under...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `Version`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `val`

```
*
*  Selector values 1-7 encode betweeen 2 and 14 packed integers. Selector value
*0 is
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `value`

```
*
*  Selector values 1-7 encode betweeen 2 and 14 packed integers. Selector value
*0 is
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `values`

```
*
*  Selector values 1-7 encode betweeen 2 and 14 packed integers. Selector value
*0 is
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `variant`

```
/****************************************************
***** Simple9-like encoder/decoder, RLE variant *****
******************************************...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `venturini_at_isti`

```
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
*      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
*  which was available under...
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `void`

```

  void encodeArray(const uint32_t *input, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simple9_rle_h_docs.md)


## W

### `was`

```
*      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
*  which was available under the Apache License, Version 2.0.
*/
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `way`

```
*needed,
*  then selector code 0 can be left unused. This way 32-bit output value 0
*cannot be
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `which`

```
*      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
*  which was available under the Apache License, Version 2.0.
*/
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `whichever`

```
*end-of-stream,
*  or run-length encode up to 2^12 repeated 16-bit integers (whichever packs
*better).
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `while`

```
*encode
*  up to 2^12 16-bit repeated integers, while retaining comparable speed to
*Simple9.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `will`

```
*integer.
*  If input value is bigger than 31 bits, only the first 31 bits will be
*retained.
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `with`

```
*integers
*  (instead of only 28-bit integers with Simple9), optionally can run-length
*encode
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `written`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `www`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple9_rle_h_docs.md)


## Y

### `Yamamuro`

```
*  Based on code by
*      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
*      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_rle_h_docs.md)

### `you`

```
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeAr...
```

[↑ Back to docs](simple9_rle_h_docs.md)


## Z

### `zero`

```
  static const uint32_t SIMPLE9_MINCODE =
      0; // set to 1 to use zero as end-of-stream marker.
#else
```

[↑ Back to docs](simple9_rle_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
