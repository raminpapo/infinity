# Keywords Index: simple9.h

**Source:** `third_party/fastpfor/headers/simple9.h`
**Total Keywords:** 153

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `accumulate`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);

```

[↑ Back to docs](simple9_h_docs.md)

### `actualvalue`

```
      throw NotEnoughStorage(*in);
  const uint32_t actualvalue = MarkLength ? *(in++) : nvalue;
  if (nvalue < actualvalue)
```

[↑ Back to docs](simple9_h_docs.md)

### `alt`

```
  }
  printf("alt computed length %u\n", sum);
  printf("computed length = %zu\n", expectedlength);
```

[↑ Back to docs](simple9_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `apply`

```
        throw std::runtime_error(
            "You tried to apply Simple9 to an incompatible set of integers.");
      }
```

[↑ Back to docs](simple9_h_docs.md)

### `assert`

```
      if (becareful)
        assert(which(out) == 0);
    } else if (trymefull<14, 2>(in)) {
```

[↑ Back to docs](simple9_h_docs.md)

### `available`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simple9_h_docs.md)


## B

### `Based`

```
 */
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
```

[↑ Back to docs](simple9_h_docs.md)

### `becareful`

```
  // precompute
  const bool becareful = false;

```

[↑ Back to docs](simple9_h_docs.md)

### `begin`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);

```

[↑ Back to docs](simple9_h_docs.md)

### `below`

```

/* --- Intra functions below --- */

```

[↑ Back to docs](simple9_h_docs.md)

### `bit`

```
  }
  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple9_h_docs.md)

### `bit_writer`

```
  }
  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple9_h_docs.md)

### `bits`

```
  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
    *out = (*out << bits) | value;
```

[↑ Back to docs](simple9_h_docs.md)

### `bool`

```
 */
template <bool MarkLength, bool hacked = false>
class Simple9 : public IntegerCODEC {
```

[↑ Back to docs](simple9_h_docs.md)


## C

### `class`

```
template <bool MarkLength, bool hacked = false>
class Simple9 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple9_h_docs.md)

### `cnr`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple9_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](simple9_h_docs.md)

### `com`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple9_h_docs.md)

### `compressed`

```
  printf("computed length = %zu\n", expectedlength);
  printf("we compressed %zu integers down to %zu 32-bit words\n", nvalue, len);
#endif
```

[↑ Back to docs](simple9_h_docs.md)

### `computed`

```
  }
  printf("alt computed length %u\n", sum);
  printf("computed length = %zu\n", expectedlength);
```

[↑ Back to docs](simple9_h_docs.md)

### `const`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    for (uint32_t i = 0; i < num1; i++) {
```

[↑ Back to docs](simple9_h_docs.md)


## D

### `define`

```
#ifndef SIMPLE9_H_
#define SIMPLE9_H_

```

[↑ Back to docs](simple9_h_docs.md)

### `down`

```
  printf("computed length = %zu\n", expectedlength);
  printf("we compressed %zu integers down to %zu 32-bit words\n", nvalue, len);
#endif
```

[↑ Back to docs](simple9_h_docs.md)


## E

### `else`

```
      in += 28;
    } else if (trymefull<28, 1>(in)) {
      out[0] = 0;
```

[↑ Back to docs](simple9_h_docs.md)

### `end`

```
                                         uint32_t *out, size_t &nvalue) {
#endif
  if (MarkLength)
```

[↑ Back to docs](simple9_h_docs.md)

### `endif`

```
                                         uint32_t *out, size_t &nvalue) {
#endif
  if (MarkLength)
```

[↑ Back to docs](simple9_h_docs.md)

### `endin`

```
#endif
    // while (in < endin) {
    (unpackarray[which(in)])(&out, &in);
```

[↑ Back to docs](simple9_h_docs.md)

### `enum`

```

  enum { SIMPLE9_LOGDESC = 4, SIMPLE9_LEN = (1U << SIMPLE9_LOGDESC) };

```

[↑ Back to docs](simple9_h_docs.md)

### `expectedlength`

```
  std::vector<uint32_t> stats(16, 0);
  size_t expectedlength = 0;
#else
```

[↑ Back to docs](simple9_h_docs.md)


## F

### `Fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple9_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simple9_h_docs.md)

### `fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple9_h_docs.md)

### `false`

```
 */
template <bool MarkLength, bool hacked = false>
class Simple9 : public IntegerCODEC {
```

[↑ Back to docs](simple9_h_docs.md)

### `for`

```
  static bool trymefull(const uint32_t *n) {
    for (uint32_t i = 0; i < num1; i++) {
      if ((n[i]) >= (1U << log1))
```

[↑ Back to docs](simple9_h_docs.md)

### `fprintf`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple9_h_docs.md)

### `functions`

```

/* --- Intra functions below --- */

```

[↑ Back to docs](simple9_h_docs.md)


## H

### `hacked`

```
 */
template <bool MarkLength, bool hacked = false>
class Simple9 : public IntegerCODEC {
```

[↑ Back to docs](simple9_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple9_h_docs.md)


## I

### `Input`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple9_h_docs.md)

### `IntegerCODEC`

```
template <bool MarkLength, bool hacked = false>
class Simple9 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple9_h_docs.md)

### `Intra`

```

/* --- Intra functions below --- */

```

[↑ Back to docs](simple9_h_docs.md)

### `ifdef`

```
}
#ifdef STATS
template <bool MarkLength, bool hacked>
```

[↑ Back to docs](simple9_h_docs.md)

### `ifndef`

```
 */
#ifndef SIMPLE9_H_
#define SIMPLE9_H_
```

[↑ Back to docs](simple9_h_docs.md)

### `in`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](simple9_h_docs.md)

### `incompatible`

```
        throw std::runtime_error(
            "You tried to apply Simple9 to an incompatible set of integers.");
      }
```

[↑ Back to docs](simple9_h_docs.md)

### `initout`

```
  uint32_t NumberOfValuesCoded;
  const uint32_t *const initout(out);
  if (MarkLength)
```

[↑ Back to docs](simple9_h_docs.md)

### `int`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple9_h_docs.md)

### `integers`

```
        throw std::runtime_error(
            "You tried to apply Simple9 to an incompatible set of integers.");
      }
```

[↑ Back to docs](simple9_h_docs.md)


## L

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `len`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    const uint32_t min = (len < num1) ? len : num1;
```

[↑ Back to docs](simple9_h_docs.md)

### `length`

```
  }
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue);
```

[↑ Back to docs](simple9_h_docs.md)

### `lengths`

```
                                         uint32_t *out, size_t &nvalue) {
  size_t lengths[] = {28, 14, 9, 7, 5, 4, 3, 2, 1};
  std::vector<uint32_t> ...
```

[↑ Back to docs](simple9_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `linguin`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_h_docs.md)

### `log1`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple9_h_docs.md)


## M

### `MarkLength`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_h_docs.md)

### `min`

```
  static bool tryme(const uint32_t *n, size_t len) {
    const uint32_t min = (len < num1) ? len : num1;
    for (uint32_t i = 0; i < min; i++) {
```

[↑ Back to docs](simple9_h_docs.md)


## N

### `NULL`

```
        unpack1_28, unpack2_14, unpack3_9,  unpack4_7,  unpack5_5, unpack7_4,
        unpack9_3,  unpack14_2, unpack28_1, unpack0_28, NULL,      NULL,...
```

[↑ Back to docs](simple9_h_docs.md)

### `NotEnoughStorage`

```
    if ((*in) > nvalue)
      throw NotEnoughStorage(*in);
  const uint32_t actualvalue = MarkLength ? *(in++) : nvalue;
```

[↑ Back to docs](simple9_h_docs.md)

### `NumberOfValuesCoded`

```
                                              uint32_t *out, size_t &nvalue) {
  uint32_t NumberOfValuesCoded;
  const uint32_t *const initout(out);
```

[↑ Back to docs](simple9_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simple9_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simple9_h_docs.md)

### `need`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple9_h_docs.md)

### `num1`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple9_h_docs.md)

### `number`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_h_docs.md)

### `nvalue`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple9_h_docs.md)


## O

### `Otherwise`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple9_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `out`

```
  }
  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple9_h_docs.md)

### `overrun`

```
  if (nvalue < actualvalue)
    fprintf(stderr, "possible overrun\n");
  nvalue = actualvalue;
```

[↑ Back to docs](simple9_h_docs.md)


## P

### `parameter`

```
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decodeArray.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `pin`

```
  uint32_t *pout;
  const uint32_t *pin;

```

[↑ Back to docs](simple9_h_docs.md)

### `possible`

```
  if (nvalue < actualvalue)
    fprintf(stderr, "possible overrun\n");
  nvalue = actualvalue;
```

[↑ Back to docs](simple9_h_docs.md)

### `pout`

```
                                             const uint32_t **in) {
  uint32_t *pout;
  const uint32_t *pin;
```

[↑ Back to docs](simple9_h_docs.md)

### `precompute`

```
  size_t ValuesRemaining(length);
  // precompute
  const bool becareful = false;
```

[↑ Back to docs](simple9_h_docs.md)

### `printf`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple9_h_docs.md)

### `public`

```
template <bool MarkLength, bool hacked = false>
class Simple9 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple9_h_docs.md)


## R

### `Rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simple9_h_docs.md)

### `range`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple9_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_h_docs.md)

### `return`

```
      if ((n[i]) >= (1U << log1))
        return false;
    }
```

[↑ Back to docs](simple9_h_docs.md)

### `rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simple9_h_docs.md)

### `runtime_error`

```
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
            "You tried to apply Simple9 to an incompatib...
```

[↑ Back to docs](simple9_h_docs.md)


## S

### `SIMPLE9_H_`

```
 */
#ifndef SIMPLE9_H_
#define SIMPLE9_H_
```

[↑ Back to docs](simple9_h_docs.md)

### `SIMPLE9_LEN`

```

  enum { SIMPLE9_LOGDESC = 4, SIMPLE9_LEN = (1U << SIMPLE9_LOGDESC) };

```

[↑ Back to docs](simple9_h_docs.md)

### `SIMPLE9_LOGDESC`

```

  enum { SIMPLE9_LOGDESC = 4, SIMPLE9_LEN = (1U << SIMPLE9_LOGDESC) };

```

[↑ Back to docs](simple9_h_docs.md)

### `STATS`

```
}
#ifdef STATS
template <bool MarkLength, bool hacked>
```

[↑ Back to docs](simple9_h_docs.md)

### `Silvestri`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple9_h_docs.md)

### `Simple9`

```
template <bool MarkLength, bool hacked = false>
class Simple9 : public IntegerCODEC {
public:
```

[↑ Back to docs](simple9_h_docs.md)

### `Simple9hacked`

```
    if (hacked)
      return "Simple9hacked";
    return "Simple9";
```

[↑ Back to docs](simple9_h_docs.md)

### `s_at_gmail`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_h_docs.md)

### `set`

```
        throw std::runtime_error(
            "You tried to apply Simple9 to an incompatible set of integers.");
      }
```

[↑ Back to docs](simple9_h_docs.md)

### `silvestri_at_isti`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](simple9_h_docs.md)

### `simple9`

```
  for (uint32_t k = 0; k < stats.size(); ++k) {
    printf("simple9 stats[k=%u]=%f\n", k, stats[k] * 1.0 / sum);
  }
```

[↑ Back to docs](simple9_h_docs.md)

### `size`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    const uint32_t min = (len < num1) ? len : num1;
```

[↑ Back to docs](simple9_h_docs.md)

### `size_t`

```
  template <uint32_t num1, uint32_t log1>
  static bool tryme(const uint32_t *n, size_t len) {
    const uint32_t min = (len < num1) ? len : num1;
```

[↑ Back to docs](simple9_h_docs.md)

### `specify`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple9_h_docs.md)

### `static`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    for (uint32_t i = 0; i < num1; i++) {
```

[↑ Back to docs](simple9_h_docs.md)

### `stats`

```
  size_t lengths[] = {28, 14, 9, 7, 5, 4, 3, 2, 1};
  std::vector<uint32_t> stats(16, 0);
  size_t expectedlength = 0;
```

[↑ Back to docs](simple9_h_docs.md)

### `std`

```
                              uint32_t *out, size_t &nvalue);
  std::string name() const {
    if (hacked)
```

[↑ Back to docs](simple9_h_docs.md)

### `stderr`

```
      if ((*in >> 28) > 0) {
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
```

[↑ Back to docs](simple9_h_docs.md)

### `stream`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple9_h_docs.md)

### `string`

```
                              uint32_t *out, size_t &nvalue);
  std::string name() const {
    if (hacked)
```

[↑ Back to docs](simple9_h_docs.md)

### `sum`

```
#ifdef STATS
  uint32_t sum = std::accumulate(stats.begin(), stats.end(), 0);

```

[↑ Back to docs](simple9_h_docs.md)

### `symbols`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_h_docs.md)


## T

### `Takeshi`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_h_docs.md)

### `template`

```
 */
template <bool MarkLength, bool hacked = false>
class Simple9 : public IntegerCODEC {
```

[↑ Back to docs](simple9_h_docs.md)

### `than`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_h_docs.md)

### `throw`

```
        fprintf(stderr, "Input's out of range: %u\n", *in);
        throw std::runtime_error(
            "You tried to apply Simple9 to an incompatib...
```

[↑ Back to docs](simple9_h_docs.md)

### `tried`

```
        throw std::runtime_error(
            "You tried to apply Simple9 to an incompatible set of integers.");
      }
```

[↑ Back to docs](simple9_h_docs.md)

### `true`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_h_docs.md)

### `tryme`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    for (uint32_t i = 0; i < num1; i++) {
```

[↑ Back to docs](simple9_h_docs.md)

### `trymefull`

```
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
    for (uint32_t i = 0; i < num1; i++) {
```

[↑ Back to docs](simple9_h_docs.md)

### `typedef`

```
  static void unpack5_5(uint32_t **out, const uint32_t **in);
  typedef void (*unpacker)(uint32_t **out, const uint32_t **in);

```

[↑ Back to docs](simple9_h_docs.md)

### `typename`

```
template <bool MarkLength, bool hacked>
const typename Simple9<MarkLength, hacked>::unpacker
    Simple9<MarkLength, hacked>::unpackarray[SIMPLE9_LEN]...
```

[↑ Back to docs](simple9_h_docs.md)


## U

### `uint32_t`

```
public:
  template <uint32_t num1, uint32_t log1>
  static bool trymefull(const uint32_t *n) {
```

[↑ Back to docs](simple9_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack0_28`

```

  static void unpack0_28(uint32_t **out, const uint32_t **in);
  static void unpack1_28(uint32_t **out, const uint32_t **in);
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack14_2`

```
  static void unpack7_4(uint32_t **out, const uint32_t **in);
  static void unpack14_2(uint32_t **out, const uint32_t **in);
  static void unpack28_1(...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack1_28`

```
  static void unpack0_28(uint32_t **out, const uint32_t **in);
  static void unpack1_28(uint32_t **out, const uint32_t **in);
  static void unpack2_14...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack28_1`

```
  static void unpack14_2(uint32_t **out, const uint32_t **in);
  static void unpack28_1(uint32_t **out, const uint32_t **in);
  static void unpack3_9(...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack2_14`

```
  static void unpack1_28(uint32_t **out, const uint32_t **in);
  static void unpack2_14(uint32_t **out, const uint32_t **in);
  static void unpack4_7(...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack3_9`

```
  static void unpack28_1(uint32_t **out, const uint32_t **in);
  static void unpack3_9(uint32_t **out, const uint32_t **in);
  static void unpack9_3(u...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack4_7`

```
  static void unpack2_14(uint32_t **out, const uint32_t **in);
  static void unpack4_7(uint32_t **out, const uint32_t **in);
  static void unpack7_4(u...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack5_5`

```
  static void unpack9_3(uint32_t **out, const uint32_t **in);
  static void unpack5_5(uint32_t **out, const uint32_t **in);
  typedef void (*unpacker)...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack7_4`

```
  static void unpack4_7(uint32_t **out, const uint32_t **in);
  static void unpack7_4(uint32_t **out, const uint32_t **in);
  static void unpack14_2(u...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpack9_3`

```
  static void unpack3_9(uint32_t **out, const uint32_t **in);
  static void unpack9_3(uint32_t **out, const uint32_t **in);
  static void unpack5_5(ui...
```

[↑ Back to docs](simple9_h_docs.md)

### `unpackarray`

```

  static const unpacker unpackarray[SIMPLE9_LEN];
};
```

[↑ Back to docs](simple9_h_docs.md)

### `unpacker`

```
  static void unpack5_5(uint32_t **out, const uint32_t **in);
  typedef void (*unpacker)(uint32_t **out, const uint32_t **in);

```

[↑ Back to docs](simple9_h_docs.md)

### `using`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple9_h_docs.md)


## V

### `ValuesRemaining`

```
    *(out++) = length;
  size_t ValuesRemaining(length);
  // precompute
```

[↑ Back to docs](simple9_h_docs.md)

### `Venturini`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simple9_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `value`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple9_h_docs.md)

### `vector`

```
  size_t lengths[] = {28, 14, 9, 7, 5, 4, 3, 2, 1};
  std::vector<uint32_t> stats(16, 0);
  size_t expectedlength = 0;
```

[↑ Back to docs](simple9_h_docs.md)

### `venturini_at_isti`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  ...
```

[↑ Back to docs](simple9_h_docs.md)

### `void`

```
  }
  static void bit_writer(uint32_t *out, const uint32_t value,
                         const uint32_t bits) {
```

[↑ Back to docs](simple9_h_docs.md)


## W

### `was`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `which`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *   which was available  under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](simple9_h_docs.md)

### `while`

```

  while (ValuesRemaining >= 28) {
    if (hacked && trymefull<28, 0>(in)) {
```

[↑ Back to docs](simple9_h_docs.md)

### `words`

```
  printf("computed length = %zu\n", expectedlength);
  printf("we compressed %zu integers down to %zu 32-bit words\n", nvalue, len);
#endif
```

[↑ Back to docs](simple9_h_docs.md)

### `written`

```
/**
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
```

[↑ Back to docs](simple9_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](simple9_h_docs.md)


## Y

### `Yamamuro`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](simple9_h_docs.md)

### `You`

```
        throw std::runtime_error(
            "You tried to apply Simple9 to an incompatible set of integers.");
      }
```

[↑ Back to docs](simple9_h_docs.md)

### `you`

```
 * If MarkLength is true, than the number of symbols is written
 * in the stream. Otherwise you need to specify it using the nvalue
 * parameter decod...
```

[↑ Back to docs](simple9_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
