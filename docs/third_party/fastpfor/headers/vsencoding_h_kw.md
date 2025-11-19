# Keywords Index: vsencoding.h

**Source:** `third_party/fastpfor/headers/vsencoding.h`
**Total Keywords:** 397

---


## A

### `API`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `ASSERT`

```
  ++nvalue;
  ASSERT(nvalue + initout == lout,
    std::to_string(lout - initout) + " " + std::to_string(nvalue) + " " + std::to_string(csize));
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Align`

```

    /* Align to next word */
    if (countBlocksLogs[i] > 0)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `above`

```

/* A interface of unpacking functions above */
typedef void (*__vseblocks_unpacker)(uint32_t *out, const uint32_t *in,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `adapting`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `addr`

```
  uint32_t nblk;
  const uint32_t *addr;
  uint32_t *pblk[VSEBLOCKS_LOGS_LEN];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `affect`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `after`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `aligned`

```
   */
  bool aligned;
  uint32_t *possLens;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `all`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `alligment`

```

  /* Write each bucket ... keeping byte alligment */
  for (i = 1; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `allocate`

```
  if (SSSP == NULL || cost == NULL)
    fprintf(stderr, "Can't allocate memory\n");

```

[↑ Back to docs](vsencoding_h_docs.md)

### `amount`

```
   * FIXME: We assume that a 32-bit block is processed in a loop here.
   * I might think some amount of 32-bit blocks are processed simutaneously.
  ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `and`

```
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some minor cleaning up/optimization.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `ans`

```

  const uint32_t *ans = decodeVS(res, in, out, &__tmp[0]);
  assert(initin + len >= in);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `are`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `arrays`

```

  /* Prepare arrays to store groups of elements */
  for (blocks[0] = 0, i = 1; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `asmbits`

```
using FastPForLib::IntegerCODEC;
using FastPForLib::asmbits;
using FastPForLib::NotEnoughStorage;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `assert`

```
  const uint32_t *ans = decodeVS(res, in, out, &__tmp[0]);
  assert(initin + len >= in);
  if (initout + orignvalue < out)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `assume`

```
  /*
   * It assumes that values start form 0.
   *  - *in: points to the first d-gap to be encoded
```

[↑ Back to docs](vsencoding_h_docs.md)

### `assumed`

```

  /* Write occs. zero is assumed to be present */
  wt->bit_writer(ntotal, 32);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `assumes`

```
  /*
   * It assumes that values start form 0.
   *  - *in: points to the first d-gap to be encoded
```

[↑ Back to docs](vsencoding_h_docs.md)

### `asymmetry`

```
  /*
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `aux`

```
  const uint32_t *decodeVS(uint32_t len, const uint32_t *in, uint32_t *out,
                           uint32_t *aux);
  std::string name() const { re...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `available`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *    which was available under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `avoid`

```
    for (i = 0U; i < len;) {
      ++i; // rewrite to avoid possibly infinite loop warning
      mleft = (static_cast<int>(i - maxBlk) > 0) ? i - maxB...
```

[↑ Back to docs](vsencoding_h_docs.md)


## B

### `Based`

```

/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
```

[↑ Back to docs](vsencoding_h_docs.md)

### `BitsWriter`

```

class BitsWriter {
private:
```

[↑ Back to docs](vsencoding_h_docs.md)

### `based`

```

  /* Permute the elements based on their values of B */
  for (i = 0; i < numBlocks; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `because`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `below`

```
 *
 * The code below follows :
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
```

[↑ Back to docs](vsencoding_h_docs.md)

### `better`

```

// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `between`

```
  /*
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `bit`

```
using FastPForLib::IntegerCODEC;
using FastPForLib::asmbits;
using FastPForLib::NotEnoughStorage;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `bit_flush`

```
  BitsWriter(uint32_t *out);
  void bit_flush();

```

[↑ Back to docs](vsencoding_h_docs.md)

### `bit_writer`

```

  void bit_writer(uint32_t value, uint32_t bits);
};
```

[↑ Back to docs](vsencoding_h_docs.md)

### `bits`

```
using FastPForLib::IntegerCODEC;
using FastPForLib::asmbits;
using FastPForLib::NotEnoughStorage;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `block`

```
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
```

[↑ Back to docs](vsencoding_h_docs.md)

### `blocks`

```
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
```

[↑ Back to docs](vsencoding_h_docs.md)

### `bool`

```
   */
  bool aligned;
  uint32_t *possLens;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `break`

```
        if (part[i + 1] - part[i] == __vseblocks_possLens[j])
          break;
      }
```

[↑ Back to docs](vsencoding_h_docs.md)

### `bucket`

```
    for (j = part[i]; j < part[i + 1]; j++) {
      /* Save current element in its bucket */
      blocks[__vseblocks_codeLogs[maxB]][blockCur[__vsebl...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `buffer`

```
  uint32_t Fill;
  uint64_t buffer;

```

[↑ Back to docs](vsencoding_h_docs.md)

### `but`

```
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
 * the decompression is more cache-friendly.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `byte`

```

  /* Write each bucket ... keeping byte alligment */
  for (i = 1; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)


## C

### `CIKM`

```
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programming,� in CIKM, 2010, pp.
 * ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Caluculate`

```

        /* Caluculate costs */
        if (aligned)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Can`

```
  if (SSSP == NULL || cost == NULL)
    fprintf(stderr, "Can't allocate memory\n");

```

[↑ Back to docs](vsencoding_h_docs.md)

### `Compression`

```
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
 * the decompression is more cache-friendly.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Compute`

```
  /*
   * Compute the optimal sub-lists from lists.
   *      len: The length of the sequence of lists
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Count`

```

  /* Count number of occs of each log */
  for (i = 0; i < numBlocks; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `cache`

```
 * separatelly. Compression is slightly worse, but
 * the decompression is more cache-friendly.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `cases`

```
  /*
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `cflag`

```
public:
  VSEncoding(uint32_t *lens, uint32_t *zlens, uint32_t size, bool cflag);

```

[↑ Back to docs](vsencoding_h_docs.md)

### `changes`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `class`

```

class BitsWriter {
private:
```

[↑ Back to docs](vsencoding_h_docs.md)

### `cleaning`

```
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some minor cleaning up/optimization.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `cnr`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](vsencoding_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `codes`

```

  /* write block codes... a byte each */
  for (i = 0; i < numBlocks; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `coding`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `com`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](vsencoding_h_docs.md)

### `common`

```
#include <exception>
#include "common.h"

```

[↑ Back to docs](vsencoding_h_docs.md)

### `compress`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `compressed`

```
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
```

[↑ Back to docs](vsencoding_h_docs.md)

### `computation`

```
   * This loop computes the cost of the optimal partition.
   * The computation of the max log in each block is done
   * by scanning. Probably we cou...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `computes`

```
  /*
   * This loop computes the cost of the optimal partition.
   * The computation of the max log in each block is done
```

[↑ Back to docs](vsencoding_h_docs.md)

### `concern`

```
   * by using RMQ data structures. We use this trivial
   * solution since construction time is not our main concern.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `consider`

```
 *
 * Note: This code is not what I would consider model C++ code.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `const`

```
   * by using RMQ data structures. We use this trivial
   * solution since construction time is not our main concern.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `construction`

```
   * by using RMQ data structures. We use this trivial
   * solution since construction time is not our main concern.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `contain`

```

  /* cost[i] will contain the cost of encoding up to i-th position */
  cost = new uint64_t[len + 1];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `continue`

```
          if (i - j != possLens[l])
            continue;
          else
```

[↑ Back to docs](vsencoding_h_docs.md)

### `copies`

```
             * over 16, a code below needs to be fixed.
             * __vseblocks_copy16() just copies 16 values each.
             */ __vseblocks_co...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `cost`

```
   *      len: The length of the sequence of lists
   *      fixCost: The fix cost in bits that we pay for  each block
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `costs`

```

        /* Caluculate costs */
        if (aligned)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `could`

```
   * The computation of the max log in each block is done
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structur...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `countain`

```
   *  - *in: points to the first d-gap to be encoded
   *  - *out: points to the first int that will countain the compress
   * It returns the compres...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `csize`

```
  uint32_t *lout;
  uint32_t csize;

```

[↑ Back to docs](vsencoding_h_docs.md)

### `current`

```
    for (j = part[i]; j < part[i + 1]; j++) {
      /* Save current element in its bucket */
      blocks[__vseblocks_codeLogs[maxB]][blockCur[__vsebl...
```

[↑ Back to docs](vsencoding_h_docs.md)


## D

### `data`

```
private:
  uint32_t *data;
  uint32_t Fill;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `decoding`

```
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programming,� in CIKM, 2010, pp.
 * ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `decompression`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `decrementing`

```
           * these gaps using the elements rather than
           * decrementing j.
           */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `define`

```
#ifndef VSENCODING_H_
#define VSENCODING_H_
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `defined`

```
#define VSENCODING_H_
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimi...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `delete`

```
      /* Finalization */
      delete[] SSSP;
      delete[] cost;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `dependencies`

```

// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `dest`

```
#if defined(_MSC_VER) || (defined(__GNUC__) && defined(__aarch64__))
inline void __vseblocks_copy16(const uint32_t *src, uint32_t *dest) {
  memcpy(de...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `diagnostic`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `did`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `different`

```
          /*
           * Treat runs of 0 in a different way.
           * They could form larger blocks!
```

[↑ Back to docs](vsencoding_h_docs.md)

### `div_roundup`

```
// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
using FastPForLib::IntegerCODEC;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `done`

```
   * This loop computes the cost of the optimal partition.
   * The computation of the max log in each block is done
   * by scanning. Probably we cou...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `dynamic`

```
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programming,� in CIKM, 2010, pp.
 * ...
```

[↑ Back to docs](vsencoding_h_docs.md)


## E

### `each`

```
   *      len: The length of the sequence of lists
   *      fixCost: The fix cost in bits that we pay for  each block
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `efficient`

```
 * The code below follows :
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programm...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `element`

```
          /*
           * FIXME: If the gaps of elements in possLens[] are
           * sparse, a process below is more efficient to hop
```

[↑ Back to docs](vsencoding_h_docs.md)

### `elements`

```
          /*
           * FIXME: If the gaps of elements in possLens[] are
           * sparse, a process below is more efficient to hop
```

[↑ Back to docs](vsencoding_h_docs.md)

### `else`

```
            continue;
          else
            l++;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `encoded`

```
   * It assumes that values start form 0.
   *  - *in: points to the first d-gap to be encoded
   *  - *out: points to the first int that will countai...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `encoding`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `end`

```
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif

```

[↑ Back to docs](vsencoding_h_docs.md)

### `endif`

```
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif

```

[↑ Back to docs](vsencoding_h_docs.md)

### `enough`

```
   *
   * Note: *out must be large enough to contain the compress.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `enum`

```
public:
  enum {
    TAIL_MERGIN = 2048, // was 128 but I want to be safe (D. Lemire)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `exception`

```

#include <exception>
#include "common.h"
```

[↑ Back to docs](vsencoding_h_docs.md)

### `explicitly`

```

// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
```

[↑ Back to docs](vsencoding_h_docs.md)


## F

### `FIXME`

```
          /*
           * FIXME: If the gaps of elements in possLens[] are
           * sparse, a process below is more efficient to hop
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](vsencoding_h_docs.md)

### `FastPForLib`

```
// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
using FastPForLib::IntegerCODEC;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Fill`

```
  uint32_t *data;
  uint32_t Fill;
  uint64_t buffer;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Finalization`

```
    if (part == NULL) {
      /* Finalization */
      delete[] SSSP;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `For`

```
// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
using FastPForLib::IntegerCODEC;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `fabrizio`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](vsencoding_h_docs.md)

### `fact`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `false`

```
    new VSEncoding(&__vseblocks_possLens[0], &__vseblocks_posszLens[0],
                   VSEncodingBlocks::VSEBLOCKS_LENS_LEN, false));
#else
```

[↑ Back to docs](vsencoding_h_docs.md)

### `fast`

```
 * The code below follows :
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programm...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `faster`

```
   * The computation of the max log in each block is done
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structur...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `first`

```
   * It assumes that values start form 0.
   *  - *in: points to the first d-gap to be encoded
   *  - *out: points to the first int that will countai...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `firstly`

```
    } else {
      /* FIXME: Is it better to do memcpy() firstly? */ __vseblocks_zero32(out);
      out += __vseblocks_posszLens[K];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `fix`

```
   *      len: The length of the sequence of lists
   *      fixCost: The fix cost in bits that we pay for  each block
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `fixed`

```
             * NOTICE: If a max value in __vseblocks_possLens[] is
             * over 16, a code below needs to be fixed.
             * __vseblocks_...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `follows`

```
 *
 * The code below follows :
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
```

[↑ Back to docs](vsencoding_h_docs.md)

### `for`

```
/***
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
```

[↑ Back to docs](vsencoding_h_docs.md)

### `form`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `formed`

```
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
   * or larger numbers(pos...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `fourth`

```

    /* Permuting integers with a fourth 8-bit */
    B = ((*addr) >> VSEBLOCKS_LOGLEN) & (VSEBLOCKS_LOGS_LEN - 1);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `fprintf`

```
  if (SSSP == NULL || cost == NULL)
    fprintf(stderr, "Can't allocate memory\n");

```

[↑ Back to docs](vsencoding_h_docs.md)

### `friendly`

```
 * separatelly. Compression is slightly worse, but
 * the decompression is more cache-friendly.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `from`

```
/***
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
```

[↑ Back to docs](vsencoding_h_docs.md)

### `functions`

```

/* A set of unpacking functions */
static void __vseblocks_unpack1(uint32_t *out, const uint32_t *in, uint32_t bs);
```

[↑ Back to docs](vsencoding_h_docs.md)


## G

### `GCC`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `gain`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `gap`

```
          /*
           * FIXME: If the gaps of elements in possLens[] are
           * sparse, a process below is more efficient to hop
```

[↑ Back to docs](vsencoding_h_docs.md)

### `gaps`

```
          /*
           * FIXME: If the gaps of elements in possLens[] are
           * sparse, a process below is more efficient to hop
```

[↑ Back to docs](vsencoding_h_docs.md)

### `gcc`

```
  for (bs = (bs + 31U) / 32U; bs > 0; out += 32, in += 1,
      --bs) { // remove inf-loop gcc warning (ovflw-related)
    out[0] = in[0] >> 31;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `global`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `groups`

```

  /* Prepare arrays to store groups of elements */
  for (blocks[0] = 0, i = 1; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)


## H

### `here`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `hop`

```
           * FIXME: If the gaps of elements in possLens[] are
           * sparse, a process below is more efficient to hop
           * these gaps us...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `how`

```

  /* countBlocksLogs[i] says how many blocks uses i bits */
  for (i = 0; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)


## I

### `IntegerCODEC`

```
using FastPForLib::div_roundup;
using FastPForLib::IntegerCODEC;
using FastPForLib::asmbits;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Intra`

```

/* --- Intra functions below --- */

```

[↑ Back to docs](vsencoding_h_docs.md)

### `ifdef`

```

#ifdef USE_BOOST_SHAREDPTR
static VSEncodingPtr __vseblocks = VSEncodingPtr(
```

[↑ Back to docs](vsencoding_h_docs.md)

### `ifndef`

```

#ifndef VSENCODING_H_
#define VSENCODING_H_
```

[↑ Back to docs](vsencoding_h_docs.md)

### `ignored`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `include`

```

#include <exception>
#include "common.h"
```

[↑ Back to docs](vsencoding_h_docs.md)

### `inf`

```
    for (i = 0U; i < len;) {
      ++i; // rewrite to avoid possibly infinite loop warning
      mleft = (static_cast<int>(i - maxBlk) > 0) ? i - maxB...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `infinite`

```
    for (i = 0U; i < len;) {
      ++i; // rewrite to avoid possibly infinite loop warning
      mleft = (static_cast<int>(i - maxBlk) > 0) ? i - maxB...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `initialize`

```
  if (wt == NULL)
    fprintf(stderr, "Can't initialize a class\n");

```

[↑ Back to docs](vsencoding_h_docs.md)

### `initin`

```
#ifndef NDEBUG
  const uint32_t *const initin(in);
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `initout`

```
#ifndef NDEBUG
  const uint32_t *const initout(out);
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `inline`

```

inline BitsWriter::BitsWriter(uint32_t *out)
    : data(out), Fill(0), buffer(0), written(0) {}
```

[↑ Back to docs](vsencoding_h_docs.md)

### `inside`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `int`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `integer`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `integerencoding`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `integers`

```
  do {
    /* Permuting integers with a first 8-bit */
    B = (*addr) >> (VSEBLOCKS_LOGDESC * 3 + VSEBLOCKS_LOGLEN);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `interface`

```

/* A interface of unpacking functions above */
typedef void (*__vseblocks_unpacker)(uint32_t *out, const uint32_t *in,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `into`

```
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
```

[↑ Back to docs](vsencoding_h_docs.md)

### `isti`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](vsencoding_h_docs.md)

### `its`

```
using FastPForLib::IntegerCODEC;
using FastPForLib::asmbits;
using FastPForLib::NotEnoughStorage;
```

[↑ Back to docs](vsencoding_h_docs.md)


## J

### `just`

```
/***
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
```

[↑ Back to docs](vsencoding_h_docs.md)


## K

### `keeping`

```

  /* Write each bucket ... keeping byte alligment */
  for (i = 1; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)


## L

### `Lemire`

```
/***
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
```

[↑ Back to docs](vsencoding_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `large`

```
/*
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
```

[↑ Back to docs](vsencoding_h_docs.md)

### `larger`

```
/*
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
```

[↑ Back to docs](vsencoding_h_docs.md)

### `last`

```
     * Obtain the optimal partition starting
     * from the last block.
     */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `len`

```
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
   * or larger numbers(pos...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `lenghts`

```
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
   * or larger numbers(pos...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `length`

```
   * Compute the optimal sub-lists from lists.
   *      len: The length of the sequence of lists
   *      fixCost: The fix cost in bits that we pay ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `lens`

```
public:
  VSEncoding(uint32_t *lens, uint32_t *zlens, uint32_t size, bool cflag);

```

[↑ Back to docs](vsencoding_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `lin`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](vsencoding_h_docs.md)

### `linguin`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](vsencoding_h_docs.md)

### `list`

```
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programming,� in CIKM, 2010, pp.
 * ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `lists`

```
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programming,� in CIKM, 2010, pp.
 * ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `log`

```
   * This loop computes the cost of the optimal partition.
   * The computation of the max log in each block is done
   * by scanning. Probably we cou...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `logs`

```
  uint32_t j;
  uint32_t *logs;
  uint32_t numBlocks;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `loop`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `lout`

```
  const uint32_t *lin;
  uint32_t *lout;
  uint32_t csize;
```

[↑ Back to docs](vsencoding_h_docs.md)


## M

### `main`

```
   * by using RMQ data structures. We use this trivial
   * solution since construction time is not our main concern.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `many`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `mark`

```

// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `max`

```
  uint32_t poss_sz;
  uint32_t maxBlk;

```

[↑ Back to docs](vsencoding_h_docs.md)

### `memcpy`

```
inline void __vseblocks_copy16(const uint32_t *src, uint32_t *dest) {
  memcpy(dest, src, 16 * sizeof(uint32_t));
}
```

[↑ Back to docs](vsencoding_h_docs.md)

### `memory`

```
  if (SSSP == NULL || cost == NULL)
    fprintf(stderr, "Can't allocate memory\n");

```

[↑ Back to docs](vsencoding_h_docs.md)

### `memset`

```
inline void __vseblocks_zero32(uint32_t *dest) {
  memset(dest, 0, 32 * sizeof(uint32_t));
}
```

[↑ Back to docs](vsencoding_h_docs.md)

### `might`

```
  /*
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `minor`

```
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some minor cleaning up/optimization.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `mleft`

```
  {
    int mleft;
    int j;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `model`

```
 *
 * Note: This code is not what I would consider model C++ code.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `more`

```
 * separatelly. Compression is slightly worse, but
 * the decompression is more cache-friendly.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `movdqu`

```
#define __vseblocks_copy16(src, dest)                                          \
  __asm__ __volatile__("movdqu %4, %%xmm0\n\t"                       ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `must`

```
   *
   * Note: *out must be large enough to contain the compress.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)


## N

### `NDEBUG`

```
                                   uint32_t *out, size_t &nvalue) {
#ifndef NDEBUG
  const uint32_t *const initout(out);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `NOTICE`

```
      /*
             * NOTICE: If a max value in __vseblocks_possLens[] is
             * over 16, a code below needs to be fixed.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `NULL`

```

  if (posszLens != NULL && maxBlk < posszLens[poss_sz - 1])
    maxBlk = posszLens[poss_sz - 1];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `NotEnoughStorage`

```
using FastPForLib::asmbits;
using FastPForLib::NotEnoughStorage;

```

[↑ Back to docs](vsencoding_h_docs.md)

### `Note`

```
 *
 * Note: This code is not what I would consider model C++ code.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `name`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `namespace`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `nblk`

```
  int ntotal;
  uint32_t nblk;
  const uint32_t *addr;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `needed`

```
/***
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
```

[↑ Back to docs](vsencoding_h_docs.md)

### `needs`

```
             * NOTICE: If a max value in __vseblocks_possLens[] is
             * over 16, a code below needs to be fixed.
             * __vseblocks_...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `new`

```
  /* It will store the shortest path */
  SSSP = new int[len + 1];

```

[↑ Back to docs](vsencoding_h_docs.md)

### `next`

```
  {
    int next;

```

[↑ Back to docs](vsencoding_h_docs.md)

### `nodes`

```

  /* Compute number of nodes in the path */
  {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `not`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `noticed`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `ntotal`

```
  uint32_t maxB;
  uint32_t ntotal;
  uint32_t *part;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `number`

```
   * lenghts of blocks if they are formed by zeros(posszLens)
   * or larger numbers(possLens).
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `numbers`

```
   * lenghts of blocks if they are formed by zeros(posszLens)
   * or larger numbers(possLens).
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue);

```

[↑ Back to docs](vsencoding_h_docs.md)


## O

### `Obtain`

```
    /*
     * Obtain the optimal partition starting
     * from the last block.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `obtain`

```
   * The computation of the max log in each block is done
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structur...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `occs`

```

  /* Count number of occs of each log */
  for (i = 0; i < numBlocks; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `occurrences`

```

  /* For each logs write it and the number of its occurrences */
  for (i = 1; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `of`

```
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programming,� in CIKM, 2010, pp.
 * ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `ofblocks`

```
/*
 * There is asymmetry between possible lenghts ofblocks
 * if they are formed by zeros or larger numbers.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `one`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `optimal`

```
  /*
   * Compute the optimal sub-lists from lists.
   *      len: The length of the sequence of lists
```

[↑ Back to docs](vsencoding_h_docs.md)

### `optimization`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `optimizations`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `orignvalue`

```
  const uint32_t *const initout(out);
  const size_t orignvalue = nvalue;
  if ((*in) > orignvalue)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `our`

```
   * by using RMQ data structures. We use this trivial
   * solution since construction time is not our main concern.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `out`

```

  BitsWriter(uint32_t *out);
  void bit_flush();
```

[↑ Back to docs](vsencoding_h_docs.md)

### `over`

```
             * NOTICE: If a max value in __vseblocks_possLens[] is
             * over 16, a code below needs to be fixed.
             * __vseblocks_...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `overrun`

```
  if (initout + orignvalue < out)
    fprintf(stderr, "possible overrun\n");
  return ans;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `ovflw`

```
  for (bs = (bs + 31U) / 32U; bs > 0; out += 32, in += 1,
      --bs) { // remove inf-loop gcc warning (ovflw-related)
    out[0] = in[0] >> 31;
```

[↑ Back to docs](vsencoding_h_docs.md)


## P

### `Permute`

```

  /* Permute the elements based on their values of B */
  for (i = 0; i < numBlocks; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Permuting`

```
  do {
    /* Permuting integers with a first 8-bit */
    B = (*addr) >> (VSEBLOCKS_LOGDESC * 3 + VSEBLOCKS_LOGLEN);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Prepare`

```

  /* Prepare arrays to store groups of elements */
  for (blocks[0] = 0, i = 1; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Probably`

```
   * The computation of the max log in each block is done
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structur...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `parameter`

```
/*
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
```

[↑ Back to docs](vsencoding_h_docs.md)

### `part`

```
  uint32_t maxB;
  uint32_t *part;
  uint64_t curCost;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `partition`

```
  /*
   * This loop computes the cost of the optimal partition.
   * The computation of the max log in each block is done
```

[↑ Back to docs](vsencoding_h_docs.md)

### `path`

```

  /* It will store the shortest path */
  SSSP = new int[len + 1];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `pay`

```
   *      len: The length of the sequence of lists
   *      fixCost: The fix cost in bits that we pay for  each block
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `pblk`

```
  const uint32_t *addr;
  uint32_t *pblk[VSEBLOCKS_LOGS_LEN];
  uint32_t B;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `performances`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `points`

```
   * It assumes that values start form 0.
   *  - *in: points to the first d-gap to be encoded
   *  - *out: points to the first int that will countai...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `pop`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic pop
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `position`

```

  /* cost[i] will contain the cost of encoding up to i-th position */
  cost = new uint64_t[len + 1];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `poss_sz`

```
  uint32_t *posszLens;
  uint32_t poss_sz;
  uint32_t maxBlk;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `possible`

```
  /*
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `possibly`

```
    for (i = 0U; i < len;) {
      ++i; // rewrite to avoid possibly infinite loop warning
      mleft = (static_cast<int>(i - maxBlk) > 0) ? i - maxB...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `pragma`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `present`

```

  /* Write occs. zero is assumed to be present */
  wt->bit_writer(ntotal, 32);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `private`

```
class BitsWriter {
private:
  uint32_t *data;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `process`

```
           * FIXME: If the gaps of elements in possLens[] are
           * sparse, a process below is more efficient to hop
           * these gaps us...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `processed`

```
  /*
   * FIXME: We assume that a 32-bit block is processed in a loop here.
   * I might think some amount of 32-bit blocks are processed simutaneousl...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `programming`

```
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programming,� in CIKM, 2010, pp.
 * ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `public`

```

public:
  uint32_t written;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `purposes`

```
/***
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
```

[↑ Back to docs](vsencoding_h_docs.md)

### `put`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `pxor`

```
#define __vseblocks_zero32(dest)                                               \
  __asm__ __volatile__("pxor   %%xmm0, %%xmm0\n\t"                   ...
```

[↑ Back to docs](vsencoding_h_docs.md)


## R

### `RMQ`

```
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structures. We use this trivial
   * solution since construction t...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Ready`

```

  /* Ready to write */
  wt = new BitsWriter(out);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *    which was available ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `rather`

```
           * sparse, a process below is more efficient to hop
           * these gaps using the elements rather than
           * decrementing j.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `related`

```
  for (bs = (bs + 31U) / 32U; bs > 0; out += 32, in += 1,
      --bs) { // remove inf-loop gcc warning (ovflw-related)
    out[0] = in[0] >> 31;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `remove`

```
  for (bs = (bs + 31U) / 32U; bs > 0; out += 32, in += 1,
      --bs) { // remove inf-loop gcc warning (ovflw-related)
    out[0] = in[0] >> 31;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `res`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `return`

```
  if (Fill == 0)
    return;

```

[↑ Back to docs](vsencoding_h_docs.md)

### `returns`

```
   *  - *out: points to the first int that will countain the compress
   * It returns the compress size in number of int
   *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `rewrite`

```
    for (i = 0U; i < len;) {
      ++i; // rewrite to avoid possibly infinite loop warning
      mleft = (static_cast<int>(i - maxBlk) > 0) ? i - maxB...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `rossano`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *    which was available ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `runs`

```
          /*
           * Treat runs of 0 in a different way.
           * They could form larger blocks!
```

[↑ Back to docs](vsencoding_h_docs.md)

### `runtime_error`

```
      delete[] cost;
      throw std::runtime_error("Can't allocate memory");
    }
```

[↑ Back to docs](vsencoding_h_docs.md)


## S

### `SSSP`

```
                                           uint32_t fixCost, uint32_t &pSize) {
  int *SSSP;
  uint32_t i;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Save`

```
    for (j = part[i]; j < part[i + 1]; j++) {
      /* Save current element in its bucket */
      blocks[__vseblocks_codeLogs[maxB]][blockCur[__vsebl...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Silvestri`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](vsencoding_h_docs.md)

### `s_at_gmail`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](vsencoding_h_docs.md)

### `safe`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `says`

```

  /* countBlocksLogs[i] says how many blocks uses i bits */
  for (i = 0; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `scanning`

```
   * The computation of the max log in each block is done
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structur...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `second`

```

    /* Permuting integers with a second 8-bit */
    B = ((*addr) >> (VSEBLOCKS_LOGDESC * 2 + VSEBLOCKS_LOGLEN)) &
```

[↑ Back to docs](vsencoding_h_docs.md)

### `separatelly`

```
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
 * the decompression is more cache-friendly.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `seq`

```
   * Compute the optimal sub-lists from lists.
   *      len: The length of the sequence of lists
   *      fixCost: The fix cost in bits that we pay ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `sequence`

```
   * Compute the optimal sub-lists from lists.
   *      len: The length of the sequence of lists
   *      fixCost: The fix cost in bits that we pay ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `set`

```
inline void __vseblocks_zero32(uint32_t *dest) {
  memset(dest, 0, 32 * sizeof(uint32_t));
}
```

[↑ Back to docs](vsencoding_h_docs.md)

### `shortest`

```

  /* It will store the shortest path */
  SSSP = new int[len + 1];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `silvestri_at_isti`

```
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano....
```

[↑ Back to docs](vsencoding_h_docs.md)

### `simutaneously`

```
   * FIXME: We assume that a 32-bit block is processed in a loop here.
   * I might think some amount of 32-bit blocks are processed simutaneously.
  ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `since`

```
   * by using RMQ data structures. We use this trivial
   * solution since construction time is not our main concern.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `size`

```
public:
  VSEncoding(uint32_t *lens, uint32_t *zlens, uint32_t size, bool cflag);

```

[↑ Back to docs](vsencoding_h_docs.md)

### `size_t`

```
   */
  void encodeArray(const uint32_t *in, const size_t len, uint32_t *out,
                   size_t &nvalue);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `sizeof`

```
inline void __vseblocks_copy16(const uint32_t *src, uint32_t *dest) {
  memcpy(dest, src, 16 * sizeof(uint32_t));
}
```

[↑ Back to docs](vsencoding_h_docs.md)

### `slightly`

```
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
 * the decompression is more cache-friendly.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `small`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `solution`

```
   * The computation of the max log in each block is done
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structur...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `some`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `somewhat`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `sparse`

```
           * FIXME: If the gaps of elements in possLens[] are
           * sparse, a process below is more efficient to hop
           * these gaps us...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `speed`

```
 * My minor changes did not affect performances in my tests, in fact,
 * I noticed a small gain in decompression speed in one test.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `split`

```
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
```

[↑ Back to docs](vsencoding_h_docs.md)

### `src`

```
#if defined(_MSC_VER) || (defined(__GNUC__) && defined(__aarch64__))
inline void __vseblocks_copy16(const uint32_t *src, uint32_t *dest) {
  memcpy(de...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `start`

```
    /*
     * Obtain the optimal partition starting
     * from the last block.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `starting`

```
    /*
     * Obtain the optimal partition starting
     * from the last block.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `static`

```
    buffer <<= 64 - Fill;
    *data++ = static_cast<uint32_t>(buffer >> 32);
    *data++ = buffer & ((1ULL << 32) - 1);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `static_cast`

```
    buffer <<= 64 - Fill;
    *data++ = static_cast<uint32_t>(buffer >> 32);
    *data++ = buffer & ((1ULL << 32) - 1);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `std`

```
  if (SSSP == NULL || cost == NULL)
    fprintf(stderr, "Can't allocate memory\n");

```

[↑ Back to docs](vsencoding_h_docs.md)

### `stderr`

```
  if (SSSP == NULL || cost == NULL)
    fprintf(stderr, "Can't allocate memory\n");

```

[↑ Back to docs](vsencoding_h_docs.md)

### `store`

```

  /* It will store the shortest path */
  SSSP = new int[len + 1];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `string`

```
                           uint32_t *aux);
  std::string name() const { return "VSEncoding"; }

```

[↑ Back to docs](vsencoding_h_docs.md)

### `structures`

```
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structures. We use this trivial
   * solution since construction t...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `sub`

```
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
```

[↑ Back to docs](vsencoding_h_docs.md)

### `subblocks`

```
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
```

[↑ Back to docs](vsencoding_h_docs.md)

### `sum`

```
  /*
   * It assumes that values start form 0.
   *  - *in: points to the first d-gap to be encoded
```

[↑ Back to docs](vsencoding_h_docs.md)


## T

### `TAIL_MERGIN`

```
  enum {
    TAIL_MERGIN = 2048, // was 128 but I want to be safe (D. Lemire)
    VSEBLOCKS_LOGLEN = 4,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Takeshi`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](vsencoding_h_docs.md)

### `The`

```
 *
 * The code below follows :
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
```

[↑ Back to docs](vsencoding_h_docs.md)

### `There`

```
/*
 * There is asymmetry between possible lenghts ofblocks
 * if they are formed by zeros or larger numbers.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `They`

```
           * Treat runs of 0 in a different way.
           * They could form larger blocks!
           */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Treat`

```
          /*
           * Treat runs of 0 in a different way.
           * They could form larger blocks!
```

[↑ Back to docs](vsencoding_h_docs.md)

### `test`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `tests`

```
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
 * I not...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `than`

```
           * sparse, a process below is more efficient to hop
           * these gaps using the elements rather than
           * decrementing j.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `that`

```
/*
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
```

[↑ Back to docs](vsencoding_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `their`

```

  /* Permute the elements based on their values of B */
  for (i = 0; i < numBlocks; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `then`

```
/*
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
```

[↑ Back to docs](vsencoding_h_docs.md)

### `there`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `these`

```

// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `they`

```
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
   * or larger numbers(pos...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `think`

```
   * FIXME: We assume that a 32-bit block is processed in a loop here.
   * I might think some amount of 32-bit blocks are processed simutaneously.
  ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `third`

```

    /* Permuting integers with a third 8-bit */
    B = ((*addr) >> (VSEBLOCKS_LOGDESC + VSEBLOCKS_LOGLEN)) &
```

[↑ Back to docs](vsencoding_h_docs.md)

### `this`

```
/*
 * If a list is larger that this parameter, then
 * it is split into subblocks that are compressed
```

[↑ Back to docs](vsencoding_h_docs.md)

### `throw`

```
      delete[] cost;
      throw std::runtime_error("Can't allocate memory");
    }
```

[↑ Back to docs](vsencoding_h_docs.md)

### `time`

```
   * by using RMQ data structures. We use this trivial
   * solution since construction time is not our main concern.
   */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `to_string`

```
  ASSERT(nvalue + initout == lout,
    std::to_string(lout - initout) + " " + std::to_string(nvalue) + " " + std::to_string(csize));
}
```

[↑ Back to docs](vsencoding_h_docs.md)

### `took`

```
/***
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
```

[↑ Back to docs](vsencoding_h_docs.md)

### `trivial`

```
   * by scanning. Probably we could obtain a faster solution
   * by using RMQ data structures. We use this trivial
   * solution since construction t...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `typedef`

```
/* A interface of unpacking functions above */
typedef void (*__vseblocks_unpacker)(uint32_t *out, const uint32_t *in,
                               ...
```

[↑ Back to docs](vsencoding_h_docs.md)


## U

### `USE_BOOST_SHAREDPTR`

```

#ifdef USE_BOOST_SHAREDPTR
static VSEncodingPtr __vseblocks = VSEncodingPtr(
```

[↑ Back to docs](vsencoding_h_docs.md)

### `uint32_t`

```
private:
  uint32_t *data;
  uint32_t Fill;
```

[↑ Back to docs](vsencoding_h_docs.md)

### `uint64_t`

```
  uint32_t Fill;
  uint64_t buffer;

```

[↑ Back to docs](vsencoding_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `unpacking`

```

/* A set of unpacking functions */
static void __vseblocks_unpack1(uint32_t *out, const uint32_t *in, uint32_t bs);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `use`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `uses`

```

  /* countBlocksLogs[i] says how many blocks uses i bits */
  for (i = 0; i < VSEBLOCKS_LOGS_LEN; i++) {
```

[↑ Back to docs](vsencoding_h_docs.md)

### `using`

```
// better to explicitly mark these dependencies
using FastPForLib::div_roundup;
using FastPForLib::IntegerCODEC;
```

[↑ Back to docs](vsencoding_h_docs.md)


## V

### `VSEBLOCKS_LENS_LEN`

```
    VSEBLOCKS_LOGDESC = (VSEBLOCKS_LOGLEN + VSEBLOCKS_LOGLOG),
    VSEBLOCKS_LENS_LEN = (1 << VSEBLOCKS_LOGLEN),
    VSEBLOCKS_LOGS_LEN = (1 << VSEBLO...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSEBLOCKS_LOGDESC`

```
    VSEBLOCKS_LOGLOG = 4,
    VSEBLOCKS_LOGDESC = (VSEBLOCKS_LOGLEN + VSEBLOCKS_LOGLOG),
    VSEBLOCKS_LENS_LEN = (1 << VSEBLOCKS_LOGLEN),
```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSEBLOCKS_LOGLEN`

```
    TAIL_MERGIN = 2048, // was 128 but I want to be safe (D. Lemire)
    VSEBLOCKS_LOGLEN = 4,
    VSEBLOCKS_LOGLOG = 4,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSEBLOCKS_LOGLOG`

```
    VSEBLOCKS_LOGLEN = 4,
    VSEBLOCKS_LOGLOG = 4,
    VSEBLOCKS_LOGDESC = (VSEBLOCKS_LOGLEN + VSEBLOCKS_LOGLOG),
```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSEBLOCKS_LOGS_LEN`

```
    VSEBLOCKS_LENS_LEN = (1 << VSEBLOCKS_LOGLEN),
    VSEBLOCKS_LOGS_LEN = (1 << VSEBLOCKS_LOGLOG)
  };
```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSENCODING_BLOCKSZ`

```
 */
//#define VSENCODING_BLOCKSZ      65536U

```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSENCODING_H_`

```

#ifndef VSENCODING_H_
#define VSENCODING_H_
```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSEncoding`

```
 * The code below follows :
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programm...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSEncodingBlocks`

```

class VSEncodingBlocks : public IntegerCODEC {
public:
```

[↑ Back to docs](vsencoding_h_docs.md)

### `VSEncodingPtr`

```
#ifdef USE_BOOST_SHAREDPTR
static VSEncodingPtr __vseblocks = VSEncodingPtr(
    new VSEncoding(&__vseblocks_possLens[0], &__vseblocks_posszLens[0],
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Venturini`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *    which was available ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `value`

```

  void bit_writer(uint32_t value, uint32_t bits);
};
```

[↑ Back to docs](vsencoding_h_docs.md)

### `values`

```
  /*
   * It assumes that values start form 0.
   *  - *in: points to the first d-gap to be encoded
```

[↑ Back to docs](vsencoding_h_docs.md)

### `variables`

```
 *
 * I put it inside a namespace because there are many global variables.
 * My minor changes did not affect performances in my tests, in fact,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `vector`

```

  std::vector<uint32_t> __tmp; // = new uint32_t[VSENCODING_BLOCKSZ * 2 +
                               // VSEncodingBlocks::TAIL_MERGIN];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `venturini_at_isti`

```
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *    which was available ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `via`

```
 * F. Silvestri and R. Venturini, �VSEncoding: efficient coding and fast
 * decoding of integer lists via dynamic programming,� in CIKM, 2010, pp.
 * ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `void`

```
  BitsWriter(uint32_t *out);
  void bit_flush();

```

[↑ Back to docs](vsencoding_h_docs.md)

### `vsencoding`

```

namespace vsencoding {

```

[↑ Back to docs](vsencoding_h_docs.md)


## W

### `Write`

```

class BitsWriter {
private:
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Writes`

```

    /* Writes the value of B and K */
    wt->bit_writer(__vseblocks_codeLogs[maxB], VSEBLOCKS_LOGLOG);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `Wunsafe`

```
#if !defined(__clang__) && !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC diagnostic ignored "-Wunsafe-loop-optimizations"
#endif
```

[↑ Back to docs](vsencoding_h_docs.md)

### `want`

```
  enum {
    TAIL_MERGIN = 2048, // was 128 but I want to be safe (D. Lemire)
    VSEBLOCKS_LOGLEN = 4,
```

[↑ Back to docs](vsencoding_h_docs.md)

### `warning`

```
    for (i = 0U; i < len;) {
      ++i; // rewrite to avoid possibly infinite loop warning
      mleft = (static_cast<int>(i - maxBlk) > 0) ? i - maxB...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `was`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *    which was available under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `way`

```
          /*
           * Treat runs of 0 in a different way.
           * They could form larger blocks!
```

[↑ Back to docs](vsencoding_h_docs.md)

### `what`

```
 * D. Lemire: for my purposes, I just took the code I needed from
 * http://integerencoding.isti.cnr.it/ after adapting the API somewhat
 * and some m...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `which`

```
 *      Rossano Venturini <rossano.venturini_at_isti.cnr.it>
 *    which was available under the Apache License, Version 2.0.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)

### `while`

```

    while (next != 0) {
      next = SSSP[next];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `will`

```

  /* It will store the shortest path */
  SSSP = new int[len + 1];
```

[↑ Back to docs](vsencoding_h_docs.md)

### `with`

```
  do {
    /* Permuting integers with a first 8-bit */
    B = (*addr) >> (VSEBLOCKS_LOGDESC * 3 + VSEBLOCKS_LOGLEN);
```

[↑ Back to docs](vsencoding_h_docs.md)

### `word`

```

    /* Align to next word */
    if (countBlocksLogs[i] > 0)
```

[↑ Back to docs](vsencoding_h_docs.md)

### `worse`

```
 * it is split into subblocks that are compressed
 * separatelly. Compression is slightly worse, but
 * the decompression is more cache-friendly.
```

[↑ Back to docs](vsencoding_h_docs.md)

### `would`

```
 *
 * Note: This code is not what I would consider model C++ code.
 *
```

[↑ Back to docs](vsencoding_h_docs.md)

### `write`

```

  void bit_writer(uint32_t value, uint32_t bits);
};
```

[↑ Back to docs](vsencoding_h_docs.md)

### `written`

```
public:
  uint32_t written;

```

[↑ Back to docs](vsencoding_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 */
```

[↑ Back to docs](vsencoding_h_docs.md)


## X

### `xmm0`

```
#define __vseblocks_copy16(src, dest)                                          \
  __asm__ __volatile__("movdqu %4, %%xmm0\n\t"                       ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `xmm1`

```
  __asm__ __volatile__("movdqu %4, %%xmm0\n\t"                                 \
                       "movdqu %5, %%xmm1\n\t"                       ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `xmm2`

```
                       "movdqu %5, %%xmm1\n\t"                                 \
                       "movdqu %6, %%xmm2\n\t"                       ...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `xmm3`

```
                       "movdqu %6, %%xmm2\n\t"                                 \
                       "movdqu %7, %%xmm3\n\t"                       ...
```

[↑ Back to docs](vsencoding_h_docs.md)


## Y

### `Yamamuro`

```
/*  Based on code by
 *      Takeshi Yamamuro <linguin.m.s_at_gmail.com>
 *      Fabrizio Silvestri <fabrizio.silvestri_at_isti.cnr.it>
```

[↑ Back to docs](vsencoding_h_docs.md)


## Z

### `zero`

```
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
   * or larger numbers(pos...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `zeros`

```
   * In some cases, there might be asymmetry between possible
   * lenghts of blocks if they are formed by zeros(posszLens)
   * or larger numbers(pos...
```

[↑ Back to docs](vsencoding_h_docs.md)

### `zlens`

```
public:
  VSEncoding(uint32_t *lens, uint32_t *zlens, uint32_t size, bool cflag);

```

[↑ Back to docs](vsencoding_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
