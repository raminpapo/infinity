# Keywords Index: simple8b.h

**Source:** `third_party/fastpfor/headers/simple8b.h`
**Total Keywords:** 185

---


## A

### `ASSERT`

```
    if (becareful)
      ASSERT(initin + length - ValuesRemaining + NumberOfValuesCoded == in,
          std::to_string(which(out64)));
```

[↑ Back to docs](simple8b_h_docs.md)

### `Alistair`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `Anh`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `Array`

```
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decodeArray.
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `able`

```
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
   */
```

[↑ Back to docs](simple8b_h_docs.md)

### `access`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `accomodate`

```
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
   */
```

[↑ Back to docs](simple8b_h_docs.md)

### `accumulate`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);
  for (uint32_t k = 0; k < stats.size(); ++k) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `actuallog1`

```
    if (log1 < 32) {
      const uint32_t actuallog1 =
          log1 < 32 ? log1 : 31; // bogus to silence compiler warnings
```

[↑ Back to docs](simple8b_h_docs.md)

### `actualvalue`

```
  }
  const size_t actualvalue = MarkLength ? markednvalue : nvalue;
  // this may lead to unaligned access. Performance may be affected.
```

[↑ Back to docs](simple8b_h_docs.md)

### `affected`

```
  }
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
```

[↑ Back to docs](simple8b_h_docs.md)

### `allow`

```
  /*
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
```

[↑ Back to docs](simple8b_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `are`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `assert`

```
        if (becareful)
          assert(which(out64) == 0);

```

[↑ Back to docs](simple8b_h_docs.md)


## B

### `becareful`

```
  // precompute
  const bool becareful(false);
  while (ValuesRemaining >= 240) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `begin`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);
  for (uint32_t k = 0; k < stats.size(); ++k) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `bit`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `bit_writer`

```
  }
  static void bit_writer(uint64_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `bits`

```
  static void bit_writer(uint64_t *out, const uint32_t value,
                         const uint32_t bits) {
    *out = (*out << bits) | value;
```

[↑ Back to docs](simple8b_h_docs.md)

### `bogus`

```
      const uint32_t actuallog1 =
          log1 < 32 ? log1 : 31; // bogus to silence compiler warnings
      const uint32_t mask = ((static_cast<uin...
```

[↑ Back to docs](simple8b_h_docs.md)

### `bool`

```
 */
template <bool MarkLength> class Simple8b : public IntegerCODEC {
public:
```

[↑ Back to docs](simple8b_h_docs.md)

### `break`

```
      unpack<240, 0>(out, in64);
      break;
    case 1:
```

[↑ Back to docs](simple8b_h_docs.md)

### `buffer`

```
  /*
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
```

[↑ Back to docs](simple8b_h_docs.md)

### `but`

```

  // like encode Array, but does not write the data
  void fakeencodeArray(const uint32_t *in, const size_t length, size_t &nvalue);
```

[↑ Back to docs](simple8b_h_docs.md)


## C

### `carefulunpack`

```
  template <uint32_t log1>
  static void carefulunpack(uint32_t num1, uint32_t *&out,
                            const uint64_t *&in) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `case`

```
    switch (which(in64)) {
    case 0:
      unpack<240, 0>(out, in64);
```

[↑ Back to docs](simple8b_h_docs.md)

### `check`

```
  assert(in <= endin);
  // check that we don't overrun the buffer too much?
  ASSERT(out < end + 240, std::to_string(out - end));
```

[↑ Back to docs](simple8b_h_docs.md)

### `class`

```
 */
template <bool MarkLength> class Simple8b : public IntegerCODEC {
public:
```

[↑ Back to docs](simple8b_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](simple8b_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple8b_h_docs.md)

### `compiler`

```
      const uint32_t actuallog1 =
          log1 < 32 ? log1 : 31; // bogus to silence compiler warnings
      const uint32_t mask = ((static_cast<uin...
```

[↑ Back to docs](simple8b_h_docs.md)

### `compression`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `const`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    if (log1 >= 32)
```

[↑ Back to docs](simple8b_h_docs.md)

### `could`

```
    default:
      throw std::logic_error("hmmm how could that happen?");
    }
```

[↑ Back to docs](simple8b_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `data`

```

  // like encode Array, but does not write the data
  void fakeencodeArray(const uint32_t *in, const size_t length, size_t &nvalue);
```

[↑ Back to docs](simple8b_h_docs.md)

### `default`

```
      break;
    default:
      throw std::logic_error("hmmm how could that happen?");
```

[↑ Back to docs](simple8b_h_docs.md)

### `define`

```
#ifndef SIMPLE8B_H_
#define SIMPLE8B_H_

```

[↑ Back to docs](simple8b_h_docs.md)

### `does`

```

  // like encode Array, but does not write the data
  void fakeencodeArray(const uint32_t *in, const size_t length, size_t &nvalue);
```

[↑ Back to docs](simple8b_h_docs.md)

### `don`

```
  assert(in <= endin);
  // check that we don't overrun the buffer too much?
  ASSERT(out < end + 240, std::to_string(out - end));
```

[↑ Back to docs](simple8b_h_docs.md)


## E

### `Exper`

```
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `effect`

```
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
  uint64_t *ou...
```

[↑ Back to docs](simple8b_h_docs.md)

### `elements`

```
  /*
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
```

[↑ Back to docs](simple8b_h_docs.md)

### `else`

```
      }
    } else {
      for (uint32_t k = 0; k < num1; ++k) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `encode`

```
  }
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue);
```

[↑ Back to docs](simple8b_h_docs.md)

### `end`

```
  const uint32_t *const initin(in);
#endif
  uint32_t NumberOfValuesCoded = 0;
```

[↑ Back to docs](simple8b_h_docs.md)

### `endif`

```
  const uint32_t *const initin(in);
#endif
  uint32_t NumberOfValuesCoded = 0;
```

[↑ Back to docs](simple8b_h_docs.md)

### `endin`

```
  // const uint32_t * const initin(in);
  const uint32_t *const endin(in + len);
#endif
```

[↑ Back to docs](simple8b_h_docs.md)

### `enum`

```

  enum { SIMPLE8B_LOGDESC = 4, SIMPLE8B_LEN = (1U << SIMPLE8B_LOGDESC) };

```

[↑ Back to docs](simple8b_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simple8b_h_docs.md)

### `Follows`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `fail`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `false`

```
 *
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_h_docs.md)

### `finalin64`

```
#ifndef NDEBUG
  const uint64_t *finalin64 = reinterpret_cast<const uint64_t *>(endin);
#endif
```

[↑ Back to docs](simple8b_h_docs.md)

### `for`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `fprintf`

```
  if (nvalue < actualvalue)
    fprintf(stderr, "possible overrun\n");
  nvalue = actualvalue;
```

[↑ Back to docs](simple8b_h_docs.md)

### `full`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    if (log1 >= 32)
```

[↑ Back to docs](simple8b_h_docs.md)


## H

### `happen`

```
    } else {
      throw std::logic_error("shouldn't happen");
    }
```

[↑ Back to docs](simple8b_h_docs.md)

### `hmmm`

```
    default:
      throw std::logic_error("hmmm how could that happen?");
    }
```

[↑ Back to docs](simple8b_h_docs.md)

### `how`

```
    default:
      throw std::logic_error("hmmm how could that happen?");
    }
```

[↑ Back to docs](simple8b_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simple8b_h_docs.md)


## I

### `Implemented`

```
 *
 *  Implemented by D. Lemire
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `Index`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `IntegerCODEC`

```
 */
template <bool MarkLength> class Simple8b : public IntegerCODEC {
public:
```

[↑ Back to docs](simple8b_h_docs.md)

### `Intel`

```
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
  uint64_t *ou...
```

[↑ Back to docs](simple8b_h_docs.md)

### `ifdef`

```
#endif
#ifdef STATS
  std::vector<uint32_t> stats(16, 0);
```

[↑ Back to docs](simple8b_h_docs.md)

### `ifndef`

```

#ifndef SIMPLE8B_H_
#define SIMPLE8B_H_
```

[↑ Back to docs](simple8b_h_docs.md)

### `in`

```
#ifndef SIMPLE8B_H_
#define SIMPLE8B_H_

```

[↑ Back to docs](simple8b_h_docs.md)

### `in64`

```
  // not much of an effect in practice on recent Intel processors.
  const uint64_t *in64 = reinterpret_cast<const uint64_t *>(in);
#ifndef NDEBUG
```

[↑ Back to docs](simple8b_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple8b_h_docs.md)

### `initin`

```
#ifndef NDEBUG
  const uint32_t *const initin(in);
#endif
```

[↑ Back to docs](simple8b_h_docs.md)

### `initout`

```
  uint32_t NumberOfValuesCoded = 0;
  const uint32_t *const initout(out);
  if (MarkLength) {
```

[↑ Back to docs](simple8b_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `lead`

```
  }
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
```

[↑ Back to docs](simple8b_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `len`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    if (log1 >= 32)
```

[↑ Back to docs](simple8b_h_docs.md)

### `length`

```
  }
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue);
```

[↑ Back to docs](simple8b_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `like`

```

  // like encode Array, but does not write the data
  void fakeencodeArray(const uint32_t *in, const size_t length, size_t &nvalue);
```

[↑ Back to docs](simple8b_h_docs.md)

### `log1`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `logic_error`

```
    } else {
      throw std::logic_error("shouldn't happen");
    }
```

[↑ Back to docs](simple8b_h_docs.md)


## M

### `MarkLength`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_h_docs.md)

### `Moffat`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `markednvalue`

```
#endif
  uint32_t markednvalue;
  if (MarkLength) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `mask`

```
          log1 < 32 ? log1 : 31; // bogus to silence compiler warnings
      const uint32_t mask = ((static_cast<uint32_t>(1) << actuallog1) - 1);
   ...
```

[↑ Back to docs](simple8b_h_docs.md)

### `may`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `min`

```
      return true;
    const uint32_t minv =
        (static_cast<uint32_t>(len) < num1) ? static_cast<uint32_t>(len) : num1;
```

[↑ Back to docs](simple8b_h_docs.md)

### `minv`

```
      return true;
    const uint32_t minv =
        (static_cast<uint32_t>(len) < num1) ? static_cast<uint32_t>(len) : num1;
```

[↑ Back to docs](simple8b_h_docs.md)

### `much`

```
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
  uint64_t *ou...
```

[↑ Back to docs](simple8b_h_docs.md)


## N

### `NDEBUG`

```
                                       uint32_t *out, size_t &nvalue) {
#ifndef NDEBUG
  const uint32_t *const initin(in);
```

[↑ Back to docs](simple8b_h_docs.md)

### `Ngoc`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `NotEnoughStorage`

```
    if (markednvalue > nvalue)
      throw NotEnoughStorage(markednvalue);
  }
```

[↑ Back to docs](simple8b_h_docs.md)

### `Note`

```
 *
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_h_docs.md)

### `NumberOfValuesCoded`

```
#endif
  uint32_t NumberOfValuesCoded = 0;
  const uint32_t *const initout(out);
```

[↑ Back to docs](simple8b_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simple8b_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simple8b_h_docs.md)

### `need`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple8b_h_docs.md)

### `non`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `not`

```

  // like encode Array, but does not write the data
  void fakeencodeArray(const uint32_t *in, const size_t length, size_t &nvalue);
```

[↑ Back to docs](simple8b_h_docs.md)

### `num1`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `number`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_h_docs.md)

### `nvalue`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple8b_h_docs.md)


## O

### `Otherwise`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple8b_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `out`

```
  }
  static void bit_writer(uint64_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `out64`

```
  // not much of an effect in practice on recent Intel processors.
  uint64_t *out64 = reinterpret_cast<uint64_t *>(out);
  size_t ValuesRemaining(len...
```

[↑ Back to docs](simple8b_h_docs.md)

### `overrun`

```
  /*
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
```

[↑ Back to docs](simple8b_h_docs.md)


## P

### `Performance`

```
  }
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
```

[↑ Back to docs](simple8b_h_docs.md)

### `Pract`

```
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `parameter`

```
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decodeArray.
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `platforms`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `plus`

```
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
   */
```

[↑ Back to docs](simple8b_h_docs.md)

### `possible`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)

### `practice`

```
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
  uint64_t *ou...
```

[↑ Back to docs](simple8b_h_docs.md)

### `precompute`

```
  size_t ValuesRemaining(length);
  // precompute
  const bool becareful(false);
```

[↑ Back to docs](simple8b_h_docs.md)

### `printf`

```
  if (nvalue < actualvalue)
    fprintf(stderr, "possible overrun\n");
  nvalue = actualvalue;
```

[↑ Back to docs](simple8b_h_docs.md)

### `processors`

```
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
  uint64_t *ou...
```

[↑ Back to docs](simple8b_h_docs.md)

### `public`

```
 */
template <bool MarkLength> class Simple8b : public IntegerCODEC {
public:
```

[↑ Back to docs](simple8b_h_docs.md)


## R

### `recent`

```
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
  uint64_t *ou...
```

[↑ Back to docs](simple8b_h_docs.md)

### `reinterpret_cast`

```
  // not much of an effect in practice on recent Intel processors.
  uint64_t *out64 = reinterpret_cast<uint64_t *>(out);
  size_t ValuesRemaining(len...
```

[↑ Back to docs](simple8b_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_h_docs.md)

### `return`

```
    if (log1 >= 32)
      return true;
    const uint32_t minv =
```

[↑ Back to docs](simple8b_h_docs.md)


## S

### `SIMPLE8B_H_`

```

#ifndef SIMPLE8B_H_
#define SIMPLE8B_H_
```

[↑ Back to docs](simple8b_h_docs.md)

### `SIMPLE8B_LEN`

```

  enum { SIMPLE8B_LOGDESC = 4, SIMPLE8B_LEN = (1U << SIMPLE8B_LOGDESC) };

```

[↑ Back to docs](simple8b_h_docs.md)

### `SIMPLE8B_LOGDESC`

```

  enum { SIMPLE8B_LOGDESC = 4, SIMPLE8B_LEN = (1U << SIMPLE8B_LOGDESC) };

```

[↑ Back to docs](simple8b_h_docs.md)

### `STATS`

```
#endif
#ifdef STATS
  std::vector<uint32_t> stats(16, 0);
```

[↑ Back to docs](simple8b_h_docs.md)

### `Simple8b`

```
 */
template <bool MarkLength> class Simple8b : public IntegerCODEC {
public:
```

[↑ Back to docs](simple8b_h_docs.md)

### `Softw`

```
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `should`

```
  /*
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
```

[↑ Back to docs](simple8b_h_docs.md)

### `shouldn`

```
    } else {
      throw std::logic_error("shouldn't happen");
    }
```

[↑ Back to docs](simple8b_h_docs.md)

### `silence`

```
      const uint32_t actuallog1 =
          log1 < 32 ? log1 : 31; // bogus to silence compiler warnings
      const uint32_t mask = ((static_cast<uin...
```

[↑ Back to docs](simple8b_h_docs.md)

### `simple8b`

```
  for (uint32_t k = 0; k < stats.size(); ++k) {
    printf("simple8b stats[%u]=%f\n", k, stats[k] * 1.0 / sum);
  }
```

[↑ Back to docs](simple8b_h_docs.md)

### `size`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    if (log1 >= 32)
```

[↑ Back to docs](simple8b_h_docs.md)

### `size_t`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    if (log1 >= 32)
```

[↑ Back to docs](simple8b_h_docs.md)

### `some`

```
 *
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_h_docs.md)

### `specify`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple8b_h_docs.md)

### `static`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    if (log1 >= 32)
```

[↑ Back to docs](simple8b_h_docs.md)

### `static_cast`

```
    const uint32_t minv =
        (static_cast<uint32_t>(len) < num1) ? static_cast<uint32_t>(len) : num1;
    for (uint32_t i = 0; i < minv; i++) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `stats`

```
#ifdef STATS
  std::vector<uint32_t> stats(16, 0);
#endif
```

[↑ Back to docs](simple8b_h_docs.md)

### `std`

```
                              uint32_t *out, size_t &nvalue);
  std::string name() const { return "Simple8b"; }
  Simple8b() {}
```

[↑ Back to docs](simple8b_h_docs.md)

### `stderr`

```
  if (nvalue < actualvalue)
    fprintf(stderr, "possible overrun\n");
  nvalue = actualvalue;
```

[↑ Back to docs](simple8b_h_docs.md)

### `stream`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple8b_h_docs.md)

### `string`

```
                              uint32_t *out, size_t &nvalue);
  std::string name() const { return "Simple8b"; }
  Simple8b() {}
```

[↑ Back to docs](simple8b_h_docs.md)

### `sum`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);
  for (uint32_t k = 0; k < stats.size(); ++k) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `switch`

```
#endif
    switch (which(in64)) {
    case 0:
```

[↑ Back to docs](simple8b_h_docs.md)

### `symbols`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_h_docs.md)

### `template`

```
 */
template <bool MarkLength> class Simple8b : public IntegerCODEC {
public:
```

[↑ Back to docs](simple8b_h_docs.md)

### `than`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_h_docs.md)

### `that`

```
 *
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_h_docs.md)

### `this`

```
  }
  // this may lead to unaligned access. Performance may be affected.
  // not much of an effect in practice on recent Intel processors.
```

[↑ Back to docs](simple8b_h_docs.md)

### `throw`

```
    } else {
      throw std::logic_error("shouldn't happen");
    }
```

[↑ Back to docs](simple8b_h_docs.md)

### `to_string`

```
      ASSERT(initin + length - ValuesRemaining + NumberOfValuesCoded == in,
          std::to_string(which(out64)));
    ++out64;
```

[↑ Back to docs](simple8b_h_docs.md)

### `too`

```
  assert(in <= endin);
  // check that we don't overrun the buffer too much?
  ASSERT(out < end + 240, std::to_string(out - end));
```

[↑ Back to docs](simple8b_h_docs.md)

### `true`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_h_docs.md)

### `tryme`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    if (log1 >= 32)
```

[↑ Back to docs](simple8b_h_docs.md)

### `trymefull`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    if (log1 >= 32)
```

[↑ Back to docs](simple8b_h_docs.md)


## U

### `uint32_t`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `uint64_t`

```
  }
  static void bit_writer(uint64_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `unaligned`

```
 *
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_h_docs.md)

### `uncompress`

```
   * we allow a buffer overrun of 240 elements, so out should be
   * able to accomodate the full uncompress data plus 240 elements.
   */
```

[↑ Back to docs](simple8b_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple8b_h_docs.md)

### `unpack`

```
  template <uint32_t num1, uint32_t log1>
  static void unpack(uint32_t *&out, const uint64_t *&in) {
    if (log1 < 32) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `using`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)


## V

### `ValuesRemaining`

```
  uint64_t *out64 = reinterpret_cast<uint64_t *>(out);
  size_t ValuesRemaining(length);
  // precompute
```

[↑ Back to docs](simple8b_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simple8b_h_docs.md)

### `value`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple8b_h_docs.md)

### `vector`

```
#ifdef STATS
  std::vector<uint32_t> stats(16, 0);
#endif
```

[↑ Back to docs](simple8b_h_docs.md)

### `void`

```
  }
  static void bit_writer(uint64_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple8b_h_docs.md)


## W

### `warnings`

```
      const uint32_t actuallog1 =
          log1 < 32 ? log1 : 31; // bogus to silence compiler warnings
      const uint32_t mask = ((static_cast<uin...
```

[↑ Back to docs](simple8b_h_docs.md)

### `when`

```
 *
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
```

[↑ Back to docs](simple8b_h_docs.md)

### `which`

```

  static uint32_t which(const uint64_t *const in) {
    return static_cast<uint32_t>((*in) >> (64 - SIMPLE8B_LOGDESC));
```

[↑ Back to docs](simple8b_h_docs.md)

### `while`

```
  const bool becareful(false);
  while (ValuesRemaining >= 240) {
    if (trymefull<120, 0>(in)) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `words`

```
/**
 * Follows Vo Ngoc Anh, Alistair Moffat: Index compression using 64-bit words.
 *  Softw., Pract. Exper. 40(2): 131-147 (2010)
```

[↑ Back to docs](simple8b_h_docs.md)

### `write`

```
  }
  static void bit_writer(uint64_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple8b_h_docs.md)

### `written`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple8b_h_docs.md)

### `writtenout`

```
  uint32_t NumberOfValuesCoded = 0;
  size_t writtenout = 0;
  size_t ValuesRemaining(length);
```

[↑ Back to docs](simple8b_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simple8b_h_docs.md)


## X

### `x86`

```
 * Note that when MarkLength is false, some unaligned (64-bit vs. 32-bit)
 * access are possible. This may fail on non-x86 platforms.
 */
```

[↑ Back to docs](simple8b_h_docs.md)


## Y

### `you`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple8b_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
