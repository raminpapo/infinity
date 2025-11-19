# Keywords Index: streamvariablebyte.h

**Source:** `third_party/fastpfor/headers/streamvariablebyte.h`
**Total Keywords:** 90

---


## A

### `Apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `apache`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## B

### `bits`

```
    uint8_t *keyPtr = (uint8_t *)in + 4; // full list of keys is next
    uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
    uint...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `bytes`

```
uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                              size_t sizebytes, size_t count, uint32_t delta);
}
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## C

### `CODEC`

```
/**
 * StreamVByte is an integer CODEC invented by Nathan Kurz.
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `class`

```
 */
class StreamVByte : public IntegerCODEC {
public:
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `code`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `codecs`

```
#include "common.h"
#include "codecs.h"

```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `coding`

```
/**
 * Regular StreamVByte (no differential coding)
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `common`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `const`

```
extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `count`

```
extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## D

### `Daniel`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `data`

```
                    int type);
uint8_t *svb_decode_avx_simple(uint32_t *out, uint8_t *keyPtr, uint8_t *dataPtr,
                               uint64_...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `define`

```
#ifndef STREAMVARIABLEBYTE_H_
#define STREAMVARIABLEBYTE_H_

```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `delta`

```
extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `differential`

```
/**
 * Regular StreamVByte (no differential coding)
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## E

### `end`

```
                                   uint32_t *position);
uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                             ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `endif`

```

#endif /* STREAMVARIABLEBYTE_H_ */

```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `extern`

```

extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## F

### `FastPForLib`

```

namespace FastPForLib {

```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `first`

```
                              uint32_t *out, size_t &nvalue) {
    uint32_t count = *(uint32_t *)in; // first 4 bytes is number of ints
    nvalue = c...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `full`

```

    uint8_t *keyPtr = (uint8_t *)in + 4; // full list of keys is next
    uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## H

### `http`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## I

### `IntegerCODEC`

```
 */
class StreamVByte : public IntegerCODEC {
public:
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `ifndef`

```

#ifndef STREAMVARIABLEBYTE_H_
#define STREAMVARIABLEBYTE_H_
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `include`

```

#include "common.h"
#include "codecs.h"
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `int`

```
/**
 * StreamVByte is an integer CODEC invented by Nathan Kurz.
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `integer`

```
/**
 * StreamVByte is an integer CODEC invented by Nathan Kurz.
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `ints`

```
                              uint32_t *out, size_t &nvalue) {
    uint32_t count = *(uint32_t *)in; // first 4 bytes is number of ints
    nvalue = c...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `invented`

```
/**
 * StreamVByte is an integer CODEC invented by Nathan Kurz.
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## K

### `Kurz`

```
/**
 * StreamVByte is an integer CODEC invented by Nathan Kurz.
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `key`

```
                    int type);
uint8_t *svb_decode_avx_simple(uint32_t *out, uint8_t *keyPtr, uint8_t *dataPtr,
                               uint64_...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `keys`

```

    uint8_t *keyPtr = (uint8_t *)in + 4; // full list of keys is next
    uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## L

### `Lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `License`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `lemire`

```
 *
 * (c) Daniel Lemire, http://lemire.me/en/
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `licenses`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `list`

```

    uint8_t *keyPtr = (uint8_t *)in + 4; // full list of keys is next
    uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## M

### `max`

```
        (uint8_t *)out, in, static_cast<uint32_t>(std::min<size_t>(
                                count, std::numeric_limits<uint32_t>::max())),
   ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `min`

```
    uint64_t bytesWritten = svb_encode(
        (uint8_t *)out, in, static_cast<uint32_t>(std::min<size_t>(
                                count, std...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## N

### `Nathan`

```
/**
 * StreamVByte is an integer CODEC invented by Nathan Kurz.
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `name`

```

namespace FastPForLib {

```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `namespace`

```

namespace FastPForLib {

```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `new_key`

```
                                   size_t dataSize, uint32_t count,
                                   uint32_t prev, uint32_t new_key,
              ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `next`

```

    uint8_t *keyPtr = (uint8_t *)in + 4; // full list of keys is next
    uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `number`

```
                              uint32_t *out, size_t &nvalue) {
    uint32_t count = *(uint32_t *)in; // first 4 bytes is number of ints
    nvalue = c...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `numeric_limits`

```
        (uint8_t *)out, in, static_cast<uint32_t>(std::min<size_t>(
                                count, std::numeric_limits<uint32_t>::max())),
   ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `nvalue`

```
  void encodeArray(const uint32_t *in, const size_t count, uint32_t *out,
                   size_t &nvalue) {
    uint64_t bytesWritten = svb_encode(
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## O

### `org`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `out`

```
extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## P

### `per`

```
    uint8_t *keyPtr = (uint8_t *)in + 4; // full list of keys is next
    uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
    uint...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `position`

```
                                   uint32_t prev, uint32_t new_key,
                                   uint32_t *position);
uint8_t *svb_append_scalar...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `presult`

```
int svb_find_avx_d1_init(uint8_t *keyPtr, uint8_t *dataPtr, uint64_t count,
                         uint32_t prev, uint32_t key, uint32_t *presult);
...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `prev`

```
                                   uint8_t *dataPtr, uint32_t count,
                                   uint32_t prev);
uint32_t svb_select_avx_d1_ini...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `public`

```
 */
class StreamVByte : public IntegerCODEC {
public:
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## R

### `Regular`

```
/**
 * Regular StreamVByte (no differential coding)
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `reinterpret_cast`

```
    nvalue = count;
    return reinterpret_cast<const uint32_t *>(
        (reinterpret_cast<uintptr_t>(
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `released`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `return`

```
    if (count == 0)
      return 0;

```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `rounded`

```
    uint8_t *keyPtr = (uint8_t *)in + 4; // full list of keys is next
    uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
    uint...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## S

### `STREAMVARIABLEBYTE_H_`

```

#ifndef STREAMVARIABLEBYTE_H_
#define STREAMVARIABLEBYTE_H_
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `StreamVByte`

```
/**
 * StreamVByte is an integer CODEC invented by Nathan Kurz.
 */
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `size_t`

```
uint8_t *svb_insert_scalar_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
                                   size_t dataSize, uint32_t count,
            ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `sizebytes`

```
uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                              size_t sizebytes, size_t count, uint32_t delta);
}
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `slot`

```
uint32_t svb_select_avx_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
                                uint64_t count, uint32_t prev, int slot);
int svb_f...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `starts`

```
    uint32_t keyLen = ((count + 3) / 4); // 2-bits per key (rounded up)
    uint8_t *dataPtr = keyPtr + keyLen;  // data starts at end of keys
    nva...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `static_cast`

```
    uint64_t bytesWritten = svb_encode(
        (uint8_t *)out, in, static_cast<uint32_t>(std::min<size_t>(
                                count, std...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `std`

```
    uint64_t bytesWritten = svb_encode(
        (uint8_t *)out, in, static_cast<uint32_t>(std::min<size_t>(
                                count, std...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `streamvbyte`

```

  std::string name() const { return "streamvbyte"; }
};
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `string`

```

  std::string name() const { return "streamvbyte"; }
};
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `svb_append_scalar_d1`

```
                                   uint32_t *position);
uint8_t *svb_append_scalar_d1(uint8_t *keyPtr, uint8_t *dataPtr,
                             ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `svb_decode_avx_d1_simple`

```
                               uint64_t count);
uint8_t *svb_decode_avx_d1_simple(uint32_t *out, uint8_t *keyPtr,
                                  ui...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `svb_decode_avx_simple`

```
                    int type);
uint8_t *svb_decode_avx_simple(uint32_t *out, uint8_t *keyPtr, uint8_t *dataPtr,
                               uint64_...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `svb_decode_scalar_d1_init`

```
                                  uint8_t *dataPtr, uint64_t count);
uint8_t *svb_decode_scalar_d1_init(uint32_t *outPtr, const uint8_t *keyPtr,
     ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `svb_encode`

```
extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `svb_find_avx_d1_init`

```
                                uint64_t count, uint32_t prev, int slot);
int svb_find_avx_d1_init(uint8_t *keyPtr, uint8_t *dataPtr, uint64_t count,
...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `svb_insert_scalar_d1_init`

```
                         uint32_t prev, uint32_t key, uint32_t *presult);
uint8_t *svb_insert_scalar_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
      ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `svb_select_avx_d1_init`

```
                                   uint32_t prev);
uint32_t svb_select_avx_d1_init(uint8_t *keyPtr, uint8_t *dataPtr,
                                ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## T

### `This`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `the`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `type`

```
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
uint8_t *svb_decode_avx_simple(uint32_...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## U

### `uint32_t`

```
extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `uint64_t`

```
extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `uint8_t`

```
extern "C" {
uint64_t svb_encode(uint8_t *out, const uint32_t *in, uint32_t count, int delta,
                    int type);
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `uintptr_t`

```
    return reinterpret_cast<const uint32_t *>(
        (reinterpret_cast<uintptr_t>(
             svb_decode_avx_simple(out, keyPtr, dataPtr, count)) ...
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `under`

```
/**
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## V

### `Version`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](streamvariablebyte_h_docs.md)

### `void`

```
public:
  void encodeArray(const uint32_t *in, const size_t count, uint32_t *out,
                   size_t &nvalue) {
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


## W

### `www`

```
 * This code is released under the
 * Apache License Version 2.0 http://www.apache.org/licenses/.
 *
```

[↑ Back to docs](streamvariablebyte_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
