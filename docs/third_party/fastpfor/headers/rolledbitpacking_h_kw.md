# Keywords Index: rolledbitpacking.h

**Source:** `third_party/fastpfor/headers/rolledbitpacking.h`
**Total Keywords:** 178

---


## A

### `Alternative`

```
/**
 * Alternative to __pack
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `always`

```
    // did not unroll; compiler did not detect invariant that inwordpointer is
    // always
    // small positive number
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `and`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/ and Owen Kaser
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `are`

```
 * show that we made a significant effort to do it the
 * "proper" way from a software engineering perspective.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `assert`

```
void __pack_tight(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  assert(bit <= 32);
  if (bit == 32) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `assume`

```
/**
 * This code does not assume that the output has been zeroed.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `attempt`

```
    //}
    // attempt (grungy!)

```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `away`

```
// x -> x % (1U<<bit)
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## B

### `basically`

```

// crazy function that basically just does
// x -> x % (1U<<bit)
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `been`

```
/**
 * This code does not assume that the output has been zeroed.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `best`

```
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same ...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `bit`

```
// crazy function that basically just does
// x -> x % (1U<<bit)
// should be nearly optimized away by the compiler.
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `bits`

```
  default:
    throw std::runtime_error("Unsupported number of bits");
  }
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `bool`

```
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask ==...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `break`

```
      if (inwordpointer > 32 - bit)
        break;
      *out |= __bitmask<bit, mask>(*in++) << inwordpointer;
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `byte`

```

// from bit offset compute byte offset +
uint32_t byteoffset(uint32_t offset) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `byteoffset`

```
// from bit offset compute byte offset +
uint32_t byteoffset(uint32_t offset) {
  if (offset < 8)
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## C

### `cannot`

```
    }
    // compiler (gcc 4.6.3) had trouble with this, cannot unroll
    // while(inwordpointer <= 32-bit) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `case`

```
  switch (bit) {
  case 0:
    for (uint32_t k = 0; k < 32; ++k)
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `cmd`

```
#pragma GCC optimize(                                                          \
    "unroll-loops") // use cmd-line --param max-unroll-times=32?
#end...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `common`

```
#include <exception> // logic_error, runtime_error
#include "common.h"
#include "util.h"
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `compiler`

```
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same ...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `compute`

```

// from bit offset compute byte offset +
uint32_t byteoffset(uint32_t offset) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `const`

```
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask ==...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `constexpr`

```
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask ==...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `counter`

```
  assert(bit <= 32);
  uint32_t counter = 0;
  uint32_t *out = reinterpret_cast<uint32_t *>(outbyte);
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `crazy`

```

// crazy function that basically just does
// x -> x % (1U<<bit)
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/ and Owen Kaser
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `decide`

```
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same ...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `default`

```
    break;
  default:
    throw std::runtime_error("Unsupported number of bits");
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `define`

```
#ifndef ROLLEDBITPACKING_H_
#define ROLLEDBITPACKING_H_

```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `defined`

```

#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC push_options
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `detect`

```
  for (uint32_t k = 0; k < bit; ++k, ++in) {
    // did not unroll; compiler did not detect invariant that inwordpointer is
    // always
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `did`

```
  for (uint32_t k = 0; k < bit; ++k, ++in) {
    // did not unroll; compiler did not detect invariant that inwordpointer is
    // always
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `difficult`

```
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same performance as manually
 * generated functions. Still, we l...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `does`

```

// crazy function that basically just does
// x -> x % (1U<<bit)
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## E

### `effort`

```
 * generated functions. Still, we leave this code here to
 * show that we made a significant effort to do it the
 * "proper" way from a software engin...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `else`

```

    } else
      // inwordpointer==32
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `end`

```
    "unroll-loops") // use cmd-line --param max-unroll-times=32?
#endif

```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `endif`

```
    "unroll-loops") // use cmd-line --param max-unroll-times=32?
#endif

```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `engineering`

```
 * show that we made a significant effort to do it the
 * "proper" way from a software engineering perspective.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `enum`

```
#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
  enum { mygcd = gcd(bit, 32) };
#else
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `exception`

```

#include <exception> // logic_error, runtime_error
#include "common.h"
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `false`

```
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask == false) || (bit == 32))
             ? val
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `for`

```
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same performance as manually
 * generated functions. Still, we l...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `from`

```
 * show that we made a significant effort to do it the
 * "proper" way from a software engineering perspective.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `function`

```
 * very difficult to get the same performance as manually
 * generated functions. Still, we leave this code here to
 * show that we made a significant...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `functions`

```
 * very difficult to get the same performance as manually
 * generated functions. Still, we leave this code here to
 * show that we made a significant...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## G

### `GCC`

```
#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC push_options
#pragma GCC optimize("O3")
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `gcc`

```
    }
    // compiler (gcc 4.6.3) had trouble with this, cannot unroll
    // while(inwordpointer <= 32-bit) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `gcd`

```
#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
  enum { mygcd = gcd(bit, 32) };
#else
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `generated`

```
 * very difficult to get the same performance as manually
 * generated functions. Still, we leave this code here to
 * show that we made a significant...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `get`

```
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same performance as manually
 * generated functions. Still, we l...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `grunge`

```
    }
    // end ofk grunge

```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `grungy`

```
    //}
    // attempt (grungy!)

```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## H

### `had`

```
    }
    // compiler (gcc 4.6.3) had trouble with this, cannot unroll
    // while(inwordpointer <= 32-bit) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `has`

```
/**
 * This code does not assume that the output has been zeroed.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `help`

```
    /*   } */
    // grungy replacement to help with unrolling
    for (uint32_t i = 0; i < 1 + 32 / bit; ++i) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `here`

```
/***
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `how`

```
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same ...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## I

### `idea`

```
/***
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `ifndef`

```

#ifndef ROLLEDBITPACKING_H_
#define ROLLEDBITPACKING_H_
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `inbyte`

```
template <uint32_t bit, uint32_t length, bool mask>
const uint8_t *__unpack_vl(const uint8_t *__restrict__ inbyte,
                           uint32_t...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `include`

```

#include <exception> // logic_error, runtime_error
#include "common.h"
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `indicates`

```
void __pack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iter...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `input`

```
  uint32_t inwordpointer = 0; // indicates where we are writing
  // k iterates over the input
  for (uint32_t k = 0; k < bit; ++k, ++in) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `int`

```
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask ==...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `invariant`

```
  for (uint32_t k = 0; k < bit; ++k, ++in) {
    // did not unroll; compiler did not detect invariant that inwordpointer is
    // always
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `inword`

```
void __pack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iter...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `inwordpointer`

```
void __pack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iter...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `iterate`

```
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iterates over the output
  for (uint32_t k = 0; k < bit; ++k, ++out) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `iterates`

```
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iterates over the output
  for (uint32_t k = 0; k < bit; ++k, ++out) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## J

### `just`

```

// crazy function that basically just does
// x -> x % (1U<<bit)
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## K

### `Kaser`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/ and Owen Kaser
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/ and Owen Kaser
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `leave`

```
 * very difficult to get the same performance as manually
 * generated functions. Still, we leave this code here to
 * show that we made a significant...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/ and Owen Kaser
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `length`

```
/**
 * variable length
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `let`

```
/***
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `line`

```
#pragma GCC optimize(                                                          \
    "unroll-loops") // use cmd-line --param max-unroll-times=32?
#end...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `logic_error`

```

#include <exception> // logic_error, runtime_error
#include "common.h"
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `loop`

```
/***
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `loops`

```
/***
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## M

### `made`

```
 * generated functions. Still, we leave this code here to
 * show that we made a significant effort to do it the
 * "proper" way from a software engin...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `manually`

```
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same performance as manually
 * generated functions. Still, we l...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `mask`

```
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask ==...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `max`

```
#pragma GCC optimize(                                                          \
    "unroll-loops") // use cmd-line --param max-unroll-times=32?
#end...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `modulo`

```
                    : val & ((1U << (bit >= 31 ? 31 : bit)) -
                             1)); // trust compiler to optimize away the modulo
}
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `much`

```

    // loop cannot iterate much
    for (uint32_t i = 0; i < 1 + 32 / bit; ++i) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `mygcd`

```
#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
  enum { mygcd = gcd(bit, 32) };
#else
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## N

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `nearly`

```
// x -> x % (1U<<bit)
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `never`

```
  }
  throw std::logic_error("should never get here");
}
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `not`

```
/***
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `nothing`

```
  case 0:
    // nothing to do
    break;
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `number`

```
    // always
    // small positive number
    /* for (; inwordpointer   /\*+   bit <= 32 *\/ <= 32-bit; inwordpointer +=
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## O

### `Owen`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/ and Owen Kaser
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `offset`

```

// from bit offset compute byte offset +
uint32_t byteoffset(uint32_t offset) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `ofk`

```
    }
    // end ofk grunge

```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `optimize`

```
#pragma GCC push_options
#pragma GCC optimize("O3")
#pragma GCC optimize(                                                          \
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `optimized`

```
// x -> x % (1U<<bit)
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `out`

```
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same ...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `outbyte`

```
uint8_t *__pack_vl(const uint32_t *__restrict__ in,
                   uint8_t *__restrict__ outbyte) {
  assert(bit <= 32);
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `outer`

```
  if (bit == 16) {
    for (uint32_t outer = 0; outer < 16; ++outer) {
      for (uint32_t inwordpointer = 0; inwordpointer < 32; inwordpointer += 16)
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `output`

```
/**
 * This code does not assume that the output has been zeroed.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `over`

```
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iterates over the output
  for (uint32_t k = 0; k < bit; ++k, ++out) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## P

### `pack`

```
template <uint32_t bit, bool mask>
void __pack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicat...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `pack_tight`

```
template <uint32_t bit, bool mask>
void __pack_tight(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  assert(bit <= 32);
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `pack_vl`

```
template <uint32_t bit, bool mask, uint32_t length>
uint8_t *__pack_vl(const uint32_t *__restrict__ in,
                   uint8_t *__restrict__ outby...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `param`

```
#pragma GCC optimize(                                                          \
    "unroll-loops") // use cmd-line --param max-unroll-times=32?
#end...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `performance`

```
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same performance as manually
 * generated functions. Still, we l...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `perspective`

```
 * show that we made a significant effort to do it the
 * "proper" way from a software engineering perspective.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `pointer`

```
void __pack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iter...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `pop_options`

```
#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC pop_options
#endif
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `position`

```
#endif
  // iterate over bit position of the output
  if ((bit & 1) == 0) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `positive`

```
    // always
    // small positive number
    /* for (; inwordpointer   /\*+   bit <= 32 *\/ <= 32-bit; inwordpointer +=
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `pragma`

```
#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC push_options
#pragma GCC optimize("O3")
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `proper`

```
 * show that we made a significant effort to do it the
 * "proper" way from a software engineering perspective.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `push_options`

```
#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
#pragma GCC push_options
#pragma GCC optimize("O3")
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## R

### `ROLLEDBITPACKING_H_`

```

#ifndef ROLLEDBITPACKING_H_
#define ROLLEDBITPACKING_H_
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `reading`

```
void __pack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iter...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `reinterpret_cast`

```
  uint32_t counter = 0;
  uint32_t *out = reinterpret_cast<uint32_t *>(outbyte);
#if !defined(_MSC_VER) && !defined(__INTEL_COMPILER)
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `replacement`

```
    /*   } */
    // grungy replacement to help with unrolling
    for (uint32_t i = 0; i < 1 + 32 / bit; ++i) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `return`

```
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask == false) || (bit == 32))
             ? val
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `runtime_error`

```

#include <exception> // logic_error, runtime_error
#include "common.h"
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## S

### `Still`

```
 * very difficult to get the same performance as manually
 * generated functions. Still, we leave this code here to
 * show that we made a significant...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `same`

```
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same performance as manually
 * generated functions. Still, we l...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `should`

```
// x -> x % (1U<<bit)
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `show`

```
 * generated functions. Still, we leave this code here to
 * show that we made a significant effort to do it the
 * "proper" way from a software engin...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `significant`

```
 * generated functions. Still, we leave this code here to
 * show that we made a significant effort to do it the
 * "proper" way from a software engin...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `small`

```
    // always
    // small positive number
    /* for (; inwordpointer   /\*+   bit <= 32 *\/ <= 32-bit; inwordpointer +=
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `software`

```
 * show that we made a significant effort to do it the
 * "proper" way from a software engineering perspective.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `std`

```
  }
  throw std::logic_error("should never get here");
}
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `switch`

```

  switch (bit) {
  case 0:
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## T

### `The`

```
/***
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `template`

```
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask ==...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `that`

```
 * generated functions. Still, we leave this code here to
 * show that we made a significant effort to do it the
 * "proper" way from a software engin...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `this`

```
 * very difficult to get the same performance as manually
 * generated functions. Still, we leave this code here to
 * show that we made a significant...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `throw`

```
  }
  throw std::logic_error("should never get here");
}
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `times`

```
#pragma GCC optimize(                                                          \
    "unroll-loops") // use cmd-line --param max-unroll-times=32?
#end...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `trouble`

```
    }
    // compiler (gcc 4.6.3) had trouble with this, cannot unroll
    // while(inwordpointer <= 32-bit) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `true`

```
        break;
      *out++ = __bitmask<bit, true>((*in) >> inwordpointer);
      inwordpointer += bit;
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `trust`

```
                    : val & ((1U << (bit >= 31 ? 31 : bit)) -
                             1)); // trust compiler to optimize away the modulo
}
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `turns`

```
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same ...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## U

### `Unsupported`

```
  default:
    throw std::runtime_error("Unsupported number of bits");
  }
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `uint32_t`

```
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask ==...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `uint8_t`

```
template <uint32_t bit, bool mask, uint32_t length>
uint8_t *__pack_vl(const uint32_t *__restrict__ in,
                   uint8_t *__restrict__ outby...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `unpack`

```
/**
 * Alternative to __unpack
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `unpack_tight`

```
template <uint32_t bit, bool mask>
void __unpack_tight(const uint32_t *__restrict__ in,
                    uint32_t *__restrict__ out) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `unpack_vl`

```
template <uint32_t bit, uint32_t length, bool mask>
const uint8_t *__unpack_vl(const uint8_t *__restrict__ inbyte,
                           uint32_t...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `unroll`

```
/***
 * The idea here is not to unroll the loops and to let the
 * compiler decide how to best do it. It turns out to be
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `unrolling`

```
    /*   } */
    // grungy replacement to help with unrolling
    for (uint32_t i = 0; i < 1 + 32 / bit; ++i) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `use`

```
#pragma GCC optimize(                                                          \
    "unroll-loops") // use cmd-line --param max-unroll-times=32?
#end...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"

```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `val`

```
// should be nearly optimized away by the compiler.
template <uint32_t bit, bool mask> constexpr uint32_t __bitmask(uint32_t val) {
  return ((mask ==...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `variable`

```
/**
 * variable length
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `very`

```
 * compiler decide how to best do it. It turns out to be
 * very difficult to get the same performance as manually
 * generated functions. Still, we l...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `void`

```
template <uint32_t bit, bool mask>
void __pack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicat...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## W

### `way`

```
 * show that we made a significant effort to do it the
 * "proper" way from a software engineering perspective.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `where`

```
void __pack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicates where we are reading
  // k iter...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `while`

```
    // compiler (gcc 4.6.3) had trouble with this, cannot unroll
    // while(inwordpointer <= 32-bit) {
    //    *out |= __bitmask<bit, mask> (*in++...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `with`

```
    }
    // compiler (gcc 4.6.3) had trouble with this, cannot unroll
    // while(inwordpointer <= 32-bit) {
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `writing`

```
void __unpack(const uint32_t *__restrict__ in, uint32_t *__restrict__ out) {
  uint32_t inwordpointer = 0; // indicates where we are writing
  // k it...
```

[↑ Back to docs](rolledbitpacking_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


## Z

### `zeroed`

```
/**
 * This code does not assume that the output has been zeroed.
 */
```

[↑ Back to docs](rolledbitpacking_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
