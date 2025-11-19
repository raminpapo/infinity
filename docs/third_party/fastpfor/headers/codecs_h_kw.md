# Keywords Index: codecs.h

**Source:** `third_party/fastpfor/headers/codecs.h`
**Total Keywords:** 204

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_h_docs.md)

### `access`

```
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
 * relatively poor compression. Included as a...
```

[↑ Back to docs](codecs_h_docs.md)

### `actually`

```
   * for *in and at least nvalue elements allocated for out. The value
   * of the variable nvalue gets updated with the number actually use
   * (if ...
```

[↑ Back to docs](codecs_h_docs.md)

### `all`

```
   *
   * You are responsible for allocating the memory (length
   * for *in and nvalue for *out).
```

[↑ Back to docs](codecs_h_docs.md)

### `allocate`

```
   *
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
```

[↑ Back to docs](codecs_h_docs.md)

### `allocated`

```
   *
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
```

[↑ Back to docs](codecs_h_docs.md)

### `allocating`

```
   *
   * You are responsible for allocating the memory (length
   * for *in and nvalue for *out).
```

[↑ Back to docs](codecs_h_docs.md)

### `and`

```
  /**
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
```

[↑ Back to docs](codecs_h_docs.md)

### `another`

```
   * the bulk of the data one way, and they then they compress remaining
   * integers using another scheme).
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_h_docs.md)

### `are`

```
   *
   * You are responsible for allocating the memory (length
   * for *in and nvalue for *out).
```

[↑ Back to docs](codecs_h_docs.md)

### `array`

```
/********
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
```

[↑ Back to docs](codecs_h_docs.md)

### `assert`

```
    const uint32_t b = in[1];
    assert(length >= nvalue * b / 32);
    in += 2;
```

[↑ Back to docs](codecs_h_docs.md)


## B

### `BlockSize`

```
public:
  enum { BlockSize = 32 };
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
```

[↑ Back to docs](codecs_h_docs.md)

### `bit`

```
#include "util.h"
#include "bitpackinghelpers.h"

```

[↑ Back to docs](codecs_h_docs.md)

### `bitpackinghelpers`

```
#include "util.h"
#include "bitpackinghelpers.h"

```

[↑ Back to docs](codecs_h_docs.md)

### `buffer`

```
   * nvalue is more than the original value, we can
   * consider this a buffer overrun.
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `bulk`

```
   * that the decompression is not finished (some scheme compress
   * the bulk of the data one way, and they then they compress remaining
   * intege...
```

[↑ Back to docs](codecs_h_docs.md)

### `but`

```
   * much data there will be to uncompress. Otherwise, the code will
   * try to guess, but the result is uncertain and inefficient. You really
   * o...
```

[↑ Back to docs](codecs_h_docs.md)


## C

### `CODECS_H_`

```

#ifndef CODECS_H_
#define CODECS_H_
```

[↑ Back to docs](codecs_h_docs.md)

### `CODECs`

```
   * Will uncompress the content of a vector into
   * another vector. Some CODECs know exactly how much data to uncompress,
   * others need to uncom...
```

[↑ Back to docs](codecs_h_docs.md)

### `can`

```
   * reflect how much was used. If the new value of
   * nvalue is more than the original value, we can
   * consider this a buffer overrun.
```

[↑ Back to docs](codecs_h_docs.md)

### `catch`

```
                  memavailable);
    } catch (NotEnoughStorage &nes) {
      data.resize(nes.required + 1024);
```

[↑ Back to docs](codecs_h_docs.md)

### `checkifdivisibleby`

```
                   size_t &nvalue) {
    checkifdivisibleby(length, 32);
    const uint32_t b = maxbits(in, in + length);
```

[↑ Back to docs](codecs_h_docs.md)

### `class`

```

class NotEnoughStorage : public std::runtime_error {
public:
```

[↑ Back to docs](codecs_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_h_docs.md)

### `common`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](codecs_h_docs.md)

### `compress`

```
   * returned pointer is less than in+length, then this generally means
   * that the decompression is not finished (some scheme compress
   * the bul...
```

[↑ Back to docs](codecs_h_docs.md)

### `compressed`

```
  virtual std::vector<uint32_t> compress(const std::vector<uint32_t> &data) {
    std::vector<uint32_t> compresseddata(data.size() * 2 +
             ...
```

[↑ Back to docs](codecs_h_docs.md)

### `compresseddata`

```
  virtual std::vector<uint32_t> compress(const std::vector<uint32_t> &data) {
    std::vector<uint32_t> compresseddata(data.size() * 2 +
             ...
```

[↑ Back to docs](codecs_h_docs.md)

### `compression`

```
   * returned pointer is less than in+length, then this generally means
   * that the decompression is not finished (some scheme compress
   * the bul...
```

[↑ Back to docs](codecs_h_docs.md)

### `consider`

```
   * nvalue is more than the original value, we can
   * consider this a buffer overrun.
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `const`

```
  size_t required; // number of 32-bit symbols required
  NotEnoughStorage(const size_t req)
      : runtime_error(""), required(req) {}
```

[↑ Back to docs](codecs_h_docs.md)

### `content`

```
  /**
   * Will compress the content of a vector into
   * another vector.
```

[↑ Back to docs](codecs_h_docs.md)

### `convenience`

```
   *
   * This is offered for convenience. It might be slow.
   */
```

[↑ Back to docs](codecs_h_docs.md)

### `copies`

```
/******************
 * This just copies the data, no compression.
 */
```

[↑ Back to docs](codecs_h_docs.md)

### `copy`

```
  }
  // like encodeArray, but we don't actually copy
  void fakeencodeArray(const uint32_t * /*in*/, const size_t length,
```

[↑ Back to docs](codecs_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](codecs_h_docs.md)

### `data`

```
   * that the decompression is not finished (some scheme compress
   * the bulk of the data one way, and they then they compress remaining
   * intege...
```

[↑ Back to docs](codecs_h_docs.md)

### `decompression`

```
   * returned pointer is less than in+length, then this generally means
   * that the decompression is not finished (some scheme compress
   * the bul...
```

[↑ Back to docs](codecs_h_docs.md)

### `define`

```
#ifndef CODECS_H_
#define CODECS_H_

```

[↑ Back to docs](codecs_h_docs.md)

### `don`

```
  }
  // like encodeArray, but we don't actually copy
  void fakeencodeArray(const uint32_t * /*in*/, const size_t length,
```

[↑ Back to docs](codecs_h_docs.md)


## E

### `element`

```
   *
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
```

[↑ Back to docs](codecs_h_docs.md)

### `elements`

```
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
   * of the...
```

[↑ Back to docs](codecs_h_docs.md)

### `else`

```
  const uint32_t *decodeArray(const uint32_t *in, const size_t length,
#else
  const uint32_t *decodeArray(const uint32_t *in, const size_t /*length*/...
```

[↑ Back to docs](codecs_h_docs.md)

### `endif`

```
  const uint32_t *decodeArray(const uint32_t *in, const size_t /*length*/,
#endif
                              uint32_t *out, size_t &nvalue) {
```

[↑ Back to docs](codecs_h_docs.md)

### `enum`

```
public:
  enum { BlockSize = 32 };
  void encodeArray(const uint32_t *in, const size_t length, uint32_t *out,
```

[↑ Back to docs](codecs_h_docs.md)

### `exactly`

```
   * Will uncompress the content of a vector into
   * another vector. Some CODECs know exactly how much data to uncompress,
   * others need to uncom...
```

[↑ Back to docs](codecs_h_docs.md)

### `example`

```
 * It has fast decompression and random access, but
 * relatively poor compression. Included as an example.
 */
```

[↑ Back to docs](codecs_h_docs.md)

### `exceeds`

```
   * of the variable nvalue gets updated with the number actually use
   * (if nvalue exceeds the original value, there might be a buffer
   * overrun...
```

[↑ Back to docs](codecs_h_docs.md)

### `except`

```
  /**
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
```

[↑ Back to docs](codecs_h_docs.md)

### `expected_uncompressed_size`

```
   * others need to uncompress it all to know how data there is to uncompress...
   * So it useful to have a hint (expected_uncompressed_size) that te...
```

[↑ Back to docs](codecs_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](codecs_h_docs.md)

### `For`

```

namespace FastPForLib {

```

[↑ Back to docs](codecs_h_docs.md)

### `fast`

```
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
 * relatively poor compression. Included as a...
```

[↑ Back to docs](codecs_h_docs.md)

### `fastpackwithoutmask`

```
    for (uint32_t run = 0; run < length / 32; ++run, in += 32, out += b) {
      fastpackwithoutmask(in, out, b);
    }
```

[↑ Back to docs](codecs_h_docs.md)

### `fastunpack`

```
    for (uint32_t run = 0; run < nvalue / 32; ++run, in += b, out += 32) {
      fastunpack(in, out, b);
    }
```

[↑ Back to docs](codecs_h_docs.md)

### `finished`

```
   * returned pointer is less than in+length, then this generally means
   * that the decompression is not finished (some scheme compress
   * the bul...
```

[↑ Back to docs](codecs_h_docs.md)

### `for`

```
   *
   * You are responsible for allocating the memory (length
   * for *in and nvalue for *out).
```

[↑ Back to docs](codecs_h_docs.md)

### `from`

```
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
   * returned...
```

[↑ Back to docs](codecs_h_docs.md)


## G

### `generally`

```
   * incremented from in. In theory it should be in+length. If the
   * returned pointer is less than in+length, then this generally means
   * that t...
```

[↑ Back to docs](codecs_h_docs.md)

### `gets`

```
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new ...
```

[↑ Back to docs](codecs_h_docs.md)

### `guess`

```
   * much data there will be to uncompress. Otherwise, the code will
   * try to guess, but the result is uncertain and inefficient. You really
   * o...
```

[↑ Back to docs](codecs_h_docs.md)


## H

### `had`

```
   * try to guess, but the result is uncertain and inefficient. You really
   * ought to keep track of how many symbols you had compressed.
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `has`

```
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
 * relatively poor compression. Included as a...
```

[↑ Back to docs](codecs_h_docs.md)

### `have`

```
   *
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
```

[↑ Back to docs](codecs_h_docs.md)

### `hint`

```
   * others need to uncompress it all to know how data there is to uncompress...
   * So it useful to have a hint (expected_uncompressed_size) that te...
```

[↑ Back to docs](codecs_h_docs.md)

### `how`

```
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new value of
   * nvalue is more than the original value...
```

[↑ Back to docs](codecs_h_docs.md)

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_h_docs.md)


## I

### `Included`

```
 * It has fast decompression and random access, but
 * relatively poor compression. Included as an example.
 */
```

[↑ Back to docs](codecs_h_docs.md)

### `IntegerCODEC`

```

class IntegerCODEC {
public:
```

[↑ Back to docs](codecs_h_docs.md)

### `ifndef`

```

#ifndef CODECS_H_
#define CODECS_H_
```

[↑ Back to docs](codecs_h_docs.md)

### `implemented`

```
                           uint32_t *, size_t &) {
    throw std::logic_error("Not implemented!");
  }
```

[↑ Back to docs](codecs_h_docs.md)

### `include`

```

#include "common.h"
#include "util.h"
```

[↑ Back to docs](codecs_h_docs.md)

### `incremented`

```
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
   * returned...
```

[↑ Back to docs](codecs_h_docs.md)

### `inefficient`

```
   * much data there will be to uncompress. Otherwise, the code will
   * try to guess, but the result is uncertain and inefficient. You really
   * o...
```

[↑ Back to docs](codecs_h_docs.md)

### `input`

```
  /**
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
```

[↑ Back to docs](codecs_h_docs.md)

### `integers`

```
   * the bulk of the data one way, and they then they compress remaining
   * integers using another scheme).
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `into`

```
  /**
   * Will compress the content of a vector into
   * another vector.
```

[↑ Back to docs](codecs_h_docs.md)


## J

### `JustCopy`

```
 */
class JustCopy : public IntegerCODEC {
public:
```

[↑ Back to docs](codecs_h_docs.md)

### `just`

```
/******************
 * This just copies the data, no compression.
 */
```

[↑ Back to docs](codecs_h_docs.md)


## K

### `keep`

```
   * try to guess, but the result is uncertain and inefficient. You really
   * ought to keep track of how many symbols you had compressed.
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `know`

```
   * Will uncompress the content of a vector into
   * another vector. Some CODECs know exactly how much data to uncompress,
   * others need to uncom...
```

[↑ Back to docs](codecs_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](codecs_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_h_docs.md)

### `least`

```
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
   * of the...
```

[↑ Back to docs](codecs_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](codecs_h_docs.md)

### `length`

```
  /**
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
```

[↑ Back to docs](codecs_h_docs.md)

### `less`

```
   * incremented from in. In theory it should be in+length. If the
   * returned pointer is less than in+length, then this generally means
   * that t...
```

[↑ Back to docs](codecs_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_h_docs.md)

### `like`

```
  }
  // like encodeArray, but we don't actually copy
  void fakeencodeArray(const uint32_t * /*in*/, const size_t length,
```

[↑ Back to docs](codecs_h_docs.md)

### `logic_error`

```
                           uint32_t *, size_t &) {
    throw std::logic_error("Not implemented!");
  }
```

[↑ Back to docs](codecs_h_docs.md)


## M

### `Might`

```
   *
   * For convenience. Might be slow.
   */
```

[↑ Back to docs](codecs_h_docs.md)

### `many`

```
   * try to guess, but the result is uncertain and inefficient. You really
   * ought to keep track of how many symbols you had compressed.
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `maxbits`

```
    checkifdivisibleby(length, 32);
    const uint32_t b = maxbits(in, in + length);
    out[0] = static_cast<uint32_t>(length);
```

[↑ Back to docs](codecs_h_docs.md)

### `means`

```
   * incremented from in. In theory it should be in+length. If the
   * returned pointer is less than in+length, then this generally means
   * that t...
```

[↑ Back to docs](codecs_h_docs.md)

### `memavailable`

```
                                         1024); // allocate plenty of memory
    size_t memavailable = compresseddata.size();
    encodeArray(&data[0]...
```

[↑ Back to docs](codecs_h_docs.md)

### `memcpy`

```
                   size_t &nvalue) {
    memcpy(out, in, sizeof(uint32_t) * length);
    nvalue = length;
```

[↑ Back to docs](codecs_h_docs.md)

### `memory`

```
   *
   * You are responsible for allocating the memory (length
   * for *in and nvalue for *out).
```

[↑ Back to docs](codecs_h_docs.md)

### `might`

```
   * of the variable nvalue gets updated with the number actually use
   * (if nvalue exceeds the original value, there might be a buffer
   * overrun...
```

[↑ Back to docs](codecs_h_docs.md)

### `modified`

```
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new ...
```

[↑ Back to docs](codecs_h_docs.md)

### `more`

```
   * reflect how much was used. If the new value of
   * nvalue is more than the original value, we can
   * consider this a buffer overrun.
```

[↑ Back to docs](codecs_h_docs.md)

### `much`

```
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new value of
   * nvalue is more than the original value...
```

[↑ Back to docs](codecs_h_docs.md)


## N

### `NDEBUG`

```
  }
#ifndef NDEBUG
  const uint32_t *decodeArray(const uint32_t *in, const size_t length,
```

[↑ Back to docs](codecs_h_docs.md)

### `Not`

```

class NotEnoughStorage : public std::runtime_error {
public:
```

[↑ Back to docs](codecs_h_docs.md)

### `NotEnoughStorage`

```

class NotEnoughStorage : public std::runtime_error {
public:
```

[↑ Back to docs](codecs_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](codecs_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](codecs_h_docs.md)

### `need`

```
   *
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
```

[↑ Back to docs](codecs_h_docs.md)

### `nes`

```
                  memavailable);
    } catch (NotEnoughStorage &nes) {
      data.resize(nes.required + 1024);
```

[↑ Back to docs](codecs_h_docs.md)

### `new`

```
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new value of
   * nvalue is more than the original value...
```

[↑ Back to docs](codecs_h_docs.md)

### `not`

```
   * returned pointer is less than in+length, then this generally means
   * that the decompression is not finished (some scheme compress
   * the bul...
```

[↑ Back to docs](codecs_h_docs.md)

### `number`

```
public:
  size_t required; // number of 32-bit symbols required
  NotEnoughStorage(const size_t req)
```

[↑ Back to docs](codecs_h_docs.md)

### `nvalue`

```
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new ...
```

[↑ Back to docs](codecs_h_docs.md)


## O

### `Otherwise`

```
   * So it useful to have a hint (expected_uncompressed_size) that tells how
   * much data there will be to uncompress. Otherwise, the code will
   *...
```

[↑ Back to docs](codecs_h_docs.md)

### `offered`

```
   *
   * This is offered for convenience. It might be slow.
   */
```

[↑ Back to docs](codecs_h_docs.md)

### `one`

```
   * that the decompression is not finished (some scheme compress
   * the bulk of the data one way, and they then they compress remaining
   * intege...
```

[↑ Back to docs](codecs_h_docs.md)

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_h_docs.md)

### `original`

```
   * reflect how much was used. If the new value of
   * nvalue is more than the original value, we can
   * consider this a buffer overrun.
```

[↑ Back to docs](codecs_h_docs.md)

### `others`

```
   * another vector. Some CODECs know exactly how much data to uncompress,
   * others need to uncompress it all to know how data there is to uncompre...
```

[↑ Back to docs](codecs_h_docs.md)

### `ought`

```
   * try to guess, but the result is uncertain and inefficient. You really
   * ought to keep track of how many symbols you had compressed.
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `out`

```
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new ...
```

[↑ Back to docs](codecs_h_docs.md)

### `output`

```
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new ...
```

[↑ Back to docs](codecs_h_docs.md)

### `overrun`

```
   * nvalue is more than the original value, we can
   * consider this a buffer overrun.
   *
```

[↑ Back to docs](codecs_h_docs.md)


## P

### `PackedCODEC`

```
 */
class PackedCODEC : public IntegerCODEC {
public:
```

[↑ Back to docs](codecs_h_docs.md)

### `plenty`

```
    std::vector<uint32_t> compresseddata(data.size() * 2 +
                                         1024); // allocate plenty of memory
    size_t mem...
```

[↑ Back to docs](codecs_h_docs.md)

### `pointer`

```
  /**
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
```

[↑ Back to docs](codecs_h_docs.md)

### `poor`

```
 * It has fast decompression and random access, but
 * relatively poor compression. Included as an example.
 */
```

[↑ Back to docs](codecs_h_docs.md)

### `public`

```

class NotEnoughStorage : public std::runtime_error {
public:
```

[↑ Back to docs](codecs_h_docs.md)


## R

### `random`

```
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
 * relatively poor compression. Included as a...
```

[↑ Back to docs](codecs_h_docs.md)

### `really`

```
   * much data there will be to uncompress. Otherwise, the code will
   * try to guess, but the result is uncertain and inefficient. You really
   * o...
```

[↑ Back to docs](codecs_h_docs.md)

### `reflect`

```
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new value of
   * nvalue is more than the original value...
```

[↑ Back to docs](codecs_h_docs.md)

### `relatively`

```
 * It has fast decompression and random access, but
 * relatively poor compression. Included as an example.
 */
```

[↑ Back to docs](codecs_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_h_docs.md)

### `remaining`

```
   * that the decompression is not finished (some scheme compress
   * the bulk of the data one way, and they then they compress remaining
   * intege...
```

[↑ Back to docs](codecs_h_docs.md)

### `req`

```
public:
  size_t required; // number of 32-bit symbols required
  NotEnoughStorage(const size_t req)
```

[↑ Back to docs](codecs_h_docs.md)

### `required`

```
public:
  size_t required; // number of 32-bit symbols required
  NotEnoughStorage(const size_t req)
```

[↑ Back to docs](codecs_h_docs.md)

### `resize`

```
    encodeArray(&data[0], data.size(), &compresseddata[0], memavailable);
    compresseddata.resize(memavailable);
    return compresseddata;
```

[↑ Back to docs](codecs_h_docs.md)

### `responsible`

```
   *
   * You are responsible for allocating the memory (length
   * for *in and nvalue for *out).
```

[↑ Back to docs](codecs_h_docs.md)

### `result`

```
   * much data there will be to uncompress. Otherwise, the code will
   * try to guess, but the result is uncertain and inefficient. You really
   * o...
```

[↑ Back to docs](codecs_h_docs.md)

### `return`

```
  /**
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
```

[↑ Back to docs](codecs_h_docs.md)

### `returned`

```
   * incremented from in. In theory it should be in+length. If the
   * returned pointer is less than in+length, then this generally means
   * that t...
```

[↑ Back to docs](codecs_h_docs.md)

### `returns`

```
  /**
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
```

[↑ Back to docs](codecs_h_docs.md)

### `run`

```

class NotEnoughStorage : public std::runtime_error {
public:
```

[↑ Back to docs](codecs_h_docs.md)

### `runtime_error`

```

class NotEnoughStorage : public std::runtime_error {
public:
```

[↑ Back to docs](codecs_h_docs.md)


## S

### `Some`

```
   * Will uncompress the content of a vector into
   * another vector. Some CODECs know exactly how much data to uncompress,
   * others need to uncom...
```

[↑ Back to docs](codecs_h_docs.md)

### `scheme`

```
   * returned pointer is less than in+length, then this generally means
   * that the decompression is not finished (some scheme compress
   * the bul...
```

[↑ Back to docs](codecs_h_docs.md)

### `should`

```
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
   * returned...
```

[↑ Back to docs](codecs_h_docs.md)

### `similar`

```
  /**
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
```

[↑ Back to docs](codecs_h_docs.md)

### `single`

```
/********
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
```

[↑ Back to docs](codecs_h_docs.md)

### `size`

```
public:
  size_t required; // number of 32-bit symbols required
  NotEnoughStorage(const size_t req)
```

[↑ Back to docs](codecs_h_docs.md)

### `size_t`

```
public:
  size_t required; // number of 32-bit symbols required
  NotEnoughStorage(const size_t req)
```

[↑ Back to docs](codecs_h_docs.md)

### `sizeof`

```
                   size_t &nvalue) {
    memcpy(out, in, sizeof(uint32_t) * length);
    nvalue = length;
```

[↑ Back to docs](codecs_h_docs.md)

### `slow`

```
   *
   * This is offered for convenience. It might be slow.
   */
```

[↑ Back to docs](codecs_h_docs.md)

### `some`

```
   * returned pointer is less than in+length, then this generally means
   * that the decompression is not finished (some scheme compress
   * the bul...
```

[↑ Back to docs](codecs_h_docs.md)

### `specify`

```
  /**
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
```

[↑ Back to docs](codecs_h_docs.md)

### `static_cast`

```
    const uint32_t b = maxbits(in, in + length);
    out[0] = static_cast<uint32_t>(length);
    out[1] = b;
```

[↑ Back to docs](codecs_h_docs.md)

### `std`

```

class NotEnoughStorage : public std::runtime_error {
public:
```

[↑ Back to docs](codecs_h_docs.md)

### `string`

```

  virtual std::string name() const = 0;
};
```

[↑ Back to docs](codecs_h_docs.md)

### `symbols`

```
public:
  size_t required; // number of 32-bit symbols required
  NotEnoughStorage(const size_t req)
```

[↑ Back to docs](codecs_h_docs.md)


## T

### `The`

```
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
   * of the...
```

[↑ Back to docs](codecs_h_docs.md)

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_h_docs.md)

### `tells`

```
   * others need to uncompress it all to know how data there is to uncompress...
   * So it useful to have a hint (expected_uncompressed_size) that te...
```

[↑ Back to docs](codecs_h_docs.md)

### `than`

```
   * reflect how much was used. If the new value of
   * nvalue is more than the original value, we can
   * consider this a buffer overrun.
```

[↑ Back to docs](codecs_h_docs.md)

### `that`

```
  /**
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
```

[↑ Back to docs](codecs_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_h_docs.md)

### `then`

```
   * incremented from in. In theory it should be in+length. If the
   * returned pointer is less than in+length, then this generally means
   * that t...
```

[↑ Back to docs](codecs_h_docs.md)

### `theory`

```
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
   * returned...
```

[↑ Back to docs](codecs_h_docs.md)

### `there`

```
   * of the variable nvalue gets updated with the number actually use
   * (if nvalue exceeds the original value, there might be a buffer
   * overrun...
```

[↑ Back to docs](codecs_h_docs.md)

### `they`

```
   * that the decompression is not finished (some scheme compress
   * the bulk of the data one way, and they then they compress remaining
   * intege...
```

[↑ Back to docs](codecs_h_docs.md)

### `this`

```
   * nvalue is more than the original value, we can
   * consider this a buffer overrun.
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `throw`

```
                           uint32_t *, size_t &) {
    throw std::logic_error("Not implemented!");
  }
```

[↑ Back to docs](codecs_h_docs.md)

### `track`

```
   * try to guess, but the result is uncertain and inefficient. You really
   * ought to keep track of how many symbols you had compressed.
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `try`

```
   * much data there will be to uncompress. Otherwise, the code will
   * try to guess, but the result is uncertain and inefficient. You really
   * o...
```

[↑ Back to docs](codecs_h_docs.md)


## U

### `Usage`

```
  /**
   * Usage is similar to decodeArray except that it returns a pointer
   * incremented from in. In theory it should be in+length. If the
```

[↑ Back to docs](codecs_h_docs.md)

### `uint32_t`

```
   */
  virtual void encodeArray(const uint32_t *in, const size_t length,
                           uint32_t *out, size_t &nvalue) = 0;
```

[↑ Back to docs](codecs_h_docs.md)

### `uint64_t`

```

  virtual void encodeArray(const uint64_t *, const size_t ,
                           uint32_t *, size_t &) {
```

[↑ Back to docs](codecs_h_docs.md)

### `uncertain`

```
   * much data there will be to uncompress. Otherwise, the code will
   * try to guess, but the result is uncertain and inefficient. You really
   * o...
```

[↑ Back to docs](codecs_h_docs.md)

### `uncompress`

```
  /**
   * Will uncompress the content of a vector into
   * another vector. Some CODECs know exactly how much data to uncompress,
```

[↑ Back to docs](codecs_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](codecs_h_docs.md)

### `updated`

```
   * for *in and at least nvalue elements allocated for out. The value
   * of the variable nvalue gets updated with the number actually use
   * (if ...
```

[↑ Back to docs](codecs_h_docs.md)

### `use`

```
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new value of
   * nvalue is more than the original value...
```

[↑ Back to docs](codecs_h_docs.md)

### `used`

```
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new value of
   * nvalue is more than the original value...
```

[↑ Back to docs](codecs_h_docs.md)

### `useful`

```
   * others need to uncompress it all to know how data there is to uncompress...
   * So it useful to have a hint (expected_uncompressed_size) that te...
```

[↑ Back to docs](codecs_h_docs.md)

### `uses`

```
/********
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
```

[↑ Back to docs](codecs_h_docs.md)

### `using`

```
   * the bulk of the data one way, and they then they compress remaining
   * integers using another scheme).
   *
```

[↑ Back to docs](codecs_h_docs.md)

### `util`

```
#include "common.h"
#include "util.h"
#include "bitpackinghelpers.h"
```

[↑ Back to docs](codecs_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_h_docs.md)

### `value`

```
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new ...
```

[↑ Back to docs](codecs_h_docs.md)

### `variable`

```
   * for *in and at least nvalue elements allocated for out. The value
   * of the variable nvalue gets updated with the number actually use
   * (if ...
```

[↑ Back to docs](codecs_h_docs.md)

### `vector`

```
  /**
   * Will compress the content of a vector into
   * another vector.
```

[↑ Back to docs](codecs_h_docs.md)

### `virtual`

```
   */
  virtual void encodeArray(const uint32_t *in, const size_t length,
                           uint32_t *out, size_t &nvalue) = 0;
```

[↑ Back to docs](codecs_h_docs.md)

### `void`

```
   */
  virtual void encodeArray(const uint32_t *in, const size_t length,
                           uint32_t *out, size_t &nvalue) = 0;
```

[↑ Back to docs](codecs_h_docs.md)


## W

### `Will`

```
  /**
   * Will compress the content of a vector into
   * another vector.
```

[↑ Back to docs](codecs_h_docs.md)

### `was`

```
   * output and output length. nvalue gets modified to
   * reflect how much was used. If the new value of
   * nvalue is more than the original value...
```

[↑ Back to docs](codecs_h_docs.md)

### `way`

```
   * that the decompression is not finished (some scheme compress
   * the bulk of the data one way, and they then they compress remaining
   * intege...
```

[↑ Back to docs](codecs_h_docs.md)

### `well`

```
  /**
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
```

[↑ Back to docs](codecs_h_docs.md)

### `whole`

```
/********
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
```

[↑ Back to docs](codecs_h_docs.md)

### `width`

```
/********
 * This uses a single bit width for the whole array.
 * It has fast decompression and random access, but
```

[↑ Back to docs](codecs_h_docs.md)

### `will`

```
   * So it useful to have a hint (expected_uncompressed_size) that tells how
   * much data there will be to uncompress. Otherwise, the code will
   *...
```

[↑ Back to docs](codecs_h_docs.md)

### `with`

```
   *
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
```

[↑ Back to docs](codecs_h_docs.md)

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](codecs_h_docs.md)


## Y

### `You`

```
  /**
   * You specify input and input length, as well as
   * output and output length. nvalue gets modified to
```

[↑ Back to docs](codecs_h_docs.md)

### `you`

```
   *
   * As with encodeArray, you need to have length element allocated
   * for *in and at least nvalue elements allocated for out. The value
```

[↑ Back to docs](codecs_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
