# Keywords Index: blockpacking.h

**Source:** `third_party/fastpfor/headers/blockpacking.h`
**Total Keywords:** 140

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)

### `actuallength`

```
                              uint32_t *out, size_t &nvalue) {
    const uint32_t actuallength = *in++;
    const uint32_t *const initout(out);
```

[↑ Back to docs](blockpacking_h_docs.md)

### `align`

```
#include "codecs.h"
#include "bitpackingunaligned.h"
#include "bitpackingaligned.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `aligned`

```
#include "codecs.h"
#include "bitpackingunaligned.h"
#include "bitpackingaligned.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `alignment`

```
 * This is the original unaligned binary packing. You can
 * force alignment on 32-bit boundaries with the "align" template
 *  parameter however.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `all`

```
 *
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
```

[↑ Back to docs](blockpacking_h_docs.md)

### `and`

```
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
 */
```

[↑ Back to docs](blockpacking_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)

### `assert`

```
    if (MiniBlockSize == 32)
      assert((storageforbitwidth * HowManyMiniBlocks) % 32 == 0);

```

[↑ Back to docs](blockpacking_h_docs.md)

### `attempt`

```
/**
 * This is an attempt to make BinaryPacking faster, at the expense
 * of some compression.
```

[↑ Back to docs](blockpacking_h_docs.md)


## B

### `BLOCKPACKING_H_`

```

#ifndef BLOCKPACKING_H_
#define BLOCKPACKING_H_
```

[↑ Back to docs](blockpacking_h_docs.md)

### `BP32`

```
// A simpler version of FastBinaryPacking32. (For sanity testing.)
class BP32 : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `BinaryPacking`

```
 */
template <uint32_t MiniBlockSize> class BinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `BlockSize`

```
 */
template <uint32_t MiniBlockSize> class BinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `ByteAlignedPacking`

```
 *
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
```

[↑ Back to docs](blockpacking_h_docs.md)

### `binary`

```
/**
 * This is 32-bit *aligned* binary packing, designed from the
 * ground up.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `bit`

```
#include "codecs.h"
#include "bitpackingunaligned.h"
#include "bitpackingaligned.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `bitpackingaligned`

```
#include "bitpackingunaligned.h"
#include "bitpackingaligned.h"
#include "util.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `bitpackingunaligned`

```
#include "codecs.h"
#include "bitpackingunaligned.h"
#include "bitpackingaligned.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `bits`

```
  static const uint32_t BlockSize = HowManyMiniBlocks * MiniBlockSize;
  static const uint32_t bits32 = 5; // constexprbits(32);

```

[↑ Back to docs](blockpacking_h_docs.md)

### `bits32`

```
  static const uint32_t BlockSize = HowManyMiniBlocks * MiniBlockSize;
  static const uint32_t bits32 = 5; // constexprbits(32);

```

[↑ Back to docs](blockpacking_h_docs.md)

### `bool`

```
 */
template <uint32_t MiniBlockSize, bool align = false, bool prescan = false>
class ByteAlignedPacking : public IntegerCODEC {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `boundaries`

```
 * This is the original unaligned binary packing. You can
 * force alignment on 32-bit boundaries with the "align" template
 *  parameter however.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `but`

```
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
 * more elega...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `byte`

```
 *  parameter however.
 * The packing is aligned on byte boundaries only.
 */
```

[↑ Back to docs](blockpacking_h_docs.md)


## C

### `can`

```
/**
 * This is the original unaligned binary packing. You can
 * force alignment on 32-bit boundaries with the "align" template
```

[↑ Back to docs](blockpacking_h_docs.md)

### `checkifdivisibleby`

```
                   size_t &nvalue) {
    checkifdivisibleby(length, BlockSize);
    const uint32_t *const initout(out);
```

[↑ Back to docs](blockpacking_h_docs.md)

### `class`

```
 */
template <uint32_t MiniBlockSize> class BinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `codecs`

```

#include "codecs.h"
#include "bitpackingunaligned.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `compression`

```
 * This is an attempt to make BinaryPacking faster, at the expense
 * of some compression.
 */
```

[↑ Back to docs](blockpacking_h_docs.md)

### `const`

```
public:
  static const uint32_t HowManyMiniBlocks = 16;
  static const uint32_t BlockSize = HowManyMiniBlocks * MiniBlockSize;
```

[↑ Back to docs](blockpacking_h_docs.md)

### `constexprbits`

```
  static const uint32_t BlockSize = HowManyMiniBlocks * MiniBlockSize;
  static const uint32_t bits32 = 5; // constexprbits(32);

```

[↑ Back to docs](blockpacking_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
```

[↑ Back to docs](blockpacking_h_docs.md)

### `define`

```
#ifndef BLOCKPACKING_H_
#define BLOCKPACKING_H_

```

[↑ Back to docs](blockpacking_h_docs.md)

### `designed`

```
/**
 * This is 32-bit *aligned* binary packing, designed from the
 * ground up.
```

[↑ Back to docs](blockpacking_h_docs.md)


## E

### `elegant`

```
 * with the align template parameter set to true, but it is slightly
 * more elegant.
 */
```

[↑ Back to docs](blockpacking_h_docs.md)

### `else`

```
        out = fastpackwithoutmask_16(&Bs[0], out, bits32);
      else
        throw std::logic_error("unsupported HowManyMiniBlocks");
```

[↑ Back to docs](blockpacking_h_docs.md)

### `endif`

```

#endif /* BLOCKPACKING_H_ */

```

[↑ Back to docs](blockpacking_h_docs.md)

### `equal`

```
 *
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
```

[↑ Back to docs](blockpacking_h_docs.md)

### `expense`

```
/**
 * This is an attempt to make BinaryPacking faster, at the expense
 * of some compression.
```

[↑ Back to docs](blockpacking_h_docs.md)


## F

### `FastBinaryPacking`

```
template <uint32_t MiniBlockSize>
class FastBinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `FastBinaryPacking32`

```

// A simpler version of FastBinaryPacking32. (For sanity testing.)
class BP32 : public IntegerCODEC {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](blockpacking_h_docs.md)

### `For`

```

namespace FastPForLib {

```

[↑ Back to docs](blockpacking_h_docs.md)

### `false`

```
 */
template <uint32_t MiniBlockSize, bool align = false, bool prescan = false>
class ByteAlignedPacking : public IntegerCODEC {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `faster`

```
/**
 * This is an attempt to make BinaryPacking faster, at the expense
 * of some compression.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastpackwithoutmask`

```
      if (HowManyMiniBlocks == 16)
        out = fastpackwithoutmask_16(&Bs[0], out, bits32);
      else
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastpackwithoutmask_16`

```
      if (HowManyMiniBlocks == 16)
        out = fastpackwithoutmask_16(&Bs[0], out, bits32);
      else
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastpackwithoutmask_24`

```
        else if (MiniBlockSize == 24)
          out = fastpackwithoutmask_24(in + i * MiniBlockSize, out, Bs[i]);
        else if (MiniBlockSize == 32...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastpackwithoutmask_32`

```
        else if (MiniBlockSize == 32)
          out = fastpackwithoutmask_32(in + i * MiniBlockSize, out, Bs[i]);

```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastpackwithoutmask_8`

```
        if (MiniBlockSize == 8)
          out = fastpackwithoutmask_8(in + i * MiniBlockSize, out, Bs[i]);
        else if (MiniBlockSize == 16)
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunalignedpackwithoutmask_16`

```
      if (HowManyMiniBlocks == 16)
        outbyte = fastunalignedpackwithoutmask_16(&Bs[0], outbyte,
                                                ...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunalignedpackwithoutmask_8`

```
        if (MiniBlockSize == 8)
          outbyte = fastunalignedpackwithoutmask_8(in + i * MiniBlockSize,
                                           ...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunalignedunpack_16`

```
      if (HowManyMiniBlocks == 16)
        inbyte = fastunalignedunpack_16(inbyte, &Bs[0], storageforbitwidth);
      else
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunalignedunpack_8`

```
        if (MiniBlockSize == 8)
          inbyte = fastunalignedunpack_8(inbyte, out, Bs[i]);
        else if (MiniBlockSize == 16)
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunpack`

```
      if (HowManyMiniBlocks == 16)
        in = fastunpack_16(in, &Bs[0], bits32);
      else
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunpack_16`

```
      if (HowManyMiniBlocks == 16)
        in = fastunpack_16(in, &Bs[0], bits32);
      else
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunpack_24`

```
        else if (MiniBlockSize == 24)
          in = fastunpack_24(in, out, Bs[i]);
        else if (MiniBlockSize == 32)
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunpack_32`

```
        else if (MiniBlockSize == 32)
          in = fastunpack_32(in, out, Bs[i]);
        else
```

[↑ Back to docs](blockpacking_h_docs.md)

### `fastunpack_8`

```
        if (MiniBlockSize == 8)
          in = fastunpack_8(in, out, Bs[i]);
        else if (MiniBlockSize == 16)
```

[↑ Back to docs](blockpacking_h_docs.md)

### `final`

```
    uint32_t Bs[HowManyMiniBlocks];
    for (const uint32_t *const final = in + length; in + BlockSize <= final;
         in += BlockSize) {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `for`

```
 *
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
```

[↑ Back to docs](blockpacking_h_docs.md)

### `force`

```
 * This is the original unaligned binary packing. You can
 * force alignment on 32-bit boundaries with the "align" template
 *  parameter however.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `from`

```
/**
 * This is 32-bit *aligned* binary packing, designed from the
 * ground up.
```

[↑ Back to docs](blockpacking_h_docs.md)


## G

### `gccbits`

```
  static const uint32_t BlockSize = HowManyMiniBlocks * MiniBlockSize;
  static const uint32_t bits32 = 8; // 8 > gccbits(32);

```

[↑ Back to docs](blockpacking_h_docs.md)

### `ground`

```
 * This is 32-bit *aligned* binary packing, designed from the
 * ground up.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)


## H

### `HowManyMiniBlocks`

```
public:
  static const uint32_t HowManyMiniBlocks = 16;
  static const uint32_t BlockSize = HowManyMiniBlocks * MiniBlockSize;
```

[↑ Back to docs](blockpacking_h_docs.md)

### `has`

```
 *
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
```

[↑ Back to docs](blockpacking_h_docs.md)

### `however`

```
 * force alignment on 32-bit boundaries with the "align" template
 *  parameter however.
 * The packing is aligned on byte boundaries only.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)


## I

### `IntegerCODEC`

```
 */
template <uint32_t MiniBlockSize> class BinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `ifndef`

```

#ifndef BLOCKPACKING_H_
#define BLOCKPACKING_H_
```

[↑ Back to docs](blockpacking_h_docs.md)

### `inbyte`

```
    outbyte = padTo32bits(outbyte);
    const uint32_t storageinbytes =
        outbyte - reinterpret_cast<const uint8_t *>(initout);
```

[↑ Back to docs](blockpacking_h_docs.md)

### `include`

```

#include "codecs.h"
#include "bitpackingunaligned.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `initout`

```
    checkifdivisibleby(length, BlockSize);
    const uint32_t *const initout(out);
    *out++ = length;
```

[↑ Back to docs](blockpacking_h_docs.md)


## K

### `Kaser`

```
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
 */
```

[↑ Back to docs](blockpacking_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
```

[↑ Back to docs](blockpacking_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
```

[↑ Back to docs](blockpacking_h_docs.md)

### `length`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)

### `logic_error`

```
      else
        throw std::logic_error("unsupported HowManyMiniBlocks");
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i) {
```

[↑ Back to docs](blockpacking_h_docs.md)


## M

### `MiniBlockSize`

```
 */
template <uint32_t MiniBlockSize> class BinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `make`

```
/**
 * This is an attempt to make BinaryPacking faster, at the expense
 * of some compression.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `maxbits`

```
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i)
        Bs[i] = maxbits(in + i * MiniBlockSize, in + (i + 1) * MiniBlockSize);
      if (HowMan...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `more`

```
 * with the align template parameter set to true, but it is slightly
 * more elegant.
 */
```

[↑ Back to docs](blockpacking_h_docs.md)


## N

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](blockpacking_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](blockpacking_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
    checkifdivisibleby(length, BlockSi...
```

[↑ Back to docs](blockpacking_h_docs.md)


## O

### `Owen`

```
 * (c) Daniel Lemire, http://lemire.me/en/
 * and Owen Kaser
 */
```

[↑ Back to docs](blockpacking_h_docs.md)

### `only`

```
 *  parameter however.
 * The packing is aligned on byte boundaries only.
 */
```

[↑ Back to docs](blockpacking_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)

### `original`

```
/**
 * This is the original unaligned binary packing. You can
 * force alignment on 32-bit boundaries with the "align" template
```

[↑ Back to docs](blockpacking_h_docs.md)

### `out`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `outbyte`

```
    *out++ = length;
    uint8_t *outbyte = reinterpret_cast<uint8_t *>(out);
    uint32_t Bs[HowManyMiniBlocks];
```

[↑ Back to docs](blockpacking_h_docs.md)

### `override`

```
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) override {
    checkifdivisibleby(length...
```

[↑ Back to docs](blockpacking_h_docs.md)


## P

### `packing`

```
#include "codecs.h"
#include "bitpackingunaligned.h"
#include "bitpackingaligned.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `parameter`

```
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
 * more elega...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `performance`

```
 *
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
```

[↑ Back to docs](blockpacking_h_docs.md)

### `prescan`

```
 */
template <uint32_t MiniBlockSize, bool align = false, bool prescan = false>
class ByteAlignedPacking : public IntegerCODEC {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `public`

```
 */
template <uint32_t MiniBlockSize> class BinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `purposes`

```
 *
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
```

[↑ Back to docs](blockpacking_h_docs.md)


## R

### `reinterpret_cast`

```
    *out++ = length;
    uint8_t *outbyte = reinterpret_cast<uint8_t *>(out);
    uint32_t Bs[HowManyMiniBlocks];
```

[↑ Back to docs](blockpacking_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `return`

```
    nvalue = out - initout;
    return in;
  }
```

[↑ Back to docs](blockpacking_h_docs.md)


## S

### `sanity`

```

// A simpler version of FastBinaryPacking32. (For sanity testing.)
class BP32 : public IntegerCODEC {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `set`

```
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
 * more elega...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `simpler`

```

// A simpler version of FastBinaryPacking32. (For sanity testing.)
class BP32 : public IntegerCODEC {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `size_t`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `sizeof`

```
                              reinterpret_cast<uint32_t *>(outbyte), Bs[i]);
          outbyte += sizeof(uint32_t) * Bs[i];

```

[↑ Back to docs](blockpacking_h_docs.md)

### `slightly`

```
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
 * more elega...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `some`

```
 * This is an attempt to make BinaryPacking faster, at the expense
 * of some compression.
 */
```

[↑ Back to docs](blockpacking_h_docs.md)

### `static`

```
public:
  static const uint32_t HowManyMiniBlocks = 16;
  static const uint32_t BlockSize = HowManyMiniBlocks * MiniBlockSize;
```

[↑ Back to docs](blockpacking_h_docs.md)

### `static_cast`

```
    const uint32_t *const initout(out);
    *out++ = static_cast<uint32_t>(length);
    uint32_t Bs[HowManyMiniBlocks];
```

[↑ Back to docs](blockpacking_h_docs.md)

### `std`

```
      else
        throw std::logic_error("unsupported HowManyMiniBlocks");
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i) {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `storageforbitwidth`

```
    uint32_t Bs[HowManyMiniBlocks];
    const uint32_t storageforbitwidth =
        prescan ? bits(maxbits(in, in + length)) : bits32;
```

[↑ Back to docs](blockpacking_h_docs.md)

### `storageinbytes`

```
    outbyte = padTo32bits(outbyte);
    const uint32_t storageinbytes =
        outbyte - reinterpret_cast<const uint8_t *>(initout);
```

[↑ Back to docs](blockpacking_h_docs.md)

### `string`

```

  std::string name() const {
    return "BinaryPacking" + std::to_string(MiniBlockSize);
```

[↑ Back to docs](blockpacking_h_docs.md)


## T

### `The`

```
 *  parameter however.
 * The packing is aligned on byte boundaries only.
 */
```

[↑ Back to docs](blockpacking_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `template`

```
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
 * more elega...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `testing`

```

// A simpler version of FastBinaryPacking32. (For sanity testing.)
class BP32 : public IntegerCODEC {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `throw`

```
      else
        throw std::logic_error("unsupported HowManyMiniBlocks");
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i) {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `to_string`

```
  std::string name() const {
    return "BinaryPacking" + std::to_string(MiniBlockSize);
  }
```

[↑ Back to docs](blockpacking_h_docs.md)

### `true`

```
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
 * more elega...
```

[↑ Back to docs](blockpacking_h_docs.md)


## U

### `uint32_t`

```
 */
template <uint32_t MiniBlockSize> class BinaryPacking : public IntegerCODEC {
public:
```

[↑ Back to docs](blockpacking_h_docs.md)

### `uint8_t`

```
    for (; out < initout + actuallength; out += BlockSize) {
      Bs[0] = static_cast<uint8_t>(in[0] >> 24);
      Bs[1] = static_cast<uint8_t>(in[0]...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `unaligned`

```
#include "codecs.h"
#include "bitpackingunaligned.h"
#include "bitpackingaligned.h"
```

[↑ Back to docs](blockpacking_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](blockpacking_h_docs.md)

### `unsupported`

```
      else
        throw std::logic_error("unsupported HowManyMiniBlocks");
      for (uint32_t i = 0; i < HowManyMiniBlocks; ++i) {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `using`

```
public:
  using IntegerCODEC::encodeArray;
  using IntegerCODEC::decodeArray;
```

[↑ Back to docs](blockpacking_h_docs.md)

### `util`

```
#include "bitpackingaligned.h"
#include "util.h"

```

[↑ Back to docs](blockpacking_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)

### `version`

```

// A simpler version of FastBinaryPacking32. (For sanity testing.)
class BP32 : public IntegerCODEC {
```

[↑ Back to docs](blockpacking_h_docs.md)

### `void`

```

  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](blockpacking_h_docs.md)


## W

### `with`

```
 * For all purposes, it has performance equal to ByteAlignedPacking
 * with the align template parameter set to true, but it is slightly
 * more elega...
```

[↑ Back to docs](blockpacking_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](blockpacking_h_docs.md)


## Y

### `You`

```
/**
 * This is the original unaligned binary packing. You can
 * force alignment on 32-bit boundaries with the "align" template
```

[↑ Back to docs](blockpacking_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
