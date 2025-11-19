# Keywords Index: simdbinarypacking.h

**Source:** `third_party/fastpfor/headers/simdbinarypacking.h`
**Total Keywords:** 106

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `abs`

```
 * through vectorization
 * http://arxiv.org/abs/1209.2137
 */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `according`

```
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
   * move the ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `actuallength`

```
                              uint32_t *out, size_t &nvalue) {
    const uint32_t actuallength = *in++;
    const uint32_t *const initout(out);
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `alignment`

```
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
   * move the ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `and`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `around`

```
   * header according to the alignment of the out pointer. So if you
   * move the data around, you should preserve the alignment.
   */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `arxiv`

```
 * through vectorization
 * http://arxiv.org/abs/1209.2137
 */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `assert`

```
      in += howmany * MiniBlockSize;
      assert(in == final);
    }
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `automatically`

```
  /**
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## B

### `BlockSize`

```
  static const uint32_t CookiePadder = 123456;
  static const uint32_t MiniBlockSize = 128;
  static const uint32_t HowManyMiniBlocks = 16;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `Boystov`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `Boytsov`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through vectorization
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `billions`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through vectorization
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `blocks`

```
 *
 * Compresses data in blocks of 128 integers.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## C

### `Compresses`

```
 *
 * Compresses data in blocks of 128 integers.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `CookiePadder`

```

  static const uint32_t CookiePadder = 123456;
  static const uint32_t MiniBlockSize = 128;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `checkifdivisibleby`

```
                   size_t &nvalue) {
    checkifdivisibleby(length, BlockSize);
    const uint32_t *const initout(out);
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `class`

```
 */
class SIMDBinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `codecs`

```

#include "codecs.h"
#include "simdbitpacking.h"
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `const`

```

  static const uint32_t CookiePadder = 123456;
  static const uint32_t MiniBlockSize = 128;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `Decoding`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through vectorization
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `Designed`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `data`

```
 *
 * Compresses data in blocks of 128 integers.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `define`

```
#ifndef SIMDBINARYPACKING_H_
#define SIMDBINARYPACKING_H_

```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `documentation`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## E

### `endif`

```

#endif /* SIMDBINARYPACKING_H_ */

```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `final`

```
    uint32_t Bs[HowManyMiniBlocks];
    const uint32_t *const final = in + length;
    for (; in + HowManyMiniBlocks * MiniBlockSize <= final;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `for`

```
    const uint32_t *const final = in + length;
    for (; in + HowManyMiniBlocks * MiniBlockSize <= final;
         in += HowManyMiniBlocks * MiniBloc...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `from`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## H

### `HowManyMiniBlocks`

```
  static const uint32_t MiniBlockSize = 128;
  static const uint32_t HowManyMiniBlocks = 16;
  static const uint32_t BlockSize = MiniBlockSize;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `header`

```
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
   * move the ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `here`

```
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i) {
        // D.L. : is the reinterpret_cast safe here?
        SIMD_fastunpack_32(reinterpret_c...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `howmany`

```
    if (in < final) {
      const size_t howmany = (final - in) / MiniBlockSize;
      memset(&Bs[0], 0, HowManyMiniBlocks * sizeof(uint32_t));
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## I

### `IntegerCODEC`

```
 */
class SIMDBinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `ideas`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `ifndef`

```

#ifndef SIMDBINARYPACKING_H_
#define SIMDBINARYPACKING_H_
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `include`

```

#include "codecs.h"
#include "simdbitpacking.h"
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `initout`

```
    checkifdivisibleby(length, BlockSize);
    const uint32_t *const initout(out);
    *out++ = static_cast<uint32_t>(length);
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `integers`

```
 *
 * Compresses data in blocks of 128 integers.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `Leonid`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `length`

```
   */
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## M

### `MiniBlockSize`

```
  static const uint32_t CookiePadder = 123456;
  static const uint32_t MiniBlockSize = 128;
  static const uint32_t HowManyMiniBlocks = 16;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `maxbits`

```
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i)
        Bs[i] = maxbits(in + i * MiniBlockSize, in + (i + 1) * MiniBlockSize);
      *out++ = (...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `memset`

```
      const size_t howmany = (final - in) / MiniBlockSize;
      memset(&Bs[0], 0, HowManyMiniBlocks * sizeof(uint32_t));
      for (uint32_t i = 0; i...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `move`

```
   * header according to the alignment of the out pointer. So if you
   * move the data around, you should preserve the alignment.
   */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## N

### `NOT`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
    checkifdivisibleby(length, BlockSi...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `out`

```
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
   * move the ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## P

### `pad`

```
  /**
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `patented`

```
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `per`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through vectorization
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `pointer`

```
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
   * move the ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `preserve`

```
   * header according to the alignment of the out pointer. So if you
   * move the data around, you should preserve the alignment.
   */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `public`

```
 */
class SIMDBinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## R

### `Reference`

```
 *
 * Reference and documentation:
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `reinterpret_cast`

```
        SIMD_fastpackwithoutmask_32(in + i * MiniBlockSize,
                                    reinterpret_cast<__m128i *>(out), Bs[i]);
        out ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `return`

```
    nvalue = out - initout;
    return in;
  }
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## S

### `SIMDBINARYPACKING_H_`

```

#ifndef SIMDBINARYPACKING_H_
#define SIMDBINARYPACKING_H_
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `SIMDBinaryPacking`

```
 */
class SIMDBinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `SIMD_fastpackwithoutmask_32`

```
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i) {
        SIMD_fastpackwithoutmask_32(in + i * MiniBlockSize,
                                 ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `SIMD_fastunpack_32`

```
        // D.L. : is the reinterpret_cast safe here?
        SIMD_fastunpack_32(reinterpret_cast<const __m128i *>(in),
                           out ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `safe`

```
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i) {
        // D.L. : is the reinterpret_cast safe here?
        SIMD_fastunpack_32(reinterpret_c...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `scheme`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `second`

```
 *
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through vectorization
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `should`

```
   * header according to the alignment of the out pointer. So if you
   * move the data around, you should preserve the alignment.
   */
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `simdbitpacking`

```
#include "codecs.h"
#include "simdbitpacking.h"
#include "util.h"
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `size_t`

```
   */
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `sizeof`

```
      const size_t howmany = (final - in) / MiniBlockSize;
      memset(&Bs[0], 0, HowManyMiniBlocks * sizeof(uint32_t));
      for (uint32_t i = 0; i...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `static`

```

  static const uint32_t CookiePadder = 123456;
  static const uint32_t MiniBlockSize = 128;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `static_cast`

```
    const uint32_t *const initout(out);
    *out++ = static_cast<uint32_t>(length);
    uint32_t Bs[HowManyMiniBlocks];
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `std`

```

  std::string name() const { return "SIMDBinaryPacking"; }
};
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `string`

```

  std::string name() const { return "SIMDBinaryPacking"; }
};
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## T

### `The`

```
  /**
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `this`

```
  /**
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `through`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through vectorization
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## U

### `uint32_t`

```

  static const uint32_t CookiePadder = 123456;
  static const uint32_t MiniBlockSize = 128;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `uint8_t`

```
      for (uint32_t i = 0; i < 4; ++i, ++in) {
        Bs[0 + 4 * i] = static_cast<uint8_t>(in[0] >> 24);
        Bs[1 + 4 * i] = static_cast<uint8_t>...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `using`

```
public:
  using IntegerCODEC::encodeArray;
  using IntegerCODEC::decodeArray;
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `util`

```
#include "simdbitpacking.h"
#include "util.h"

```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `vectorization`

```
 * Daniel Lemire and Leonid Boytsov, Decoding billions of integers per second
 * through vectorization
 * http://arxiv.org/abs/1209.2137
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `void`

```
   */
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## W

### `way`

```
  /**
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `will`

```
  /**
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `with`

```
 *
 * Designed by D. Lemire with ideas from Leonid Boystov. This scheme is NOT
 * patented.
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `written`

```
  /**
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
```

[↑ Back to docs](simdbinarypacking_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## Y

### `you`

```
   * The way this code is written, it will automatically "pad" the
   * header according to the alignment of the out pointer. So if you
   * move the ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


## _

### `__m128i`

```
        SIMD_fastpackwithoutmask_32(in + i * MiniBlockSize,
                                    reinterpret_cast<__m128i *>(out), Bs[i]);
        out ...
```

[↑ Back to docs](simdbinarypacking_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
