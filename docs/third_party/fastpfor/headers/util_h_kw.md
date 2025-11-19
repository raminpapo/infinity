# Keywords Index: util.h

**Source:** `third_party/fastpfor/headers/util.h`
**Total Keywords:** 266

---


## A

### `ASSERT`

```
#ifndef NDEBUG
#define ASSERT(condition, message) /* message is an std::string */  \
  do {                                                           ...
```

[↑ Back to docs](util_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](util_h_docs.md)

### `Assertion`

```
    if (!(condition)) {                                             \
      fprintf(stderr, "Assertion `%s` failed in %s line %d : %s\n", \
        #c...
```

[↑ Back to docs](util_h_docs.md)

### `accumulator`

```
                                       const iterator &end) {
  uint32_t accumulator = 0;
  for (iterator k = begin; k != end; ++k) {
```

[↑ Back to docs](util_h_docs.md)

### `actually`

```
// the first two or three values together (danger, what if you OR
// more than you'd actually use?)
// alternative heuristic is to start with however ...
```

[↑ Back to docs](util_h_docs.md)

### `also`

```
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic should be to start with however many
// bits are required for the first n...
```

[↑ Back to docs](util_h_docs.md)

### `alternative`

```
// more than you'd actually use?)
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Ye...
```

[↑ Back to docs](util_h_docs.md)

### `and`

```
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
 */
```

[↑ Back to docs](util_h_docs.md)

### `answer`

```
  }
  unsigned long answer;
  _BitScanReverse(&answer, v);
```

[↑ Back to docs](util_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](util_h_docs.md)

### `are`

```
template <class container>
container diffs(const container &in, const bool aredistinct) {
  container out;
```

[↑ Back to docs](util_h_docs.md)

### `aredistinct`

```
template <class container>
container diffs(const container &in, const bool aredistinct) {
  container out;
```

[↑ Back to docs](util_h_docs.md)

### `asmbits`

```

__attribute__((const)) inline uint32_t asmbits(const uint32_t v) {
#ifdef _MSC_VER
```

[↑ Back to docs](util_h_docs.md)

### `assert`

```
int greedy_bit_size_lookahead(const iterator &begin, const iterator &end) {
  //  assert(end- begin <= b);
  std::vector<t> prefixOrBuffer(end -
```

[↑ Back to docs](util_h_docs.md)

### `assume`

```

// assume the previous bit size is close to the required bit size
template <int b, class t, class iterator>
```

[↑ Back to docs](util_h_docs.md)

### `avoid`

```
  } else {
    // same thing with careful checks to avoid reading past end of buffer
    uint32_t endIdx = b / previous_size;
```

[↑ Back to docs](util_h_docs.md)


## B

### `BitWidthHistoGram`

```

class BitWidthHistoGram {
public:
```

[↑ Back to docs](util_h_docs.md)

### `basically`

```

// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
```

[↑ Back to docs](util_h_docs.md)

### `begin`

```
template <class iterator>
__attribute__((pure)) uint32_t maxbits(const iterator &begin,
                                       const iterator &end) {
```

[↑ Back to docs](util_h_docs.md)

### `bigger`

```
    if (maxbits(begin, begin + (b / previous_size)) > previous_size) {
      // previous_size is too small; go until you find something bigger that
  ...
```

[↑ Back to docs](util_h_docs.md)

### `binary_function`

```
// template<class t>
// struct bitwise_or : public binary_function<t, t, t> {
// t operator()(t x, t y) { return x|y; }
```

[↑ Back to docs](util_h_docs.md)

### `bit`

```

template <class T> __attribute__((const)) T *padTo32bits(T *inbyte) {
  return reinterpret_cast<T *>((reinterpret_cast<uintptr_t>(inbyte) + 3) & ~3);
```

[↑ Back to docs](util_h_docs.md)

### `bits`

```

template <class T> __attribute__((const)) T *padTo32bits(T *inbyte) {
  return reinterpret_cast<T *>((reinterpret_cast<uintptr_t>(inbyte) + 3) & ~3);
```

[↑ Back to docs](util_h_docs.md)

### `bitwise`

```
// template<class t>
// struct bitwise_or : public binary_function<t, t, t> {
// t operator()(t x, t y) { return x|y; }
```

[↑ Back to docs](util_h_docs.md)

### `bitwise_or`

```
// template<class t>
// struct bitwise_or : public binary_function<t, t, t> {
// t operator()(t x, t y) { return x|y; }
```

[↑ Back to docs](util_h_docs.md)

### `bool`

```
template <class T>
__attribute__((const)) bool needPaddingTo32Bits(const T *inbyte) {
  return (reinterpret_cast<uintptr_t>(inbyte) & 3) != 0;
```

[↑ Back to docs](util_h_docs.md)

### `bound`

```
           i < previous_size + 32 /* was nothing */;
           ++i) // upper bound is only to encourage compiler to unroll
        if (maxbits(begin,...
```

[↑ Back to docs](util_h_docs.md)

### `break`

```
        if (i == 0)
          break; // This funkiness is to encourage unrolling.
        if (maxbits(begin, begin + (b / i)) > i)
```

[↑ Back to docs](util_h_docs.md)

### `bsr`

```
  uint32_t answer;
  __asm__("bsr %1, %0;" : "=r"(answer) : "r"(v));
  return answer + 1;
```

[↑ Back to docs](util_h_docs.md)

### `buffer`

```
  std::vector<t> prefixOrBuffer(end -
                                begin); // consider a  preallocated buffer...

```

[↑ Back to docs](util_h_docs.md)

### `but`

```
 */
constexpr __attribute__((const)) uint32_t gcd(uint32_t x, uint32_t y) {
  return (x % y) == 0 ? y : gcd(y, x % y);
```

[↑ Back to docs](util_h_docs.md)


## C

### `Computes`

```
/**
 * Computes the greatest common divisor
 */
```

[↑ Back to docs](util_h_docs.md)

### `c_str`

```
      fprintf(stderr, "Assertion `%s` failed in %s line %d : %s\n", \
        #condition, __FILE__, __LINE__, (message).c_str());         \
      std:...
```

[↑ Back to docs](util_h_docs.md)

### `can`

```
  unsigned long answer;
  _BitScanReverse(&answer, v);
  return answer + 1;
```

[↑ Back to docs](util_h_docs.md)

### `cannot`

```
        return i;
    // assert(false); // cannot get here unless 32+ bits required
    return -1;
```

[↑ Back to docs](util_h_docs.md)

### `careful`

```
  } else {
    // same thing with careful checks to avoid reading past end of buffer
    uint32_t endIdx = b / previous_size;
```

[↑ Back to docs](util_h_docs.md)

### `case`

```
  if (end - begin ==
      b) { // expected case, to help out compiler.  Should be unrolled
    for (int i = 1; i < 31; ++i)
```

[↑ Back to docs](util_h_docs.md)

### `change`

```
  partial_sum(begin, end, prefixOrBuffer.begin(),
              [](t x, t y) { return x | y; } // change dl's + to |
              // bitwise_or<t>()
```

[↑ Back to docs](util_h_docs.md)

### `checkifdivisibleby`

```

inline void checkifdivisibleby(size_t a, uint32_t x) {
  if (!divisibleby(a, x)) {
```

[↑ Back to docs](util_h_docs.md)

### `checks`

```
  } else {
    // same thing with careful checks to avoid reading past end of buffer
    uint32_t endIdx = b / previous_size;
```

[↑ Back to docs](util_h_docs.md)

### `class`

```

template <class T> __attribute__((const)) T *padTo32bits(T *inbyte) {
  return reinterpret_cast<T *>((reinterpret_cast<uintptr_t>(inbyte) + 3) & ~3);
```

[↑ Back to docs](util_h_docs.md)

### `close`

```

// assume the previous bit size is close to the required bit size
template <int b, class t, class iterator>
```

[↑ Back to docs](util_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](util_h_docs.md)

### `com`

```
#define UTIL_H_
#include "common.h"

```

[↑ Back to docs](util_h_docs.md)

### `common`

```
#define UTIL_H_
#include "common.h"

```

[↑ Back to docs](util_h_docs.md)

### `compiler`

```
  if (end - begin ==
      b) { // expected case, to help out compiler.  Should be unrolled
    for (int i = 1; i < 31; ++i)
```

[↑ Back to docs](util_h_docs.md)

### `computation`

```

// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
```

[↑ Back to docs](util_h_docs.md)

### `compute`

```
/**
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
```

[↑ Back to docs](util_h_docs.md)

### `condition`

```
#ifndef NDEBUG
#define ASSERT(condition, message) /* message is an std::string */  \
  do {                                                           ...
```

[↑ Back to docs](util_h_docs.md)

### `consider`

```
  std::vector<t> prefixOrBuffer(end -
                                begin); // consider a  preallocated buffer...

```

[↑ Back to docs](util_h_docs.md)

### `const`

```
 */
constexpr __attribute__((const)) uint32_t gcd(uint32_t x, uint32_t y) {
  return (x % y) == 0 ? y : gcd(y, x % y);
```

[↑ Back to docs](util_h_docs.md)

### `constexpr`

```
 */
constexpr __attribute__((const)) uint32_t gcd(uint32_t x, uint32_t y) {
  return (x % y) == 0 ? y : gcd(y, x % y);
```

[↑ Back to docs](util_h_docs.md)

### `constexprbits`

```
#ifndef _MSC_VER
__attribute__((const)) constexpr uint32_t constexprbits(uint32_t v) {
  return v >= (1U << 15)
```

[↑ Back to docs](util_h_docs.md)

### `container`

```
 */
template <class container>
container diffs(const container &in, const bool aredistinct) {
```

[↑ Back to docs](util_h_docs.md)

### `convenience`

```
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
 */
```

[↑ Back to docs](util_h_docs.md)

### `could`

```
    return -1;
  } else { // general case, maybe less data than we could pack with 1-bit fields
    for (int i = 1; i < 31; ++i) {
```

[↑ Back to docs](util_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
```

[↑ Back to docs](util_h_docs.md)

### `danger`

```
// bits are required for the first number in the sequence.  Or OR
// the first two or three values together (danger, what if you OR
// more than you'd...
```

[↑ Back to docs](util_h_docs.md)

### `data`

```
    return -1;
  } else { // general case, maybe less data than we could pack with 1-bit fields
    for (int i = 1; i < 31; ++i) {
```

[↑ Back to docs](util_h_docs.md)

### `define`

```
#ifndef UTIL_H_
#define UTIL_H_
#include "common.h"
```

[↑ Back to docs](util_h_docs.md)

### `defined`

```
  #endif
#elif defined(__aarch64__)
    return 64 - __builtin_clzll(v);
```

[↑ Back to docs](util_h_docs.md)

### `deltas`

```
/**
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
```

[↑ Back to docs](util_h_docs.md)

### `diffs`

```
template <class container>
container diffs(const container &in, const bool aredistinct) {
  container out;
```

[↑ Back to docs](util_h_docs.md)

### `display`

```

  void display(std::string prefix = "") {
    double sum = 0;
```

[↑ Back to docs](util_h_docs.md)

### `div_roundup`

```

constexpr uint32_t div_roundup(uint32_t v, uint32_t divisor) {
  return (v + (divisor - 1)) / divisor;
```

[↑ Back to docs](util_h_docs.md)

### `divisible`

```

__attribute__((const)) inline bool divisibleby(size_t a, uint32_t x) {
  return (a % x == 0);
```

[↑ Back to docs](util_h_docs.md)

### `divisibleby`

```

__attribute__((const)) inline bool divisibleby(size_t a, uint32_t x) {
  return (a % x == 0);
```

[↑ Back to docs](util_h_docs.md)

### `divisor`

```
/**
 * Computes the greatest common divisor
 */
```

[↑ Back to docs](util_h_docs.md)

### `double`

```
public:
  std::vector<double> histo;
  BitWidthHistoGram() : histo(33, 0) {}
```

[↑ Back to docs](util_h_docs.md)

### `downward`

```
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Yes: start sequential scan downward....
```

[↑ Back to docs](util_h_docs.md)


## E

### `EXIT_FAILURE`

```
        #condition, __FILE__, __LINE__, (message).c_str());         \
      std::exit(EXIT_FAILURE);                                      \
    }     ...
```

[↑ Back to docs](util_h_docs.md)

### `either`

```
      }
      return i + 1; // either i=0 and we return 1....or i is the first too-small
                    // size
```

[↑ Back to docs](util_h_docs.md)

### `elif`

```
  #endif
#elif defined(__aarch64__)
    return 64 - __builtin_clzll(v);
```

[↑ Back to docs](util_h_docs.md)

### `else`

```
  } while (false)
#else
#define ASSERT(condition, message)                                  \
```

[↑ Back to docs](util_h_docs.md)

### `empty`

```
  container out;
  if (in.empty())
    return out;
```

[↑ Back to docs](util_h_docs.md)

### `encoding`

```
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Yes: start sequential scan downward....
```

[↑ Back to docs](util_h_docs.md)

### `encourage`

```
           i < previous_size + 32 /* was nothing */;
           ++i) // upper bound is only to encourage compiler to unroll
        if (maxbits(begin,...
```

[↑ Back to docs](util_h_docs.md)

### `end`

```
#define USE_O_DIRECT
#endif

```

[↑ Back to docs](util_h_docs.md)

### `endif`

```
#define USE_O_DIRECT
#endif

```

[↑ Back to docs](util_h_docs.md)

### `enum`

```
template <int N> struct exprbits {
  enum { value = 1 + exprbits<(N >> 1)>::value };
};
```

[↑ Back to docs](util_h_docs.md)

### `equivalent`

```
// taken from
// http://stackoverflow.com/questions/355967/how-to-use-msvc-intrinsics-to-get-the-equivalent-of-this-gcc-code
inline uint32_t __builtin...
```

[↑ Back to docs](util_h_docs.md)

### `exit`

```
        #condition, __FILE__, __LINE__, (message).c_str());         \
      std::exit(EXIT_FAILURE);                                      \
    }     ...
```

[↑ Back to docs](util_h_docs.md)

### `expected`

```
  if (end - begin ==
      b) { // expected case, to help out compiler.  Should be unrolled
    for (int i = 1; i < 31; ++i)
```

[↑ Back to docs](util_h_docs.md)

### `exprbits`

```
#ifndef _MSC_VER
__attribute__((const)) constexpr uint32_t constexprbits(uint32_t v) {
  return v >= (1U << 15)
```

[↑ Back to docs](util_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](util_h_docs.md)

### `failed`

```
    if (!(condition)) {                                             \
      fprintf(stderr, "Assertion `%s` failed in %s line %d : %s\n", \
        #c...
```

[↑ Back to docs](util_h_docs.md)

### `false`

```
    }                                                               \
  } while (false)
#else
```

[↑ Back to docs](util_h_docs.md)

### `fields`

```
    return -1;
  } else { // general case, maybe less data than we could pack with 1-bit fields
    for (int i = 1; i < 31; ++i) {
```

[↑ Back to docs](util_h_docs.md)

### `find`

```
    if (maxbits(begin, begin + (b / previous_size)) > previous_size) {
      // previous_size is too small; go until you find something bigger that
  ...
```

[↑ Back to docs](util_h_docs.md)

### `first`

```
// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
// at b/2, the third l...
```

[↑ Back to docs](util_h_docs.md)

### `for`

```
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
 */
```

[↑ Back to docs](util_h_docs.md)

### `fprintf`

```
    if (!(condition)) {                                             \
      fprintf(stderr, "Assertion `%s` failed in %s line %d : %s\n", \
        #c...
```

[↑ Back to docs](util_h_docs.md)

### `from`

```
//#define STATS
// taken from stackoverflow
#ifndef NDEBUG
```

[↑ Back to docs](util_h_docs.md)

### `function`

```
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
 */
```

[↑ Back to docs](util_h_docs.md)

### `funkiness`

```
        if (i == 0)
          break; // This funkiness is to encourage unrolling.
        if (maxbits(begin, begin + (b / i)) > i)
```

[↑ Back to docs](util_h_docs.md)


## G

### `gap`

```
      assert(rawdata[i + 1] > rawdata[i]);
      uint32_t gap = rawdata[i + 1] - rawdata[i] - 1;
      assert(gap < rawdata[i + 1]);
```

[↑ Back to docs](util_h_docs.md)

### `gcc`

```

__attribute__((const)) inline uint32_t gccbits(const uint32_t v) {
#ifdef _MSC_VER
```

[↑ Back to docs](util_h_docs.md)

### `gccbits`

```

__attribute__((const)) inline uint32_t gccbits(const uint32_t v) {
#ifdef _MSC_VER
```

[↑ Back to docs](util_h_docs.md)

### `gcd`

```
 */
constexpr __attribute__((const)) uint32_t gcd(uint32_t x, uint32_t y) {
  return (x % y) == 0 ? y : gcd(y, x % y);
```

[↑ Back to docs](util_h_docs.md)

### `general`

```
    return -1;
  } else { // general case, maybe less data than we could pack with 1-bit fields
    for (int i = 1; i < 31; ++i) {
```

[↑ Back to docs](util_h_docs.md)

### `get`

```
// taken from
// http://stackoverflow.com/questions/355967/how-to-use-msvc-intrinsics-to-get-the-equivalent-of-this-gcc-code
inline uint32_t __builtin...
```

[↑ Back to docs](util_h_docs.md)

### `greatest`

```
/**
 * Computes the greatest common divisor
 */
```

[↑ Back to docs](util_h_docs.md)

### `greedy_bit_size_lookahead`

```
template <int b, class t, class iterator>
int greedy_bit_size_lookahead(const iterator &begin, const iterator &end) {
  //  assert(end- begin <= b);
```

[↑ Back to docs](util_h_docs.md)


## H

### `harmonic`

```
// Since the first scan looks at b input words, the second looks
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is pro...
```

[↑ Back to docs](util_h_docs.md)

### `help`

```
  if (end - begin ==
      b) { // expected case, to help out compiler.  Should be unrolled
    for (int i = 1; i < 31; ++i)
```

[↑ Back to docs](util_h_docs.md)

### `here`

```
        return i;
    // assert(false); // cannot get here unless 32+ bits required
    return -1;
```

[↑ Back to docs](util_h_docs.md)

### `heuristic`

```
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic should be to start with however many
// bits are required for the first n...
```

[↑ Back to docs](util_h_docs.md)

### `histo`

```
public:
  std::vector<double> histo;
  BitWidthHistoGram() : histo(33, 0) {}
```

[↑ Back to docs](util_h_docs.md)

### `how`

```
// taken from
// http://stackoverflow.com/questions/355967/how-to-use-msvc-intrinsics-to-get-the-equivalent-of-this-gcc-code
inline uint32_t __builtin...
```

[↑ Back to docs](util_h_docs.md)

### `however`

```
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic should be to start with however many
// bits are required for the first n...
```

[↑ Back to docs](util_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](util_h_docs.md)


## I

### `if`

```

#ifndef UTIL_H_
#define UTIL_H_
```

[↑ Back to docs](util_h_docs.md)

### `ifdef`

```

#ifdef __linux__
#define USE_O_DIRECT
```

[↑ Back to docs](util_h_docs.md)

### `ifndef`

```

#ifndef UTIL_H_
#define UTIL_H_
```

[↑ Back to docs](util_h_docs.md)

### `impossible`

```
          return i;
      return -1; // impossible
    } else { // previous_size works, but perhaps we can find something smaller
```

[↑ Back to docs](util_h_docs.md)

### `inbyte`

```

template <class T> __attribute__((const)) T *padTo32bits(T *inbyte) {
  return reinterpret_cast<T *>((reinterpret_cast<uintptr_t>(inbyte) + 3) & ~3);
```

[↑ Back to docs](util_h_docs.md)

### `include`

```
#define UTIL_H_
#include "common.h"

```

[↑ Back to docs](util_h_docs.md)

### `index`

```
#ifdef _MSC_VER
  unsigned long index;
  #ifdef _WIN64
```

[↑ Back to docs](util_h_docs.md)

### `ing`

```
#ifndef NDEBUG
#define ASSERT(condition, message) /* message is an std::string */  \
  do {                                                           ...
```

[↑ Back to docs](util_h_docs.md)

### `inline`

```

__attribute__((const)) inline uint32_t gccbits(const uint32_t v) {
#ifdef _MSC_VER
```

[↑ Back to docs](util_h_docs.md)

### `input`

```
// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
// at b/2, the third l...
```

[↑ Back to docs](util_h_docs.md)

### `int`

```
    if (!(condition)) {                                             \
      fprintf(stderr, "Assertion `%s` failed in %s line %d : %s\n", \
        #c...
```

[↑ Back to docs](util_h_docs.md)

### `intrinsics`

```
// taken from
// http://stackoverflow.com/questions/355967/how-to-use-msvc-intrinsics-to-get-the-equivalent-of-this-gcc-code
inline uint32_t __builtin...
```

[↑ Back to docs](util_h_docs.md)

### `iterator`

```

template <class iterator>
__attribute__((pure)) uint32_t maxbits(const iterator &begin,
```

[↑ Back to docs](util_h_docs.md)


## K

### `Kaser`

```
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
 */
```

[↑ Back to docs](util_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
```

[↑ Back to docs](util_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](util_h_docs.md)

### `last`

```
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Yes: start sequential scan downward....
```

[↑ Back to docs](util_h_docs.md)

### `later`

```
  uint32_t span_length = end - begin;
  if (span_length == b) { // work on the specialization later...
    // try previous size
```

[↑ Back to docs](util_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
```

[↑ Back to docs](util_h_docs.md)

### `less`

```
        return i;
    // assert(false); // cannot get here unless 32+ bits required
    return -1;
```

[↑ Back to docs](util_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](util_h_docs.md)

### `line`

```
    if (!(condition)) {                                             \
      fprintf(stderr, "Assertion `%s` failed in %s line %d : %s\n", \
        #c...
```

[↑ Back to docs](util_h_docs.md)

### `logic_error`

```
                    + std::to_string(x);
    throw std::logic_error(msg);
  }
```

[↑ Back to docs](util_h_docs.md)

### `long`

```
  }
  unsigned long answer;
  _BitScanReverse(&answer, v);
```

[↑ Back to docs](util_h_docs.md)

### `looks`

```
// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
// at b/2, the third l...
```

[↑ Back to docs](util_h_docs.md)


## M

### `many`

```
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic should be to start with however many
// bits are required for the first n...
```

[↑ Back to docs](util_h_docs.md)

### `matters`

```
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
 */
```

[↑ Back to docs](util_h_docs.md)

### `maxbits`

```
template <class iterator>
__attribute__((pure)) uint32_t maxbits(const iterator &begin,
                                       const iterator &end) {
```

[↑ Back to docs](util_h_docs.md)

### `maybe`

```
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is probably only worthwhile to memoize the first maybe 20% prefix
// (r...
```

[↑ Back to docs](util_h_docs.md)

### `memoize`

```

// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
```

[↑ Back to docs](util_h_docs.md)

### `message`

```
#ifndef NDEBUG
#define ASSERT(condition, message) /* message is an std::string */  \
  do {                                                           ...
```

[↑ Back to docs](util_h_docs.md)

### `more`

```
// the first two or three values together (danger, what if you OR
// more than you'd actually use?)
// alternative heuristic is to start with however ...
```

[↑ Back to docs](util_h_docs.md)

### `msg`

```
  if (!divisibleby(a, x)) {
    std::string msg = std::to_string(a) + " not divisible by "
                    + std::to_string(x);
```

[↑ Back to docs](util_h_docs.md)

### `msvc`

```
// taken from
// http://stackoverflow.com/questions/355967/how-to-use-msvc-intrinsics-to-get-the-equivalent-of-this-gcc-code
inline uint32_t __builtin...
```

[↑ Back to docs](util_h_docs.md)


## N

### `NDEBUG`

```
// taken from stackoverflow
#ifndef NDEBUG
#define ASSERT(condition, message) /* message is an std::string */  \
```

[↑ Back to docs](util_h_docs.md)

### `naively`

```
// it is probably only worthwhile to memoize the first maybe 20% prefix
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic s...
```

[↑ Back to docs](util_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](util_h_docs.md)

### `needed`

```
// it is probably only worthwhile to memoize the first maybe 20% prefix
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic s...
```

[↑ Back to docs](util_h_docs.md)

### `not`

```
/**
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
```

[↑ Back to docs](util_h_docs.md)

### `nothing`

```
      for (uint32_t i = previous_size + 1;
           i < previous_size + 32 /* was nothing */;
           ++i) // upper bound is only to encourage co...
```

[↑ Back to docs](util_h_docs.md)

### `number`

```
// Since the first scan looks at b input words, the second looks
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is pro...
```

[↑ Back to docs](util_h_docs.md)

### `numbers`

```
// Since the first scan looks at b input words, the second looks
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is pro...
```

[↑ Back to docs](util_h_docs.md)


## O

### `Owen`

```
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
 */
```

[↑ Back to docs](util_h_docs.md)

### `once`

```
              );
  // do the bitwise or-ing once only.
  if (end - begin ==
```

[↑ Back to docs](util_h_docs.md)

### `only`

```
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
 */
```

[↑ Back to docs](util_h_docs.md)

### `operator`

```
// struct bitwise_or : public binary_function<t, t, t> {
// t operator()(t x, t y) { return x|y; }
//};
```

[↑ Back to docs](util_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](util_h_docs.md)

### `out`

```
container diffs(const container &in, const bool aredistinct) {
  container out;
  if (in.empty())
```

[↑ Back to docs](util_h_docs.md)


## P

### `pack`

```
    return -1;
  } else { // general case, maybe less data than we could pack with 1-bit fields
    for (int i = 1; i < 31; ++i) {
```

[↑ Back to docs](util_h_docs.md)

### `partial_sum`

```

  partial_sum(begin, end, prefixOrBuffer.begin(),
              [](t x, t y) { return x | y; } // change dl's + to |
```

[↑ Back to docs](util_h_docs.md)

### `past`

```
  } else {
    // same thing with careful checks to avoid reading past end of buffer
    uint32_t endIdx = b / previous_size;
```

[↑ Back to docs](util_h_docs.md)

### `perhaps`

```
      return -1; // impossible
    } else { // previous_size works, but perhaps we can find something smaller
             // that also works
```

[↑ Back to docs](util_h_docs.md)

### `preallocated`

```
  std::vector<t> prefixOrBuffer(end -
                                begin); // consider a  preallocated buffer...

```

[↑ Back to docs](util_h_docs.md)

### `prefix`

```
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is probably only worthwhile to memoize the first maybe 20% prefix
// (r...
```

[↑ Back to docs](util_h_docs.md)

### `previous`

```

// assume the previous bit size is close to the required bit size
template <int b, class t, class iterator>
```

[↑ Back to docs](util_h_docs.md)

### `previous_size`

```
int greedy_bit_size_lookahead(const iterator &begin, const iterator &end,
                              uint32_t previous_size) {

```

[↑ Back to docs](util_h_docs.md)

### `printf`

```
    if (!(condition)) {                                             \
      fprintf(stderr, "Assertion `%s` failed in %s line %d : %s\n", \
        #c...
```

[↑ Back to docs](util_h_docs.md)

### `probably`

```
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is probably only worthwhile to memoize the first maybe 20% prefix
// (r...
```

[↑ Back to docs](util_h_docs.md)

### `public`

```
// template<class t>
// struct bitwise_or : public binary_function<t, t, t> {
// t operator()(t x, t y) { return x|y; }
```

[↑ Back to docs](util_h_docs.md)

### `pure`

```
template <class iterator>
__attribute__((pure)) uint32_t maxbits(const iterator &begin,
                                       const iterator &end) {
```

[↑ Back to docs](util_h_docs.md)

### `push_back`

```
    if (aredistinct)
      out.push_back(in[k + 1] - in[k] - 1);
    else
```

[↑ Back to docs](util_h_docs.md)


## Q

### `questions`

```
// taken from
// http://stackoverflow.com/questions/355967/how-to-use-msvc-intrinsics-to-get-the-equivalent-of-this-gcc-code
inline uint32_t __builtin...
```

[↑ Back to docs](util_h_docs.md)


## R

### `rawdata`

```
  }
  template <class container> void eatIntegers(const container &rawdata) {
    for (uint32_t i = 0; i < rawdata.size(); ++i) {
```

[↑ Back to docs](util_h_docs.md)

### `reading`

```
  } else {
    // same thing with careful checks to avoid reading past end of buffer
    uint32_t endIdx = b / previous_size;
```

[↑ Back to docs](util_h_docs.md)

### `reinterpret_cast`

```
template <class T> __attribute__((const)) T *padTo32bits(T *inbyte) {
  return reinterpret_cast<T *>((reinterpret_cast<uintptr_t>(inbyte) + 3) & ~3);
...
```

[↑ Back to docs](util_h_docs.md)

### `related`

```
// Since the first scan looks at b input words, the second looks
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is pro...
```

[↑ Back to docs](util_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](util_h_docs.md)

### `required`

```
// also, a useful heuristic should be to start with however many
// bits are required for the first number in the sequence.  Or OR
// the first two or...
```

[↑ Back to docs](util_h_docs.md)

### `resize`

```
    return out;
  out.resize(in.size() - 1);
  for (size_t k = 0; k < in.size() - 1; ++k)
```

[↑ Back to docs](util_h_docs.md)

### `rest`

```
// it is probably only worthwhile to memoize the first maybe 20% prefix
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic s...
```

[↑ Back to docs](util_h_docs.md)

### `return`

```
constexpr __attribute__((const)) uint32_t gcd(uint32_t x, uint32_t y) {
  return (x % y) == 0 ? y : gcd(y, x % y);
}
```

[↑ Back to docs](util_h_docs.md)


## S

### `STATS`

```

//#define STATS
// taken from stackoverflow
```

[↑ Back to docs](util_h_docs.md)

### `See`

```
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Yes: start sequential scan downward....
```

[↑ Back to docs](util_h_docs.md)

### `Should`

```
  if (end - begin ==
      b) { // expected case, to help out compiler.  Should be unrolled
    for (int i = 1; i < 31; ++i)
```

[↑ Back to docs](util_h_docs.md)

### `Since`

```
// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
// at b/2, the third l...
```

[↑ Back to docs](util_h_docs.md)

### `same`

```
  } else {
    // same thing with careful checks to avoid reading past end of buffer
    uint32_t endIdx = b / previous_size;
```

[↑ Back to docs](util_h_docs.md)

### `scan`

```
// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
// at b/2, the third l...
```

[↑ Back to docs](util_h_docs.md)

### `scanned`

```
// it is probably only worthwhile to memoize the first maybe 20% prefix
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic s...
```

[↑ Back to docs](util_h_docs.md)

### `second`

```
// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
// at b/2, the third l...
```

[↑ Back to docs](util_h_docs.md)

### `sequence`

```
// also, a useful heuristic should be to start with however many
// bits are required for the first number in the sequence.  Or OR
// the first two or...
```

[↑ Back to docs](util_h_docs.md)

### `sequential`

```
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Yes: start sequential scan downward....
```

[↑ Back to docs](util_h_docs.md)

### `should`

```
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic should be to start with however many
// bits are required for the first n...
```

[↑ Back to docs](util_h_docs.md)

### `size`

```

__attribute__((const)) inline bool divisibleby(size_t a, uint32_t x) {
  return (a % x == 0);
```

[↑ Back to docs](util_h_docs.md)

### `size_t`

```

__attribute__((const)) inline bool divisibleby(size_t a, uint32_t x) {
  return (a % x == 0);
```

[↑ Back to docs](util_h_docs.md)

### `slowbits`

```

__attribute__((const)) inline uint32_t slowbits(uint32_t v) {
  uint32_t r = 0;
```

[↑ Back to docs](util_h_docs.md)

### `slowmaxbits`

```
template <class iterator>
uint32_t slowmaxbits(const iterator &begin, const iterator &end) {
  uint32_t accumulator = 0;
```

[↑ Back to docs](util_h_docs.md)

### `small`

```
    if (maxbits(begin, begin + (b / previous_size)) > previous_size) {
      // previous_size is too small; go until you find something bigger that
  ...
```

[↑ Back to docs](util_h_docs.md)

### `smaller`

```
      return -1; // impossible
    } else { // previous_size works, but perhaps we can find something smaller
             // that also works
```

[↑ Back to docs](util_h_docs.md)

### `something`

```
    if (maxbits(begin, begin + (b / previous_size)) > previous_size) {
      // previous_size is too small; go until you find something bigger that
  ...
```

[↑ Back to docs](util_h_docs.md)

### `sometimes`

```

// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
```

[↑ Back to docs](util_h_docs.md)

### `span_length`

```

  uint32_t span_length = end - begin;
  if (span_length == b) { // work on the specialization later...
```

[↑ Back to docs](util_h_docs.md)

### `specialization`

```
  uint32_t span_length = end - begin;
  if (span_length == b) { // work on the specialization later...
    // try previous size
```

[↑ Back to docs](util_h_docs.md)

### `speed`

```
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
 */
```

[↑ Back to docs](util_h_docs.md)

### `stackoverflow`

```
//#define STATS
// taken from stackoverflow
#ifndef NDEBUG
```

[↑ Back to docs](util_h_docs.md)

### `start`

```
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic should be to start with however many
// bits are required for the first n...
```

[↑ Back to docs](util_h_docs.md)

### `static_cast`

```
    _BitScanReverse64(&index, v);
    return static_cast<uint32_t>(index + 1);
  #else
```

[↑ Back to docs](util_h_docs.md)

### `std`

```
#ifndef NDEBUG
#define ASSERT(condition, message) /* message is an std::string */  \
  do {                                                           ...
```

[↑ Back to docs](util_h_docs.md)

### `stderr`

```
    if (!(condition)) {                                             \
      fprintf(stderr, "Assertion `%s` failed in %s line %d : %s\n", \
        #c...
```

[↑ Back to docs](util_h_docs.md)

### `string`

```
#ifndef NDEBUG
#define ASSERT(condition, message) /* message is an std::string */  \
  do {                                                           ...
```

[↑ Back to docs](util_h_docs.md)

### `struct`

```

template <int N> struct exprbits {
  enum { value = 1 + exprbits<(N >> 1)>::value };
```

[↑ Back to docs](util_h_docs.md)

### `sum`

```

  partial_sum(begin, end, prefixOrBuffer.begin(),
              [](t x, t y) { return x | y; } // change dl's + to |
```

[↑ Back to docs](util_h_docs.md)


## T

### `T`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](util_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](util_h_docs.md)

### `t`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](util_h_docs.md)

### `taken`

```
//#define STATS
// taken from stackoverflow
#ifndef NDEBUG
```

[↑ Back to docs](util_h_docs.md)

### `template`

```

template <class T> __attribute__((const)) T *padTo32bits(T *inbyte) {
  return reinterpret_cast<T *>((reinterpret_cast<uintptr_t>(inbyte) + 3) & ~3);
```

[↑ Back to docs](util_h_docs.md)

### `than`

```
// the first two or three values together (danger, what if you OR
// more than you'd actually use?)
// alternative heuristic is to start with however ...
```

[↑ Back to docs](util_h_docs.md)

### `that`

```
    if (maxbits(begin, begin + (b / previous_size)) > previous_size) {
      // previous_size is too small; go until you find something bigger that
  ...
```

[↑ Back to docs](util_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](util_h_docs.md)

### `thing`

```
    if (maxbits(begin, begin + (b / previous_size)) > previous_size) {
      // previous_size is too small; go until you find something bigger that
  ...
```

[↑ Back to docs](util_h_docs.md)

### `third`

```
// Since the first scan looks at b input words, the second looks
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is pro...
```

[↑ Back to docs](util_h_docs.md)

### `this`

```
// taken from
// http://stackoverflow.com/questions/355967/how-to-use-msvc-intrinsics-to-get-the-equivalent-of-this-gcc-code
inline uint32_t __builtin...
```

[↑ Back to docs](util_h_docs.md)

### `three`

```
// bits are required for the first number in the sequence.  Or OR
// the first two or three values together (danger, what if you OR
// more than you'd...
```

[↑ Back to docs](util_h_docs.md)

### `throw`

```
                    + std::to_string(x);
    throw std::logic_error(msg);
  }
```

[↑ Back to docs](util_h_docs.md)

### `to_string`

```
  if (!divisibleby(a, x)) {
    std::string msg = std::to_string(a) + " not divisible by "
                    + std::to_string(x);
```

[↑ Back to docs](util_h_docs.md)

### `together`

```
// bits are required for the first number in the sequence.  Or OR
// the first two or three values together (danger, what if you OR
// more than you'd...
```

[↑ Back to docs](util_h_docs.md)

### `too`

```
    if (maxbits(begin, begin + (b / previous_size)) > previous_size) {
      // previous_size is too small; go until you find something bigger that
  ...
```

[↑ Back to docs](util_h_docs.md)

### `total`

```
// Since the first scan looks at b input words, the second looks
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is pro...
```

[↑ Back to docs](util_h_docs.md)

### `tried`

```
// start sequential scan upward.
// To be tried...

```

[↑ Back to docs](util_h_docs.md)

### `try`

```
  if (span_length == b) { // work on the specialization later...
    // try previous size
    if (maxbits(begin, begin + (b / previous_size)) > previo...
```

[↑ Back to docs](util_h_docs.md)

### `two`

```
// bits are required for the first number in the sequence.  Or OR
// the first two or three values together (danger, what if you OR
// more than you'd...
```

[↑ Back to docs](util_h_docs.md)


## U

### `USE_O_DIRECT`

```
#ifdef __linux__
#define USE_O_DIRECT
#endif
```

[↑ Back to docs](util_h_docs.md)

### `UTIL_H_`

```

#ifndef UTIL_H_
#define UTIL_H_
```

[↑ Back to docs](util_h_docs.md)

### `uint32_t`

```
 */
constexpr __attribute__((const)) uint32_t gcd(uint32_t x, uint32_t y) {
  return (x % y) == 0 ? y : gcd(y, x % y);
```

[↑ Back to docs](util_h_docs.md)

### `uint64_t`

```

__attribute__((const)) inline uint32_t gccbits(const uint64_t v) {
  if (v == 0) {
```

[↑ Back to docs](util_h_docs.md)

### `uintptr_t`

```
template <class T> __attribute__((const)) T *padTo32bits(T *inbyte) {
  return reinterpret_cast<T *>((reinterpret_cast<uintptr_t>(inbyte) + 3) & ~3);
...
```

[↑ Back to docs](util_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](util_h_docs.md)

### `unless`

```
        return i;
    // assert(false); // cannot get here unless 32+ bits required
    return -1;
```

[↑ Back to docs](util_h_docs.md)

### `unroll`

```
  if (end - begin ==
      b) { // expected case, to help out compiler.  Should be unrolled
    for (int i = 1; i < 31; ++i)
```

[↑ Back to docs](util_h_docs.md)

### `unrolled`

```
  if (end - begin ==
      b) { // expected case, to help out compiler.  Should be unrolled
    for (int i = 1; i < 31; ++i)
```

[↑ Back to docs](util_h_docs.md)

### `unrolling`

```
        if (i == 0)
          break; // This funkiness is to encourage unrolling.
        if (maxbits(begin, begin + (b / i)) > i)
```

[↑ Back to docs](util_h_docs.md)

### `unsigned`

```
  }
  unsigned long answer;
  _BitScanReverse(&answer, v);
```

[↑ Back to docs](util_h_docs.md)

### `until`

```
    if (maxbits(begin, begin + (b / previous_size)) > previous_size) {
      // previous_size is too small; go until you find something bigger that
  ...
```

[↑ Back to docs](util_h_docs.md)

### `upper`

```
           i < previous_size + 32 /* was nothing */;
           ++i) // upper bound is only to encourage compiler to unroll
        if (maxbits(begin,...
```

[↑ Back to docs](util_h_docs.md)

### `upward`

```
// last encoding.  See if it works.  Yes: start sequential scan downward.  No:
// start sequential scan upward.
// To be tried...
```

[↑ Back to docs](util_h_docs.md)

### `use`

```
// taken from
// http://stackoverflow.com/questions/355967/how-to-use-msvc-intrinsics-to-get-the-equivalent-of-this-gcc-code
inline uint32_t __builtin...
```

[↑ Back to docs](util_h_docs.md)

### `used`

```
// more than you'd actually use?)
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Ye...
```

[↑ Back to docs](util_h_docs.md)

### `useful`

```
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic should be to start with however many
// bits are required for the first n...
```

[↑ Back to docs](util_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](util_h_docs.md)

### `value`

```
template <int N> struct exprbits {
  enum { value = 1 + exprbits<(N >> 1)>::value };
};
```

[↑ Back to docs](util_h_docs.md)

### `values`

```
// bits are required for the first number in the sequence.  Or OR
// the first two or three values together (danger, what if you OR
// more than you'd...
```

[↑ Back to docs](util_h_docs.md)

### `vector`

```
  //  assert(end- begin <= b);
  std::vector<t> prefixOrBuffer(end -
                                begin); // consider a  preallocated buffer...
```

[↑ Back to docs](util_h_docs.md)

### `void`

```

inline void checkifdivisibleby(size_t a, uint32_t x) {
  if (!divisibleby(a, x)) {
```

[↑ Back to docs](util_h_docs.md)


## W

### `want`

```
/**
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
```

[↑ Back to docs](util_h_docs.md)

### `was`

```
      for (uint32_t i = previous_size + 1;
           i < previous_size + 32 /* was nothing */;
           ++i) // upper bound is only to encourage co...
```

[↑ Back to docs](util_h_docs.md)

### `what`

```
// bits are required for the first number in the sequence.  Or OR
// the first two or three values together (danger, what if you OR
// more than you'd...
```

[↑ Back to docs](util_h_docs.md)

### `while`

```
    }                                                               \
  } while (false)
#else
```

[↑ Back to docs](util_h_docs.md)

### `with`

```
// (rest can be "naively"  re-scanned if needed)
// also, a useful heuristic should be to start with however many
// bits are required for the first n...
```

[↑ Back to docs](util_h_docs.md)

### `words`

```
// basically, we can sometimes memoize the maxbits computation
// Since the first scan looks at b input words, the second looks
// at b/2, the third l...
```

[↑ Back to docs](util_h_docs.md)

### `work`

```
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Yes: start sequential scan downward....
```

[↑ Back to docs](util_h_docs.md)

### `works`

```
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Yes: start sequential scan downward....
```

[↑ Back to docs](util_h_docs.md)

### `worthwhile`

```
// at b/2, the third looks at b/3... (total related to harmonic numbers)
// it is probably only worthwhile to memoize the first maybe 20% prefix
// (r...
```

[↑ Back to docs](util_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](util_h_docs.md)


## Y

### `Yes`

```
// alternative heuristic is to start with however many bits you used for the
// last encoding.  See if it works.  Yes: start sequential scan downward....
```

[↑ Back to docs](util_h_docs.md)

### `you`

```
/**
 * compute the deltas, you do not want to use this
 * function if speed matters. This is only for convenience.
```

[↑ Back to docs](util_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
