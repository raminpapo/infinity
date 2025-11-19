# Keywords Index: simple8b_rle.h

**Source:** `third_party/fastpfor/headers/simple8b_rle.h`
**Total Keywords:** 253

---


## A

### `Alistair`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Anh`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Apache`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `access`

```
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
*/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `actualvalue`

```
    }
    const size_t actualvalue = MarkLength ? markednvalue : nvalue;
    // this may lead to unaligned access. Performance may be affected.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `affected`

```
    }
    // this may lead to unaligned access. Performance may be affected.
    // not much of an effect in practice on recent Intel processors.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `all`

```
*
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `allocated`

```
*
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `also`

```
*
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compress...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `and`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `apache`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `are`

```
*  a single selector value 15 is used to run-length encode up to 2^28 repeated
*  32-bit integers. The rest of the selector values are shifted down by...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `assert`

```

    assert(in64 + pos <= finalin64);
    in = reinterpret_cast<const uint32_t *>(in64 + pos);
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `auto`

```
        for (; i < intNum; i += 8) {
          auto out = output + outPos + i;
          out[0] = static_cast<uint32_t>(val & bitMask);
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## B

### `Bits`

```
*  Integers coded: 0 | 60 30 20 15 12 10  8  7  6  5  4  3  2  1 | up to 2^28
*  Bits/integer:   0 |  1  2  3  4  5  6  7  8 10 12 15 20 30 60 | 32 bi...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `better`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `big`

```
*all.
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `bit`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `bits`

```
*  Integers coded: 0 | 60 30 20 15 12 10  8  7  6  5  4  3  2  1 | up to 2^28
*  Bits/integer:   0 |  1  2  3  4  5  6  7  8 10 12 15 20 30 60 | 32 bi...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `bool`

```
*/
template <bool MarkLength> class Simple8b_RLE : public IntegerCODEC {

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `branching`

```
*  Decoding is somewhat faster than Simple8b most probably due to less
*branching.
*  Encoding is somewhat slower than Simple8b mostly due to no optim...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `break`

```
            if (inputVal > maxVal) {
              break;
            }
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `buffer`

```
                     ? intNum
                     : remainingCount; // optional buffer end check

```

[↑ Back to docs](simple8b_rle_h_docs.md)


## C

### `Code`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Compress`

```
public:
  static int32_t Compress(const uint32_t *input, int32_t inOffset,
                          uint32_t inCount, uint64_t *output,
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `can`

```
*
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compress...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `cannot`

```
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compressor...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `cheap`

```
*all.
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `check`

```
*all.
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `class`

```
*****************************************/
class Simple8b_Codec {
  static const uint32_t SIMPLE8B_BITSIZE = 60;
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `code`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `codec`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `coded`

```
*  Selector value: 0 |  1  2  3  4  5  6  7  8  9 10 11 12 13 14 | 15 (RLE)
*  Integers coded: 0 | 60 30 20 15 12 10  8  7  6  5  4  3  2  1 | up to 2...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `comment`

```

#define _SIMPLE8B_USE_RLE // optional, comment this line if run-length encoding
                          // is not needed
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `compression`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `compressor`

```
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compressor...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `const`

```

static const uint32_t Simple8b_Codec_bitLength[] = {1,  1,  2,  3,  4,  5,  6,  7,
                                                    8, 10, 12, 15,...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `costing`

```
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, wh...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `count`

```

  // check if next integer repeats, return count if packs better, otherwise 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## D

### `Daniel`

```
*
*  Implemented by Daniel Lemire, http://lemire.me/en/
*  (c) Daniel Lemire, http://lemire.me/en/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Decoding`

```
*
*  Decoding is somewhat faster than Simple8b most probably due to less
*branching.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Decompress`

```

  static uint32_t Decompress(const uint64_t *input, uint32_t,
                             uint32_t *output, uint32_t outOffset,
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `dataset`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `decode`

```
/*****************************************************
***** Simple8b-like encoder/decoder, RLE variant *****
****************************************...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `decoder`

```
/*****************************************************
***** Simple8b-like encoder/decoder, RLE variant *****
****************************************...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `define`

```
#ifndef SIMPLE8B_RLE_H_
#define SIMPLE8B_RLE_H_

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `defined`

```

#if defined(_SIMPLE8B_USE_RLE)
  static const uint32_t RLE_MAX_VALUE_BITS = 32;
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `does`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `down`

```
*  a single selector value 15 is used to run-length encode up to 2^28 repeated
*  32-bit integers. The rest of the selector values are shifted down by...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `due`

```
*
*  Decoding is somewhat faster than Simple8b most probably due to less
*branching.
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## E

### `Encoding`

```
*branching.
*  Encoding is somewhat slower than Simple8b mostly due to no optimization at
*all.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Exper`

```
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
**/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `easy`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `effect`

```
    // this may lead to unaligned access. Performance may be affected.
    // not much of an effect in practice on recent Intel processors.
    uint64...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `else`

```
        inPos += static_cast<uint32_t>(repeatCount);
      } else
#endif
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `encode`

```
/*****************************************************
***** Simple8b-like encoder/decoder, RLE variant *****
****************************************...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `encoded`

```
*
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `encoder`

```
/*****************************************************
***** Simple8b-like encoder/decoder, RLE variant *****
****************************************...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `encoding`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `end`

```
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compressor...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `endif`

```
  }
#endif

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `endin`

```
#ifndef NDEBUG
    const uint32_t *const endin(in + length);
    const uint64_t *finalin64 = reinterpret_cast<const uint64_t *>(endin);
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `entirely`

```
*
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, ...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `extra`

```
*all.
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Follows`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `facilitate`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `factor`

```
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
*  Code is mostly unoptimized to keep it small, portable and faci...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `fail`

```
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
*/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `false`

```
*
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `faster`

```
*
*  Decoding is somewhat faster than Simple8b most probably due to less
*branching.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `finalin64`

```
    const uint32_t *const endin(in + length);
    const uint64_t *finalin64 = reinterpret_cast<const uint64_t *>(endin);
#endif
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `for`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `fprintf`

```
    if (nvalue < actualvalue) {
      fprintf(stderr, "possible overrun\n");
    }
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `frees`

```
*
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compress...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## H

### `have`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `http`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## I

### `Implemented`

```
*
*  Implemented by Daniel Lemire, http://lemire.me/en/
*  (c) Daniel Lemire, http://lemire.me/en/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Index`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Instead`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `IntegerCODEC`

```
*/
template <bool MarkLength> class Simple8b_RLE : public IntegerCODEC {

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Integers`

```
*  Selector value: 0 |  1  2  3  4  5  6  7  8  9 10 11 12 13 14 | 15 (RLE)
*  Integers coded: 0 | 60 30 20 15 12 10  8  7  6  5  4  3  2  1 | up to 2...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Intel`

```
    // this may lead to unaligned access. Performance may be affected.
    // not much of an effect in practice on recent Intel processors.
    uint64...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `ifndef`

```

#ifndef SIMPLE8B_RLE_H_
#define SIMPLE8B_RLE_H_
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `improve`

```
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, wh...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `in64`

```
    // not much of an effect in practice on recent Intel processors.
    const uint64_t *in64 = reinterpret_cast<const uint64_t *>(in);
#ifndef NDEBUG
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `increase`

```
*  some other bit packing schemes that can improve encoding speed, while costing
*  only a minor increase in the packed size (packed bits per integer)...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `input`

```
  // check if next integer repeats, return count if packs better, otherwise 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
    ...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `int32_t`

```

static const uint32_t Simple8b_Codec_bitLength[] = {1,  1,  2,  3,  4,  5,  6,  7,
                                                    8, 10, 12, 15,...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `integer`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `integers`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `ints`

```
*  for selector value 15 can be shifted more towards storage and less towards
*  quantity, e.g. 2^12 48-bit integers, or the other way, e.g. 2^44 16-b...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## J

### `just`

```
        }
        // if no bit packing possible, encode just one value
        if (code == SIMPLE8B_MAXCODE) {
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## K

### `keep`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## L

### `Lemire`

```
*
*  Implemented by Daniel Lemire, http://lemire.me/en/
*  (c) Daniel Lemire, http://lemire.me/en/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `License`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `larger`

```
*
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `lead`

```
    }
    // this may lead to unaligned access. Performance may be affected.
    // not much of an effect in practice on recent Intel processors.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `lemire`

```
*
*  Implemented by Daniel Lemire, http://lemire.me/en/
*  (c) Daniel Lemire, http://lemire.me/en/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `length`

```
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28 r...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `lengths`

```
*  32-bit integers. The rest of the selector values are shifted down by one to
*  their natural position (selector values 1-14 will encode bit lengths...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `less`

```
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less t...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `licenses`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `like`

```
/*****************************************************
***** Simple8b-like encoder/decoder, RLE variant *****
****************************************...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `line`

```

#define _SIMPLE8B_USE_RLE // optional, comment this line if run-length encoding
                          // is not needed
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `lot`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## M

### `MarkLength`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Moffat`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `markednvalue`

```

    uint32_t markednvalue;
    if (MarkLength) {
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `marker`

```
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compressor...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `may`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `metric`

```
*  some other bit packing schemes that can improve encoding speed, while costing
*  only a minor increase in the packed size (packed bits per integer)...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `minor`

```
*  some other bit packing schemes that can improve encoding speed, while costing
*  only a minor increase in the packed size (packed bits per integer)...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `more`

```
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less t...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `most`

```
*
*  Decoding is somewhat faster than Simple8b most probably due to less
*branching.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `mostly`

```
*branching.
*  Encoding is somewhat slower than Simple8b mostly due to no optimization at
*all.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `much`

```
    // this may lead to unaligned access. Performance may be affected.
    // not much of an effect in practice on recent Intel processors.
    uint64...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## N

### `NDEBUG`

```
    const uint64_t *in64 = reinterpret_cast<const uint64_t *>(in);
#ifndef NDEBUG
    const uint32_t *const endin(in + length);
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Ngoc`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `NotEnoughStorage`

```
      if (markednvalue > nvalue)
        throw NotEnoughStorage(markednvalue);
    }
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Note`

```
*
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `natural`

```
*  32-bit integers. The rest of the selector values are shifted down by one to
*  their natural position (selector values 1-14 will encode bit lengths...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `need`

```
*
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `needed`

```
#define _SIMPLE8B_USE_RLE // optional, comment this line if run-length encoding
                          // is not needed

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `next`

```

  // check if next integer repeats, return count if packs better, otherwise 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `non`

```
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
*/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `not`

```
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compressor...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `now`

```
*
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compress...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `number`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `nvalue`

```
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeAr...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## O

### `Otherwise`

```
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeAr...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `one`

```
*  a single selector value 15 is used to run-length encode up to 2^28 repeated
*  32-bit integers. The rest of the selector values are shifted down by...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `only`

```
*  some other bit packing schemes that can improve encoding speed, while costing
*  only a minor increase in the packed size (packed bits per integer)...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `optimization`

```
*branching.
*  Encoding is somewhat slower than Simple8b mostly due to no optimization at
*all.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `optional`

```
*all.
*  The extra check for run-length encoding is optional, cheap and not a big
*factor.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `org`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `other`

```
*  for selector value 15 can be shifted more towards storage and less towards
*  quantity, e.g. 2^12 48-bit integers, or the other way, e.g. 2^44 16-b...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `otherwise`

```

  // check if next integer repeats, return count if packs better, otherwise 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `out`

```
*
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compress...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `out64`

```
    // not much of an effect in practice on recent Intel processors.
    uint64_t *out64 = reinterpret_cast<uint64_t *>(out);
    auto count = Simple8...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `output`

```
*
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compress...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `overrun`

```
    if (nvalue < actualvalue) {
      fprintf(stderr, "possible overrun\n");
    }
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## P

### `Performance`

```
*
*  Performance:
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Pract`

```
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
**/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `packed`

```
*  some other bit packing schemes that can improve encoding speed, while costing
*  only a minor increase in the packed size (packed bits per integer)...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `packing`

```
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, wh...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `packs`

```

  // check if next integer repeats, return count if packs better, otherwise 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `parameter`

```
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeArray.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `per`

```
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
**/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `platforms`

```
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
*/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `portable`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `pos`

```
*  32-bit integers. The rest of the selector values are shifted down by one to
*  their natural position (selector values 1-14 will encode bit lengths...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `position`

```
*  32-bit integers. The rest of the selector values are shifted down by one to
*  their natural position (selector values 1-14 will encode bit lengths...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `possibilities`

```
      {
        // otherwise try all the bit packing possibilities
        uint32_t code = SIMPLE8B_MINCODE;
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `possible`

```
        }
        // if no bit packing possible, encode just one value
        if (code == SIMPLE8B_MAXCODE) {
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `practice`

```
    // this may lead to unaligned access. Performance may be affected.
    // not much of an effect in practice on recent Intel processors.
    uint64...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `probably`

```
*
*  Decoding is somewhat faster than Simple8b most probably due to less
*branching.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `processors`

```
    // this may lead to unaligned access. Performance may be affected.
    // not much of an effect in practice on recent Intel processors.
    uint64...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `produced`

```
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compressor...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `public`

```

public:
  static int32_t Compress(const uint32_t *input, int32_t inOffset,
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## Q

### `quantity`

```
*  for selector value 15 can be shifted more towards storage and less towards
*  quantity, e.g. 2^12 48-bit integers, or the other way, e.g. 2^44 16-b...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## R

### `RLE`

```
/*****************************************************
***** Simple8b-like encoder/decoder, RLE variant *****
****************************************...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `RLE_MAX_COUNT_BITS`

```
  static const uint32_t RLE_MAX_VALUE_BITS = 32;
  static const uint32_t RLE_MAX_COUNT_BITS =
      SIMPLE8B_BITSIZE - RLE_MAX_VALUE_BITS;
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `RLE_MAX_COUNT_MASK`

```
  static const uint64_t RLE_MAX_VALUE_MASK = (1ULL << RLE_MAX_VALUE_BITS) - 1;
  static const uint64_t RLE_MAX_COUNT_MASK = (1ULL << RLE_MAX_COUNT_BIT...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `RLE_MAX_VALUE_BITS`

```
#if defined(_SIMPLE8B_USE_RLE)
  static const uint32_t RLE_MAX_VALUE_BITS = 32;
  static const uint32_t RLE_MAX_COUNT_BITS =
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `RLE_MAX_VALUE_MASK`

```
      SIMPLE8B_BITSIZE - RLE_MAX_VALUE_BITS;
  static const uint64_t RLE_MAX_VALUE_MASK = (1ULL << RLE_MAX_VALUE_BITS) - 1;
  static const uint64_t RL...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `recent`

```
    // this may lead to unaligned access. Performance may be affected.
    // not much of an effect in practice on recent Intel processors.
    uint64...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `reinterpret_cast`

```
    // not much of an effect in practice on recent Intel processors.
    uint64_t *out64 = reinterpret_cast<uint64_t *>(out);
    auto count = Simple8...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `released`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `repeated`

```
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28 r...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `repeats`

```

  // check if next integer repeats, return count if packs better, otherwise 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `rest`

```
*  a single selector value 15 is used to run-length encode up to 2^28 repeated
*  32-bit integers. The rest of the selector values are shifted down by...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `return`

```

  // check if next integer repeats, return count if packs better, otherwise 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `reuse`

```
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `rle`

```
      else if (code == SIMPLE8B_MAXCODE) {
        // decode rle-encoded integers
        uint32_t repeatValue = static_cast<uint32_t>(val & RLE_MAX_V...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `run`

```
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28 r...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## S

### `SIMPLE8B_BITSIZE`

```
class Simple8b_Codec {
  static const uint32_t SIMPLE8B_BITSIZE = 60;
  static const uint32_t SIMPLE8B_MAXCODE = 15;
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `SIMPLE8B_MAXCODE`

```
  static const uint32_t SIMPLE8B_BITSIZE = 60;
  static const uint32_t SIMPLE8B_MAXCODE = 15;
  static const uint32_t SIMPLE8B_MINCODE = 1;
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `SIMPLE8B_MINCODE`

```
  static const uint32_t SIMPLE8B_MAXCODE = 15;
  static const uint32_t SIMPLE8B_MINCODE = 1;

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `SIMPLE8B_RLE_H_`

```

#ifndef SIMPLE8B_RLE_H_
#define SIMPLE8B_RLE_H_
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Selector`

```
*
*  Selector value: 0 |  1  2  3  4  5  6  7  8  9 10 11 12 13 14 | 15 (RLE)
*  Integers coded: 0 | 60 30 20 15 12 10  8  7  6  5  4  3  2  1 | up to...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Simple8b`

```
/*****************************************************
***** Simple8b-like encoder/decoder, RLE variant *****
****************************************...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Simple8b_Codec`

```

static const uint32_t Simple8b_Codec_bitLength[] = {1,  1,  2,  3,  4,  5,  6,  7,
                                                    8, 10, 12, 15,...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Simple8b_Codec_bitLength`

```

static const uint32_t Simple8b_Codec_bitLength[] = {1,  1,  2,  3,  4,  5,  6,  7,
                                                    8, 10, 12, 15,...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Simple8b_RLE`

```
*/
template <bool MarkLength> class Simple8b_RLE : public IntegerCODEC {

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Since`

```
*
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, ...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `Softw`

```
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
**/
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `schemes`

```
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, wh...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `selector`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `shifted`

```
*  a single selector value 15 is used to run-length encode up to 2^28 repeated
*  32-bit integers. The rest of the selector values are shifted down by...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `simple`

```
*
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, ...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `single`

```
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28 r...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `size`

```
*  some other bit packing schemes that can improve encoding speed, while costing
*  only a minor increase in the packed size (packed bits per integer)...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `size_t`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `slower`

```
*branching.
*  Encoding is somewhat slower than Simple8b mostly due to no optimization at
*all.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `small`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `some`

```
*
*  Decoding is somewhat faster than Simple8b most probably due to less
*branching.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `somewhat`

```
*
*  Decoding is somewhat faster than Simple8b most probably due to less
*branching.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `specify`

```
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
* parameter decodeAr...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `speed`

```
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, wh...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `static`

```

static const uint32_t Simple8b_Codec_bitLength[] = {1,  1,  2,  3,  4,  5,  6,  7,
                                                    8, 10, 12, 15,...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `static_cast`

```
                                                         : RLE_MAX_COUNT_MASK;
        outVal = (static_cast<uint64_t>(SIMPLE8B_MAXCODE) << SIMPLE8B_B...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `std`

```
public:
  std::string name() const { return "Simple8b_RLE"; }

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `stderr`

```
    if (nvalue < actualvalue) {
      fprintf(stderr, "possible overrun\n");
    }
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `storage`

```
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less t...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `stream`

```
*  This also frees up selector value 0, so 64-bit output value 0 can now be
*  used as end-of-stream marker as it cannot be produced by the compressor...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `string`

```
public:
  std::string name() const { return "Simple8b_RLE"; }

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `symbols`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## T

### `The`

```
*  a single selector value 15 is used to run-length encode up to 2^28 repeated
*  32-bit integers. The rest of the selector values are shifted down by...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `This`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `template`

```
*/
template <bool MarkLength> class Simple8b_RLE : public IntegerCODEC {

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `test`

```
    uint32_t endPos = pos + count;
    uint32_t test = input[pos++];
    if (test > RLE_MAX_VALUE_MASK)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `than`

```
*
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `that`

```
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, wh...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `the`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `their`

```
*  32-bit integers. The rest of the selector values are shifted down by one to
*  their natural position (selector values 1-14 will encode bit lengths...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `there`

```
*
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, ...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `these`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `this`

```

#define _SIMPLE8B_USE_RLE // optional, comment this line if run-length encoding
                          // is not needed
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `throw`

```
      if (markednvalue > nvalue)
        throw NotEnoughStorage(markednvalue);
    }
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `towards`

```
*  If larger than 32-bit integers need to be RL-encoded, the 60 bits allocated
*  for selector value 15 can be shifted more towards storage and less t...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `true`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `try`

```
  // check if next integer repeats, return count if packs better, otherwise 0
  static uint32_t tryRunLength(const uint32_t *input, uint32_t pos,
    ...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## U

### `uint32_t`

```

static const uint32_t Simple8b_Codec_bitLength[] = {1,  1,  2,  3,  4,  5,  6,  7,
                                                    8, 10, 12, 15,...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `uint64_t`

```
      SIMPLE8B_BITSIZE - RLE_MAX_VALUE_BITS;
  static const uint64_t RLE_MAX_VALUE_MASK = (1ULL << RLE_MAX_VALUE_BITS) - 1;
  static const uint64_t RL...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `unaligned`

```
*
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `undef`

```

#undef _SIMPLE8B_USE_RLE

```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `under`

```
/**
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `unoptimized`

```
*factor.
*  Code is mostly unoptimized to keep it small, portable and facilitate easy
*reuse.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `used`

```
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28 r...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `using`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## V

### `Version`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `val`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `value`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `values`

```
*
*  Instead of using selector values 0 and 1 for encoding 240 and 120 integers,
*  a single selector value 15 is used to run-length encode up to 2^28...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `variant`

```
/*****************************************************
***** Simple8b-like encoder/decoder, RLE variant *****
****************************************...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `void`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## W

### `way`

```
*  for selector value 15 can be shifted more towards storage and less towards
*  quantity, e.g. 2^12 48-bit integers, or the other way, e.g. 2^44 16-b...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `when`

```
*
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `while`

```
*  Since the encoding is entirely unoptimized to keep the code simple, there are
*  some other bit packing schemes that can improve encoding speed, wh...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `will`

```
*  32-bit integers. The rest of the selector values are shifted down by one to
*  their natural position (selector values 1-14 will encode bit lengths...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `words`

```
*
*  Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
*  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `work`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `written`

```
/**
* If MarkLength is true, than the number of symbols is written
* in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `www`

```
*  This code is released under the
*  Apache License Version 2.0 http://www.apache.org/licenses/.
*
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## X

### `x86`

```
* Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
* access are possible. This may fail on non-x86 platforms.
*/
```

[↑ Back to docs](simple8b_rle_h_docs.md)


## Y

### `you`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)

### `your`

```
*  only a minor increase in the packed size (packed bits per integer) metric.
*  If your dataset does not have a lot of 1 bit integers, these may work...
```

[↑ Back to docs](simple8b_rle_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
