# Keywords Index: simple16.h

**Source:** `third_party/fastpfor/headers/simple16.h`
**Total Keywords:** 180

---


## A

### `ASSERT`

```
#endif
  ASSERT(in <= endin, std::to_string(in - endin));
  return in;
```

[↑ Back to docs](simple16_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `accumulate`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);
  for (uint32_t k = 0; k < stats.size(); ++k) {
```

[↑ Back to docs](simple16_h_docs.md)

### `actually`

```
                   size_t &nvalue);
  // like encodeArray, but does not actually write out the data
  void fakeencodeArray(const uint32_t *in, const s...
```

[↑ Back to docs](simple16_h_docs.md)

### `actualvalue`

```
      throw NotEnoughStorage(*in);
  const uint32_t actualvalue =
      MarkLength ? *(in++) : static_cast<uint32_t>(nvalue);
```

[↑ Back to docs](simple16_h_docs.md)

### `and`

```
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
 *
```

[↑ Back to docs](simple16_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `apply`

```
        throw std::runtime_error(
            "You tried to apply Simple16 to an incompatible set of integers: they should be in [0,2^28).");
      }
```

[↑ Back to docs](simple16_h_docs.md)

### `assert`

```
      if (becareful)
        assert(which(out) == 0);
    } else if (trymefull<7, 2, 14, 1>(in)) {
```

[↑ Back to docs](simple16_h_docs.md)

### `available`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simple16_h_docs.md)


## B

### `Based`

```
 */
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
```

[↑ Back to docs](simple16_h_docs.md)

### `base`

```
      }
      const uint32_t base = NumberOfValuesCoded;
      NumberOfValuesCoded = 14;
```

[↑ Back to docs](simple16_h_docs.md)

### `becareful`

```
  size_t ValuesRemaining(length);
  const bool becareful = false;
  while (ValuesRemaining >= 28) {
```

[↑ Back to docs](simple16_h_docs.md)

### `begin`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);
  for (uint32_t k = 0; k < stats.size(); ++k) {
```

[↑ Back to docs](simple16_h_docs.md)

### `below`

```

/* --- Intra functions below --- */

```

[↑ Back to docs](simple16_h_docs.md)

### `between`

```
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
 *
```

[↑ Back to docs](simple16_h_docs.md)

### `bit`

```
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
 *
```

[↑ Back to docs](simple16_h_docs.md)

### `bit_writer`

```

  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple16_h_docs.md)

### `bits`

```
  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
    *out = (*out << bits) | value;
```

[↑ Back to docs](simple16_h_docs.md)

### `bool`

```
 */
template <bool MarkLength> class Simple16 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple16_h_docs.md)

### `but`

```
  template <uint32_t num1, uint32_t log1, uint32_t num2, uint32_t log2>
  __attribute__((pure)) static bool trymefull(const uint32_t *n) {
    const u...
```

[↑ Back to docs](simple16_h_docs.md)


## C

### `class`

```
 */
template <bool MarkLength> class Simple16 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple16_h_docs.md)

### `cnr`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple16_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple16_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](simple16_h_docs.md)

### `com`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple16_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple16_h_docs.md)

### `const`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    const uint32_t min = num1;
```

[↑ Back to docs](simple16_h_docs.md)


## D

### `data`

```
                   size_t &nvalue);
  // like encodeArray, but does not actually write out the data
  void fakeencodeArray(const uint32_t *in, const s...
```

[↑ Back to docs](simple16_h_docs.md)

### `decode`

```
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decodeArray.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `define`

```
#ifndef SIMPLE16_H_
#define SIMPLE16_H_

```

[↑ Back to docs](simple16_h_docs.md)

### `does`

```
                   size_t &nvalue);
  // like encodeArray, but does not actually write out the data
  void fakeencodeArray(const uint32_t *in, const s...
```

[↑ Back to docs](simple16_h_docs.md)


## E

### `else`

```
        assert(which(out) == 0);
    } else if (trymefull<7, 2, 14, 1>(in)) {
      out[0] = 1;
```

[↑ Back to docs](simple16_h_docs.md)

### `end`

```
  const uint32_t *const initin(in);
#endif
  const uint32_t *const initout(out);
```

[↑ Back to docs](simple16_h_docs.md)

### `endif`

```
  const uint32_t *const initin(in);
#endif
  const uint32_t *const initout(out);
```

[↑ Back to docs](simple16_h_docs.md)

### `endin`

```
#ifndef NDEBUG
  const uint32_t *const endin = in + len;
#endif
```

[↑ Back to docs](simple16_h_docs.md)

### `enum`

```

  enum { SIMPLE16_LOGDESC = 4, SIMPLE16_LEN = (1U << SIMPLE16_LOGDESC) };

```

[↑ Back to docs](simple16_h_docs.md)


## F

### `Fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple16_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simple16_h_docs.md)

### `fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple16_h_docs.md)

### `false`

```
      if (n[i] >= (1U << log1))
        return false;
    }
```

[↑ Back to docs](simple16_h_docs.md)

### `fill`

```
        bit_writer(out, *in++, 1);
      uint32_t fill = NumberOfValuesCoded;
      uint32_t base = NumberOfValuesCoded;
```

[↑ Back to docs](simple16_h_docs.md)

### `for`

```
    const uint32_t min = num1;
    for (uint32_t i = 0; i < min; i++) {
      if (n[i] >= (1U << log1))
```

[↑ Back to docs](simple16_h_docs.md)

### `fprintf`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple16_h_docs.md)

### `functions`

```

  /* A set of unpacking functions */
  static void unpack1_28(uint32_t **out, const uint32_t **in);
```

[↑ Back to docs](simple16_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple16_h_docs.md)


## I

### `Input`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple16_h_docs.md)

### `IntegerCODEC`

```
 */
template <bool MarkLength> class Simple16 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple16_h_docs.md)

### `Intra`

```

/* --- Intra functions below --- */

```

[↑ Back to docs](simple16_h_docs.md)

### `ifdef`

```
  nvalue = actualvalue;
#ifdef STATS
  printf("simple16 decode %zu\n", len);
```

[↑ Back to docs](simple16_h_docs.md)

### `ifndef`

```

#ifndef SIMPLE16_H_
#define SIMPLE16_H_
```

[↑ Back to docs](simple16_h_docs.md)

### `implementation`

```
/**
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
```

[↑ Back to docs](simple16_h_docs.md)

### `in`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple16_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple16_h_docs.md)

### `incompatible`

```
        throw std::runtime_error(
            "You tried to apply Simple16 to an incompatible set of integers: they should be in [0,2^28).");
      }
```

[↑ Back to docs](simple16_h_docs.md)

### `initin`

```
#ifndef NDEBUG
  const uint32_t *const initin(in);
#endif
```

[↑ Back to docs](simple16_h_docs.md)

### `initout`

```
#endif
  const uint32_t *const initout(out);
  if (MarkLength)
```

[↑ Back to docs](simple16_h_docs.md)

### `integers`

```
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
 *
```

[↑ Back to docs](simple16_h_docs.md)


## L

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `len`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    const uint32_t min = (len < num1) ? static_cast<uin...
```

[↑ Back to docs](simple16_h_docs.md)

### `length`

```
  }
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue);
```

[↑ Back to docs](simple16_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `like`

```
                   size_t &nvalue);
  // like encodeArray, but does not actually write out the data
  void fakeencodeArray(const uint32_t *in, const s...
```

[↑ Back to docs](simple16_h_docs.md)

### `limited`

```
/**
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
```

[↑ Back to docs](simple16_h_docs.md)

### `linguin`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple16_h_docs.md)

### `log1`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple16_h_docs.md)

### `log2`

```

  template <uint32_t num1, uint32_t log1, uint32_t num2, uint32_t log2>
  __attribute__((pure)) static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple16_h_docs.md)

### `log3`

```
  template <uint32_t num1, uint32_t log1, uint32_t num2, uint32_t log2,
            uint32_t num3, uint32_t log3>
  __attribute__((pure)) static bool ...
```

[↑ Back to docs](simple16_h_docs.md)


## M

### `MarkLength`

```
 *
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple16_h_docs.md)

### `min`

```
  static bool trymefull(const uint32_t *n) {
    const uint32_t min = num1;
    for (uint32_t i = 0; i < min; i++) {
```

[↑ Back to docs](simple16_h_docs.md)

### `min1`

```
  __attribute__((pure)) static bool trymefull(const uint32_t *n) {
    const uint32_t min1 = num1;
    for (uint32_t i = 0; i < min1; i++) {
```

[↑ Back to docs](simple16_h_docs.md)

### `min2`

```
    }
    const uint32_t min2 = num2;
    for (uint32_t i = min1; i < min1 + min2; i++) {
```

[↑ Back to docs](simple16_h_docs.md)

### `min3`

```
    }
    const uint32_t min3 = num3;
    for (uint32_t i = min1 + min2; i < min1 + min2 + min3; i++) {
```

[↑ Back to docs](simple16_h_docs.md)


## N

### `NDEBUG`

```
  uint32_t NumberOfValuesCoded;
#ifndef NDEBUG
  const uint32_t *const initin(in);
```

[↑ Back to docs](simple16_h_docs.md)

### `NotEnoughStorage`

```
    if ((*in) > nvalue)
      throw NotEnoughStorage(*in);
  const uint32_t actualvalue =
```

[↑ Back to docs](simple16_h_docs.md)

### `NumberOfValuesCoded`

```
                                       uint32_t *out, size_t &nvalue) {
  uint32_t NumberOfValuesCoded;
#ifndef NDEBUG
```

[↑ Back to docs](simple16_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simple16_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simple16_h_docs.md)

### `need`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple16_h_docs.md)

### `not`

```
                   size_t &nvalue);
  // like encodeArray, but does not actually write out the data
  void fakeencodeArray(const uint32_t *in, const s...
```

[↑ Back to docs](simple16_h_docs.md)

### `num1`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple16_h_docs.md)

### `num2`

```

  template <uint32_t num1, uint32_t log1, uint32_t num2, uint32_t log2>
  __attribute__((pure)) static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple16_h_docs.md)

### `num3`

```
  template <uint32_t num1, uint32_t log1, uint32_t num2, uint32_t log2,
            uint32_t num3, uint32_t log3>
  __attribute__((pure)) static bool ...
```

[↑ Back to docs](simple16_h_docs.md)

### `number`

```
 *
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple16_h_docs.md)

### `nvalue`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple16_h_docs.md)


## O

### `Otherwise`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple16_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `out`

```

  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple16_h_docs.md)

### `overrun`

```
  if (nvalue < actualvalue)
    fprintf(stderr, "possible overrun\n");
  nvalue = actualvalue;
```

[↑ Back to docs](simple16_h_docs.md)


## P

### `parameter`

```
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decodeArray.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `pin`

```
  uint32_t *pout;
  const uint32_t *pin;

```

[↑ Back to docs](simple16_h_docs.md)

### `popular`

```
/**
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
```

[↑ Back to docs](simple16_h_docs.md)

### `possible`

```
  if (nvalue < actualvalue)
    fprintf(stderr, "possible overrun\n");
  nvalue = actualvalue;
```

[↑ Back to docs](simple16_h_docs.md)

### `pout`

```
void Simple16<MarkLength>::unpack1_28(uint32_t **out, const uint32_t **in) {
  uint32_t *pout;
  const uint32_t *pin;
```

[↑ Back to docs](simple16_h_docs.md)

### `printf`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple16_h_docs.md)

### `public`

```
 */
template <bool MarkLength> class Simple16 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple16_h_docs.md)

### `pure`

```
  template <uint32_t num1, uint32_t log1, uint32_t num2, uint32_t log2>
  __attribute__((pure)) static bool trymefull(const uint32_t *n) {
    const u...
```

[↑ Back to docs](simple16_h_docs.md)


## R

### `Rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simple16_h_docs.md)

### `range`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple16_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple16_h_docs.md)

### `return`

```
      if (n[i] >= (1U << log1))
        return false;
    }
```

[↑ Back to docs](simple16_h_docs.md)

### `rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simple16_h_docs.md)

### `runtime_error`

```
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
            "You tried to apply Simple16 to an incompati...
```

[↑ Back to docs](simple16_h_docs.md)


## S

### `SIMPLE16_H_`

```

#ifndef SIMPLE16_H_
#define SIMPLE16_H_
```

[↑ Back to docs](simple16_h_docs.md)

### `SIMPLE16_LEN`

```

  enum { SIMPLE16_LOGDESC = 4, SIMPLE16_LEN = (1U << SIMPLE16_LOGDESC) };

```

[↑ Back to docs](simple16_h_docs.md)

### `SIMPLE16_LOGDESC`

```

  enum { SIMPLE16_LOGDESC = 4, SIMPLE16_LEN = (1U << SIMPLE16_LOGDESC) };

```

[↑ Back to docs](simple16_h_docs.md)

### `STATS`

```
  nvalue = actualvalue;
#ifdef STATS
  printf("simple16 decode %zu\n", len);
```

[↑ Back to docs](simple16_h_docs.md)

### `Silvestri`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple16_h_docs.md)

### `Simple16`

```
/**
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
```

[↑ Back to docs](simple16_h_docs.md)

### `s_at_gmail`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple16_h_docs.md)

### `scheme`

```
/**
 * This is an implementation of the popular Simple16 scheme. It is limited to
 * 28-bit integers (between 0 and 2^28-1).
```

[↑ Back to docs](simple16_h_docs.md)

### `set`

```

  /* A set of unpacking functions */
  static void unpack1_28(uint32_t **out, const uint32_t **in);
```

[↑ Back to docs](simple16_h_docs.md)

### `should`

```
        throw std::runtime_error(
            "You tried to apply Simple16 to an incompatible set of integers: they should be in [0,2^28).");
      }
```

[↑ Back to docs](simple16_h_docs.md)

### `silvestri_at_isti`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple16_h_docs.md)

### `simple16`

```
#ifdef STATS
  printf("simple16 decode %zu\n", len);
  std::vector<uint32_t> stats(16, 0);
```

[↑ Back to docs](simple16_h_docs.md)

### `size`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    const uint32_t min = (len < num1) ? static_cast<uin...
```

[↑ Back to docs](simple16_h_docs.md)

### `size_t`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    const uint32_t min = (len < num1) ? static_cast<uin...
```

[↑ Back to docs](simple16_h_docs.md)

### `specify`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple16_h_docs.md)

### `static`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    const uint32_t min = num1;
```

[↑ Back to docs](simple16_h_docs.md)

### `static_cast`

```
  static bool tryme(const uint32_t *n, size_t len) {
    const uint32_t min = (len < num1) ? static_cast<uint32_t>(len) : num1;
    for (uint32_t i = ...
```

[↑ Back to docs](simple16_h_docs.md)

### `stats`

```
  printf("simple16 decode %zu\n", len);
  std::vector<uint32_t> stats(16, 0);
#endif
```

[↑ Back to docs](simple16_h_docs.md)

### `std`

```
                              uint32_t *out, size_t &nvalue);
  std::string name() const { return "Simple16"; }
  Simple16() {}
```

[↑ Back to docs](simple16_h_docs.md)

### `stderr`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple16_h_docs.md)

### `stream`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple16_h_docs.md)

### `string`

```
                              uint32_t *out, size_t &nvalue);
  std::string name() const { return "Simple16"; }
  Simple16() {}
```

[↑ Back to docs](simple16_h_docs.md)

### `sum`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);
  for (uint32_t k = 0; k < stats.size(); ++k) {
```

[↑ Back to docs](simple16_h_docs.md)

### `symbols`

```
 *
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple16_h_docs.md)


## T

### `Takeshi`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple16_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple16_h_docs.md)

### `template`

```
 */
template <bool MarkLength> class Simple16 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple16_h_docs.md)

### `than`

```
 *
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple16_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple16_h_docs.md)

### `they`

```
        throw std::runtime_error(
            "You tried to apply Simple16 to an incompatible set of integers: they should be in [0,2^28).");
      }
```

[↑ Back to docs](simple16_h_docs.md)

### `throw`

```
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
            "You tried to apply Simple16 to an incompati...
```

[↑ Back to docs](simple16_h_docs.md)

### `to_string`

```
#endif
  ASSERT(in <= endin, std::to_string(in - endin));
  return in;
```

[↑ Back to docs](simple16_h_docs.md)

### `tried`

```
        throw std::runtime_error(
            "You tried to apply Simple16 to an incompatible set of integers: they should be in [0,2^28).");
      }
```

[↑ Back to docs](simple16_h_docs.md)

### `true`

```
 *
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple16_h_docs.md)

### `tryme`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    const uint32_t min = num1;
```

[↑ Back to docs](simple16_h_docs.md)

### `trymefull`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    const uint32_t min = num1;
```

[↑ Back to docs](simple16_h_docs.md)

### `typedef`

```

  typedef void (*unpacker)(uint32_t **out, const uint32_t **in);

```

[↑ Back to docs](simple16_h_docs.md)

### `typename`

```
template <bool MarkLength>
const typename Simple16<MarkLength>::unpacker
    Simple16<MarkLength>::unpackarray[SIMPLE16_LEN] = {
```

[↑ Back to docs](simple16_h_docs.md)


## U

### `uint32_t`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple16_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack10_1_9_2`

```
  static void unpack7_4(uint32_t **out, const uint32_t **in);
  static void unpack10_1_9_2(uint32_t **out, const uint32_t **in);
  static void unpack1...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack14_2`

```
  static void unpack10_1_9_2(uint32_t **out, const uint32_t **in);
  static void unpack14_2(uint32_t **out, const uint32_t **in);
  static void unpack...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack1_14_2_7`

```
  static void unpack1_7_2_7_1_7(uint32_t **out, const uint32_t **in);
  static void unpack1_14_2_7(uint32_t **out, const uint32_t **in);
  static void...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack1_28`

```
  /* A set of unpacking functions */
  static void unpack1_28(uint32_t **out, const uint32_t **in);
  static void unpack2_7_1_14(uint32_t **out, const...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack1_7_2_7_1_7`

```
  static void unpack2_7_1_14(uint32_t **out, const uint32_t **in);
  static void unpack1_7_2_7_1_7(uint32_t **out, const uint32_t **in);
  static void...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack28_1`

```
  static void unpack14_2(uint32_t **out, const uint32_t **in);
  static void unpack28_1(uint32_t **out, const uint32_t **in);

```

[↑ Back to docs](simple16_h_docs.md)

### `unpack2_14`

```
  static void unpack1_14_2_7(uint32_t **out, const uint32_t **in);
  static void unpack2_14(uint32_t **out, const uint32_t **in);
  static void unpack...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack2_7_1_14`

```
  static void unpack1_28(uint32_t **out, const uint32_t **in);
  static void unpack2_7_1_14(uint32_t **out, const uint32_t **in);
  static void unpack...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack3_1_4_4_3_3`

```
  static void unpack4_1_3_8(uint32_t **out, const uint32_t **in);
  static void unpack3_1_4_4_3_3(uint32_t **out, const uint32_t **in);
  static void ...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack4_1_3_8`

```
  static void unpack2_14(uint32_t **out, const uint32_t **in);
  static void unpack4_1_3_8(uint32_t **out, const uint32_t **in);
  static void unpack3...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack4_2_5_4`

```
  static void unpack5_4_4_2(uint32_t **out, const uint32_t **in);
  static void unpack4_2_5_4(uint32_t **out, const uint32_t **in);
  static void unpa...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack4_7`

```
  static void unpack3_1_4_4_3_3(uint32_t **out, const uint32_t **in);
  static void unpack4_7(uint32_t **out, const uint32_t **in);
  static void unpa...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack5_2_6_3`

```
  static void unpack6_3_5_2(uint32_t **out, const uint32_t **in);
  static void unpack5_2_6_3(uint32_t **out, const uint32_t **in);
  static void unpa...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack5_4_4_2`

```
  static void unpack4_7(uint32_t **out, const uint32_t **in);
  static void unpack5_4_4_2(uint32_t **out, const uint32_t **in);
  static void unpack4_...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack6_3_5_2`

```
  static void unpack4_2_5_4(uint32_t **out, const uint32_t **in);
  static void unpack6_3_5_2(uint32_t **out, const uint32_t **in);
  static void unpa...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpack7_4`

```
  static void unpack5_2_6_3(uint32_t **out, const uint32_t **in);
  static void unpack7_4(uint32_t **out, const uint32_t **in);
  static void unpack10...
```

[↑ Back to docs](simple16_h_docs.md)

### `unpackarray`

```

  static const unpacker unpackarray[SIMPLE16_LEN];
};
```

[↑ Back to docs](simple16_h_docs.md)

### `unpacker`

```

  typedef void (*unpacker)(uint32_t **out, const uint32_t **in);

```

[↑ Back to docs](simple16_h_docs.md)

### `unpacking`

```

  /* A set of unpacking functions */
  static void unpack1_28(uint32_t **out, const uint32_t **in);
```

[↑ Back to docs](simple16_h_docs.md)

### `using`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple16_h_docs.md)


## V

### `ValuesRemaining`

```
    *(out++) = static_cast<uint32_t>(length);
  size_t ValuesRemaining(length);
  const bool becareful = false;
```

[↑ Back to docs](simple16_h_docs.md)

### `Venturini`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simple16_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `value`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple16_h_docs.md)

### `vector`

```
  printf("simple16 decode %zu\n", len);
  std::vector<uint32_t> stats(16, 0);
#endif
```

[↑ Back to docs](simple16_h_docs.md)

### `venturini_at_isti`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simple16_h_docs.md)

### `void`

```

  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple16_h_docs.md)


## W

### `was`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `which`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simple16_h_docs.md)

### `while`

```
  const bool becareful = false;
  while (ValuesRemaining >= 28) {
    if (trymefull<28, 1>(in)) {
```

[↑ Back to docs](simple16_h_docs.md)

### `write`

```

  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple16_h_docs.md)

### `written`

```
 *
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple16_h_docs.md)

### `writtenout`

```
  uint32_t NumberOfValuesCoded = 0;
  size_t writtenout = 0;
  size_t ValuesRemaining(length);
```

[↑ Back to docs](simple16_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple16_h_docs.md)


## Y

### `Yamamuro`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple16_h_docs.md)

### `You`

```
        throw std::runtime_error(
            "You tried to apply Simple16 to an incompatible set of integers: they should be in [0,2^28).");
      }
```

[↑ Back to docs](simple16_h_docs.md)

### `you`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple16_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
